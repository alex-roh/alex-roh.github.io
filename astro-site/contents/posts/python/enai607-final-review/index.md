---
title: "[ENAI607] 기말 대비 — 출제 스타일과 예상 문제"
description: "중간고사·퀴즈의 실제 출제 방식을 정리하고, 기말(12/8)에 나올 만한 문제를 추측해 영어 문제문·모범 답안·출력까지 직접 실행해 확인한 대비 노트"
date: 2026-12-07T12:00:00-05:00
update: 2026-12-07
tags:
  - python
  - ENAI607
series: "ENAI607 Python Programming"
seriesOrder: 13
---

기말고사는 12월 8일(화) 16:00에 시작한다. 코딩 문제 3개를 약 2.5시간 동안 푼다. 이 글은 두 가지를 한다. 하나는 **교수님이 지금까지 실제로 낸 문제(중간고사 3문제, 퀴즈 2·3·4)가 어떤 모양이었는지** 정리하는 것이다. 다른 하나는 그 모양을 기준으로 **기말에 나올 만한 문제를 미리 풀어 보는 것**이다.

먼저 읽을 때 주의할 점이 있다.

- **예상 문제는 모두 추측이다.** 실제 기말 문제는 아무도 모른다. 각 문제마다 추측의 근거(교수님 발언, 숙제, 이전 시험)를 적었다.
- 중간고사·퀴즈의 **문제문은 남아 있지 않다.** 내 답안 코드만 남아 있어서, 문제문은 코드에서 거꾸로 **복원한 것**이다. 원문과 다를 수 있다.
- 클래스 이름과 메서드 이름은 가능한 한 강의 슬라이드(`BinSearchTree`, `MaxPriorityQueue`, `LinearRegression` 등)를 따랐다. 시험에서는 **주어진 이름을 그대로 쓰면 된다.**
- 모든 `python` 코드 블록은 Python 3.14.7, NumPy 2.5.3, Matplotlib 3.11.2에서 `python -I`로 실행해 확인했다. `text` 블록의 출력은 그 실행 결과를 붙인 것이다. 빈칸 틀(skeleton)은 빈칸 때문에 그대로는 동작하지 않으므로 `text` 블록으로 두었다.
- 메뉴 프로그램은 입력을 파일로 넣어 실행했다. 출력에서 프롬프트 바로 아래 줄이 입력한 값이다.

## 빠른 목차 — 문제 이름으로 찾기

| 번호 | 내용 | 바로가기 |
| --- | --- | --- |
| 1 | 시험 정보 | [1. 시험 정보](#exam-info) |
| 2.1 | 실제 출제 항목 표 | [표](#style-table) |
| 2.2 | 중간 Q1 로봇 이동거리 | [문제와 답](#midterm-q1) |
| 2.3 | 중간 Q2 사인 근사와 그래프 | [문제와 답](#midterm-q2) |
| 2.4 | 중간 Q3 포트폴리오 메뉴 | [문제와 답](#midterm-q3) |
| 2.5 | Quiz 4 이중 연결 리스트 | [문제와 답](#quiz4) |
| 3.1 | TOP 1 이진 탐색 트리 | [문제와 답](#top-bst) |
| 3.2 | TOP 2 선형 회귀 클래스 | [문제와 답](#top-linreg) |
| 3.3a | TOP 3a 최대 힙 | [문제와 답](#top-heap) |
| 3.3b | TOP 3b flood fill | [문제와 답](#top-flood) |
| 4.1 | 예비 단일 연결 리스트 | [문제와 답](#spare-slist) |
| 4.2 | 예비 길이가 3의 배수인 walk | [문제와 답](#spare-walk) |
| 4.3 | 예비 메모이제이션 피보나치와 빠른 거듭제곱 | [문제와 답](#spare-fib) |
| 4.4 | 예비 클래스·딕셔너리·파일 메뉴 | [문제와 답](#spare-menu) |
| 4.5 | 예비 NumPy 급수와 비교 그래프 | [문제와 답](#spare-plot) |
| 4.6 | 예비 리스트 함수와 형식 출력 | [문제와 답](#spare-func) |
| 5 | 시험장 체크리스트, 복사용 코드 틀 | [체크리스트](#checklist), [코드 틀 색인](#template-index) |

<a id="exam-info"></a>

## 1. 시험 정보

아래는 교수님이 12월 1일 수업에서 한 말과 정리된 공지에서 확인한 사실만 적었다.

| 항목 | 내용 |
| --- | --- |
| 일시 | 2026-12-08(화) 16:00 시작. 평소 수업 시간과 같다. 와서 앉아서 문제를 풀면 된다. |
| 장소·방식 | 교실에서 Canvas로 본다. (12/1 메일을 정리한 자료 기준) |
| 문제 수·시간 | 문제 3개, 약 2.5시간. 교수님이 이미 문제를 만들어 두었다고 했다. |
| 출제 방식 | 중간고사와 **성격이 매우 비슷하다.** 어떤 코드를 주고 **빠진 부분을 쓰게** 하기도 하고, **처음부터** 쓰게 하는 문제도 하나는 있다. |
| 자료구조 문제 | 전부 쓰면 시간이 너무 오래 걸리므로 **주변 코드를 주겠다**고 했다. 데이터를 어떻게 표현할지 고민하는 데 시간을 쓰지 않게 하려는 것이다. |
| 읽는 시간 | 슬라이드와 거의 같은 코드라도, 문제를 읽고 코드를 이해하는 데 시간이 걸릴 것이므로 충분히 주겠다고 했다. |
| 범위 | **누적.** 1강(9/1)부터 12/1 수업(선형 회귀)까지 전부. 수업에서 다루지 않은 것은 내기 어렵다고 했다. |
| 출제 종류 | 코딩만. 이론이나 공식 유도는 없다. |
| 허용 | 슬라이드, 내 노트, 인터넷, Python IDE |
| 금지 | AI와 대형 언어 모델(Claude, Copilot, ChatGPT 등), 다른 사람과의 연락(채팅, 메일 등) |
| 숙제 | 숙제 11이 마지막이다. 12강(선형 회귀)은 숙제가 없다. |

범위를 강의별로 다시 적으면 다음과 같다.

| 강 | 날짜 | 내용 |
| --- | --- | --- |
| 1 | 9/1 | 기본 자료형, 콘솔 입출력 |
| 2 | 9/8 | 리스트, 튜플, 문자열 |
| 3 | 9/15 | 딕셔너리, 반복문, 복사, 함수, lambda |
| 4 | 9/22 | 예외, 모듈, 파일 입출력 |
| 5 | 9/29 | 클래스, 객체지향, 상속 |
| 6 | 10/6 | NumPy, Matplotlib, 선형 시스템, 통계 |
| (중간) | 10/20 | |
| 7 | 10/27 | 복잡도, 재귀, 분할 정복, 병합 정렬, 선형·이진 탐색 |
| 8 | 11/3 | 단일·이중 연결 리스트, 큐, 스택 |
| 9 | 11/10 | 이진 힙(trickle_down, bubble_up), 우선순위 큐 |
| 10 | 11/17 | 그래프, 인접 리스트·행렬, BFS, DFS |
| 11 | 11/24 | 이진 탐색 트리(contains, get, add, remove) |
| 12 | 12/1 | 선형 회귀: 데이터 행렬, 최소제곱, `LinearRegression`, 경사하강법 |

**추측 (근거: 12/1 발언 ¶58).** 교수님은 "오늘 한 것과 비슷할 것"이라고 말했다. 이것이 회귀 문제를 낸다는 뜻인지, 같은 날 본 Quiz 4처럼 "코드를 주고 빈칸을 채우는 형식"을 뜻하는지는 알 수 없다. 둘 다 준비한다.

<a id="style"></a>

## 2. 교수님 출제 스타일

<a id="style-table"></a>

### 2.1 실제 출제 항목 표

내가 가진 것은 중간고사 3문제, Quiz 2·3·4의 **답안 코드**다. Quiz 1(9/22)은 코드가 없다. 문제문은 없으므로, "형식" 칸은 답안에서 읽은 것이다. **추측**이라고 적은 부분은 확인되지 않은 것이다.

| 시험 | 시험한 것 | 다시 쓴 숙제 | 형식 | 출력 형식 |
| --- | --- | --- | --- | --- |
| 중간 Q1 (10/20) 로봇 이동거리 | 리스트 순회, `if/elif`, 누적 변수, 함수 반환, `math.sqrt` | 같은 숙제는 없다. 가까운 유형은 H4.4(리스트를 받아 값을 계산해 반환). **추측** | 함수 `calc_distance(robot_trace)`와 테스트 리스트 4개. 함수 골격을 줬는지는 모른다. | 네 줄, 소수점 5자리(`.5f`) |
| 중간 Q2 사인 근사 | 급수를 반복문으로 계산, NumPy `linspace`·`np.sin`, Matplotlib 그림 3개(제목, 축 이름, 범례), `savefig` | H6.1~H6.3의 그림 만들기. 급수 자체는 새 내용. | 함수 + 그래프 3개. 처음부터 쓴 문제로 보인다. **추측** | 그림 3장, 파일명 `Midterm_2_1.png` 등 (내 답안 기준) |
| 중간 Q3 포트폴리오 | 클래스(값 검사, `__str__`), 딕셔너리, 메뉴 1~7 반복, `try/except`, 파일 저장·불러오기 | H4.5(무한 루프와 종료), H4.6(딕셔너리), H5.3(파일과 딕셔너리). 모두 **추측** | 가장 큰 문제. 처음부터 쓴 프로그램으로 보인다. **추측** | 메뉴 문구, 오류 메시지, 가격 `.5f` |
| Quiz 2 (10/6) | `CompactDisc`: 곡 수 제한, `RuntimeError`, 1부터 시작하는 인덱스와 `IndexError`, 입력 리스트 복사 | **H5.1 그대로** | 숙제를 그대로 구현 | 테스트 `print` 여러 줄. 원본 리스트에 `append`해도 CD는 그대로여야 함 |
| Quiz 3 Q2 (11/10) | `Student`(기본값 인자, private 속성, getter/setter), `np.array`, `np.mean` | 같은 숙제는 없다 | 짧은 클래스 + NumPy | `3.3666666666666667` |
| Quiz 4 (12/1) | 원형 이중 연결 리스트(`dummy` 노드)의 `add_back`, `__str__`, `copy` | **H8.4의 `add_back`** | **골격을 주고 세 메서드만 채우기** | `[ A, B, C, D ]` 두 줄과 `False` |

Quiz 2 파일에는 `BankAccount`(H5.2)와 단어 빈도 코드(H5.3)도 같이 들어 있다. 퀴즈 문항이었는지, 숙제 답을 같이 보관한 것인지는 확인되지 않았다.

이 표에서 읽을 수 있는 규칙은 다음과 같다.

1. **숙제를 거의 그대로 다시 낸다.** Quiz 2는 H5.1, Quiz 4는 H8.4와 겹친다. 기말도 H7~H11을 한 번씩 직접 구현해 보면 가장 안전하다. (이 판단은 위 표에서 읽은 것이다.)
2. **출력 형식을 정확히 지정한다.** 소수점 자리수, 대괄호 안 공백, 메뉴 문구가 정해져 있다. 한 글자라도 다르면 감점될 수 있다.
3. **테스트 호출을 준다.** 중간 Q1은 테스트 리스트 4개, Quiz 4는 `a.copy()`와 `a == b`까지 있다. 내 함수가 그 호출로 돌아가야 한다.
4. **큰 문제 하나는 여러 기능을 이어 붙이는 프로그램**이었다(중간 Q3).
5. **자료구조 문제는 골격을 준다.** 12/1 발언과 Quiz 4가 같은 말을 한다.

아래 2.2~2.5는 이 네 문제를 영어 문제문으로 **복원**하고, 고친 모범 답안을 붙인 것이다.

<a id="midterm-q1"></a>

### 2.2 중간 Q1 — 로봇 이동거리 (복원)

> **Reconstructed statement (원문 아님).** A robot starts at the origin and moves one unit at a time. Its trace is a list of strings, each one of `'East'`, `'West'`, `'North'`, `'South'`. East increases x by 1, West decreases x by 1, North increases y by 1, South decreases y by 1. Write a function `calc_distance(robot_trace)` that returns the straight-line distance between the starting point and the final position. Test it with the four traces given in `main()` and print each result with five digits after the decimal point.

핵심은 **총 이동 거리가 아니라 시작점에서 끝점까지의 직선거리**라는 점이다. 이동 횟수를 세지 않고 x, y 변화량만 누적한다.

```python
import math


def calc_distance(robot_trace):
    """시작점에서 마지막 위치까지의 직선거리를 돌려준다."""
    x_move = 0
    y_move = 0
    for step in robot_trace:
        if step == "East":
            x_move += 1
        elif step == "West":
            x_move -= 1
        elif step == "North":
            y_move += 1
        elif step == "South":
            y_move -= 1
        else:
            raise ValueError(f"unknown direction: {step}")
    return math.sqrt(x_move ** 2 + y_move ** 2)


def main():
    d1 = ['East', 'East', 'North', 'East', 'North', 'West', 'North', 'East', 'South']
    d2 = ['West', 'South', 'North', 'West', 'East', 'South', 'East', 'East', 'South']
    d3 = ['East', 'West', 'South', 'North']
    d4 = ['East', 'East', 'East', 'East']
    for trace in (d1, d2, d3, d4):
        print(f"{calc_distance(trace):.5f}")


if __name__ == "__main__":
    main()
```

```text
3.60555
2.23607
0.00000
4.00000
```

- 방향 문자열은 대소문자까지 문제와 똑같이 비교한다.
- `d3`처럼 제자리로 돌아오면 `0.00000`이 나온다. 이런 경계 케이스를 직접 한 번 돌려 본다.
- 원래 답안에는 알 수 없는 방향 처리가 없었다. 위 코드는 `ValueError`를 낸다. 문제가 요구하지 않으면 없어도 된다.

<a id="midterm-q2"></a>

### 2.3 중간 Q2 — 사인 근사와 그래프 (복원)

> **Reconstructed statement (원문 아님).** The sine function can be approximated by its Taylor series: sin(x) = x - x^3/3! + x^5/5! - ... Write a function `approx_sin(x, num_terms)` that adds the first `num_terms` terms of this series. Create 100 equally spaced angles between 0 and pi. For `num_terms` = 1, 3 and 5, plot `np.sin` and your approximation in the same figure. Each figure needs a title, axis labels and a legend. Save each figure as a PNG file.

```python
import math
import numpy as np
import matplotlib.pyplot as plt


def approx_sin(x, num_terms):
    """sin(x)의 Taylor 급수를 num_terms개 항까지 더한다."""
    total = 0.0
    for n in range(num_terms):
        total += (-1) ** n * x ** (2 * n + 1) / math.factorial(2 * n + 1)
    return total


def main():
    angles = np.linspace(0, np.pi, 100)
    numpy_sin = np.sin(angles)

    for k, num_terms in enumerate([1, 3, 5], start=1):
        my_sin = [approx_sin(a, num_terms) for a in angles]
        max_err = np.max(np.abs(numpy_sin - np.array(my_sin)))
        print(f"N = {num_terms}: max error = {max_err:.5f}")

        plt.figure()
        plt.plot(angles, numpy_sin, label="numpy_sin", color="red")
        plt.plot(angles, my_sin, label="approx_sin(x)", color="blue")
        plt.title(f"numpy_sin and approx_sin(x) when N = {num_terms}")
        plt.xlabel("radian")
        plt.ylabel("sin(x)")
        plt.legend()
        plt.grid(True)
        plt.savefig(f"Midterm_2_{k}.png")
        plt.show()


if __name__ == "__main__":
    main()
```

```text
N = 1: max error = 3.14159
N = 3: max error = 0.52404
N = 5: max error = 0.00693
```

- 항의 부호는 `(-1) ** n`, 분모는 `math.factorial(2 * n + 1)`, 분자는 `x ** (2 * n + 1)`이다.
- 그림 3개를 반복문으로 만들면 코드가 짧아진다. `plt.figure()`를 매번 호출해야 선이 한 그림에 쌓이지 않는다.
- 최대 오차를 숫자로 찍어 두면 그림 없이도 답이 맞는지 확인할 수 있다. N이 커질수록 오차가 줄어야 한다.

<a id="midterm-q3"></a>

### 2.4 중간 Q3 — 포트폴리오 메뉴 프로그램 (복원)

> **Reconstructed statement (원문 아님).** Write a program that manages a stock portfolio.
>
> 1. Class `Security` has the attributes `name`, `num_shares` and `price_per_share`. The constructor must check that both numbers are nonnegative: raise `TypeError` if a value is not numeric and `ValueError` if it is negative. `num_shares` is stored as an `int`, `price_per_share` as a `float`. Implement getters and `__str__`, which prints `security name = ..., number of shares = ..., price per share = ...` with five digits after the decimal point.
> 2. The portfolio is a dictionary that maps the security name to its `Security` object.
> 3. The program shows a menu and repeats until the user selects 7: (1) add a security, (2) delete a security, (3) find a security, (4) calculate the total value, (5) save the portfolio to a file, (6) load a portfolio from a file, (7) quit.
> 4. Invalid input (not an integer, a missing name, a missing file) must print an error message and return to the menu. It must not crash.
> 5. Files use one line per security: `name,num_shares,price_per_share`.

**내 답안에서 고친 점.** 원래 답안은 `fobj = open(...)`를 `try` 안에서 하고 `finally`에서 `fobj.close()`를 불렀다. 파일 열기가 실패하면 `fobj`가 만들어지지 않아 `finally`에서 `UnboundLocalError`가 난다. `with open(...)`을 쓰면 이 문제가 없다. 또 `Security(...)`를 `try` 밖 `else`에서 만들면 음수 값의 `ValueError`가 잡히지 않고 프로그램이 죽는다. 아래 코드는 `Security(...)` 생성을 같은 `try` 안에 넣었다.

```python
class Security:
    def __init__(self, name, num_shares, price_per_share):
        self._validate_value(num_shares)
        self._validate_value(price_per_share)
        self.name = name
        self.num_shares = int(num_shares)
        self.price_per_share = float(price_per_share)

    def get_name(self):
        return self.name

    def get_num_shares(self):
        return self.num_shares

    def get_price_per_share(self):
        return self.price_per_share

    def _validate_value(self, value):
        if not isinstance(value, (int, float)):
            raise TypeError("It must be numeric")
        if value < 0:
            raise ValueError("It must be nonnegative")

    def __str__(self):
        return (f"security name = {self.name}, "
                f"number of shares = {self.num_shares}, "
                f"price per share = {self.price_per_share:.5f}")


def print_portfolio(portfolio):
    print("Portfolio updated:")
    if len(portfolio) == 0:
        print("No security")
    else:
        for number, security in enumerate(portfolio.values(), start=1):
            print(f"{number}. {security}")


def add_security(portfolio):
    try:
        name = input("What is your new security's name?\n")
        num_shares = int(input(f"What is the number of {name}?\n"))
        price = float(input(f"What is the price per {name}?\n"))
        security = Security(name, num_shares, price)  # 음수 검사도 같은 try 안에서
    except ValueError as exc:
        print(f"Error: invalid input ({exc}), back to the menu")
    else:
        portfolio[name] = security
        print_portfolio(portfolio)


def delete_security(portfolio):
    name = input("What is the name of the security to delete?\n")
    try:
        del portfolio[name]
    except KeyError:
        print(f"Error: You don't have the security: {name}")
    print_portfolio(portfolio)


def find_security(portfolio):
    name = input("What is the name of the security to find?\n")
    try:
        print(portfolio[name])
    except KeyError:
        print(f"Error: You don't have the security: {name}")


def calculate_total_value(portfolio):
    total = 0.0
    for security in portfolio.values():
        total += security.get_num_shares() * security.get_price_per_share()
    print(f"Your total value in portfolio: {total:.2f}")


def save_portfolio(portfolio):
    filename = input("File name to save?\n")
    try:
        with open(filename, "wt") as fobj:          # with를 쓰면 finally가 필요 없다
            for name, sec in portfolio.items():
                fobj.write(f"{name},{sec.get_num_shares()},{sec.get_price_per_share()}\n")
    except OSError as exc:
        print(exc)
    else:
        print(f"File saved successfully: {filename}")


def load_portfolio():
    portfolio = {}
    filename = input("File name to load?\n")
    try:
        with open(filename, "rt") as fobj:
            for line in fobj:
                if not line.strip():
                    continue
                parts = [field.strip() for field in line.split(",")]
                portfolio[parts[0]] = Security(parts[0], int(parts[1]), float(parts[2]))
    except (OSError, ValueError, IndexError) as exc:
        print(f"Error: {exc}")
        return {}
    print(f"File loaded successfully: {filename}")
    print_portfolio(portfolio)
    return portfolio


def user_interface():
    portfolio = {}
    while True:
        print("\n1. Add security\n2. Delete security\n3. Find security\n"
              "4. Calculate total value\n5. Save portfolio\n6. Load portfolio\n7. Quit")
        try:
            choice = int(input("Type your input between 1 ~ 7:\n"))
        except ValueError:
            print("Error: Your input should be an integer between 1 ~ 7")
            continue
        if choice == 1:
            add_security(portfolio)
        elif choice == 2:
            delete_security(portfolio)
        elif choice == 3:
            find_security(portfolio)
        elif choice == 4:
            calculate_total_value(portfolio)
        elif choice == 5:
            save_portfolio(portfolio)
        elif choice == 6:
            portfolio = load_portfolio()
        elif choice == 7:
            print("Program will be terminated.")
            return
        else:
            print("Error: Your input should be an integer between 1 ~ 7")


if __name__ == "__main__":
    user_interface()
```

입력(한 줄에 하나씩, `pf.txt`는 같은 폴더에 저장된다):

```text
1
AAPL
10
150.5
1
MSFT
5
abc
1
TSLA
3
-5
1
MSFT
5
300
3
AAPL
3
GOOG
4
5
pf.txt
2
MSFT
2
NOPE
6
pf.txt
6
missing.txt
x
8
7
```

출력(메뉴 7줄은 처음 한 번만 보이고 나머지는 생략했다):

```text

1. Add security
2. Delete security
3. Find security
4. Calculate total value
5. Save portfolio
6. Load portfolio
7. Quit
Type your input between 1 ~ 7:
1
What is your new security's name?
AAPL
What is the number of AAPL?
10
What is the price per AAPL?
150.5
Portfolio updated:
1. security name = AAPL, number of shares = 10, price per share = 150.50000
(메뉴 생략)
1
What is your new security's name?
MSFT
What is the number of MSFT?
5
What is the price per MSFT?
abc
Error: invalid input (could not convert string to float: 'abc'), back to the menu
(메뉴 생략)
1
What is your new security's name?
TSLA
What is the number of TSLA?
3
What is the price per TSLA?
-5
Error: invalid input (It must be nonnegative), back to the menu
(메뉴 생략)
1
What is your new security's name?
MSFT
What is the number of MSFT?
5
What is the price per MSFT?
300
Portfolio updated:
1. security name = AAPL, number of shares = 10, price per share = 150.50000
2. security name = MSFT, number of shares = 5, price per share = 300.00000
(메뉴 생략)
3
What is the name of the security to find?
AAPL
security name = AAPL, number of shares = 10, price per share = 150.50000
(메뉴 생략)
3
What is the name of the security to find?
GOOG
Error: You don't have the security: GOOG
(메뉴 생략)
4
Your total value in portfolio: 3005.00
(메뉴 생략)
5
File name to save?
pf.txt
File saved successfully: pf.txt
(메뉴 생략)
2
What is the name of the security to delete?
MSFT
Portfolio updated:
1. security name = AAPL, number of shares = 10, price per share = 150.50000
(메뉴 생략)
2
What is the name of the security to delete?
NOPE
Error: You don't have the security: NOPE
Portfolio updated:
1. security name = AAPL, number of shares = 10, price per share = 150.50000
(메뉴 생략)
6
File name to load?
pf.txt
File loaded successfully: pf.txt
Portfolio updated:
1. security name = AAPL, number of shares = 10, price per share = 150.50000
2. security name = MSFT, number of shares = 5, price per share = 300.00000
(메뉴 생략)
6
File name to load?
missing.txt
Error: [Errno 2] No such file or directory: 'missing.txt'
(메뉴 생략)
x
Error: Your input should be an integer between 1 ~ 7
(메뉴 생략)
8
Error: Your input should be an integer between 1 ~ 7
(메뉴 생략)
7
Program will be terminated.
```

- 입력 오류는 `int(input())`, `float(input())`를 `try` 안에 넣어 `ValueError`로 잡는다.
- 딕셔너리는 `del d[key]`가 없는 키에서 `KeyError`를 낸다. `get`을 쓰거나 `try/except KeyError`로 처리한다.
- 총액 출력 형식은 문제에서 정한다. 위에서는 `.2f`로 정했다. 시험에서는 문제의 형식을 따른다.
- 한 번에 다 쓰지 말고 `Security` 클래스 → 메뉴 뼈대 → 기능을 하나씩 추가하며 매번 실행한다.

<a id="quiz4"></a>

### 2.5 Quiz 4 — 이중 연결 리스트 `add_back`, `__str__`, `copy` (복원)

> **Reconstructed statement (원문 아님).** The class `DLinkedList` below is a circular doubly-linked list with a dummy node. The nested class `Node` stores `data`, `prev` and `next`. Complete the following methods.
>
> 1. `add_back(data)`: add the item at the back of the list.
> 2. `__str__()`: return a string such as `[ A, B, C, D ]` (a bracket, a space, the items separated by `, `, a space, a bracket).
> 3. `copy()`: return a new list that holds the same items in the same order (a shallow copy).
>
> The test code at the bottom must print the list, its copy, and whether `a == b`.

주어지는 틀(빈칸은 `# Write your code here.`):

```text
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

    def add_back(self, data):
        # Write your code here.
        pass

    def __str__(self):
        # Write your code here.
        pass

    def copy(self):
        # Write your code here.
        pass


a = DLinkedList()
for ch in "ABCD":
    a.add_back(ch)
b = a.copy()
print(a)
print(b)
print(a == b)
```

모범 답안:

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

    def add_back(self, data):
        # 새 노드: prev = 원래 마지막 노드, next = dummy
        node = DLinkedList.Node(data, self.__dummy.prev, self.__dummy)
        self.__dummy.prev.next = node   # 원래 마지막 노드의 next
        self.__dummy.prev = node        # dummy의 prev가 새 마지막 노드
        self.__size += 1

    def __str__(self):
        items = []
        node = self.__dummy.next
        while node is not self.__dummy:  # 한 바퀴 돌아 dummy에 오면 끝
            items.append(str(node.data))
            node = node.next
        return "[ " + ", ".join(items) + " ]"

    def copy(self):
        new_list = DLinkedList()
        node = self.__dummy.next
        while node is not self.__dummy:
            new_list.add_back(node.data)   # 새 노드를 만들어 붙인다
            node = node.next
        return new_list


a = DLinkedList()
for ch in "ABCD":
    a.add_back(ch)
b = a.copy()
print(a)
print(b)
print(a == b)
b.add_back("E")
print(a, b)
print(a.size(), b.size(), a.is_empty(), DLinkedList().is_empty())
print(DLinkedList())
```

```text
[ A, B, C, D ]
[ A, B, C, D ]
False
[ A, B, C, D ] [ A, B, C, D, E ]
4 5 False True
[  ]
```

- `dummy.next`는 첫 노드, `dummy.prev`는 마지막 노드다. 빈 리스트에서는 둘 다 `dummy` 자신이다.
- `add_back`은 **새 노드를 먼저 만들고**, 원래 마지막 노드의 `next`, `dummy.prev`, `size` 순서로 연결한다.
- 순회는 `while node is not self.__dummy`로 한 바퀴 돌고 멈춘다. `None`을 기다리면 무한 루프가 된다.
- `a == b`가 `False`인 이유: `__eq__`를 만들지 않았으므로 객체 주소(동일성)를 비교한다. 내용이 같아도 서로 다른 객체다.
- 빈 리스트는 `[  ]`(공백 두 개)가 된다. 문제가 정한 형식 그대로 두고 임의로 바꾸지 않는다.

<a id="top"></a>

## 3. 예상 문제 TOP 3

두 AI가 각자 예측한 목록에서 **이진 탐색 트리**와 **선형 회귀 클래스**가 겹쳤다. 세 번째 자리는 의견이 갈렸다. 하나는 **최대 힙**, 다른 하나는 **flood fill**이다. 둘 다 풀어 둔다.

이 순서는 **추측**이다. 근거를 표로 모으면 다음과 같다.

| 순위 | 주제 | 근거 |
| --- | --- | --- |
| 1 | 이진 탐색 트리 | 가장 최근의 자료구조 수업(11강)이다. H11.3~H11.5가 `contains`, `get`, `add`의 재귀 구현을 직접 시켰다. 자료구조 문제는 주변 코드를 주겠다는 발언(¶58)과 맞는다. |
| 2 | 선형 회귀 클래스 | 12강이고, 교수님이 "오늘 한 것과 비슷하다"고 했다(해석은 불확실). 코드가 짧아 시험에 알맞다. 중간 Q2와 Quiz 3이 NumPy를 이미 냈다. |
| 3a | 최대 힙 | 9강, H9.5가 재귀 `trickle_down`을 시켰다. |
| 3b | flood fill | 10강, H10.1. BFS/DFS 수업의 직접 응용이다. |

<a id="top-bst"></a>

### 3.1 TOP 1 — 이진 탐색 트리: `contains`, `get`, `add`, `remove`

**근거(추측).** H11.3~H11.5(재귀 `contains`, `get`, `add`)와 H11.2(삭제), 11강 슬라이드. 슬라이드의 `BinSearchTree`는 노드에 `parent`를 가지고, `add`는 이전 값을 돌려주며, `get`은 없으면 `None`을 돌려준다. 아래 문제문은 그 슬라이드 규칙을 따랐다. 시험에서 규칙이 다르면 문제문을 따른다.

> **Practice statement.** Complete the missing methods of the class `BinSearchTree` below. The tree stores key/value pairs; all keys are comparable and `None` keys are not allowed (raise `KeyError`). Do **not** use a dictionary or `sorted`.
>
> 1. `contains(key)` returns `True` if the key is in the tree and `False` otherwise. Use recursion.
> 2. `get(key)` returns the value stored for the key, or `None` if the key is not in the tree. Use recursion.
> 3. `add(key, value)` adds the pair. If the key already exists, replace its value and return the **old** value. Otherwise add a new node, increase the size and return `None`. Use recursion. An empty tree must work.
> 4. `remove(key)` removes the key. Raise `RuntimeError` if the tree is empty and `KeyError` if the key does not exist. If the node has two children, exchange its content with its successor (the smallest key in the right subtree) and splice out the successor. The method `__splice(node, child)` is given.
>
> Test your class with the code in `main()`. Adding the keys 16, 8, 20, 3, 12, 17, 22, 2, 6, 10, 14 in this order gives the tree used in the lecture.

주어지는 틀:

```text
class BinSearchTree:
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key
            self.value = value
            self.parent = parent
            self.left = left
            self.right = right

    def __init__(self):
        self.__root = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def contains(self, key):
        # Write your code here.
        pass

    def get(self, key):
        # Write your code here.
        pass

    def add(self, key, value):
        # Write your code here.
        pass

    def __splice(self, node, child):
        if node is self.__root:
            self.__root = child
            parent = None
        else:
            parent = node.parent
            if parent.left is node:
                parent.left = child
            else:
                parent.right = child
        if child is not None:
            child.parent = parent

    def remove(self, key):
        # Write your code here.
        pass

    def __str__(self):
        items = []

        def visit(node):
            if node is not None:
                visit(node.left)
                items.append(f"{node.key}:{node.value}")
                visit(node.right)

        visit(self.__root)
        return "[" + ", ".join(items) + "]"


def main():
    tree = BinSearchTree()
    for key in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10, 14]:
        tree.add(key, f"v{key}")
    print(tree.size(), tree)
    print(tree.contains(14), tree.contains(15))
    print(tree.get(10), tree.get(99))
    print(tree.add(10, "new"), tree.add(15, "v15"), tree.size())
    tree.remove(6)
    print(tree.size(), tree)
    tree.remove(8)
    print(tree.size(), tree)
    tree.remove(16)
    print(tree.size(), tree)
    try:
        tree.remove(99)
    except KeyError as error:
        print("KeyError:", error)
    empty = BinSearchTree()
    print(empty.is_empty(), empty.get(1), empty.contains(1))
    try:
        empty.remove(1)
    except RuntimeError as error:
        print("RuntimeError:", error)


if __name__ == "__main__":
    main()
```

모범 답안:

```python
class BinSearchTree:
    class Node:
        def __init__(self, key, value, parent, left, right):
            self.key = key
            self.value = value
            self.parent = parent
            self.left = left
            self.right = right

    def __init__(self):
        self.__root = None
        self.__size = 0

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    # ---------- 재귀 탐색 도우미: key가 있는 노드를 돌려주고 없으면 None ----------
    def __find(self, node, key):
        if node is None:                       # 기저: 끝까지 내려왔는데 없음
            return None
        if key == node.key:                    # 기저: 찾음
            return node
        if key < node.key:
            return self.__find(node.left, key)
        return self.__find(node.right, key)

    def contains(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        return self.__find(self.__root, key) is not None

    def get(self, key):
        if key is None:
            raise KeyError("Keys cannot be None")
        node = self.__find(self.__root, key)
        return None if node is None else node.value

    # ---------- add: 새 키면 None, 있는 키면 이전 값을 돌려준다 ----------
    def add(self, key, value):
        if key is None:
            raise KeyError("Keys cannot be None")
        if self.__root is None:                # 빈 트리: 루트로 넣는다
            self.__root = BinSearchTree.Node(key, value, None, None, None)
            self.__size += 1
            return None
        return self.__add(self.__root, key, value)

    def __add(self, node, key, value):
        if key == node.key:                    # 기저 1: 이미 있는 키
            old = node.value
            node.value = value
            return old
        if key < node.key:
            if node.left is None:              # 기저 2: 빈 자리를 찾음
                node.left = BinSearchTree.Node(key, value, node, None, None)
                self.__size += 1
                return None
            return self.__add(node.left, key, value)
        if node.right is None:
            node.right = BinSearchTree.Node(key, value, node, None, None)
            self.__size += 1
            return None
        return self.__add(node.right, key, value)

    # ---------- remove: 자식 0~1개면 splice, 2개면 successor와 내용을 바꾼다 ----------
    def __splice(self, node, child):
        if node is self.__root:
            self.__root = child
            parent = None
        else:
            parent = node.parent
            if parent.left is node:
                parent.left = child
            else:
                parent.right = child
        if child is not None:
            child.parent = parent

    def remove(self, key):
        if self.__size == 0:
            raise RuntimeError("The search tree is empty")
        if key is None:
            raise KeyError("Keys cannot be None")
        found = self.__find(self.__root, key)
        if found is None:
            raise KeyError(f"Key {key} does not exist")
        if found.left is None:
            self.__splice(found, found.right)
        elif found.right is None:
            self.__splice(found, found.left)
        else:
            successor = found.right            # 오른쪽 서브트리에서 가장 왼쪽
            while successor.left is not None:
                successor = successor.left
            found.key, successor.key = successor.key, found.key
            found.value, successor.value = successor.value, found.value
            self.__splice(successor, successor.right)
        self.__size -= 1

    def __str__(self):                         # 중위 순회: 키가 오름차순으로 나온다
        items = []

        def visit(node):
            if node is not None:
                visit(node.left)
                items.append(f"{node.key}:{node.value}")
                visit(node.right)

        visit(self.__root)
        return "[" + ", ".join(items) + "]"


def main():
    tree = BinSearchTree()
    for key in [16, 8, 20, 3, 12, 17, 22, 2, 6, 10, 14]:
        tree.add(key, f"v{key}")
    print(tree.size(), tree)
    print(tree.contains(14), tree.contains(15))
    print(tree.get(10), tree.get(99))
    print(tree.add(10, "new"), tree.add(15, "v15"), tree.size())
    tree.remove(6)                             # 잎
    print(tree.size(), tree)
    tree.remove(8)                             # 자식 둘 (3과 12)
    print(tree.size(), tree)
    tree.remove(16)                            # 루트, 자식 둘
    print(tree.size(), tree)
    try:
        tree.remove(99)
    except KeyError as error:
        print("KeyError:", error)
    empty = BinSearchTree()
    print(empty.is_empty(), empty.get(1), empty.contains(1))
    try:
        empty.remove(1)
    except RuntimeError as error:
        print("RuntimeError:", error)


if __name__ == "__main__":
    main()
```

```text
11 [2:v2, 3:v3, 6:v6, 8:v8, 10:v10, 12:v12, 14:v14, 16:v16, 17:v17, 20:v20, 22:v22]
True False
v10 None
v10 None 12
11 [2:v2, 3:v3, 8:v8, 10:new, 12:v12, 14:v14, 15:v15, 16:v16, 17:v17, 20:v20, 22:v22]
10 [2:v2, 3:v3, 10:new, 12:v12, 14:v14, 15:v15, 16:v16, 17:v17, 20:v20, 22:v22]
9 [2:v2, 3:v3, 10:new, 12:v12, 14:v14, 15:v15, 17:v17, 20:v20, 22:v22]
KeyError: 'Key 99 does not exist'
True None False
RuntimeError: The search tree is empty
```

- **재귀 기저 조건 두 개**: `node is None`이면 못 찾음, `key == node.key`이면 찾음. 나머지는 왼쪽·오른쪽으로 내려간다.
- `add`는 빈 자리를 찾으면 `parent`를 같이 넣어 새 노드를 달고 `size`를 올린다. 이미 있는 키는 `size`를 올리지 않는다.
- `remove`는 자식이 둘이면 **successor와 key·value를 교환한 뒤 successor를 splice**한다. successor는 왼쪽 자식이 없으므로 `__splice(successor, successor.right)`로 충분하다.
- 위 출력의 `remove(16)`은 루트를 지우는 경우다. 루트가 바뀔 때 `self.__root`를 갱신하는지는 `__splice`가 책임진다.
- 노트 대조: [Lecture 11](../enai607-lecture11/) 노트의 BST 절.

<a id="top-linreg"></a>

### 3.2 TOP 2 — 선형 회귀: `LinearRegression`을 처음부터, `GradientDescent`는 두 줄 채우기

**근거(추측).** 12강 슬라이드의 `LinearRegression`(데이터 행렬에 1의 열을 붙이고 `np.linalg.solve`)과 `GradientDescent`. 교수님이 12강을 "구현 관점으로 본다"고 했다. 문제 형식(처음부터 쓰기 / 일부 채우기)은 알 수 없어서 **둘을 한 문제로 묶어** 연습한다.

> **Practice statement.** Write and test a Python script with the following two classes. Use NumPy only (no machine learning library).
>
> **Part 1 (from scratch).** Class `LinearRegression` fits a linear model with an intercept. The data matrix `d_mat` has shape `(n, d)`: one row per sample, one column per feature. The response `y_vec` has length `n`.
>
> - The constructor sets `is_fitted` to `False`.
> - `fit(d_mat, y_vec)` augments the data matrix with a column of ones in front, solves the normal equation `(X^T X) w = X^T y` with `np.linalg.solve` and stores the weight vector `w` (the first entry is the intercept). Then it sets `is_fitted` to `True`.
> - `get_params()` returns `w`. `predict(d_mat)` returns the predictions `X w` for a new data matrix. Both raise `RuntimeError` if the model has not been fitted.
>
> **Part 2 (fill in).** In the class `GradientDescent` below, complete the two missing lines in `fit`: the gradient `grad_vec` of the squared error `||y - X w||^2` and the update of the weight vector. The iteration stops when the relative change of `w` is smaller than `tolerance`.
>
> **Part 3.** Generate 20 points `x` between 0 and 10, `y = 3x + 10 + noise` with noise variance 5, using `np.random.seed(0)`. Fit both models, print the parameters with four digits after the decimal point, check that they agree, predict at x = 11 and 12, print the training MSE, and save a figure with the data points and the fitted line.

Part 2에서 주어지는 틀:

```text
import numpy as np


class GradientDescent:

    def __init__(self, tolerance, step_size, max_iter):
        self.is_fitted = False
        self.tolerance = tolerance
        self.step_size = step_size
        self.max_iter = max_iter

    def fit(self, d_mat, y_vec):
        nrows, ncols = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        w_old = np.zeros(ncols + 1)
        iters = 0
        while iters <= self.max_iter:
            iters += 1
            grad_vec = None  # Write your code here.
            w_new = None  # Write your code here.
            rdiff = np.linalg.norm(w_new - w_old) / max(1, np.linalg.norm(w_old))
            if rdiff < self.tolerance:
                break
            w_old = w_new
        if iters > self.max_iter:
            raise RuntimeError("No convergence within the iteration limits.")
        self.w = w_new
        self.is_fitted = True
        self.iters = iters

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError("Model has to be trained first by calling the fit() method")
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError("Model has to be trained first by calling the fit() method")
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w
```

모범 답안(Part 1과 Part 2, Part 3의 테스트까지):

```python
import numpy as np
import matplotlib.pyplot as plt


class LinearRegression:
    """닫힌 형태(normal equation)로 푸는 선형 회귀."""

    def __init__(self):
        self.is_fitted = False

    def fit(self, d_mat, y_vec):
        nrows = d_mat.shape[0]
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))      # 1의 열을 맨 앞에 붙인다
        self.w = np.linalg.solve(x_mat.T @ x_mat, x_mat.T @ y_vec)
        self.is_fitted = True

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError("Model has to be trained first by calling the fit() method")
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError("Model has to be trained first by calling the fit() method")
        nrows = d_mat.shape[0]
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        return x_mat @ self.w


class GradientDescent:
    """경사하강법으로 푸는 선형 회귀. 빈칸은 grad_vec와 w_new 두 줄이다."""

    def __init__(self, tolerance, step_size, max_iter):
        self.is_fitted = False
        self.tolerance = tolerance
        self.step_size = step_size
        self.max_iter = max_iter

    def fit(self, d_mat, y_vec):
        nrows, ncols = d_mat.shape
        x_mat = np.hstack((np.ones((nrows, 1)), d_mat))
        w_old = np.zeros(ncols + 1)
        iters = 0
        while iters <= self.max_iter:
            iters += 1
            grad_vec = -2 * x_mat.T @ (y_vec - x_mat @ w_old)       # 빈칸 1: 기울기
            w_new = w_old - self.step_size * grad_vec               # 빈칸 2: 갱신
            rdiff = np.linalg.norm(w_new - w_old) / max(1, np.linalg.norm(w_old))
            if rdiff < self.tolerance:
                break
            w_old = w_new
        if iters > self.max_iter:
            raise RuntimeError("No convergence within the iteration limits.")
        self.w = w_new
        self.is_fitted = True
        self.iters = iters

    def get_params(self):
        if not self.is_fitted:
            raise RuntimeError("Model has to be trained first by calling the fit() method")
        return self.w

    def predict(self, d_mat):
        if not self.is_fitted:
            raise RuntimeError("Model has to be trained first by calling the fit() method")
        x_mat = np.hstack((np.ones((d_mat.shape[0], 1)), d_mat))
        return x_mat @ self.w


def main():
    np.random.seed(0)
    dlen, a, b = 20, 3, 10
    x_vec = np.linspace(0, 10, dlen)
    d_mat = x_vec.reshape((dlen, 1))
    y_vec = a * x_vec + b + np.sqrt(5) * np.random.randn(dlen)

    exact = LinearRegression()                       # 잡음 없는 y = 3x + 10은 정확히 복원된다
    exact.fit(d_mat, a * x_vec + b)
    print(f"noiseless   : intercept = {exact.get_params()[0]:.4f}, slope = {exact.get_params()[1]:.4f}")

    linreg = LinearRegression()
    try:
        linreg.predict(d_mat)
    except RuntimeError as error:
        print("RuntimeError:", error)
    linreg.fit(d_mat, y_vec)
    w = linreg.get_params()
    print(f"closed form : intercept = {w[0]:.4f}, slope = {w[1]:.4f}")

    gd = GradientDescent(tolerance=1e-10, step_size=1e-4, max_iter=200000)
    gd.fit(d_mat, y_vec)
    w_gd = gd.get_params()
    print(f"gradient descent: intercept = {w_gd[0]:.4f}, slope = {w_gd[1]:.4f}")
    print("same result:", np.allclose(w, w_gd, atol=1e-3))

    new_x = np.array([[11.0], [12.0]])
    print("predict:", np.round(linreg.predict(new_x), 4))
    mse = np.mean((linreg.predict(d_mat) - y_vec) ** 2)
    print(f"training MSE = {mse:.4f}")

    plt.plot(x_vec, y_vec, "o", label="data")
    plt.plot(x_vec, linreg.predict(d_mat), "r--", label="fit")
    plt.title("Linear regression")
    plt.xlabel("x")
    plt.ylabel("y")
    plt.legend()
    plt.grid(True)
    plt.savefig("linreg.png")
    plt.show()


if __name__ == "__main__":
    main()
```

```text
noiseless   : intercept = 10.0000, slope = 3.0000
RuntimeError: Model has to be trained first by calling the fit() method
closed form : intercept = 12.5445, slope = 2.7457
gradient descent: intercept = 12.5445, slope = 2.7457
same result: True
predict: [42.7473 45.493 ]
training MSE = 3.0185
```

- **1의 열**을 맨 앞에 붙인다: `np.hstack((np.ones((nrows, 1)), d_mat))`. 예측할 때도 똑같이 붙인다. 이 줄을 빠뜨리면 절편이 없는 모델이 된다.
- `X.T @ X`의 `@`는 행렬곱이다. `*`는 원소별 곱이라 틀린다.
- 기울기는 `-2 * x_mat.T @ (y_vec - x_mat @ w_old)`, 갱신은 `w_old - step_size * grad_vec`이다. 목적 함수를 평균(`1/n`)으로 정의하면 기울기 계수가 달라지므로 **문제에서 준 정의**를 따른다. (이 줄은 슬라이드 기준이다.)
- 경사하강법이 안 모이면 `step_size`를 줄인다. 이 데이터는 `1e-4`에서 모인다. 너무 크면 값이 커지며 발산한다.
- 잡음이 없는 `y = 3x + 10`은 `10.0000`, `3.0000`이 정확히 나온다. 이 줄을 먼저 확인하면 코드가 맞는지 바로 알 수 있다.
- 노트 대조: [Lecture 12](../enai607-lecture12/) 노트.

<a id="top-heap"></a>

### 3.3a TOP 3a — 최대 힙(우선순위 큐): `__bubble_up`, `__trickle_down`

**근거(추측).** H9.5(재귀 `trickle_down`), H9.1·H9.4(손으로 하는 trickle_down, bubble_up), 9강의 `MaxPriorityQueue`. 슬라이드의 구조(노드에 `key`와 `data`, `get_key` 함수, 부모 `(i-1)//2`)를 그대로 썼다.

> **Practice statement.** The class `MaxPriorityQueue` below stores items in a binary max-heap kept in a list. A node holds a `key` (computed by `get_key`) and the `data` item. Complete the two private methods.
>
> 1. `__bubble_up(ind)`: move the node at index `ind` up toward the root while its key is larger than its parent's key. The parent of index `i` is `(i - 1) // 2`. Use recursion.
> 2. `__trickle_down(ind)`: move the node at index `ind` down while one of its children has a larger key. The children of index `i` are `2*i + 1` and `2*i + 2`; the right child may not exist. Exchange with the **larger** child. Use recursion.
>
> `insert`, `get_max` and `remove_max` are given and call your methods. `remove_max` returns `None` if the queue is empty. Do not use `heapq`, `sort` or `sorted`.

주어지는 틀:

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

    def size(self):
        return self.__size

    def is_empty(self):
        return self.__size == 0

    def __swap(self, i, j):
        self.__heap[i], self.__heap[j] = self.__heap[j], self.__heap[i]

    def __bubble_up(self, ind):
        # Write your code here.
        pass

    def __trickle_down(self, ind):
        # Write your code here.
        pass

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

    def __str__(self):
        return str([node.key for node in self.__heap])


def main():
    pq = MaxPriorityQueue()
    for value in [3, 1, 5, 2, 4, 9, 7]:
        pq.insert(value)
        print(f"insert {value}: {pq}")
    print("max =", pq.get_max(), "size =", pq.size())
    order = []
    while not pq.is_empty():
        order.append(pq.remove_max())
    print(order)
    print(pq.remove_max())

    tasks = MaxPriorityQueue(get_key=lambda t: t[0])
    for task in [(2, "write"), (5, "test"), (1, "sleep"), (4, "deploy")]:
        tasks.insert(task)
    print(tasks.remove_max()[1], tasks.remove_max()[1], tasks.remove_max()[1])


if __name__ == "__main__":
    main()
```

모범 답안:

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

    def __swap(self, i, j):
        self.__heap[i], self.__heap[j] = self.__heap[j], self.__heap[i]

    # 위로 올리기 (재귀): 부모 = (ind - 1) // 2
    def __bubble_up(self, ind):
        if ind == 0:                                   # 기저: 루트
            return
        parent = (ind - 1) // 2
        if self.__heap[parent].key < self.__heap[ind].key:
            self.__swap(parent, ind)
            self.__bubble_up(parent)                   # 부모 자리에서 계속

    # 아래로 내리기 (재귀): 왼쪽 자식 = 2*ind + 1, 오른쪽 = 2*ind + 2
    def __trickle_down(self, ind):
        left = 2 * ind + 1
        if left >= self.__size:                        # 기저: 자식이 없음
            return
        largest = left
        right = left + 1
        if right < self.__size and self.__heap[right].key > self.__heap[left].key:
            largest = right                            # 오른쪽 자식이 있고 더 크다
        if self.__heap[ind].key >= self.__heap[largest].key:
            return                                     # 기저: 힙 조건 만족
        self.__swap(ind, largest)
        self.__trickle_down(largest)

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
        self.__heap[0] = self.__heap[self.__size - 1]  # 마지막 노드를 루트로
        self.__heap.pop()
        self.__size -= 1
        self.__trickle_down(0)
        return node.data

    def __str__(self):
        return str([node.key for node in self.__heap])


def main():
    pq = MaxPriorityQueue()
    for value in [3, 1, 5, 2, 4, 9, 7]:
        pq.insert(value)
        print(f"insert {value}: {pq}")
    print("max =", pq.get_max(), "size =", pq.size())
    order = []
    while not pq.is_empty():
        order.append(pq.remove_max())
    print(order)
    print(pq.remove_max())

    tasks = MaxPriorityQueue(get_key=lambda t: t[0])   # (우선순위, 이름)
    for task in [(2, "write"), (5, "test"), (1, "sleep"), (4, "deploy")]:
        tasks.insert(task)
    print(tasks.remove_max()[1], tasks.remove_max()[1], tasks.remove_max()[1])


if __name__ == "__main__":
    main()
```

```text
insert 3: [3]
insert 1: [3, 1]
insert 5: [5, 1, 3]
insert 2: [5, 2, 3, 1]
insert 4: [5, 4, 3, 1, 2]
insert 9: [9, 4, 5, 1, 2, 3]
insert 7: [9, 4, 7, 1, 2, 3, 5]
max = 9 size = 7
[9, 7, 5, 4, 3, 2, 1]
None
test deploy write
```

- `trickle_down`에서 **오른쪽 자식이 있는지 먼저 확인**한다(`right < size`). 자식이 없는 노드는 `left >= size`로 바로 끝낸다.
- 교환할 때 부모와 **큰 자식**을 바꾼다. 작은 자식과 바꾸면 힙 조건이 깨진다.
- `remove_max`는 마지막 노드를 루트에 올리고 `pop` 한 뒤 `trickle_down(0)`을 부른다. 노드가 1개일 때도 동작하는지 확인한다(마지막 줄 `None`).
- 최소 힙으로 바꾸라는 문제가 나오면 부등호 두 개만 뒤집는다.
- 키가 같은 항목의 나오는 순서는 정해져 있지 않다. 위 테스트는 일부러 키를 다르게 했다.
- 노트 대조: [Lecture 09](../enai607-lecture09/) 노트.

<a id="top-flood"></a>

### 3.3b TOP 3b — flood fill

**근거(추측).** H10.1(flood fill)과 10강의 BFS(큐)·DFS(재귀). 힌트에서 "그래프를 따로 만들지 말고 이웃을 그때그때 계산"하라고 했다.

> **Practice statement.** A pixel map is a list of lists; `pixel_map[x][y]` is the color of the pixel in row `x` and column `y`. Two pixels are connected if they are horizontal or vertical neighbors (not diagonal). Write a function `flood_fill(pixel_map, x, y, color)` that changes the color of the pixel `(x, y)` and of every pixel connected to it through pixels of the **same original color** to `color`. The map is changed in place. Do not build a graph explicitly; compute the neighbors when you need them. If the new color equals the old color, nothing changes.

(숙제 H10.1은 점 `(x, y)`의 의미를 그림으로 보여 준다. 시험에서는 **x가 행인지 열인지** 문제문을 먼저 확인한다.)

주어지는 틀:

```text
from collections import deque


def flood_fill(pixel_map, x, y, color):
    # Write your code here.
    pass


def show(pixel_map):
    for row in pixel_map:
        print(" ".join(str(v) for v in row))


def main():
    pixels = [
        [1, 1, 1, 2, 2],
        [1, 2, 1, 2, 3],
        [1, 2, 2, 2, 3],
        [3, 3, 1, 1, 1],
        [3, 1, 1, 2, 2],
    ]
    flood_fill(pixels, 1, 1, 7)
    show(pixels)
    print()
    flood_fill(pixels, 0, 0, 1)
    flood_fill(pixels, 4, 4, 0)
    show(pixels)


if __name__ == "__main__":
    main()
```

모범 답안:

```python
from collections import deque


def flood_fill(pixel_map, x, y, color):
    """pixel_map[x][y]가 속한 같은 색 영역(상하좌우 연결)을 color로 바꾼다."""
    old = pixel_map[x][y]
    if old == color:                      # 같은 색이면 할 일이 없다 (무한 루프 방지)
        return
    nrows = len(pixel_map)
    ncols = len(pixel_map[0])
    queue = deque([(x, y)])
    pixel_map[x][y] = color               # 큐에 넣을 때 바로 칠해서 '방문 표시'를 겸한다
    while queue:
        cx, cy = queue.popleft()
        for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):   # 이웃은 그때그때 계산
            nx, ny = cx + dx, cy + dy
            if 0 <= nx < nrows and 0 <= ny < ncols and pixel_map[nx][ny] == old:
                pixel_map[nx][ny] = color
                queue.append((nx, ny))


def show(pixel_map):
    for row in pixel_map:
        print(" ".join(str(v) for v in row))


def main():
    pixels = [
        [1, 1, 1, 2, 2],
        [1, 2, 1, 2, 3],
        [1, 2, 2, 2, 3],
        [3, 3, 1, 1, 1],
        [3, 1, 1, 2, 2],
    ]
    flood_fill(pixels, 1, 1, 7)           # 2로 칠해진 (1,1) 영역 -> 7
    show(pixels)
    print()
    flood_fill(pixels, 0, 0, 1)           # 이미 1이므로 변화 없음
    flood_fill(pixels, 4, 4, 0)           # 오른쪽 아래 2 두 칸만
    show(pixels)


if __name__ == "__main__":
    main()
```

```text
1 1 1 7 7
1 7 1 7 3
1 7 7 7 3
3 3 1 1 1
3 1 1 2 2

1 1 1 7 7
1 7 1 7 3
1 7 7 7 3
3 3 1 1 1
3 1 1 0 0
```

- **같은 색이면 바로 끝낸다.** 이 검사가 없으면 칠한 칸을 다시 같은 색으로 보고 무한히 돈다.
- 큐에 넣는 순간 칠하면 방문 표시를 따로 만들 필요가 없다.
- 네 방향은 `((1, 0), (-1, 0), (0, 1), (0, -1))`. 대각선은 연결이 아니다. 위 출력에서 `(4, 4)`의 `2`는 위쪽 영역과 연결되지 않아 따로 바뀌었다.
- 경계 검사(`0 <= nx < nrows`)를 **먼저** 하고 색을 비교한다. 순서를 바꾸면 `IndexError`가 날 수 있다.
- 재귀(DFS)로 써도 되지만 칸이 많으면 재귀 깊이 제한에 걸릴 수 있다. 큐 방식이 안전하다.
- 노트 대조: [Lecture 10](../enai607-lecture10/) 노트.

<a id="spare"></a>

## 4. 예비 문제

TOP 3에서 밀려난 문제들이다. 모두 **추측**이고 근거는 문제마다 적었다. 우선순위는 위에서 아래다.

<a id="spare-slist"></a>

### 4.1 단일 연결 리스트 `remove_back`, `insert`, `append_all`

**근거(추측).** H8.1~H8.3, 8강. Quiz 4가 이중 연결 리스트의 `add_back`을 냈으므로, 반대쪽 구조(단일 리스트)의 숙제 항목이 나올 수 있다.

> **Practice statement.** Complete the methods of the singly-linked list `SLinkedList` (attributes `front`, `back`, `size`). (1) `remove_back()` removes the last node and returns its data; it returns `None` for an empty list. (2) `insert(index, data)` inserts a node so that it will be at position `index`; raise `IndexError` if `index` is not in `0..size`. (3) `append_all(other)` moves all items of `other` to the back of this list in the same order; `other` becomes empty.

주어지는 틀:

```text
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

    def remove_back(self):
        # Write your code here.
        pass

    def insert(self, index, data):
        # Write your code here.
        pass

    def append_all(self, other):
        # Write your code here.
        pass

    def __str__(self):
        items = []
        node = self.__front
        while node is not None:
            items.append(str(node.data))
            node = node.next
        return "[" + ", ".join(items) + "]"


a = SLinkedList()
print(a.remove_back())
for ch in "ABC":
    a.add_back(ch)
print(a, a.size())
print(a.remove_back(), a, a.size())
a.insert(0, "X")
a.insert(2, "Y")
a.insert(a.size(), "Z")
print(a, a.size())
try:
    a.insert(9, "Q")
except IndexError as error:
    print("IndexError:", error)
b = SLinkedList()
b.add_back(1)
print(b.remove_back(), b, b.size())
b.add_back(2)
b.add_back(3)
a.append_all(b)
print(a, a.size(), b, b.size())
```

모범 답안:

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

    # ---------- 아래 세 메서드가 빈칸 ----------
    def remove_back(self):
        if self.__size == 0:
            return None
        if self.__size == 1:                       # 노드가 하나: front도 비워야 한다
            return self.remove_front()
        node = self.__front
        while node.next is not self.__back:        # 끝에서 두 번째 노드까지 이동
            node = node.next
        data = self.__back.data
        node.next = None
        self.__back = node
        self.__size -= 1
        return data

    def insert(self, index, data):
        if index < 0 or index > self.__size:
            raise IndexError("index is out of range")
        if index == 0:
            self.add_front(data)
        elif index == self.__size:
            self.add_back(data)
        else:
            node = self.__front
            for _ in range(index - 1):             # index-1 번째 노드까지 이동
                node = node.next
            node.next = SLinkedList.Node(data, node.next)
            self.__size += 1

    def append_all(self, other):
        while not other.is_empty():
            self.add_back(other.remove_front())

    def __str__(self):
        items = []
        node = self.__front
        while node is not None:
            items.append(str(node.data))
            node = node.next
        return "[" + ", ".join(items) + "]"


a = SLinkedList()
print(a.remove_back())
for ch in "ABC":
    a.add_back(ch)
print(a, a.size())
print(a.remove_back(), a, a.size())
a.insert(0, "X")
a.insert(2, "Y")
a.insert(a.size(), "Z")
print(a, a.size())
try:
    a.insert(9, "Q")
except IndexError as error:
    print("IndexError:", error)
b = SLinkedList()
b.add_back(1)
print(b.remove_back(), b, b.size())
b.add_back(2)                       # 비운 뒤에도 add_back이 정상 동작해야 한다
b.add_back(3)
a.append_all(b)
print(a, a.size(), b, b.size())
```

```text
None
[A, B, C] 3
C [A, B] 2
[X, A, Y, B, Z] 5
IndexError: index is out of range
1 [] 0
[X, A, Y, B, Z, 2, 3] 7 [] 0
```

- `remove_back`은 **끝에서 두 번째 노드**까지 가야 하므로 O(n)이다. 노드가 1개일 때 `front`와 `back`을 모두 `None`으로 만들어야 한다. 여기서는 `remove_front`를 재사용했다.
- `insert`의 경계: `index == 0`은 `add_front`, `index == size`는 `add_back`, 그 외는 `index - 1`번째 노드 뒤에 붙인다.
- 비웠다가 다시 `add_back`을 호출해도 동작하는지(`back`이 `None`으로 돌아갔는지) 테스트한다.

<a id="spare-walk"></a>

### 4.2 길이가 3의 배수인 walk가 있는가

**근거(추측).** H10.2. 10강의 BFS를 변형하는 문제다. 어려운 편이라 앞쪽에 나올 가능성은 낮게 본다.

> **Practice statement.** Given a directed graph as an adjacency list and two vertices `s` and `t`, write `walk_divisible_by_3(adj, s, t)` that returns `True` if there is a walk from `s` to `t` whose length (number of edges) is a positive multiple of 3, and `False` otherwise. A walk may visit the same vertex many times. Example: for the graph in the homework, `s -> w -> y -> x -> s -> w -> t` has length 6.

```python
from collections import deque


def walk_divisible_by_3(adj, s, t):
    """s에서 t로 가는 walk 중 길이(간선 수)가 3의 배수이고 1 이상인 것이 있는가."""
    visited = set()                          # 상태 = (정점, 지금까지 걸음 수 % 3)
    queue = deque([(s, 0)])
    while queue:
        v, r = queue.popleft()
        for w in adj[v]:
            state = (w, (r + 1) % 3)
            if state in visited:
                continue
            if state == (t, 0):              # 걸음 수가 3의 배수인 채로 t에 도착
                return True
            visited.add(state)
            queue.append(state)
    return False


# 정점 번호: s=0, w=1, y=2, x=3, t=4
adj1 = [[1], [2, 4], [3], [0], []]
print(walk_divisible_by_3(adj1, 0, 4))      # s-w-y-x-s-w-t, 길이 6
adj2 = [[1], [2], []]                       # 0 -> 1 -> 2, 길이 2뿐
print(walk_divisible_by_3(adj2, 0, 2))
adj3 = [[1], [0]]                           # 0 <-> 1, 길이 3: 0-1-0-1
print(walk_divisible_by_3(adj3, 0, 1))
print(walk_divisible_by_3(adj3, 0, 0))      # 길이 6: 0-1-0-1-0-1-0
```

```text
True
False
True
True
```

- 정점만 방문 표시를 하면 틀린다. **상태를 `(정점, 걸음 수 % 3)`**로 두고 BFS를 한다. 같은 정점도 나머지가 다르면 다른 상태다.
- 길이가 0인 walk(`s == t`일 때)는 세지 않도록 `(t, 0)`을 시작 상태가 아니라 이웃 확인 단계에서 검사했다. 문제가 길이 0을 허용하는지 확인한다.
- walk(정점 반복 가능)와 path(반복 불가)는 다르다.

<a id="spare-fib"></a>

### 4.3 메모이제이션 피보나치와 빠른 거듭제곱

**근거(추측).** H7.1(메모이제이션), H7.2(빠른 거듭제곱). 7강 재귀의 대표 예제다. 짧아서 큰 문제의 한 부분으로 나올 수도 있다.

> **Practice statement.** (1) Write a recursive `fib(n)` that stores computed values in a dictionary and uses them instead of making a new recursive call (F(0) = 0, F(1) = 1). (2) Write `power_rec(a, n)` and `power_iter(a, n)` that compute a^n for integers with the rule a^0 = 1, a^n = (a^2)^(n // 2) for even n, a * (a^2)^(n // 2) for odd n. Test them.

```python
def fib(n, memo=None):
    if memo is None:
        memo = {0: 0, 1: 1}                  # 기저 값을 딕셔너리에 미리 넣는다
    if n in memo:
        return memo[n]
    memo[n] = fib(n - 1, memo) + fib(n - 2, memo)
    return memo[n]


def power_rec(a, n):
    if n == 0:
        return 1
    half = power_rec(a * a, n // 2)          # (a^2)^(n//2)
    return half if n % 2 == 0 else a * half


def power_iter(a, n):
    result = 1
    while n > 0:
        if n % 2 == 1:                       # n의 현재 이진 자리가 1이면 곱한다
            result *= a
        a *= a
        n //= 2
    return result


print([fib(i) for i in range(10)])
print(fib(50), fib(90))
print(power_rec(5, 17), power_iter(5, 17))
print(power_rec(5, 17) == 5 ** 17, power_iter(2, 100) == 2 ** 100)
print(power_rec(7, 0), power_iter(7, 0), power_iter(3, 1))
```

```text
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
12586269025 2880067194370816120
762939453125 762939453125
True True
1 1 3
```

- 메모 딕셔너리는 인자로 계속 넘기며 재귀한다. 기본값을 `{}`로 두면 호출 사이에 공유되므로 `None`을 기본값으로 쓰고 안에서 만든다.
- 거듭제곱은 곱셈 횟수가 `n`이 아니라 `n`의 비트 수에 비례한다(O(log n)).
- 복잡도를 묻는 말이 있어도 코드 주석에 한 줄만 적으면 된다. 이론 증명은 출제되지 않는다고 했다.

<a id="spare-menu"></a>

### 4.4 클래스 + 딕셔너리 + 파일 메뉴 프로그램

**근거(추측).** 중간 Q3의 변형. 중간 Q3가 가장 큰 문제였으므로 기말에도 "여러 기능을 잇는 프로그램"이 하나 나올 수 있다. 주제는 바뀐다고 가정했다.

> **Practice statement.** Write a program that manages a grade book. Class `Student` has `name` and `score` (0 to 100; raise `ValueError` otherwise). The grade book is a dictionary from the name to the `Student`. The program shows a menu and repeats until the user chooses 6: (1) add a student (a repeated name replaces the old one), (2) remove a student, (3) print all students sorted by name, then the average with two digits after the decimal point and the name of the best student, (4) save to a file, (5) load from a file, (6) quit. Invalid input and missing names/files must print an error message and return to the menu.

```python
class Student:
    def __init__(self, name, score):
        score = float(score)
        if not 0 <= score <= 100:
            raise ValueError("score must be between 0 and 100")
        self.name = name
        self.score = score

    def __str__(self):
        return f"{self.name}: {self.score:.1f}"


def add_student(book):
    try:
        name = input("Name?\n")
        score = float(input(f"Score of {name}?\n"))
        book[name] = Student(name, score)       # 같은 이름이면 덮어쓴다
    except ValueError as exc:
        print(f"Error: {exc}")
    else:
        print(f"Added. {len(book)} students.")


def remove_student(book):
    name = input("Name to remove?\n")
    try:
        del book[name]
    except KeyError:
        print(f"Error: no student named {name}")
    else:
        print(f"Removed {name}.")


def show_report(book):
    if not book:
        print("No students.")
        return
    for name in sorted(book):                   # 이름순 출력
        print(book[name])
    scores = [s.score for s in book.values()]
    print(f"average = {sum(scores) / len(scores):.2f}")
    best = max(book.values(), key=lambda s: s.score)
    print(f"best = {best.name}")


def save_book(book):
    filename = input("File name?\n")
    try:
        with open(filename, "wt") as f:
            for name in sorted(book):
                f.write(f"{name},{book[name].score}\n")
    except OSError as exc:
        print(f"Error: {exc}")
    else:
        print(f"Saved {len(book)} students.")


def load_book():
    filename = input("File name?\n")
    book = {}
    try:
        with open(filename, "rt") as f:
            for line in f:
                if line.strip():
                    name, score = line.strip().split(",")
                    book[name] = Student(name, score)
    except (OSError, ValueError) as exc:
        print(f"Error: {exc}")
        return {}
    print(f"Loaded {len(book)} students.")
    return book


def main():
    book = {}
    while True:
        try:
            choice = int(input("1 add, 2 remove, 3 report, 4 save, 5 load, 6 quit\n"))
        except ValueError:
            print("Error: enter an integer 1-6")
            continue
        if choice == 1:
            add_student(book)
        elif choice == 2:
            remove_student(book)
        elif choice == 3:
            show_report(book)
        elif choice == 4:
            save_book(book)
        elif choice == 5:
            book = load_book()
        elif choice == 6:
            print("Bye.")
            return
        else:
            print("Error: enter an integer 1-6")


if __name__ == "__main__":
    main()
```

입력:

```text
3
1
Kim
88.5
1
Lee
abc
1
Lee
130
1
Lee
72
1
Park
95
3
2
Choi
2
Lee
4
grades.txt
5
grades.txt
3
five
6
```

출력(메뉴 줄은 처음 한 번만 보이고 나머지는 생략했다):

```text
1 add, 2 remove, 3 report, 4 save, 5 load, 6 quit
3
No students.
(메뉴 줄 생략)
1
Name?
Kim
Score of Kim?
88.5
Added. 1 students.
(메뉴 줄 생략)
1
Name?
Lee
Score of Lee?
abc
Error: could not convert string to float: 'abc'
(메뉴 줄 생략)
1
Name?
Lee
Score of Lee?
130
Error: score must be between 0 and 100
(메뉴 줄 생략)
1
Name?
Lee
Score of Lee?
72
Added. 2 students.
(메뉴 줄 생략)
1
Name?
Park
Score of Park?
95
Added. 3 students.
(메뉴 줄 생략)
3
Kim: 88.5
Lee: 72.0
Park: 95.0
average = 85.17
best = Park
(메뉴 줄 생략)
2
Name to remove?
Choi
Error: no student named Choi
(메뉴 줄 생략)
2
Name to remove?
Lee
Removed Lee.
(메뉴 줄 생략)
4
File name?
grades.txt
Saved 2 students.
(메뉴 줄 생략)
5
File name?
grades.txt
Loaded 2 students.
(메뉴 줄 생략)
3
Kim: 88.5
Park: 95.0
average = 91.75
best = Park
(메뉴 줄 생략)
five
Error: enter an integer 1-6
(메뉴 줄 생략)
6
Bye.
```

- 구조는 중간 Q3와 같다. `Student` 클래스, 기능별 함수, 메뉴 반복문.
- 점수가 범위를 벗어나면 `Student` 생성자가 `ValueError`를 내고, 호출한 쪽의 `try`에서 잡는다.
- 정렬은 `sorted(book)`(키 정렬), 최댓값은 `max(..., key=lambda s: s.score)`.

<a id="spare-plot"></a>

### 4.5 NumPy 식과 비교 그래프 (중간 Q2 변형)

**근거(추측).** 중간 Q2, H6.1~H6.3. NumPy·Matplotlib는 6강 이후 한 번 시험에 나왔다. 기말은 누적이므로 다시 나올 수 있다. 이번에는 `e^x`로 바꿨다.

> **Practice statement.** The exponential function can be approximated by exp(x) = 1 + x + x^2/2! + x^3/3! + ... Write a function `approx_exp(x, num_terms)` that adds the first `num_terms` terms. Create 100 equally spaced values between -2 and 2. For `num_terms` = 2, 4 and 6, plot `np.exp` and the approximation in one figure (title, axis labels, legend, grid) and save each figure as a PNG file. Print the maximum absolute error for each case with five digits after the decimal point.

```python
import math
import numpy as np
import matplotlib.pyplot as plt


def approx_exp(x, num_terms):
    """e^x의 Taylor 급수 1 + x + x^2/2! + ... 를 num_terms개 항까지 더한다."""
    total = 0.0
    for n in range(num_terms):
        total = total + x ** n / math.factorial(n)   # x가 배열이어도 그대로 동작
    return total


def main():
    xs = np.linspace(-2, 2, 100)
    exact = np.exp(xs)
    for k, num_terms in enumerate([2, 4, 6], start=1):
        approx = approx_exp(xs, num_terms)
        max_err = np.max(np.abs(exact - approx))
        print(f"N = {num_terms}: max error = {max_err:.5f}")
        plt.figure()
        plt.plot(xs, exact, "r-", label="np.exp")
        plt.plot(xs, approx, "b--", label=f"approx_exp (N={num_terms})")
        plt.title(f"np.exp and approx_exp when N = {num_terms}")
        plt.xlabel("x")
        plt.ylabel("exp(x)")
        plt.legend()
        plt.grid(True)
        plt.savefig(f"exp_{k}.png")
        plt.show()
    print(f"approx_exp(1, 10) = {approx_exp(1.0, 10):.6f}, math.e = {math.e:.6f}")


if __name__ == "__main__":
    main()
```

```text
N = 2: max error = 4.38906
N = 4: max error = 1.05572
N = 6: max error = 0.12239
approx_exp(1, 10) = 2.718282, math.e = 2.718282
```

- `x ** n`은 NumPy 배열에도 원소별로 동작하므로 반복문을 `np.linspace` 전체에 한 번에 적용할 수 있다.
- 최대 오차 `np.max(np.abs(exact - approx))`는 그림을 못 보는 환경에서도 검증 수단이 된다.

<a id="spare-func"></a>

### 4.6 리스트를 받는 함수와 형식 출력 (중간 Q1 변형)

**근거(추측).** 중간 Q1 형식(짧은 함수 + 테스트 리스트 + 소수점 형식). 시험의 한 문제는 이렇게 짧을 수도 있다.

> **Practice statement.** Write a function `final_balance(transactions, start=0.0)`. `transactions` is a list of tuples `('deposit', amount)` or `('withdraw', amount)`. Return the final balance. Raise `ValueError` for a negative amount, for an unknown kind, and when a withdrawal is larger than the current balance. In `main()`, test four lists and print each result with two digits after the decimal point; if a `ValueError` occurs, print `Error:` and the message.

```python
def final_balance(transactions, start=0.0):
    """('deposit', 금액) / ('withdraw', 금액) 목록을 처리해 최종 잔액을 돌려준다."""
    balance = start
    for kind, amount in transactions:
        if amount < 0:
            raise ValueError(f"negative amount: {amount}")
        if kind == "deposit":
            balance += amount
        elif kind == "withdraw":
            if amount > balance:
                raise ValueError(f"insufficient funds: {balance:.2f} < {amount:.2f}")
            balance -= amount
        else:
            raise ValueError(f"unknown transaction: {kind}")
    return balance


def main():
    t1 = [("deposit", 100.0), ("withdraw", 30.25), ("deposit", 5.5)]
    t2 = []
    t3 = [("deposit", 10.0), ("withdraw", 20.0)]
    t4 = [("deposit", 10.0), ("transfer", 5.0)]
    for t in (t1, t2, t3, t4):
        try:
            print(f"{final_balance(t):.2f}")
        except ValueError as error:
            print("Error:", error)


if __name__ == "__main__":
    main()
```

```text
75.25
0.00
Error: insufficient funds: 10.00 < 20.00
Error: unknown transaction: transfer
```

- 빈 리스트는 `start`를 그대로 돌려준다(`0.00`).
- `try/except`를 **함수 안이 아니라 호출하는 쪽**에서 하는 것이 시험 문제에 자주 맞는다. 문제문이 어디서 처리하라고 하는지 확인한다.
- `print(f"{value:.2f}")`와 `print(round(value, 2))`는 다르다. 후자는 `75.5`처럼 뒤의 0이 사라져 자리수가 줄어든다.

<a id="checklist"></a>

## 5. 시험장 체크리스트

### 5.1 시간 배분 (150분)

| 시간 | 할 일 |
| --- | --- |
| 0~10분 | 문제 3개를 **끝까지** 읽는다. 쉬운 것부터 순서를 정한다. 코드가 길게 주어지면 이 단계에서 같이 읽는다. |
| 10~55분 | 가장 쉬운 문제 하나를 완성하고 출력까지 확인한다. |
| 55~100분 | 두 번째 문제. |
| 100~135분 | 세 번째 문제. 못 끝내도 부분 점수가 되도록 일부라도 돌아가게 만든다. |
| 135~150분 | 모든 문제의 **출력 형식**을 다시 확인하고, 파일을 저장하고 제출 형식을 확인한다. |

문제마다 40~45분이 한 문제의 상한이다. 막히면 다음 문제로 넘어갔다가 돌아온다. (이 배분은 내 판단이다.)

### 5.2 먼저 돌려 보는 습관

1. 주어진 코드를 **먼저 그대로 실행**한다. 오류 없이 도는 부분과 빈칸을 구분한다.
2. 빈칸 하나를 채울 때마다 실행한다. 한꺼번에 쓰면 오류 위치를 모른다.
3. 테스트 호출이 주어지면 그 출력을 문제의 예시 출력과 한 줄씩 비교한다.
4. 경계 케이스를 직접 넣어 본다: 빈 리스트·빈 트리·원소 1개·없는 키·같은 키 두 번.
5. `print`와 `return`을 구분한다. 문제가 "return"하라고 하면 함수 안에서 출력하지 않는다.

### 5.3 출력 형식 확인

- 소수점 자리수: `f"{x:.5f}"`. `round`와 다르다.
- 대괄호 안 공백, 쉼표 뒤 공백, 대소문자, 마침표를 문제 예시와 한 글자씩 비교한다.
- 메뉴 문구와 오류 메시지는 문제에 있는 그대로 복사해 쓴다.
- 파일을 쓰면 줄 끝 `"\n"`과 구분자(쉼표)를 확인한다.
- 그림은 제목, x·y 축 이름, 범례, 격자를 빠뜨리지 않는다. `savefig`는 `show()` **앞에** 호출한다. 뒤에 부르면 빈 그림이 저장될 수 있다.

### 5.4 부분 점수를 위해

- 완성하지 못해도 **돌아가는 부분은 남긴다.** 에러가 나는 줄은 주석 처리하고 이유를 한 줄 적는다.
- 빈칸 문제에서는 **주어진 코드를 바꾸지 않는다.** 메서드 이름, 인자 순서, 반환값 규칙을 그대로 지킨다.
- 못 푸는 부분이 있어도 나머지 메서드는 돌려 본다. 한 메서드 때문에 전체를 못 돌리는 일이 없게 `pass`를 둔다.
- 모르는 문법은 인터넷으로 확인해도 된다. 코드를 그대로 복사하기보다 문서를 보고 직접 쓴다. AI 도구는 쓰지 않는다.

<a id="template-index"></a>

### 5.5 복사용 코드 틀 색인

시험 때 바로 열어 볼 수 있도록, 틀이 어디에 있는지 정리했다. 단원 노트는 같은 시리즈(ENAI607 Python Programming)에 있다.

| 코드 틀 | 이 글 | 단원 노트 |
| --- | --- | --- |
| 함수, 리스트 순회, 형식 출력 | [2.2](#midterm-q1), [4.6](#spare-func) | [Lecture 01](../enai607-lecture01/)~[03](../enai607-lecture03/) |
| `try/except`, `with open`, 파일 저장·불러오기 | [2.4](#midterm-q3), [4.4](#spare-menu) | [Lecture 04](../enai607-lecture04/) |
| 클래스, 검사, `__str__`, 상속 | [2.4](#midterm-q3) | [Lecture 05](../enai607-lecture05/) |
| NumPy 계산과 Matplotlib 그림 | [2.3](#midterm-q2), [4.5](#spare-plot), [3.2](#top-linreg) | [Lecture 06](../enai607-lecture06/) |
| 재귀, 메모이제이션, 빠른 거듭제곱 | [4.3](#spare-fib) | Lecture 07 노트 (`../enai607-lecture07/`) |
| 단일·이중 연결 리스트 | [2.5](#quiz4), [4.1](#spare-slist) | Lecture 08 노트 (`../enai607-lecture08/`) |
| 최대 힙, 우선순위 큐 | [3.3a](#top-heap) | Lecture 09 노트 (`../enai607-lecture09/`) |
| BFS, flood fill, 상태 BFS | [3.3b](#top-flood), [4.2](#spare-walk) | Lecture 10 노트 (`../enai607-lecture10/`) |
| 이진 탐색 트리 | [3.1](#top-bst) | Lecture 11 노트 (`../enai607-lecture11/`) |
| 선형 회귀, 경사하강법 | [3.2](#top-linreg) | Lecture 12 노트 (`../enai607-lecture12/`) |

한 줄 요약: 형식은 중간고사와 같고, 주변 코드는 준다. 기능은 이미 숙제에서 한 번씩 만든 것이다. **숙제 H7~H11을 한 번씩 직접 구현해 보는 것**이 가장 확실한 준비다.
