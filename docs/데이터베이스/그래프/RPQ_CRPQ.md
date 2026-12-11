---
layout: default
title: RPQ와 CRPQ
parent: 그래프
nav_order: 3
---

# RPQ와 CRPQ

---

RPQ (Regular Path Query), CRPQ (Conjunctive Regular Path Query)는 그래프 모델에서 사용되는 쿼리 종류들이다. 여기서 말하는 Regular는 정규 표현식 (Regular Expression)을 뜻한다. RPQ는 하나의 정규 표현식을 통과해야 한다. CRPQ는 여러 정규 표현식을 AND로 연결한 조건(Conjunction)을 통과해야 한다.

데이터 그래프 $G = (V, E, L)$는 데이터베이스에 저장된 실제 데이터 값들로 구성된다. $V$는 데이터베이스에 저장된 정점들의 집합이다. $E$는 데이터베이스에 저장된 간선들의 집합이다. $L$은 $V \cup E$의 원소를 입력으로 받고 대응되는 label을 반환하는 함수이다. 

경로 (path)는 간선들의 나열이다. 예를 들어 $V$에 속한 정점들 $v_0, ... , v_k$를 간선들로 이어붙이면 $v_0 \rightarrow .... \rightarrow v_k$형태로 되는데, 각각의 $\rightarrow$는 $E$에 속하는 간선이다. 이러한 경로 $p$를 인자로 받는 함수 $\lambda(p)$는 해당 경로를 구성하는 간선들의 label을 이어 붙인 문자열을 반환한다.

RPQ는 정규 표현식 $\rho$ 하나를 받는다. $\mathcal{L}(\rho)$는 정규 표현식을 만족하는 문자열의 집합이다. RPQ의 결과에 들어가는 것은 정점 쌍이다. 데이터 그래프의 모든 정점 쌍들 중 조건을 만족하는 것들이 결과로 들어간다. 조건은 두 정점을 연결하는 어떤 경로에 대해, 이를 구성하는 간선들의 label을 이어 붙인 문자열이 정규 표현식을 만족하는 지이다. 수식으로 정리하면 다음과 같다.

$$
\mathrm{RPQ}_{\rho}(G) = \{\, (a, b) \in V \times V \mid \exists\, p \text{ from } a \text{ to } b,\ \lambda(p) \in \mathcal{L}(\rho) \,\}
$$

이때 출발 정점에서 도착 정점까지 경로가 여러 개일 수 있다. 그러나 두 정점을 연결하는 모든 경로가 정규 표현식을 통과할 필요는 없다. 즉 적어도 하나의 경로만 통과하면 된다. 결과 테이블의 column은 정점 2개(출발, 도착)이고 row는 조건을 만족한 실제 정점 데이터값들이다.

CRPQ는 먼저 쿼리 그래프 $Q = (V_q, E_q, L_q)$를 정의한다. 데이터 그래프와 다르게 쿼리 그래프는 $V_q$에 실제 정점 데이터를 담는게 아니라 쿼리를 적을 때 사용한 정점 변수들을 담는다. $E_q$는 데이터 그래프처럼 간선 집합을 나타내는게 아니라, 두 정점 변수 및 이들의 경로에 대한 $\lambda(p)$가 만족해야 하는 정규 표현식을 묶은 게 하나의 원소로 들어간다. 이러한 묶음을 RPQ atom이라고 부른다. $L_q$는 정점 변수들에 대응되는 label을 반환하는 함수이다. 예를 들어 쿼리 그래프는 다음과 같이 구성된다.

$$
\begin{aligned}
V_q = \set{x,y} \\
E_q = \set{x \underset{\rho_1}{\rightarrow} y, x \underset{\rho_2}{\rightarrow} y} \\
L_q(x) = label_1, L_q(y) = label_2
\end{aligned}
$$

쿼리에서 사용된 정점 변수가 $x,y$ 두 개이다. 그리고 쿼리가 만족해야하는 RPQ atom도 2개이다. 참고로 위처럼 서로 다른 RPQ atom들의 출발 정점 변수와 도착 정점 변수가 같아도 된다. 이들은 화살표 밑의 정규 표현식 $\rho_1, \rho_2$로 구분된다. $L_q$는 $V_q$의 원소를 인자로 받고, 그에 대응되는 label을 반환한다.

쿼리 그래프가 정의되었으면 $V_q$의 모든 변수들에 데이터 그래프의 실제 정점 데이터들을 대입한다. 경우의 수는 $\lvert V \rvert^{\lvert V_q \rvert}$이고, 각각의 경우에 대해서 두 가지 조건을 확인한다. 첫 번째 조건은 대입된 정점 데이터들의 label들이 대응되는 정점 변수들의 $L_q$값들과 같은 지이다. 두 번째 조건은 대입된 정점 데이터들이 $E_q$의 모든 RPQ atom들을 통과하는 지이다. 수식으로 정리하면 다음과 같다.

$$
\begin{aligned}
\mathrm{CRPQ}(Q) = \{\, f : V_q \to V \mid
\forall u \in V_q:\ L_q(u) = L(f(u)),  \forall (x \xrightarrow{\rho} y) \in E_q:\ (f(x), f(y)) \in \mathrm{RPQ}_{\rho}(G) \,\}
\end{aligned}
$$

사상 $f : V_q \rightarrow V$ 하나는 모든 정점 변수들에 실제 정점 데이터 값들을 대입한 경우 하나이다. 예를 들어 $f(x)$는 정점 변수 $x$에 실제 정점 데이터 값을 대입한 것이다. 두 조건을 모두 만족하는 사상(모든 정점 변수들에 실제 정점 데이터들을 대입한 경우)들이 결과로 들어간다. 결과 테이블은 $\lvert V_q \rvert$개의 column들로 구성되고, row는 정점 변수들에 실제 정점 데이터를 대입한 경우들이다.

참고로 CRPQ의 조건 2는 RPQ atom들의 JOIN으로 생각할 수 있다. 위에서 본 것처럼 RPQ atom의 결과 하나는 column이 2개인 테이블 하나이다. 만약 두 테이블이 겹치는 정점 변수가 없다면 Cartesian product가 된다. 만약 하나의 정점 변수만 겹친다면 해당 정점 변수 값이 같은 행끼리만 이어붙인다. 만약 두 정점 변수가 모두 겹친다면 두 정점 변수 값이 같은 행끼리만 이어붙인다. 수식으로 정리하면 다음과 같다.

$$
\mathrm{CRPQ}(Q) = \sigma_{\text{label}}\Big( \bowtie_{(x \xrightarrow{\rho} y) \in E_q} \mathrm{RPQ}_{\rho}(G)[x, y] \Big)
$$

$\mathrm{RPQ_{\rho}}(G)[x,y]$의 $[x,y]$는 출발 정점 변수와 도착 정점 변수 column에 이름을 붙인 것이다. 예를 들어  $\mathrm{RPQ_\rho}(G)[x,y]$와 $\mathrm{RPQ_\rho}(G)[y,z]$를 JOIN할 경우, 첫 번째 RPQ atom의 도착 정점 column과 두 번째 RPQ atom의 출발 정점 column의 이름이 $y$로 같으므로 JOIN의 기준이 된다. 이렇게 모든 RPQ atom의 결과들을 JOIN한 결과는 조건 2만 만족한 상황이다. 따라서 JOIN 결과의 각 행들에 대해 쿼리에서 요구한 정점 변수들의 label과 해당 row의 정점 데이터 label들이 일치하는지 검사하는 필터링 $\sigma_{\text{label}}$을 적용하면 조건 1까지 확인하는 것이다.
