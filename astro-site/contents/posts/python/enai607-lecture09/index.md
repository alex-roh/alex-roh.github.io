---
title: "[ENAI607] Lecture 09 — 이진 힙과 우선순위 큐"
description: "배열로 표현한 binary heap, trickle_down·bubble_up·insert·remove_max, heap sort, priority queue를 이해하고 HW9와 빈칸 완성형 문제를 직접 구현하는 Python 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
series: "ENAI607 Python Programming"
seriesOrder: 9
---

작업 목록에서 가장 급한 일을 먼저 꺼내고 싶다. 새 작업은 계속 들어오고, 꺼낼 때마다 "지금 가장 중요한 것"이 바로 나와야 한다. 리스트를 매번 정렬하면 느리고, 통째로 훑으면 O(n)이다. **이진 힙(binary heap)**은 최댓값(또는 최솟값)을 O(1)로 보고 O(log n)으로 넣고 빼게 해 주는 자료구조다.

이 글은 Lecture 09의 힙을 배열 하나로 구현하는 방법을 설명한다. 핵심은 세 가지다. 트리를 **배열의 인덱스 계산**으로 표현한다. 힙 성질이 깨진 한 곳을 `trickle_down`(아래로 내리기)이나 `bubble_up`(위로 올리기)로 고친다. 이 두 도우미 메서드 위에 `add`, `remove_max`, 우선순위 큐가 쌓인다. 교수님 슬라이드의 인덱스 규칙은 **0부터 시작**하므로 이 글도 그대로 따른다.

**읽는 순서:** 처음이면 1–9절을 순서대로 읽는다. 빈칸 완성 연습은 10절의 문제 1–10이다. 코드를 빠르게 찾으려면 0절을 연다. 실수 모음은 11절이다.

모든 `python` 블록은 그 자체로 실행되는 독립 프로그램이고, 바로 뒤의 `text` 블록은 실제 실행 출력이다. Python 3 표준 라이브러리만 사용했다. `heapq`는 쓰지 않는다. 문제에서 금지될 수 있고, 직접 구현하는 것이 목적이기 때문이다. 슬라이드에는 heapify와 heap sort가 없다. 7절은 같은 두 도우미 메서드로 만드는 확장이다.

## 빠른 목차 — 작업과 메서드 이름으로 찾기

| 찾는 작업 / 이름 | 바로가기 |
| --- | --- |
| 복사해 쓰는 MaxHeap, MinHeap, 우선순위 큐 전체 코드 | [0. 핵심 요약표](#quick-reference) |
| parent / left / right 식, 잎 노드 범위 | [1. 배열로 표현한 이진 힙](#array-tree) |
| max-heap / min-heap 조건, 힙인지 검사 | [2. 힙 성질](#heap-property) |
| 높이 h = O(log n) | [3. 높이](#height) |
| `trickle_down(ind)` | [4. trickle_down](#trickle-down) |
| `bubble_up(ind)` | [5. bubble_up](#bubble-up) |
| `add`, `get_max`, `remove_max` | [6. 삽입과 삭제](#add-remove) |
| 배열을 힙으로 만들기, heap sort | [7. build와 heap sort](#heapsort) |
| `get_key`, 최대·최소 우선순위 큐 | [8. 우선순위 큐](#priority-queue) |
| 시간·공간 복잡도 | [9. 복잡도](#complexity) |
| HW9와 빈칸 완성형 문제, 전체 답 코드 | [10. 예시 문제와 답 코드](#problems) |
| 오류 모음 | [11. 흔한 실수](#pitfalls) |

<a id="quick-reference"></a>

## 0. 핵심 요약표

| 항목 | 식 / 규칙 |
| --- | --- |
| 저장 방식 | 리스트 하나. 루트는 index 0 |
| 부모 | `(i - 1) >> 1`, 즉 `(i - 1) // 2` |
| 왼쪽 자식 | `2*i + 1` (`(i << 1) + 1`) |
| 오른쪽 자식 | `2*i + 2` (왼쪽 + 1) |
| 자식이 있는 노드 | index `0 ... n//2 - 1` (`ind < n >> 1`) |
| 잎(leaf) | index `n//2 ... n-1` |
| max-heap | 모든 부모 ≥ 자식 |
| min-heap | 모든 부모 ≤ 자식 |
| `trickle_down(i)` | 자신과 자식 중 가장 큰 것과 교환, 내려가며 반복. O(log n) |
| `bubble_up(i)` | 부모보다 크면 교환, 올라가며 반복. O(log n) |
| `add(x)` | 맨 뒤에 붙이고 `bubble_up(n-1)`. O(log n) |
| `remove_max()` | 루트 저장 → 마지막을 루트로 → `pop` → `trickle_down(0)`. O(log n) |
| `get_max()` | `heap[0]`. O(1) |
| build | `i = n//2-1`부터 0까지 `trickle_down(i)`. O(n) |
| heap sort | build 후 루트와 끝을 교환하고 크기를 줄이며 `trickle_down(0)`. O(n log n) |

복사해서 쓰는 `MaxHeap`이다. 정수 값을 직접 비교한다. 생성자는 받은 배열을 **정렬하지 않고 그대로** 복사한다. HW9처럼 힙이 아닌 배열에서 시작하는 문제가 있어서다. 힙으로 만들 때는 `build()`를 부른다.

```python
class MaxHeap:
    # 0-based 배열: parent = (i-1)>>1, left = 2i+1, right = 2i+2
    def __init__(self, data=None):
        self.heap = [] if data is None else list(data)  # 받은 순서 그대로 복사

    def size(self):
        return len(self.heap)

    def is_empty(self):
        return len(self.heap) == 0

    def trickle_down(self, ind):
        n = len(self.heap)
        while ind < n >> 1:                      # 자식이 하나라도 있는 동안
            left = 2 * ind + 1
            right = left + 1
            if self.heap[ind] < self.heap[left]:
                largest = left
            else:
                largest = ind
            if right < n and self.heap[largest] < self.heap[right]:
                largest = right
            if largest == ind:                   # 이미 힙 성질 만족
                return
            self.heap[ind], self.heap[largest] = self.heap[largest], self.heap[ind]
            ind = largest

    def bubble_up(self, ind):
        parent = (ind - 1) >> 1
        while ind > 0 and self.heap[parent] < self.heap[ind]:
            self.heap[ind], self.heap[parent] = self.heap[parent], self.heap[ind]
            ind = parent
            parent = (parent - 1) >> 1

    def add(self, value):
        self.heap.append(value)
        self.bubble_up(len(self.heap) - 1)

    def get_max(self):
        return None if not self.heap else self.heap[0]

    def remove_max(self):
        if not self.heap:
            return None
        top = self.heap[0]
        self.heap[0] = self.heap[-1]             # 마지막 값을 루트로
        self.heap.pop()
        self.trickle_down(0)
        return top

    def build(self):                             # 임의 배열 -> max-heap, O(n)
        for i in range((len(self.heap) >> 1) - 1, -1, -1):
            self.trickle_down(i)

    def __str__(self):
        return str(self.heap)


h = MaxHeap([5, 3, 8, 1, 9, 2])
h.build()
print(h)
h.add(7)
print(h)
print(h.get_max(), h.size())
out = []
while not h.is_empty():
    out.append(h.remove_max())
print(out)
print(h.remove_max())
```

```text
[9, 5, 8, 1, 3, 2]
[9, 5, 8, 1, 3, 2, 7]
9 7
[9, 8, 7, 5, 3, 2, 1]
None
```

`MinHeap`은 `MaxHeap`과 구조가 같고 **비교 방향만 반대**다. `largest`가 `smallest`가 되고 `<`가 `>` 쪽으로 바뀐다.

```python
class MinHeap:
    # MaxHeap에서 비교 방향(<)만 반대로 바꾼 것
    def __init__(self, data=None):
        self.heap = [] if data is None else list(data)

    def size(self):
        return len(self.heap)

    def is_empty(self):
        return len(self.heap) == 0

    def trickle_down(self, ind):
        n = len(self.heap)
        while ind < n >> 1:
            left = 2 * ind + 1
            right = left + 1
            if self.heap[left] < self.heap[ind]:      # 더 작은 쪽을 찾는다
                smallest = left
            else:
                smallest = ind
            if right < n and self.heap[right] < self.heap[smallest]:
                smallest = right
            if smallest == ind:
                return
            self.heap[ind], self.heap[smallest] = self.heap[smallest], self.heap[ind]
            ind = smallest

    def bubble_up(self, ind):
        parent = (ind - 1) >> 1
        while ind > 0 and self.heap[ind] < self.heap[parent]:
            self.heap[ind], self.heap[parent] = self.heap[parent], self.heap[ind]
            ind = parent
            parent = (parent - 1) >> 1

    def add(self, value):
        self.heap.append(value)
        self.bubble_up(len(self.heap) - 1)

    def get_min(self):
        return None if not self.heap else self.heap[0]

    def remove_min(self):
        if not self.heap:
            return None
        top = self.heap[0]
        self.heap[0] = self.heap[-1]
        self.heap.pop()
        self.trickle_down(0)
        return top

    def build(self):
        for i in range((len(self.heap) >> 1) - 1, -1, -1):
            self.trickle_down(i)

    def __str__(self):
        return str(self.heap)


h = MinHeap([5, 3, 8, 1, 9, 2])
h.build()
print(h)
h.add(0)
print(h)
out = []
while not h.is_empty():
    out.append(h.remove_min())
print(out)
```

```text
[1, 3, 2, 5, 9, 8]
[0, 3, 1, 5, 9, 8, 2]
[0, 1, 2, 3, 5, 8, 9]
```

슬라이드의 `MaxPriorityQueue`다. 노드가 `key`와 `data`를 가지며, `get_key`로 key를 정한다. `__trickle_down`처럼 밑줄 두 개가 붙은 이름은 클래스 밖에서 직접 부를 수 없는 **비공개 메서드**다. HW9에서는 `trickle_down(2)`처럼 밑줄 없이 부르므로, 문제에서 시키는 이름을 따른다.

```python
class MaxPriorityQueue:
    class Node:
        def __init__(self, key, data):
            self.key = key
            self.data = data

    def __init__(self, get_key=lambda x: x):
        self.__get_key = get_key       # 항목에서 key를 꺼내는 함수
        self.__heap = []               # Node의 리스트
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def __trickle_down(self, ind):
        while ind < self.__size >> 1:
            left = (ind << 1) + 1
            right = left + 1
            if self.__heap[ind].key < self.__heap[left].key:
                largest = left
            else:
                largest = ind
            if right < self.__size and \
                    self.__heap[largest].key < self.__heap[right].key:
                largest = right
            if largest != ind:
                temp = self.__heap[ind]
                self.__heap[ind] = self.__heap[largest]
                self.__heap[largest] = temp
            else:
                return
            ind = largest

    def __bubble_up(self, ind):
        parent = (ind - 1) >> 1
        while ind > 0 and self.__heap[parent].key < self.__heap[ind].key:
            temp = self.__heap[ind]
            self.__heap[ind] = self.__heap[parent]
            self.__heap[parent] = temp
            ind = parent
            parent = (parent - 1) >> 1

    def insert(self, data):
        node = MaxPriorityQueue.Node(self.__get_key(data), data)
        self.__heap.append(node)
        self.__size += 1
        self.__bubble_up(self.__size - 1)

    def get_max(self):
        if self.__size == 0:
            return None
        return self.__heap[0].data

    def remove_max(self):
        if self.__size == 0:
            return None
        node = self.__heap[0]
        self.__heap[0] = self.__heap[self.__size - 1]
        self.__heap.pop()
        self.__size -= 1
        self.__trickle_down(0)
        return node.data


queue = MaxPriorityQueue()
for obj in [3, 5, 7, 10, 6]:
    queue.insert(obj)
while queue.size() > 0:
    data = queue.remove_max()
    print(f'removed item: {data}, size: {queue.size()}')

queue = MaxPriorityQueue(lambda x: len(x))      # 가장 긴 문자열이 먼저
for obj in ['Apple', 'Orange', 'Coconut', 'Banana']:
    queue.insert(obj)
while queue.size() > 0:
    data = queue.remove_max()
    print(f'removed item: {data}, size: {queue.size()}')

queue = MaxPriorityQueue(lambda x: -x)          # key에 -를 붙이면 최소가 먼저
for obj in [3, 5, 7, 10, 6]:
    queue.insert(obj)
print(queue.get_max(), queue.size())
print(MaxPriorityQueue().remove_max())
```

```text
removed item: 10, size: 4
removed item: 7, size: 3
removed item: 6, size: 2
removed item: 5, size: 1
removed item: 3, size: 0
removed item: Coconut, size: 3
removed item: Banana, size: 2
removed item: Orange, size: 1
removed item: Apple, size: 0
3 5
None
```

<a id="array-tree"></a>

## 1. 배열로 표현한 이진 힙 — 트리를 인덱스로 계산한다

이진 힙은 배열처럼 저장하지만 **거의 완전한 이진 트리(nearly complete binary tree)**로 해석하는 객체다. 마지막 층을 뺀 모든 층이 가득 차 있고, 마지막 층은 왼쪽부터 채워진다. 값은 n개이고 이를 힙 크기(heap size)라 한다. 루트는 배열의 첫 원소(index 0)다.

슬라이드의 n = 10 예제를 보자.

```text
index :  0   1   2  3  4  5  6  7  8  9
value : 16  14  10  8  7  9  3  2  4  1
```

```text
                        16
                  /          \
            14                  10
        /        \            /    \
    8               7       9       3
  /    \          /
2       4       1
```

노드 i의 부모와 자식은 계산으로 찾는다. 결과가 0과 n-1 사이여야 유효한 위치다.

- 부모: `(i - 1) >> 1`
- 왼쪽 자식: `2*i + 1`
- 오른쪽 자식: `2*i + 2`

`>> 1`은 2로 나눈 몫(내림)이다. `<< 1`은 2배다. 비트 연산이 낯설면 `// 2`, `* 2`로 써도 같은 결과다.

```python
a = [16, 14, 10, 8, 7, 9, 3, 2, 4, 1]
n = len(a)
print("n =", n, " 자식이 있는 노드: 0 ..", (n >> 1) - 1, " 잎: ", n >> 1, "..", n - 1)
for i in range(n):
    parent = (i - 1) >> 1 if i > 0 else None
    left = 2 * i + 1 if 2 * i + 1 < n else None
    right = 2 * i + 2 if 2 * i + 2 < n else None
    print(f"i={i} value={a[i]:2d} parent={parent} left={left} right={right}")
```

```text
n = 10  자식이 있는 노드: 0 .. 4  잎:  5 .. 9
i=0 value=16 parent=None left=1 right=2
i=1 value=14 parent=0 left=3 right=4
i=2 value=10 parent=0 left=5 right=6
i=3 value= 8 parent=1 left=7 right=8
i=4 value= 7 parent=1 left=9 right=None
i=5 value= 9 parent=2 left=None right=None
i=6 value= 3 parent=2 left=None right=None
i=7 value= 2 parent=3 left=None right=None
i=8 value= 4 parent=3 left=None right=None
i=9 value= 1 parent=4 left=None right=None
```

위 출력에서 `left=None`은 그 자식이 배열 밖(`>= n`)이라는 뜻이다. index 4는 왼쪽 자식(9)만 있고 오른쪽은 없다. 이런 노드가 최대 하나 있을 수 있어서, 코드에서 `right < n`을 반드시 확인한다.

**잎 노드의 범위.** 자식이 있는 노드는 `0 ... n//2 - 1`이다. n = 10이면 0–4이고, index 5–9는 잎이다. 그래서 반복 조건을 `while ind < n >> 1`로 쓴다. 이 조건이 참이면 왼쪽 자식은 반드시 존재한다. 오른쪽 자식만 따로 확인한다.

<a id="heap-property"></a>

## 2. 힙 성질 — max-heap과 min-heap

모든 이진 힙은 **힙 성질(heap property)**을 만족해야 한다.

- **max-heap:** 모든 노드의 값이 자식 값보다 크거나 같다. 루트가 전체 최댓값이다.
- **min-heap:** 모든 노드의 값이 자식 값보다 작거나 같다. 루트가 전체 최솟값이다.

형제끼리는 순서 조건이 없다. 위 그림에서 14와 10은 어느 쪽이 커도 된다. 또 "정렬되어 있다"와 "힙이다"는 다른 말이다. 힙은 부모-자식 관계만 지킨다.

힙인지 검사하려면 index 1부터 모든 노드에 대해 부모와 비교하면 된다. 모든 자식에는 부모가 하나뿐이어서 이 비교만으로 모든 부모-자식 쌍을 한 번씩 본다.

```python
def is_max_heap(a):
    for i in range(1, len(a)):
        if a[(i - 1) >> 1] < a[i]:       # 부모가 자식보다 작으면 위반
            return False
    return True


def is_min_heap(a):
    for i in range(1, len(a)):
        if a[(i - 1) >> 1] > a[i]:
            return False
    return True


print(is_max_heap([16, 14, 10, 8, 7, 9, 3, 2, 4, 1]))   # 슬라이드의 max-heap
print(is_max_heap([16, 4, 10, 14, 7, 9, 3, 2, 8, 1]))   # 인덱스 1이 깨짐
print(is_min_heap([1, 2, 3, 4, 5]))
print(is_max_heap([]), is_max_heap([7]))                 # 비거나 하나면 항상 True
print(is_max_heap([5, 5, 5]))                            # 같은 값도 허용(>=)
```

```text
True
False
True
True True
True
```

같은 값이 있어도 `>=`이므로 힙이다. 위반은 `부모 < 자식`(max-heap일 때)이다. 부등호 방향이 헷갈리면 "위반의 조건"을 먼저 쓰고 코드에 옮긴다.

<a id="height"></a>

## 3. 높이 — 왜 O(log n)인가

힙의 높이 h는 루트에서 가장 깊은 잎까지의 **간선 수**다. 층이 하나 늘 때마다 최대 노드 수가 두 배가 되므로 n개 노드의 높이는 `floor(log2 n)`이다. 슬라이드의 n = 10에서 h = 3이다(log2 10 = 3.32).

```python
for n in [1, 2, 3, 4, 7, 8, 10, 15, 16, 1000, 1_000_000]:
    h = n.bit_length() - 1        # floor(log2 n)
    print(f"n={n:>8}  height={h}")
```

```text
n=       1  height=0
n=       2  height=1
n=       3  height=1
n=       4  height=2
n=       7  height=2
n=       8  height=3
n=      10  height=3
n=      15  height=3
n=      16  height=4
n=    1000  height=9
n= 1000000  height=19
```

`n.bit_length() - 1`이 `floor(log2 n)`이다. 원소가 100만 개여도 높이는 19에 불과하다. `trickle_down`과 `bubble_up`은 한 층에 상수 시간을 쓰므로 둘 다 O(h) = O(log n)이다.

<a id="trickle-down"></a>

## 4. trickle_down(ind) — 위가 깨졌을 때 아래로 내린다

`trickle_down(ind)`은 **ind의 왼쪽·오른쪽 부분 트리가 이미 max-heap**이고, ind 노드만 힙 성질을 어길 수 있다고 가정한다. 잎은 그 자체로 힙이다. 동작은 네 단계다.

1. ind와 그 자식(한두 개) 중 값이 가장 큰 노드를 찾는다.
2. ind가 가장 크면 끝이다.
3. 자식이 가장 크면 그 자식과 ind를 교환한다.
4. 내려간 자식 위치에서 다시 같은 과정을 반복한다.

슬라이드 예제 `trickle_down(1)`이다. 인덱스 1의 값 4가 자식 14, 7보다 작다.

```text
                        16
                  /          \
            4                   10
        /        \            /    \
    14              7       9       3
  /    \          /
2       8       1
```

4는 더 큰 자식 14(index 3)와 교환된다. 이제 4가 index 3에 있고 자식은 2와 8이다.

```text
                        16
                  /          \
            14                  10
        /        \            /    \
    4               7       9       3
  /    \          /
2       8       1
```

4는 더 큰 자식 8(index 8)과 교환된다. index 8은 잎이어서 멈춘다.

```text
                        16
                  /          \
            14                  10
        /        \            /    \
    8               7       9       3
  /    \          /
2       4       1
```

```python
def trickle_down(a, ind, n):
    while ind < n >> 1:
        left = 2 * ind + 1
        right = left + 1
        largest = left if a[ind] < a[left] else ind
        if right < n and a[largest] < a[right]:
            largest = right
        if largest == ind:
            print(f"  index {ind} (값 {a[ind]}): 자식보다 작지 않다 -> 끝")
            return
        print(f"  index {ind} (값 {a[ind]}) <-> index {largest} (값 {a[largest]})")
        a[ind], a[largest] = a[largest], a[ind]
        print("  ", a)
        ind = largest


a = [16, 4, 10, 14, 7, 9, 3, 2, 8, 1]
print(a)
trickle_down(a, 1, len(a))
```

```text
[16, 4, 10, 14, 7, 9, 3, 2, 8, 1]
  index 1 (값 4) <-> index 3 (값 14)
   [16, 14, 10, 4, 7, 9, 3, 2, 8, 1]
  index 3 (값 4) <-> index 8 (값 8)
   [16, 14, 10, 8, 7, 9, 3, 2, 4, 1]
```

코드를 읽을 때의 확인 사항이다.

- `if a[ind] < a[left]: largest = left else: largest = ind`로 자신과 왼쪽 자식을 먼저 비교한다.
- `right < n`일 때만 오른쪽과 비교한다. 오른쪽이 없으면 `a[right]`가 범위 밖이다.
- 비교 대상은 **현재 largest**다. 자신이 아니라 방금 정한 largest와 오른쪽을 비교해야 한다.
- 교환했으면 `ind = largest`로 내려가고, 교환이 없으면 `return`한다.
- 값이 같으면 교환하지 않는다. `<`가 엄격한 비교여서다.

<a id="bubble-up"></a>

## 5. bubble_up(ind) — 아래가 커졌을 때 위로 올린다

`bubble_up(ind)`은 ind 노드가 부모보다 클 수 있다고 가정한다. 부모가 크거나 같으면 끝이다. ind가 더 크면 부모와 교환하고, 한 층 올라가 같은 과정을 루트까지 반복한다.

슬라이드의 `bubble_up(9)`이다. index 9에 15가 들어 있고 부모는 index 4의 7이다.

```text
                        16
                  /          \
            14                  10
        /        \            /    \
    8               7       9       3
  /    \          /
2       4       15
```

15와 7을 교환한다. 이제 15는 index 4이고 부모는 index 1의 14다.

```text
                        16
                  /          \
            14                  10
        /        \            /    \
    8               15      9       3
  /    \          /
2       4       7
```

15와 14를 교환한다. 부모가 16이어서 더 올라가지 않는다.

```text
                        16
                  /          \
            15                  10
        /        \            /    \
    8               14      9       3
  /    \          /
2       4       7
```

```python
def bubble_up(a, ind):
    parent = (ind - 1) >> 1
    while ind > 0 and a[parent] < a[ind]:
        print(f"  index {ind} (값 {a[ind]}) <-> 부모 index {parent} (값 {a[parent]})")
        a[ind], a[parent] = a[parent], a[ind]
        print("  ", a)
        ind = parent
        parent = (parent - 1) >> 1
    print(f"  멈춤: index {ind}")


a = [16, 14, 10, 8, 7, 9, 3, 2, 4, 15]
print(a)
bubble_up(a, 9)
```

```text
[16, 14, 10, 8, 7, 9, 3, 2, 4, 15]
  index 9 (값 15) <-> 부모 index 4 (값 7)
   [16, 14, 10, 8, 15, 9, 3, 2, 4, 7]
  index 4 (값 15) <-> 부모 index 1 (값 14)
   [16, 15, 10, 8, 14, 9, 3, 2, 4, 7]
  멈춤: index 1
```

`while ind > 0 and heap[parent] < heap[ind]`에서 `ind > 0`을 먼저 둔다. 루트의 부모 `(0 - 1) >> 1`은 -1이어서 음수 인덱스로 엉뚱한 값을 읽을 수 있기 때문이다. `and`는 앞이 거짓이면 뒤를 평가하지 않는다.

<a id="add-remove"></a>

## 6. add, get_max, remove_max

**add(x)(슬라이드에서는 insert).** 리스트 끝에 붙이고 `bubble_up(size - 1)`을 부른다. 새 값은 잎 자리에 들어가므로 위쪽 부모보다 클 수만 있다. 위로만 올리면 된다.

**get_max().** 비어 있으면 `None`, 아니면 `heap[0]`을 돌려준다. 제거하지 않는다.

**remove_max().** 비어 있으면 `None`이다. 아니면 다음 순서다.

1. 루트 값을 변수에 저장한다.
2. 마지막 값을 루트 자리에 덮어쓴다.
3. 리스트 끝을 `pop()`하고 크기를 줄인다.
4. `trickle_down(0)`으로 새 루트를 내린다.
5. 저장한 값을 반환한다.

마지막 값은 잎에서 왔으므로 작을 가능성이 높고, 루트에서 아래로 내려야 한다. 다음은 `[10, 7, 5, 3, 6]`에서 `remove_max`가 일어나는 모습이다. 루트 10을 저장하고, 마지막 6을 루트에 넣는다.

```text
        6
      /    \
    7       5
  /
3
```

6이 자식 7, 5 중 큰 7과 교환되어 `[7, 6, 5, 3]`이 된다. 6의 자식은 3뿐이고 6이 더 커서 멈춘다.

```text
        7
      /    \
    6       5
  /
3
```

아래 프로그램은 값을 하나씩 `add`하고 하나씩 `remove_max`한다.

```python
def trickle_down(a, ind, n):
    while ind < n >> 1:
        left = 2 * ind + 1
        right = left + 1
        largest = left if a[ind] < a[left] else ind
        if right < n and a[largest] < a[right]:
            largest = right
        if largest == ind:
            return
        a[ind], a[largest] = a[largest], a[ind]
        ind = largest


def bubble_up(a, ind):
    parent = (ind - 1) >> 1
    while ind > 0 and a[parent] < a[ind]:
        a[ind], a[parent] = a[parent], a[ind]
        ind = parent
        parent = (parent - 1) >> 1


def add(a, x):
    a.append(x)
    bubble_up(a, len(a) - 1)


def remove_max(a):
    if not a:
        return None
    top = a[0]
    a[0] = a[-1]
    a.pop()
    trickle_down(a, 0, len(a))
    return top


heap = []
for x in [3, 5, 7, 10, 6]:
    add(heap, x)
    print("add", x, "->", heap)
while heap:
    top = remove_max(heap)
    print("remove_max ->", top, " 남은 배열:", heap)
```

```text
add 3 -> [3]
add 5 -> [5, 3]
add 7 -> [7, 3, 5]
add 10 -> [10, 7, 5, 3]
add 6 -> [10, 7, 5, 3, 6]
remove_max -> 10  남은 배열: [7, 6, 5, 3]
remove_max -> 7  남은 배열: [6, 3, 5]
remove_max -> 6  남은 배열: [5, 3]
remove_max -> 5  남은 배열: [3]
remove_max -> 3  남은 배열: []
```

값이 큰 순서로 나오는 것이 확인된다. 이 성질이 heap sort와 우선순위 큐의 바탕이다.

<a id="heapsort"></a>

## 7. build와 heap sort — 확장

**build(heapify).** 임의의 배열을 max-heap으로 바꾼다. 값을 하나씩 `add`하면 O(n log n)이지만, 아래에서 위로 `trickle_down`을 하면 O(n)에 된다. 잎은 이미 힙이므로 **마지막 부모 `n//2 - 1`부터 0까지** 거꾸로 `trickle_down(i)`를 부른다. 이 순서를 지키면 `trickle_down`이 요구하는 조건(자식 쪽 부분 트리가 이미 힙)이 항상 성립한다. 대부분의 노드가 낮은 층에 있어서 전체가 O(n)이다.

**heap sort.** build 후 루트(최댓값)를 배열 끝과 교환한다. 힙 크기를 1 줄이고 `trickle_down(0)`으로 복구한다. 이를 반복하면 배열 뒤쪽부터 큰 값이 쌓여 오름차순이 된다. 별도 배열이 필요 없는 제자리 정렬(in-place)이고, 시간은 O(n log n)이다. 같은 값의 순서를 보존하지 않으므로 stable하지 않다.

```python
def trickle_down(a, ind, n):
    while ind < n >> 1:
        left = 2 * ind + 1
        right = left + 1
        largest = left if a[ind] < a[left] else ind
        if right < n and a[largest] < a[right]:
            largest = right
        if largest == ind:
            return
        a[ind], a[largest] = a[largest], a[ind]
        ind = largest


def build_max_heap(a):
    for i in range((len(a) >> 1) - 1, -1, -1):   # 마지막 부모부터 루트까지
        trickle_down(a, i, len(a))


def heap_sort(a):
    build_max_heap(a)
    print("build 후:", a)
    for end in range(len(a) - 1, 0, -1):
        a[0], a[end] = a[end], a[0]               # 최댓값을 뒤로 보낸다
        trickle_down(a, 0, end)                   # 힙 크기를 end로 줄여서 복구
        print(f"end={end}:", a)


data = [4, 10, 3, 5, 1, 8, 7]
heap_sort(data)
print(data)
```

```text
build 후: [10, 5, 8, 4, 1, 3, 7]
end=6: [8, 5, 7, 4, 1, 3, 10]
end=5: [7, 5, 3, 4, 1, 8, 10]
end=4: [5, 4, 3, 1, 7, 8, 10]
end=3: [4, 1, 3, 5, 7, 8, 10]
end=2: [3, 1, 4, 5, 7, 8, 10]
end=1: [1, 3, 4, 5, 7, 8, 10]
[1, 3, 4, 5, 7, 8, 10]
```

핵심은 `trickle_down(a, 0, end)`의 세 번째 인자다. 정렬이 끝난 뒤쪽을 힙에서 빼려고 **힙 크기만 줄인다**. `len(a)`를 그대로 쓰면 이미 자리를 잡은 값이 다시 올라온다.

<a id="priority-queue"></a>

## 8. 우선순위 큐 — 힙 위에 key를 얹는다

우선순위 큐(priority queue)는 각 항목에 key가 붙어 있고, key 순서대로 항목을 꺼내는 자료구조다. 보통 이진 힙으로 구현한다.

- **max-priority queue:** max-heap 기반. 가장 큰 key를 먼저 꺼낸다. 예: 가장 우선순위가 높은 job을 먼저 처리한다.
- **min-priority queue:** min-heap 기반. 가장 작은 key를 먼저 꺼낸다. 예: 발생 시각이 가장 이른 이벤트를 먼저 시뮬레이션한다.

슬라이드의 공개 인터페이스는 다음과 같다.

| 메서드 | 동작 | 시간 |
| --- | --- | --- |
| `MaxPriorityQueue(get_key)` | 빈 큐 생성. `get_key`가 없으면 항목 자체가 key | O(1) |
| `size()` | 항목 수 | O(1) |
| `is_empty()` | 비어 있으면 `True` | O(1) |
| `insert(data)` | 항목 추가 | O(log n) |
| `get_max()` | 최대 key 항목 반환(제거 안 함). 비면 `None` | O(1) |
| `remove_max()` | 최대 key 항목 제거 후 반환. 비면 `None` | O(log n) |

0절의 `c03` 예제가 슬라이드와 같은 출력을 낸다. `MaxPriorityQueue(lambda x: len(x))`는 key가 문자열 길이이므로 가장 긴 문자열이 먼저 나온다. **key를 음수로 바꾸면(`lambda x: -x`) 같은 클래스가 최소 우선순위 큐**가 된다. 힙 안의 `Node`는 `key`와 `data`를 따로 저장하고, 비교는 `key`로만 한다. 이 때문에 데이터가 `<`로 비교되지 않는 객체여도 쓸 수 있다.

key가 같은 항목들의 꺼내는 순서는 힙 구조에 따라 정해지며 입력 순서가 보장되지 않는다.

<a id="complexity"></a>

## 9. 복잡도

| 연산 | 시간 | 이유 |
| --- | --- | --- |
| `trickle_down` | O(log n) | 한 층씩 내려가며 최악에 맨 아래까지 |
| `bubble_up` | O(log n) | 한 층씩 올라가며 최악에 루트까지 |
| `size`, `is_empty`, `get_max` | O(1) | 값을 읽기만 한다 |
| `add` / `insert` | O(log n) | `append`는 상각 O(1), `bubble_up`이 지배 |
| `remove_max` | O(log n) | `pop`은 상각 O(1), `trickle_down`이 지배 |
| build | O(n) | 낮은 층에 노드가 많고 내려갈 거리가 짧다 |
| heap sort | O(n log n) | build O(n) + `trickle_down` n-1회 |
| 공간 | O(n) | 리스트 하나. heap sort는 추가 공간 O(1) |

재귀 `trickle_down`은 시간이 O(log n)이고, 호출 스택도 높이만큼 쌓이므로 추가 공간이 O(log n)이다. 반복 버전은 추가 공간 O(1)이다.

<a id="problems"></a>

## 10. 예시 문제와 답 코드

각 문제는 영어 문제문(교수님 숙제 스타일)과 한국어 힌트, 완성 답안으로 구성한다. 답안은 모두 그대로 실행된다.

### 10.1 문제 1 — HW9.1: trickle_down(2)의 각 단계

```text
H9.1 Using the binary tree view of a binary max-heap, illustrate the operation of
trickle_down(2) on the heap array [27, 17, 3, 16, 13, 10, 1, 5, 7, 12, 4, 8, 9, 0].
Draw each phase of the operation, including the initial and the final phases.
```

**힌트.** 이 배열은 index 2(값 3)만 힙 성질을 어긴다. 3의 자식은 index 5(10), index 6(1)이다.

초기 상태다. 현재 노드는 3이다.

```text
                            27
                    /                \
            17                              3
        /        \                      /        \
    16              13              10              1
  /    \          /    \          /    \          /
5       7       12      4       8       9       0
```

1단계. 자식 10, 1 중 큰 10과 교환한다. 3은 index 5로 내려간다. 자식은 index 11(8), 12(9)다.

```text
                            27
                    /                \
            17                              10
        /        \                      /        \
    16              13              3               1
  /    \          /    \          /    \          /
5       7       12      4       8       9       0
```

2단계. 자식 8, 9 중 큰 9와 교환한다. 3은 index 12로 내려가고, index 12에는 자식이 없다(`2*12+1 = 25 >= 14`).

```text
                            27
                    /                \
            17                              10
        /        \                      /        \
    16              13              9               1
  /    \          /    \          /    \          /
5       7       12      4       8       3       0
```

아래 프로그램이 각 단계를 배열로 출력한다. 위 세 트리와 같은 배열이다.

```python
def trickle_down(a, ind, n=None):
    if n is None:
        n = len(a)
    print("초기:", a, f"(현재 index {ind}, 값 {a[ind]})")
    step = 0
    while ind < n >> 1:
        left = 2 * ind + 1
        right = left + 1
        largest = left if a[ind] < a[left] else ind
        if right < n and a[largest] < a[right]:
            largest = right
        if largest == ind:
            break
        step += 1
        a[ind], a[largest] = a[largest], a[ind]
        print(f"{step}단계:", a, f"({a[largest]}이(가) index {ind} -> {largest}로 내려감)")
        ind = largest
    print("최종:", a, f"(index {ind}에서 멈춤)")


a = [27, 17, 3, 16, 13, 10, 1, 5, 7, 12, 4, 8, 9, 0]
trickle_down(a, 2)
```

```text
초기: [27, 17, 3, 16, 13, 10, 1, 5, 7, 12, 4, 8, 9, 0] (현재 index 2, 값 3)
1단계: [27, 17, 10, 16, 13, 3, 1, 5, 7, 12, 4, 8, 9, 0] (3이(가) index 2 -> 5로 내려감)
2단계: [27, 17, 10, 16, 13, 9, 1, 5, 7, 12, 4, 8, 3, 0] (3이(가) index 5 -> 12로 내려감)
최종: [27, 17, 10, 16, 13, 9, 1, 5, 7, 12, 4, 8, 3, 0] (index 12에서 멈춤)
```

### 10.2 문제 2 — HW9.2: 오름차순 정렬 배열은 min-heap인가

```text
H9.2 Is an array that is sorted in ascending order a min-heap? Why or why not?
```

**힌트.** 부모 인덱스는 항상 자식 인덱스보다 작다. 오름차순이면 앞쪽 값이 뒤쪽 값보다 작거나 같다.

**답.** 그렇다. 부모 `(i-1)>>1`은 자식 `i`보다 작은 인덱스이므로, 오름차순 배열에서 `a[부모] <= a[자식]`이 항상 성립한다. 이것이 min-heap 조건이다. 반대로 min-heap이 모두 정렬된 것은 아니다(마지막 줄 예).

```python
import random


def is_min_heap(a):
    for i in range(1, len(a)):
        if a[(i - 1) >> 1] > a[i]:
            return False
    return True


print(is_min_heap([1, 2, 3, 4, 5, 6, 7]))
print(is_min_heap([1, 2, 2, 2, 5]))      # 같은 값이 있어도 True
random.seed(0)
ok = True
for _ in range(1000):
    a = sorted(random.randint(0, 50) for _ in range(random.randint(0, 40)))
    ok = ok and is_min_heap(a)
print("정렬된 배열 1000개 모두 min-heap:", ok)
print(is_min_heap([5, 4, 3, 2, 1]))      # 내림차순은 min-heap이 아니다
print(is_min_heap([1, 5, 2, 9, 6, 3]))   # min-heap이지만 정렬은 아님
```

```text
True
True
정렬된 배열 1000개 모두 min-heap: True
False
True
```

### 10.3 문제 3 — HW9.3: 주어진 배열은 max-heap인가

```text
H9.3 Does the array [23, 17, 14, 6, 13, 10, 1, 5, 7, 12] represent a max-heap?
Why or why not?
```

**힌트.** 각 부모와 두 자식을 인덱스 순서로 확인한다. 위반 하나면 max-heap이 아니다.

손으로 확인하면 다음과 같다.

| 부모 index (값) | 자식 index (값) | 결과 |
| --- | --- | --- |
| 0 (23) | 1 (17), 2 (14) | 통과 |
| 1 (17) | 3 (6), 4 (13) | 통과 |
| 2 (14) | 5 (10), 6 (1) | 통과 |
| 3 (6) | 7 (5), 8 (7) | **6 < 7 위반** |
| 4 (13) | 9 (12) | 통과 |

**답.** 아니다. index 3의 값 6이 자식 index 8의 값 7보다 작다. 프로그램은 위반을 모두 찾아 준다. 6과 7을 맞바꾸면 힙이 된다.

```python
def violations(a):
    bad = []
    for i in range(1, len(a)):
        p = (i - 1) >> 1
        if a[p] < a[i]:
            bad.append((p, a[p], i, a[i]))
    return bad


def is_max_heap(a):
    return len(violations(a)) == 0


a = [23, 17, 14, 6, 13, 10, 1, 5, 7, 12]
print(is_max_heap(a))
for p, pv, c, cv in violations(a):
    print(f"부모 index {p} (값 {pv}) < 자식 index {c} (값 {cv})")
b = a[:]
b[3], b[8] = b[8], b[3]          # 6과 7을 맞바꾸면
print(b, is_max_heap(b))
```

```text
False
부모 index 3 (값 6) < 자식 index 8 (값 7)
[23, 17, 14, 7, 13, 10, 1, 5, 6, 12] True
```

### 10.4 문제 4 — HW9.4: bubble_up(12)의 각 단계

```text
H9.4 Using the binary tree view of a binary max-heap, illustrate the operation of
bubble_up(12) on the heap array [17, 13, 8, 10, 9, 7, 1, 4, 0, 5, 2, 6, 20].
Draw each phase of the operation, including the initial and the final phases.
```

**힌트.** index 12의 부모는 `(12-1)>>1 = 5`, 그 부모는 `2`, 그 부모는 `0`이다. 값 20은 루트까지 올라갈 수 있다.

초기 상태다. 현재 노드는 20이다.

```text
                            17
                    /                \
            13                              8
        /        \                      /      \
    10              9               7           1
  /    \          /    \          /    \
4       0       5       2       6       20
```

1단계. 부모 index 5(7)보다 크므로 교환한다.

```text
                            17
                    /                \
            13                              8
        /        \                      /      \
    10              9               20          1
  /    \          /    \          /    \
4       0       5       2       6       7
```

2단계. 부모 index 2(8)보다 크므로 교환한다.

```text
                            17
                    /                \
            13                              20
        /        \                      /      \
    10              9               8           1
  /    \          /    \          /    \
4       0       5       2       6       7
```

3단계(최종). 부모 index 0(17)보다 크므로 교환한다. 루트에 도달해 멈춘다.

```text
                            20
                    /                \
            13                              17
        /        \                      /      \
    10              9               8           1
  /    \          /    \          /    \
4       0       5       2       6       7
```

```python
def bubble_up(a, ind):
    print("초기:", a, f"(index {ind}, 값 {a[ind]})")
    parent = (ind - 1) >> 1
    step = 0
    while ind > 0 and a[parent] < a[ind]:
        step += 1
        a[ind], a[parent] = a[parent], a[ind]
        print(f"{step}단계:", a, f"({a[parent]}이(가) index {ind} -> {parent}로 올라감)")
        ind = parent
        parent = (parent - 1) >> 1
    print("최종:", a, f"(index {ind}에서 멈춤)")


a = [17, 13, 8, 10, 9, 7, 1, 4, 0, 5, 2, 6, 20]
bubble_up(a, 12)
```

```text
초기: [17, 13, 8, 10, 9, 7, 1, 4, 0, 5, 2, 6, 20] (index 12, 값 20)
1단계: [17, 13, 8, 10, 9, 20, 1, 4, 0, 5, 2, 6, 7] (20이(가) index 12 -> 5로 올라감)
2단계: [17, 13, 20, 10, 9, 8, 1, 4, 0, 5, 2, 6, 7] (20이(가) index 5 -> 2로 올라감)
3단계: [20, 13, 17, 10, 9, 8, 1, 4, 0, 5, 2, 6, 7] (20이(가) index 2 -> 0로 올라감)
최종: [20, 13, 17, 10, 9, 8, 1, 4, 0, 5, 2, 6, 7] (index 0에서 멈춤)
```

### 10.5 문제 5 — HW9.5: 재귀 trickle_down

```text
H9.5 Write and test a recursive version of the trickle_down(index) method, including
the base-case condition, the base-case operations and the recursive step.
What is the time complexity of this operation?
```

**힌트.** 반복문의 "자식이 있는 동안"이 재귀의 기저 조건이 된다. 기저는 "왼쪽 자식이 배열 밖이면 잎이므로 아무것도 하지 않는다"이다. 재귀 단계는 "더 큰 자식과 교환하고, 그 자식에 대해 다시 호출한다"이다.

**답.** 시간 복잡도는 O(log n)이다. 한 번 호출할 때마다 한 층 내려가고 힙의 높이가 O(log n)이기 때문이다. 재귀 호출 깊이도 최대 h이므로 호출 스택 공간이 O(log n)이다. 반복 버전은 추가 공간이 O(1)이다.

```python
import random


class MaxHeap:
    def __init__(self, data=None):
        self.heap = [] if data is None else list(data)

    def trickle_down(self, ind):
        n = len(self.heap)
        left = 2 * ind + 1
        right = left + 1
        if left >= n:                      # 기저: 자식이 없다(잎) -> 할 일 없음
            return
        largest = left                     # 왼쪽 자식이 있다고 가정하고 시작
        if right < n and self.heap[right] > self.heap[left]:
            largest = right
        if self.heap[largest] > self.heap[ind]:
            self.heap[ind], self.heap[largest] = self.heap[largest], self.heap[ind]
            self.trickle_down(largest)     # 재귀: 내려간 자리에서 계속
        # 아니면 힙 성질 만족 -> 기저, 그냥 끝

    def trickle_down_iter(self, ind):      # 비교용 반복 버전
        n = len(self.heap)
        while ind < n >> 1:
            left = 2 * ind + 1
            right = left + 1
            largest = left if self.heap[ind] < self.heap[left] else ind
            if right < n and self.heap[largest] < self.heap[right]:
                largest = right
            if largest == ind:
                return
            self.heap[ind], self.heap[largest] = self.heap[largest], self.heap[ind]
            ind = largest


h = MaxHeap([27, 17, 3, 16, 13, 10, 1, 5, 7, 12, 4, 8, 9, 0])
h.trickle_down(2)
print(h.heap)

random.seed(1)
same = True
for _ in range(2000):
    n = random.randint(1, 30)
    data = [random.randint(0, 20) for _ in range(n)]
    i = random.randint(0, n - 1)
    h1, h2 = MaxHeap(data), MaxHeap(data)
    h1.trickle_down(i)
    h2.trickle_down_iter(i)
    same = same and h1.heap == h2.heap
print("반복 버전과 결과 같음:", same)
MaxHeap([]).trickle_down(0)                 # 빈 힙: 아무 일도 없다
print("빈 힙 OK")
```

```text
[27, 17, 10, 16, 13, 9, 1, 5, 7, 12, 4, 8, 3, 0]
반복 버전과 결과 같음: True
빈 힙 OK
```

### 10.6 문제 6 — 빈칸 완성형: 우선순위 큐의 bubble_up, insert, remove_max

```text
Complete the class MaxPriorityQueue below. The heap is stored in a Python list of
Node objects (key, data); index 0 is the root. Implement __bubble_up(ind),
insert(data) and remove_max(). remove_max() returns None for an empty queue.
Do not use heapq or sorted().
```

주어진 skeleton이다. 이 세 곳을 채운다.

```text
class MaxPriorityQueue:
    class Node:
        def __init__(self, key, data):
            self.key = key
            self.data = data

    def __init__(self, get_key=lambda x: x):
        self.__get_key = get_key
        self.__heap = []
        self.__size = 0

    def size(self):          ...  # given
    def is_empty(self):      ...  # given
    def __trickle_down(self, ind):  ...  # given
    def get_max(self):       ...  # given

    def __bubble_up(self, ind):
        # TODO

    def insert(self, data):
        # TODO

    def remove_max(self):
        # TODO
```

**힌트.** `insert`는 key를 `get_key(data)`로 만들어 `Node`에 넣고, 리스트 끝에 붙이고, `size`를 늘리고, `__bubble_up(size - 1)`을 부른다. `remove_max`는 비어 있으면 `None`, 아니면 루트 노드를 저장하고, 마지막 노드를 루트에 넣고, `pop()`, `size`를 줄이고, `__trickle_down(0)` 후 `node.data`를 반환한다. 비교는 `.key`로 한다.

다음은 완성한 클래스와 테스트다. key가 같은 `pear`, `kiwi`, `plum`의 꺼내는 순서는 힙 구조로 정해진 것이다.

```python
class MaxPriorityQueue:
    class Node:
        def __init__(self, key, data):
            self.key = key
            self.data = data

    def __init__(self, get_key=lambda x: x):
        self.__get_key = get_key
        self.__heap = []
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def __trickle_down(self, ind):
        while ind < self.__size >> 1:
            left = (ind << 1) + 1
            right = left + 1
            if self.__heap[ind].key < self.__heap[left].key:
                largest = left
            else:
                largest = ind
            if right < self.__size and \
                    self.__heap[largest].key < self.__heap[right].key:
                largest = right
            if largest != ind:
                temp = self.__heap[ind]
                self.__heap[ind] = self.__heap[largest]
                self.__heap[largest] = temp
            else:
                return
            ind = largest

    def __bubble_up(self, ind):
        parent = (ind - 1) >> 1
        while ind > 0 and self.__heap[parent].key < self.__heap[ind].key:
            temp = self.__heap[ind]
            self.__heap[ind] = self.__heap[parent]
            self.__heap[parent] = temp
            ind = parent
            parent = (parent - 1) >> 1

    def insert(self, data):
        node = MaxPriorityQueue.Node(self.__get_key(data), data)
        self.__heap.append(node)
        self.__size += 1
        self.__bubble_up(self.__size - 1)

    def get_max(self):
        return None if self.__size == 0 else self.__heap[0].data

    def remove_max(self):
        if self.__size == 0:
            return None
        node = self.__heap[0]
        self.__heap[0] = self.__heap[self.__size - 1]
        self.__heap.pop()
        self.__size -= 1
        self.__trickle_down(0)
        return node.data


queue = MaxPriorityQueue(lambda s: len(s))
print(queue.remove_max(), queue.get_max(), queue.is_empty())
for word in ["pear", "fig", "banana", "kiwi", "apple", "plum"]:
    queue.insert(word)
    print(f"insert {word:6} -> max = {queue.get_max()}, size = {queue.size()}")
while not queue.is_empty():
    print("remove_max:", queue.remove_max())
print(queue.size(), queue.remove_max())
```

```text
None None True
insert pear   -> max = pear, size = 1
insert fig    -> max = pear, size = 2
insert banana -> max = banana, size = 3
insert kiwi   -> max = banana, size = 4
insert apple  -> max = banana, size = 5
insert plum   -> max = banana, size = 6
remove_max: banana
remove_max: apple
remove_max: kiwi
remove_max: plum
remove_max: pear
remove_max: fig
0 None
```

### 10.7 문제 7 — heap sort를 처음부터 작성

```text
Write a function heap_sort(a) that sorts the list a in ascending order in place using
a binary max-heap (zero-based indexing). Do not use heapq, sort() or sorted().
State its time complexity.
```

**힌트.** 1) 마지막 부모부터 0까지 `trickle_down`으로 max-heap을 만든다. 2) 루트와 `end` 위치를 교환하고, 힙 크기를 `end`로 줄여 `trickle_down(0)`을 한다. 시간 복잡도는 build O(n) + n-1번의 O(log n) = O(n log n)이다.

```python
import random


def trickle_down(a, ind, n):
    while ind < n >> 1:
        left = 2 * ind + 1
        right = left + 1
        largest = left if a[ind] < a[left] else ind
        if right < n and a[largest] < a[right]:
            largest = right
        if largest == ind:
            return
        a[ind], a[largest] = a[largest], a[ind]
        ind = largest


def heap_sort(a):
    n = len(a)
    for i in range((n >> 1) - 1, -1, -1):     # 1) max-heap 만들기 O(n)
        trickle_down(a, i, n)
    for end in range(n - 1, 0, -1):           # 2) 최댓값을 뒤로 보내기 O(n log n)
        a[0], a[end] = a[end], a[0]
        trickle_down(a, 0, end)


data = [9, 4, 7, 1, 8, 2, 6, 3, 5]
heap_sort(data)
print(data)

random.seed(2)
ok = True
for _ in range(500):
    x = [random.randint(-20, 20) for _ in range(random.randint(0, 25))]
    y = x[:]
    heap_sort(y)
    ok = ok and y == sorted(x)
print("sorted()와 같음:", ok)
e = []
heap_sort(e)
print(e)
```

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9]
sorted()와 같음: True
[]
```

### 10.8 문제 8 — 우선순위 큐로 job 처리 순서 구하기

```text
Using the MaxPriorityQueue class, process the jobs (priority, name) in order of
decreasing priority. Then use the same class as a min-priority queue to process
events (time, name) in order of increasing time.
```

**힌트.** `get_key=lambda job: job[0]`으로 우선순위를 key로 쓴다. 최소부터 꺼내려면 key를 `-e[0]`로 만든다.

```python
class MaxPriorityQueue:
    class Node:
        def __init__(self, key, data):
            self.key = key
            self.data = data

    def __init__(self, get_key=lambda x: x):
        self.__get_key = get_key
        self.__heap = []
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def __trickle_down(self, ind):
        while ind < self.__size >> 1:
            left = (ind << 1) + 1
            right = left + 1
            if self.__heap[ind].key < self.__heap[left].key:
                largest = left
            else:
                largest = ind
            if right < self.__size and \
                    self.__heap[largest].key < self.__heap[right].key:
                largest = right
            if largest != ind:
                temp = self.__heap[ind]
                self.__heap[ind] = self.__heap[largest]
                self.__heap[largest] = temp
            else:
                return
            ind = largest

    def __bubble_up(self, ind):
        parent = (ind - 1) >> 1
        while ind > 0 and self.__heap[parent].key < self.__heap[ind].key:
            temp = self.__heap[ind]
            self.__heap[ind] = self.__heap[parent]
            self.__heap[parent] = temp
            ind = parent
            parent = (parent - 1) >> 1

    def insert(self, data):
        node = MaxPriorityQueue.Node(self.__get_key(data), data)
        self.__heap.append(node)
        self.__size += 1
        self.__bubble_up(self.__size - 1)

    def get_max(self):
        return None if self.__size == 0 else self.__heap[0].data

    def remove_max(self):
        if self.__size == 0:
            return None
        node = self.__heap[0]
        self.__heap[0] = self.__heap[self.__size - 1]
        self.__heap.pop()
        self.__size -= 1
        self.__trickle_down(0)
        return node.data


# (priority, job name): priority가 큰 job을 먼저 처리한다
jobs = [(2, "backup"), (9, "deploy"), (5, "email"), (7, "report"), (1, "cleanup")]
queue = MaxPriorityQueue(lambda job: job[0])
for job in jobs:
    queue.insert(job)
print("next:", queue.get_max())
order = []
while not queue.is_empty():
    order.append(queue.remove_max()[1])
print(order)

# 최소 우선순위: 이벤트 시각이 가장 작은 것부터 (key = -time)
events = MaxPriorityQueue(lambda e: -e[0])
for e in [(3.5, "C"), (0.5, "A"), (2.0, "B"), (9.0, "D")]:
    events.insert(e)
while not events.is_empty():
    t, name = events.remove_max()
    print(f"t={t}: {name}")
```

```text
next: (9, 'deploy')
['deploy', 'report', 'email', 'backup', 'cleanup']
t=0.5: A
t=2.0: B
t=3.5: C
t=9.0: D
```

### 10.9 문제 9 — k largest: 크기 k의 min-heap

```text
Write k_largest(nums, k) that returns the k largest values of nums in descending order.
Use a min-heap of size at most k that you implement yourself (no heapq, no sort).
If k is larger than len(nums), return all values. What is the time complexity?
```

**힌트.** 힙에 "지금까지 본 큰 값 k개"만 둔다. 가장 작은 값이 루트에 있으므로, 새 값이 루트보다 크면 루트를 빼고 새 값을 넣는다. 원소마다 O(log k)이므로 전체는 O(n log k)다. 꺼낸 순서가 오름차순이어서 마지막에 뒤집는다.

```python
import random


class MinHeap:
    def __init__(self):
        self.heap = []

    def size(self):
        return len(self.heap)

    def peek(self):
        return self.heap[0]

    def add(self, x):
        self.heap.append(x)
        ind = len(self.heap) - 1
        parent = (ind - 1) >> 1
        while ind > 0 and self.heap[ind] < self.heap[parent]:
            self.heap[ind], self.heap[parent] = self.heap[parent], self.heap[ind]
            ind = parent
            parent = (parent - 1) >> 1

    def remove_min(self):
        top = self.heap[0]
        self.heap[0] = self.heap[-1]
        self.heap.pop()
        n = len(self.heap)
        ind = 0
        while ind < n >> 1:
            left = 2 * ind + 1
            right = left + 1
            smallest = left if self.heap[left] < self.heap[ind] else ind
            if right < n and self.heap[right] < self.heap[smallest]:
                smallest = right
            if smallest == ind:
                break
            self.heap[ind], self.heap[smallest] = self.heap[smallest], self.heap[ind]
            ind = smallest
        return top


def k_largest(nums, k):
    """가장 큰 k개를 내림차순 리스트로 반환. O(n log k)"""
    if k <= 0:
        return []
    heap = MinHeap()                    # 지금까지 본 값 중 큰 k개만 보관
    for x in nums:
        if heap.size() < k:
            heap.add(x)
        elif x > heap.peek():           # 가장 작은 것보다 크면 교체
            heap.remove_min()
            heap.add(x)
    result = []
    while heap.size() > 0:
        result.append(heap.remove_min())
    result.reverse()                    # 작은 것부터 나왔으므로 뒤집는다
    return result


print(k_largest([5, 1, 9, 3, 7, 8, 2], 3))
print(k_largest([4, 4, 1], 5))
print(k_largest([1, 2], 0))
random.seed(3)
ok = True
for _ in range(300):
    x = [random.randint(0, 30) for _ in range(random.randint(0, 40))]
    k = random.randint(0, 10)
    ok = ok and k_largest(x, k) == sorted(x, reverse=True)[:k]
print("sorted 결과와 같음:", ok)
```

```text
[9, 8, 7]
[4, 4, 1]
[]
sorted 결과와 같음: True
```

### 10.10 문제 10 — 변형: increase_key와 delete_at

```text
Add two methods to MaxHeap.
increase_key(ind, new_value): replace heap[ind] by a larger value and restore the heap.
delete_at(ind): remove and return the value at index ind and restore the heap.
```

**힌트.** `increase_key`는 값이 커졌으니 `bubble_up`만 하면 된다. `delete_at`은 마지막 값을 꺼내 지운 자리에 넣는다. 그 값은 새 자리의 부모보다 커서 올라갈 수도, 자식보다 작아서 내려갈 수도 있다. 그래서 `bubble_up`과 `trickle_down`을 모두 부른다. 둘 중 하나만 실제로 움직인다. 지운 자리가 마지막 원소였다면 값을 다시 채우지 않는다.

```python
class MaxHeap:
    def __init__(self, data=None):
        self.heap = [] if data is None else list(data)

    def trickle_down(self, ind):
        n = len(self.heap)
        while ind < n >> 1:
            left = 2 * ind + 1
            right = left + 1
            largest = left if self.heap[ind] < self.heap[left] else ind
            if right < n and self.heap[largest] < self.heap[right]:
                largest = right
            if largest == ind:
                return
            self.heap[ind], self.heap[largest] = self.heap[largest], self.heap[ind]
            ind = largest

    def bubble_up(self, ind):
        parent = (ind - 1) >> 1
        while ind > 0 and self.heap[parent] < self.heap[ind]:
            self.heap[ind], self.heap[parent] = self.heap[parent], self.heap[ind]
            ind = parent
            parent = (parent - 1) >> 1

    def increase_key(self, ind, new_value):
        if new_value < self.heap[ind]:
            raise ValueError("new value is smaller")
        self.heap[ind] = new_value
        self.bubble_up(ind)              # 값이 커졌으니 위로만 갈 수 있다

    def delete_at(self, ind):
        if ind < 0 or ind >= len(self.heap):
            raise IndexError("bad index")
        removed = self.heap[ind]
        last = self.heap.pop()           # 마지막 값을 꺼낸다
        if ind < len(self.heap):         # 지운 자리가 마지막이 아니었다면
            self.heap[ind] = last        # 그 자리에 채워 넣고
            self.bubble_up(ind)          # 위로 갈 수도,
            self.trickle_down(ind)       # 아래로 갈 수도 있다 (둘 중 하나만 실제로 움직임)
        return removed

    def is_valid(self):
        return all(self.heap[(i - 1) >> 1] >= self.heap[i]
                   for i in range(1, len(self.heap)))


h = MaxHeap([50, 30, 40, 10, 20, 35, 5])
print(h.heap, h.is_valid())
h.increase_key(4, 45)                    # 20 -> 45
print(h.heap, h.is_valid())
print(h.delete_at(1), h.heap, h.is_valid())
print(h.delete_at(0), h.heap, h.is_valid())
print(h.delete_at(len(h.heap) - 1), h.heap, h.is_valid())
```

```text
[50, 30, 40, 10, 20, 35, 5] True
[50, 45, 40, 10, 30, 35, 5] True
45 [50, 30, 40, 10, 5, 35] True
50 [40, 30, 35, 10, 5] True
5 [40, 30, 35, 10] True
```

<a id="pitfalls"></a>

## 11. 흔한 실수

| 증상 / 코드 | 원인 | 고치는 방법 |
| --- | --- | --- |
| 첫 노드를 1로 놓고 `2*i`, `2*i+1`을 쓴다 | 이 수업은 0부터 시작한다 | 부모 `(i-1)>>1`, 자식 `2i+1`, `2i+2` |
| `IndexError: list index out of range` (오른쪽 자식) | 자식이 하나뿐인 노드를 놓침 | `right < size`를 확인한 뒤 비교한다 |
| 루트에서 `bubble_up`이 음수 인덱스를 읽는다 | `ind > 0` 확인이 없다 | `while ind > 0 and ...` |
| 오른쪽 자식을 `ind`와 비교한다 | 왼쪽과 비교해 정한 `largest`와 비교해야 한다 | `heap[largest] < heap[right]` |
| `remove_max` 뒤 힙이 깨진다 | `trickle_down(0)`을 빠뜨렸다 | 마지막 값을 루트에 넣고 반드시 내린다 |
| `remove_max`에서 `size`가 그대로다 | `pop()`만 하고 `size`를 줄이지 않았다 | `self.__size -= 1` 후에 `trickle_down`을 부른다 |
| 빈 힙에서 `remove_max`가 `IndexError` | 빈 경우를 먼저 처리하지 않았다 | `if size == 0: return None` |
| heap sort가 정렬이 안 된다 | `trickle_down`에 `len(a)`를 계속 넘겼다 | 크기 인자를 `end`로 줄인다 |
| build를 0부터 위에서 아래로 한다 | 아래 부분 트리가 먼저 힙이어야 한다 | `n//2-1`부터 0까지 거꾸로 |
| max-heap 검사에서 `<=`를 쓴다 | 위반 조건을 반대로 썼다 | max-heap 위반은 `부모 < 자식` |
| 배열을 정렬하면 힙이라고 생각한다 | 내림차순 정렬은 max-heap이지만 오름차순은 min-heap이다 | 부모-자식 관계만 확인한다 |
| `MaxHeap(data)`가 입력 배열을 바꾼다 | 리스트를 복사하지 않고 참조한다 | `list(data)`로 복사한다 |
| min-heap으로 바꿨는데 `<` 방향이 섞인다 | 일부만 바꿨다 | 모든 비교를 한 번에 반대로 점검한다 |
