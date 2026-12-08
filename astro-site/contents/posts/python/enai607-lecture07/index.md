---
title: "[ENAI607] Lecture 07 — 알고리즘 복잡도, 재귀, 분할 정복, 정렬과 탐색"
description: "big-O, 재귀와 메모이제이션, 빠른 거듭제곱, merge sort와 insertion sort, 선형·이진 탐색을 예제와 전체 답 코드로 정리한 Python 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
series: "ENAI607 Python Programming"
seriesOrder: 7
---

배열 안에 같은 값이 있는지 확인하고, 12 × 7을 덧셈과 시프트만으로 계산하고, 100만 개의 값을 정렬하고, 정렬된 목록에서 값을 찾고 싶다. 같은 문제도 푸는 방법에 따라 걸리는 시간이 수천 배 차이 난다. 이번 강의는 그 차이를 **복잡도(complexity)** 로 재는 법과, 그 차이를 만드는 대표 기법인 **재귀(recursion)**, **분할 정복(divide and conquer)**, **반복(iteration)** 을 다룬다.

이 글은 가장 작은 예제에서 출발해 교수님의 슬라이드 코드(이름과 스타일 그대로)를 실행 가능한 형태로 정리한다. 그다음 HW7의 코딩 문제 다섯 개와, 뼈대 코드의 빈 메서드를 채우는 형태의 변형 문제를 전체 답 코드로 푼다. 코드는 숫자 하나만 바꿔도 다시 짤 수 있도록 **기저 조건, 구간의 포함 여부, 복잡도** 세 가지에 초점을 둔다.

**읽는 순서:** 처음이면 1–7절로 개념을 익히고 8절에서 문제를 푼다. 시험 중에 코드만 찾는다면 0절 표와 아래 목차를 쓴다. 9절은 자주 하는 실수 표다.

`python` 블록은 모두 독립 실행 파일이고, 바로 아래 `text` 블록이 실제 출력이다. 코드는 Python 3.14에서 실행해 확인했다. 8.4의 시간 측정값은 컴퓨터마다 다르다.

## 빠른 목차 — 작업과 함수 이름으로 찾기

| 찾는 작업 / 함수 | 바로가기 |
| --- | --- |
| 복사해서 쓸 핵심 표 | [0. 핵심 요약표](#quick-reference) |
| big-O, 최선·최악, `is_unique` | [1. 알고리즘 효율과 big-O](#big-o) |
| 기저 조건, `multiply(x, y)` 재귀 | [2. 재귀](#recursion) |
| `fib(n)`, 재귀 트리, 지수 복잡도, 메모이제이션 | [3. Fibonacci와 재귀 트리](#fibonacci) |
| `merge_sort`, `merge`, `T(n)=2T(n/2)+cn` | [4. 분할 정복과 merge sort](#merge-sort) |
| `insertion_sort`, 최선·최악 | [5. insertion sort](#insertion-sort) |
| 반복 `fib`, 반복 `multiply`, 빠른 거듭제곱 | [6. 반복으로 바꾸기](#iteration) |
| `linear_search`, `binary_search` 반복·재귀 | [7. 탐색](#searching) |
| 예시 문제 8개와 전체 답 | [8. 예시 문제와 답 코드](#problems) |
| 오류·실수 표 | [9. 흔한 실수](#pitfalls) |

<a id="quick-reference"></a>

## 0. 핵심 요약표 — 오픈북에서 바로 옮길 것

**복잡도 요약**

| 알고리즘 / 연산 | 시간 | 추가 공간 | 한 줄 이유 |
| --- | --- | --- | --- |
| `is_unique` (이중 for) | 최악 O(n²), 최선 O(1) | O(1) | 모든 쌍 n(n−1)/2개를 비교 / 첫 쌍에서 같으면 종료 |
| 재귀 `fib` (메모 없음) | O(2ⁿ) (정확히는 약 1.618ⁿ) | O(n) (호출 깊이) | 같은 값을 계속 다시 계산 |
| 메모이제이션 `fib` | O(n) | O(n) | 각 값을 한 번만 계산 |
| 반복 `fib` | O(n) | O(1) | 앞의 두 값만 유지 |
| `multiply`, 빠른 거듭제곱 | O(log) : 비트 수에 비례 | 재귀 O(log), 반복 O(1) | 문제가 매번 절반 |
| merge sort | O(n log n) (최선·최악 같음) | O(n) | `T(n)=2T(n/2)+cn`, 층 log₂n개 × 층당 cn |
| `merge()` | O(n) | O(n) | 두 구간을 한 번씩 훑는다 |
| insertion sort | 최악 O(n²), 최선 O(n) | O(1) | 내림차순이면 매번 앞까지 밀고, 정렬되어 있으면 한 번만 비교 |
| 선형 탐색 | 최악 O(n) | O(1) | 끝까지 확인 |
| 이진 탐색 (정렬 필요) | O(log n) | 반복 O(1), 재귀 O(log n) | `T(n)=T(n/2)+c` |

**재귀 함수의 틀**

```text
def f(문제):
    if 가장 작은 경우:          # 기저 조건(base case)을 맨 위에 쓴다
        return 직접 푼 값
    더 작은 문제로 줄여서 f를 다시 호출한다   # 호출할 때마다 반드시 작아져야 한다
    return 부분 결과를 합친 값
```

**자주 쓰는 비트 연산**

```text
x >> 1       # floor(x/2)
x & 1        # 1이면 홀수
(lo + hi) >> 1   # floor((lo+hi)/2), 구간의 가운데
```

> **특히 기억:** 구간은 `lo`, `hi`를 **둘 다 포함**하는지 먼저 정한다. 교수님 코드는 `hi = len(array) - 1`이고 `while lo <= hi`, 재귀의 기저 조건은 `lo > hi`(탐색)와 `lo == hi`(merge sort)다. 정렬된 배열이 아니면 이진 탐색은 쓸 수 없다.

<a id="big-o"></a>

## 1. 알고리즘 효율과 big-O

**알고리즘(algorithm)** 은 입력을 받아 계산을 거쳐 출력을 내는 정해진 단계들이다. 알고리즘이 얼마나 자원을 쓰는지를 입력 크기 n이 커질 때의 증가율로 잰다. 시간이면 **시간 복잡도(time complexity)**, 메모리면 **공간 복잡도(space complexity)** 라고 한다.

컴퓨터마다 속도가 다르므로 초 단위가 아니라 **단위 개수**로 센다. 대입, 조건 분기, 입출력 같은 단순한 문장 하나를 1 단위로 본다. 그리고 n이 아주 클 때만 보므로 **상수 배수와 낮은 차수 항은 버린다.** 3n² + 5n + 7은 O(n²)이다.

**big-O**는 점근적 상한(upper bound)이다. 어떤 양수 c와 n₀가 있어서 n ≥ n₀이면 항상 T(n) ≤ c·f(n)일 때 T(n)은 O(f(n))이다. 같은 알고리즘도 입력에 따라 시간이 다르므로 **최악(worst case)**, 최선(best case), 평균(average case)을 구분한다. 시험에서 따로 말하지 않으면 최악을 쓴다.

| O(f(n)) | 이름 |
| --- | --- |
| O(1) | 상수 (constant) |
| O(log n) | 로그 (logarithmic) |
| O(n) | 선형 (linear) |
| O(n log n) | 로그 선형 (log-linear) |
| O(n²), O(n³) | 제곱, 세제곱 (quadratic, cubic) |
| O(2ⁿ) | 지수 (exponential) |
| O(n!) | 팩토리얼 (factorial) |

위쪽일수록 빠르다. CS에서 `log`는 보통 밑이 2다.

### 1.1 예제 7.1 — 중복 검사 `is_unique`

```python
def is_unique(arr):
    n = len(arr)
    for i in range(n - 1):
        for j in range(i + 1, n):
            if arr[i] == arr[j]:
                return False
    return True


print(is_unique([4, 8, 15, 16]))      # 최악의 경우: 끝까지 비교
print(is_unique([7, 3, 7, 1]))        # 최선의 경우: 첫 비교에서 바로 False

# 비교 횟수를 직접 세어 보기
def count_comparisons(arr):
    count = 0
    n = len(arr)
    for i in range(n - 1):
        for j in range(i + 1, n):
            count += 1
            if arr[i] == arr[j]:
                return count
    return count


for n in [10, 20, 40]:
    print(n, count_comparisons(list(range(n))))   # n(n-1)/2
print(count_comparisons([5] * 40))                 # 최선: 1번
```

```text
True
False
10 45
20 190
40 780
1
```

안쪽 `for`는 (n−1) + (n−2) + … + 1 = n(n−1)/2번 돈다. 이는 n²/2 − n/2이고 낮은 차수와 상수를 버리면 **최악 O(n²)** 다. 모든 원소가 달라 `return True`까지 갈 때가 최악이다. 맨 앞 두 원소가 같으면 비교 1번에 끝나므로 **최선 O(1)** 이다. 공간은 변수 몇 개뿐이라 O(1)이다.

<a id="recursion"></a>

## 2. 재귀 — 같은 문제의 더 작은 버전으로 푼다

**재귀(recursion)** 는 문제를 같은 종류의 더 간단한 문제로 나누고, 함수가 자기 자신을 호출해서 푸는 방식이다. 순서는 두 단계다.

1. 가장 단순한 경우인 **기저 조건(base case)** 에 도달했는지 먼저 확인하고, 그렇다면 직접 푼다.
2. 아니면 문제를 더 작게 줄여 같은 함수를 다시 부른다.

기저 조건이 없거나, 호출할 때마다 작아지지 않으면 무한히 호출하다 `RecursionError`가 난다. Python의 기본 재귀 깊이 한계는 약 1000이다.

### 2.1 예제 7.2 — 음이 아닌 정수의 곱셈

x × y를 다음 항등식으로 계산한다. ⌊x/2⌋는 `x >> 1`이다.

- x = 0이면 0
- x가 짝수이면 ⌊x/2⌋ × (2y)
- x가 홀수이면 y + ⌊x/2⌋ × (2y)

12 × 7은 (12, 7) → (6, 14) → (3, 28) → (1, 56) → (0, 112)로 내려가고, x가 홀수일 때의 y(28, 56)를 더하면 84다. 더하는 일은 호출이 **되돌아오면서** 일어난다.

```python
# multiplying two nonnegative integers
def multiply(x, y):
    # base case condition
    if x == 0:
        # base case solution
        return 0
    else:
        # general case
        x1 = x >> 1      # x1 = floor(x/2)
        y1 = y + y
        if x & 1:
            # x is odd, recursive call
            return y + multiply(x1, y1)
        else:
            # x is even, recursive call
            return multiply(x1, y1)


print(multiply(12, 7))    # 84
print(multiply(0, 99))    # 0
print(multiply(13, 9))    # 117


def multiply_trace(x, y, depth=0):
    print("  " * depth + f"multiply({x}, {y})")
    if x == 0:
        return 0
    if x & 1:
        return y + multiply_trace(x >> 1, y + y, depth + 1)
    return multiply_trace(x >> 1, y + y, depth + 1)


print(multiply_trace(12, 7))
```

```text
84
0
117
multiply(12, 7)
  multiply(6, 14)
    multiply(3, 28)
      multiply(1, 56)
        multiply(0, 112)
84
```

x가 매번 절반이 되므로 호출 횟수는 x의 비트 수에 비례한다. 즉 **O(log x)** 다. 호출이 쌓이는 깊이만큼 공간도 O(log x) 쓴다.

<a id="fibonacci"></a>

## 3. Fibonacci — 재귀가 느려지는 이유와 메모이제이션

F(0) = 0, F(1) = 1, F(n) = F(n−1) + F(n−2)다. 정의를 그대로 옮긴 코드가 아래의 `fib`다. 기저가 둘이다.

```python
# calculating the nth Fibonacci number
def fib(n):
    if n == 0:
        return 0      # base case #1
    elif n == 1:
        return 1      # base case #2
    else:
        # general case, recursive call
        return fib(n - 1) + fib(n - 2)


print([fib(i) for i in range(11)])

calls = 0


def fib_counted(n):
    global calls
    calls += 1
    if n < 2:
        return n
    return fib_counted(n - 1) + fib_counted(n - 2)


for n in [5, 10, 15, 20]:
    calls = 0
    value = fib_counted(n)
    print(f"fib({n}) = {value}, calls = {calls}")
```

```text
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
fib(5) = 5, calls = 15
fib(10) = 55, calls = 177
fib(15) = 610, calls = 1973
fib(20) = 6765, calls = 21891
```

`fib(20)`을 한 번 계산하는 데 호출이 21,891번이다. 호출 하나가 둘로 갈라지고 문제는 1 또는 2만 줄기 때문이다. `fib(10)`의 재귀 트리(call graph)를 보면 `fib(8)`, `fib(7)` 같은 같은 값이 여러 번 나온다.

```text
                 fib(10)
            /              \
        fib(9)             fib(8)
        /    \             /    \
    fib(8)  fib(7)     fib(7)  fib(6)
     ...     ...        ...     ...
```

### 3.1 호출 횟수 T(n)

호출 횟수 T(n)은 `T(n) = T(n−1) + T(n−2) + 1`이고 `T(0) = T(1) = 1`이다. 정확한 값은 T(n) = 2F(n+1) − 1이다. 간단히 범위만 잡으면 다음과 같다.

- T(n−1) ≥ T(n−2)이므로 T(n) ≥ 2T(n−2) → 층이 n/2개 이상, 층마다 2배 → T(n) ≥ 2^(n/2)
- T(n) ≤ 2T(n−1) + 1 → T(n) ≤ 2ⁿ

따라서 지수 복잡도다. 정확한 증가율은 황금비 φ ≈ 1.618이라 T(n) = Θ(φⁿ)이다. 8.5절에서 숫자로 확인한다.

### 3.2 메모이제이션(memoization)

**메모이제이션**은 계산한 결과를 저장해 두었다가, 같은 입력이 다시 나오면 재계산 대신 저장된 값을 쓰는 방법이다. 저장소로는 `dict`가 알맞다. 키(n)로 바로 찾기 때문이다. 코드는 [8.1절](#p1)에 있다. 각 n을 한 번만 계산하므로 시간 O(n), 저장 공간 O(n)이다.

> **Python 도구:** `from functools import lru_cache`를 쓰고 재귀 `fib` 함수 바로 위에 `@lru_cache(maxsize=None)`를 붙이면 같은 효과다. 문제가 `dict`를 직접 쓰라고 하면 dict로 쓴다.

<a id="merge-sort"></a>

## 4. 분할 정복과 merge sort

**분할 정복**은 세 단계다.

1. 문제를 같은 종류의 서로 독립적인 작은 문제로 **나눈다(divide)**.
2. 충분히 작으면 직접 풀고, 아니면 재귀로 푼다.
3. 부분 해를 **합쳐서(combine)** 전체 해를 만든다.

**merge sort**는 배열을 반으로 나누고, 각각을 재귀로 정렬하고, 정렬된 두 반을 `merge`로 합친다. 길이 1인 부분 배열은 이미 정렬되어 있으므로 기저 조건이다.

```text
[M E R G E S O R T]
 → [M E R G E] [S O R T] → ... → [M] [E] [R] ...      (나누기)
 → [E M] [E G] ... → [E E G M R] [O R S T] → [E E G M O R R S T]   (합치기)
```

`merge(array, temp, lo, mid, hi)`는 `array[lo..mid]`와 `array[mid+1..hi]`가 이미 정렬되어 있다고 가정한다. 이 구간을 `temp`에 복사한 뒤, 두 구간의 앞에서부터 더 작은 값을 `array`에 차례로 되돌려 쓴다. `lind`, `hind`는 두 구간의 현재 위치, `aind`는 쓸 위치다. 한쪽이 비면 다른 쪽을 그대로 쓴다. `lo`, `mid`, `hi`는 모두 **포함**하는 인덱스다.

```python
# in-place sorting using Mergesort
def merge_sort(array):
    temp = array.copy()                      # temporary array for merging
    merge_sort_recurse(array, temp, 0, len(array) - 1)


# lo and hi are inclusive
def merge_sort_recurse(array, temp, lo, hi):
    # check for the base case
    if lo == hi:
        return                               # a single item is already sorted
    else:
        mid = (lo + hi) >> 1                 # floor((lo+hi)/2)
        merge_sort_recurse(array, temp, lo, mid)
        merge_sort_recurse(array, temp, mid + 1, hi)
        merge(array, temp, lo, mid, hi)
        return


def merge(array, temp, lo, mid, hi):
    # copying the sub-array into the temporary array for merging
    temp[lo:hi + 1] = array[lo:hi + 1].copy()
    lind = lo                                # lower sub-array merge index
    hind = mid + 1                           # higher sub-array merge index
    for aind in range(lo, hi + 1):           # target array index
        if lind > mid:
            array[aind] = temp[hind]         # lower sub-array is exhausted
            hind += 1
        elif hind > hi:
            array[aind] = temp[lind]         # higher sub-array is exhausted
            lind += 1
        elif temp[lind] < temp[hind]:
            array[aind] = temp[lind]         # element from the lower sub-array
            lind += 1
        else:
            array[aind] = temp[hind]         # element from the higher sub-array
            hind += 1
    return


letters = list("MERGESORT")
merge_sort(letters)
print("".join(letters))

numbers = [5, 2, 9, 1, 5, 6, 0, 3]
merge_sort(numbers)
print(numbers)

# merge() 한 번만 따로 보기: [lo..mid]와 [mid+1..hi]가 각각 정렬되어 있을 때
a = [1, 4, 9, 2, 3, 10]
merge(a, a.copy(), 0, 2, 5)
print(a)
```

```text
EEGMORRST
[0, 1, 2, 3, 5, 5, 6, 9]
[1, 2, 3, 4, 9, 10]
```

`merge_sort(array)`는 새 리스트를 돌려주지 않고 `array`를 **제자리(in-place)** 에서 바꾼다. 반환값이 `None`이므로 `x = merge_sort(x)`라고 쓰면 안 된다. 새 리스트를 돌려주는 버전은 `lo`, `hi` 대신 `array[:mid]`, `array[mid:]`로 자르고 `merge`가 새 리스트를 만든다.

### 4.1 복잡도

- `merge`: 두 구간을 한 번씩 훑는다 → 시간 `Tm(n) ≤ cn` = O(n), 임시 배열이 필요해 공간 O(n)
- merge sort: `T(n) = 2T(n/2) + cn`. n이 2의 거듭제곱이라고 두면 재귀 트리의 각 층에서 합친 크기가 n이고 층 수가 log₂n + 1개다. 층마다 cn이므로 **T(n) = O(n log n)**.
- 공간은 임시 배열 때문에 O(n)이다.

<a id="insertion-sort"></a>

## 5. insertion sort — HW7의 간단한 정렬

앞쪽 `a[0..i-1]`이 이미 정렬되어 있을 때 `a[i]`를 알맞은 자리에 끼워 넣는다. 끼울 값보다 큰 원소는 오른쪽으로 한 칸씩 민다. `i`는 1부터 시작한다. 길이 1은 이미 정렬이다.

```python
def insertion_sort(a):
    for i in range(1, len(a)):
        key = a[i]                  # 이번에 끼워 넣을 값
        j = i - 1
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]         # 큰 값을 한 칸 오른쪽으로 민다
            j -= 1
        a[j + 1] = key              # 빈 자리에 넣는다


a = [5, 2, 4, 6, 1, 3]
insertion_sort(a)
print(a)
```

```text
[1, 2, 3, 4, 5, 6]
```

| 입력 | 비교 횟수 | 시간 |
| --- | --- | --- |
| 이미 오름차순, 예 `[1,2,3,4,5]` (최선) | 각 i마다 1번 → n−1 | O(n) |
| 내림차순, 예 `[5,4,3,2,1]` (최악) | i번째에 i번 → n(n−1)/2 | O(n²) |

제자리 정렬이라 추가 공간은 `key`, `j` 정도로 O(1)이다.

<a id="iteration"></a>

## 6. 반복 — 같은 단계를 루프로 되풀이한다

**반복(iteration)** 은 같은 절차를 변수 값만 바꿔 여러 번 실행한다. 재귀는 호출마다 지역 변수를 만들고 값을 돌려주는 비용이 들기 때문에, 같은 효율이라면 반복이 유리할 때가 많다.

- `fib`: 다음 값에는 바로 앞의 두 값만 필요하므로 두 변수 `prev0`, `prev1`만 갱신한다. 시간 O(n), 공간 O(1).
- `multiply`: 곱을 `prod`에 누적한다. x가 홀수이면 `prod += y`, 매번 `x >>= 1`, `y += y`. 재귀에서 되돌아오며 더하던 일을 순서대로 한다. x = 0이면 루프가 돌지 않으므로 0이 나온다.

```python
def fib(n):
    if n == 0:
        return 0            # special case
    elif n == 1:
        return 1            # special case
    else:
        prev0 = 0           # least recent previous value
        prev1 = 1           # most recent previous value
        while n > 1:
            current = prev1 + prev0   # next value
            prev0 = prev1             # update previous
            prev1 = current           # update previous
            n -= 1                    # one less iteration is needed
        return current


# multiplying two nonnegative integers
def multiply(x, y):
    prod = 0
    while x > 0:
        if x & 1:
            prod += y       # x is odd
        x >>= 1             # floor(x/2)
        y += y
    return prod


print([fib(i) for i in range(11)])
print(fib(100))
print(multiply(12, 7), multiply(0, 5), multiply(1000, 1000))
```

```text
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
354224848179261915075
84 0 1000000
```

### 6.1 빠른 거듭제곱 (HW7.2의 아이디어)

aⁿ을 같은 방식으로 계산한다.

- n = 0이면 1
- n이 짝수이면 (a²)^⌊n/2⌋
- n이 홀수이면 a · (a²)^⌊n/2⌋

곱셈에서 "더하기"가 "곱하기"로, "y를 두 배"가 "a를 제곱"으로 바뀐 것이다. 곱셈 횟수는 n의 비트 수를 k라 하면 k번 안팎의 제곱과 최대 k번의 추가 곱셈이다. 즉 **O(log n)** 번이다. 코드는 [8.2절](#p2)이다.

<a id="searching"></a>

## 7. 탐색 — 선형과 이진

**선형 탐색(linear search)** 은 정렬되지 않은 배열에서 처음부터 하나씩 확인한다. 찾으면 index, 못 찾으면 −1을 돌려준다(−1은 올바른 index가 될 수 없다). 최악은 못 찾을 때이고 시간 **O(n)**, 공간 O(1)이다.

**이진 탐색(binary search)** 은 **정렬된** 배열에서 가운데 원소를 보고, 같으면 반환, 찾는 값이 작으면 왼쪽 절반, 크면 오른쪽 절반으로 범위를 줄인다. 구간이 비면(`lo > hi`) −1이다. 한 번에 문제가 절반이 되고 한 번의 작업은 상수이므로 `T(n) = T(n/2) + c`, 시간 **O(log n)** 이다. 반복 버전의 공간은 O(1)이고 재귀 버전은 호출 깊이 O(log n)이다.

```python
# searching for item in array
def linear_search(array, item):
    for ind in range(len(array)):
        if array[ind] == item:
            return ind          # found: return the item's index
    return -1                   # not found


def binary_search(array, item):
    lo = 0                      # sub-array lower index (inclusive)
    hi = len(array) - 1         # sub-array higher index (inclusive)
    while lo <= hi:
        mid = (lo + hi) >> 1    # floor((lo+hi)/2)
        if item == array[mid]:
            return mid          # item found
        elif item < array[mid]:
            hi = mid - 1        # search the lower half
        else:
            lo = mid + 1        # search the upper half
    return -1                   # item not found


# lo and hi are inclusive
def binary_search_rec(array, item, lo, hi):
    if lo > hi:
        return -1               # item not found
    mid = (lo + hi) >> 1
    if item == array[mid]:
        return mid
    elif item < array[mid]:
        return binary_search_rec(array, item, lo, mid - 1)
    else:
        return binary_search_rec(array, item, mid + 1, hi)


data = [3, 8, 12, 17, 21, 30, 42]
print(linear_search([9, 4, 7, 4], 4))        # 1: 첫 번째 위치
print(linear_search(data, 99))               # -1
print(binary_search(data, 21))               # 4
print(binary_search(data, 5))                # -1
print(binary_search_rec(data, 3, 0, len(data) - 1))   # 0
print(binary_search_rec(data, 42, 0, len(data) - 1))  # 6
```

```text
1
-1
4
-1
0
6
```

`hi = mid - 1`, `lo = mid + 1`처럼 `mid`를 제외해야 구간이 반드시 줄어든다. `mid`를 그대로 두면 무한 루프가 될 수 있다. 같은 값이 여러 개일 때 이진 탐색은 그중 하나만 돌려준다(처음 위치가 보장되지 않는다).

<a id="problems"></a>

## 8. 예시 문제와 답 코드

문제 문장은 숙제와 같은 영어 형식이다. 각 문제 아래에 한 줄 힌트를 붙였다. 답은 하나의 실행 파일이고 실제 출력이 바로 아래에 있다.

<a id="p1"></a>

### 8.1 Memoized Fibonacci (H7.1)

> Write a Python script that fixes the problem with the recursive Fibonacci function by using recursion with memoization. Before making a recursive call, check whether the value has already been calculated and stored. Which built-in data structure is best for storing the numbers?

힌트: 저장소는 `dict`, 값이 없을 때만 재귀 호출하고, 결과를 저장한 뒤 돌려준다.

```python
# H7.1: recursion with memoization
memo = {0: 0, 1: 1}      # 이미 계산한 값을 저장: dict가 가장 알맞다
call_count = 0


def fib_memo(n):
    global call_count
    call_count += 1
    if n not in memo:                      # 저장된 값이 없을 때만 재귀 호출
        memo[n] = fib_memo(n - 1) + fib_memo(n - 2)
    return memo[n]


def fib_plain(n):
    if n < 2:
        return n
    return fib_plain(n - 1) + fib_plain(n - 2)


print(fib_memo(10))
print(fib_memo(50))
print(fib_memo(100))

memo = {0: 0, 1: 1}
call_count = 0
fib_memo(30)
print("memo calls for n=30:", call_count)      # 2n - 1
print("plain fib(30) =", fib_plain(30))
print("same value:", fib_memo(30) == fib_plain(30))
```

```text
55
12586269025
354224848179261915075
memo calls for n=30: 59
plain fib(30) = 832040
same value: True
```

호출 횟수가 2n−1(n=30이면 59)로 줄었다. 일반 `fib(30)`은 270만 번 가까이 호출한다(8.5절의 표). 기본값 `memo = {0: 0, 1: 1}`에 기저 값이 들어 있어서 `if n < 2` 같은 분기가 필요 없다.

<a id="p2"></a>

### 8.2 Fast exponentiation (H7.2)

> Write and test a function that computes aⁿ for non-negative integers using the recursive formula: aⁿ = 1 if n = 0; (a²)^⌊n/2⌋ if n is even; a·(a²)^⌊n/2⌋ if n is odd. Write both a recursive and an iterative version, and analyze the number of integer multiplications as a function of the number of bits.

힌트: 재귀는 `power_rec(a*a, n >> 1)`, 반복은 n의 비트를 아래에서부터 보며 `a`를 제곱한다.

```python
# H7.2: efficient exponentiation a**n, counting integer multiplications
mult_count = 0


def power_rec(a, n):
    global mult_count
    if n == 0:
        return 1
    mult_count += 1                    # a*a
    half = power_rec(a * a, n >> 1)    # (a^2)^floor(n/2)
    if n & 1:
        mult_count += 1                # a * (...)
        return a * half
    return half


def power_iter(a, n):
    global mult_count
    result = 1
    while n > 0:
        if n & 1:
            result *= a                # n의 이 비트가 1이면 곱한다
            mult_count += 1
        a *= a
        mult_count += 1
        n >>= 1
    return result


print(power_rec(5, 17), power_iter(5, 17), 5 ** 17)
print(power_rec(3, 0), power_iter(3, 0))

for n in [17, 1000, 1023, 1024]:
    bits = n.bit_length()
    mult_count = 0
    power_rec(2, n)
    c_rec = mult_count
    mult_count = 0
    power_iter(2, n)
    c_iter = mult_count
    print(f"n={n}: bits={bits}, recursive={c_rec}, iterative={c_iter}")
```

```text
762939453125 762939453125 762939453125
1 1
n=17: bits=5, recursive=7, iterative=7
n=1000: bits=10, recursive=16, iterative=16
n=1023: bits=10, recursive=20, iterative=20
n=1024: bits=11, recursive=12, iterative=12
```

비트 수를 k라 하면 제곱이 k번이고, 홀수 단계(n의 이진수에서 1인 비트)마다 곱셈이 한 번 더 든다. 따라서 곱셈 횟수는 k 이상 2k 이하이고 **O(log n)** 이다. 위 표의 1023(모두 1인 10비트)이 최악인 20번이고, 1024(1 하나와 0 열 개)는 12번이다. 다만 이 값은 정수 곱셈의 **횟수**이고, a가 커지면 각 곱셈 자체의 비용도 커진다. 단순하게 aⁿ을 `for`로 곱하면 n − 1번이다.

<a id="p3"></a>

### 8.3 Insertion sort (H7.3)

> Write and test a Python function that sorts a list of numbers using insertion sort. The list must be sorted in place. Analyze the time complexity in the worst case and in the best case, and give an example input for each.

힌트: `i`번째 값을 `key`에 두고, 앞의 큰 값을 한 칸씩 오른쪽으로 밀고, 빈 자리에 `key`를 넣는다.

```python
# H7.3: insertion sort, in place, O(1) extra space
def insertion_sort(a):
    comparisons = 0
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0:
            comparisons += 1
            if a[j] > key:
                a[j + 1] = a[j]
                j -= 1
            else:
                break
        a[j + 1] = key
    return comparisons


a = [5, 2, 4, 6, 1, 3]
insertion_sort(a)
print(a)

n = 10
best = list(range(n))                  # 이미 정렬된 입력
worst = list(range(n, 0, -1))          # 내림차순 입력
print("best :", insertion_sort(best), "comparisons, result", best)
print("worst:", insertion_sort(worst), "comparisons, result", worst)
print("n-1 =", n - 1, ", n(n-1)/2 =", n * (n - 1) // 2)
print(insertion_sort([]), insertion_sort([7]))
```

```text
[1, 2, 3, 4, 5, 6]
best : 9 comparisons, result [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
worst: 45 comparisons, result [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
n-1 = 9 , n(n-1)/2 = 45
0 0
```

최선(오름차순 입력)은 비교가 n−1번이라 O(n), 최악(내림차순 입력)은 n(n−1)/2번이라 O(n²)이다. 빈 리스트와 길이 1 리스트도 `range(1, len(a))`가 비어서 그대로 동작한다.

<a id="p4"></a>

### 8.4 Timing merge sort and insertion sort (H7.4)

> Compare the time complexities of merge sort and insertion sort numerically by measuring their run times on lists of random numbers between 0 and 1. For each length, average the run time over many lists. Plot the run times as a function of the list length on a log-log scale and comment on the results.

힌트: 숙제는 길이 10부터 10⁷까지 각 1000번이다. 같은 방법을 `time.perf_counter()`로 재고 `plt.loglog`로 그린다. insertion sort는 10⁵ 이상에서 너무 오래 걸리므로 실제로는 작은 크기에서 기울기만 확인한다.

```python
# H7.4: merge sort vs insertion sort run times (log-log plot)
import random
import time
import matplotlib.pyplot as plt


def merge_sort(array):
    temp = array.copy()
    merge_sort_recurse(array, temp, 0, len(array) - 1)


def merge_sort_recurse(array, temp, lo, hi):
    if lo >= hi:
        return
    mid = (lo + hi) >> 1
    merge_sort_recurse(array, temp, lo, mid)
    merge_sort_recurse(array, temp, mid + 1, hi)
    merge(array, temp, lo, mid, hi)


def merge(array, temp, lo, mid, hi):
    temp[lo:hi + 1] = array[lo:hi + 1].copy()
    lind = lo
    hind = mid + 1
    for aind in range(lo, hi + 1):
        if lind > mid:
            array[aind] = temp[hind]
            hind += 1
        elif hind > hi:
            array[aind] = temp[lind]
            lind += 1
        elif temp[lind] < temp[hind]:
            array[aind] = temp[lind]
            lind += 1
        else:
            array[aind] = temp[hind]
            hind += 1


def insertion_sort(a):
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1
        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = key


def average_time(sort_func, n, repeats):
    total = 0.0
    for _ in range(repeats):
        data = [random.random() for _ in range(n)]
        start = time.perf_counter()
        sort_func(data)
        total += time.perf_counter() - start
    return total / repeats


# 숙제는 10 ~ 10^7, 각 1000번이지만 insertion sort는 10^5부터 현실적으로 불가능하다.
# 여기서는 같은 방법을 작은 크기로 실행한다.
sizes = [10, 100, 1000]
repeats = [200, 20, 3]
t_merge = []
t_insert = []
for n, r in zip(sizes, repeats):
    t_merge.append(average_time(merge_sort, n, r))
    t_insert.append(average_time(insertion_sort, n, r))
    print(f"n={n:5d}  merge={t_merge[-1]:.2e} s  insertion={t_insert[-1]:.2e} s")

plt.loglog(sizes, t_merge, "o-", label="merge sort  O(n log n)")
plt.loglog(sizes, t_insert, "s-", label="insertion sort  O(n^2)")
plt.xlabel("list length n")
plt.ylabel("average run time (s)")
plt.legend()
plt.grid(True, which="both")
plt.show()
```

```text
n=   10  merge=1.85e-05 s  insertion=6.41e-06 s
n=  100  merge=3.25e-04 s  insertion=5.39e-04 s
n= 1000  merge=6.13e-03 s  insertion=8.52e-02 s
```

시간 값은 실행마다 다르다. 위 한 번의 실행에서는 n=10일 때 insertion sort가 더 빠르고(재귀·복사 비용이 없다), n=100부터 merge sort가 앞서고, n=1000에서는 10배 이상 차이가 난다. 로그-로그 그래프에서 O(nᵖ)는 기울기가 p인 직선이다. insertion sort는 기울기가 약 2, merge sort는 약 1(약간 위로 휜다)이다. 길이를 10배로 늘렸을 때 시간이 약 100배 늘면 O(n²), 약 10~13배면 O(n log n)이다.

<a id="p5"></a>

### 8.5 Recursion tree of the plain Fibonacci (H7.5)

> Show that the time complexity of the plain Fibonacci algorithm is exponential in the index. Write a recursive expression for T(n), draw the recursion tree for a few levels, and count the nodes: How many levels are there? By what factor does the number of nodes grow per level? What is the total number of nodes?

힌트: `T(n) = T(n-1) + T(n-2) + 1`. 호출 횟수를 함께 돌려주는 함수로 직접 센다.

```python
# H7.5: size of the recursion tree of the plain Fibonacci algorithm
def fib_nodes(n):
    """returns (fib(n), number of nodes in the recursion tree)"""
    if n < 2:
        return n, 1
    v1, c1 = fib_nodes(n - 1)
    v2, c2 = fib_nodes(n - 2)
    return v1 + v2, c1 + c2 + 1          # T(n) = T(n-1) + T(n-2) + 1


def print_tree(n, depth=0, max_depth=3):
    print("    " * depth + f"fib({n})")
    if n >= 2 and depth < max_depth:
        print_tree(n - 1, depth + 1, max_depth)
        print_tree(n - 2, depth + 1, max_depth)


print_tree(5)
print()
print(" n   nodes T(n)   2*F(n+1)-1   T(n)/T(n-5)")
prev = None
for n in [5, 10, 15, 20, 25, 30]:
    f, nodes = fib_nodes(n)
    f_next = fib_nodes(n + 1)[0]
    ratio = "" if prev is None else f"{nodes / prev:.4f}"
    print(f"{n:2d} {nodes:12d} {2 * f_next - 1:12d}   {ratio}")
    prev = nodes
```

```text
fib(5)
    fib(4)
        fib(3)
            fib(2)
            fib(1)
        fib(2)
            fib(1)
            fib(0)
    fib(3)
        fib(2)
            fib(1)
            fib(0)
        fib(1)

 n   nodes T(n)   2*F(n+1)-1   T(n)/T(n-5)
 5           15           15   
10          177          177   11.8000
15         1973         1973   11.1469
20        21891        21891   11.0953
25       242785       242785   11.0906
30      2692537      2692537   11.0902
```

- **재귀식:** T(n) = T(n−1) + T(n−2) + 1, T(0) = T(1) = 1.
- **층 수:** 가장 긴 가지가 fib(n) → fib(n−1) → … → fib(1)이므로 n층이다. 가장 짧은 가지(−2씩)는 약 n/2층이다.
- **층마다 증가:** 마디가 2개로 갈라지므로 위쪽 층에서는 최대 2배씩 늘어난다. 가장 짧은 가지가 끝나는 n/2층 이전까지는 정확히 2배이므로 노드 수는 최소 2^(n/2)이고, 모든 층이 2배라고 가정하면 최대 2ⁿ이다.
- **전체 노드:** 2^(n/2) ≤ T(n) ≤ 2ⁿ, 정확히 T(n) = 2F(n+1) − 1 ≈ φⁿ이다. n이 5 늘 때 T가 약 11.09배(= φ⁵)가 되는 것이 표에 나온다.

<a id="p6"></a>

### 8.6 Skeleton: fill in `merge()`

> The code below sorts a list in place using merge sort, but the function `merge(array, temp, lo, mid, hi)` is missing. Implement `merge()`. It must merge the two sorted sub-arrays `array[lo..mid]` and `array[mid+1..hi]` (all indices inclusive) back into `array`, using `temp` as the temporary storage. Do not change the other functions.

힌트: 두 포인터 `lind`, `hind`, 한쪽이 비는 경우를 먼저 검사한다.

```text
def merge_sort(array):
    temp = array.copy()
    merge_sort_recurse(array, temp, 0, len(array) - 1)


def merge_sort_recurse(array, temp, lo, hi):
    if lo >= hi:
        return
    mid = (lo + hi) >> 1
    merge_sort_recurse(array, temp, lo, mid)
    merge_sort_recurse(array, temp, mid + 1, hi)
    merge(array, temp, lo, mid, hi)


def merge(array, temp, lo, mid, hi):
    # TODO


data = [38, 27, 43, 3, 9, 82, 10]
merge_sort(data)
print(data)
```

답:

```python
# in-place merge sort, merge() 구현이 문제의 핵심
def merge_sort(array):
    temp = array.copy()
    merge_sort_recurse(array, temp, 0, len(array) - 1)


def merge_sort_recurse(array, temp, lo, hi):
    if lo >= hi:
        return
    mid = (lo + hi) >> 1
    merge_sort_recurse(array, temp, lo, mid)
    merge_sort_recurse(array, temp, mid + 1, hi)
    merge(array, temp, lo, mid, hi)


def merge(array, temp, lo, mid, hi):
    # 1. array[lo..hi]를 temp에 복사한다
    for k in range(lo, hi + 1):
        temp[k] = array[k]
    lind = lo          # 왼쪽 구간의 현재 위치
    hind = mid + 1     # 오른쪽 구간의 현재 위치
    # 2. 더 작은 값을 array에 차례로 되돌려 쓴다
    for aind in range(lo, hi + 1):
        if lind > mid:                       # 왼쪽 구간이 비었다
            array[aind] = temp[hind]
            hind += 1
        elif hind > hi:                      # 오른쪽 구간이 비었다
            array[aind] = temp[lind]
            lind += 1
        elif temp[lind] <= temp[hind]:       # <= 이면 같은 값의 순서가 유지된다
            array[aind] = temp[lind]
            lind += 1
        else:
            array[aind] = temp[hind]
            hind += 1


data = [38, 27, 43, 3, 9, 82, 10]
merge_sort(data)
print(data)

words = ["pear", "apple", "fig", "banana"]
merge_sort(words)
print(words)

merge_sort([])
one = [4]
merge_sort(one)
print(one)

nums = [3, 1, 3, 2, 1]
merge_sort(nums)
print(nums)
```

```text
[3, 9, 10, 27, 38, 43, 82]
['apple', 'banana', 'fig', 'pear']
[4]
[1, 1, 2, 3, 3]
```

`temp[lind] <= temp[hind]`로 같은 값이면 왼쪽을 먼저 쓰면 같은 값의 원래 순서가 유지된다(stable). 문자열처럼 비교 가능한 값이면 그대로 동작한다. 빈 리스트는 `lo >= hi`(0 >= −1)로 바로 끝난다.

<a id="p7"></a>

### 8.7 Skeleton: `SortedArray` class

> Complete the missing methods of the class `SortedArray`, which keeps its items in ascending order. `insert(item)` must keep the list sorted (duplicates are allowed) and use binary search to find the position. `contains(item)` must use recursive binary search through the helper `_search(item, lo, hi)`, which returns the index or −1. `remove(item)` removes one occurrence and returns True, or returns False if the item is absent.

힌트: `insert`용 이진 탐색은 "처음으로 `data[i] >= item`인 i"를 찾는다. `_search`는 슬라이드의 재귀 `binary_search`를 메서드로 옮기면 된다.

```text
class SortedArray:
    def __init__(self):
        self.data = []

    def __len__(self):
        return len(self.data)

    def insert(self, item):
        # TODO

    def contains(self, item):
        # TODO

    def _search(self, item, lo, hi):
        # TODO

    def remove(self, item):
        # TODO
```

답:

```python
class SortedArray:
    """항상 오름차순을 유지하는 배열."""

    def __init__(self):
        self.data = []

    def __len__(self):
        return len(self.data)

    def _find_position(self, item):
        # 이진 탐색으로 item이 들어갈 위치(첫 번째 data[i] >= item 인 i)를 찾는다
        lo = 0
        hi = len(self.data)            # hi는 포함하지 않는 끝 위치
        while lo < hi:
            mid = (lo + hi) >> 1
            if self.data[mid] < item:
                lo = mid + 1
            else:
                hi = mid
        return lo

    def insert(self, item):
        pos = self._find_position(item)
        self.data.insert(pos, item)    # 뒤쪽 원소를 밀기 때문에 O(n)

    def contains(self, item):
        return self._search(item, 0, len(self.data) - 1) != -1

    def _search(self, item, lo, hi):
        # 재귀 이진 탐색: lo, hi 모두 포함
        if lo > hi:
            return -1
        mid = (lo + hi) >> 1
        if item == self.data[mid]:
            return mid
        elif item < self.data[mid]:
            return self._search(item, lo, mid - 1)
        else:
            return self._search(item, mid + 1, hi)

    def remove(self, item):
        index = self._search(item, 0, len(self.data) - 1)
        if index == -1:
            return False
        del self.data[index]
        return True


s = SortedArray()
for x in [30, 10, 20, 40, 10]:
    s.insert(x)
print(s.data)
print(len(s), s.contains(20), s.contains(25))
print(s.remove(10), s.remove(99), s.data)
empty = SortedArray()
print(len(empty), empty.contains(1))
```

```text
[10, 10, 20, 30, 40]
5 True False
True False [10, 20, 30, 40]
0 False
```

`list.insert`와 `del`은 뒤쪽 원소를 옮기므로 O(n)이다. 위치를 찾는 것은 O(log n)이지만 전체 `insert`는 O(n)이다. 한 메서드만 이진 탐색이 필요하면 `insert`의 위치 탐색을 `_find_position`처럼 따로 두고 `_search`와 구분한다.

<a id="p8"></a>

### 8.8 From scratch: first occurrence and count in a sorted list

> Write a function `first_index(array, item)` that returns the index of the first occurrence of `item` in a sorted list (or −1), using binary search. Then write `count_item(array, item)` that returns how many times `item` occurs, in O(log n) time. Finally, write `binary_search_steps(array, item)` that returns the index and the number of comparisons made.

힌트: 찾았을 때 멈추지 말고 `answer = mid`로 기록한 뒤 왼쪽 구간(`hi = mid - 1`)을 계속 본다. 개수는 (마지막 위치 − 처음 위치 + 1)이다.

```python
def first_index(array, item):
    """정렬된 array에서 item이 처음 나오는 index, 없으면 -1."""
    lo = 0
    hi = len(array) - 1
    answer = -1
    while lo <= hi:
        mid = (lo + hi) >> 1
        if array[mid] == item:
            answer = mid          # 찾았어도 더 왼쪽에 같은 값이 있는지 계속 본다
            hi = mid - 1
        elif array[mid] < item:
            lo = mid + 1
        else:
            hi = mid - 1
    return answer


def count_item(array, item):
    """정렬된 array에서 item의 개수 (두 번의 이진 탐색)."""
    first = first_index(array, item)
    if first == -1:
        return 0
    lo = first
    hi = len(array) - 1
    last = first
    while lo <= hi:               # 가장 오른쪽 위치 찾기
        mid = (lo + hi) >> 1
        if array[mid] == item:
            last = mid
            lo = mid + 1
        elif array[mid] < item:
            lo = mid + 1
        else:
            hi = mid - 1
    return last - first + 1


def binary_search_steps(array, item):
    """(index, 비교한 횟수)"""
    lo, hi, steps = 0, len(array) - 1, 0
    while lo <= hi:
        steps += 1
        mid = (lo + hi) >> 1
        if array[mid] == item:
            return mid, steps
        elif item < array[mid]:
            hi = mid - 1
        else:
            lo = mid + 1
    return -1, steps


data = [1, 2, 2, 2, 5, 7, 7, 9]
print(first_index(data, 2), first_index(data, 7), first_index(data, 6))
print(count_item(data, 2), count_item(data, 7), count_item(data, 3))
print(first_index([], 1), count_item([], 1))

big = list(range(0, 2_000_000, 2))
print(binary_search_steps(big, 1_999_998))   # 마지막 원소
print(binary_search_steps(big, 7))           # 없는 값
```

```text
1 5 -1
3 2 0
-1 0
(999999, 20)
(-1, 20)
```

원소가 100만 개여도 비교는 20번이다. 2²⁰ = 1,048,576이기 때문이다. 이진 탐색은 정렬된 입력에서만 맞다.

<a id="pitfalls"></a>

## 9. 흔한 실수

| 증상 / 실수 | 확인할 것 |
| --- | --- |
| `RecursionError: maximum recursion depth exceeded` | 기저 조건이 있는가, 호출마다 문제가 줄어드는가 |
| 재귀 `fib(40)`이 끝나지 않음 | 메모이제이션(dict)이나 반복으로 바꾼다 |
| 메모 dict를 호출마다 새로 만듦 | 함수 밖에 두거나 기본 인자로 한 번만 만든다 |
| `lo == hi`와 `lo > hi`를 섞음 | merge sort는 `lo >= hi`, 탐색은 `lo > hi`에서 멈춘다. 구간이 포함/미포함인지 먼저 정한다 |
| `mid = (lo+hi)/2` | 실수가 된다. `//` 또는 `>> 1` |
| `hi = len(array)`로 시작했는데 `while lo <= hi` | 포함 구간이면 `len(array) - 1` |
| `hi = mid`로 줄여서 무한 루프 | 포함 구간에서는 `mid - 1`, `mid + 1` |
| 정렬 안 된 배열에 이진 탐색 | 먼저 정렬한다. 아니면 선형 탐색 |
| `x = merge_sort(x)`가 `None` | in-place 함수는 값을 돌려주지 않는다 |
| `merge`에서 `temp` 복사를 빠뜨림 | 덮어쓰는 중에 원본 값이 사라진다 |
| `merge`에서 한쪽이 소진된 경우를 먼저 검사하지 않음 | `lind > mid`, `hind > hi`를 값 비교보다 먼저 |
| insertion sort에서 `a[j+1] = key`를 루프 안에 씀 | 루프가 끝난 뒤 한 번만 쓴다 |
| `while a[j] > key and j >= 0` | `j >= 0`을 먼저 검사해야 `a[-1]`을 읽지 않는다 |
| `power`에서 홀수 단계의 `a *` 누락 | `n & 1`이면 결과에 현재 `a`를 곱한다 |
| 복잡도를 시간(초)으로 답함 | 입력 크기 n에 대한 증가율(O(…))로 답한다. 최악/최선인지 밝힌다 |
| 로그의 밑을 따짐 | 밑이 달라도 상수배이므로 O(log n)이다 |
