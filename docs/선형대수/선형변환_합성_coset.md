---
layout: default
title: 선형변환의 합성과 coset
parent: 선형대수
nav_order: 43
---

# 선형변환의 합성과 coset

---

### 질문

- $W$를 $N(S)$의 coset이 어떻게 구성하는가
- $N(S)$의 coset과 $Im(T)$의 관계에 따라 합성이 어떤 영향을 받는가

---

벡터공간 $V,W,X$와 선형변환 $T : V \rightarrow W$, $S : W \rightarrow X$, $S \circ T : V \rightarrow X$에 대해서 $N(S)$에 대한 coset이 $W$를 어떻게 구성하는지 알아보자. $\vec{w}_0 + N(S)$는 어떤 벡터 $\vec{w}_0 \in W$를 대표원으로 가지는 coset이다. $S(\vec{w}_0) = S(\vec{w})$를 만족하는 임의의 벡터 $\vec{w} \in W$에 대해서 다음 조건문이 참이다.

$$
S(\vec{w}_0) = S(\vec{w}) \implies S(\vec{w} - \vec{w}_0) = \vec{0}_X \implies \vec{w} - \vec{w}_0 \in N(S) 
$$

반대로 $\vec{w} - \vec{w}_0 \in N(S)$를 만족하는 임의의 벡터 $\vec{w} \in W$에 대해서 다음 조건문이 참이다.

$$
\vec{w} - \vec{w}_0 \in N(S) \implies S(\vec{w} - \vec{w}_0) = \vec{0}_X \implies S(\vec{w}_0) = S(\vec{w})
$$

 $\vec{w} - \vec{w}_0 \in N(S) \iff \vec{w} \in \vec{w}_0 + N(S)$이다. 따라서 필요충분조건이 성립한다.

$$
S(\vec{w}_0) = S(\vec{w}) \iff \vec{w} \in \vec{w}_0 + N(S)
$$

[coset]({% link docs/선형대수/coset.md %}) 페이지는 $\mathbb{R}^n$을 가정하지 않았기 때문에 일반적인 벡터공간에서도 성립한다. 페이지의 내용을 정리해보자. 모든 벡터들은 저마다 어떤 coset에 속한다. 서로 다른 coset들은 원소가 겹치지 않는다. coset에 속한 모든 원소들은 해당 coset의 대표원이 될 수 있다. 그리고 위에서 본 것처럼 같은 $N(S)$에 대한 coset에 속한 모든 벡터들은 선형변환 후 같은 벡터가 된다. 반대로 서로 다른 coset에 속한 벡터들은 변환 후 서로 다른 벡터가 된다.

coset의 대표원 $\vec{w}$에 대해서, $Im(T) \cap \vec{w} + N(S) \neq \emptyset$인 것은 $\vec{t} \in Im(T) \land \vec{t} \in \vec{w} + N(S)$가 존재한다는 것과 같다. 이건 대표원 $\vec{w}$가 어떤 $\vec{n} \in N(S)$에 대해 $\vec{w} = \vec{t} - \vec{n}$으로 표현되는 것과 같다. 따라서 $\vec{w} \in Im(T) + N(S)$이다. 반대로 $\vec{w} \in Im(T) + N(S)$가 참이면 $\vec{t} \in Im(T), \vec{n} \in N(S)$에 대해 $\vec{w} = \vec{t} + \vec{n}$으로 나타낼 수 있다. $\vec{t} = \vec{w} - \vec{n}$이기 때문에 $\vec{t} \in Im(T) \land \vec{t} \in \vec{w} + N(S)$이다. 즉 $Im(T) \cap \vec{w} + N(S) \neq \emptyset$이다. 따라서 다음 필요충분조건이 성립한다.

$$
Im(T) \cap \vec{w} + N(S) \neq \emptyset \iff \vec{w} \in Im(T) + N(S)
$$

$\vec{w}$는 coset의 대표원이다. 그리고 coset에 속한 모든 벡터는 대표원이 될 수 있으므로 필요충분조건의 대상이 될 수 있다. 따라서 coset에 $Im(T)$의 원소가 존재하는 것은 coset 내의 모든 벡터가 $Im(T) + N(S)$에 속한다는 것과 같다. 반대로 coset에 $Im(T)$의 원소가 존재하지 않는 것은 coset 내의 모든 벡터가 $Im(T) + N(S)$에 속하지 않는 것과 같다. 그리고 $\vec{t} \in Im(T) \land \vec{t} \in \vec{w} + N(S)$이기 때문에 coset에 속하는 벡터를 $Im(T) + N(S)$ 형태로 나타냈을 때 사용되는 $\vec{t} \in Im(T)$는 같은 coset에 속한다.

$Im(T)$의 원소가 존재하는 coset의 대표원을 $\vec{t} \in Im(T)$로 하면 coset의 모든 벡터들이 $\vec{t} + N(S)$ 형태로 표현된다. $\vec{t} \in Im(T) \cap N(S)$이면 $\vec{t} \in N(S)$인 것이기에 coset은 $N(S)$와 같다. $\vec{t} \in Im(T) \setminus N(S)$인 경우는 어떨까?

[부분공간끼리의 연산]({% link docs/선형대수/부분공간_연산.md %}) 페이지에 따르면 $Im(T) \setminus N(S)$에 속하는 벡터와 $N(S) \setminus Im(T)$에 속하는 벡터를 더한 것은 $Im(T) \cup N(S)$ 밖에 존재한다. 따라서 $\vec{t}$에 $\vec{n} \in N(S) \setminus Im(T)$를 더하면 coset에는 속하지만 $Im(T)$에는 속하지 않는다. 그러나 $\vec{n} \in Im(T) \cap N(S)$를 더하면 $\vec{n} \in Im(T)$이기에 coset에 속하면서 $Im(T)$에도 속한다.

어떤 $\vec{t} \in Im(T) \setminus N(S)$를 대표원으로 갖는 $\vec{t} + N(S)$를 생각해보자. 그리고 사상 $P: N(S) \rightarrow \vec{t} + N(S)$를 생각해보자. 대응 관계는 $P(\vec{n}) = \vec{t} + \vec{n}$이다. 임의의 두 벡터 $\vec{n}_1, \vec{n}_2 \in N(S)$에 대해 다음 조건문이 참이다.

$$
\vec{t} + \vec{n}_1 = \vec{t} + \vec{n}_2 \implies \vec{n}_1 = \vec{n_2}
$$

단사 조건을 만족한다. 이번엔 전사인지 알아보자. 공역과 치역이 같으면 전사인 것과 필요충분조건이다. 사상의 공역은 $\vec{t} + N(S)$이다. 그리고 모든 $\vec{n} \in N(S)$에 $\vec{t}$를 더한 것이 치역이다. 둘이 같으므로 사상은 전사이다. 즉 $P$는 전단사이다.

$Im(T) \cap N(S) = K$라고 하자. $N(S)$는 $K$와 $N(S) \setminus K$로 나뉜다. 따라서 어떤 $\vec{t} \in Im(T) \setminus N(S)$를 대표원으로 갖는 coset을 $\vec{t} + K$와 $\vec{t} + (N(S) \setminus K)$로 나눌 수 있다. 위에서 본 것처럼 사상 $P: N(S) \rightarrow \vec{t} + N(S)$는 전단사이다. 그리고 $P$를 $K$와 $N(S) \setminus K$에 적용하면 대응되는 치역은 $\vec{t} + K$, $\vec{t} + (N(S) \setminus K)$이다. 즉 coset을 나눈 두 집합의 크기는 각각 $K$와 $N(S) \setminus K$의 크기와 같다.

$Im(T)$의 원소가 존재하는 coset을 생각해보자. 그리고 coset에 속하는 벡터 $\vec{w}$와 $Im(T) \cap \vec{w} + N(S)$에 속하는 벡터 $\vec{t}$를 생각해보자. 위에서 본 것처럼 모든 $\vec{w}$는 $Im(T) + N(S)$ 형태로 분해된다. 그리고 여기서 사용되는 $Im(T)$의 벡터는 같은 coset에 속한다. 모든 $\vec{t}$들은 coset의 대표원이 될 수 있으므로 각각이 동일한 벡터를 표현하는 분해에 사용될 수 있다. 따라서 $\vec{w}$를 $Im(T) + N(S)$ 형태로 표현할 수 있는 방법의 개수는 $Im(T) \cap \vec{w} + N(S)$의 크기와 같다. 그리고 이건 위에서 본 것처럼 $Im(T) \cap N(S) = K$의 크기이다.

![선형변환_합성_coset.png](https://minseok127.github.io/docs/선형대수/선형변환_합성_coset.png)

지금까지 내용은 위 그림으로 요약할 수 있다. 이번에는 [선형변환의 합성과 단사]({% link docs/선형대수/선형변환_합성_단사.md %}) 페이지의 명제를 coset의 관점에서 보자. $S^\prime$은 $S$와 대응 관계는 같으나 정의역이 $Im(T)$인 선형변환이다.

$$
Im(T) \cap N(S) = \set{\vec{0}_W} \iff S^\prime \text{이 단사}
$$

위에서 본 것처럼 $Im(T)$와 겹치는 원소가 존재하는 coset들에 대해서, $Im(T) \cap N(S)$ 크기가 각 coset에서 $Im(T)$에 속하는 원소 개수를 정한다. 그런데 교집합에 $\vec{0}_W$만 존재하면 $S^\prime$의 정의역 원소를 포함하는 coset은 정의역 원소를 정확히 하나만 가진다. 서로 다른 coset의 벡터들은 다른 벡터로 변환되므로, 이는 $S^\prime$이 단사인 것과 같다. 

이번에는 [선형변환의 합성과 전사]({% link docs/선형대수/선형변환_합성_전사.md %}) 페이지의 명제를 coset의 관점에서 보자.

$$
Im(T) + N(S) = W \iff Im(S \circ T) = Im(S)
$$

$Im(T)$와 겹치는 coset의 모든 벡터는 선형변환 후 $Im(S \circ T)$에 속한다. 그런데 $Im(T) + N(S) = W$인 것은 $W$의 모든 coset에 $Im(T)$와 겹치는 원소가 존재하는 것과 같다. $W$의 모든 coset을 변환한 것은 $Im(S)$이므로, $Im(S \circ T) = Im(S)$이다.

위의 두 조건이 참이라고 하자. 이건 $W$의 모든 벡터들은 $Im(T) + N(S)$ 형태로 표현될 수 있는데, 교집합의 크기가 1이므로 분해 방법이 유일하다는 것이다. 즉 $W = Im(T) \oplus N(S)$이다.
