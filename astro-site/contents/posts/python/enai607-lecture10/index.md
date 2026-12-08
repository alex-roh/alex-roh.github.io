---
title: "[ENAI607] Lecture 10 — 그래프, BFS, DFS와 flood fill"
description: "그래프 용어·인접 리스트/행렬·BFS(queue)·재귀 DFS(색과 시간)·격자 그래프를 정리하고 flood fill, 길이가 3의 배수인 walk 등 예시 문제를 코드로 푸는 Python 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
series: "ENAI607 Python Programming"
seriesOrder: 10
---

지도에서 한 도시에서 다른 도시까지 가장 적은 도로 수로 가는 길을 찾고 싶다. 사진 편집기에서 한 점을 클릭하면 같은 색으로 이어진 영역이 한꺼번에 다른 색으로 바뀐다. 두 문제는 모두 **그래프(graph)** 에서 점을 하나씩 "발견"해 가는 탐색으로 풀린다. 이 글은 그래프의 용어, 저장 방식, **너비 우선 탐색(BFS, breadth-first search)** 과 **깊이 우선 탐색(DFS, depth-first search)** 을 설명한다. 그다음 숙제 10의 두 문제(flood fill, 길이가 3의 배수인 walk)와 비슷한 응용 문제를 전체 코드로 풀어 본다.

**읽는 순서:** 처음이면 1–8절로 개념을 익히고 "예시 문제와 답 코드"로 간다. 코드만 급하면 0절의 클래스를 복사한 뒤 문제 틀에 맞춘다. 마지막 절에는 자주 하는 실수를 표로 모았다.

짧은 `python` 블록은 import를 포함한 독립 예제다. 바로 아래 `text` 블록은 그 코드를 실제로 실행한 출력이다. 코드는 Python 3.14에서 `python -I`로 실행해 확인했다. 교수님 슬라이드의 이름(`Graph`, `Node`, `dist`, `pred`, `is_marked`, `color`, `start`, `end`, `adj_list`)을 가능한 한 그대로 썼다.

## 빠른 목차 — 작업과 키워드로 찾기

| 찾는 작업 / 키워드 | 바로가기 |
| --- | --- |
| 복사해서 쓰는 Graph 클래스 | [0. 핵심 요약표](#quick-reference) |
| V, E, 방향/무방향, path, cycle, tree, DAG | [1. 그래프 용어](#terms) |
| 인접 리스트와 인접 행렬 | [2. 그래프 표현](#representation) |
| queue, `dist`, `pred`, 최단 경로 | [3. BFS](#bfs) |
| 경로 복원, 도달 가능성 | [4. BFS로 최단 경로 구하기](#shortest-path) |
| `White/Gray/Black`, `start`/`end`, 재귀 | [5. DFS](#dfs) |
| stack으로 DFS, 재귀 한계 | [6. 반복문 DFS](#dfs-iter) |
| 격자·상태 그래프, 이웃을 즉석에서 만들기 | [7. 그래프를 만들지 않고 탐색하기](#on-the-fly) |
| `O(V+E)`의 이유, BFS와 DFS 비교, A* 한 줄 | [8. 복잡도와 정리](#complexity) |
| flood fill | [문제 1, 2](#p1) |
| 길이가 3의 배수인 walk | [문제 3](#p3) |
| 섬 개수, 연결 성분 | [문제 4](#p4) |
| 미로 최단 경로 | [문제 5](#p5) |
| cycle 찾기, 위상 정렬 | [문제 6](#p6) |
| `has_path`, 무방향 cycle | [문제 7](#p7) |
| 빈칸 채우기 Graph 클래스 | [문제 8](#p8) |
| 인접 행렬 변환 | [문제 9](#p9) |
| 자주 하는 실수 | [흔한 실수](#pitfalls) |

<a id="quick-reference"></a>

## 0. 핵심 요약표

| 하고 싶은 일 | 쓰는 도구 | 핵심 한 줄 |
| --- | --- | --- |
| 최단 거리(간선 수) | BFS + queue | 발견할 때 `dist[v] = dist[u] + 1` |
| 경로 복원 | `pred` 배열 | `t`에서 `pred`를 따라 `s`까지 올라간 뒤 뒤집는다 |
| 도달 가능한 점 모두 | BFS 또는 DFS | 표시(marked)한 점은 다시 넣지 않는다 |
| cycle 찾기(방향) | DFS의 Gray 점 | Gray인 점을 다시 만나면 cycle |
| 위상 정렬 | DFS의 `end` | `end`가 큰 순서로 늘어놓는다 |
| 연결 성분 개수 | 모든 점에서 시작 | 아직 못 본 점에서 탐색을 시작할 때마다 +1 |
| 격자·상태 탐색 | 이웃을 함수로 계산 | 그래프를 미리 만들지 않는다 |
| 시간 / 공간 | 인접 리스트 | `O(V + E)` / `O(V + E)` |

아래 클래스를 통째로 복사해 쓸 수 있다. 점은 `0 ... NV-1`로 번호를 붙이고 `adj_list[u]`는 `u`의 (나가는) 이웃 목록이다.

```python
import math
from collections import deque


class Graph:
    def __init__(self, adj_list):
        self.adj = adj_list
        self.n = len(adj_list)

    @staticmethod
    def from_edges(n, edges, directed=False):
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)
            if not directed:
                adj[v].append(u)
        return Graph(adj)

    # BFS: 거리와 predecessor
    def bfs(self, s):
        dist = [math.inf] * self.n
        pred = [None] * self.n
        dist[s] = 0
        queue = deque([s])
        while queue:
            u = queue.popleft()
            for v in self.adj[u]:
                if dist[v] == math.inf:      # 아직 발견 못 한 점
                    dist[v] = dist[u] + 1
                    pred[v] = u
                    queue.append(v)
        return dist, pred

    # BFS로 s에서 t까지 최단 경로 (없으면 None)
    def shortest_path(self, s, t):
        dist, pred = self.bfs(s)
        if dist[t] == math.inf:
            return None
        path = [t]
        while path[-1] != s:
            path.append(pred[path[-1]])
        return path[::-1]

    # 재귀 DFS: 색과 시간
    def dfs_all(self):
        color = ['White'] * self.n
        start = [None] * self.n
        end = [None] * self.n
        pred = [None] * self.n
        self._time = 0

        def visit(u):
            color[u] = 'Gray'
            self._time += 1
            start[u] = self._time
            for v in self.adj[u]:
                if color[v] == 'White':
                    pred[v] = u
                    visit(v)
            color[u] = 'Black'
            self._time += 1
            end[u] = self._time

        for u in range(self.n):
            if color[u] == 'White':
                visit(u)
        return start, end, pred

    # stack을 쓰는 DFS (발견 순서만)
    def dfs_iter(self, s):
        seen = set()
        order = []
        stack = [s]
        while stack:
            u = stack.pop()
            if u in seen:
                continue
            seen.add(u)
            order.append(u)
            for v in reversed(self.adj[u]):
                if v not in seen:
                    stack.append(v)
        return order


# 격자에서 상하좌우 이웃을 즉석에서 만드는 틀
DIRS = [(-1, 0), (1, 0), (0, -1), (0, 1)]

def grid_neighbors(grid, r, c):
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < len(grid) and 0 <= nc < len(grid[0]):
            yield nr, nc


g = Graph([[1, 4], [0, 5], [3, 5, 6], [2, 6, 7], [0], [1, 2, 6], [2, 3, 5, 7], [3, 6]])
print(g.bfs(1))
print(g.shortest_path(1, 7))
print(g.dfs_iter(1))
print(list(grid_neighbors([[0, 0], [0, 0]], 0, 0)))
```

```text
([1, 0, 2, 3, 2, 1, 2, 3], [1, None, 5, 2, 0, 1, 5, 6])
[1, 5, 6, 7]
[1, 0, 4, 5, 2, 3, 6, 7]
[(1, 0), (0, 1)]
```

<a id="terms"></a>

## 1. 그래프 용어

### 1.1 V와 E

**그래프(graph)** 는 두 집합의 쌍 `(V, E)`다. `V`는 **점(vertex, node)** 의 집합이고 `E`는 **간선(edge, link)** 의 집합이다. 간선은 `V`의 원소 두 개로 이루어진 쌍이다. 점의 수를 `NV`, 간선의 수를 `NE`라고 쓴다.

| 종류 | 간선 | 병렬 간선 | 자기 루프(self-loop) |
| --- | --- | --- | --- |
| 무방향(undirected) | 순서 없는 쌍 `(u, v)` | 없다 | 없다 (`u != v`) |
| 방향(directed) | 순서 있는 쌍 `u → v` | 없다 | 가능하다 (`u → u`) |

방향 그래프에서 `u → v`는 `u`에서 `v`로 갈 수 있다는 뜻이다. 반대로 가려면 `v → u`가 따로 있어야 한다. 슬라이드의 예에서 `1 → 0`만 있으면 1에서 0으로는 가지만 0에서 1로는 바로 못 간다.

### 1.2 슬라이드의 세 가지 그림

```text
무방향 그래프        트리(tree)           방향 그래프 (DAG)
0 -- 1    2          0 -- 1 -- 2          0 -> 1    2
|    |    |               |               |    |    ^
3    4    5               4               v    v    |
                                          3    4    5
```

위 그림은 이해를 돕는 모양이고 슬라이드의 그림과 간선이 조금 다를 수 있다. 중요한 것은 아래 용어다.

### 1.3 path, cycle, tree, DAG

| 용어 | 뜻 |
| --- | --- |
| 경로(path) | 점의 열 `v1, v2, ..., vk`. 이웃한 두 점 사이에 간선이 있다 |
| 단순 경로(simple path) | 경로 위의 점이 모두 서로 다르다 |
| 사이클(cycle) | 시작점과 끝점이 같은 단순 경로 |
| 순환 그래프(cyclic) / 비순환(acyclic) | cycle이 있는 그래프 / 없는 그래프 |
| 도달 가능(reachable) | `u`에서 `v`로 가는 경로가 있다 |
| 연결 그래프(connected) | 모든 점이 다른 모든 점에서 도달 가능 (방향 그래프는 *strongly connected*) |
| 트리(tree) | 연결되어 있고 cycle이 없는 무방향 그래프 |
| DAG | directed acyclic graph. cycle이 없는 방향 그래프 |
| walk | 경로와 비슷하지만 같은 점·간선을 여러 번 지나도 된다 (숙제 10-2) |

트리의 성질은 이렇다. 두 점 사이의 단순 경로가 **정확히 하나**다. 간선을 하나 빼면 연결이 끊어진다. 하나 더하면 cycle이 생긴다. **점의 수는 간선의 수보다 하나 많다.** 뿌리(root)가 정해진 트리를 rooted tree라고 하고, 각 점이 자식을 최대 둘 가지면 이진 트리(binary tree)다. BFS와 DFS가 만드는 breadth-first tree, depth-first tree도 시작점을 뿌리로 하는 트리다.

<a id="representation"></a>

## 2. 그래프 표현 — 인접 리스트와 인접 행렬

점은 `0, 1, ..., NV-1`로 번호를 붙인다. 슬라이드의 예는 간선이 `0-1, 0-3, 0-4, 1-4, 2-5`인 6점 무방향 그래프다. 코드로 두 표현을 만들어 본다.

```python
edges = [(0, 1), (0, 3), (0, 4), (1, 4), (2, 5)]
NV = 6

# 인접 리스트: adj_list[u] = u의 이웃 목록 (무방향이면 간선을 두 번 저장)
adj_list = [[] for _ in range(NV)]
for u, v in edges:
    adj_list[u].append(v)
    adj_list[v].append(u)

# 인접 행렬: matrix[i][j] = 1 이면 간선 i-j가 있다
matrix = [[0] * NV for _ in range(NV)]
for u, v in edges:
    matrix[u][v] = 1
    matrix[v][u] = 1

print(adj_list)
for row in matrix:
    print(row)
print("0-4 간선?", 4 in adj_list[0], matrix[0][4] == 1)
print("대칭인가?", all(matrix[i][j] == matrix[j][i] for i in range(NV) for j in range(NV)))
```

```text
[[1, 3, 4], [0, 4], [5], [0], [0, 1], [2]]
[0, 1, 0, 1, 1, 0]
[1, 0, 0, 0, 1, 0]
[0, 0, 0, 0, 0, 1]
[1, 0, 0, 0, 0, 0]
[1, 1, 0, 0, 0, 0]
[0, 0, 1, 0, 0, 0]
0-4 간선? True True
대칭인가? True
```

```text
인접 리스트              인접 행렬
0 : 1 3 4                  0 1 2 3 4 5
1 : 0 4                0   0 1 0 1 1 0
2 : 5                  1   1 0 0 0 1 0
3 : 0                  2   0 0 0 0 0 1
4 : 0 1                3   1 0 0 0 0 0
5 : 2                  4   1 1 0 0 0 0
                       5   0 0 1 0 0 0
```

| 비교 | 인접 리스트 | 인접 행렬 |
| --- | --- | --- |
| 저장 공간 | `O(NV + NE)` | `O(NV²)` |
| 한 점의 이웃 모두 찾기 | 그 점의 목록 길이 (슬라이드는 최악 `O(NV)`) | `O(NV)` (한 행을 훑는다) |
| 간선 `(i, j)`가 있는가 | 목록을 훑는다. 최악 `O(NV)` | `O(1)` |
| 어울리는 경우 | 간선이 적은 sparse 그래프 | 간선이 많은 dense 그래프 |
| 무방향일 때 | 각 간선을 두 번 저장 | 행렬이 대칭이고 대각선이 0 |
| 방향일 때 | 각 간선을 한 번 저장 | `i → j`이면 `matrix[i][j] = 1` |

BFS와 DFS는 **인접 리스트**를 전제로 한다. 방향 그래프의 인접 리스트에는 간선 `u → v`가 `adj_list[u]`에만 들어간다. 이웃 목록이 정렬되어 있을 필요는 없지만, 발견 순서와 시간 값은 목록 순서에 따라 달라진다. 교수님은 설명을 쉽게 하려고 정렬해 두었다고 했다.

<a id="bfs"></a>

## 3. 너비 우선 탐색 (BFS)

### 3.1 아이디어

시작점 `s`에서 출발해 거리 1인 점을 모두 발견한 뒤 거리 2인 점을 발견하는 식으로, 연못에 돌을 던졌을 때 물결이 퍼지듯 탐색한다. **거리(distance)** 는 두 점 사이의 가장 적은 간선 수다. 도달할 수 없으면 무한대(`math.inf` 또는 `None`)다.

- 발견한 점에는 **표시(mark)** 를 해서 다시 발견하지 않는다. 그래프에는 cycle이 있을 수 있으므로 표시가 없으면 무한 반복한다.
- **queue(FIFO)** 에 "발견했지만 아직 이웃을 보지 않은 점"을 넣는다.
- 점 `v`를 `u`에서 발견하면 `u`가 `v`의 `pred`(predecessor, 부모)가 된다. 이 관계가 **breadth-first tree**를 이루고, 트리에서 `s`에서 `v`로 가는 길이 최단 경로다.
- 방향·무방향 그래프 모두에서 쓸 수 있다.

### 3.2 알고리즘

1. 시작점을 mark하고 `dist = 0`으로 놓고 queue에 넣는다.
2. queue가 빌 때까지 반복한다.
3. 하나를 꺼낸다(dequeue).
4. 그 점에서 나가는 간선을 모두 본다.
5. 반대쪽 점이 mark되지 않았다면 mark하고, `pred`를 현재 점으로, `dist`를 현재 점의 `dist + 1`로 정하고 queue에 넣는다.

### 3.3 교수님 스타일의 클래스

슬라이드는 직접 만든 `Queue`(연결 리스트 기반)를 쓴다. 아래는 같은 인터페이스(`enqueue`, `dequeue`, `is_empty`)를 `deque`로 만든 것이다. 시험에서 `Queue`가 주어지면 그대로 쓰면 된다.

```python
import math
from collections import deque


class Queue:
    def __init__(self):
        self.__items = deque()

    def enqueue(self, x):
        self.__items.append(x)

    def dequeue(self):
        return self.__items.popleft()

    def is_empty(self):
        return len(self.__items) == 0


class Graph:
    class Node:
        def __init__(self, node_id, adj):
            self.id = node_id           # 디버깅용 고유 번호
            self.dist = math.inf        # 시작점에서의 거리
            self.pred = None            # predecessor
            self.adj = adj              # 인접 리스트
            self.is_marked = False      # 발견 표시

    def __init__(self, adj_list):
        self.__node_list = []           # 모든 점
        for (node_id, adj) in enumerate(adj_list):
            node = Graph.Node(node_id, adj)
            self.__node_list.append(node)
        self.__queue = Queue()

    def bfs(self, src_node_ind):
        src_node = self.__node_list[src_node_ind]
        src_node.dist = 0
        src_node.is_marked = True
        self.__queue.enqueue(src_node)
        while not self.__queue.is_empty():
            node = self.__queue.dequeue()
            for child_ind in node.adj:
                child = self.__node_list[child_ind]
                if not child.is_marked:
                    child.is_marked = True
                    child.pred = node
                    child.dist = node.dist + 1
                    self.__queue.enqueue(child)

    def report(self):
        for node in self.__node_list:
            pred = None if node.pred is None else node.pred.id
            print(f"node {node.id}: dist={node.dist}, pred={pred}")


adj_list = [[1, 4], [0, 5], [3, 5, 6], [2, 6, 7], [0], [1, 2, 6], [2, 3, 5, 7], [3, 6]]
g = Graph(adj_list)
g.bfs(1)
g.report()
```

```text
node 0: dist=1, pred=1
node 1: dist=0, pred=None
node 2: dist=2, pred=5
node 3: dist=3, pred=2
node 4: dist=2, pred=0
node 5: dist=1, pred=1
node 6: dist=2, pred=5
node 7: dist=3, pred=6
```

> **슬라이드 코드의 작은 오타:** 슬라이드의 `__init__`에는 `self.node_list.append(node)`라고 적혀 있는데, 위에서 만든 속성은 `self.__node_list`다. 이름을 통일해서 써야 한다.

### 3.4 queue를 단계별로 따라가기

슬라이드의 8점 그래프에서 점 1이 시작점이다.

```text
간선: 0-1  0-4  1-5  2-3  2-5  2-6  3-6  3-7  5-6  6-7
점 번호를 두 줄로 놓으면   0 1 2 3
                          4 5 6 7     (그림은 위치만 보여 준다. 인접 리스트가 기준이다.)
```

```python
from collections import deque

adj_list = [[1, 4], [0, 5], [3, 5, 6], [2, 6, 7], [0], [1, 2, 6], [2, 3, 5, 7], [3, 6]]
s = 1

dist = {s: 0}
queue = deque([s])
print("시작: queue =", list(queue))
while queue:
    u = queue.popleft()
    new = []
    for v in adj_list[u]:
        if v not in dist:           # dist에 없다 = 아직 발견하지 못했다
            dist[v] = dist[u] + 1
            queue.append(v)
            new.append(v)
    print(f"꺼냄 {u}: 새로 발견 {new}, queue = {list(queue)}")
print("dist =", dict(sorted(dist.items())))
```

```text
시작: queue = [1]
꺼냄 1: 새로 발견 [0, 5], queue = [0, 5]
꺼냄 0: 새로 발견 [4], queue = [5, 4]
꺼냄 5: 새로 발견 [2, 6], queue = [4, 2, 6]
꺼냄 4: 새로 발견 [], queue = [2, 6]
꺼냄 2: 새로 발견 [3], queue = [6, 3]
꺼냄 6: 새로 발견 [7], queue = [3, 7]
꺼냄 3: 새로 발견 [], queue = [7]
꺼냄 7: 새로 발견 [], queue = []
dist = {0: 1, 1: 0, 2: 2, 3: 3, 4: 2, 5: 1, 6: 2, 7: 3}
```

읽는 법은 이렇다. 처음에 `[1]`이 있다. 1을 꺼내 이웃 0과 5를 발견해 `[0, 5]`가 된다. 0을 꺼내면 4가 새로 나온다. 5를 꺼내면 2와 6이 나온다. 이렇게 **거리 1 → 거리 2 → 거리 3** 순으로 나온다. queue가 비면 끝이다. 점 4, 3, 7처럼 새 이웃이 없으면 아무것도 넣지 않는다.

<a id="shortest-path"></a>

## 4. BFS로 최단 경로 구하기

`pred`를 기록해 두면 경로를 복원할 수 있다. 도착점 `t`에서 `pred`를 따라 시작점까지 올라가면 거꾸로 된 경로가 나온다. 그래서 뒤집어서 돌려준다. 간선에 가중치가 없는 그래프에서는 BFS의 거리가 곧 최단 거리다.

```python
from collections import deque

def bfs_path(adj_list, s, t):
    pred = {s: None}
    queue = deque([s])
    while queue:
        u = queue.popleft()
        if u == t:
            break
        for v in adj_list[u]:
            if v not in pred:
                pred[v] = u
                queue.append(v)
    if t not in pred:
        return None                 # 도달 불가능
    path = [t]
    while pred[path[-1]] is not None:
        path.append(pred[path[-1]])
    return path[::-1]


adj_list = [[1, 4], [0, 5], [3, 5, 6], [2, 6, 7], [0], [1, 2, 6], [2, 3, 5, 7], [3, 6]]
print(bfs_path(adj_list, 4, 7))
print(bfs_path(adj_list, 1, 1))
isolated = [[1], [0], []]
print(bfs_path(isolated, 0, 2))
```

```text
[4, 0, 1, 5, 6, 7]
[1]
None
```

`pred`를 점 번호 키의 딕셔너리로 쓰면 "발견했는가"를 `v in pred`로 확인할 수 있어 `visited`가 따로 필요 없다. `t == s`이면 길이 0의 경로 `[s]`다.

<a id="dfs"></a>

## 5. 깊이 우선 탐색 (DFS)

### 5.1 아이디어

DFS는 가능한 한 깊이 들어간다. 가장 최근에 발견한 점의 간선을 먼저 따라가고, 그 점의 이웃을 모두 본 뒤에야 `pred` 쪽으로 되돌아온다(back-track). 재귀로 쓰면 자연스럽다.

**색(color)** 으로 상태를 나타낸다.

| 색 | 뜻 |
| --- | --- |
| White | 아직 발견하지 못한 점 |
| Gray | 발견했지만 아직 끝나지 않은 점 (재귀 호출이 진행 중) |
| Black | 끝난 점 (이웃을 모두 봤다) |

**시간(time stamp)** 은 실제 시간이 아니라 계속 올라가는 카운터다. 점을 발견해 Gray로 칠할 때 `start`, 끝내고 Black으로 칠할 때 `end`를 기록한다. 두 사건 모두 카운터를 1 올린다.

### 5.2 알고리즘

1. 현재 점을 Gray로 칠하고 `time`을 올려 `start`에 쓴다.
2. 나가는 간선을 모두 본다. 반대쪽이 White이면 `pred`를 현재 점으로 하고 **재귀 호출**한다.
3. 현재 점을 Black으로 칠하고 `time`을 올려 `end`에 쓴다.

### 5.3 슬라이드 예제 (방향 그래프, 시작점 1)

```python
class Graph:
    class Node:
        def __init__(self, node_id, adj):
            self.id = node_id
            self.pred = None
            self.adj = adj
            self.color = 'White'
            self.start = None
            self.end = None

    def __init__(self, adj_list):
        self.__node_list = []
        for (node_id, adj) in enumerate(adj_list):
            self.__node_list.append(Graph.Node(node_id, adj))
        self.__time = 0

    def dfs(self, node_ind):
        node = self.__node_list[node_ind]
        node.color = 'Gray'
        self.__time += 1
        node.start = self.__time
        for child_ind in node.adj:
            child = self.__node_list[child_ind]
            if child.color == 'White':
                child.pred = node
                self.dfs(child_ind)
        node.color = 'Black'
        self.__time += 1
        node.end = self.__time

    def report(self):
        for node in self.__node_list:
            pred = None if node.pred is None else node.pred.id
            print(f"node {node.id}: ({node.start}, {node.end}) {node.color} pred={pred}")


adj_list = [[4], [0, 5], [3], [2, 7], [1], [6], [2, 3, 7], []]
g = Graph(adj_list)
g.dfs(1)
g.report()
```

```text
node 0: (2, 5) Black pred=1
node 1: (1, 16) Black pred=None
node 2: (8, 13) Black pred=6
node 3: (9, 12) Black pred=2
node 4: (3, 4) Black pred=0
node 5: (6, 15) Black pred=1
node 6: (7, 14) Black pred=5
node 7: (10, 11) Black pred=3
```

시작점 1의 시간은 `(1, 16)`이다. 1 안에서 0 → 4가 먼저 끝나고(`(2, 5)`, `(3, 4)`), 이어서 5 → 6 → 2 → 3 → 7로 깊이 들어갔다가 거꾸로 끝난다. 4에서 1로 가는 간선은 1이 이미 Gray이므로 무시한다. 이 간선이 cycle이다. 점 2의 구간 `(8, 13)` 안에 점 3의 구간 `(9, 12)`가 들어 있는 것처럼 **자손의 구간은 조상의 구간 안에 포함**된다.

### 5.4 호출 과정 따라가기

```python
adj_list = [[4], [0, 5], [3], [2, 7], [1], [6], [2, 3, 7], []]
color = ['White'] * 8
t = 0

def dfs(u, depth=0):
    global t
    color[u] = 'Gray'
    t += 1
    print("  " * depth + f"발견 {u} (start={t})")
    for v in adj_list[u]:
        if color[v] == 'White':
            dfs(v, depth + 1)
        else:
            print("  " * (depth + 1) + f"{u}->{v}: {color[v]} 상태라서 건너뜀")
    color[u] = 'Black'
    t += 1
    print("  " * depth + f"종료 {u} (end={t})")

dfs(1)
```

```text
발견 1 (start=1)
  발견 0 (start=2)
    발견 4 (start=3)
      4->1: Gray 상태라서 건너뜀
    종료 4 (end=4)
  종료 0 (end=5)
  발견 5 (start=6)
    발견 6 (start=7)
      발견 2 (start=8)
        발견 3 (start=9)
          3->2: Gray 상태라서 건너뜀
          발견 7 (start=10)
          종료 7 (end=11)
        종료 3 (end=12)
      종료 2 (end=13)
      6->3: Black 상태라서 건너뜀
      6->7: Black 상태라서 건너뜀
    종료 6 (end=14)
  종료 5 (end=15)
종료 1 (end=16)
```

### 5.5 여러 점에서 시작하기

한 번의 `dfs(s)`는 `s`에서 도달 가능한 점만 방문한다. 그래프 전체를 훑으려면 모든 점을 돌면서 White인 점에서 `dfs`를 다시 시작한다. 이렇게 하면 DFS 트리가 여러 개인 숲(forest)이 생긴다. 0절의 `dfs_all`이 이 방식이다.

### 5.6 DFS로 알 수 있는 것

- **cycle (방향 그래프):** DFS 중에 **Gray인 점**으로 가는 간선을 만나면 cycle이다. Black인 점으로 가는 간선은 cycle이 아니다. (문제 6)
- **위상 정렬(topological sort):** DAG에서 `end`가 큰 점부터 나열하면 모든 간선 `u → v`가 `u`가 앞에 오는 순서가 된다. (문제 6)
- **연결 성분:** 새로 White인 점에서 시작할 때마다 하나다. (문제 4, 7)

<a id="dfs-iter"></a>

## 6. 반복문 DFS — stack 쓰기

교수님은 재귀 구현이 자연스럽고 반복 구현은 "더 지저분하다"고 했다. 재귀는 호출 stack을 파이썬이 대신 관리해 주는 방식이라, 직접 stack(`list`)을 쓰면 같은 일을 할 수 있다. 격자가 크면 재귀 깊이 한계(기본 약 1000)에 걸릴 수 있으므로 알아 두면 유용하다.

```python
def dfs_iter(adj_list, s):
    seen = set()
    order = []
    stack = [s]
    while stack:
        u = stack.pop()               # 가장 마지막에 넣은 것을 꺼낸다 (LIFO)
        if u in seen:
            continue                  # 이미 처리한 점이면 건너뛴다
        seen.add(u)
        order.append(u)
        for v in reversed(adj_list[u]):   # 뒤집어 넣어야 재귀와 같은 순서가 된다
            if v not in seen:
                stack.append(v)
    return order


adj_list = [[4], [0, 5], [3], [2, 7], [1], [6], [2, 3, 7], []]
print(dfs_iter(adj_list, 1))
```

```text
[1, 0, 4, 5, 6, 2, 3, 7]
```

이 출력은 5.3절의 `start` 순서(1, 0, 4, 5, 6, 2, 3, 7)와 같다. 이 방식은 점을 **꺼낼 때** 표시한다. BFS는 **넣을 때** 표시한다. 이 차이가 BFS와 DFS 코드에서 가장 헷갈리는 부분이다. 반복문 DFS에서는 `end` 시간을 구하기 어렵다. 색과 시간이 필요하면 재귀를 쓴다.

BFS의 queue를 stack으로 바꾸고 "넣을 때 mark"를 유지하면 DFS처럼 보이지만 순서가 다르다. 그래서 위 형태를 기억하는 것이 안전하다.

<a id="on-the-fly"></a>

## 7. 그래프를 만들지 않고 탐색하기 — 격자와 상태 그래프

숙제 10-1의 힌트는 "그래프를 **명시적으로 만들지 말고**, 픽셀 맵 자체를 점의 집합으로 보고 이웃을 필요할 때마다 즉석에서(on the fly) 구하라"는 것이다. 교수님도 강의에서 이 점을 짚었다. 프로젝트처럼 상태 공간이 너무 커서 전체를 저장할 수 없을 때는, 지금 상태에서 갈 수 있는 상태만 만들어 저장하고 가 보지 않을 상태는 만들지 않는다.

### 7.1 격자의 이웃

점 하나는 `(row, col)`이다. 상하좌우(4방향)의 이웃은 방향 벡터로 만든다. 경계를 벗어난 칸은 버린다.

```python
DIRS = [(-1, 0), (1, 0), (0, -1), (0, 1)]       # 위, 아래, 왼쪽, 오른쪽

def grid_neighbors(grid, r, c):
    for dr, dc in DIRS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < len(grid) and 0 <= nc < len(grid[0]):
            yield nr, nc


grid = [[1, 2, 3],
        [4, 5, 6]]
print(list(grid_neighbors(grid, 0, 0)))   # 모서리: 이웃 2개
print(list(grid_neighbors(grid, 1, 1)))   # 아래 가운데: 이웃 3개
```

```text
[(1, 0), (0, 1)]
[(0, 1), (1, 0), (1, 2)]
```

### 7.2 (x, y)와 (row, col)

숙제의 `flood_fill(pixel_map, x, y, color)`는 `(x, y)`가 위치이고, 보통 `x`는 가로(열), `y`는 세로(행)다. 그러면 `pixel_map[y][x]`로 읽는다. 시험 문장에 `pixel_map[x][y]`처럼 다르게 정의되어 있으면 그 정의를 따른다. 이 노트의 flood fill 풀이는 **`x` = 열, `y` = 행**이다.

### 7.3 상태 그래프

점이 꼭 "칸"일 필요는 없다. 숙제 10-2에서는 점이 `(정점, 지금까지 길이를 3으로 나눈 나머지)`다. 퍼즐이라면 점은 보드의 배치다. 어떤 경우든 BFS의 구조는 같다. **"점의 표현", "이웃을 만드는 함수", "이미 본 점의 집합"** 세 가지만 바꾸면 된다.

<a id="complexity"></a>

## 8. 복잡도와 정리

### 8.1 `O(NV + NE)`인 이유 (BFS)

- 모든 점을 초기화한다: `O(NV)`.
- 각 점은 **mark한 뒤에만** queue에 넣으므로 한 번만 enqueue되고 한 번만 dequeue된다.
- dequeue된 점의 인접 리스트는 한 번만 훑는다. 모든 점을 합치면 방향 그래프에서 `NE`번, 무방향 그래프에서 `2·NE`번이다.
- 합치면 시간 `O(NV + NE)`. 인접 리스트를 쓰면 공간도 `O(NV + NE)`다.

DFS도 같다. `dfs()`는 White인 점에서만 호출되고 바로 Gray가 되므로 점마다 한 번만 호출되고, 인접 리스트는 한 번씩만 훑는다. 인접 행렬로 BFS/DFS를 하면 점마다 한 행(`NV`)을 훑으므로 `O(NV²)`다.

격자는 칸이 `R×C`개이고 칸마다 이웃이 최대 4개이므로 flood fill, 섬 세기, 미로 BFS 모두 `O(R·C)`다.

### 8.2 BFS와 DFS 비교

| | BFS | DFS |
| --- | --- | --- |
| 자료구조 | queue (FIFO) | 재귀(호출 stack) 또는 stack (LIFO) |
| 탐색 순서 | 가까운 점부터 한 층씩 | 한 길을 끝까지 가고 되돌아옴 |
| 최단 거리(간선 수) | 구한다 | 보장하지 않는다 |
| 대표 용도 | 최단 경로, 층별 탐색, 상태 탐색 | cycle 검사, 위상 정렬, 연결 성분, 영역 채우기 |
| 표시 시점 | queue에 **넣을 때** | 방문(재귀 진입)할 때 |
| 시간 | `O(NV + NE)` | `O(NV + NE)` |

### 8.3 A* (한 줄)

교수님은 BFS가 모든 방향으로 똑같이 퍼지는 uninformed 탐색이라고 하고, 프로젝트(타일 퍼즐 같은 상태 탐색)에서는 목표까지의 비용을 **휴리스틱(heuristic)** 으로 추정해 priority queue(우선순위 큐)에서 유망한 상태부터 꺼내는 informed 탐색을 쓸 수 있다고 짧게 언급했다. 슬라이드에는 A*의 코드가 없다. BFS의 queue를 priority queue로 바꾸고 순서 기준을 `지금까지 비용 + 남은 비용 추정`으로 바꾼 것이 A*의 뼈대다.

---

# 예시 문제와 답 코드

아래 문제는 교수님의 숙제·중간고사 문체를 따른 연습 문제다. 영어 문제문 아래에 한국어 힌트를 붙였다. 각 답은 그대로 실행되는 프로그램이고 출력은 실제 실행 결과다.

<a id="p1"></a>

## 문제 1. flood fill (BFS 버전)

> **Problem 1.** A pixel map is a two-dimensional list whose value at location (x, y) is the color of that pixel. Two pixels are connected if they are immediate horizontal or vertical neighbors. Write and test a function `flood_fill(pixel_map, x, y, color)` that changes the color of every pixel in the connected region (same color) containing (x, y) to `color`. Do not build a graph explicitly: compute the neighbors on the fly. Return the number of changed pixels.

**힌트:** `x`는 열, `y`는 행이므로 `pixel_map[y][x]`다. 시작 칸의 원래 색 `old`를 저장한다. `old == color`이면 바로 끝낸다(안 그러면 mark가 없어 무한 반복할 수 있다). BFS에서는 **색을 바꾸는 것이 곧 mark**다. 새 색으로 바뀐 칸은 `old`가 아니므로 다시 들어가지 않는다.

예시 지도(숫자는 색)와 `flood_fill(pixel_map, 1, 0, 7)` 호출이다. `(1, 0)`은 0행 1열이고 색이 1이다.

```text
시작 전          결과 (1,0)에서 색 7로
1 1 0 2          7 7 0 2
1 0 0 2          7 0 0 2
1 1 2 2          7 7 2 2
```

```python
from collections import deque


def flood_fill(pixel_map, x, y, color):
    rows = len(pixel_map)
    cols = len(pixel_map[0])
    if not (0 <= y < rows and 0 <= x < cols):
        raise IndexError("start pixel is outside the map")
    old = pixel_map[y][x]
    if old == color:
        return 0
    pixel_map[y][x] = color              # 시작 칸을 바꾸는 것이 mark
    queue = deque([(x, y)])
    changed = 1
    while queue:
        cx, cy = queue.popleft()
        for dx, dy in [(1, 0), (-1, 0), (0, 1), (0, -1)]:
            nx, ny = cx + dx, cy + dy    # 이웃을 즉석에서 만든다
            if 0 <= ny < rows and 0 <= nx < cols and pixel_map[ny][nx] == old:
                pixel_map[ny][nx] = color
                queue.append((nx, ny))
                changed += 1
    return changed


def show(pixel_map):
    for row in pixel_map:
        print(" ".join(str(v) for v in row))


pixel_map = [[1, 1, 0, 2],
             [1, 0, 0, 2],
             [1, 1, 2, 2]]
print("before")
show(pixel_map)
n = flood_fill(pixel_map, 1, 0, 7)
print("changed:", n)
show(pixel_map)
print("same color:", flood_fill(pixel_map, 1, 0, 7))
print("fill 0 region:", flood_fill(pixel_map, 2, 0, 5))
show(pixel_map)
try:
    flood_fill(pixel_map, 9, 9, 1)
except IndexError as e:
    print("IndexError:", e)
```

```text
before
1 1 0 2
1 0 0 2
1 1 2 2
changed: 5
7 7 0 2
7 0 0 2
7 7 2 2
same color: 0
fill 0 region: 3
7 7 5 2
7 5 5 2
7 7 2 2
IndexError: start pixel is outside the map
```

<a id="p2"></a>

## 문제 2. flood fill (재귀 DFS 버전)

> **Problem 2.** Implement the same `flood_fill(pixel_map, x, y, color)` recursively (depth-first). The function must not change pixels of other colors and must not recurse forever when the new color equals the old one.

**힌트:** 현재 칸이 범위 밖이거나 색이 `old`가 아니면 바로 `return`한다(종료 조건). 그다음 칸을 `color`로 칠하고 네 방향으로 재귀 호출한다. 칠하는 것이 곧 mark다. 칸이 아주 많으면 재귀 깊이 한계(약 1000)에 걸릴 수 있으므로 큰 입력에는 문제 1의 BFS가 안전하다.

```python
def flood_fill(pixel_map, x, y, color):
    old = pixel_map[y][x]
    if old == color:
        return 0

    def fill(cx, cy):
        if not (0 <= cy < len(pixel_map) and 0 <= cx < len(pixel_map[0])):
            return 0
        if pixel_map[cy][cx] != old:
            return 0
        pixel_map[cy][cx] = color
        count = 1
        for dx, dy in [(1, 0), (-1, 0), (0, 1), (0, -1)]:
            count += fill(cx + dx, cy + dy)
        return count

    return fill(x, y)


pixel_map = [[1, 1, 0, 2],
             [1, 0, 0, 2],
             [1, 1, 2, 2]]
print(flood_fill(pixel_map, 1, 0, 7))
for row in pixel_map:
    print(row)
print(flood_fill(pixel_map, 3, 2, 4))
for row in pixel_map:
    print(row)
```

```text
5
[7, 7, 0, 2]
[7, 0, 0, 2]
[7, 7, 2, 2]
4
[7, 7, 0, 4]
[7, 0, 0, 4]
[7, 7, 4, 4]
```

<a id="p3"></a>

## 문제 3. 길이가 3의 배수인 walk가 있는가

> **Problem 3.** Given a directed graph in adjacency list representation and two vertices s and t, determine whether there is a walk from s to t whose length (number of edges) is divisible by 3. A walk may contain loops, and a loop may be repeated. Return True or False. For example, in the graph below the answer is True because the walk s → w → y → x → s → w → t has length 6.

**힌트:** walk는 같은 점을 여러 번 지나도 되므로 "점만" 표시하면 안 된다. **상태를 `(점, 지금까지 길이 % 3)`로 만든다.** 상태는 최대 `3·NV`개다. `(s, 0)`에서 BFS를 하고, 간선 `u → v`를 지나면 `(u, r)`에서 `(v, (r + 1) % 3)`로 간다. `(t, 0)`에 도달하면 True다.

문제의 그림이 없으므로 아래 그래프를 쓴다. 점 이름 `s, w, y, x, t`를 번호 0–4로 놓았다.

```text
s --> w --> t
^     |
|     v
x <-- y

간선: s→w, w→y, w→t, y→x, x→s
```

```python
from collections import deque


def has_walk_div3(adj_list, s, t):
    # 상태 (점, 길이 % 3). 시작은 길이 0.
    start = (s, 0)
    seen = {start}
    queue = deque([start])
    while queue:
        u, r = queue.popleft()
        if u == t and r == 0:
            return True
        for v in adj_list[u]:
            state = (v, (r + 1) % 3)
            if state not in seen:
                seen.add(state)
                queue.append(state)
    return False


names = ['s', 'w', 'y', 'x', 't']
idx = {name: i for i, name in enumerate(names)}
edges = [('s', 'w'), ('w', 'y'), ('w', 't'), ('y', 'x'), ('x', 's')]
adj_list = [[] for _ in names]
for a, b in edges:
    adj_list[idx[a]].append(idx[b])

print(adj_list)
print(has_walk_div3(adj_list, idx['s'], idx['t']))   # s w y x s w t: 길이 6
print(has_walk_div3(adj_list, idx['s'], idx['y']))   # s w y 길이 2, 한 바퀴(4)를 더 돌면 6
print(has_walk_div3(adj_list, idx['t'], idx['s']))   # t에서는 나갈 수 없다
print(has_walk_div3(adj_list, idx['s'], idx['s']))   # 길이 0도 3의 배수

chain = [[1], [2], []]                                # 0 -> 1 -> 2, 길이는 2뿐
print(has_walk_div3(chain, 0, 2))
loop3 = [[1], [2], [0, 3], []]                        # 0->1->2->0 고리(길이 3)
print(has_walk_div3(loop3, 0, 3))                     # 길이 3, 6, ... 로 3에 도달하는가
```

```text
[[1], [2, 4], [3], [0], []]
True
True
False
True
False
True
```

해설은 이렇다. `s → w → t`의 길이는 2다. `s → w → y → x → s`는 한 바퀴에 4개의 간선을 쓰므로, 한 바퀴를 더 돌면 길이가 `2 + 4 = 6`이다. 평범한 BFS에서 점 `s`와 `w`를 한 번만 방문하게 하면 이 walk를 찾지 못한다. 같은 점이라도 **나머지가 다르면 다른 상태**이므로 다시 방문한다. `s == t`일 때 길이 0을 허용할지는 문제에 따라 다르다. 길이가 1 이상이어야 하면 시작 상태에서 바로 True를 반환하지 않고, 간선을 하나 이상 지난 뒤에 `(t, 0)`을 확인해야 한다.

<a id="p4"></a>

## 문제 4. 섬의 개수와 연결 성분

> **Problem 4.** A map is a list of strings where `'1'` is land and `'0'` is water. Two land cells are connected if they are horizontal or vertical neighbors. Write `count_islands(grid)` that returns the number of islands and also `largest_island(grid)` that returns the size of the largest one. Do not modify the input list.

**힌트:** 모든 칸을 돌면서, 아직 못 본 땅 칸에서 탐색을 시작할 때마다 섬이 하나 늘어난다. 입력을 바꾸지 않으려면 `seen` 집합을 쓴다. 탐색 한 번이 반환하는 칸 수가 섬의 크기다.

```python
from collections import deque


def explore(grid, r, c, seen):
    """(r, c)에서 시작해 이어진 땅 칸 수를 돌려준다."""
    seen.add((r, c))
    queue = deque([(r, c)])
    size = 0
    while queue:
        cr, cc = queue.popleft()
        size += 1
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = cr + dr, cc + dc
            if (0 <= nr < len(grid) and 0 <= nc < len(grid[0])
                    and grid[nr][nc] == '1' and (nr, nc) not in seen):
                seen.add((nr, nc))
                queue.append((nr, nc))
    return size


def island_sizes(grid):
    seen = set()
    sizes = []
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == '1' and (r, c) not in seen:
                sizes.append(explore(grid, r, c, seen))
    return sizes


def count_islands(grid):
    return len(island_sizes(grid))


def largest_island(grid):
    sizes = island_sizes(grid)
    return max(sizes) if sizes else 0


grid = ["11000",
        "11010",
        "00100",
        "00011"]
print(island_sizes(grid))
print(count_islands(grid))
print(largest_island(grid))
print(count_islands(["000", "000"]))
print(largest_island(["000", "000"]))
```

```text
[4, 1, 1, 2]
4
4
0
0
```

대각선은 이웃이 아니므로 `(1, 3)`의 땅과 `(2, 2)`의 땅은 따로 센다. 위 출력에서 섬은 4개다.

<a id="p5"></a>

## 문제 5. 미로의 최단 경로

> **Problem 5.** A maze is a list of strings: `'#'` is a wall, `'.'` is free, `'S'` is the start and `'E'` is the exit. Write `solve_maze(maze)` that returns the length of the shortest path from S to E (moves up, down, left, right) and the path itself as a list of (row, col). If E is unreachable, return `None`.

**힌트:** 점은 `(row, col)`이다. BFS에서 `pred`를 딕셔너리로 기록하고 `E`를 발견하면 경로를 거꾸로 따라 올라간다. 벽은 이웃에서 제외한다. 먼저 `S`와 `E`의 위치를 찾는다.

```python
from collections import deque


def find_cell(maze, ch):
    for r, row in enumerate(maze):
        for c, v in enumerate(row):
            if v == ch:
                return (r, c)
    return None


def solve_maze(maze):
    start = find_cell(maze, 'S')
    goal = find_cell(maze, 'E')
    pred = {start: None}
    queue = deque([start])
    while queue:
        r, c = queue.popleft()
        if (r, c) == goal:
            break
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = r + dr, c + dc
            if (0 <= nr < len(maze) and 0 <= nc < len(maze[0])
                    and maze[nr][nc] != '#' and (nr, nc) not in pred):
                pred[(nr, nc)] = (r, c)
                queue.append((nr, nc))
    if goal not in pred:
        return None
    path = [goal]
    while pred[path[-1]] is not None:
        path.append(pred[path[-1]])
    path.reverse()
    return len(path) - 1, path


maze = ["S.#....",
        ".##.##.",
        "....#..",
        ".##...E"]
result = solve_maze(maze)
print(result[0])
print(result[1])

# 길을 그려서 확인한다
canvas = [list(row) for row in maze]
for r, c in result[1][1:-1]:
    canvas[r][c] = '*'
for row in canvas:
    print("".join(row))

print(solve_maze(["S#E"]))
```

```text
9
[(0, 0), (1, 0), (2, 0), (2, 1), (2, 2), (2, 3), (3, 3), (3, 4), (3, 5), (3, 6)]
S.#....
*##.##.
****#..
.##***E
None
```

<a id="p6"></a>

## 문제 6. cycle 검사와 위상 정렬 (DFS)

> **Problem 6.** Courses and prerequisites form a directed graph: an edge `a → b` means that `a` must be taken before `b`. Using depth-first search with the colors White, Gray and Black, write `has_cycle(adj_list)` and `topological_order(adj_list)`. The second function returns a valid order of all vertices or `None` if the graph has a cycle.

**힌트:** DFS 중에 **Gray인 점**으로 가는 간선을 만나면 cycle이다. Black은 이미 끝난 점이므로 cycle이 아니다. DAG라면 점이 Black이 되는 순서(= `end`가 작은 순서)를 뒤집으면 위상 정렬이다. 모든 White 점에서 DFS를 시작해야 한다.

```python
def has_cycle(adj_list):
    color = ['White'] * len(adj_list)

    def visit(u):
        color[u] = 'Gray'
        for v in adj_list[u]:
            if color[v] == 'Gray':
                return True                  # 진행 중인 점으로 돌아옴 = cycle
            if color[v] == 'White' and visit(v):
                return True
        color[u] = 'Black'
        return False

    for u in range(len(adj_list)):
        if color[u] == 'White' and visit(u):
            return True
    return False


def topological_order(adj_list):
    if has_cycle(adj_list):
        return None
    color = ['White'] * len(adj_list)
    finished = []

    def visit(u):
        color[u] = 'Gray'
        for v in adj_list[u]:
            if color[v] == 'White':
                visit(v)
        color[u] = 'Black'
        finished.append(u)                   # 끝난 순서

    for u in range(len(adj_list)):
        if color[u] == 'White':
            visit(u)
    return finished[::-1]                    # end가 큰 것부터


names = ['calc', 'linalg', 'prob', 'ml', 'dl']
# calc -> prob, linalg -> ml, prob -> ml, ml -> dl
dag = [[2], [3], [3], [4], []]
order = topological_order(dag)
print(has_cycle(dag))
print(order)
print([names[i] for i in order])

pos = {v: i for i, v in enumerate(order)}
print(all(pos[u] < pos[v] for u in range(len(dag)) for v in dag[u]))

cyclic = [[1], [2], [0]]
print(has_cycle(cyclic))
print(topological_order(cyclic))
print(has_cycle([[0]]))                      # 자기 루프도 cycle
```

```text
False
[1, 0, 2, 3, 4]
['linalg', 'calc', 'prob', 'ml', 'dl']
True
True
None
True
```

<a id="p7"></a>

## 문제 7. `has_path`, 연결 성분, 무방향 cycle

> **Problem 7.** Extend a `Graph` class (undirected, adjacency list) with the methods `has_path(s, t)`, `components()` which returns the list of connected components, and `has_cycle()`. Test them on a graph with two components.

**힌트:** `has_path`는 BFS로 `s`에서 도달 가능한 점 집합에 `t`가 있는지 본다. `components`는 아직 못 본 점마다 BFS를 시작한다. 무방향 그래프의 cycle은 DFS에서 **부모가 아닌 이미 방문한 점**을 만나면 있는 것이다(방향 그래프의 Gray 규칙과 다르다. 무방향에서는 `u-v` 간선이 양쪽에 저장되므로 부모로 되돌아가는 것은 cycle이 아니다).

```python
from collections import deque


class Graph:
    def __init__(self, n, edges):
        self.n = n
        self.adj = [[] for _ in range(n)]
        for u, v in edges:
            self.adj[u].append(v)
            self.adj[v].append(u)

    def reachable(self, s):
        seen = {s}
        queue = deque([s])
        while queue:
            u = queue.popleft()
            for v in self.adj[u]:
                if v not in seen:
                    seen.add(v)
                    queue.append(v)
        return seen

    def has_path(self, s, t):
        return t in self.reachable(s)

    def components(self):
        seen = set()
        result = []
        for s in range(self.n):
            if s not in seen:
                comp = self.reachable(s)
                seen |= comp
                result.append(sorted(comp))
        return result

    def has_cycle(self):
        seen = set()

        def visit(u, parent):
            seen.add(u)
            for v in self.adj[u]:
                if v not in seen:
                    if visit(v, u):
                        return True
                elif v != parent:
                    return True              # 부모가 아닌 방문한 점 = cycle
            return False

        for s in range(self.n):
            if s not in seen and visit(s, None):
                return True
        return False


g = Graph(7, [(0, 1), (1, 2), (3, 4), (4, 5)])
print(g.has_path(0, 2))
print(g.has_path(0, 5))
print(g.components())
print(len(g.components()))
print(g.has_cycle())                       # 두 성분 모두 트리(경로)
g2 = Graph(4, [(0, 1), (1, 2), (2, 0), (2, 3)])
print(g2.has_cycle())
print(g2.components())
```

```text
True
False
[[0, 1, 2], [3, 4, 5], [6]]
3
False
True
[[0, 1, 2, 3]]
```

<a id="p8"></a>

## 문제 8. 빈칸 채우기 — 비어 있는 `bfs`와 `dfs`

> **Problem 8.** The skeleton below is given. Complete the missing methods so that `bfs(src)` fills `dist` and `pred` for every node reachable from `src`, and `dfs(src)` fills `color`, `start`, `end` and `pred`. Then add a method `path_to(t)` that returns the list of node ids from the BFS source to `t`. Run the test at the bottom.

주어진 틀(채울 곳은 `TODO`)이다.

```text
class Graph:
    class Node:
        def __init__(self, node_id, adj):
            self.id = node_id
            self.dist = math.inf
            self.pred = None
            self.adj = adj
            self.is_marked = False
            self.color = 'White'
            self.start = None
            self.end = None

    def __init__(self, adj_list):
        self.__node_list = [Graph.Node(i, a) for i, a in enumerate(adj_list)]
        self.__queue = deque()
        self.__time = 0

    def bfs(self, src_node_ind):
        # TODO

    def dfs(self, node_ind):
        # TODO

    def path_to(self, t):
        # TODO
```

**힌트:** 이 문제는 강의의 BFS 코드와 DFS 코드를 그대로 옮기면 된다. BFS는 "꺼낸다 → 이웃을 본다 → mark 안 된 이웃을 mark, `pred`, `dist`, enqueue". DFS는 "Gray, 시간 +1, `start` → 이웃이 White면 `pred` 후 재귀 → Black, 시간 +1, `end`". `path_to`는 `pred`를 따라 올라가 뒤집는다.

```python
import math
from collections import deque


class Graph:
    class Node:
        def __init__(self, node_id, adj):
            self.id = node_id
            self.dist = math.inf
            self.pred = None
            self.adj = adj
            self.is_marked = False
            self.color = 'White'
            self.start = None
            self.end = None

    def __init__(self, adj_list):
        self.__node_list = [Graph.Node(i, a) for i, a in enumerate(adj_list)]
        self.__queue = deque()
        self.__time = 0

    def bfs(self, src_node_ind):
        src_node = self.__node_list[src_node_ind]
        src_node.dist = 0
        src_node.is_marked = True
        self.__queue.append(src_node)
        while self.__queue:
            node = self.__queue.popleft()
            for child_ind in node.adj:
                child = self.__node_list[child_ind]
                if not child.is_marked:
                    child.is_marked = True
                    child.pred = node
                    child.dist = node.dist + 1
                    self.__queue.append(child)

    def dfs(self, node_ind):
        node = self.__node_list[node_ind]
        node.color = 'Gray'
        self.__time += 1
        node.start = self.__time
        for child_ind in node.adj:
            child = self.__node_list[child_ind]
            if child.color == 'White':
                child.pred = node
                self.dfs(child_ind)
        node.color = 'Black'
        self.__time += 1
        node.end = self.__time

    def path_to(self, t):
        node = self.__node_list[t]
        if not node.is_marked:
            return None
        path = []
        while node is not None:
            path.append(node.id)
            node = node.pred
        return path[::-1]

    def distances(self):
        return [n.dist for n in self.__node_list]

    def times(self):
        return [(n.start, n.end) for n in self.__node_list]


adj_list = [[1, 4], [0, 5], [3, 5, 6], [2, 6, 7], [0], [1, 2, 6], [2, 3, 5, 7], [3, 6]]
g = Graph(adj_list)
g.bfs(1)
print(g.distances())
print(g.path_to(7))
print(g.path_to(4))

h = Graph([[4], [0, 5], [3], [2, 7], [1], [6], [2, 3, 7], []])
h.dfs(1)
print(h.times())
```

```text
[1, 0, 2, 3, 2, 1, 2, 3]
[1, 5, 6, 7]
[1, 0, 4]
[(2, 5), (1, 16), (8, 13), (9, 12), (3, 4), (6, 15), (7, 14), (10, 11)]
```

BFS와 DFS는 `pred`를 `Node` 객체로 저장한다. 번호가 필요하면 `.id`를 쓴다. 같은 `Graph` 객체에 `bfs`를 두 번 부르면 `dist`와 `is_marked`가 이전 값으로 남아 있으므로, 새 객체를 만들거나 초기화 메서드를 둔다.

<a id="p9"></a>

## 문제 9. 인접 리스트와 인접 행렬 사이 변환

> **Problem 9.** Write `list_to_matrix(adj_list)` and `matrix_to_list(matrix)` for a directed graph, and a function `degrees(adj_list)` that returns the out-degree and in-degree of every vertex. Check that converting back and forth gives the original graph.

**힌트:** 방향 그래프에서 `u → v`는 `matrix[u][v] = 1`이다. 나가는 차수(out-degree)는 목록의 길이(또는 행의 합), 들어오는 차수(in-degree)는 열의 합이다. 간선의 총수는 목록 길이의 합이다.

```python
def list_to_matrix(adj_list):
    n = len(adj_list)
    matrix = [[0] * n for _ in range(n)]
    for u, neighbors in enumerate(adj_list):
        for v in neighbors:
            matrix[u][v] = 1
    return matrix


def matrix_to_list(matrix):
    return [[j for j, x in enumerate(row) if x == 1] for row in matrix]


def degrees(adj_list):
    n = len(adj_list)
    out_deg = [len(neighbors) for neighbors in adj_list]
    in_deg = [0] * n
    for neighbors in adj_list:
        for v in neighbors:
            in_deg[v] += 1
    return out_deg, in_deg


adj_list = [[3], [0, 4], [], [1, 4], [3], [2]]
matrix = list_to_matrix(adj_list)
for row in matrix:
    print(row)
print(matrix_to_list(matrix) == adj_list)
out_deg, in_deg = degrees(adj_list)
print(out_deg)
print(in_deg)
print(sum(out_deg), sum(in_deg), sum(sum(row) for row in matrix))
```

```text
[0, 0, 0, 1, 0, 0]
[1, 0, 0, 0, 1, 0]
[0, 0, 0, 0, 0, 0]
[0, 1, 0, 0, 1, 0]
[0, 0, 0, 1, 0, 0]
[0, 0, 1, 0, 0, 0]
True
[1, 2, 0, 2, 1, 1]
[1, 1, 1, 2, 2, 0]
7 7 7
```

<a id="pitfalls"></a>

## 흔한 실수

| 증상 | 원인 | 고치는 법 |
| --- | --- | --- |
| BFS가 끝나지 않는다 | 발견한 점에 표시를 하지 않았다 | 점을 queue에 **넣을 때** mark(`dist` 설정 또는 `seen.add`)한다 |
| 같은 점이 queue에 여러 번 들어간다 | 꺼낼 때만 mark했다 | BFS는 넣을 때 mark. (반복문 DFS는 꺼낼 때 mark하고 `continue`로 거른다) |
| 최단 거리가 틀리다 | `list.pop()`(뒤에서 꺼냄)이나 stack을 썼다 | queue는 `popleft()`, `deque`를 쓴다. `list.pop(0)`은 느리다 |
| `dist`가 `inf`로 남는다 | 도달할 수 없는 점이거나 `bfs`를 호출하지 않았다 | `math.inf`는 "도달 불가능"의 뜻이다. `None`과 섞어 비교하지 않는다 |
| 경로가 거꾸로 나온다 | `pred`를 따라 올라간 결과를 그대로 반환했다 | `path.reverse()` 또는 `path[::-1]` |
| 경로 복원에서 무한 루프 | 시작점의 `pred`를 `None`으로 두지 않았다 | `pred[s] = None`으로 시작하고 `while pred[x] is not None`으로 멈춘다 |
| flood fill이 `RecursionError` 또는 무한 반복 | 새 색이 원래 색과 같다 | 처음에 `old == color`이면 바로 `return` |
| flood fill 결과가 다른 영역까지 번진다 | 비교를 `!= color`로 했다 | 비교 기준은 시작 칸의 **원래 색 `old`**다 |
| `IndexError` 또는 음수 인덱스로 반대쪽 칸을 읽는다 | 경계 검사가 없거나 `nr >= 0`을 빠뜨렸다 | `0 <= nr < rows and 0 <= nc < cols`. 음수 인덱스는 에러 없이 반대쪽 칸을 읽는다 |
| x와 y를 바꿔 썼다 | `pixel_map[x][y]`로 읽었다 | `x`는 열, `y`는 행 → `pixel_map[y][x]`. 문제의 정의를 먼저 확인한다 |
| 시작 칸이 `old`가 아닌데 섬을 센다 | 땅인지 확인하지 않고 탐색을 시작했다 | 탐색 시작 조건에 `grid[r][c] == '1'`을 넣는다 |
| 대각선까지 이웃으로 셌다 | 방향 벡터에 8방향을 넣었다 | 문제가 "horizontal or vertical"이면 4방향이다 |
| walk 문제에서 `False`가 나온다 | 점만 `visited`에 넣었다 | 상태는 `(점, 길이 % 3)`다 |
| DFS에서 cycle을 잘못 잡는다 | Black 점도 cycle로 봤다 | 방향 그래프는 **Gray**만 cycle. 무방향은 부모가 아닌 방문한 점 |
| 한 점에서만 DFS를 했다 | 비연결 그래프의 다른 성분을 못 본다 | 모든 점을 돌면서 White이면 시작한다 |
| 슬라이드 코드를 옮기니 `AttributeError` | `self.node_list`와 `self.__node_list`가 섞였다 | 속성 이름을 통일한다 |
| `dist == None`과 `math.inf`를 비교 | 초기값과 검사 값이 다르다 | 초기값을 `math.inf`로 했으면 `== math.inf`로 검사한다 |
| 인접 리스트를 `[[]] * n`으로 만들었다 | 모든 행이 같은 리스트를 가리킨다 | `[[] for _ in range(n)]` |
| 무방향 간선을 한 방향만 저장했다 | `adj[u].append(v)`만 했다 | 무방향이면 `adj[v].append(u)`도 한다 |

## 참고 자료

본문은 외부 자료 없이 읽을 수 있게 작성했다. 세부 사항을 더 확인할 때는 다음 공식 문서를 쓴다.

- [Python: collections.deque](https://docs.python.org/3/library/collections.html#collections.deque)
- [Python: sys.setrecursionlimit와 재귀 깊이](https://docs.python.org/3/library/sys.html#sys.setrecursionlimit)
