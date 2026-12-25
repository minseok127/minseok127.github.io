---
layout: default
title: ExtGraph
parent: 그래프
nav_order: 4
---

# ExtGraph

---

ExtGraph는 RDBMS의 테이블들로부터 그래프를 추출하는 것을 다룬 논문이다. 예를 들어 RDBMS에 다음과 같은 테이블들이 정의되어있고, 유저가 이를 기반으로 간선 정의를 한다고 치자.

![extgraph_1.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_1.png)

![extgraph_2.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_2.png)

간선은 튜플들간의 foreign key 관계를 기반한 JOIN 연산으로 만들 수 있다. 유저는 분석 쿼리를 보내기 전에 간선을 추출한다. 방법은 크게 두 가지로 나뉜다. 첫 번째는 추출 단계에서 필요한 모든 테이블을 JOIN함으로써 간선을 만들어두는 것이다. 두 번째는 추출 단계에서 간선 정의에 필요한 일부 테이블들만 JOIN하고, 이후 분석 쿼리에서 부분적인 JOIN 결과들로부터 간선을 탐색하는 것이다.

![extgraph_4.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_4.png)

위 그림은 첫 번째 방식에 해당하는 Ringo의 예시이다. Co-pur 간선 정의를 위해 필요한 모든 테이블을 JOIN한다. 그 결과 오른쪽처럼 $k^2 + m^2$개의 간선들이 나온다. 분석 쿼리에서는 오른쪽 간선 테이블을 기반으로 원하는 정점들의 연결을 파악한다.

![extgraph_5.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_5.png)

위 그림은 두 번째 방식에 해당하는 GraphGen이다. Ringo처럼 모든 테이블을 JOIN하는게 아니라 중간에 겹치는 지점에서 멈춘다. 저장된 테이블의 크기는 각각 $k + m$이다. 주의할 점으로 예시에서는 양쪽 테이블이 같은 테이블인 것처럼 보이지만, 간선 정의 방식에 따라 달라질 수 있다. 예시에서 사용된 Co-pur 간선 정의가 양쪽 대칭이기 때문에 같은 것처럼 보이는 것이다. 실제로는 저장되는 subquery가 여러 개가 될 수도 있고 크기가 저마다 다를 수 있다. 이후 분석 쿼리에서는 이웃 관계가 필요할 때 subquery를 탐색한다.

![extgraph_7.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_7.png)

ExtGraph의 문제 의식은 서로 다른 간선 정의들에서 반복되는 JOIN들이 있다는 것이다. 예를 들어 사용자가 Co-pur와 Same-pro 간선 정의를 둘 다 한다면 C와 SS의 JOIN이 4번 반복된다. 이에 대한 최적화로 두 가지 방법을 제시한다. 첫 번째는 Join Sharing by Outer Join (JS-OJ) 방식이다. 이전 방식들처럼 각각의 간선 정의마다 테이블을 따로 나타내지 말고, 공유되는 부분이 있는 간선 정의들을 하나의 JOIN 테이블로 구성하는 것이다. 두 번째는 Join Sharing by Materialized View (JS-MV) 방식이다. 이건 공유되는 부분을 Materialized View로 저장함으로써 반복되던 JOIN 계산을 한 번으로 줄이는 대신 I/O를 감수하는 것이다. 두 방식 모두 Ringo처럼 원본 데이터에서 그래프를 추출하는 단계에서 쓰인다.

![extgraph_jsoj1.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_jsoj1.png)

예를 들어 사용자가 Buy, Sell 간선 정의를 한다고 치자. 그러면 SS와 I의 JOIN이 공유된다. 이때 JS-OJ 방식은 두 간선 정의 테이블을 따로 만들지 않는다. 공유되는 JOIN은 inner join으로 만들고, 여기에 공유되지 않는 부분들을 left outer join으로 연결한다.

![extgraph_jsoj2.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_jsoj2.png)

위의 그림을 보면 공유되지 않는 부분에 outer join을 쓰는 이유가 드러난다. 주문 o0는 고객 칼럼이 NULL이라서 고객과는 매칭되지 않는다. 그러나 판매자와는 매칭된다. JS-OJ는 서로 다른 간선 정의를 하나의 테이블로 나타내는 기법이기에, 적어도 하나의 간선 정의에 매칭된다면 merged query에 남겨야한다. 따라서 outer join을 쓴다.

Buy, Sell 간선 정의를 합치는 예시에서는 left outer join을 해도 이전 단계에 비해 행의 수가 늘어나지 않았다. 따라서 간선 정의 개수에 비례해서 테이블 크기가 커지는 Ringo보다 크기와 연산 수에 대한 이점을 가질 수 있었다. 그런데 만약 left outer join을 할 때마다 행의 수가 늘어나면 어떨까? 다음 그림을 보자.

![extgraph_jsoj3.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_jsoj3.png)

Co-pur와 Same-pro 간선 정의를 하나의 테이블로 만든다고 치자. SS1의 어떤 주문 o1에 대해서 생각해보면, 결과 테이블에는 o1과 아이템이 같거나 프로모션이 같은 주문들이 연결되어야 한다. 그리고 이런 상황에서는 JOIN을 할 때마다 행의 수가 늘어난다. 밑의 그림을 보자.

![extgraph_jsoj4.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_jsoj4.png)

Co-pur 간선 정의를 위한 JOIN 과정에서 o1은 같은 아이템을 가진 모든 주문들과 연결된다. 즉 o1 하나가 JOIN 후에는 여러 행들이 된다. 그 다음 Same-pro 간선 정의를 위한 JOIN에서도 이전에 생성된 각각의 행들에 대해서 같은 프로모션을 가진 모든 주문들이 연결된다. 즉 하나의 행이 JOIN을 할 때마다 개수가 지수적으로 늘어난다. 이 경우 간선 정의 수에 비례해서 개수가 선형적으로 늘어나는 Ringo에 비해 크기가 커지고, 이에 따라 JOIN이 처리하는 행의 수가 커질 수 있다.

![extgraph_jsmv1.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_jsmv1.png)

![extgraph_jsmv2.png](https://minseok127.github.io/docs/데이터베이스/그래프/extgraph_jsmv2.png)

JS-MV는 중복되는 JOIN을 Materialized View로 저장함으로써, 반복되는 JOIN 연산 비용을 I/O 비용으로 대체한 기법이다. 따라서 view가 자주 재사용되지 않으면 I/O 비용 때문에 Ringo보다 오히려 느려질 수 있다. 행의 수는 Ringo와 마찬가지로 간선 정의 수에 비례해서 선형적으로 늘어난다. 논문에서는 비용을 추정해서 공유되는 JOIN마다 JS-OJ와 JS-MV 중 어떤 기법을 쓸 지, 아니면 그냥 Ringo를 쓸 지 정한다. 
