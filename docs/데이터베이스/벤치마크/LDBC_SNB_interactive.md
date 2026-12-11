---
layout: default
title: LDBC SNB Interactive
parent: 벤치마크
nav_order: 1
---

# LDBC SNB Interactive

---

LDBC는 Linked Data Benchmark Council이라는 협회 이름이다. 협회는 2025년에 이름을 Graph Data Council (GDC)로 바꿨지만 벤치마크 이름은 여전히 LDBC를 쓴다. SNB는 Social Network Benchmark의 약자이다. 정리하면 LDBC SNB Interactive 벤치마크는 소셜 네트워크 그래프에 갱신이 계속 들어오는 상황을 가정한 transactional 워크로드다.

![LDBC_SNB_interactive_1.png](https://minseok127.github.io/docs/데이터베이스/벤치마크/LDBC_SNB_interactive_1.png)

위 그림은 벤치마크 공식 문서에 나오는 그림이다. 노란색 Software component는 프로그램이고, 파란색 Data artifact는 프로그램이 만들어내는 파일이다. 워크로드 시작 전에 Datagen 프로그램이 Data set, Updates, Factor tables를 만든다. Data set은 정점, 간선 데이터들이다. Scale Factor (SF)로 크기가 정해진다. SF는 데이터를 CSV로 저장했을 때의 크기(GiB)다. Updates는 워크로드 시작 후 새로운 데이터를 어느 시점들에 삽입할지(v2에서는 삭제 연산도 포함) 기록한 파일이다. Updates 파일의 각 줄은 삽입 연산 하나이고, 그 연산의 예정 시각이 함께 적혀 있다. Factor tables는 Data set의 통계이다. 다음 단계인 Paramgen이 쿼리 파라미터를 고르는 데만 쓴다.

Paramgen은 쿼리에 넣을 파라미터를 고르는 프로그램이다. Factor tables를 입력으로 받고 Query parameters 파일들을 출력한다. Query parameters는 쿼리 종류마다 파일이 하나씩 있고, 각 행이 한 번 실행할 때 넣을 파라미터 값 한 세트다. Driver는 읽기 연산을 데이터베이스에 요청할 때마다 이 파일에서 다음 행을 꺼내 쿼리에 넣는다.

Benchmark driver는 Query parameters와 Updates를 받아서 실제 테스트 대상인 System under test (SUT)에 연산을 보내는 프로그램이다. SUT는 PostgreSQL 같은 실제 DBMS를 뜻한다. Driver는 처음에 thread_count (읽기 스레드 수), TCR (Time Compression Ratio), SF (Scale Factor) 등의 설정값을 받고 이에 따라 SUT에 연산들을 보낸다.

벤치마크는 세 종류의 연산이 있다. IC (Interactive Complex read), IS (Interactive Short read), IU (Interactive Update)이다. Updates는 파일 하나가 아니라 여러 파일로 나뉘어 있는데, 그 파일 하나하나를 update stream이라고 부른다. 각 파일 안의 IU 연산은 예정 시각 순서로 정렬되어 있다. Driver는 update stream 마다 스레드 1개씩을 붙여서 IU를 수행하게 한다. Datagen이 Updates를 만드니까 Datagen의 설정에 따라 update stream의 개수가 정해진다. 또한 Driver 설정에 따라 어떤 IU 종류를 실행하지 않을 수도 있다. 그러면 해당 종류만 담긴 stream은 아예 실행되지 않는다.

Driver 저장소에는 LDBC가 정한 SF 별 빈도 파일이 있다. 빈도 파일에는 해당 SF 값에 대해서 update_interleave 및 LdbcQuery1_freq, ... , LdbcQuery14_freq의 값이 얼마인지 적혀있다. update_interleave는 해당 SF에 대해서 Updates 연산들의 평균 간격이 얼마인지를 나타낸다. LdbcQuery1_freq, ... , LdbcQuery14_freq는 IC 쿼리 14개에 대해서 각각의 빈도값이 얼마인지를 나타낸다. IC 쿼리들마다 실행 간격은 $\text{update interleave} \times freq_i$ 로 정해진다. 이 간격들은 driver가 받은 설정 값인 TCR 값에 따라 조정될 수 있다. TCR이 1이면 기본 간격을 그대로 사용하고 만약 이보다 작아지면 간격은 줄어든다. TCR은 Updates의 예정 시각과 읽기 쿼리들의 예정 시각 모두에 영향을 준다.

Driver는 인자로 받은 thread_count 크기 만큼의 읽기 스레드풀을 사용한다. 그리고 스레드풀에 쿼리를 넣어줄 분배 스레드를 운영한다. 위에서 본 것처럼 SF 값과 TCR 값에 따라 IC 쿼리들의 예정 시각이 정해진다. 분배 스레드는 예정 시각에 도달하지 않았어도 스레드풀에 쿼리들을 순서대로 넣고, 스레드풀 안에 있는 스레드들은 쿼리들의 예정 시각까지 기다렸다가 실행한다. IC 쿼리가 수행된 후 나오는 결과값을 가지고 같은 스레드에서 IS 쿼리들을 실행한다. 즉 스레드풀에 들어가는 쿼리 종류는 IC뿐이고 IS는 스레드가 알아서 수행한다.

![LDBC_SNB_interactive_2.png](https://minseok127.github.io/docs/데이터베이스/벤치마크/LDBC_SNB_interactive_2.png)

위 그림은 벤치마크의 스키마를 도식화한 것이다. 벤치마크 공식 문서에 나와있다. 크게 static, dynamic으로 구분된다. static은 워크로드 도중 삽입되지 않는 것들이고, dynamic은 워크로드 도중 삽입될 수 있는 것들이다. 벤치마크 v2에서는 삭제 연산도 추가되기에 dynamic은 워크로드 도중 삭제될 수 있는 대상들이기도 하다. 상자 모양은 정점 종류이고 끝이 검은색으로 차있는 화살표는 간선 종류이다. 끝이 비어있는 화살표는 상속을 의미한다. 예를 들어 정점 종류인 City, Country, Continent는 Place의 한 종류라는 것이다. 주의할 건 상속이라는 건 foreign key와 다른 개념이다. 예를 들어 Message를 상속 받는 Post는 Message의 속성들을 그대로 이어받으면서 자기만의 속성들을 추가하는 식이다.

Static 영역의 정점 종류들을 알아보자. Place는 장소이다. City (도시), Country (나라), Continent (대륙)은 Place의 속성들을 상속받는다. Organisation은 조직이다. University (대학), Company (회사)는 Organisation의 속성들을 상속 받는다. Tag는 글이나 관심사에 붙는 주제이다. TagClass는 여러 Tag를 묶는 범주이다. TagClass끼리도 상위·하위 분류 관계가 있다.

Dynamic 영역의 정점 종류들을 알아보자. Person은 소셜 네트워크 사용자이다. Forum은 글이 올라가는 공간이다. Message는 사용자가 쓴 글을 공통적으로 나타내는 것이다. Post와 Comment는 Message의 속성들을 상속 받는다. Post는 Forum에 직접 올린 글이고, Comment는 Post나 Comment에 단 글이다.

간선들을 보면 출발과 도착 지점에 숫자가 달려있다. 이를 cardinality라고 부른다. 간선 하나에 대해 한 정점 종류의 정점 하나가 반대편 종류의 정점과 이어질 수 있는 개수를 나타낸다. 예를 들어 $A \rightarrow B$라고 할 때, A쪽에 붙은 숫자는 B 하나당 A가 몇 개인지이다. 반대로 B쪽에 붙은 숫자는 A 하나당 B가 몇 개인지 이다. $1$은 정확히 1개, $0..1$은 없거나 하나, $0..\ast$은 제한 없음, $1..\ast$은 1개 이상을 뜻한다.
