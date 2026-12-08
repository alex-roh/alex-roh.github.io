---
title: "[ENAI607] Lecture 12 — 머신러닝 기초: 선형회귀와 경사하강법"
description: "feature와 데이터 행렬, 최소제곱 해(normal equation), LinearRegression 클래스, 경사하강법과 수렴 그래프를 코드로 완성하는 Python 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
  - numpy
  - machine-learning
series: "ENAI607 Python Programming"
seriesOrder: 12
---

집의 넓이, 방 개수, 도심까지의 거리로 집값을 예측하고 싶다. 이미 팔린 집 20채의 자료가 있으면, 이 자료로 "넓이가 1 늘면 값이 얼마나 오르는가"를 직선(또는 평면)으로 배울 수 있다. 이것이 **선형 회귀**(linear regression)다. 수업에서는 이 계산을 NumPy 몇 줄과 `LinearRegression` 클래스 하나로 구현했고, 같은 문제를 **경사하강법**(gradient descent)으로 다시 풀었다.

이 글은 용어(feature, 데이터 행렬)에서 시작해 점 3개로 손 계산을 하고, 그 계산을 일반 코드로 옮긴 뒤, 교수님의 클래스와 같은 이름(`is_fitted`, `fit`, `predict`, `get_params`)으로 클래스를 완성한다. 이후 경사하강법 클래스와 수렴 그래프까지 다룬 다음 예시 문제 8개를 푼다. 이 단원은 이론 유도보다 **코드**가 중심이다. 그래서 식은 코드에 필요한 만큼만 쓴다.

**읽는 순서:** 처음이면 1–11절을 순서대로 읽는다. 시간이 없으면 0절의 코드 조각을 보고 12절의 문제를 직접 써 본다. 13절에는 자주 틀리는 부분을 모았다.

모든 `python` 블록은 import를 포함해 단독으로 실행되는 코드다. `text` 블록은 실행 결과나 문제의 뼈대(skeleton)다. 난수는 `np.random.seed(0)`처럼 seed를 고정해 같은 출력이 나온다. 출력은 Python 3.14, NumPy 2.5, Matplotlib 3.11에서 실제로 실행한 결과다. 그래프 코드는 `plt.show()`를 포함한다.

## 빠른 목차 — 작업과 용어로 찾기

| 찾는 작업 / 용어 | 바로가기 |
| --- | --- |
| 바로 복사할 코드 조각 | [0. 핵심 요약표](#quick-reference) |
| feature, feature vector, 데이터 행렬 `(n, d)` | [1. 용어와 데이터 행렬](#terms) |
| supervised / unsupervised, regression / classification | [2. 학습의 종류](#kinds) |
| `y = wᵀx`, dummy feature `x0 = 1`, 열 `ones` 붙이기 | [3. 선형 모델과 편향 열](#model) |
| 점 3개로 손 계산 | [4. 손 계산 예제](#by-hand) |
| normal equation, `solve`, `inv`, `lstsq`, `pinv` | [5. 최소제곱 해를 구하는 네 가지 방법](#closed-form) |
| `LinearRegression`, `is_fitted`, 예외 | [6. LinearRegression 클래스](#class) |
| `y = 3x + 10 + noise` 데모, 그래프 | [7. 데모와 그림](#demo) |
| MSE, R² | [8. 오차 재기](#metrics) |
| gradient, 학습률 `alpha`, 반복 | [9. 경사하강법](#gd) |
| `GradientDescent` 클래스, 수렴 실패 예외 | [10. GradientDescent 클래스](#gd-class) |
| gradient norm 그래프, 파라미터 경로 | [11. 수렴 추적](#trace) |
| 예시 문제 8개와 답 | [12. 예시 문제와 답 코드](#problems) |
| 오류·실수 표 | [13. 흔한 실수](#pitfalls) |

<a id="quick-reference"></a>

## 0. 핵심 요약표 — 복사해서 쓰는 코드

아래는 **한 파일로 실행되는** 요약이다. 각 줄 옆에 shape를 적었다. 변수 이름은 수업 슬라이드를 따른다(`d_mat`, `y_vec`, `x_mat`, `w`).

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
dlen = 20
x_vec = np.linspace(0, 10, dlen)                         # (20,)
d_mat = x_vec.reshape((dlen, 1))                         # (20, 1)  n=20, d=1
y_vec = 3 * x_vec + 10 + np.sqrt(5) * np.random.randn(dlen)   # (20,)

# 1) bias(편향) 열 붙이기
nrows = d_mat.shape[0]
x_mat = np.hstack((np.ones((nrows, 1)), d_mat))          # (20, 2)

# 2) closed form 학습: (XᵀX) w = Xᵀy
w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)    # (2,)  [절편, 기울기]

# 3) 예측
y_pred = x_mat @ w                                       # (20,)

# 4) MSE와 R²
mse = np.mean((y_vec - y_pred) ** 2)
r2 = 1 - np.sum((y_vec - y_pred) ** 2) / np.sum((y_vec - y_vec.mean()) ** 2)

# 5) 경사하강법 (tolerance는 gradient norm 기준)
alpha, tol, max_iter = 0.001, 1e-3, 20000
w_gd = np.zeros(x_mat.shape[1])                          # (2,)
norms = []
for it in range(1, max_iter + 1):
    grad = -2 * x_mat.T @ (y_vec - x_mat @ w_gd)         # (2,)
    norms.append(np.linalg.norm(grad))
    if norms[-1] < tol:
        break
    w_gd = w_gd - alpha * grad
else:
    raise RuntimeError('No convergence within the iteration limits.')

print('closed form :', w)
print('gradient    :', w_gd, 'iterations =', it)
print(f'MSE = {mse:.4f}, R2 = {r2:.4f}')

# 6) 데이터 + 적합선 그래프
plt.figure()
plt.plot(x_vec, y_vec, 'o', label='data')
plt.plot(x_vec, y_pred, 'r--', label='fitted line')
plt.title('Linear regression')
plt.xlabel('x')
plt.ylabel('y')
plt.legend()
plt.savefig('summary_fit.png')
plt.show()

# 7) gradient norm 그래프
plt.figure()
plt.semilogy(norms)
plt.title('Gradient norm')
plt.xlabel('iteration')
plt.ylabel('norm of gradient')
plt.savefig('summary_norm.png')
plt.show()
```

```text
closed form : [12.54452801  2.74570857]
gradient    : [12.54443459  2.74572233] iterations = 1110
MSE = 3.0185, R2 = 0.9583
```

| 작업 | 코드 | 결과 shape |
| --- | --- | --- |
| bias 열 붙이기 | `np.hstack((np.ones((n, 1)), d_mat))` | `(n, d+1)` |
| 학습 | `np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)` | `(d+1,)` |
| 예측 | `x_mat @ w` | `(n,)` |
| 기울기 벡터 | `-2 * x_mat.T @ (y_vec - x_mat @ w)` | `(d+1,)` |
| 갱신 | `w = w - alpha * grad` | `(d+1,)` |
| 종료 조건 | `np.linalg.norm(grad) < tol` 또는 반복 상한 | 숫자 |
| 학습 전 호출 | `raise RuntimeError('...')` | 예외 |

> **특히 기억:** `d_mat`는 `(n, d)`이고 `x_mat`은 `(n, d+1)`이다. `w`는 `(d+1,)`이며 `w[0]`이 절편이다. 곱은 `*`가 아니라 `@`다. 모든 학습 계산은 `x_mat`(열 `ones` 포함)로 하고, 예측에도 같은 방식으로 열을 붙인다.

<a id="terms"></a>

## 1. 용어와 데이터 행렬 — feature, feature vector, `(n, d)`

**Feature**(특징, attribute라고도 한다)는 데이터 한 건을 설명하는 하나의 값이다. 사람이라면 키, 나이, 소득이 feature다. 숫자로 표현되는 **numeric** feature와 `{단일, 기혼, 이혼}`처럼 기호 중 하나인 **categorical** feature가 있다. 이 단원의 회귀는 numeric feature를 쓴다.

데이터 한 건의 feature를 모아 열벡터로 쓴 것이 **feature vector**다. feature가 $d$개면 $d$ 차원이다. 데이터가 $n$건이면 feature vector들을 **행**으로 쌓아 **데이터 행렬**(data matrix)을 만든다.

$$
\text{d\_mat} \in \mathbb{R}^{n \times d}, \qquad \text{행 } i = \text{i번째 데이터의 feature vector}
$$

코드에서는 행이 데이터, 열이 feature다. 이 방향을 틀리는 실수가 가장 많다.

```python
import numpy as np

# 사람 4명: 열은 [키(cm), 나이]
d_mat = np.array([[170., 25.],
                  [160., 31.],
                  [182., 40.],
                  [175., 22.]])            # (4, 2)  n=4, d=2
y_vec = np.array([65., 52., 80., 70.])     # (4,)    몸무게(kg)

n, d = d_mat.shape
print('n =', n, ', d =', d)
print('data item 1 :', d_mat[1])           # (2,)  한 사람의 feature vector
print('all heights :', d_mat[:, 0])        # (4,)  한 feature의 전체 값
```

```text
n = 4 , d = 2
data item 1 : [160.  31.]
all heights : [170. 160. 182. 175.]
```

<a id="kinds"></a>

## 2. 학습의 종류 — supervised와 unsupervised, regression과 classification

- **Supervised learning**(지도학습): feature vector $x$로 목표값 $y$(target, response)를 예측한다. 정답 $y$가 붙은 훈련 데이터 $(x_i, y_i)$로 관계를 배운 뒤, 훈련에 없던 새 $x$의 $y$를 예측한다.
- **Unsupervised learning**(비지도학습): $y$가 없다. feature vector 사이의 구조를 찾는다. 예: 비슷한 것끼리 묶는 clustering.
- **Regression**(회귀): $y$가 실수다. 예: 집값, 몸무게. 이 단원의 주제다.
- **Classification**(분류): $y$가 범주다. 예: 암이다 / 아니다.

코드에서 구분하려면 `y_vec`의 성격을 본다. 실수 배열이면 회귀다.

<a id="model"></a>

## 3. 선형 모델과 편향 열 — `y = wᵀx`, dummy feature `x0 = 1`

**선형 회귀**는 $y$를 feature의 선형 결합으로 모델링한다.

$$
y \approx w_0 + w_1 x_1 + \cdots + w_d x_d
$$

절편 $w_0$를 따로 두면 식이 둘로 갈라진다. 그래서 항상 1인 **dummy feature** $x_0 = 1$을 맨 앞에 붙인다. 그러면 하나의 식이 된다.

$$
y \approx w^\top x, \qquad x = [1, x_1, \ldots, x_d]^\top, \quad w = [w_0, w_1, \ldots, w_d]^\top
$$

데이터 행렬에서는 **1로 채운 열**을 맨 앞에 붙인다.

```python
import numpy as np

d_mat = np.array([[170., 25.],
                  [160., 31.],
                  [182., 40.]])                      # (3, 2)
nrows, ncols = d_mat.shape
x_mat = np.hstack((np.ones((nrows, 1)), d_mat))      # (3, 3)
print(x_mat)
print(x_mat.shape)
```

```text
[[  1. 170.  25.]
 [  1. 160.  31.]
 [  1. 182.  40.]]
(3, 3)
```

- `np.ones((nrows, 1))`: 인자는 shape **튜플**이다. `np.ones(nrows, 1)`은 오류다.
- `np.hstack`: 가로로 붙인다. 두 배열의 행 수가 같아야 한다.
- 이 1열이 있어서 `w[0]`이 절편이 된다. 1열을 잊으면 직선이 원점을 지나게 강제된다.

모델은 근사다. 관계가 정확히 직선이 아닐 수 있고, 모델에 없는 feature가 있을 수 있고, 측정 오차도 있다. 그래서 실제 데이터는 $y = w^\top x + \text{noise}$로 생각한다.

<a id="by-hand"></a>

## 4. 손 계산 예제 — 점 3개

점 $(0,1), (1,3), (2,4)$에 직선 $y = w_0 + w_1 x$를 맞춘다.

$$
X = \begin{bmatrix}1&0\\1&1\\1&2\end{bmatrix}\ (3\times 2), \qquad y = \begin{bmatrix}1\\3\\4\end{bmatrix}\ (3,)
$$

**목표**는 예측 $Xw$가 실제 $y$에 가장 가깝게 하는 $w$를 찾는 것이다. 가깝다는 기준은 **MSE**(mean squared error, 오차 제곱의 평균)다.

$$
\text{MSE}(w) = \frac{1}{n}\,\lVert y - Xw \rVert^2
$$

MSE가 최소인 $w$는 **normal equation**(정규방정식)을 푼 해다.

$$
(X^\top X)\, w = X^\top y
$$

손으로 계산한다.

$$
X^\top X = \begin{bmatrix}3&3\\3&5\end{bmatrix}\ (2\times 2), \qquad X^\top y = \begin{bmatrix}8\\11\end{bmatrix}\ (2,)
$$

연립방정식 $3w_0 + 3w_1 = 8$, $3w_0 + 5w_1 = 11$에서 $2w_1 = 3$이므로 $w_1 = 1.5$, $w_0 = 8/3 - 1.5 \approx 1.1667$이다. 코드로 확인한다.

```python
import numpy as np

x_vec = np.array([0., 1., 2.])                       # (3,)
y_vec = np.array([1., 3., 4.])                       # (3,)
x_mat = np.column_stack((np.ones(3), x_vec))         # (3, 2)

xtx = x_mat.T @ x_mat                                # (2, 2)
xty = x_mat.T @ y_vec                                # (2,)
print('X^T X =\n', xtx)
print('X^T y =', xty)

w = np.linalg.solve(xtx, xty)                        # (2,)
print('w =', w)
print('prediction =', x_mat @ w)                     # (3,)
print('residual   =', y_vec - x_mat @ w)             # (3,) 실제 - 예측
```

```text
X^T X =
 [[3. 3.]
 [3. 5.]]
X^T y = [ 8. 11.]
w = [1.16666667 1.5       ]
prediction = [1.16666667 2.66666667 4.16666667]
residual   = [-0.16666667  0.33333333 -0.16666667]
```

잔차(residual)의 합은 0이다. 절편이 있는 최소제곱의 성질이다.

<a id="closed-form"></a>

## 5. 최소제곱 해를 구하는 네 가지 방법

normal equation의 해 $w = (X^\top X)^{-1} X^\top y$를 계산하는 방법이 여럿이다. 결과는 같고 비용과 안정성이 다르다.

| 방법 | 코드 | 비고 |
| --- | --- | --- |
| `solve` | `np.linalg.solve(X.T @ X, X.T @ y)` | 수업에서 쓴 방법. 역행렬을 만들지 않는다 |
| `inv` | `np.linalg.inv(X.T @ X) @ (X.T @ y)` | 식 그대로지만 더 비싸고 덜 안정적이다 |
| `lstsq` | `np.linalg.lstsq(X, y, rcond=None)[0]` | $X$를 직접 받아 푼다. 안정적이다 |
| `pinv` | `np.linalg.pinv(X) @ y` | 의사역행렬. 열이 종속이어도 해를 준다 |

```python
import numpy as np

np.random.seed(1)
x_mat = np.hstack((np.ones((6, 1)), np.random.randn(6, 2)))   # (6, 3)
y_vec = x_mat @ np.array([1., 2., -1.]) + 0.1 * np.random.randn(6)   # (6,)

w1 = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)   # (3,)
w2 = np.linalg.inv(x_mat.T @ x_mat) @ (x_mat.T @ y_vec)  # (3,)
w3 = np.linalg.lstsq(x_mat, y_vec, rcond=None)[0]        # (3,)
w4 = np.linalg.pinv(x_mat) @ y_vec                       # (3,)

print(w1)
print(np.allclose(w1, w2), np.allclose(w1, w3), np.allclose(w1, w4))
```

```text
[ 0.94870069  1.96984448 -1.04265102]
True True True
```

`solve`는 $X^\top X$가 역행렬을 가질 때(열이 서로 독립일 때)만 쓸 수 있다. 같은 feature를 두 번 넣으면 `LinAlgError: Singular matrix`가 난다. 이때는 `lstsq`나 `pinv`를 쓴다. 시험에서 특별한 말이 없으면 슬라이드대로 `solve`를 쓴다.

<a id="class"></a>

## 6. LinearRegression 클래스 — `is_fitted`와 예외

교수님의 공개 인터페이스는 세 개다.

- `fit(d_mat, y_vec)`: 훈련. 파라미터를 객체에 저장한다.
- `get_params()`: 파라미터 벡터를 돌려준다. 학습 전이면 예외.
- `predict(d_mat)`: 새 데이터의 예측값을 돌려준다. 학습 전이면 예외.

핵심은 `is_fitted`라는 **상태 변수**다. 생성자에서 `False`로 두고, `fit`이 성공하면 `True`로 바꾼다. 나머지 메서드는 맨 앞에서 이 값을 검사한다. 교수님은 `RuntimeError`를 썼다.

```python
import numpy as np

class LinearRegression:
    def __init__(self):
        self.is_fitted = False # True if the model has been fitted

    def fit(self, d_mat, y_vec):
        # number of rows and columns in the training data
        (nrows, ncols) = d_mat.shape
        # augmenting the data matrix with the ones column
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        # calculating the model parameters (weight vector)
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        # now the model is fitted
        self.is_fitted = True

    def get_params(self):
        if not self.is_fitted: # model must be fitted first
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted: # model must be fitted first
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        # prediction using the linear model
        return x_mat @ self.w

# --- test ---
model = LinearRegression()
try:
    model.predict(np.array([[4.0]]))          # 학습 전에 호출
except RuntimeError as err:
    print('error:', err)

d_mat = np.array([[0.], [1.], [2.], [3.]])    # (4, 1)
y_vec = np.array([10., 13., 16., 19.])        # (4,)
model.fit(d_mat, y_vec)
print('is_fitted =', model.is_fitted)
print('params    =', model.get_params())      # [절편, 기울기]
print('predict   =', model.predict(np.array([[4.0], [5.0]])))   # (2,)
```

```text
error: Model has to be trained first by calling the fit() method
is_fitted = True
params    = [10.  3.]
predict   = [22. 25.]
```

- `predict`에 넘기는 `d_mat`는 항상 **2차원** `(n, d)`다. 한 점이어도 `np.array([[4.0]])`로 `(1, 1)`을 만든다. `np.array([4.0])`은 `(1,)`이라 `d_mat.shape`를 두 변수에 풀 수 없다.
- 예측에도 훈련 때와 같은 방식으로 1열을 붙인다.
- `fit` 안에서 `self.w`와 `self.is_fitted`에 값을 넣는다. 지역 변수 `w`에만 넣으면 객체에 남지 않는다.
- 입력을 검사해야 하는 문제에서는 `ValueError`를 직접 `raise`한다(문제 1).

<a id="demo"></a>

## 7. 데모 — `y = 3x + 10 + noise`

슬라이드의 1차원 예제다. 참값 기울기 $a=3$, 절편 $b=10$, 잡음 분산 5로 점 20개를 만든 뒤 직선을 맞춘다. 잡음은 표준편차 $\sqrt{5}$를 곱한 `randn`이다. 분산이 아니라 **표준편차**를 곱한다.

```python
import numpy as np
import matplotlib.pyplot as plt

class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        self.is_fitted = True

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        return x_mat @ self.w

np.random.seed(0)
dlen = 20                                   # number of data points
a = 3                                       # line true slope
b = 10                                      # line true intercept
var = 5                                     # noise variance
std = np.sqrt(var)                          # noise standard deviation
x_vec = np.linspace(0, 10, dlen)            # (20,)
d_mat = x_vec.reshape((dlen, 1))            # (20, 1) data matrix
y_vec = a * x_vec + b + std * np.random.randn(dlen)   # (20,)

linreg = LinearRegression()
linreg.fit(d_mat, y_vec)
print(f'The model parameters: {linreg.get_params()}')
y_pred = linreg.predict(d_mat)              # (20,)

plt.plot(x_vec, y_vec, 'o', x_vec, y_pred, 'r--')
plt.title('1D linear regression')
plt.xlabel('x')
plt.ylabel('y')
plt.savefig('demo_fit.png')
plt.show()
```

```text
The model parameters: [12.54452801  2.74570857]
```

`w[0]`은 참값 10, `w[1]`은 참값 3에 가깝다. 잡음 때문에 정확히 같지는 않다. seed를 바꾸면 값이 바뀐다.

한 줄 `plt.plot(x_vec, y_vec, 'o', x_vec, y_pred, 'r--')`는 점(`'o'`)과 빨간 점선(`'r--'`)을 한 번에 그린다. `x_vec`는 정렬되어 있어서 선이 자연스럽게 이어진다.

<a id="metrics"></a>

## 8. 오차 재기 — MSE와 R²

- **MSE** $=\frac{1}{n}\sum (y_i - \hat y_i)^2$. 작을수록 좋다. 코드: `np.mean((y_vec - y_pred) ** 2)`.
- **R²** $= 1 - \dfrac{\sum (y_i-\hat y_i)^2}{\sum (y_i-\bar y)^2}$. 1에 가까울수록 모델이 변동을 잘 설명한다. 평균만 예측하면 0이다.

```python
import numpy as np

def mse(y_true, y_pred):
    return np.mean((y_true - y_pred) ** 2)

def r2_score(y_true, y_pred):
    ss_res = np.sum((y_true - y_pred) ** 2)
    ss_tot = np.sum((y_true - np.mean(y_true)) ** 2)
    return 1 - ss_res / ss_tot

y_true = np.array([1., 3., 4.])                 # (3,)
y_pred = np.array([1.1667, 2.6667, 4.1667])     # (3,)  4절의 예측
print(f'MSE = {mse(y_true, y_pred):.4f}')
print(f'R2  = {r2_score(y_true, y_pred):.4f}')
print(f'R2 of mean predictor = {r2_score(y_true, np.full(3, y_true.mean())):.4f}')
```

```text
MSE = 0.0556
R2  = 0.9643
R2 of mean predictor = 0.0000
```

<a id="gd"></a>

## 9. 경사하강법 — 반복해서 내려간다

closed form은 $X^\top X$를 풀어야 한다. feature 수 $d$가 아주 크면 비싸다. **경사하강법**(gradient descent, GD)은 해를 한 번에 구하지 않고 **조금씩 개선**한다.

- 시작: $w$를 영벡터로 둔다(수업의 초기값).
- 매 반복: 현재 위치의 **기울기**(gradient)를 구하고, 그 **반대 방향**으로 $\alpha$만큼 움직인다.
- 끝: 변화가 충분히 작아지거나 반복 상한에 닿으면 멈춘다.

수업의 손실은 제곱 오차의 합이라서 기울기에 $1/n$이 없다.

$$
\nabla = -2\,X^\top (y - Xw), \qquad w \leftarrow w - \alpha \nabla
$$

- `grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w)`: shape `(d+1,)`.
- **학습률**(learning rate, step size) $\alpha$: 한 걸음의 크기. 실험으로 정한다. 너무 작으면 느리고, 너무 크면 튀다가 **발산**한다.
- 기울기는 가장 가파르게 **오르는** 방향이다. 최소화하므로 **빼서** 움직인다. 부호를 `+`로 쓰면 최대화다.

4절의 점 3개에서 한 걸음을 직접 보자. $w=0$이면 $\nabla = -2X^\top y = [-16, -22]$이다. $\alpha = 0.05$이면 $w = [0.8, 1.1]$이 된다.

```python
import numpy as np

x_mat = np.array([[1., 0.], [1., 1.], [1., 2.]])    # (3, 2)
y_vec = np.array([1., 3., 4.])                      # (3,)

w = np.zeros(2)                                     # (2,)
grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w)       # (2,)
print('gradient =', grad_vec)
w = w - 0.05 * grad_vec
print('after one step w =', w)

# 계속 반복: gradient norm이 작아지면 멈춘다
alpha, tol, max_iter = 0.05, 1e-6, 10000
w = np.zeros(2)
for it in range(1, max_iter + 1):
    grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w)
    if np.linalg.norm(grad_vec) < tol:
        break
    w = w - alpha * grad_vec
print('iterations =', it)
print('w =', w, '(closed form: 1.1667, 1.5)')
```

```text
gradient = [-16. -22.]
after one step w = [0.8 1.1]
iterations = 135
w = [1.16666621 1.50000033] (closed form: 1.1667, 1.5)
```

**종료 조건은 두 가지**를 알아 둔다.

1. 수업 코드: 직전 $w$와의 **상대 변화**가 작다. `np.linalg.norm(w_new - w_old) / max(1, np.linalg.norm(w_old)) < tolerance`. 분모에 `max(1, ...)`를 둔 이유는 $w$의 크기가 매우 작을 때 나눗셈이 값을 키워 버리는 것을 막기 위해서다.
2. 기울기의 크기: `np.linalg.norm(grad_vec) < tol`. 최소점에서는 기울기가 0이다.

둘 다 **반복 상한** `max_iter`와 함께 쓴다. 수렴하지 않아도 코드가 끝나게 하기 위해서다. 상한에 닿으면 예외를 낸다.

<a id="gd-class"></a>

## 10. GradientDescent 클래스

`fit` 하나만 다르고 `get_params`, `predict`는 `LinearRegression`과 같다. 생성자가 세 인자를 더 받는다.

```python
import numpy as np

class GradientDescent:
    def __init__(self, tolerance, step_size, max_iter):
        self.is_fitted = False # True if the model has been fitted
        self.tolerance = tolerance # convergence indicator
        self.step_size = step_size # gradient descent step size
        self.max_iter = max_iter # maximum number of allowed iterations

    def fit(self, d_mat, y_vec):
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        w_old = np.zeros(ncols + 1) # initial parameter values
        iters = 0 # number of iterations

        while iters <= self.max_iter:
            iters += 1 # one more iteration
            grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w_old)   # gradient
            w_new = w_old - self.step_size * grad_vec           # update
            # relative difference
            rdiff = np.linalg.norm(w_new - w_old) / max(1, np.linalg.norm(w_old))
            if rdiff < self.tolerance:
                break # done with iterations
            w_old = w_new # update for the next iteration
        if iters > self.max_iter: # check if converged
            raise RuntimeError('No convergence within the iteration limits.')
        self.w = w_new # saving resulting parameter values
        self.iters = iters # (추가) 실제 반복 횟수를 보고 싶을 때
        self.is_fitted = True # now the model is fitted

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        return x_mat @ self.w

# --- test: 7절과 같은 데이터 ---
np.random.seed(0)
dlen = 20
x_vec = np.linspace(0, 10, dlen)                          # (20,)
d_mat = x_vec.reshape((dlen, 1))                          # (20, 1)
y_vec = 3 * x_vec + 10 + np.sqrt(5) * np.random.randn(dlen)   # (20,)

linreg = GradientDescent(1e-4, 0.001, 1000)
linreg.fit(d_mat, y_vec)
print(f'The model parameters: {linreg.get_params()}')
print('iterations =', linreg.iters)

# 수렴하지 못하는 설정: 반복 상한 5
try:
    GradientDescent(1e-4, 0.001, 5).fit(d_mat, y_vec)
except RuntimeError as err:
    print('error:', err)
```

```text
The model parameters: [12.42755181  2.76293782]
iterations = 436
error: No convergence within the iteration limits.
```

- `w_old`, `w_new` 두 변수로 이전 값과 새 값을 비교한다.
- `while` 루프를 `break`로 빠져나온 경우와 상한에 걸려 끝난 경우를 `iters > self.max_iter`로 구분한다.
- 슬라이드에서는 같은 설정(`1e-4`, `0.001`, `1000`)으로 반복 횟수 433, 추정값 `3.05`, `10.09`가 나왔다. 잡음이 다르면 값도 달라진다.
- 걸음 크기가 너무 크면 발산한다. 기울기 크기가 점점 커지고 `inf`와 `nan`이 나온다. 이 경우도 결국 반복 상한에 걸려 예외가 난다.

<a id="trace"></a>

## 11. 수렴 추적 — gradient norm과 파라미터 경로

교수님은 매 반복의 기울기 크기를 리스트에 모아 그렸다. 시작은 크고 빠르게 줄어든다. 또 파라미터 공간 $(w_0, w_1)$에서 $[0,0]$에서 출발해 참값에 다가가는 경로를 그렸다. 경로는 처음에 지그재그하다가 작은 걸음으로 수렴한다. 두 그림의 코드는 아래와 같다.

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
dlen = 20
x_vec = np.linspace(0, 10, dlen)                          # (20,)
d_mat = x_vec.reshape((dlen, 1))                          # (20, 1)
y_vec = 3 * x_vec + 10 + np.sqrt(5) * np.random.randn(dlen)   # (20,)
x_mat = np.hstack((np.ones((dlen, 1)), d_mat))            # (20, 2)

alpha, tol, max_iter = 0.001, 1e-3, 20000
w = np.zeros(2)                                           # (2,)
norm_list = []                                            # gradient norm 기록
path = [w.copy()]                                         # 파라미터 경로 기록
for it in range(1, max_iter + 1):
    grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w)
    norm_list.append(np.linalg.norm(grad_vec))
    if norm_list[-1] < tol:
        break
    w = w - alpha * grad_vec
    path.append(w.copy())          # copy: 같은 배열 객체를 반복 저장하지 않게
path = np.array(path)                                     # (iterations, 2)
print('iterations =', it, ', path shape =', path.shape)
print('final w =', w)

plt.figure()
plt.semilogy(norm_list)
plt.title('Norm of the gradient')
plt.xlabel('iteration')
plt.ylabel('||gradient||')
plt.savefig('trace_norm.png')
plt.show()

plt.figure()
plt.plot(path[:, 0], path[:, 1], '.-', label='GD path')
plt.plot(path[0, 0], path[0, 1], 'go', label='start')
plt.plot(10, 3, 'ro', label='true (b=10, a=3)')
plt.title('Path in parameter space')
plt.xlabel('w0 (intercept b)')
plt.ylabel('w1 (slope a)')
plt.legend()
plt.savefig('trace_path.png')
plt.show()
```

```text
iterations = 1110 , path shape = (1110, 2)
final w = [12.54443459  2.74572233]
```

- `norm_list`는 반복마다 `append`한다. 그리기 직전에 `plt.plot(norm_list)`로 넘기면 된다. 값이 여러 자릿수에 걸쳐 줄어들 때는 `plt.semilogy`가 보기 좋다.
- 경로를 모을 때 `path.append(w)`만 쓰면 같은 객체가 들어갈 수 있다. 위 코드는 `w = w - ...`가 새 배열을 만들어서 안전하지만, 제자리 연산(`w -= ...`)을 쓰면 `w.copy()`가 필요하다.

<a id="problems"></a>

## 12. 예시 문제와 답 코드

문제는 교수님의 시험 스타일(영어 지문, 한국어 힌트)로 썼다. 각 답은 단독 실행 프로그램이며 출력이 바로 아래에 있다.

### 문제 1. LinearRegression을 처음부터 작성하기

**Problem.** Write a class `LinearRegression` from scratch using NumPy only. The constructor sets `is_fitted` to `False`. `fit(d_mat, y_vec)` adds a column of ones, solves the normal equations, stores the weights in `self.w` and sets `is_fitted` to `True`. If `d_mat` is not two-dimensional or `y_vec` has the wrong length, raise `ValueError`. `get_params()` and `predict(d_mat)` must raise `RuntimeError` if the model has not been fitted. Test the class on `y = 2 + 3 x1 - x2`.

**힌트.** `d_mat.ndim`과 `len(y_vec) == d_mat.shape[0]`를 검사한다. 학습 전 예외는 `is_fitted`로 판단한다. 새 데이터의 열 수가 맞는지도 `predict`에서 확인하면 안전하다.

```python
import numpy as np

class LinearRegression:
    def __init__(self):
        self.is_fitted = False
        self.w = None

    def fit(self, d_mat, y_vec):
        d_mat = np.asarray(d_mat, dtype=float)
        y_vec = np.asarray(y_vec, dtype=float)
        if d_mat.ndim != 2:
            raise ValueError('d_mat must be two-dimensional')
        if y_vec.ndim != 1 or len(y_vec) != d_mat.shape[0]:
            raise ValueError('y_vec must have one value per row of d_mat')
        nrows = d_mat.shape[0]
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))      # (n, d+1)
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)   # (d+1,)
        self.n_features = d_mat.shape[1]
        self.is_fitted = True

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        d_mat = np.asarray(d_mat, dtype=float)
        if d_mat.ndim != 2 or d_mat.shape[1] != self.n_features:
            raise ValueError('d_mat must have shape (n, %d)' % self.n_features)
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w

# --- tests ---
model = LinearRegression()
print('is_fitted before fit:', model.is_fitted)
for call in (lambda: model.predict([[1.0, 2.0]]), lambda: model.get_params()):
    try:
        call()
    except RuntimeError as err:
        print('RuntimeError:', err)

d_mat = np.array([[0., 0.], [1., 0.], [0., 1.], [1., 1.], [2., 3.]])   # (5, 2)
y_vec = 2 + 3 * d_mat[:, 0] - d_mat[:, 1]                              # (5,)
model.fit(d_mat, y_vec)
print('is_fitted after fit :', model.is_fitted)
print('weights =', np.round(model.get_params(), 4))
print('predict =', np.round(model.predict([[4., 1.], [0., 5.]]), 4))

try:
    model.fit(np.array([1., 2., 3.]), np.array([1., 2., 3.]))
except ValueError as err:
    print('ValueError:', err)
```

```text
is_fitted before fit: False
RuntimeError: Model has to be trained first by calling the fit() method
RuntimeError: Model has to be trained first by calling the fit() method
is_fitted after fit : True
weights = [ 2.  3. -1.]
predict = [13. -3.]
ValueError: d_mat must be two-dimensional
```

### 문제 2. 빠진 `fit` 채우기 (skeleton)

**Problem.** The class below is given with the method `fit` missing. Complete `fit` so that the output of the test code is correct. Do not change the other methods.

**힌트.** 슬라이드의 `fit`과 같다. 1열을 붙이고, `solve`로 `self.w`를 구하고, 마지막에 `self.is_fitted = True`를 쓴다.

```text
import numpy as np

class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        pass   # TODO: complete this method

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first')
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w
```

```python
import numpy as np

class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        # ---- 채운 부분 ----
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))              # (n, d+1)
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)   # (d+1,)
        self.is_fitted = True
        # -------------------

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first')
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w

d_mat = np.array([[1.], [2.], [3.], [4.], [5.]])     # (5, 1)
y_vec = np.array([3.1, 4.9, 7.2, 8.8, 11.0])         # (5,)
model = LinearRegression()
model.fit(d_mat, y_vec)
print('weights :', np.round(model.get_params(), 4))
print('predict :', np.round(model.predict(np.array([[6.], [7.]])), 4))
```

```text
weights : [1.09 1.97]
predict : [12.91 14.88]
```

### 문제 3. 빠진 `predict`, `get_params`, `score` 채우기

**Problem.** The class below has a working `fit`. Implement `get_params`, `predict` and `score(d_mat, y_vec)`. `score` returns the mean squared error of the predictions. The methods `get_params` and `predict` must raise `RuntimeError` before the model is fitted.

**힌트.** `predict`에서 `fit`과 같은 방식으로 1열을 붙인다. `score`는 `predict`를 재사용한다.

```text
class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        self.is_fitted = True

    def get_params(self):
        pass   # TODO

    def predict(self, d_mat):
        pass   # TODO

    def score(self, d_mat, y_vec):
        pass   # TODO: mean squared error
```

```python
import numpy as np

class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        self.is_fitted = True

    # ---- 채운 부분 ----
    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first')
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))     # (n, d+1)
        return x_mat @ self.w                                        # (n,)

    def score(self, d_mat, y_vec):
        y_pred = self.predict(d_mat)                                 # (n,)
        return np.mean((y_vec - y_pred) ** 2)
    # -------------------

np.random.seed(3)
d_mat = np.random.rand(30, 1) * 10                    # (30, 1)
y_vec = 5 - 2 * d_mat[:, 0] + np.random.randn(30)     # (30,)
d_train, y_train = d_mat[:20], y_vec[:20]             # (20, 1), (20,)
d_test, y_test = d_mat[20:], y_vec[20:]               # (10, 1), (10,)

model = LinearRegression()
try:
    model.score(d_test, y_test)
except RuntimeError as err:
    print('RuntimeError:', err)
model.fit(d_train, y_train)
print('weights    :', np.round(model.get_params(), 4))
print(f'train MSE  : {model.score(d_train, y_train):.4f}')
print(f'test  MSE  : {model.score(d_test, y_test):.4f}')
```

```text
RuntimeError: Model has to be trained first
weights    : [ 4.781  -2.0586]
train MSE  : 0.9747
test  MSE  : 2.0126
```

### 문제 4. 경사하강법을 구현하고 closed form과 비교하기

**Problem.** Implement gradient descent for linear regression. Start from the zero vector and stop when the norm of the gradient is smaller than `tolerance`. If the number of iterations exceeds `max_iter`, raise `RuntimeError`. Fit the data generated from `y = 3x + 10 + noise`, compare the result with the closed-form solution, and plot the norm of the gradient against the iteration number.

**힌트.** 기울기는 `-2 * x_mat.T @ (y_vec - x_mat @ w)`다. 매 반복의 norm을 리스트에 모은다. 비교는 `np.allclose(..., atol=...)`을 쓴다.

```python
import numpy as np
import matplotlib.pyplot as plt

class GradientDescent:
    def __init__(self, tolerance, step_size, max_iter):
        self.is_fitted = False
        self.tolerance = tolerance
        self.step_size = step_size
        self.max_iter = max_iter
        self.norms = []                                   # gradient norm history

    def fit(self, d_mat, y_vec):
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))   # (n, d+1)
        w = np.zeros(ncols + 1)                           # (d+1,)
        self.norms = []
        for iters in range(1, self.max_iter + 1):
            grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w)       # (d+1,)
            self.norms.append(np.linalg.norm(grad_vec))
            if self.norms[-1] < self.tolerance:
                self.w = w
                self.iters = iters
                self.is_fitted = True
                return
            w = w - self.step_size * grad_vec
        raise RuntimeError('No convergence within the iteration limits.')

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w

np.random.seed(0)
dlen = 20
x_vec = np.linspace(0, 10, dlen)                          # (20,)
d_mat = x_vec.reshape((dlen, 1))                          # (20, 1)
y_vec = 3 * x_vec + 10 + np.sqrt(5) * np.random.randn(dlen)   # (20,)

# closed form
x_mat = np.hstack((np.ones((dlen, 1)), d_mat))            # (20, 2)
w_exact = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)

# gradient descent
gd = GradientDescent(tolerance=1e-3, step_size=0.001, max_iter=20000)
gd.fit(d_mat, y_vec)
w_gd = gd.get_params()

print('closed form  :', np.round(w_exact, 4))
print('gradient desc:', np.round(w_gd, 4))
print('iterations   :', gd.iters)
print('close?       :', np.allclose(w_exact, w_gd, atol=1e-2))

plt.figure()
plt.semilogy(gd.norms)
plt.title('Norm of the gradient')
plt.xlabel('iteration')
plt.ylabel('||gradient||')
plt.savefig('problem4_norm.png')
plt.show()
```

```text
closed form  : [12.5445  2.7457]
gradient desc: [12.5444  2.7457]
iterations   : 1110
close?       : True
```

### 문제 5. 특성이 2개인 회귀

**Problem.** Generate `n = 50` samples with two features: `x1` uniform in `[0, 10]` and `x2` uniform in `[-5, 5]`. Let `y = 4 + 2 x1 - 1.5 x2 + noise` with noise standard deviation 0.5. Fit `LinearRegression`, print the estimated weights next to the true ones, compute R² on the training data and predict the response at `(x1, x2) = (3, 1)`.

**힌트.** `d_mat`는 `(50, 2)`다. 두 열을 `np.column_stack`으로 만든다. 가중치는 `[w0, w1, w2]` 세 개다.

```python
import numpy as np

class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        self.is_fitted = True

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w

np.random.seed(5)
n = 50
x1 = np.random.uniform(0, 10, n)                      # (50,)
x2 = np.random.uniform(-5, 5, n)                      # (50,)
d_mat = np.column_stack((x1, x2))                     # (50, 2)
w_true = np.array([4.0, 2.0, -1.5])                   # (3,)
y_vec = w_true[0] + d_mat @ w_true[1:] + 0.5 * np.random.randn(n)   # (50,)

model = LinearRegression()
model.fit(d_mat, y_vec)
w_est = model.get_params()                            # (3,)
print('true     :', w_true)
print('estimated:', np.round(w_est, 4))

y_pred = model.predict(d_mat)                         # (50,)
ss_res = np.sum((y_vec - y_pred) ** 2)
ss_tot = np.sum((y_vec - y_vec.mean()) ** 2)
print(f'R2 = {1 - ss_res / ss_tot:.4f}')

new_point = np.array([[3.0, 1.0]])                    # (1, 2)
print('prediction at (3, 1):', np.round(model.predict(new_point), 4))
print('by hand             :', round(w_est[0] + 3 * w_est[1] + 1 * w_est[2], 4))
```

```text
true     : [ 4.   2.  -1.5]
estimated: [ 4.1283  1.9835 -1.4725]
R2 = 0.9953
prediction at (3, 1): [8.6063]
by hand             : 8.6063
```

### 문제 6. 데이터, 참 직선, 적합 직선 그리기

**Problem.** Generate 30 points from `y = 3x + 10 + noise` (noise standard deviation 3) for `x` between 0 and 10. Fit the linear model and plot the data points, the true line and the fitted line in one figure. Add a title, axis labels and a legend, save the figure as `lecture12_fit.png`, and show it.

**힌트.** 중간고사 Q2처럼 `label=`을 주고 `plt.legend()`를 부른다. `savefig`는 `show`보다 먼저 호출한다.

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(11)
n = 30
x_vec = np.linspace(0, 10, n)                         # (30,)
d_mat = x_vec.reshape((n, 1))                         # (30, 1)
y_vec = 3 * x_vec + 10 + 3 * np.random.randn(n)       # (30,)

x_mat = np.hstack((np.ones((n, 1)), d_mat))           # (30, 2)
w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec) # (2,)
print(f'estimated intercept = {w[0]:.4f}, slope = {w[1]:.4f}')

x_line = np.linspace(0, 10, 100)                      # (100,)
true_line = 3 * x_line + 10                           # (100,)
fit_line = w[0] + w[1] * x_line                       # (100,)

plt.plot(x_vec, y_vec, 'o', label='data', color='gray')
plt.plot(x_line, true_line, label='true line', color='red')
plt.plot(x_line, fit_line, label='fitted line', color='blue', linestyle='--')
plt.title('Linear regression: true line vs fitted line')
plt.xlabel('x')
plt.ylabel('y')
plt.legend()
plt.savefig('lecture12_fit.png')
plt.show()
```

```text
estimated intercept = 9.0084, slope = 3.1842
```

### 문제 7. 학습률 실험 — 너무 크면 발산한다

**Problem.** Using the data of Problem 4, run gradient descent for exactly 200 iterations with step sizes 0.0005, 0.001, 0.002 and 0.003. For each step size print the final MSE and whether the iteration diverged. Plot the MSE against the iteration for the cases that did not diverge, with a legend.

**힌트.** 매 반복의 MSE를 기록한다. 값이 `1e12`를 넘으면 발산으로 보고 멈춘다. 안정 조건은 $\alpha < 1/\lambda_{\max}(X^\top X)$이고, 이 데이터에서는 약 0.0014다.

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(0)
dlen = 20
x_vec = np.linspace(0, 10, dlen)                          # (20,)
y_vec = 3 * x_vec + 10 + np.sqrt(5) * np.random.randn(dlen)   # (20,)
x_mat = np.column_stack((np.ones(dlen), x_vec))           # (20, 2)

print('largest eigenvalue of X^T X =', round(np.linalg.eigvalsh(x_mat.T @ x_mat).max(), 2))

plt.figure()
for alpha in [0.0005, 0.001, 0.002, 0.003]:
    w = np.zeros(2)                                       # (2,)
    mse_list = []
    diverged = False
    for it in range(200):
        residual = y_vec - x_mat @ w                      # (20,)
        mse_list.append(np.mean(residual ** 2))
        if mse_list[-1] > 1e12:                           # 값이 폭발하면 중단
            diverged = True
            break
        grad_vec = -2 * x_mat.T @ residual                # (2,)
        w = w - alpha * grad_vec
    if diverged:
        print(f'alpha = {alpha}: diverged at iteration {it}')
    else:
        print(f'alpha = {alpha}: final MSE = {mse_list[-1]:.4f}, w = {np.round(w, 3)}')
        plt.semilogy(mse_list, label=f'alpha = {alpha}')

plt.title('MSE during gradient descent')
plt.xlabel('iteration')
plt.ylabel('MSE')
plt.legend()
plt.savefig('problem7_alpha.png')
plt.show()
```

```text
largest eigenvalue of X^T X = 698.94
alpha = 0.0005: final MSE = 7.6580, w = [8.416 3.354]
alpha = 0.001: final MSE = 3.5784, w = [11.118  2.956]
alpha = 0.002: diverged at iteration 18
alpha = 0.003: diverged at iteration 10
```

작은 $\alpha$는 안전하지만 200번으로는 부족하다($\alpha=0.0005$는 MSE가 아직 높고 `w`가 참값 `[10, 3]`에서 멀다). $\alpha$가 클수록 빠르다가, 한계(약 0.0014)를 넘으면 발산한다.

### 문제 8. 다항 회귀 — feature를 늘려 곡선 맞추기

**Problem.** The data follow `y = 1 + 2x - 0.5 x^2 + noise`. Fit a straight line and a quadratic curve using the same `LinearRegression` class (the quadratic model uses the features `x` and `x^2`). Print the weights and the MSE of both models and plot the data with both fits.

**힌트.** 모델이 $w$에 대해 선형이면 feature가 $x^2$여도 선형 회귀다. `d_mat = np.column_stack((x_vec, x_vec ** 2))`로 `(n, 2)`를 만든다.

```python
import numpy as np
import matplotlib.pyplot as plt

class LinearRegression:
    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        (nrows, ncols) = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        self.is_fitted = True

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError('Model has to be trained first by '
                               + 'calling the fit() method')
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w

np.random.seed(8)
n = 40
x_vec = np.linspace(-3, 6, n)                             # (40,)
y_vec = 1 + 2 * x_vec - 0.5 * x_vec ** 2 + 0.5 * np.random.randn(n)   # (40,)

d_line = x_vec.reshape((n, 1))                            # (40, 1)
d_quad = np.column_stack((x_vec, x_vec ** 2))             # (40, 2)

line_model = LinearRegression()
line_model.fit(d_line, y_vec)
quad_model = LinearRegression()
quad_model.fit(d_quad, y_vec)

pred_line = line_model.predict(d_line)                    # (40,)
pred_quad = quad_model.predict(d_quad)                    # (40,)
print('line weights     :', np.round(line_model.get_params(), 4))
print('quadratic weights:', np.round(quad_model.get_params(), 4), '(true: 1, 2, -0.5)')
print(f'MSE line      = {np.mean((y_vec - pred_line) ** 2):.4f}')
print(f'MSE quadratic = {np.mean((y_vec - pred_quad) ** 2):.4f}')

plt.plot(x_vec, y_vec, 'o', label='data', color='gray')
plt.plot(x_vec, pred_line, label='straight line', color='blue', linestyle='--')
plt.plot(x_vec, pred_quad, label='quadratic', color='red')
plt.title('Polynomial regression with LinearRegression')
plt.xlabel('x')
plt.ylabel('y')
plt.legend()
plt.savefig('problem8_poly.png')
plt.show()
```

```text
line weights     : [-1.3796  0.48  ]
quadratic weights: [ 1.0832  2.0046 -0.5082] (true: 1, 2, -0.5)
MSE line      = 10.6774
MSE quadratic = 0.2926
```

<a id="pitfalls"></a>

## 13. 흔한 실수

| 증상 / 잘못된 코드 | 원인과 고치는 법 |
| --- | --- |
| `ValueError: not enough values to unpack` (`d_mat.shape`) | `d_mat`가 1차원 `(n,)`. `reshape((n, 1))`로 2차원 만들기 |
| 절편이 없는 직선이 나온다 | `np.ones` 열을 붙이지 않았다. `x_mat = np.hstack((np.ones((n,1)), d_mat))` |
| 예측만 1열을 안 붙였다 | `predict`에서도 같은 방식으로 붙인다. 안 그러면 shape 오류 |
| `np.ones(n, 1)` 오류 | shape는 튜플 `np.ones((n, 1))` |
| `x_mat.T * x_mat` | `*`는 원소별 곱. 행렬 곱은 `@` |
| `LinAlgError: Singular matrix` | 열이 서로 종속(같은 feature 두 번, 데이터 수 부족). `lstsq`/`pinv` 사용 또는 feature 점검 |
| `np.linalg.inv(...)`를 쓰라고 했는데 느리다/불안정 | 식은 같지만 `solve`가 더 낫다 |
| `fit` 후 `get_params`가 오류 | `self.is_fitted = True`를 빠뜨렸거나, `self.w` 대신 지역 `w`에 저장했다 |
| 학습 전에도 예측이 된다 | `predict` 맨 앞 `if not self.is_fitted: raise RuntimeError(...)` 누락 |
| 잡음이 예상보다 크다 | `std`가 아니라 분산을 곱했다. `np.sqrt(var) * np.random.randn(n)` |
| 경사하강법이 `inf`/`nan` | 학습률이 크다. 줄이거나 반복 중 값이 발산하는지 확인 |
| 경사하강법이 상한에서 예외 | 학습률이 너무 작거나 `tolerance`가 너무 작다. 값 조정 |
| 기울기 부호를 `+`로 갱신 | `w = w - alpha * grad_vec`. 최소화는 반대 방향 |
| 기울기의 `-2`를 빠뜨림 | 슬라이드는 제곱 오차 **합**의 기울기 `-2 * x_mat.T @ (y_vec - x_mat @ w)` |
| MSE에 `np.sum`을 씀 | 평균이므로 `np.mean`. 합은 SSE |
| 그래프 저장 이미지가 비어 있다 | `plt.savefig`를 `plt.show()` 앞에 둔다 |
| 경로 기록이 모두 같은 값 | 제자리 연산(`w -= ...`)이면 `path.append(w.copy())` |
