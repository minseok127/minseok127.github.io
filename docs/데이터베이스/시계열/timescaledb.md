---
layout: default
title: TimescaleDB
parent: 시계열
nav_order: 1
---

# TimescaleDB

---

TimescaleDB는 시계열 데이터를 다루는 워크로드를 대상으로 한다. 다르게 말하면 최근에 삽입된 데이터들은 업데이트 대상이 되지만, 오래된 데이터들은 업데이트 대상이 아니게 되는 워크로드를 뜻한다. TimescaleDB는 별도의 DBMS가 아니라 PostgreSQL의 extension이다. TimescaleDB가 관리하는 데이터들도 PostgreSQL의 트랜잭션 관리를 동일하게 받는다.

![timescaledb_1.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_1.png)

PostgreSQL은 파티셔닝의 대상이 되는 테이블을 Partitioned Table이라고 부르고, 실제 데이터가 들어가는 테이블을 Partition이라고 부른다. 둘 다 PostgreSQL 입장에서는 테이블로 인식된다. 즉 일반적인 테이블처럼 각각 OID를 발급받고 pg_class에 테이블로 등록된다. Partitioned Table은 데이터가 들어가지 않고 스키마만 정의된 일종의 더미 테이블이다. 유저는 Partitioned Table을 대상으로 SQL을 작성한다. SELECT, UPDATE, DELETE의 경우 PostgreSQL은 내부적으로 조건에 맞지 않는 파티션을 제외하는 partition pruning을 한다. INSERT의 경우 튜플이 들어갈 파티션을 찾는 partition routing을 진행한다.

위 그림은 TimescaleDB의 파티셔닝 구조를 나타낸다. Hyper table은 TimescaleDB의 용어인데 PostgreSQL의 Partitioned Table에 대응된다. Chunk는 PostgreSQL의 Partition에 대응된다. TimescaleDB의 구조는 기존 PostgreSQL의 튜플들이 들어가는 chunk (주황색)와 TimescaleDB가 재가공한 튜플들이 들어가는 압축 테이블(파란색)들로 구성된다. Hyper table, Chunk (주황색), 압축 테이블 (파란색) 모두 PostgreSQL 입장에서는 일반적인 테이블로 인식되어서 각각 OID를 발급받고 pg_class에 테이블로 등록된다. TimescaleDB는 위 그림의 주황색 chunk들을 row store, 파란색 압축 테이블들을 column store라고 부른다.

어느 시간 단위로 chunk를 나눌지는 유저가 정한다. 처음 INSERT된 튜플은 기존 PostgreSQL의 튜플 형태 그대로 들어오고, 자신이 속해야 하는 chunk에 들어간다. TimescaleDB의 백그라운드 프로세스는 주기적으로 row store에 들어있는 튜플들을 변환시켜서 column store로 옮긴다. 주의할 점은 이미 변환된 row store에도 새로운 튜플이 삽입될 수 있다. 따라서 변환이 완료되었다고 row store를 없애지는 않고, 백그라운드 프로세스도 이미 변환한 row store를 다시 변환시킬 수 있다.

![timescaledb_2.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_2.png)
![timescaledb_3.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_3.png)

위 그림은 백그라운드 프로세스가 row store의 튜플들을 변환시키는 걸 나타낸다. 기본적으로 최대 1000개의 튜플들을 columnar로 재배열 시키고 compression을 적용한다. 이렇게 압축된 데이터가 column store의 튜플 1개이다. 이러한 column store의 튜플도 PostgreSQL의 튜플 헤더를 그대로 가진다. 즉 PostgreSQL의 Executor나 다른 백그라운드 프로세스 (vacuum 등)도 처리할 수 있는 튜플이 된다. 또한 column store도 PostgreSQL 입장에서는 일반적인 테이블이기 때문에, 유저가 명시적으로 해당 압축 테이블에 요청하는 쿼리도 작성할 수 있다. 이 경우 압축된 열은 압축된 상태인 바이너리 데이터가 결과로 나온다.

![timescaledb_4.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_4.png)

압축된 데이터 전체가 하나의 attribute가 아니다. 각각의 column들이 압축된 것 하나하나가 별도의 attribute이다. 이렇게 압축된 데이터는 TimescaleDB가 정의한 _timescaledb_internal.compressed_data 타입이다. 이 데이터 타입은 TimescaleDB의 Custom Scan Node를 통해 압축 해제될 수 있다. 또한 위 그림처럼 각각에 대해 PostgreSQL의 TOAST 기능을 사용할 수 있다. 만약 TOAST 기능을 사용 못할 정도로 짧다면 쿼리에서 필요하지 않은 column들의 압축 데이터까지 I/O 하게 된다. 반대로 TOAST 기능을 사용할 정도로 길어지면 쿼리에 필요한 column들의 압축 데이터만 TOAST 테이블을 통해 I/O한다. 참고로 TimescaleDB는 column store에서의 TOAST 기준 길이를 PostgreSQL의 기본 값인 2KB가 아니라 128바이트로 줄인다. 즉 TOAST 기능을 적극적으로 사용하게 유도한다.

![timescaledb_5.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_5.png)

위 그림은 TimescaleDB의 워크로드가 시계열에 특화된 이유를 보여준다. 이미 column store로 변환된 튜플을 업데이트하려면 해당 batch의 압축을 해제하고 row store에 전부 INSERT 한다. Column store의 기존 튜플은 DELETE되고, 이 과정에서 PostgreSQL의 MVCC가 적용된다. 그리고 row store에 대상 튜플을 업데이트한다. 마찬가지로 MVCC가 적용된다. 그리고 나중에 백그라운드 프로세스가 row store의 묶음을 다시 변환시켜서 column store에 넣는다. PostgreSQL에서는 대상 튜플의 새로운 버전 1개만 만들면 되는 동작이 압축 해제 및 재압축 과정으로 커지는 것이다. 따라서 오래된 데이터들은 업데이트가 거의 되지 않는 워크로드에 적합한 것이다. 즉 시계열 데이터 처리를 타겟으로 한다.

![timescaledb_6.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_6.png)
![timescaledb_7.png](https://minseok127.github.io/docs/데이터베이스/시계열/timescaledb_7.png)

위 그림처럼 column store마다 인덱스가 있어서 요구된 시간대의 batch들이 어디에 있는지를 알 수 있다. 그리고 이전에 나온 것처럼 column store의 튜플들은 PostgreSQL의 튜플 헤더를 그대로 가지기 때문에 TimescaleDB의 Custom Scan Node가 아니더라도 Executor의 모든 노드가 일반적인 튜플처럼 다룰 수 있다.

유저가 보낸 SQL에는 Hyper table이 적혀있다. TimescaleDB의 hook은 Planning 단계에서 이를 row store에 대한 스캔으로 펼친다. 그리고 row store들이 완전히 column store로 변환되었는지, 아니면 부분적으로만 되었는지를 파악한다. 완전히 변환되었으면 column store에 대한 스캔으로 대체하고, 부분적으로 되었으면 row store에 대한 스캔을 유지하면서 column store에 대한 스캔을 추가한다. Column store에 대한 스캔은 TimescaleDB의 커스텀 노드로 감싼다. 그리고 batch의 시간 범위가 요구된 범위에 겹치는지를 검사하는 필터를 column store 스캔 노드들에 추가한다. 

이후 실행 단계에서 PostgreSQL의 기존 스캔 노드들은 요구된 시간 범위에 겹치는 batch들만 TimescaleDB의 커스텀 노드로 올려보낸다. 커스텀 노드에서 batch를 압축 해제한 후에는 원래 PostgreSQL 방식으로 보던 튜플 형태로 데이터를 조합한다. Batch의 시간 범위는 요구된 범위에 겹칠 수 있지만, batch 안의 개별적인 튜플들은 겹치지 않을 수도 있다. 따라서 튜플이 조합된 후에는 다시 시간 범위를 검사해서 윗 노드로 올려보낼지를 정한다.
