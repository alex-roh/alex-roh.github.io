---
title: "[ENAI607] Lecture 11 — 이진 탐색 트리(BST)로 만드는 맵"
description: "BST 성질·높이와 O(h) 비용·contains/get/add/remove(successor)·순회·퇴화 트리를 이해하고 재귀 구현과 빈칸 채우기 문제를 완성하는 Python 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
series: "ENAI607 Python Programming"
seriesOrder: 11
---

학생 번호를 key로, 이름을 value로 저장하고 싶다. 번호로 이름을 빨리 찾고, 새 학생을 넣고, 중간의 학생을 지우고, 번호 순서대로 출력도 해야 한다. **이진 탐색 트리(BST, Binary Search Tree)**는 key의 크기 순서를 트리 모양에 담아서 이 일을 모두 해 준다.

이 글은 Lecture 11의 BST를 개념부터 코드까지 순서대로 정리한다. 교수님 슬라이드의 클래스 이름(`BinSearchTree`), 속성 이름(`key`, `value`, `parent`, `left`, `right`, `__root`, `__size`), 메서드 이름(`contains`, `get`, `add`, `remove`, `__splice`)을 그대로 쓴다. 시험에서 skeleton이 주어져도 같은 이름으로 이어서 쓸 수 있게 하려는 것이다. 뒤쪽에는 Homework 11(H11.1~H11.5)의 답과, 같은 틀에서 나올 수 있는 변형 문제 10개를 전체 코드와 실제 출력으로 실었다.

**읽는 순서:** 시간이 없으면 0절(전체 클래스)을 복사해 두고 7절(remove)과 10절(문제)만 본다. 처음이면 1~9절을 순서대로 읽는다. 문제를 풀다 막히면 11절의 실수표를 본다.

모든 `python` 블록은 그대로 복사해서 실행되는 독립 예제다(Python 3.14에서 `python -I`로 확인). `text` 블록은 바로 위 코드의 실제 출력이다. 아래 트리 그림은 코드의 `draw()`가 출력한 것이다.

## 빠른 목차 — 작업과 함수 이름으로 찾기

| 찾는 작업 / 이름 | 바로가기 |
| --- | --- |
| 복사해 쓰는 BST 전체 클래스 | [0. 핵심 요약표](#summary) |
| BST property, key 비교 조건, 중복·None | [1. BST란 무엇인가](#definition) |
| 높이 h, 비용이 O(h)인 이유 | [2. 높이와 비용](#height) |
| `Node`, `__init__`, `size`, `is_empty`, map/set | [3. 클래스 구조](#structure) |
| `contains`, `get`, 반복문·재귀 | [4. 탐색](#search) |
| `add`, 기존 key의 값 교체, 반환값 | [5. 추가](#add) |
| `remove`, `__splice`, successor | [6. 삭제](#remove) |
| in-order·pre-order·post-order, `min_key`, `max_key` | [7. 순회와 최소·최대](#traversal) |
| 정렬된 입력이 만드는 퇴화 트리, 균형 | [8. 모양과 복잡도](#shape) |
| 시험장에서 쓰는 작성 순서 | [9. 구현 순서](#order) |
| H11.1~H11.5와 변형 문제 10개 | [10. 예시 문제와 답 코드](#problems) |
| 오류·실수 | [11. 흔한 실수](#pitfalls) |

<a id="summary"></a>

## 0. 핵심 요약표

| 항목 | 내용 |
| --- | --- |
| BST property | 어느 노드든 왼쪽 서브트리의 key는 모두 **더 작고**, 오른쪽 서브트리의 key는 모두 **더 크다** |
| key 조건 | 서로 비교 가능, 중복 없음, `None`은 key로 쓸 수 없음 |
| 노드 | `key`, `value`, `parent`, `left`, `right` |
| 높이 | 가장 긴 경로의 **간선 수**. 잎(leaf)은 0, 빈 트리는 -1(코드 약속) |
| `contains(key)` | 루트에서 시작, 같으면 True, 작으면 왼쪽, 크면 오른쪽, `None`이면 False |
| `get(key)` | `contains`와 같은 길, 찾으면 `value`, 못 찾으면 `None` |
| `add(key, value)` | 같은 길로 내려가다 key가 있으면 값 교체 후 **옛 값 반환**, 없으면 마지막 노드 밑에 새 노드, `None` 반환 |
| `remove(key)` | 자식 0개·1개: 노드를 떼어 내고 부모와 자식을 연결(splice). 자식 2개: successor와 key·value를 바꾼 뒤 successor를 splice |
| successor | 오른쪽 자식으로 한 번 가고, 그다음 **끝까지 왼쪽** |
| in-order | 왼쪽 → 자신 → 오른쪽. key가 **오름차순**으로 나온다 |
| 비용 | `contains`, `get`, `add`, `remove` 모두 O(h). 랜덤 순서면 h≈log N, 정렬된 순서면 h=N-1 |
| 공간 | O(N) |
| `size()`, `is_empty()` | O(1) |

아래는 이 글의 모든 코드가 쓰는 전체 클래스다. 반복문 버전(`contains`, `get`, `add`)은 교수님 슬라이드 그대로이고, 재귀 버전(`contains_rec`, `get_rec`, `add_rec`)은 H11.3~H11.5의 답이다. 마지막 줄들은 사용 예다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def contains(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return True  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return False  # key not found

    def contains_rec(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__contains_rec(self.__root, key)

    def __contains_rec(self, node, key):
        if node is None:
            return False  # base case: reached a None link, key not found
        if key == node.key:
            return True  # base case: key found
        elif key < node.key:
            return self.__contains_rec(node.left, key)  # go left
        else:
            return self.__contains_rec(node.right, key)  # go right

    def get(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return node.value  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return None  # key not found

    def get_rec(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__get_rec(self.__root, key)

    def __get_rec(self, node, key):
        if node is None:
            return None  # base case: key not found
        if key == node.key:
            return node.value  # base case: key found
        elif key < node.key:
            return self.__get_rec(node.left, key)
        else:
            return self.__get_rec(node.right, key)

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def add_rec(self, key, value):
        if key is None:
            raise KeyError("Keys cannot be None")
        old, self.__root = self.__add_rec(self.__root, None, key, value)
        return old

    # returns (old value, root of this subtree)
    def __add_rec(self, node, parent, key, value):
        if node is None:
            # reached a None link: the new node goes here
            self.__size += 1
            return None, self.Node(key, value, parent, None, None)
        if key == node.key:
            old = node.value  # key already exists: replace the value
            node.value = value
            return old, node
        elif key < node.key:
            old, node.left = self.__add_rec(node.left, node, key, value)
        else:
            old, node.right = self.__add_rec(node.right, node, key, value)
        return old, node  # relink: the subtree root does not change

    # removing a node and connecting its parent with its only child
    def __splice(self, node, child):
        if node == self.__root:
            # removing the root node
            self.__root = child
            parent = None
        else:
            # removing a non-root node
            parent = node.parent  # new parent for the child
            if parent.left == node:
                parent.left = child  # node is parent's left child
            else:
                parent.right = child  # node is parent's right child
        # linking child to its new parent
        if child is not None:
            child.parent = parent

    def remove(self, key):
        # tree cannot be empty
        if self.__size == 0:
            raise RuntimeError("The search tree is empty")
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        # finding the node with the given key
        node = self.__root  # start from the root
        found = None  # reference to the node with the given key
        while node is not None:
            if key == node.key:
                found = node  # node with key found
                break
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        if found is None:
            raise KeyError(f"Key {key} does not exist")  # key not found
        # removing the node 'found' from the tree
        if found.left is None:  # found has no left child
            self.__splice(found, found.right)
        elif found.right is None:  # found has no right child
            self.__splice(found, found.left)
        else:
            # found has both children, finding the successor node
            successor = found.right
            while successor.left is not None:
                successor = successor.left
            # exchanging the content of found and its successor
            (found.key, successor.key) = (successor.key, found.key)
            (found.value, successor.value) = (successor.value, found.value)
            # splicing successor from the tree (it has no left child)
            self.__splice(successor, successor.right)
        self.__size -= 1  # one less item in the data structure

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    def min_key(self):  # leftmost node
        if self.__root is None:
            raise RuntimeError("The search tree is empty")
        node = self.__root
        while node.left is not None:
            node = node.left
        return node.key

    def max_key(self):  # rightmost node
        if self.__root is None:
            raise RuntimeError("The search tree is empty")
        node = self.__root
        while node.right is not None:
            node = node.right
        return node.key

    def height(self):  # leaf: 0, empty tree: -1
        return self.__height(self.__root)

    def __height(self, node):
        if node is None:
            return -1
        return 1 + max(self.__height(node.left), self.__height(node.right))

    def __str__(self):
        pairs = [f"{k}: {v!r}" for (k, v) in self.items()]
        return "{" + ", ".join(pairs) + "}"

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


# ---- 사용 예 ----
tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, f"v{k}")

print(tree.draw())
print("size:", tree.size(), " height:", tree.height())
print("contains 10:", tree.contains(10), " contains 14:", tree.contains(14))
print("get 12:", tree.get(12), " get 14:", tree.get(14))
print("add 10 again, old value:", tree.add(10, "new10"))
print("add 14 (new key), old value:", tree.add(14, "v14"))
print("in-order :", tree.in_order())
print("pre-order:", tree.pre_order())
print("post-order:", tree.post_order())
print("min/max:", tree.min_key(), tree.max_key())
tree.remove(8)  # two children
print("after remove 8:", tree.in_order(), tree.size())
print(tree)
```

```text
        22
    20
        17
16
        12
            10
    8
            6
        3
            2
size: 10  height: 3
contains 10: True  contains 14: False
get 12: v12  get 14: None
add 10 again, old value: v10
add 14 (new key), old value: None
in-order : [2, 3, 6, 8, 10, 12, 14, 16, 17, 20, 22]
pre-order: [16, 8, 3, 2, 6, 12, 10, 14, 20, 17, 22]
post-order: [2, 6, 3, 10, 14, 12, 8, 17, 22, 20, 16]
min/max: 2 22
after remove 8: [2, 3, 6, 10, 12, 14, 16, 17, 20, 22] 10
{2: 'v2', 3: 'v3', 6: 'v6', 10: 'new10', 12: 'v12', 14: 'v14', 16: 'v16', 17: 'v17', 20: 'v20', 22: 'v22'}
```

> **특히 기억:** (1) 비교는 항상 `key < node.key`로 가르고 같은 때를 먼저 처리한다. (2) `add`는 key가 있으면 값만 바꾸고 size를 늘리지 않는다. (3) 자식이 둘인 노드의 삭제는 "오른쪽으로 한 번, 왼쪽 끝까지"로 successor를 찾는다. (4) 모든 연산의 비용은 개수 N이 아니라 **높이 h**에 비례한다.


<a id="definition"></a>

## 1. BST란 무엇인가

**이진 트리(binary tree)**는 각 노드가 최대 두 개의 자식(왼쪽, 오른쪽)을 갖는 트리다. 자식이 하나뿐일 때도 왼쪽인지 오른쪽인지가 중요하다. BST는 여기에 **key의 크기 규칙**을 더한 것이다.

### 1.1 BST property

모든 노드에서 다음이 성립해야 한다. 이 규칙은 항상(invariant) 지켜져야 한다.

- 왼쪽 서브트리의 모든 key < 노드의 key
- 오른쪽 서브트리의 모든 key > 노드의 key

**자식 한 칸만 비교하는 것이 아니다.** 왼쪽 서브트리 **전체**가 더 작아야 한다. 이 차이는 10절의 `is_bst` 문제에서 다시 나온다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
for k in [5, 2, 8, 0, 6, 9]:
    tree.add(k, None)

print(tree.draw())
print(tree.in_order())
```

```text
        9
    8
        6
5
    2
        0
[0, 2, 5, 6, 8, 9]
```

트리를 옆으로 눕혀 그렸다. **오른쪽 자식이 위, 왼쪽 자식이 아래**에 나온다. 머리를 왼쪽으로 기울여 보면 일반적인 트리 모양이 된다. 들여쓰기 한 칸(4칸)이 깊이 한 단계다. 루트는 맨 왼쪽의 5이고, 위쪽의 8, 9, 6이 오른쪽 서브트리, 아래쪽의 2, 0이 왼쪽 서브트리다.

### 1.2 key의 조건

| 조건 | 의미 |
| --- | --- |
| 비교 가능 | `<`, `==`로 두 key의 크기를 항상 가릴 수 있다(total order). 숫자끼리, 문자열끼리 등 |
| 중복 없음 | 같은 key를 다시 `add`하면 새 노드가 아니라 **값 교체** |
| `None` 금지 | `key is None`이면 `KeyError`를 낸다 |

교수님은 보통 `<`와 `==`만 쓴다고 했다. 정수와 문자열처럼 서로 비교할 수 없는 key를 섞으면 `TypeError`가 난다.

### 1.3 Set과 Map

key만 저장하면 **Set** 인터페이스, key와 value를 함께 저장하면 **Map(dictionary)** 인터페이스다. 이번 강의는 Map이다. value는 `None`이어도 되지만, 그러면 `get`의 반환값 `None`이 "없음"인지 "값이 None"인지 구별되지 않는다. 존재 여부는 `contains`로 확인한다.

<a id="height"></a>

## 2. 높이와 비용 — 왜 O(h)인가

노드의 **높이(height)**는 그 노드에서 잎까지 가는 가장 긴 경로의 **간선 수**다. 트리의 높이는 루트의 높이이고 보통 h로 쓴다. 잎의 높이는 0이다. 이 글의 코드는 빈 트리의 높이를 -1로 정한다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def height(self):  # leaf: 0, empty tree: -1
        return self.__height(self.__root)

    def __height(self, node):
        if node is None:
            return -1
        return 1 + max(self.__height(node.left), self.__height(node.right))

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
print("empty height:", tree.height())

tree.add(7, None)
print("one node height:", tree.height())

tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, None)
print(tree.draw())
print("height:", tree.height())
```

```text
empty height: -1
one node height: 0
        22
    20
        17
16
        12
            10
    8
            6
        3
            2
height: 3
```

루트 16에서 가장 깊은 잎까지(16→8→3→2 또는 16→8→12→10) 간선이 3개이므로 h=3이다.

`contains`, `get`, `add`, `remove`는 루트에서 한 방향으로 내려가며 **한 레벨에 한 번** 비교한다. 아래로 갈 수 있는 길이는 최대 h이므로 비교는 많아야 h+1번이다. 그래서 비용이 O(h)다. 값이 N개 있어도 트리가 낮으면 빠르고, 높으면 느리다.

<a id="structure"></a>

## 3. 클래스 구조 — Node와 인터페이스

`Node`는 `BinSearchTree` 안에 들어 있는 클래스다. 노드마다 key, value, 그리고 세 개의 참조(parent, left, right)를 가진다. 없는 자식과 루트의 부모는 `None`이다. 트리 객체는 `__root`(루트 노드 참조)와 `__size`(저장된 쌍의 개수)만 갖는다.

```text
class BinSearchTree:
    class Node:
        def __init__(self, key, value, parent, left, right):
            ...
    def __init__(self):
        self.__root = None   # 루트 노드
        self.__size = 0      # key/value 쌍의 수
```

| 메서드 | 하는 일 | 비용 |
| --- | --- | --- |
| `size()` | 저장된 쌍의 수 | O(1) |
| `is_empty()` | 비어 있는가 | O(1) |
| `add(key, value)` | 추가 또는 값 교체, 옛 값(없으면 `None`) 반환 | O(h) |
| `contains(key)` | key가 있는가 | O(h) |
| `get(key)` | value 반환, 없으면 `None` | O(h) |
| `remove(key)` | 삭제, 없는 key면 `KeyError` | O(h) |

`__root`처럼 밑줄 두 개로 시작하는 이름은 클래스 밖에서 `tree.__root`로 접근할 수 없다(name mangling). 그래서 트리 전체를 도는 코드는 **클래스 안의 메서드**로 쓰고, 재귀에는 노드를 인자로 받는 도우미 메서드 `__xxx(self, node, ...)`를 따로 둔다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key


tree = BinSearchTree()
print(tree.size(), tree.is_empty())
tree.add(4, "four")
print(tree.size(), tree.is_empty())

try:
    tree.add(None, "x")
except KeyError as error:
    print("KeyError:", error)

try:
    print(tree.__root)
except AttributeError:
    print("tree.__root: AttributeError")
```

```text
0 True
1 False
KeyError: 'Keys cannot be None'
tree.__root: AttributeError
```

<a id="search"></a>

## 4. 탐색 — `contains(key)`와 `get(key)`

### 4.1 알고리즘

1. `key`가 `None`이면 예외를 낸다.
2. 루트에서 시작한다.
3. 현재 노드의 key와 비교한다. 같으면 찾았다. 작으면 왼쪽 자식으로, 크면 오른쪽 자식으로 간다.
4. 자식이 `None`이라 더 못 가면 없는 key다.

`contains`는 `True/False`를, `get`은 찾으면 노드의 `value`, 못 찾으면 `None`을 돌려준다. 두 메서드는 한 줄만 다르다.

슬라이드의 트리(16, 8, 20, 3, 12, 17, 22, 2, 6, 10)에서 10과 14를 찾는 길을 `path`로 출력해 본다. `path`는 탐색 중 방문한 key를 모아 주는 보조 메서드다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def contains(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return True  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return False  # key not found

    def get(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return node.value  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return None  # key not found

    # keys visited while searching for key (the cost of a search)
    def path(self, key):
        visited = []
        node = self.__root
        while node is not None:
            visited.append(node.key)
            if key == node.key:
                break
            elif key < node.key:
                node = node.left
            else:
                node = node.right
        return visited

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, f"v{k}")

print(tree.draw())
print("path to 10:", tree.path(10), tree.contains(10), tree.get(10))
print("path to 14:", tree.path(14), tree.contains(14), tree.get(14))
```

```text
        22
    20
        17
16
        12
            10
    8
            6
        3
            2
path to 10: [16, 8, 12, 10] True v10
path to 14: [16, 8, 12] False None
```

10은 16→8→12→10으로 4번, 14는 16→8→12까지 가서 12의 오른쪽이 `None`이라 실패한다. 이 값들을 보면 "방문한 노드 수 ≤ h+1"이 눈에 보인다.

### 4.2 재귀 버전 (H11.3, H11.4)

재귀 버전은 "이 서브트리에서 key를 찾아라"를 한 단계 아래 서브트리에 맡긴다. 재귀 함수는 항상 **끝나는 조건(base case)**부터 쓴다.

```text
__contains_rec(node, key)
    node가 None        -> False        (base case: 없음)
    key == node.key    -> True         (base case: 찾음)
    key <  node.key    -> __contains_rec(node.left, key)
    key >  node.key    -> __contains_rec(node.right, key)
```

`get_rec`는 `False/True` 자리에 `None/node.value`를 넣으면 된다. 재귀 호출 앞의 **`return`을 빼먹지 않는다.** 빼면 결과가 `None`으로 사라진다. 내려갈 때마다 서브트리의 높이가 하나씩 줄어드니 호출 횟수는 많아야 h+1이고, 시간은 O(h), 호출 스택 때문에 추가 공간도 O(h)다. 반복문 버전은 추가 공간이 O(1)이다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def contains(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return True  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return False  # key not found

    def get(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return node.value  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return None  # key not found

    def contains_rec(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__contains_rec(self.__root, key)

    def __contains_rec(self, node, key):
        if node is None:
            return False  # base case: reached a None link, key not found
        if key == node.key:
            return True  # base case: key found
        elif key < node.key:
            return self.__contains_rec(node.left, key)  # go left
        else:
            return self.__contains_rec(node.right, key)  # go right

    def get_rec(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__get_rec(self.__root, key)

    def __get_rec(self, node, key):
        if node is None:
            return None  # base case: key not found
        if key == node.key:
            return node.value  # base case: key found
        elif key < node.key:
            return self.__get_rec(node.left, key)
        else:
            return self.__get_rec(node.right, key)


tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, f"v{k}")

for key in [10, 14, 16, 22, 1]:
    print(key, tree.contains(key), tree.contains_rec(key), tree.get(key), tree.get_rec(key))
```

```text
10 True True v10 v10
14 False False None None
16 True True v16 v16
22 True True v22 v22
1 False False None None
```

<a id="add"></a>

## 5. 추가 — `add(key, value)`

### 5.1 알고리즘

1. `key`가 `None`이면 예외.
2. 트리가 비었으면 루트 노드를 만들고 size를 1 늘리고 `None`을 반환한다.
3. 아니면 `contains`처럼 내려간다. 이때 **마지막으로 방문한 노드 `prev`**를 기억해 둔다.
4. key를 찾으면 value를 새 값으로 바꾸고 **옛 값을 반환**한다. size는 그대로다.
5. 못 찾고 `None`에 도달하면 새 노드를 만들어 `prev`의 왼쪽(`key < prev.key`) 또는 오른쪽에 붙인다. size를 1 늘리고 `None`을 반환한다.

새 노드는 항상 **잎**으로 들어간다. 기존 노드의 위치는 바뀌지 않는다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, f"v{k}")

print("add 10 (existing):", tree.add(10, "NEW"), "size", tree.size())
print("add 14 (new)     :", tree.add(14, "v14"), "size", tree.size())
print(tree.draw())
print(tree.in_order())
```

```text
add 10 (existing): v10 size 10
add 14 (new)     : None size 11
        22
    20
        17
16
            14
        12
            10
    8
            6
        3
            2
[2, 3, 6, 8, 10, 12, 14, 16, 17, 20, 22]
```

14는 12의 오른쪽 잎으로 붙었다. 같은 key에서는 옛 값 `'v10'`이 반환되고 size가 늘지 않았다.

### 5.2 재귀 버전 (H11.5)

재귀 `add`는 "새 노드가 만들어지면 그것을 부모에게 돌려주고, 부모가 자기 `left`나 `right`에 다시 연결한다"는 방식이다. 옛 값도 같이 돌려줘야 하므로 `(옛 값, 서브트리의 루트)` 튜플을 반환한다.

```text
__add_rec(node, parent, key, value)
    node가 None     -> 새 Node를 만들고 size += 1, (None, 새 노드) 반환
    key == node.key -> value 교체, (옛 값, node) 반환
    key <  node.key -> 옛 값, node.left  = __add_rec(node.left, node, ...)
    key >  node.key -> 옛 값, node.right = __add_rec(node.right, node, ...)
    마지막에 (옛 값, node) 반환   # 서브트리의 루트는 그대로
```

`node.left = ...`로 **다시 대입**하는 것이 핵심이다. 대부분은 같은 노드를 다시 붙이는 것이라 달라지는 게 없고, `None` 자리에서만 새 노드가 연결된다. 시간은 O(h)다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def add_rec(self, key, value):
        if key is None:
            raise KeyError("Keys cannot be None")
        old, self.__root = self.__add_rec(self.__root, None, key, value)
        return old

    # returns (old value, root of this subtree)
    def __add_rec(self, node, parent, key, value):
        if node is None:
            # reached a None link: the new node goes here
            self.__size += 1
            return None, self.Node(key, value, parent, None, None)
        if key == node.key:
            old = node.value  # key already exists: replace the value
            node.value = value
            return old, node
        elif key < node.key:
            old, node.left = self.__add_rec(node.left, node, key, value)
        else:
            old, node.right = self.__add_rec(node.right, node, key, value)
        return old, node  # relink: the subtree root does not change

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


a = BinSearchTree()
b = BinSearchTree()
keys = [4, 6, 0, 3, 1, 2, 7]
for k in keys:
    a.add(k, k * 10)
    b.add_rec(k, k * 10)

print(b.draw())
print("same order:", a.pre_order() == b.pre_order(), "size:", b.size())
print("replace 3:", b.add_rec(3, 99), "size:", b.size())
print("new 5    :", b.add_rec(5, 50), "size:", b.size())
print(b.in_order())
```

```text
        7
    6
4
        3
                2
            1
    0
same order: True size: 7
replace 3: 30 size: 7
new 5    : None size: 8
[0, 1, 2, 3, 4, 5, 6, 7]
```

<a id="remove"></a>

## 6. 삭제 — `remove(key)`

삭제가 이 단원에서 가장 까다롭다. 먼저 key가 있는 노드 `found`를 찾는다. 트리가 비었으면 `RuntimeError`, key가 `None`이면 `KeyError`, 못 찾으면 `KeyError`를 낸다. 그다음 `found`의 자식 수에 따라 세 경우로 나뉜다.

| 경우 | 처리 |
| --- | --- |
| 자식 0개 (잎) | 부모의 링크를 `None`으로 바꾼다 (splice) |
| 자식 1개 | `found`를 건너뛰고 부모와 그 자식을 직접 연결한다 (splice) |
| 자식 2개 | successor를 찾아 key·value를 서로 **바꾸고**, successor 노드를 splice한다 |

마지막에 `size`를 1 줄인다.

### 6.1 splice — 노드를 떼어 내고 부모와 자식을 잇기

`__splice(node, child)`는 `node`를 트리에서 빼고 그 자리에 `child`(없으면 `None`)를 넣는다. 세 가지를 모두 고쳐야 한다.

1. `node`가 루트이면 `__root = child`, 아니면 부모의 `left` 또는 `right`를 `child`로 바꾼다.
2. `child`가 `None`이 아니면 `child.parent`를 새 부모로 바꾼다.

잎은 `child`가 `None`인 특수한 경우다. `found.left is None`이면 `found.right`(없으면 `None`)와 이으면 되고, `found.right is None`이면 `found.left`와 잇는다. 이 두 줄이 자식 0개와 1개를 모두 처리한다.

### 6.2 자식이 둘일 때 — successor

**successor**는 key를 크기순으로 나열했을 때 바로 다음 key를 가진 노드다. 자식이 둘이면 오른쪽 서브트리가 있으므로 다음처럼 찾는다.

```text
successor = found.right          # 오른쪽으로 한 번
while successor.left is not None:
    successor = successor.left   # 끝까지 왼쪽
```

successor는 오른쪽 서브트리에서 가장 작은 노드이므로 **왼쪽 자식이 없다**. 따라서 자식이 많아야 하나라서 splice할 수 있다. `found`와 successor의 key·value를 맞바꿔도 BST property는 유지된다. 왼쪽 서브트리는 모두 successor보다 작고, 오른쪽의 나머지는 모두 successor보다 크기 때문이다. 바꾼 뒤에는 "successor 자리에 이제 지워야 할 옛 key가 있다"고 보고 그 노드를 splice한다.

슬라이드의 두 예를 그대로 실행한다. 12는 자식이 하나(10), 8은 자식이 둘(3, 12)이다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    # removing a node and connecting its parent with its only child
    def __splice(self, node, child):
        if node == self.__root:
            # removing the root node
            self.__root = child
            parent = None
        else:
            # removing a non-root node
            parent = node.parent  # new parent for the child
            if parent.left == node:
                parent.left = child  # node is parent's left child
            else:
                parent.right = child  # node is parent's right child
        # linking child to its new parent
        if child is not None:
            child.parent = parent

    def remove(self, key):
        # tree cannot be empty
        if self.__size == 0:
            raise RuntimeError("The search tree is empty")
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        # finding the node with the given key
        node = self.__root  # start from the root
        found = None  # reference to the node with the given key
        while node is not None:
            if key == node.key:
                found = node  # node with key found
                break
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        if found is None:
            raise KeyError(f"Key {key} does not exist")  # key not found
        # removing the node 'found' from the tree
        if found.left is None:  # found has no left child
            self.__splice(found, found.right)
        elif found.right is None:  # found has no right child
            self.__splice(found, found.left)
        else:
            # found has both children, finding the successor node
            successor = found.right
            while successor.left is not None:
                successor = successor.left
            # exchanging the content of found and its successor
            (found.key, successor.key) = (successor.key, found.key)
            (found.value, successor.value) = (successor.value, found.value)
            # splicing successor from the tree (it has no left child)
            self.__splice(successor, successor.right)
        self.__size -= 1  # one less item in the data structure

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


def build():
    tree = BinSearchTree()
    for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
        tree.add(k, f"v{k}")
    return tree

tree = build()
print("start")
print(tree.draw())

tree.remove(12)  # one child: splice
print("\nremove 12")
print(tree.draw())

tree = build()
tree.remove(8)  # two children: successor of 8 is 10
print("\nremove 8 (from the start tree)")
print(tree.draw())
print(tree.in_order(), tree.size())
```

```text
start
        22
    20
        17
16
        12
            10
    8
            6
        3
            2

remove 12
        22
    20
        17
16
        10
    8
            6
        3
            2

remove 8 (from the start tree)
        22
    20
        17
16
        12
    10
            6
        3
            2
[2, 3, 6, 10, 12, 16, 17, 20, 22] 9
```

두 번째 경우를 단계로 풀면 이렇다. 8의 오른쪽 자식은 12이고 12의 왼쪽 끝은 10이므로 successor는 10이다. 8과 10의 key·value를 맞바꾸면 10이 8의 자리에, 8이 옛 10의 자리(잎)에 있다. 그 잎을 splice로 떼면 끝난다. 결과 그림에서 10이 루트의 왼쪽 자식이다.

### 6.3 예외와 연속 삭제

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    # removing a node and connecting its parent with its only child
    def __splice(self, node, child):
        if node == self.__root:
            # removing the root node
            self.__root = child
            parent = None
        else:
            # removing a non-root node
            parent = node.parent  # new parent for the child
            if parent.left == node:
                parent.left = child  # node is parent's left child
            else:
                parent.right = child  # node is parent's right child
        # linking child to its new parent
        if child is not None:
            child.parent = parent

    def remove(self, key):
        # tree cannot be empty
        if self.__size == 0:
            raise RuntimeError("The search tree is empty")
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        # finding the node with the given key
        node = self.__root  # start from the root
        found = None  # reference to the node with the given key
        while node is not None:
            if key == node.key:
                found = node  # node with key found
                break
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        if found is None:
            raise KeyError(f"Key {key} does not exist")  # key not found
        # removing the node 'found' from the tree
        if found.left is None:  # found has no left child
            self.__splice(found, found.right)
        elif found.right is None:  # found has no right child
            self.__splice(found, found.left)
        else:
            # found has both children, finding the successor node
            successor = found.right
            while successor.left is not None:
                successor = successor.left
            # exchanging the content of found and its successor
            (found.key, successor.key) = (successor.key, found.key)
            (found.value, successor.value) = (successor.value, found.value)
            # splicing successor from the tree (it has no left child)
            self.__splice(successor, successor.right)
        self.__size -= 1  # one less item in the data structure

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)


tree = BinSearchTree()
try:
    tree.remove(1)
except RuntimeError as error:
    print("RuntimeError:", error)

for k in [5, 2, 8, 1, 3]:
    tree.add(k, None)

try:
    tree.remove(7)
except KeyError as error:
    print("KeyError:", error)

for k in [5, 1, 8, 2, 3]:  # the root (two children) goes first
    tree.remove(k)
    print("remove", k, "->", tree.in_order(), "size", tree.size())
```

```text
RuntimeError: The search tree is empty
KeyError: 'Key 7 does not exist'
remove 5 -> [1, 2, 3, 8] size 4
remove 1 -> [2, 3, 8] size 3
remove 8 -> [2, 3] size 2
remove 2 -> [3] size 1
remove 3 -> [] size 0
```

<a id="traversal"></a>

## 7. 순회와 최소·최대

**순회(traversal)**는 모든 노드를 한 번씩 방문하는 방법이다. 재귀로 쓰며 "자신을 언제 처리하느냐"만 다르다.

| 이름 | 순서 | 용도 |
| --- | --- | --- |
| in-order | 왼쪽 → 자신 → 오른쪽 | BST에서 key가 **오름차순**으로 나온다 |
| pre-order | 자신 → 왼쪽 → 오른쪽 | 트리 모양 복제·저장 |
| post-order | 왼쪽 → 오른쪽 → 자신 | 자식을 먼저 처리해야 할 때(삭제, 높이 등) |

모든 노드를 한 번씩 방문하므로 O(N)이다. in-order가 정렬된 key를 준다는 사실은 BST property에서 바로 나온다. 어떤 노드보다 작은 key는 모두 왼쪽에, 큰 key는 모두 오른쪽에 있기 때문이다. 이를 이용해 정렬이나 "BST인지 검사"를 할 수 있다.

**최솟값**은 루트에서 `left`가 `None`일 때까지 왼쪽으로, **최댓값**은 `right`가 `None`일 때까지 오른쪽으로 내려간 노드다. 비용은 O(h)다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    def min_key(self):  # leftmost node
        if self.__root is None:
            raise RuntimeError("The search tree is empty")
        node = self.__root
        while node.left is not None:
            node = node.left
        return node.key

    def max_key(self):  # rightmost node
        if self.__root is None:
            raise RuntimeError("The search tree is empty")
        node = self.__root
        while node.right is not None:
            node = node.right
        return node.key

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, f"v{k}")

print(tree.draw())
print("in-order  :", tree.in_order())
print("pre-order :", tree.pre_order())
print("post-order:", tree.post_order())
print("items     :", tree.items()[:3], "...")
print("min/max   :", tree.min_key(), tree.max_key())

shuffled = BinSearchTree()
for k in [9, 3, 7, 1, 8, 2, 5]:
    shuffled.add(k, None)
print("sorted    :", shuffled.in_order())
```

```text
        22
    20
        17
16
        12
            10
    8
            6
        3
            2
in-order  : [2, 3, 6, 8, 10, 12, 16, 17, 20, 22]
pre-order : [16, 8, 3, 2, 6, 12, 10, 20, 17, 22]
post-order: [2, 6, 3, 10, 12, 8, 17, 22, 20, 16]
items     : [(2, 'v2'), (3, 'v3'), (6, 'v6')] ...
min/max   : 2 22
sorted    : [1, 2, 3, 5, 7, 8, 9]
```

**높이를 재귀로 구하는 식**도 post-order 형태다. `height(node) = 1 + max(height(left), height(right))`이고 `None`이면 -1이다. 잎은 `1 + max(-1, -1) = 0`이 되어 약속과 맞는다.

<a id="shape"></a>

## 8. 모양과 복잡도 — 퇴화 트리와 균형 트리

같은 key라도 **넣는 순서**에 따라 트리 모양이 달라진다. BST는 스스로 균형을 맞추지 않는다.

- 정렬된 순서(0, 1, 2, ...)로 넣으면 새 key는 항상 가장 큰 값이라 계속 오른쪽에만 붙는다. 연결 리스트와 같은 **퇴화 트리(degenerate tree)**가 되고 h = N-1이다.
- 가운데 값부터 넣으면 양쪽이 고르게 채워져 h ≈ log₂ N이다.
- 무작위 순서면 평균적으로 h는 O(log N)이다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def height(self):  # leaf: 0, empty tree: -1
        return self.__height(self.__root)

    def __height(self, node):
        if node is None:
            return -1
        return 1 + max(self.__height(node.left), self.__height(node.right))

    # keys visited while searching for key (the cost of a search)
    def path(self, key):
        visited = []
        node = self.__root
        while node is not None:
            visited.append(node.key)
            if key == node.key:
                break
            elif key < node.key:
                node = node.left
            else:
                node = node.right
        return visited


def build(keys):
    tree = BinSearchTree()
    for k in keys:
        tree.add(k, None)
    return tree

sorted_keys = list(range(1, 16))
median_first = [8, 4, 12, 2, 6, 10, 14, 1, 3, 5, 7, 9, 11, 13, 15]
mixed = [5, 11, 3, 14, 8, 1, 12, 6, 15, 2, 9, 4, 13, 7, 10]

for name, keys in [("sorted", sorted_keys), ("median first", median_first), ("mixed", mixed)]:
    tree = build(keys)
    print(f"{name:13s} height {tree.height():2d}  steps to find 15: {len(tree.path(15))}")
```

```text
sorted        height 14  steps to find 15: 15
median first  height  3  steps to find 15: 4
mixed         height  4  steps to find 15: 4
```

| 상황 | 높이 h | `contains/get/add/remove` |
| --- | --- | --- |
| 무작위 순서(평균) | O(log N) | O(log N) |
| 정렬된 순서(최악) | N-1 = O(N) | O(N) |
| `size`, `is_empty` | | O(1) |
| 공간 | | O(N) |

해시 테이블보다 BST가 나은 점은 key의 **순서**를 쓸 수 있다는 것이다(정렬된 출력, 최솟값, 범위 질의). 교수님도 범위 질의를 언급했다. 균형을 스스로 맞추는 트리(AVL, red-black)는 이 강의 범위가 아니다.

<a id="order"></a>

## 9. 시험장에서 쓰는 구현 순서

빈 파일에서 BST를 직접 써야 한다면 다음 순서가 안전하다. 앞 단계가 되어야 뒤 단계를 시험해 볼 수 있다.

| 순서 | 쓸 것 | 확인 방법 |
| --- | --- | --- |
| 1 | `Node`, `__init__`(`__root`, `__size`), `size`, `is_empty` | 빈 트리의 `size()`가 0 |
| 2 | `add` | 몇 개 넣어 보고 `size()` 확인 |
| 3 | `in_order` 같은 출력용 메서드 | 정렬된 key가 나오는지로 `add`를 검증 |
| 4 | `contains`, `get` | 있는 key, 없는 key 둘 다 호출 |
| 5 | `remove`: 잎 → 자식 1개 → 자식 2개 → 루트 순서로 시험 | 매번 `in_order`와 `size` 확인 |

skeleton이 주어지면 이미 있는 메서드의 이름·속성(`self.__root`, `node.left`, 반환 방식)에 **맞춰서** 쓴다. 주어진 메서드는 고치지 않는다.

<a id="problems"></a>

## 10. 예시 문제와 답 코드

문제는 교수님 과제와 같은 형식으로 영어 문장과 한국어 힌트를 함께 적었다. 답 코드는 모두 그대로 복사해 실행할 수 있다. 앞의 0절 클래스에서 문제에 필요한 부분만 골라 썼다.

### 문제 1 — Building trees from different insertion orders (H11.1)

> **Problem 1.** Illustrate how to build a binary search tree starting with an empty tree with keys (in this order): (a) 0, 1, 2, 3, 4, 5, 6; (b) 6, 5, 4, 3, 2, 1, 0; (c) 3, 2, 5, 4, 0, 1, 6; (d) 4, 6, 0, 3, 1, 2, 7. Show the tree in its initial state and after adding each key. Which one is the most efficient for searching? Which one is the least efficient? Why?

**힌트:** 손으로 그릴 때는 키마다 "루트부터 비교해 내려가 빈 자리에 붙이기"를 반복한다. 코드에서는 `shape()`로 한 줄 모양 `key(왼쪽,오른쪽)`을 매 단계 출력하고(`.`은 `None`), 마지막에 옆으로 눕힌 그림과 높이를 출력한다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def height(self):  # leaf: 0, empty tree: -1
        return self.__height(self.__root)

    def __height(self, node):
        if node is None:
            return -1
        return 1 + max(self.__height(node.left), self.__height(node.right))

    # one-line shape: key(left,right), '.' means a None link
    def shape(self):
        return self.__shape(self.__root)

    def __shape(self, node):
        if node is None:
            return "."
        if node.left is None and node.right is None:
            return str(node.key)
        return f"{node.key}({self.__shape(node.left)},{self.__shape(node.right)})"

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


orders = [
    [0, 1, 2, 3, 4, 5, 6],
    [6, 5, 4, 3, 2, 1, 0],
    [3, 2, 5, 4, 0, 1, 6],
    [4, 6, 0, 3, 1, 2, 7],
]
for order in orders:
    tree = BinSearchTree()
    print("order", order)
    print("  start :", tree.shape())
    for k in order:
        tree.add(k, None)
        print(f"  add {k} :", tree.shape())
    print(tree.draw())
    print("height", tree.height())
    print()
```

```text
order [0, 1, 2, 3, 4, 5, 6]
  start : .
  add 0 : 0
  add 1 : 0(.,1)
  add 2 : 0(.,1(.,2))
  add 3 : 0(.,1(.,2(.,3)))
  add 4 : 0(.,1(.,2(.,3(.,4))))
  add 5 : 0(.,1(.,2(.,3(.,4(.,5)))))
  add 6 : 0(.,1(.,2(.,3(.,4(.,5(.,6))))))
                        6
                    5
                4
            3
        2
    1
0
height 6

order [6, 5, 4, 3, 2, 1, 0]
  start : .
  add 6 : 6
  add 5 : 6(5,.)
  add 4 : 6(5(4,.),.)
  add 3 : 6(5(4(3,.),.),.)
  add 2 : 6(5(4(3(2,.),.),.),.)
  add 1 : 6(5(4(3(2(1,.),.),.),.),.)
  add 0 : 6(5(4(3(2(1(0,.),.),.),.),.),.)
6
    5
        4
            3
                2
                    1
                        0
height 6

order [3, 2, 5, 4, 0, 1, 6]
  start : .
  add 3 : 3
  add 2 : 3(2,.)
  add 5 : 3(2,5)
  add 4 : 3(2,5(4,.))
  add 0 : 3(2(0,.),5(4,.))
  add 1 : 3(2(0(.,1),.),5(4,.))
  add 6 : 3(2(0(.,1),.),5(4,6))
        6
    5
        4
3
    2
            1
        0
height 3

order [4, 6, 0, 3, 1, 2, 7]
  start : .
  add 4 : 4
  add 6 : 4(.,6)
  add 0 : 4(0,6)
  add 3 : 4(0(.,3),6)
  add 1 : 4(0(.,3(1,.)),6)
  add 2 : 4(0(.,3(1(.,2),.)),6)
  add 7 : 4(0(.,3(1(.,2),.)),6(.,7))
        7
    6
4
        3
                2
            1
    0
height 4
```

**풀이:** (a)와 (b)는 정렬된(또는 역순으로 정렬된) 입력이라 한쪽으로만 자라는 퇴화 트리이고 높이가 6이다. 7번째 key를 찾으려면 7번 비교해야 한다. (c)는 높이가 3, (d)는 높이가 4다. 검색에는 높이가 낮은 **(c)가 가장 효율적**이고, 높이가 가장 큰 **(a), (b)가 가장 비효율적**이다. 탐색 비용이 O(h)이기 때문이다.

### 문제 2 — Removing keys 6, 9 and 11 (H11.2)

> **Problem 2.** Consider the binary search tree shown below. Illustrate the key removal operations step by step for: remove key 6, remove key 9, remove key 11. For each case, start from the tree shown (the three removals are independent).

**주의:** 과제의 원래 그림은 이 노트에 없다. 아래 트리는 6, 9, 11을 각각 **잎 / 자식 1개 / 자식 2개** 경우로 만나도록 직접 만든 **예시(sample)**다. 실제 과제 그림에서도 같은 방법으로 풀면 된다.

**힌트:** 경우를 먼저 판단한다. 6은 자식이 없다. 9는 자식이 10 하나다. 11은 자식이 9와 13 둘이라서 successor(오른쪽 13에서 왼쪽 끝 12)와 맞바꾼다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    # removing a node and connecting its parent with its only child
    def __splice(self, node, child):
        if node == self.__root:
            # removing the root node
            self.__root = child
            parent = None
        else:
            # removing a non-root node
            parent = node.parent  # new parent for the child
            if parent.left == node:
                parent.left = child  # node is parent's left child
            else:
                parent.right = child  # node is parent's right child
        # linking child to its new parent
        if child is not None:
            child.parent = parent

    def remove(self, key):
        # tree cannot be empty
        if self.__size == 0:
            raise RuntimeError("The search tree is empty")
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        # finding the node with the given key
        node = self.__root  # start from the root
        found = None  # reference to the node with the given key
        while node is not None:
            if key == node.key:
                found = node  # node with key found
                break
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        if found is None:
            raise KeyError(f"Key {key} does not exist")  # key not found
        # removing the node 'found' from the tree
        if found.left is None:  # found has no left child
            self.__splice(found, found.right)
        elif found.right is None:  # found has no right child
            self.__splice(found, found.left)
        else:
            # found has both children, finding the successor node
            successor = found.right
            while successor.left is not None:
                successor = successor.left
            # exchanging the content of found and its successor
            (found.key, successor.key) = (successor.key, found.key)
            (found.value, successor.value) = (successor.value, found.value)
            # splicing successor from the tree (it has no left child)
            self.__splice(successor, successor.right)
        self.__size -= 1  # one less item in the data structure

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


def build():
    tree = BinSearchTree()
    for k in [8, 4, 15, 2, 6, 11, 18, 9, 13, 10, 12]:
        tree.add(k, str(k))
    return tree

print("sample tree")
print(build().draw())

for key in [6, 9, 11]:
    tree = build()
    tree.remove(key)
    print(f"\nremove {key}")
    print(tree.draw())
    print(tree.in_order(), "size", tree.size())
```

```text
sample tree
        18
    15
            13
                12
        11
                10
            9
8
        6
    4
        2

remove 6
        18
    15
            13
                12
        11
                10
            9
8
    4
        2
[2, 4, 8, 9, 10, 11, 12, 13, 15, 18] size 10

remove 9
        18
    15
            13
                12
        11
            10
8
        6
    4
        2
[2, 4, 6, 8, 10, 11, 12, 13, 15, 18] size 10

remove 11
        18
    15
            13
        12
                10
            9
8
        6
    4
        2
[2, 4, 6, 8, 9, 10, 12, 13, 15, 18] size 10
```

**단계별 설명:**

- **6 제거 (잎):** 6의 부모 4의 `right`를 `None`으로 바꾼다. 다른 노드는 그대로다.
- **9 제거 (자식 1개):** 9의 유일한 자식 10을 9의 부모 11의 `left`에 직접 연결한다. 10이 9의 자리로 올라간다.
- **11 제거 (자식 2개):** successor는 오른쪽 자식 13에서 왼쪽 끝으로 내려간 12다. 11 자리의 key를 12로 바꾸고 옛 12 자리(잎)를 지운다. 결과에서 11 자리에 12가 있다.

### 문제 3 — Recursive contains, get and add (H11.3~H11.5)

> **Problem 3.** Write and test a recursive version of `contains(key)`, `get(key)` and `add(key, value)` for the `BinSearchTree` class. `add` must return the old value if the key already exists (and replace it without changing the size), and `None` for a new key. What is the time complexity of each?

**힌트:** 공개 메서드는 `None` 검사를 하고 `self.__root`를 도우미 메서드에 넘긴다. 도우미는 base case(`node is None`)부터 쓴다. `add`는 자식 자리에 **반환값을 다시 대입**한다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def contains_rec(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__contains_rec(self.__root, key)

    def __contains_rec(self, node, key):
        if node is None:
            return False  # base case: reached a None link, key not found
        if key == node.key:
            return True  # base case: key found
        elif key < node.key:
            return self.__contains_rec(node.left, key)  # go left
        else:
            return self.__contains_rec(node.right, key)  # go right

    def get_rec(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__get_rec(self.__root, key)

    def __get_rec(self, node, key):
        if node is None:
            return None  # base case: key not found
        if key == node.key:
            return node.value  # base case: key found
        elif key < node.key:
            return self.__get_rec(node.left, key)
        else:
            return self.__get_rec(node.right, key)

    def add_rec(self, key, value):
        if key is None:
            raise KeyError("Keys cannot be None")
        old, self.__root = self.__add_rec(self.__root, None, key, value)
        return old

    # returns (old value, root of this subtree)
    def __add_rec(self, node, parent, key, value):
        if node is None:
            # reached a None link: the new node goes here
            self.__size += 1
            return None, self.Node(key, value, parent, None, None)
        if key == node.key:
            old = node.value  # key already exists: replace the value
            node.value = value
            return old, node
        elif key < node.key:
            old, node.left = self.__add_rec(node.left, node, key, value)
        else:
            old, node.right = self.__add_rec(node.right, node, key, value)
        return old, node  # relink: the subtree root does not change

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
print("empty:", tree.contains_rec(3), tree.get_rec(3))

for k, v in [(3, "three"), (2, "two"), (5, "five"), (4, "four"), (0, "zero"), (1, "one"), (6, "six")]:
    print("add", k, "->", tree.add_rec(k, v))

print(tree.draw())
print("size:", tree.size())
print("contains 4, 9:", tree.contains_rec(4), tree.contains_rec(9))
print("get 4, 9     :", tree.get_rec(4), tree.get_rec(9))
print("replace 1    :", tree.add_rec(1, "ONE"), "size", tree.size(), tree.get_rec(1))
print("in-order     :", tree.in_order())

try:
    tree.contains_rec(None)
except KeyError as error:
    print("KeyError:", error)
```

```text
empty: False None
add 3 -> None
add 2 -> None
add 5 -> None
add 4 -> None
add 0 -> None
add 1 -> None
add 6 -> None
        6
    5
        4
3
    2
            1
        0
size: 7
contains 4, 9: True False
get 4, 9     : four None
replace 1    : one size 7 ONE
in-order     : [0, 1, 2, 3, 4, 5, 6]
KeyError: 'Keys cannot be None'
```

**복잡도:** 세 메서드 모두 한 번 호출할 때마다 서브트리의 높이가 하나씩 줄고 호출당 일은 상수이므로 **시간 O(h)**다. 무작위 순서에서는 O(log N), 정렬된 순서에서는 O(N)이다. 재귀 호출 스택 때문에 추가 공간도 O(h)다.

### 문제 4 — Fill in the missing `remove` (skeleton)

> **Problem 4.** The `BinSearchTree` class below is given with all methods except `remove(key)` and `__splice(node, child)`. Complete them. `remove` must raise `RuntimeError` for an empty tree and `KeyError` for a `None` key or a key that does not exist. A node with two children is handled by exchanging its content with its successor.

**힌트:** 찾기 → 자식이 하나 이하면 `__splice(found, found.right or found.left 쪽)` → 둘이면 successor와 교환 후 `__splice(successor, successor.right)` → `size -= 1`. 루트를 지울 때 부모가 `None`인 경우를 `__splice`에서 처리한다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def contains(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return True  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return False  # key not found

    # removing a node and connecting its parent with its only child
    def __splice(self, node, child):
        if node == self.__root:
            # removing the root node
            self.__root = child
            parent = None
        else:
            # removing a non-root node
            parent = node.parent  # new parent for the child
            if parent.left == node:
                parent.left = child  # node is parent's left child
            else:
                parent.right = child  # node is parent's right child
        # linking child to its new parent
        if child is not None:
            child.parent = parent

    def remove(self, key):
        # tree cannot be empty
        if self.__size == 0:
            raise RuntimeError("The search tree is empty")
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        # finding the node with the given key
        node = self.__root  # start from the root
        found = None  # reference to the node with the given key
        while node is not None:
            if key == node.key:
                found = node  # node with key found
                break
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        if found is None:
            raise KeyError(f"Key {key} does not exist")  # key not found
        # removing the node 'found' from the tree
        if found.left is None:  # found has no left child
            self.__splice(found, found.right)
        elif found.right is None:  # found has no right child
            self.__splice(found, found.left)
        else:
            # found has both children, finding the successor node
            successor = found.right
            while successor.left is not None:
                successor = successor.left
            # exchanging the content of found and its successor
            (found.key, successor.key) = (successor.key, found.key)
            (found.value, successor.value) = (successor.value, found.value)
            # splicing successor from the tree (it has no left child)
            self.__splice(successor, successor.right)
        self.__size -= 1  # one less item in the data structure

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)

    # prints the tree sideways: right subtree on top, left subtree below
    def draw(self):
        lines = []
        self.__draw(self.__root, 0, lines)
        return "\n".join(lines) if lines else "(empty)"

    def __draw(self, node, depth, lines):
        if node is not None:
            self.__draw(node.right, depth + 1, lines)
            lines.append("    " * depth + str(node.key))
            self.__draw(node.left, depth + 1, lines)


tree = BinSearchTree()
for k in [50, 30, 70, 20, 40, 60, 80, 35, 45]:
    tree.add(k, f"v{k}")
print(tree.draw())

steps = [20, 30, 50, 80, 99]  # leaf, one child, root with two children, leaf, missing
for key in steps:
    try:
        tree.remove(key)
        print(f"remove {key}: {tree.in_order()} size {tree.size()} contains {tree.contains(key)}")
    except KeyError as error:
        print("KeyError:", error)

print(tree.draw())

empty = BinSearchTree()
try:
    empty.remove(1)
except RuntimeError as error:
    print("RuntimeError:", error)
```

```text
        80
    70
        60
50
            45
        40
            35
    30
        20
remove 20: [30, 35, 40, 45, 50, 60, 70, 80] size 8 contains False
remove 30: [35, 40, 45, 50, 60, 70, 80] size 7 contains False
remove 50: [35, 40, 45, 60, 70, 80] size 6 contains False
remove 80: [35, 40, 45, 60, 70] size 5 contains False
KeyError: 'Key 99 does not exist'
    70
60
        45
    40
        35
RuntimeError: The search tree is empty
```

**점검:** 삭제 뒤에도 `in_order()`가 오름차순이고 `size`가 정확히 하나 줄었다면 BST property가 유지된 것이다. 부모 링크(`child.parent`) 갱신을 빼먹으면 다음 삭제에서 오류가 난다.

### 문제 5 — Recursive `remove` without parent pointers

> **Problem 5.** Write a BST class whose nodes have only `key`, `value`, `left` and `right` (no parent). Implement `add(key, value)` and a **recursive** `remove(key)`. The recursive helper must return the new root of the subtree.

**힌트:** `add`와 같은 방식으로 "서브트리의 새 루트를 반환하고 부모가 다시 연결한다". 자식이 둘이면 successor의 key·value를 복사한 뒤, 오른쪽 서브트리에서 **successor의 key를 다시 재귀로 삭제**한다.

```python
class BinSearchTree:
    class Node:
        def __init__(self, key, value, left=None, right=None):
            self.key = key
            self.value = value
            self.left = left
            self.right = right

    def __init__(self):
        self.__root = None
        self.__size = 0

    def size(self):
        return self.__size

    def contains(self, key):
        node = self.__root
        while node is not None:
            if key == node.key:
                return True
            node = node.left if key < node.key else node.right
        return False

    def add(self, key, value):
        if key is None:
            raise KeyError("Keys cannot be None")
        self.__root = self.__add(self.__root, key, value)

    def __add(self, node, key, value):
        if node is None:
            self.__size += 1
            return self.Node(key, value)
        if key == node.key:
            node.value = value
        elif key < node.key:
            node.left = self.__add(node.left, key, value)
        else:
            node.right = self.__add(node.right, key, value)
        return node

    def remove(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        if not self.contains(key):
            raise KeyError(f"Key {key} does not exist")
        self.__root = self.__remove(self.__root, key)
        self.__size -= 1

    # returns the new root of this subtree
    def __remove(self, node, key):
        if key < node.key:
            node.left = self.__remove(node.left, key)
        elif key > node.key:
            node.right = self.__remove(node.right, key)
        else:
            if node.left is None:       # 0 or 1 child: the right side takes its place
                return node.right
            if node.right is None:      # only a left child
                return node.left
            successor = node.right      # two children: right, then all the way left
            while successor.left is not None:
                successor = successor.left
            node.key, node.value = successor.key, successor.value
            node.right = self.__remove(node.right, successor.key)
        return node

    def in_order(self):
        result = []
        def visit(node):
            if node is not None:
                visit(node.left)
                result.append((node.key, node.value))
                visit(node.right)
        visit(self.__root)
        return result


tree = BinSearchTree()
for k in [8, 4, 12, 2, 6, 10, 14]:
    tree.add(k, k * k)
print(tree.in_order())
for key in [2, 12, 8, 4]:
    tree.remove(key)
    print("remove", key, "->", tree.in_order(), "size", tree.size())
try:
    tree.remove(100)
except KeyError as error:
    print("KeyError:", error)
```

```text
[(2, 4), (4, 16), (6, 36), (8, 64), (10, 100), (12, 144), (14, 196)]
remove 2 -> [(4, 16), (6, 36), (8, 64), (10, 100), (12, 144), (14, 196)] size 6
remove 12 -> [(4, 16), (6, 36), (8, 64), (10, 100), (14, 196)] size 5
remove 8 -> [(4, 16), (6, 36), (10, 100), (14, 196)] size 4
remove 4 -> [(6, 36), (10, 100), (14, 196)] size 3
KeyError: 'Key 100 does not exist'
```

**설명:** 지울 노드를 만나면 `return node.right`(왼쪽이 없을 때), `return node.left`(오른쪽이 없을 때)로 **자기 자리에 올 노드를 돌려준다.** 부모가 이를 `node.left = ...`로 받아 연결하므로 `__splice`와 `parent`가 필요 없다. 이 반환값 연결이 문제 3의 `add`와 같은 패턴이다.

### 문제 6 — Height, number of nodes and leaves

> **Problem 6.** Add three recursive methods to `BinSearchTree`: `height()` (the number of edges on the longest path from the root to a leaf; an empty tree has height -1), `count_nodes()`, and `count_leaves()` (nodes with no children). Test them on an empty tree, a single node, a degenerate tree and a balanced tree.

**힌트:** 세 함수 모두 "빈 서브트리일 때의 값, 왼쪽 결과와 오른쪽 결과를 합치는 법"만 정하면 된다. 높이는 `1 + max`, 노드 수는 `1 + 합`, 잎은 자식이 둘 다 없는 노드에서 1.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key


    def height(self):
        return self.__height(self.__root)

    def __height(self, node):
        if node is None:
            return -1
        return 1 + max(self.__height(node.left), self.__height(node.right))

    def count_nodes(self):
        return self.__count_nodes(self.__root)

    def __count_nodes(self, node):
        if node is None:
            return 0
        return 1 + self.__count_nodes(node.left) + self.__count_nodes(node.right)

    def count_leaves(self):
        return self.__count_leaves(self.__root)

    def __count_leaves(self, node):
        if node is None:
            return 0
        if node.left is None and node.right is None:
            return 1  # a leaf
        return self.__count_leaves(node.left) + self.__count_leaves(node.right)


def build(keys):
    tree = BinSearchTree()
    for k in keys:
        tree.add(k, None)
    return tree

cases = {
    "empty": [],
    "single": [7],
    "degenerate": [1, 2, 3, 4, 5, 6, 7],
    "balanced": [4, 2, 6, 1, 3, 5, 7],
    "slide tree": [16, 8, 20, 3, 12, 17, 22, 2, 6, 10],
}
for name, keys in cases.items():
    t = build(keys)
    print(f"{name:11s} size {t.size():2d} nodes {t.count_nodes():2d} leaves {t.count_leaves()} height {t.height()}")
```

```text
empty       size  0 nodes  0 leaves 0 height -1
single      size  1 nodes  1 leaves 1 height 0
degenerate  size  7 nodes  7 leaves 1 height 6
balanced    size  7 nodes  7 leaves 4 height 2
slide tree  size 10 nodes 10 leaves 5 height 3
```

**점검:** `count_nodes()`는 항상 `size()`와 같아야 한다. 퇴화 트리의 잎은 1개, 완전한 균형 트리(7개)의 잎은 4개다.

### 문제 7 — Range query

> **Problem 7.** Add a method `keys_between(lo, hi)` that returns, in increasing order, all keys `k` with `lo <= k <= hi`. Do not visit subtrees that cannot contain such keys.

**힌트:** in-order 순회에 가지치기를 더한다. 현재 key가 `lo`보다 크면 왼쪽에 후보가 있을 수 있어 왼쪽을 본다. `lo <= key <= hi`이면 결과에 넣는다. 현재 key가 `hi`보다 작으면 오른쪽을 본다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key


    def keys_between(self, lo, hi):
        result = []
        self.__between(self.__root, lo, hi, result)
        return result

    def __between(self, node, lo, hi, result):
        if node is None:
            return
        if lo < node.key:
            self.__between(node.left, lo, hi, result)   # the left side may have keys >= lo
        if lo <= node.key <= hi:
            result.append(node.key)
        if node.key < hi:
            self.__between(node.right, lo, hi, result)  # the right side may have keys <= hi


tree = BinSearchTree()
for k in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(k, None)

print(tree.keys_between(5, 17))
print(tree.keys_between(13, 15))
print(tree.keys_between(0, 100))
print(tree.keys_between(23, 30))
print(tree.keys_between(8, 8))
```

```text
[6, 8, 10, 12, 16, 17]
[]
[2, 3, 6, 8, 10, 12, 16, 17, 20, 22]
[]
[8]
```

**설명:** 결과가 in-order로 쌓이므로 정렬되어 나온다. 가지치기 덕분에 시간은 O(h + 결과의 개수)다. 단순히 전체 in-order를 만들고 거르면 항상 O(N)이다.

### 문제 8 — k-th smallest key

> **Problem 8.** Add a method `kth_smallest(k)` that returns the k-th smallest key (`k = 1` is the smallest). Raise `IndexError` if `k` is out of range. Stop as soon as the answer is found.

**힌트:** in-order 순서가 곧 크기순이므로 노드를 방문할 때마다 카운터를 올리다가 `k`번째에서 멈춘다. 카운터와 결과는 재귀 호출이 함께 쓰도록 리스트에 담아 넘긴다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)


    def kth_smallest(self, k):
        if k < 1 or k > self.__size:
            raise IndexError("k out of range")
        count = [0]   # how many nodes were visited in order
        result = [None]
        self.__kth(self.__root, k, count, result)
        return result[0]

    def __kth(self, node, k, count, result):
        if node is None or count[0] >= k:
            return  # nothing here, or the answer is already found
        self.__kth(node.left, k, count, result)
        if count[0] >= k:
            return
        count[0] += 1
        if count[0] == k:
            result[0] = node.key
            return
        self.__kth(node.right, k, count, result)


tree = BinSearchTree()
for key in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10]:
    tree.add(key, None)

ordered = tree.in_order()
print(ordered)
print([tree.kth_smallest(k) for k in range(1, tree.size() + 1)])
print(all(tree.kth_smallest(k) == ordered[k - 1] for k in range(1, tree.size() + 1)))
for bad in [0, 11]:
    try:
        tree.kth_smallest(bad)
    except IndexError as error:
        print("IndexError:", bad, error)
```

```text
[2, 3, 6, 8, 10, 12, 16, 17, 20, 22]
[2, 3, 6, 8, 10, 12, 16, 17, 20, 22]
True
IndexError: 0 k out of range
IndexError: 11 k out of range
```

**설명:** 작은 k에서는 왼쪽 가지만 따라가다 일찍 끝난다. 최악은 O(N)이다. 가장 간단한 정답은 `self.in_order()[k - 1]`이고 그 방법도 맞다. 위 코드는 일찍 멈추는 버전이다.

### 문제 9 — Is this a valid BST? (`is_bst`)

> **Problem 9.** Write a function `is_bst(node)` that returns `True` if the tree rooted at `node` satisfies the BST property (all keys in the left subtree are smaller, all keys in the right subtree are larger, no duplicates). Test it on a valid tree and on a tree where each node is correct with respect to its own children but the tree is not a BST.

**힌트:** 자식과만 비교하면 틀린다. 내려갈 때마다 key가 있어야 하는 **허용 범위** `(low, high)`를 함께 넘기고, 왼쪽으로 가면 high를, 오른쪽으로 가면 low를 현재 key로 좁힌다. 범위는 둘 다 포함하지 않는다(strict).

```python
class Node:
    def __init__(self, key, left=None, right=None):
        self.key = key
        self.left = left
        self.right = right


def is_bst_local(node):
    # WRONG: compares each node only with its own children
    if node is None:
        return True
    if node.left is not None and node.left.key >= node.key:
        return False
    if node.right is not None and node.right.key <= node.key:
        return False
    return is_bst_local(node.left) and is_bst_local(node.right)


def is_bst(node, low=None, high=None):
    # every key in this subtree must satisfy low < key < high
    if node is None:
        return True
    if low is not None and node.key <= low:
        return False
    if high is not None and node.key >= high:
        return False
    return is_bst(node.left, low, node.key) and is_bst(node.right, node.key, high)


def in_order(node):
    if node is None:
        return []
    return in_order(node.left) + [node.key] + in_order(node.right)


def is_bst_in_order(node):
    keys = in_order(node)
    return all(keys[i] < keys[i + 1] for i in range(len(keys) - 1))


good = Node(10, Node(5, Node(2), Node(8)), Node(15, Node(12), Node(20)))
# 12 is the right child of 5 (12 > 5 is fine locally) but it sits left of 10
trap = Node(10, Node(5, Node(2), Node(12)), Node(15))
duplicate = Node(10, Node(5), Node(10))

for name, tree in [("good", good), ("trap", trap), ("duplicate", duplicate), ("empty", None)]:
    print(f"{name:9s} local {is_bst_local(tree)}  bounds {is_bst(tree)}  in-order {is_bst_in_order(tree)}")
```

```text
good      local True  bounds True  in-order True
trap      local True  bounds False  in-order False
duplicate local False  bounds False  in-order False
empty     local True  bounds True  in-order True
```

**설명:** `trap` 트리는 노드마다 자기 자식과는 올바르지만 12가 루트 10의 왼쪽 서브트리에 있으므로 BST가 아니다. `is_bst_local`은 이것을 놓치고, 범위를 넘기는 `is_bst`와 "in-order가 **엄격히** 증가하는가" 검사는 잡아낸다. 세 번째 트리처럼 같은 key가 있어도 BST가 아니다(중복 불가).

### 문제 10 — Word frequency with a BST (HW5.3 + BST)

> **Problem 10.** Count how many times each word occurs in a text, ignoring case and punctuation, using a `BinSearchTree` as the map word → count. Print the words and counts in alphabetical order, and the most frequent word. Check the result against `collections.Counter`.

**힌트:** 단어마다 `count = tree.get(word)`로 읽고, 없으면(`None`) 1, 있으면 `count + 1`을 `add`한다. `add`가 값을 교체하므로 새 노드가 생기지 않는다. in-order가 곧 알파벳순이다. 이 문제는 H5.3(파일의 단어 세기)을 dict 대신 BST로 푼 것이다.

```python
class BinSearchTree:
    # tree node
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key  # node key
            self.value = value  # node value
            self.parent = parent  # parent node
            self.left = left  # left child
            self.right = right  # right child

    # constructor: creates an empty tree
    def __init__(self):
        self.__root = None  # reference to the root of the tree
        self.__size = 0  # number of key/value pairs stored

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add(self, key, value):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__size == 0:
            # empty tree: the new node becomes the root
            self.__root = self.Node(key, value, None, None, None)
            self.__size += 1
            return None  # no previous value for this key
        else:
            node = self.__root  # start at the root
            prev = None  # previous node in the search path
            # go down the tree towards the leaves
            while node is not None:
                if key == node.key:
                    # key already exists: replace the value
                    temp = node.value  # saving the old value
                    node.value = value  # update current value
                    return temp  # return old value
                elif key < node.key:
                    prev = node  # update previous node
                    node = node.left  # move to left child
                else:
                    prev = node  # update previous node
                    node = node.right  # move to right child
            # key does not exist (reached a leaf)
            new_node = self.Node(key, value, prev, None, None)
            if key < prev.key:
                prev.left = new_node  # left child of prev
            else:
                prev.right = new_node  # right child of prev
            self.__size += 1  # one more key/value pair in the tree
            return None  # no previous value for this key

    def get(self, key):
        # keys cannot be None
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__root  # start from the root
        while node is not None:  # going down the tree
            if key == node.key:
                return node.value  # key found
            elif key < node.key:
                node = node.left  # move to left child
            else:
                node = node.right  # move to right child
        return None  # key not found

    def in_order(self):  # left, node, right: keys in sorted order
        result = []
        self.__in_order(self.__root, result)
        return result

    def __in_order(self, node, result):
        if node is not None:
            self.__in_order(node.left, result)
            result.append(node.key)
            self.__in_order(node.right, result)

    def pre_order(self):  # node, left, right
        result = []
        self.__pre_order(self.__root, result)
        return result

    def __pre_order(self, node, result):
        if node is not None:
            result.append(node.key)
            self.__pre_order(node.left, result)
            self.__pre_order(node.right, result)

    def post_order(self):  # left, right, node
        result = []
        self.__post_order(self.__root, result)
        return result

    def __post_order(self, node, result):
        if node is not None:
            self.__post_order(node.left, result)
            self.__post_order(node.right, result)
            result.append(node.key)

    def items(self):  # (key, value) pairs in key order
        result = []
        self.__items(self.__root, result)
        return result

    def __items(self, node, result):
        if node is not None:
            self.__items(node.left, result)
            result.append((node.key, node.value))
            self.__items(node.right, result)


import re
from collections import Counter

text = """The quick brown fox jumps over the lazy dog.
The dog barks; the fox runs away. Quick, quick!"""

tree = BinSearchTree()
words = re.findall(r"[a-z]+", text.lower())  # lower case, letters only
for word in words:
    count = tree.get(word)
    tree.add(word, 1 if count is None else count + 1)

for word, count in tree.items():
    print(f"{word:6s} {count}")

best_word, best_count = max(tree.items(), key=lambda pair: pair[1])
print("most frequent:", best_word, best_count)
print("distinct words:", tree.size(), " total words:", len(words))
print("matches Counter:", dict(tree.items()) == dict(Counter(words)))
```

```text
away   1
barks  1
brown  1
dog    2
fox    2
jumps  1
lazy   1
over   1
quick  3
runs   1
the    4
most frequent: the 4
distinct words: 11  total words: 18
matches Counter: True
```

**설명:** 문자열도 `<`, `==`로 비교되므로 key가 될 수 있다. `max(...)`는 동점이면 먼저 나온 항목(알파벳순으로 앞선 단어)을 고른다. 각 단어의 `get`과 `add`가 O(h)이므로 전체는 O(W·h)다(W는 단어 수).

<a id="pitfalls"></a>

## 11. 흔한 실수

| 증상 / 잘못된 코드 | 원인과 해결 |
| --- | --- |
| 작은 key를 오른쪽에 붙임 | `key < node.key`이면 **왼쪽**이다. 비교 방향을 그림으로 확인 |
| 같은 key를 다시 `add`했더니 size가 늘어남 | 같은 key는 값 교체만 하고 `size`는 그대로. 새 노드를 만든 경우에만 `+= 1` |
| `add`가 항상 `None`을 반환 | 기존 key이면 **옛 값**을 돌려줘야 한다. 바꾸기 전에 `temp = node.value`로 저장 |
| 재귀 호출 앞에 `return`이 없음 | `return self.__get_rec(node.left, key)`처럼 결과를 반환한다. 빼면 항상 `None` |
| 재귀 `add`가 새 노드를 못 붙임 | `node.left = self.__add(node.left, ...)`처럼 반환값을 **다시 대입**한다 |
| 빈 트리·`None` 자식에서 `node.key` 접근 오류 | 비교 전에 `node is None`부터 검사(base case 먼저) |
| `contains`에서 `==` 대신 `is` 사용 | key 비교는 `==`, `None` 검사만 `is None` |
| 반복문 `add`에서 `prev`를 갱신하지 않음 | 내려가기 전에 `prev = node`. 반복이 끝나면 `node`는 `None`이라 `prev`가 필요하다 |
| 잎 삭제에서 `None.parent` 오류 | `child`가 `None`일 때는 `child.parent = ...`를 건너뛴다 |
| 루트 삭제에서 `parent`가 `None`이라 오류 | `node == self.__root`이면 `__root = child`로 따로 처리 |
| 자식이 둘일 때 `found` 자체를 splice | 먼저 successor와 key·value를 **바꾼 뒤** successor 노드를 splice |
| successor를 왼쪽 서브트리에서 찾음 | **오른쪽으로 한 번, 그다음 끝까지 왼쪽**. 왼쪽 서브트리의 최댓값(predecessor)을 써도 맞지만 교수님 방식을 따른다 |
| `size`를 줄이지 않음 | `remove`의 모든 경로 끝에서 `self.__size -= 1` |
| `remove`에서 key가 없는데 조용히 끝남 | 없으면 `KeyError`, 빈 트리면 `RuntimeError`(슬라이드 기준) |
| `get`의 `None`을 "없음"으로 해석 | value가 `None`일 수도 있다. 존재 여부는 `contains` |
| `is_bst`를 자식과만 비교 | 서브트리 **전체**가 조건을 만족해야 한다. `(low, high)` 범위를 넘기거나 in-order 엄격 증가 검사 |
| 높이를 노드 수로 셈 | 높이는 **간선** 수다. 잎 0, 빈 트리 -1(코드 약속). 문제에서 정의를 확인 |
| 정렬된 입력을 계속 넣었는데 느림 | 퇴화 트리라 O(N)이다. 코드 오류가 아니라 BST의 성질 |
| 아주 깊은 트리에 재귀 사용 | 파이썬 재귀 깊이 기본 한도는 약 1000이다. 키 수천 개를 정렬된 순서로 넣은 뒤 재귀 연산을 부르면 `RecursionError`가 날 수 있어 반복문 버전이 더 안전하다 |
| 클래스 밖에서 `tree.__root` 접근 | name mangling 때문에 `AttributeError`. 순회·검사 코드는 클래스 안의 메서드로 쓴다 |
| 삭제 후 부모 링크를 갱신하지 않음 | `child.parent = parent`를 빠뜨리면 다음 삭제에서 잘못된 노드를 건드린다 |
