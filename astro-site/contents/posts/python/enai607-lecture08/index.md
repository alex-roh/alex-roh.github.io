---
title: "[ENAI607] Lecture 08 — 연결 리스트, 스택, 큐"
description: "SLinkedList·DLinkedList(원형 dummy 노드)의 포인터 조작, remove_back·insert·append_all·contains, Stack과 Queue를 그림과 전체 답 코드로 정리한 Python 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
series: "ENAI607 Python Programming"
seriesOrder: 8
---

학생 이름 목록의 맨 앞에 새 이름을 넣고, 맨 뒤의 이름을 지우고, 중간에 하나를 끼워 넣어야 한다. 파이썬 `list`는 이를 `insert`, `pop`으로 한 줄에 해 주지만, 그 뒤에서 어떤 일이 일어나는지는 보이지 않는다. 연결 리스트(linked list)는 그 뒤쪽을 직접 만들어 보는 자료구조다. 데이터를 담은 **노드(node)** 를 **참조(reference)** 로 이어 붙이고, 어느 참조를 어떤 순서로 바꾸는지가 문제의 전부다.

이 글은 8강의 `SLinkedList`(단일 연결 리스트), `DLinkedList`(원형 dummy 노드를 쓰는 이중 연결 리스트), 그 위에 만든 `Stack`과 `Queue`를 설명한다. 숙제 8(H8.1–H8.5)과 퀴즈 4의 내용이 모두 들어 있고, 마지막에는 비슷한 형태의 예시 문제 10개를 전체 답 코드와 함께 푼다. 암기보다 **그림으로 포인터를 따라가는 습관**이 목표다. 코드를 쓰기 전에 "노드 몇 개일 때, 어느 화살표가 바뀌는가"를 그리면 대부분의 오류가 사라진다.

**읽는 순서:** 처음이면 1–8절(단일 리스트), 9–12절(이중 리스트), 13–14절(스택·큐)을 순서대로 읽는다. 시험 중에는 0절의 전체 코드를 먼저 보고, 막히면 해당 연산의 절로 간다. 15절은 예시 문제, 16절은 흔한 실수표다.

`python` 블록은 모두 그 자체로 실행되는 독립 프로그램이고, 바로 아래의 `text` 블록이 실제 출력이다. 클래스 안의 메서드 한 조각만 보여 줄 때는 `text` 블록을 쓴다. 코드는 Python 3.14에서 `python -I`로 실행해 확인했다.

## 빠른 목차 — 연산과 클래스 이름으로 찾기

| 찾는 작업 / 이름 | 바로가기 |
| --- | --- |
| 전체 클래스를 통째로 복사하기 | [0. 핵심 요약표와 전체 코드](#quick-reference) |
| 노드, 참조, `None`, 배열과의 차이 | [1. 연결 리스트란](#linked-list) |
| `__front`, `__back`, `__size`, `size()`, `is_empty()` | [2. SLinkedList의 뼈대](#slist-basic) |
| `add_front` | [3. 앞에 넣기](#s-add-front) |
| `add_back` | [4. 뒤에 넣기](#s-add-back) |
| `remove_front` | [5. 앞에서 빼기](#s-remove-front) |
| `contains`, 순회 패턴 | [6. 찾기와 순회](#s-contains) |
| `remove_back`, 왜 O(n)인가 | [7. 뒤에서 빼기](#s-remove-back) |
| `insert(index, data)`, `append_all` | [8. 중간 삽입과 리스트 이어 붙이기](#s-insert) |
| `__str__`, `copy`, `__eq__`, `reverse`, `remove`, `get` | [8.3 보조 연산](#s-extras) |
| dummy 노드, 원형 구조, `Node(data, prev, next)` | [9. DLinkedList의 구조](#dlist) |
| `add_front`, `add_back` (이중) | [10. 이중 리스트에서 넣기](#d-add) |
| `remove_front`, `remove_back` (이중) | [11. 이중 리스트에서 빼기](#d-remove) |
| `contains`, `__str__`, `copy`, `__eq__` (이중) | [12. 이중 리스트의 순회 연산](#d-search) |
| `push`, `pop`, LIFO | [13. Stack](#stack) |
| `enqueue`, `dequeue`, FIFO | [14. Queue](#queue) |
| H8.1–H8.5, Quiz 4, 응용 문제 | [15. 예시 문제와 답 코드](#problems) |
| 오류·실수 | [16. 흔한 실수](#mistakes) |

<a id="quick-reference"></a>

## 0. 핵심 요약표와 전체 코드

### 0.1 연산별 복잡도

| 연산 | SLinkedList | DLinkedList | 한 줄 이유 |
| --- | --- | --- | --- |
| `size()`, `is_empty()` | O(1) | O(1) | `__size`만 읽는다 |
| `add_front` | O(1) | O(1) | front(또는 dummy.next)만 바꾼다 |
| `add_back` | O(1) | O(1) | `__back`(또는 dummy.prev)을 알고 있다 |
| `remove_front` | O(1) | O(1) | 두 번째 노드를 바로 안다 |
| `remove_back` | **O(n)** | O(1) | 단일: 뒤에서 두 번째 노드를 찾아야 한다 |
| `contains`, `get`, `remove(data)` | O(n) | O(n) | 처음부터 훑는다 |
| `insert(index, data)` | O(n) | O(n) | `index-1`번째까지 이동한다 |
| `append_all(other)` | O(n) | O(n) | `other`의 노드 n개를 하나씩 옮긴다 |
| 공간 | O(n) | O(n) | 저장 개수에 비례한다 |

### 0.2 한 줄 규칙

- 새 노드를 만든 뒤에는 **새 노드의 참조를 먼저 채우고**, 그다음 이웃 노드의 참조를 바꾼다.
- 단일 리스트에서 비었을 때의 특수 경우는 둘이다. 비어 있는 리스트에 넣기(`front`와 `back`을 모두 바꾼다), 마지막 노드를 빼서 비게 되기(`back`을 `None`으로 되돌린다).
- 이중 리스트에서는 `None`이 없으므로 특수 경우가 없다. 루프의 종료 조건은 `node is not self.__dummy`다.
- `self.__front`처럼 밑줄 두 개로 시작하는 이름은 클래스 밖에서 접근할 수 없다. 클래스 안에서는 다른 객체(`other.__front`)에도 접근할 수 있다.
- 빈 리스트에서 `remove_*`는 `None`을 돌려주고, `contains`는 `False`를 돌려준다.

### 0.3 SLinkedList 전체 코드 (Stack, Queue 포함)

```python
class SLinkedList:
    # nested class representing the list node
    class Node:
        # list node constructor
        def __init__(self, data, next):
            self.data = data
            self.next = next

    # linked list constructor: creates an empty list
    def __init__(self):
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_front(self, data):
        # create new front node
        node = SLinkedList.Node(data, self.__front)
        # new node is the front node
        self.__front = node
        if self.__size == 0:
            # first node: the front is also the back
            self.__back = node
        # one more item on the list
        self.__size += 1

    def add_back(self, data):
        # create new back node
        node = SLinkedList.Node(data, None)
        if self.__size == 0:
            # first node: the back node is also the front
            self.__front = node
        else:
            # link the node to the end of the list
            self.__back.next = node
        # the new node is the back node
        self.__back = node
        # one more item on the list
        self.__size += 1

    def remove_front(self):
        if self.__size == 0:
            # empty list
            return None
        # data item of the front node
        data = self.__front.data
        # the new front node
        self.__front = self.__front.next
        # one less item on the list
        self.__size -= 1
        if self.__size == 0:
            # empty list, updating back
            self.__back = None
        # return the data item of the removed node
        return data

    # H8.1: O(n) because we must find the next-to-last node
    def remove_back(self):
        if self.__size == 0:
            return None
        data = self.__back.data
        if self.__size == 1:
            # the list just became empty
            self.__front = None
            self.__back = None
        else:
            # walk to the next-to-last node
            node = self.__front
            while node.next is not self.__back:
                node = node.next
            node.next = None
            self.__back = node
        self.__size -= 1
        return data

    def contains(self, data):
        # start search at the front
        node = self.__front
        # keep going until the last node is reached
        while node is not None:
            if node.data == data:
                return True
            # move on to the next node
            node = node.next
        return False

    # returns the data item at the position index (0 = front)
    def get(self, index):
        if index < 0 or index >= self.__size:
            raise IndexError("index " + str(index) + " is out of range")
        node = self.__front
        for _ in range(index):
            node = node.next
        return node.data

    # H8.2: index must be in {0, 1, ..., size}
    def insert(self, index, data):
        if index < 0 or index > self.__size:
            raise IndexError("index " + str(index) + " is out of range")
        if index == 0:
            self.add_front(data)
        elif index == self.__size:
            self.add_back(data)
        else:
            # node at position index-1
            node = self.__front
            for _ in range(index - 1):
                node = node.next
            node.next = SLinkedList.Node(data, node.next)
            self.__size += 1

    # removes the first node holding data; returns True if one was removed
    def remove(self, data):
        prev = None
        node = self.__front
        while node is not None:
            if node.data == data:
                if prev is None:
                    self.__front = node.next
                else:
                    prev.next = node.next
                if node is self.__back:
                    self.__back = prev
                self.__size -= 1
                return True
            prev = node
            node = node.next
        return False

    # H8.3: moves all items of other_list to the back of this list
    def append_all(self, other_list):
        if other_list is self:
            return
        while not other_list.is_empty():
            self.add_back(other_list.remove_front())

    # reverses the list in place by turning every next reference around
    def reverse(self):
        prev = None
        node = self.__front
        self.__back = node
        while node is not None:
            following = node.next
            node.next = prev
            prev = node
            node = following
        self.__front = prev

    def __str__(self):
        chars = []
        node = self.__front
        while node is not None:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"

    # (shallow) copy: new nodes, same data items
    def copy(self):
        result = SLinkedList()
        node = self.__front
        while node is not None:
            result.add_back(node.data)
            node = node.next
        return result

    def __eq__(self, other):
        if not isinstance(other, SLinkedList):
            return False
        if self.__size != other.size():
            return False
        a = self.__front
        b = other.__front
        while a is not None:
            if a.data != b.data:
                return False
            a = a.next
            b = b.next
        return True


class Stack:
    def __init__(self):
        self.__list = SLinkedList()

    def size(self):
        return self.__list.size()

    def is_empty(self):
        return self.__list.is_empty()

    def push(self, item):
        self.__list.add_front(item)

    def pop(self):
        return self.__list.remove_front()


class Queue:
    def __init__(self):
        self.__list = SLinkedList()

    def size(self):
        return self.__list.size()

    def is_empty(self):
        return self.__list.is_empty()

    def enqueue(self, item):
        self.__list.add_back(item)

    def dequeue(self):
        return self.__list.remove_front()


s = SLinkedList()
for ch in "ABC":
    s.add_back(ch)
s.add_front("Z")
print(s, s.size())
s.insert(2, "X")
print(s)
print(s.remove_back(), s.remove_front(), s)
print(s.contains("X"), s.contains("Q"))
s.reverse()
print(s)
t = s.copy()
print(t == s, t is s)
other = SLinkedList()
other.add_back("P")
other.add_back("Q")
s.append_all(other)
print(s, other, other.size())
print(s.get(1), s.remove("B"), s)

st = Stack()
for n in [1, 2, 3]:
    st.push(n)
print(st.pop(), st.pop(), st.size())
q = Queue()
for n in [1, 2, 3]:
    q.enqueue(n)
print(q.dequeue(), q.dequeue(), q.size())
print(Stack().pop(), Queue().dequeue())
```

```text
[ Z, A, B, C ] 4
[ Z, A, X, B, C ]
C Z [ A, X, B ]
True False
[ B, X, A ]
True False
[ B, X, A, P, Q ] [  ] 0
X True [ X, A, P, Q ]
3 2 1
1 2 1
None None
```

### 0.4 DLinkedList 전체 코드

```python
class DLinkedList:
    # nested class representing the list node
    class Node:
        # list node constructor
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    # linked list constructor: creates an empty list
    def __init__(self):
        # dummmy list node
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy  # reference to itself
        self.__dummy.prev = self.__dummy  # reference to itself
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_front(self, data):
        # create new front node and link it into the list
        node = DLinkedList.Node(data, self.__dummy, self.__dummy.next)
        # updating the old front node's prev
        self.__dummy.next.prev = node
        # updating the dummy node's next
        self.__dummy.next = node
        # one more item on the list
        self.__size += 1

    def add_back(self, data):
        # create new back node and link it into the list
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        # updating the old back node's next
        self.__dummy.prev.next = node
        # updating the dummy node's prev
        self.__dummy.prev = node
        # one more item on the list
        self.__size += 1

    def remove_front(self):
        if self.__size == 0:
            # empty list
            return None
        # current front node (to be removed)
        front = self.__dummy.next
        # updating the new front node's prev
        front.next.prev = self.__dummy
        # updating the dummy node's next
        self.__dummy.next = front.next
        # one less item on the list
        self.__size -= 1
        # return the data item of the removed node
        return front.data

    def remove_back(self):
        if self.__size == 0:
            return None
        # current back node (to be removed)
        back = self.__dummy.prev
        # updating the new back node's next
        back.prev.next = self.__dummy
        # updating the dummy node's prev
        self.__dummy.prev = back.prev
        self.__size -= 1
        return back.data

    def contains(self, data):
        # start right after the dummy node
        node = self.__dummy.next
        # the whole list has been searched when the dummy is reached again
        while node is not self.__dummy:
            if node.data == data:
                return True
            node = node.next
        return False

    def get(self, index):
        if index < 0 or index >= self.__size:
            raise IndexError("index " + str(index) + " is out of range")
        node = self.__dummy.next
        for _ in range(index):
            node = node.next
        return node.data

    def remove(self, data):
        node = self.__dummy.next
        while node is not self.__dummy:
            if node.data == data:
                node.prev.next = node.next
                node.next.prev = node.prev
                self.__size -= 1
                return True
            node = node.next
        return False

    def append_all(self, other_list):
        if other_list is self:
            return
        while not other_list.is_empty():
            self.add_back(other_list.remove_front())

    # reverses the list in place: swap next and prev of every node, dummy too
    def reverse(self):
        node = self.__dummy
        while True:
            node.next, node.prev = node.prev, node.next
            # the old next is now stored in prev
            node = node.prev
            if node is self.__dummy:
                break

    def __str__(self):
        chars = []
        node = self.__dummy.next
        while node is not self.__dummy:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"

    def copy(self):
        dlink = DLinkedList()
        node = self.__dummy.next
        while node is not self.__dummy:
            dlink.add_back(node.data)
            node = node.next
        return dlink

    def __eq__(self, other):
        if not isinstance(other, DLinkedList):
            return False
        if self.__size != other.size():
            return False
        a = self.__dummy.next
        b = other.__dummy.next
        while a is not self.__dummy:
            if a.data != b.data:
                return False
            a = a.next
            b = b.next
        return True


d = DLinkedList()
print(d, d.size(), d.is_empty(), d.remove_front(), d.remove_back(), d.contains(1))
for ch in "BCD":
    d.add_back(ch)
d.add_front("A")
print(d, d.size())
print(d.remove_back(), d.remove_front(), d)
d.reverse()
print(d)
e = d.copy()
print(e == d, e is d)
e.add_back("Z")
print(e == d, d, e)
print(d.get(0), d.remove("C"), d, d.contains("B"))
d.append_all(e)
print(d, e)
```

```text
[  ] 0 True None None False
[ A, B, C, D ] 4
D A [ B, C ]
[ C, B ]
True False
False [ C, B ] [ C, B, Z ]
C True [ B ] True
[ B, C, B, Z ] [  ]
```

<a id="linked-list"></a>

## 1. 연결 리스트란 — 노드와 참조

### 1.1 노드(node)와 참조

**연결 리스트(linked list)** 는 노드가 한 줄로 이어진 자료구조다. 각 노드는 두 가지를 저장한다.

- `data`: 저장하려는 값
- `next`: 다음 노드를 가리키는 참조(reference). 마지막 노드의 `next`는 `None`이다.

첫 번째 노드를 **front**(또는 head), 마지막 노드를 **back**(또는 tail)이라 부른다. 리스트 객체는 front와 back 참조, 그리고 노드의 개수(`size`)를 들고 있다.

```text
SLinkedList
 front ──┐                                   ┌── back
 size = 3▼                                   ▼
        [ "A" | • ]──▶[ "B" | • ]──▶[ "C" | None ]
         Node          Node           Node
```

참조는 "객체가 있는 위치를 가리키는 이름표"다. `node.next = other`는 `other` 객체를 복사하는 것이 아니라, `node`의 `next` 이름표를 `other`에 붙이는 것이다. 포인터 문제는 모두 **이름표를 어느 순서로 옮기는가** 문제다.

### 1.2 파이썬 `list`와 무엇이 다른가

| | 파이썬 `list` (배열) | 연결 리스트 |
| --- | --- | --- |
| 중간 접근 `a[i]` | O(1) | O(n), 처음부터 따라가야 한다 |
| 앞에 넣기·빼기 | O(n), 나머지를 한 칸씩 민다 | O(1) |
| 크기 | 필요하면 통째로 다시 할당 | 노드를 하나씩 붙인다 |

연결 리스트의 장점은 **양 끝에서의 삽입·삭제가 상수 시간**이라는 점이다. 단점은 중간 접근이 느리다는 점이다.

### 1.3 중첩 클래스 `Node`와 밑줄 두 개

```text
class SLinkedList:
    class Node:                     # 리스트 안에 들어 있는 클래스
        def __init__(self, data, next):
            self.data = data
            self.next = next
```

`Node`는 `SLinkedList` 안에 선언되어 있으므로 클래스 밖에서도, 안에서도 **`SLinkedList.Node(...)`** 로 부른다. 그냥 `Node(...)`라고 쓰면 `NameError`가 난다. `Node`의 속성(`data`, `next`)은 밑줄이 없어서 `node.next`처럼 직접 읽고 쓴다.

리스트 자신의 속성 `__front`, `__back`, `__size`는 밑줄 두 개로 시작한다. 파이썬은 이런 이름을 내부에서 `_SLinkedList__front`처럼 바꿔 놓는다(name mangling). 그래서 클래스 밖에서 `lst.__front`는 `AttributeError`가 된다. 사용자는 `size()` 같은 메서드로만 접근해야 한다.

<a id="slist-basic"></a>

## 2. SLinkedList의 뼈대

```text
class SLinkedList:
    class Node:
        def __init__(self, data, next):
            self.data = data
            self.next = next

    def __init__(self):             # 빈 리스트
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0
```

빈 리스트의 상태는 `front = None`, `back = None`, `size = 0`이다. 이 세 값이 항상 서로 맞아야 한다. 이 세 값이 어긋나는 것이 거의 모든 버그의 원인이다.

**불변식(invariant)** 으로 기억하면 쉽다.

- `size == 0`이면 `front`와 `back`은 모두 `None`이다.
- `size >= 1`이면 `back.next`는 `None`이다.
- `size == 1`이면 `front is back`이다.

<a id="s-add-front"></a>

## 3. add_front — 앞에 넣기

### 3.1 순서

1. 새 노드를 만들고, `next`가 현재 front를 가리키게 한다.
2. `front`를 새 노드로 바꾼다.
3. 리스트가 비어 있었다면 `back`도 새 노드로 바꾼다.
4. `size`를 1 늘린다.

```text
add_front("D")

전:  front ─▶ [A|•]─▶[B|•]─▶[C|None]     back ─▶ C     size 3

1.   새 노드 [D|•]──▶ [A ...]            (next가 현재 front를 가리킨다)
2.   front ─▶ [D|•]─▶[A|•]─▶[B|•]─▶[C|None]
3.   (비어 있지 않으므로 back은 그대로)
후:  size 4
```

### 3.2 코드와 특수 경우

```text
def add_front(self, data):
    node = SLinkedList.Node(data, self.__front)   # 1
    self.__front = node                           # 2
    if self.__size == 0:
        self.__back = node                        # 3
    self.__size += 1                              # 4
```

```text
빈 리스트에 add_front("D")

전:  front = None, back = None, size 0
후:  front ─▶ [D|None] ◀─ back, size 1       (front is back)
```

새 노드의 `next`에 `self.__front`를 그대로 넘기므로, 빈 리스트일 때는 `next`가 자동으로 `None`이 된다. 특수 경우는 `back`을 채우는 것 하나뿐이다. 복잡도는 O(1)이다.

<a id="s-add-back"></a>

## 4. add_back — 뒤에 넣기

### 4.1 순서

1. 새 노드를 `next=None`으로 만든다.
2. 비어 있으면 `front`를 새 노드로 바꾼다. 비어 있지 않으면 현재 back의 `next`를 새 노드로 바꾼다.
3. `back`을 새 노드로 바꾼다.
4. `size`를 1 늘린다.

```text
add_back("D")

전:  front ─▶ [A|•]─▶[B|•]─▶[C|None]     back ─▶ C

1.   새 노드 [D|None]
2.   C.next ─▶ D           (back.next = node)
3.   back ─▶ D
후:  front ─▶ [A|•]─▶[B|•]─▶[C|•]─▶[D|None]     back ─▶ D
```

```text
def add_back(self, data):
    node = SLinkedList.Node(data, None)
    if self.__size == 0:
        self.__front = node
    else:
        self.__back.next = node
    self.__back = node
    self.__size += 1
```

빈 리스트에서 `self.__back.next = node`를 실행하면 `None.next`가 되어 `AttributeError`가 난다. 그래서 `size == 0` 검사가 필요하다. 복잡도는 O(1)이다. `back`을 저장해 두었기 때문에 끝까지 걸어갈 필요가 없다.

<a id="s-remove-front"></a>

## 5. remove_front — 앞에서 빼기

### 5.1 순서

1. 비어 있으면 `None`을 돌려준다.
2. front 노드의 `data`를 지역 변수에 저장한다. (노드를 떼어 내기 전에 먼저 저장한다.)
3. `front`를 두 번째 노드로 바꾼다.
4. `size`를 1 줄인다.
5. 비게 되었다면 `back`을 `None`으로 바꾼다.
6. 저장해 둔 데이터를 돌려준다.

```text
remove_front()

전:  front ─▶ [A|•]─▶[B|•]─▶[C|None]     back ─▶ C     size 3
후:  front ─▶ [B|•]─▶[C|None]            back ─▶ C     size 2     반환: "A"

노드가 하나일 때:
전:  front ─▶ [A|None] ◀─ back, size 1
후:  front = None, back = None, size 0     (back을 지우는 것을 잊기 쉽다)
```

```text
def remove_front(self):
    if self.__size == 0:
        return None
    data = self.__front.data
    self.__front = self.__front.next
    self.__size -= 1
    if self.__size == 0:
        self.__back = None
    return data
```

복잡도는 O(1)이다. 제거된 노드는 아무도 가리키지 않으므로 파이썬이 알아서 메모리에서 치운다.

<a id="s-contains"></a>

## 6. contains — 찾기와 순회 패턴

단일 리스트를 처음부터 끝까지 훑는 기본 패턴이다. 이 형태는 `__str__`, `copy`, `get`, `remove` 등 거의 모든 연산의 뼈대가 된다.

```text
node = self.__front              # 처음 노드에서 시작
while node is not None:          # 끝(None)이 아닌 동안
    ... node.data 사용 ...
    node = node.next             # 다음 노드로 이동
```

```text
def contains(self, data):
    node = self.__front
    while node is not None:
        if node.data == data:
            return True
        node = node.next
    return False
```

```text
contains("C")      front ─▶ [A]─▶[B]─▶[C]─▶None
                    node:     A     B     C   → True
contains("Q")      node:     A     B     C   None → False
빈 리스트           node = None 이므로 while을 한 번도 돌지 않고 False
```

- `node = node.next`를 빼먹으면 무한 루프가 된다.
- 최악의 경우(찾는 값이 없을 때) 모든 노드를 보므로 O(n)이다. 노드가 100배 많아지면 시간도 대략 100배 걸린다.

<a id="s-remove-back"></a>

## 7. remove_back — 뒤에서 빼기 (H8.1)

### 7.1 왜 O(n)인가

`back`을 알고 있어도 **뒤에서 두 번째 노드**를 알 수 없다. 단일 리스트는 앞으로만 화살표가 있기 때문이다. 새 `back`이 될 그 노드를 찾으려면 front에서부터 걸어가야 한다.

```text
remove_back()

전:  front ─▶ [A|•]─▶[B|•]─▶[C|None]     back ─▶ C

1.   node가 front에서 출발해 node.next가 back이 될 때까지 이동
     node: A ─▶ B   (B.next is back → 멈춤)
2.   data = C.data 저장 ("C")
3.   B.next = None
4.   back ─▶ B,  size 3 → 2
후:  front ─▶ [A|•]─▶[B|None]            back ─▶ B
```

### 7.2 코드와 특수 경우

```text
def remove_back(self):
    if self.__size == 0:
        return None
    data = self.__back.data
    if self.__size == 1:                  # 노드 하나: 비게 된다
        self.__front = None
        self.__back = None
    else:
        node = self.__front
        while node.next is not self.__back:
            node = node.next
        node.next = None
        self.__back = node
    self.__size -= 1
    return data
```

- 노드가 하나이면 "뒤에서 두 번째"가 없다. 이때는 `front`와 `back`을 모두 `None`으로 되돌린다. (숙제 문구: "If the list just became empty, also update the front attribute.")
- 비교는 `!=` 대신 `is not`을 쓰는 것이 안전하다. 같은 노드인지(identity)를 묻기 때문이다.
- **H8.1의 답:** 시간 복잡도는 **O(n)** 이다. 이중 리스트는 `dummy.prev.prev`로 바로 접근하므로 O(1)이다.

<a id="s-insert"></a>

## 8. 중간 삽입과 리스트 이어 붙이기

### 8.1 insert(index, data) (H8.2)

허용 범위는 `{0, 1, ..., size}`다. `size`도 허용된다. 맨 뒤에 붙이는 것과 같기 때문이다. 범위 밖이면 `IndexError`를 일으킨다.

```text
insert(2, "X")       front ─▶ [A]─▶[B]─▶[C]─▶None

1. index-1 = 1 번째 노드 B까지 이동
2. 새 노드 X: X.next = B.next (C)       ← 먼저 새 노드를 연결
3. B.next = X                          ← 그다음 앞 노드를 연결
후:  [A]─▶[B]─▶[X]─▶[C]─▶None          size 4
```

```text
node.next = SLinkedList.Node(data, node.next)     # 오른쪽 식이 먼저 계산된다
```

위 한 줄에서 오른쪽 `node.next`는 **바뀌기 전**의 값(C)을 읽는다. 순서를 바꿔 `node.next = new` 다음에 `new.next = node.next`로 쓰면 자기 자신을 가리키게 된다.

인덱스 `0`은 `add_front`, 인덱스 `size`는 `add_back`에 맡기면 `front`와 `back` 갱신이 저절로 처리된다. 중간 삽입은 `index-1`번째까지 걷기 때문에 O(n)이다.

### 8.2 append_all(other_list) (H8.3)

`other_list`의 항목을 순서대로 이쪽 뒤에 붙이고, `other_list`는 비운다. 숙제의 힌트는 `remove_front()`와 `add_back()`을 반복하는 것이다.

```text
def append_all(self, other_list):
    while not other_list.is_empty():
        self.add_back(other_list.remove_front())
```

`other_list`에 n개가 있으면 루프가 n번 돌고 매번 O(1)이므로 **O(n)** 이다. `other_list.size()`에만 비례하고 `self`의 길이와는 무관하다. 자기 자신을 넘기면(`a.append_all(a)`) 끝나지 않으므로 `if other_list is self: return` 한 줄로 막아 둘 수 있다.

<a id="s-extras"></a>

### 8.3 보조 연산 — `__str__`, `copy`, `__eq__`, `reverse`, `remove`, `get`

모두 6절의 순회 패턴을 쓴다. 전체 코드는 0.3절에 있다.

| 연산 | 핵심 |
| --- | --- |
| `__str__` | 값을 `str()`로 바꿔 리스트에 모은 뒤 `", ".join(...)`. 문자열을 **return**한다 (print가 아니다) |
| `copy` | 새 `SLinkedList`를 만들고 `add_back(node.data)`를 반복. 노드는 새로 만들고 데이터 객체는 공유한다(얕은 복사) |
| `__eq__` | 크기가 다르면 `False`. 두 리스트를 나란히 걸으며 `data`를 비교 |
| `reverse` | `prev`, `node`, `following` 세 이름표로 `next`를 뒤집는다. `back`은 옛 front가 된다 |
| `remove(data)` | `prev`를 함께 들고 걷다가 찾으면 `prev.next = node.next`. 첫 노드이면 `front`, 마지막 노드이면 `back`을 바꾼다 |
| `get(index)` | `index`번 `node.next`로 이동. 범위 밖이면 `IndexError` |

`reverse`의 한 단계를 그림으로 보면 다음과 같다.

```text
prev=None   node=A      A ─▶ B ─▶ C ─▶ None

1) following = node.next (B)
2) node.next = prev      A ─▶ None
3) prev = node (A);  node = following (B)
   반복:                 A ◀─ B ◀─ C     C가 새 front, A가 새 back
```

`__eq__`를 정의하면 `a == b`가 "같은 객체인가"가 아니라 "내용이 같은가"를 묻게 된다. `__eq__`가 없으면 `==`는 객체 동일성만 비교하므로, 내용이 같아도 `False`다. 퀴즈 4의 마지막 줄이 그 경우다.

<a id="dlist"></a>

## 9. DLinkedList의 구조 — 원형 dummy 노드

### 9.1 이중 연결과 dummy 노드

**이중 연결 리스트(doubly-linked list)** 의 노드는 `next`와 `prev` 두 참조를 가진다. 여기에 데이터가 없는 **dummy 노드(dummy node, 더미 노드)** 하나를 두어 원을 만든다. dummy의 `next`가 front, dummy의 `prev`가 back이다.

```text
          ┌──────────────────────────────────────────────┐
          ▼                                              │
      [ dummy ]──next──▶[ A ]──▶[ B ]──▶[ C ]──next──▶ (dummy)
          ▲  ◀──prev──     ◀──     ◀──     ◀──prev──     │
          └──────────────────────────────────────────────┘

dummy.next = A  (front)        dummy.prev = C  (back)
A.prev = dummy                 C.next = dummy
```

이 구조 덕분에 **어떤 `next`, `prev`도 `None`이 아니다.** 앞 노드가 없을 때도, 뒤 노드가 없을 때도 가리키는 대상은 dummy다. 그래서 "비어 있을 때", "노드가 하나일 때"를 따로 처리하지 않아도 된다.

### 9.2 빈 리스트와 생성자

```text
def __init__(self):
    self.__dummy = DLinkedList.Node(None, None, None)
    self.__dummy.next = self.__dummy      # 자기 자신을 가리킨다
    self.__dummy.prev = self.__dummy
    self.__size = 0
```

```text
빈 리스트:   ┌──────┐
             ▼      │
          [ dummy ]─┘      dummy.next is dummy,  dummy.prev is dummy
```

`Node`가 먼저 `None, None, None`으로 만들어지는 이유는 자기 자신의 참조를 만드는 시점에 아직 객체가 없기 때문이다. 만든 다음에 두 줄로 자기 자신을 연결한다.

### 9.3 주의: 인자 순서

이중 리스트의 `Node`는 `Node(data, prev, next)` 순서다. 단일 리스트의 `Node(data, next)`와 헷갈려서 `prev`와 `next`를 바꿔 넣는 실수가 잦다. `DLinkedList.Node(...)`처럼 클래스 이름을 붙여 부르는 것도 같다.

<a id="d-add"></a>

## 10. 이중 리스트에서 넣기 — add_front, add_back

### 10.1 add_front

```text
add_front("D")        dummy ⇄ A ⇄ B (원형)

1. 새 노드 D = Node("D", prev=dummy, next=dummy.next(A))   ← 새 노드를 먼저 채운다
2. A.prev = D            (old front의 prev)   = dummy.next.prev = node
3. dummy.next = D        (dummy의 next)
후:  dummy ⇄ D ⇄ A ⇄ B
```

```text
def add_front(self, data):
    node = DLinkedList.Node(data, self.__dummy, self.__dummy.next)
    self.__dummy.next.prev = node       # 2번과 3번의 순서가 중요하다
    self.__dummy.next = node
    self.__size += 1
```

2번과 3번의 순서를 바꾸면 `self.__dummy.next`가 이미 새 노드가 되어 있어서 `.prev`가 새 노드 자신을 바꾸게 된다. **이웃을 가리키는 표현을 쓰는 줄이 먼저, `dummy.next`를 바꾸는 줄이 나중이다.**

빈 리스트에서도 같다. `dummy.next`는 dummy 자신이므로 `dummy.prev`도 새 노드가 되고, `dummy ⇄ D`가 원을 이룬다.

### 10.2 add_back (H8.4, Quiz 4)

앞 경우를 거울에 비춘 것이다. `next`와 `prev`, front와 back만 바뀐다.

```text
add_back("D")         dummy ⇄ A ⇄ B (원형), B가 back

1. 새 노드 D = Node("D", prev=dummy.prev(B), next=dummy)
2. B.next = D            = self.__dummy.prev.next = node
3. dummy.prev = D
후:  dummy ⇄ A ⇄ B ⇄ D
```

```text
def add_back(self, data):
    node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
    self.__dummy.prev.next = node
    self.__dummy.prev = node
    self.__size += 1
```

단일 리스트와 달리 `if size == 0` 분기가 없다. 둘 다 O(1)이다.

<a id="d-remove"></a>

## 11. 이중 리스트에서 빼기 — remove_front, remove_back

### 11.1 remove_front

```text
remove_front()        dummy ⇄ A ⇄ B ⇄ C

1. front = dummy.next (A)            ← 지울 노드를 이름표로 잡아 둔다
2. B.prev = dummy     (front.next.prev = dummy)
3. dummy.next = B     (dummy.next = front.next)
4. size 감소
5. return front.data ("A")
후:  dummy ⇄ B ⇄ C
```

```text
def remove_front(self):
    if self.__size == 0:
        return None
    front = self.__dummy.next
    front.next.prev = self.__dummy
    self.__dummy.next = front.next
    self.__size -= 1
    return front.data
```

노드가 하나인 경우: `front.next`는 dummy이므로 `dummy.prev = dummy`, `dummy.next = dummy`가 되어 빈 원형으로 돌아온다. 맨 처음의 `size == 0` 검사를 빼면 빈 리스트에서 dummy 자신을 "지우게" 되므로 이 검사는 필요하다.

### 11.2 remove_back (H8.4)

```text
remove_back()         dummy ⇄ A ⇄ B ⇄ C

1. back = dummy.prev (C)
2. B.next = dummy     (back.prev.next = dummy)
3. dummy.prev = B     (dummy.prev = back.prev)
4. size 감소
5. return back.data ("C")
후:  dummy ⇄ A ⇄ B
```

```text
def remove_back(self):
    if self.__size == 0:
        return None
    back = self.__dummy.prev
    back.prev.next = self.__dummy
    self.__dummy.prev = back.prev
    self.__size -= 1
    return back.data
```

뒤에서 두 번째 노드가 `back.prev`로 바로 보이므로 O(1)이다. 단일 리스트의 O(n) 문제를 풀기 위해 이중 리스트를 쓴다.

<a id="d-search"></a>

## 12. 이중 리스트의 순회 연산 — contains, `__str__`, copy, `__eq__`

### 12.1 순회 패턴

단일 리스트에서는 `None`을 만나면 멈췄다. 이중 리스트에는 `None`이 없으므로 **dummy를 다시 만나면 멈춘다.**

```text
node = self.__dummy.next                # front에서 시작 (dummy 다음)
while node is not self.__dummy:         # 한 바퀴 돌아 dummy로 돌아오면 끝
    ... node.data 사용 ...
    node = node.next
```

`while node != None`으로 쓰면 영원히 돈다. 반대 방향이 필요하면 `dummy.prev`에서 시작해 `node.prev`로 간다. 어느 쪽으로 돌아도 결과는 같다.

### 12.2 contains (H8.5)

```text
def contains(self, data):
    node = self.__dummy.next
    while node is not self.__dummy:
        if node.data == data:
            return True
        node = node.next
    return False
```

빈 리스트이면 `dummy.next`가 dummy이므로 한 번도 돌지 않고 `False`다. 최악의 경우 O(n)이다.

### 12.3 `__str__`, `copy`, `__eq__` (Quiz 4)

세 연산 모두 12.1의 패턴이다.

- `__str__`: 문자열 목록을 만들어 `"[ " + ", ".join(chars) + " ]"`. 출력 형식은 `[ A, B, C ]`이고, 빈 리스트는 `[  ]`(공백 두 칸)이다.
- `copy`: 새 `DLinkedList()`를 만들고 `add_back(node.data)`를 반복한다. 새 노드로 이루어진 독립된 리스트가 된다.
- `__eq__`: 크기를 비교하고, 두 리스트를 나란히 걸으며 `data`를 비교한다. 정의하지 않으면 `a == b`는 `False`다.

<a id="stack"></a>

## 13. Stack — 마지막에 넣은 것이 먼저 나온다

**스택(stack)** 은 LIFO(Last In First Out, 후입선출) 구조다. 접시를 쌓고, 맨 위부터 꺼내는 모습이다. 인터페이스는 `size()`, `is_empty()`, `push(item)`, `pop()`이고, 비어 있을 때 `pop()`은 `None`을 돌려준다.

연결 리스트가 이미 필요한 연산을 갖고 있으므로 `Stack`은 리스트 하나를 속성으로 들고 **일을 넘기기(delegate)만** 한다.

```text
class Stack:
    def __init__(self):
        self.__list = SLinkedList()      # 안에 리스트를 품는다 (DLinkedList도 가능)
    def size(self):      return self.__list.size()
    def is_empty(self):  return self.__list.is_empty()
    def push(self, item): self.__list.add_front(item)
    def pop(self):        return self.__list.remove_front()
```

```text
push(1) push(2) push(3)            pop() → 3, pop() → 2

 front ─▶ [3]─▶[2]─▶[1]            front ─▶ [1]
 (맨 위)
```

`push`와 `pop`이 **같은 쪽(front)** 을 쓰는 것이 핵심이다. 앞에서 넣고 앞에서 빼므로 마지막에 넣은 것이 먼저 나온다. 앞 쪽 연산은 모두 O(1)이다.

<a id="queue"></a>

## 14. Queue — 먼저 넣은 것이 먼저 나온다

**큐(queue)** 는 FIFO(First In First Out, 선입선출) 구조다. 줄 서 있는 사람들처럼 먼저 온 사람이 먼저 나간다. 인터페이스는 `size()`, `is_empty()`, `enqueue(item)`, `dequeue()`이다. 비어 있으면 `dequeue()`는 `None`이다.

```text
class Queue:
    def __init__(self):
        self.__list = SLinkedList()
    def enqueue(self, item): self.__list.add_back(item)
    def dequeue(self):       return self.__list.remove_front()
```

```text
enqueue(1) enqueue(2) enqueue(3)       dequeue() → 1

 front ─▶ [1]─▶[2]─▶[3] ◀─ back        front ─▶ [2]─▶[3]
```

`enqueue`는 뒤(`add_back`)로, `dequeue`는 앞(`remove_front`)에서 한다. 단일 리스트의 `remove_back`은 O(n)이므로 큐는 "뒤에 넣고 앞에서 빼는" 방향으로 만든다. Stack과 Queue의 차이는 `push`가 `add_front`, `enqueue`가 `add_back`이라는 한 줄뿐이다.

<a id="problems"></a>

## 15. 예시 문제와 답 코드

문제는 교수님의 숙제처럼 영어 지문과 한 줄 힌트로 쓴다. 각 답은 그대로 실행되는 프로그램이고, 아래 `text` 블록이 실제 출력이다. 시험 문제처럼 골격(skeleton)이 주어진 경우에는 필요한 메서드만 남긴 클래스를 쓴다.

### 15.1 H8.1 — SLinkedList의 remove_back

> **Problem.** Implement and test `remove_back()` for the singly-linked list class `SLinkedList`. It removes the node at the back of the list and returns its data item. If the list is empty, return `None`. What is the time complexity?
>
> 힌트: 뒤에서 두 번째 노드까지 걸어간다. 노드가 하나였다면 front도 `None`으로.

```python
class SLinkedList:
    class Node:
        def __init__(self, data, next):
            self.data = data
            self.next = next

    def __init__(self):
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_back(self, data):
        node = SLinkedList.Node(data, None)
        if self.__size == 0:
            self.__front = node
        else:
            self.__back.next = node
        self.__back = node
        self.__size += 1

    def remove_back(self):
        if self.__size == 0:
            return None
        data = self.__back.data
        if self.__size == 1:
            self.__front = None
            self.__back = None
        else:
            node = self.__front
            while node.next is not self.__back:
                node = node.next
            node.next = None
            self.__back = node
        self.__size -= 1
        return data

    def __str__(self):
        chars = []
        node = self.__front
        while node is not None:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"


lst = SLinkedList()
print(lst.remove_back())
for ch in "ABC":
    lst.add_back(ch)
print(lst, lst.size())
print(lst.remove_back(), lst, lst.size())
print(lst.remove_back(), lst.remove_back(), lst, lst.size())
print(lst.remove_back(), lst.is_empty())
# the list must still work after becoming empty
lst.add_back("X")
lst.add_back("Y")
print(lst, lst.size())
```

```text
None
[ A, B, C ] 3
C [ A, B ] 2
B A [  ] 0
None True
[ X, Y ] 2
```

**시간 복잡도:** O(n). 뒤에서 두 번째 노드까지 걸어가야 한다. `size == 1` 분기를 빼면 `while` 루프가 `front.next`(`None`)를 `back`과 비교하며 `None.next`에서 `AttributeError`가 난다. 마지막 두 줄 테스트처럼, 비운 뒤 다시 `add_back`이 되는지 확인하면 `front`, `back` 초기화가 맞는지 알 수 있다.

### 15.2 H8.2 — insert(index, data)

> **Problem.** Implement and test `insert(index, data)` for `SLinkedList`. It inserts a node holding `data` at position `index`, counting from the front. If `index` is not in {0, 1, ..., size}, raise an `IndexError` with a message saying the index is out of range. What is the time complexity?
>
> 힌트: `index-1`번째 노드 뒤에 끼운다. 0과 size는 add_front, add_back에 맡긴다.

```python
class SLinkedList:
    class Node:
        def __init__(self, data, next):
            self.data = data
            self.next = next

    def __init__(self):
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def add_front(self, data):
        node = SLinkedList.Node(data, self.__front)
        self.__front = node
        if self.__size == 0:
            self.__back = node
        self.__size += 1

    def add_back(self, data):
        node = SLinkedList.Node(data, None)
        if self.__size == 0:
            self.__front = node
        else:
            self.__back.next = node
        self.__back = node
        self.__size += 1

    def insert(self, index, data):
        if index < 0 or index > self.__size:
            raise IndexError("index " + str(index) + " is out of range")
        if index == 0:
            self.add_front(data)
        elif index == self.__size:
            self.add_back(data)
        else:
            # node at position index-1
            node = self.__front
            for _ in range(index - 1):
                node = node.next
            node.next = SLinkedList.Node(data, node.next)
            self.__size += 1

    def __str__(self):
        chars = []
        node = self.__front
        while node is not None:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"


lst = SLinkedList()
lst.insert(0, "B")        # empty list, index 0 == size
print(lst, lst.size())
lst.insert(0, "A")        # front
lst.insert(2, "D")        # back (index == size)
lst.insert(2, "C")        # middle
print(lst, lst.size())
lst.add_back("E")         # back must still be correct
print(lst, lst.size())
for bad in (-1, 6, 100):
    try:
        lst.insert(bad, "Z")
    except IndexError as e:
        print("IndexError:", e)
print(lst, lst.size())
```

```text
[ B ] 1
[ A, B, C, D ] 4
[ A, B, C, D, E ] 5
IndexError: index -1 is out of range
IndexError: index 6 is out of range
IndexError: index 100 is out of range
[ A, B, C, D, E ] 5
```

**시간 복잡도:** O(n). `index-1`번째 노드까지 걸어가야 하므로 중간 위치일수록 오래 걸린다. 인덱스 0과 size는 `add_front`, `add_back`으로 처리되어 O(1)이다. 범위 검사는 `index > size`(size 포함 허용)이고 `index >= size`가 아니다.

### 15.3 H8.3 — append_all

> **Problem.** Implement and test `append_all(other_list)` for `SLinkedList`. It adds all items of `other_list` to the end of this list in the same order. The appended items must be removed from `other_list`. What is the time complexity if `other_list` contains n items?
>
> 힌트: `other_list.remove_front()`를 반복하고, 받은 값을 `self.add_back()`에 넣는다.

```python
class SLinkedList:
    class Node:
        def __init__(self, data, next):
            self.data = data
            self.next = next

    def __init__(self):
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_back(self, data):
        node = SLinkedList.Node(data, None)
        if self.__size == 0:
            self.__front = node
        else:
            self.__back.next = node
        self.__back = node
        self.__size += 1

    def remove_front(self):
        if self.__size == 0:
            return None
        data = self.__front.data
        self.__front = self.__front.next
        self.__size -= 1
        if self.__size == 0:
            self.__back = None
        return data

    def append_all(self, other_list):
        if other_list is self:
            return
        while not other_list.is_empty():
            self.add_back(other_list.remove_front())

    def __str__(self):
        chars = []
        node = self.__front
        while node is not None:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"


a = SLinkedList()
b = SLinkedList()
for ch in "AB":
    a.add_back(ch)
for ch in "CDE":
    b.add_back(ch)
a.append_all(b)
print(a, a.size())
print(b, b.size())
a.add_back("F")                 # back of a must point to the last moved node
print(a, a.size())

empty = SLinkedList()
a.append_all(empty)             # nothing to move
print(a, a.size())
empty.append_all(a)             # into an empty list
print(empty, empty.size(), a, a.size())
```

```text
[ A, B, C, D, E ] 5
[  ] 0
[ A, B, C, D, E, F ] 6
[ A, B, C, D, E, F ] 6
[ A, B, C, D, E, F ] 6 [  ] 0
```

**시간 복잡도:** O(n). `other_list`의 노드 n개를 하나씩 옮기고, 한 번의 이동이 O(1)이다. 이 풀이는 노드를 새로 만든다. 비운 `other_list`를 다시 쓸 수 있으려면 `remove_front`의 `back = None` 처리가 꼭 필요하다.

### 15.4 H8.4 — DLinkedList의 add_back, remove_back

> **Problem.** Implement and test `add_back(data)` and `remove_back()` for the doubly-linked list class `DLinkedList`. They are similar to the front case but operate in the opposite direction. `remove_back()` returns the removed data item, or `None` if the list is empty.
>
> 힌트: 뒤 노드는 `self.__dummy.prev`. 새 노드를 먼저 채우고, 이웃의 참조를 바꾼 뒤, dummy를 바꾼다.

```python
class DLinkedList:
    class Node:
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    def __init__(self):
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy
        self.__dummy.prev = self.__dummy
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_front(self, data):
        node = DLinkedList.Node(data, self.__dummy, self.__dummy.next)
        self.__dummy.next.prev = node
        self.__dummy.next = node
        self.__size += 1

    def add_back(self, data):
        # create new back node and link it into the list
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        # updating the old back node's next
        self.__dummy.prev.next = node
        # updating the dummy node's prev
        self.__dummy.prev = node
        self.__size += 1

    def remove_back(self):
        if self.__size == 0:
            return None
        # current back node (to be removed)
        back = self.__dummy.prev
        # the new back node's next refers to the dummy
        back.prev.next = self.__dummy
        # the dummy's prev refers to the new back node
        self.__dummy.prev = back.prev
        self.__size -= 1
        return back.data

    def __str__(self):
        chars = []
        node = self.__dummy.next
        while node is not self.__dummy:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"


d = DLinkedList()
print(d.remove_back(), d, d.size())
for ch in "ABC":
    d.add_back(ch)
print(d, d.size())
d.add_front("Z")
print(d, d.size())
print(d.remove_back(), d, d.size())
print(d.remove_back(), d.remove_back(), d, d.size())
print(d.remove_back(), d.remove_back(), d, d.size())   # last node, then empty
d.add_back("X")
print(d, d.size())
```

```text
None [  ] 0
[ A, B, C ] 3
[ Z, A, B, C ] 4
C [ Z, A, B ] 3
B A [ Z ] 1
Z None [  ] 0
[ X ] 1
```

**확인:** `d.remove_back()`을 연속으로 불러 비우고 다시 `add_back`이 되면 원형 연결이 깨지지 않은 것이다. 시간 복잡도는 두 연산 모두 O(1)이다.

### 15.5 H8.5 — DLinkedList의 contains

> **Problem.** Implement and test `contains(data)` for `DLinkedList`. It returns `True` if the list contains the data item, `False` otherwise (including the empty list). Start from the dummy node, traverse the nodes forward or backward, and stop when the dummy node is reached again.
>
> 힌트: `None` 검사가 아니라 `node is not self.__dummy`로 멈춘다.

```python
class DLinkedList:
    class Node:
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    def __init__(self):
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy
        self.__dummy.prev = self.__dummy
        self.__size = 0

    def add_back(self, data):
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        self.__dummy.prev.next = node
        self.__dummy.prev = node
        self.__size += 1

    # forward traversal
    def contains(self, data):
        node = self.__dummy.next
        while node is not self.__dummy:
            if node.data == data:
                return True
            node = node.next
        return False

    # backward traversal (same result)
    def contains_backward(self, data):
        node = self.__dummy.prev
        while node is not self.__dummy:
            if node.data == data:
                return True
            node = node.prev
        return False


d = DLinkedList()
print(d.contains(1), d.contains_backward(1))      # empty list
for n in [10, 20, 30]:
    d.add_back(n)
print(d.contains(10), d.contains(30), d.contains(25))
print(d.contains_backward(10), d.contains_backward(30), d.contains_backward(25))
d.add_back(None)
print(d.contains(None), d.contains(0))
```

```text
False False
True True False
True True False
True False
```

**시간 복잡도:** O(n). 마지막 줄에서 보듯, 데이터로 `None`을 저장해도 dummy의 `None`과 구분된다. 루프가 노드의 `data`가 아니라 노드 객체(`node is not self.__dummy`)로 끝나기 때문이다.

### 15.6 Quiz 4 — add_back, `__str__`, copy (그리고 `a == b`)

> **Problem (Quiz 4).** The skeleton of `DLinkedList` (circular, dummy node) is given. Implement `add_back(data)`, `__str__()` (returns a string like `[ A, B, C, D ]`), and `copy()` (returns a shallow copy of the list). Then run the test code below and explain the last line.
>
> ```text
> a = DLinkedList()
> a.add_back("A"); a.add_back("B"); a.add_back("C"); a.add_back("D")
> b = a.copy()
> print(a)
> print(b)
> print(a == b)
> ```
>
> 힌트: `copy`는 새 리스트를 만들어 `add_back`으로 하나씩 옮긴다. 마지막 줄의 결과는 `__eq__`가 있는지에 달려 있다.

```python
class DLinkedList:
    # nested class representing the list node
    class Node:
        # list node constructor
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    # linked list constructor: creates an empty list
    def __init__(self):
        # dummmy list node
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy  # reference to itself
        self.__dummy.prev = self.__dummy  # reference to itself
        self.__size = 0

    # returns the number of items on the list
    def size(self):
        return self.__size

    # returns True is the list is empty and False otherwise
    def is_empty(self):
        return self.__size == 0

    # adds the provided data item at the back (tail) of the list
    def add_back(self, data):
        # create new back node and link it into the list
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        # updating the old back node's next
        self.__dummy.prev.next = node
        # updating the dummy node's prev
        self.__dummy.prev = node
        # one more item on the list
        self.__size += 1

    # returns a string representation of the linked list object
    def __str__(self):
        chars = []
        node = self.__dummy.next
        while node is not self.__dummy:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"

    # returns a reference to a (shallow) copy of the linked list
    def copy(self):
        dlink = DLinkedList()
        node = self.__dummy.next
        while node is not self.__dummy:
            dlink.add_back(node.data)
            node = node.next
        return dlink


a = DLinkedList()
a.add_back("A")
a.add_back("B")
a.add_back("C")
a.add_back("D")
b = a.copy()
print(a)
print(b)
print(a == b)
```

```text
[ A, B, C, D ]
[ A, B, C, D ]
False
```

마지막 줄이 `False`인 이유는 `DLinkedList`에 `__eq__`가 없기 때문이다. `==`는 기본적으로 "같은 객체인가"를 묻는다. `b`는 새 노드로 만든 별개의 객체이므로 내용이 같아도 `False`다. 이것이 `copy`가 제대로 동작했다는 증거이기도 하다. 내용 비교를 원하면 `__eq__`를 추가한다.

```python
class DLinkedList:
    class Node:
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    def __init__(self):
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy
        self.__dummy.prev = self.__dummy
        self.__size = 0

    def size(self):
        return self.__size

    def add_back(self, data):
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        self.__dummy.prev.next = node
        self.__dummy.prev = node
        self.__size += 1

    def __str__(self):
        chars = []
        node = self.__dummy.next
        while node is not self.__dummy:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"

    def copy(self):
        dlink = DLinkedList()
        node = self.__dummy.next
        while node is not self.__dummy:
            dlink.add_back(node.data)
            node = node.next
        return dlink

    # content comparison: same size and same data in the same order
    def __eq__(self, other):
        if not isinstance(other, DLinkedList):
            return False
        if self.__size != other.size():
            return False
        x = self.__dummy.next
        y = other.__dummy.next
        while x is not self.__dummy:
            if x.data != y.data:
                return False
            x = x.next
            y = y.next
        return True


a = DLinkedList()
for ch in "ABCD":
    a.add_back(ch)
b = a.copy()
print(a, b, a == b, a is b)
b.add_back("E")            # b is independent of a
print(a, b, a == b)
print(DLinkedList() == DLinkedList())
```

```text
[ A, B, C, D ] [ A, B, C, D ] True False
[ A, B, C, D ] [ A, B, C, D, E ] False
True
```

### 15.7 응용 A — SLinkedList의 reverse, remove(data), get(index)

> **Problem.** The class `SLinkedList` below has `add_back`, `remove_front` and `__str__`. Complete the following methods.
> (a) `get(index)`: return the data item at position `index` (0 is the front); raise `IndexError` if `index` is not in {0, ..., size-1}.
> (b) `remove(data)`: remove the first node holding `data` and return `True`; return `False` if there is none. Keep `front`, `back` and `size` consistent.
> (c) `reverse()`: reverse the list in place, without creating new nodes.
>
> 힌트: (b)는 `prev`를 함께 들고 걷는다. 첫 노드와 마지막 노드를 지우는 경우를 따로 본다. (c)는 `next`를 하나씩 뒤집는다.

```python
class SLinkedList:
    class Node:
        def __init__(self, data, next):
            self.data = data
            self.next = next

    def __init__(self):
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def add_back(self, data):
        node = SLinkedList.Node(data, None)
        if self.__size == 0:
            self.__front = node
        else:
            self.__back.next = node
        self.__back = node
        self.__size += 1

    def remove_front(self):
        if self.__size == 0:
            return None
        data = self.__front.data
        self.__front = self.__front.next
        self.__size -= 1
        if self.__size == 0:
            self.__back = None
        return data

    def __str__(self):
        chars = []
        node = self.__front
        while node is not None:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"

    # (a)
    def get(self, index):
        if index < 0 or index >= self.__size:
            raise IndexError("index " + str(index) + " is out of range")
        node = self.__front
        for _ in range(index):
            node = node.next
        return node.data

    # (b)
    def remove(self, data):
        prev = None
        node = self.__front
        while node is not None:
            if node.data == data:
                if prev is None:
                    # removing the front node
                    self.__front = node.next
                else:
                    prev.next = node.next
                if node is self.__back:
                    # removing the back node
                    self.__back = prev
                self.__size -= 1
                return True
            prev = node
            node = node.next
        return False

    # (c)
    def reverse(self):
        prev = None
        node = self.__front
        self.__back = node          # the old front becomes the back
        while node is not None:
            following = node.next
            node.next = prev        # turn the arrow around
            prev = node
            node = following
        self.__front = prev         # the old back becomes the front


lst = SLinkedList()
for ch in "ABCDE":
    lst.add_back(ch)
print(lst.get(0), lst.get(4), lst.get(2))
try:
    lst.get(5)
except IndexError as e:
    print("IndexError:", e)

print(lst.remove("C"), lst, lst.size())      # middle
print(lst.remove("A"), lst, lst.size())      # front
print(lst.remove("E"), lst, lst.size())      # back
print(lst.remove("Q"), lst, lst.size())      # not found
lst.add_back("F")                            # back must be correct after removing E
print(lst)

lst.reverse()
print(lst, lst.get(0))
lst.add_back("G")                            # back must be the old front
print(lst)

one = SLinkedList()
one.add_back("X")
one.reverse()
print(one)
print(one.remove("X"), one, one.size())
one.add_back("Y")
print(one)
empty = SLinkedList()
empty.reverse()
print(empty, empty.remove("X"))
```

```text
A E C
IndexError: index 5 is out of range
True [ A, B, D, E ] 4
True [ B, D, E ] 3
True [ B, D ] 2
False [ B, D ] 2
[ B, D, F ]
[ F, D, B ] F
[ F, D, B, G ]
[ X ]
True [  ] 0
[ Y ]
[  ] False
```

### 15.8 응용 B — DLinkedList의 `__eq__`, reverse, remove(data)

> **Problem.** The class `DLinkedList` below (circular, dummy node) has `add_back`, `__str__` and `size`. Complete the following methods.
> (a) `__eq__(other)`: return `True` if both lists hold equal data items in the same order.
> (b) `remove(data)`: remove the first node holding `data` and return `True`, otherwise `False`.
> (c) `reverse()`: reverse the list in place by changing references only.
>
> 힌트: (b)는 지울 노드의 앞뒤를 서로 연결하면 끝이다(`node.prev.next = node.next`, `node.next.prev = node.prev`). (c)는 dummy를 포함한 모든 노드의 `next`와 `prev`를 맞바꾼다.

```python
class DLinkedList:
    class Node:
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    def __init__(self):
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy
        self.__dummy.prev = self.__dummy
        self.__size = 0

    def size(self):
        return self.__size

    def add_back(self, data):
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        self.__dummy.prev.next = node
        self.__dummy.prev = node
        self.__size += 1

    def __str__(self):
        chars = []
        node = self.__dummy.next
        while node is not self.__dummy:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"

    # (a)
    def __eq__(self, other):
        if not isinstance(other, DLinkedList):
            return False
        if self.__size != other.size():
            return False
        x = self.__dummy.next
        y = other.__dummy.next
        while x is not self.__dummy:
            if x.data != y.data:
                return False
            x = x.next
            y = y.next
        return True

    # (b)
    def remove(self, data):
        node = self.__dummy.next
        while node is not self.__dummy:
            if node.data == data:
                node.prev.next = node.next
                node.next.prev = node.prev
                self.__size -= 1
                return True
            node = node.next
        return False

    # (c)
    def reverse(self):
        node = self.__dummy
        while True:
            node.next, node.prev = node.prev, node.next
            # the old next node is now stored in prev
            node = node.prev
            if node is self.__dummy:
                break


a = DLinkedList()
b = DLinkedList()
print(a == b)                       # two empty lists
for ch in "ABCD":
    a.add_back(ch)
    b.add_back(ch)
print(a == b)
b.add_back("E")
print(a == b, a == "ABCD")

print(a.remove("B"), a, a.size())           # middle
print(a.remove("A"), a, a.size())           # front
print(a.remove("D"), a, a.size())           # back
print(a.remove("Q"), a, a.size())
print(a.remove("C"), a, a.size())           # last node
a.add_back("X")                             # circle must still be intact
print(a)

b.reverse()
print(b, b.size())
b.add_back("Z")
print(b)
c = DLinkedList()
c.reverse()
print(c, c.size())
```

```text
True
True
False False
True [ A, C, D ] 3
True [ C, D ] 2
True [ C ] 1
False [ C ] 1
True [  ] 0
[ X ]
[ E, D, C, B, A ] 5
[ E, D, C, B, A, Z ]
[  ] 0
```

`reverse`를 따라가 보면 `dummy ⇄ A ⇄ B ⇄ C`에서 각 노드의 `next`와 `prev`가 바뀌어 `dummy ⇄ C ⇄ B ⇄ A`가 된다. 맞바꾼 뒤에는 옛 `next`가 `prev`에 들어 있으므로 다음 노드로 갈 때 `node.prev`를 쓰는 것이 포인트다. 비어 있는 리스트에서는 dummy의 두 참조를 자기 자신끼리 바꾸고 바로 끝난다.

### 15.9 응용 C — 처음부터 쓰는 Stack과 Queue

> **Problem.** `SLinkedList` (with `size`, `is_empty`, `add_front`, `add_back`, `remove_front`) is given. Write the classes `Stack` and `Queue` using a `SLinkedList` object inside. A stack has `push(item)` and `pop()`, a queue has `enqueue(item)` and `dequeue()`; both also have `size()` and `is_empty()`, and return `None` when removing from an empty structure. Then use them to (a) check whether the brackets `()`, `[]`, `{}` of a string are balanced, and (b) serve customers in the order they arrived.
>
> 힌트: Stack은 앞에 넣고 앞에서 빼고, Queue는 뒤에 넣고 앞에서 뺀다. 괄호 검사는 여는 괄호를 push하고, 닫는 괄호가 나오면 pop해서 짝을 비교한다.

```python
class SLinkedList:
    class Node:
        def __init__(self, data, next):
            self.data = data
            self.next = next

    def __init__(self):
        self.__front = None
        self.__back = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_front(self, data):
        node = SLinkedList.Node(data, self.__front)
        self.__front = node
        if self.__size == 0:
            self.__back = node
        self.__size += 1

    def add_back(self, data):
        node = SLinkedList.Node(data, None)
        if self.__size == 0:
            self.__front = node
        else:
            self.__back.next = node
        self.__back = node
        self.__size += 1

    def remove_front(self):
        if self.__size == 0:
            return None
        data = self.__front.data
        self.__front = self.__front.next
        self.__size -= 1
        if self.__size == 0:
            self.__back = None
        return data


class Stack:
    def __init__(self):
        self.__list = SLinkedList()

    def size(self):
        return self.__list.size()

    def is_empty(self):
        return self.__list.is_empty()

    def push(self, item):
        self.__list.add_front(item)

    def pop(self):
        return self.__list.remove_front()


class Queue:
    def __init__(self):
        self.__list = SLinkedList()

    def size(self):
        return self.__list.size()

    def is_empty(self):
        return self.__list.is_empty()

    def enqueue(self, item):
        self.__list.add_back(item)

    def dequeue(self):
        return self.__list.remove_front()


def is_balanced(text):
    pairs = {")": "(", "]": "[", "}": "{"}
    stack = Stack()
    for ch in text:
        if ch in "([{":
            stack.push(ch)
        elif ch in pairs:
            # a closing bracket needs a matching opening bracket on top
            if stack.pop() != pairs[ch]:
                return False
    return stack.is_empty()


print(is_balanced("(a[b]{c})"), is_balanced("(a[b)]"), is_balanced("(("), is_balanced(")"))

s = Stack()
for item in ["a", "b", "c"]:
    s.push(item)
print(s.size(), s.pop(), s.pop(), s.pop(), s.pop(), s.is_empty())

q = Queue()
for name in ["Kim", "Lee", "Park"]:
    q.enqueue(name)
while not q.is_empty():
    print("serve", q.dequeue())
print(q.dequeue(), q.size())
```

```text
True False False False
3 c b a None True
serve Kim
serve Lee
serve Park
None 0
```

### 15.10 응용 D — 처음부터 쓰는 DLinkedList (dummy 노드)

> **Problem.** Write a doubly-linked list class `DLinkedList` from scratch, using a circular list with one dummy node. It must provide `size()`, `is_empty()`, `add_front(data)`, `add_back(data)`, `remove_front()`, `remove_back()` (both return the removed item, `None` if the list is empty) and `__str__()` returning a string like `[ A, B, C ]`. Test every method, including the empty list.
>
> 힌트: 순서는 (1) Node(data, prev, next), (2) 생성자에서 dummy가 자기 자신을 가리키게, (3) add_front → add_back은 거울, (4) remove_front → remove_back도 거울, (5) `__str__`은 dummy를 다시 만나면 멈춘다.

```python
class DLinkedList:
    class Node:
        def __init__(self, data, prev, next):
            self.data = data
            self.prev = prev
            self.next = next

    def __init__(self):
        self.__dummy = DLinkedList.Node(None, None, None)
        self.__dummy.next = self.__dummy
        self.__dummy.prev = self.__dummy
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def add_front(self, data):
        node = DLinkedList.Node(data, self.__dummy, self.__dummy.next)
        self.__dummy.next.prev = node
        self.__dummy.next = node
        self.__size += 1

    def add_back(self, data):
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        self.__dummy.prev.next = node
        self.__dummy.prev = node
        self.__size += 1

    def remove_front(self):
        if self.__size == 0:
            return None
        front = self.__dummy.next
        front.next.prev = self.__dummy
        self.__dummy.next = front.next
        self.__size -= 1
        return front.data

    def remove_back(self):
        if self.__size == 0:
            return None
        back = self.__dummy.prev
        back.prev.next = self.__dummy
        self.__dummy.prev = back.prev
        self.__size -= 1
        return back.data

    def __str__(self):
        chars = []
        node = self.__dummy.next
        while node is not self.__dummy:
            chars.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(chars) + " ]"


d = DLinkedList()
print(d, d.size(), d.is_empty())
print(d.remove_front(), d.remove_back())
d.add_front("B")
print(d, d.size())
d.add_front("A")
d.add_back("C")
d.add_back("D")
print(d, d.size())
print(d.remove_front(), d)
print(d.remove_back(), d)
print(d.remove_back(), d.remove_back(), d, d.is_empty())
d.add_back("X")
d.add_front("W")
print(d, d.size())
```

```text
[  ] 0 True
None None
[ B ] 1
[ A, B, C, D ] 4
A [ B, C, D ]
D [ B, C ]
C B [  ] True
[ W, X ] 2
```

**손으로 검증하는 법:** 노드 두 개로 `add_front("A")`, `add_back("B")`를 그린 다음, `dummy.next.data`가 `A`, `dummy.prev.data`가 `B`, `A.next.prev is A`가 되는지 확인한다. 4개의 `next`/`prev` 화살표가 모두 올바른지만 보면 된다.

<a id="mistakes"></a>

## 16. 흔한 실수

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 빈 리스트에 `add_front` 후 `back`이 `None` | 비어 있을 때 `back`을 채우지 않았다 | `if size == 0: back = node` |
| `AttributeError: 'NoneType' ... 'next'` (`add_back`) | 빈 리스트에서 `self.__back.next`를 썼다 | `size == 0`이면 `front`를 바꾸는 분기를 둔다 |
| `remove_front` 후 비었는데 `add_back`이 이상하다 | `back = None`으로 되돌리지 않았다 | `size`가 0이 되면 `back = None` |
| `remove_back`에서 `AttributeError` | 노드가 하나일 때 "뒤에서 두 번째"를 찾았다 | `size == 1`을 따로 처리하고 `front`, `back`을 `None`으로 |
| `remove_back` 후 `back`이 지운 노드를 가리킨다 | `node.next = None`만 하고 `self.__back = node`를 빼먹었다 | 둘 다 갱신 |
| `insert(size, x)`에서 `IndexError` | 범위를 `index >= size`로 검사했다 | 허용 범위는 `0 <= index <= size` |
| `insert` 후 노드가 사라지거나 자기 자신을 가리킨다 | `node.next = new`를 먼저 하고 `new.next = node.next` | `Node(data, node.next)`로 새 노드를 먼저 연결 |
| `append_all` 후 `other_list`가 안 비었다 | 순회만 하고 `remove_front`를 부르지 않았다 | 숙제 조건: 옮긴 항목은 `other_list`에서 제거 |
| `a.append_all(a)`에서 무한 루프 | 비우는 대상과 채우는 대상이 같다 | `other_list is self`면 바로 return |
| 이중 리스트에서 `NameError: Node` | `Node(...)`로 불렀다 | `DLinkedList.Node(...)` |
| 이중 리스트의 `prev`, `next`가 뒤바뀐다 | `Node(data, prev, next)` 순서를 잊었다 | 인자 순서를 `data, prev, next`로 고정 |
| `add_front`에서 새 노드가 자기 자신을 가리킨다 | `dummy.next = node`를 `dummy.next.prev = node`보다 먼저 썼다 | 이웃의 참조를 먼저, `dummy`를 나중에 |
| 이중 리스트 순회가 끝나지 않는다 | `while node is not None`을 썼다 | `while node is not self.__dummy` |
| 빈 이중 리스트에서 `remove_*`가 dummy를 건드린다 | `size == 0` 검사를 빼먹었다 | 맨 처음에 `if self.__size == 0: return None` |
| `__str__`이 `None`을 출력하거나 `TypeError` | `print`만 하고 return하지 않았다 | 문자열을 **return**한다. 데이터는 `str(node.data)`로 바꾼다 |
| `a == b`가 내용이 같은데 `False` | `__eq__`가 없다 | `__eq__` 정의 (Quiz 4의 마지막 줄) |
| `copy`한 리스트를 바꿨더니 원본이 바뀐다 | `b = a`는 복사가 아니다 / 같은 노드를 재사용했다 | 새 리스트에 `add_back(node.data)`로 새 노드를 만든다 |
| 클래스 밖에서 `lst.__front` | `AttributeError` (name mangling) | 메서드로 접근한다. 클래스 안에서는 `other.__front`도 된다 |
| 큐를 `add_front` + `remove_front`로 만들었다 | 이러면 스택처럼 동작한다 | `enqueue`는 `add_back`, `dequeue`는 `remove_front` |
| `pop()`이 빈 스택에서 오류 | `remove_front`가 `None`을 돌려주는 규칙을 깨고 있다 | 빈 구조에서는 `None` 반환 |
| `__eq__`를 쓴 뒤 `set`에 넣으면 `TypeError` | `__eq__`만 정의하면 `__hash__`가 사라진다 | 시험 범위에서는 신경 쓸 필요 없다. 필요하면 `__hash__`를 따로 정의 |
