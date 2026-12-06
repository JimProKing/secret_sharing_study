# [리얼월드 암호학] 손으로 푸는 비밀 분산

> 비밀을 여러 조각으로 나눠, 정해진 수만큼 모여야만 복원되게 한다. 직선과 포물선으로 직접 나누고 합친다.

DAY 14에서는 샤미르 비밀 분산의 결과를 봤다. 여기서는 mod 11의 직선과 포물선으로 조각을 만들고, 조각이 모자랄 때 왜 아무것도 알 수 없는지 직접 확인한다.

Part A만 16진수(XOR)를 쓰고, 나머지는 10진수다.

컴퓨터는 쓰지 않는다. 펜과 종이, 그리고 커닝 페이퍼만 있으면 된다. 장난감 크기로 줄였지만 구조는 진짜 알고리즘과 같다. 아래 그림은 실습지를 위에서부터 차례로 자른 것이다. 실습지를 열어 노란 칸을 채우며 따라오면 된다. 정답은 글 맨 아래에 있다.

- **[▶ 브라우저에서 실습지 열기](https://claude.ai/artifact/2Gsq1D7J4gWaA1thDfQ8yz)** (빈칸에 입력하면 자동 채점)
- **[▶ Colab에서 검산 노트북 실행](https://colab.research.google.com/github/JimProKing/secret_sharing_study/blob/main/practice.ipynb)** (손으로 푼 값을 코드로 확인)
- 깃허브 레포 (인쇄용 `worksheet.html`, 설명서 `guide.md`, 노트북 `practice.ipynb`): https://github.com/JimProKing/secret_sharing_study
- 책: 《리얼월드 암호학》 8.7~8.8절 비밀 관리
- 소요 시간: 약 40분

![비밀 분산 실습지 표제](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/title.png)

## 커닝 페이퍼

계산하는 내내 펴 두는 표다. 실습지 맨 위에 있다.

![커닝 페이퍼: 표기 규칙과 참고표](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/cheatsheet.png)

## Part A. 둘로 쪼개기

가장 단순한 분산이다. 두 조각이 모두 있어야 하고, 하나만으로는 아무것도 알 수 없다.

### 11-1. XOR로 비밀을 둘로 나눈다 `[직접 조작]`

![공정 11-1: XOR로 비밀을 둘로 나눈다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-1.png)

> **왜:** 조각이 하나라도 사라지면 비밀도 사라진다. '세 명 중 아무나 두 명'처럼 만들려면 다른 방법이 필요하다.

## Part B. 샤미르: 세 조각 중 두 개

직선은 두 점으로 정해진다. 비밀을 직선의 y절편에 숨긴다. 모든 계산은 mod 11이다.

### 11-2. 조각을 만든다 `[직접 조작]`

![공정 11-2: 조각을 만든다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-2.png)

### 11-3. 두 조각으로 복원한다 `[직접 조작]`

![공정 11-3: 두 조각으로 복원한다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-3.png)

### 11-4. 조각 하나로는 아무것도 모른다는 것을 확인한다 `[공격자 역할]`

![공정 11-4: 조각 하나로는 아무것도 모른다는 것을 확인한다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-4.png)

> **왜:** 이것이 '정보 이론적으로 안전하다'는 뜻이다. 계산 능력이 무한해도 조각이 모자라면 알 수 없다.

## Part C. 네 조각 중 세 개

포물선은 세 점으로 정해진다. 차수를 올리면 필요한 조각 수가 늘어난다.

### 11-5. 조각을 만든다 `[직접 조작]`

![공정 11-5: 조각을 만든다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-5.png)

### 11-6. 세 조각으로 복원한다 `[직접 조작]`

![공정 11-6: 세 조각으로 복원한다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-6.png)

### 11-7. 문턱을 확인한다 `[확인 문제]`

![공정 11-7: 문턱을 확인한다](https://raw.githubusercontent.com/JimProKing/secret_sharing_study/main/img/step_11-7.png)

> **왜:** 인증 기관의 루트 키, 암호화폐 지갑의 복구 키를 이렇게 나눠 보관한다. 한 명이 배신하거나 조각을 잃어도 버틴다.

## 코드로 검산하기 (주피터 노트북)

손으로 푼 값을 Python으로 확인하고, 글자와 키를 바꿔 가며 실험하는 노트북이다. 실습지의 ①~⑥ 단계를 같은 순서로 출력한다. 실행 결과가 저장되어 있어 깃허브에서 그대로 읽을 수도 있다.

- **[▶ Colab에서 바로 실행](https://colab.research.google.com/github/JimProKing/secret_sharing_study/blob/main/practice.ipynb)**
- [깃허브에서 보기](https://github.com/JimProKing/secret_sharing_study/blob/main/practice.ipynb)

노트북 차례:

- 1. 직선으로 나누고 합치기 (공정 11-2 ~ 11-4)
- 2. 포물선: 네 조각 중 세 개 (공정 11-5 ~ 11-7)
- 3. 진짜 크기: 256비트 키 나누기
- 4. 직접 해 보기

## 장난감과 진짜의 차이

| | 이 실습 (장난감) | 실제 | 같은 점 |
|---|---|---|---|
| 소수 | 11 | 비밀보다 큰 소수 (수백 비트) | 유한체 위의 다항식 |
| 문턱 | 2-of-3, 3-of-4 | 예: 3-of-5 | t − 1차 다항식, 점 t개로 복원 |
| 안전성 | 조각이 모자라면 모든 후보가 가능 | 같음 | 계산 능력과 무관하게 안전 |
| 쓰임 | 숫자 하나 | 루트 키, 지갑 복구, 문턱 서명 | 한 사람에게 전부 맡기지 않는다 |

## 정리

- XOR 분할은 전원이 모여야 한다.
- 샤미르 분산은 n명 중 t명이면 된다. 다항식의 차수가 문턱을 정한다.
- 조각이 t개에 못 미치면 비밀에 대해 아무것도 알 수 없다.

> **함정:** 복원한 키를 한 컴퓨터에 모으는 순간 그곳이 단일 실패점이 된다. 그래서 키를 합치지 않고 연산하는 문턱 서명과 MPC가 나왔다.

---

## 정답

직접 계산한 뒤에 본다. 처음 어긋나는 칸을 찾아 그 칸부터 다시 계산한다.

### 11-1. XOR로 비밀을 둘로 나눈다

| 비밀 | 조각 1 | 조각 2 | 조각 1 ⊕ 조각 2 |
|:-:|:-:|:-:|:-:|
| 4B | A7 | **EC** | **4B** |

**보여야 하는 것:** 조각 2 = `EC`. 03의 일회용 패드와 같은 계산이다. 조각 하나는 완전히 무작위로 보인다.

### 11-2. 조각을 만든다

| x | 1 | 2 | 3 |
|:-:|:-:|:-:|:-:|
| f(x) | **10** | **2** | **5** |

**보여야 하는 것:** 조각 = (1, 10), (2, 2), (3, 5). 세 사람에게 하나씩 준다.

### 11-3. 두 조각으로 복원한다

*모두 mod 11*

| y의 차 | 2의 역수 | 기울기 | 비밀 |
|:-:|:-:|:-:|:-:|
| **6** | **6** | **3** | **7** |

**보여야 하는 것:** 기울기 = `3`, 비밀 = `7`

### 11-4. 조각 하나로는 아무것도 모른다는 것을 확인한다

| 비밀 후보 | 0 | 1 | 2 | 3 | 4 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 맞는 기울기 | **10** | **9** | **8** | **7** | **6** |

**보여야 하는 것:** 어떤 후보든 맞는 기울기가 하나씩 있다. 조각 하나는 비밀 후보를 하나도 지우지 못한다.

### 11-5. 조각을 만든다

| x | 1 | 2 | 3 | 4 |
|:-:|:-:|:-:|:-:|:-:|
| 7 + 2x + 4x² | **13** | **27** | **49** | **79** |
| f(x) = mod 11 | **2** | **5** | **5** | **2** |

**보여야 하는 것:** 조각 = (1, 2), (2, 5), (3, 5), (4, 2)

### 11-6. 세 조각으로 복원한다

| x = 1의 계수 | y1 × 계수1 | y2 × 계수2 | y3 × 계수3 | 합 | 비밀 = mod 11 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **3** | **6** | **40** | **5** | **51** | **7** |

**보여야 하는 것:** 합 = 51, 비밀 = `7`

### 11-7. 문턱을 확인한다

| 질문 | 답 |
|:-:|:-:|
| 두 조각으로 복원되는가? (예/아니오) | **아니오** |
| 3명 문턱에 필요한 차수 | **2** |

**보여야 하는 것:** 두 점을 지나는 포물선은 무수히 많다. 문턱 t에는 t − 1차 다항식을 쓴다.

---

- 브라우저 실습지: [실습지 열기](https://claude.ai/artifact/2Gsq1D7J4gWaA1thDfQ8yz)
- 검산 노트북: [Colab에서 실행](https://colab.research.google.com/github/JimProKing/secret_sharing_study/blob/main/practice.ipynb)
- 실습지, 설명서, 노트북 원본: https://github.com/JimProKing/secret_sharing_study
