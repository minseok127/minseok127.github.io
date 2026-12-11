---
layout: default
title: TPC-DS
parent: 벤치마크
nav_order: 2
---

# TPC-DS

---

TPC는 협회 이름 Transaction Processing Performance Council의 약자이다. DS는 Decision Support의 약자이다. TPC-C는 OLTP 워크로드만을 대상으로 하고 TPC-H는 OLAP 워크로드만을 대상으로 한다. 반면 TPC-DS는 OLAP 구간 사이에 ETL을 모방한 구간 추가되어 있다. TPC-DS 벤치마크를 구성하는 단계들을 보자. 순서를 나타내면 다음과 같다.

1. Database Load Test
2. Power Test
3. Throughput Test 1
4. Data Maintenance Test 1
5. Throughput Test 2
6. Data Maintenance Test 2

Database Load Test 이전에 dsdgen (data generator)이 data set을 빌드한다. 크기는 SF (scale factor)를 기준으로 정한다. SF 1은 1GiB를 의미한다. 또 다른 데이터로 refresh data라는 것을 만든다. 이건 data maintenance 단계에서 넣거나 지울 데이터이다. Data maintenance 단계는 OLAP 구간 이후에 ETL을 모방한 구간이다. OLTP와 다르게 짧은 트랜잭션이 동시에 발생하는게 아니라, 대량의 데이터를 일괄적으로 삽입 혹은 삭제하는 구간이다.

Database Load Test는 dsdgen이 만든 data set을 데이터베이스에 넣는 단계이다. Power Test는 동시에 1개의 스레드가 1개의 쿼리만 처리할 때 시스템 전체를 얼마나 잘 쓰는 지를 보기 위한 단계이다. Throughput Test는 여러 스레드가 동시에 쿼리를 처리할 때를 보기 위한 단계이다. Data Maintenance Test는 읽기 스레드가 모두 끝난 후에 refresh data를 데이터베이스에 반영하는 단계이다.

벤치마크는 Sq라는 값을 받는데 이건 query stream의 수를 뜻한다. 쿼리 스트림은 하나의 스레드가 수행하는 읽기 쿼리들의 묶음이다. dsqgen (query generator)은 Database Load Test가 끝난 시점을 seed로 하여 $2 Sq + 1$개의 쿼리 스트림 파일을 생성한다. 벤치마크는 99개의 쿼리 템플릿을 가지고 있고, dsqgen은 쿼리 스트림마다 이 99개의 템플릿들을 서로 다른 순서로 나열시켜서 저장한다. 즉 $2 Sq + 1$개의 쿼리 스트림 파일이 있는데, 1개는 Power Test에서 사용하고 나머지는 워크로드의 Throughput Test 구간 2개에서 나눠서 사용한다. 테스트에서는 각 스레드마다 쿼리 스트림 1개씩을 담당하는 식이다.

Sq 값은 refresh data를 만드는 데도 사용된다. Refresh data는 Sq개의 묶음으로 구성된다. Refresh run 하나는 이 묶음 하나에 들어있는 데이터들만 다룬다. Refresh run에는 삽입 함수 7개와 삭제 함수 4개가 들어있다. 이 함수들은 Refresh data를 데이터베이스가 인식할 수 있는 형태로 변환하고 데이터베이스에 삽입 및 삭제 요청을 보내는데 쓰인다. Refresh run은 Data Maintenance Test 단계에서 수행된다. Refresh run에서는 삭제가 모두 수행된 후에 삽입이 시작되어야 한다. 그리고 run 하나는 한 번에 하나씩만 수행되어야 한다. 즉 여러 refresh 데이터 묶음이 동시에 데이터베이스에 적용되면 안된다. 다만 하나의 run안에서는 여러 스레드가 동시에 사용될 수 있다. 이때 스레드 수는 벤치마크를 수행하는 쪽이 결정한다. 여러 스레드가 하나의 run을 수행할 때에도 삭제가 전부 끝난 후에 삽입이 시작되는 것은 지켜져야 한다.

Database Load Test가 끝나면 쿼리 스트림 1개를 가지고 Power Test를 수행한다. 그리고 Throughput Test에서 Sq개의 스레드들이 각각 쿼리 스트림을 잡고 워크로드를 수행한다. 그리고 Data Maintenance Test 1이 시작하는데 주의할 점은 $Sq/2$개의 묶음만 데이터베이스에 반영한다. 5번에서는 다시 Throughput Test를 하는데 주의할 점은 3번에서 했던 쿼리 스트림과 다른 스트림들을 사용한다. 그리고 6번에서도 다시 Data Maintenance Test를 하는데 이때 4번에서 사용하지 않고 남은 $Sq/2$개의 묶음을 사용한다. 6번까지 수행되면 벤치마크가 종료된다.

스키마는 7개의 fact 테이블들과 17개의 dimension 테이블들로 구성된다. Fact 테이블은 Store_Sales, Store_Returns, Catalog_Sales, Catalog_Returns, Web_Sales, Web_Returns, Inventory로 구성된다. Fact 테이블들은 여러 dimension 테이블들을 참조한다. 서로 다른 fact 테이블들이 같은 dimension 테이블을 참조할 수도 있다. Dimension 테이블들은 크게 세 가지 종류로 구분된다. 첫 번째는 Static이다. 이 종류는 데이터베이스 로드 이후로 변하지 않는 테이블들이다. 두 번째는 Historical이다. 이건 변경 사항을 기존 행에 덮어씌우는게 아니라 아예 새로운 행을 생성해서 이전 기록을 그대로 볼 수 있게 하는 것이다. 세 번째는 Non-Historical이다. 이건 기존 행에 변경 사항을 덮어씌워서 이전 값을 못 보게 되는 경우이다.
