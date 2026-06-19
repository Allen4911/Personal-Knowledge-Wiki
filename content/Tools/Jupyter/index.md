---
title: Jupyter
tags:
  - Tool
  - Notebook
  - DataScience
  - Python
draft: false
---

# Jupyter

> 코드·텍스트·시각화를 하나의 문서에서 인터랙티브하게 실행하는 오픈소스 컴퓨팅 환경. 데이터 분석·머신러닝·교육·연구의 표준 도구.

관련 개념: [[LLM]] · [[RAG]] · [[AI Coding Assistant]] · [[VS Code]]

---

## 1. 정의 및 개념

**Jupyter**는 Project Jupyter가 개발한 **인터랙티브 컴퓨팅 환경**이다. 원래 IPython Notebook에서 출발했으며, Julia·Python·R 세 언어의 이니셜을 따 Jupyter로 이름 붙었다. 현재는 40개 이상의 언어를 지원한다.

핵심 아이디어: **문학적 프로그래밍(Literate Programming)** — 코드와 설명·결과물을 하나의 문서로 통합한다.

- 웹 브라우저 기반 인터페이스
- 셀(Cell) 단위 코드 실행
- 실행 결과(텍스트·그래프·테이블·이미지)를 셀 아래에 즉시 표시
- `.ipynb` 포맷(JSON 기반)으로 저장·공유

---

## 2. Jupyter 제품 생태계

| 도구 | 특징 |
|------|------|
| **Jupyter Notebook** | 클래식 단일 문서 인터페이스 |
| **JupyterLab** | 탭·파일 탐색기 포함, 차세대 IDE형 인터페이스 |
| **JupyterHub** | 팀·기관용 멀티유저 서버 |
| **Google Colab** | 구글 클라우드 기반, 무료 GPU, 설치 불필요 |
| **VS Code Notebooks** | [[VS Code]]에서 `.ipynb` 직접 실행 |
| **Kaggle Notebooks** | 데이터 경진대회 플랫폼 내 Jupyter 환경 |

---

## 3. 셀 구조

### 3.1 셀 유형

| 유형 | 내용 | 실행 결과 |
|------|------|-----------|
| **Code** | Python 등 실행 코드 | 출력·그래프·오류 |
| **Markdown** | 텍스트·수식·링크 | 렌더링된 문서 |
| **Raw** | 포맷 변환용 원시 텍스트 | 그대로 표시 |

### 3.2 실행 순서

셀은 순서대로 실행되며 **커널(Kernel) 상태가 유지**된다. 셀을 역순으로 실행하거나 건너뛰면 변수 충돌이 발생할 수 있다.

```python
# 셀 1: 변수 정의
data = [1, 2, 3, 4, 5]

# 셀 2: 사용 (셀 1이 먼저 실행되어야 함)
print(sum(data))  # → 15
```

---

## 4. 주요 단축키

| 동작 | 단축키 |
|------|--------|
| 셀 실행 + 다음 이동 | `Shift+Enter` |
| 셀 실행 (이동 없음) | `Ctrl+Enter` |
| 셀 실행 + 새 셀 추가 | `Alt+Enter` |
| 위에 셀 추가 (명령모드) | `A` |
| 아래에 셀 추가 (명령모드) | `B` |
| 셀 삭제 (명령모드) | `D, D` |
| 셀 유형 Code | `Y` |
| 셀 유형 Markdown | `M` |
| 커널 재시작 | `0, 0` |
| 명령모드 진입 | `Esc` |
| 편집모드 진입 | `Enter` |

---

## 5. 주요 활용 분야

### 5.1 데이터 분석

pandas·NumPy로 데이터를 불러오고, matplotlib·seaborn·plotly로 시각화. 셀 단위 실행으로 중간 결과를 바로 확인하며 분석을 진행한다.

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("data.csv")
df.describe()                     # 기술통계
df["column"].hist(bins=30)        # 분포 시각화
plt.show()
```

### 5.2 머신러닝·딥러닝

scikit-learn·TensorFlow·PyTorch 모델 학습과 실험을 노트북에서 반복적으로 수행. 하이퍼파라미터 조정 결과를 즉시 확인한다.

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
model = RandomForestClassifier(n_estimators=100)
model.fit(X_train, y_train)
print(model.score(X_test, y_test))
```

### 5.3 LLM·RAG 실험

[[LLM]] API 호출, 프롬프트 테스트, [[RAG]] 파이프라인 프로토타이핑에 Jupyter가 널리 사용된다. 셀 단위로 API 응답을 확인하며 빠르게 반복할 수 있다.

```python
from openai import OpenAI
client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "RAG란 무엇인가?"}]
)
print(response.choices[0].message.content)
```

### 5.4 교육·발표

코드와 설명이 함께 있어 강의 자료·튜토리얼·논문 보조 자료로 활용한다. nbconvert로 HTML·PDF·슬라이드로 변환 가능.

### 5.5 프로토타이핑

아이디어를 빠르게 검증하는 스크래치패드. 완성된 코드는 `.py` 모듈로 리팩터링.

---

## 6. 유용한 기능

### 6.1 매직 커맨드

IPython의 특수 명령어로 `%` (라인) 또는 `%%` (셀) 접두사를 사용.

```python
%timeit sum(range(1000))     # 실행 시간 측정
%matplotlib inline           # 그래프 노트북 내 표시
%%time                        # 셀 전체 실행 시간
!ls -la                      # 쉘 명령어 실행
%who                         # 현재 변수 목록
```

### 6.2 Rich Output

```python
from IPython.display import display, HTML, Image

display(HTML("<h2>Rich Output</h2>"))
display(Image("plot.png"))
```

### 6.3 위젯 (ipywidgets)

슬라이더·드롭다운 등 인터랙티브 UI 요소를 노트북에 추가.

```python
import ipywidgets as widgets

slider = widgets.IntSlider(min=0, max=100, value=50)
display(slider)
```

---

## 7. 한계와 주의사항

- **실행 순서 의존성**: 셀을 비순서로 실행하면 재현성 깨질 수 있음 → 항상 "Restart and Run All"로 검증
- **버전 관리 어려움**: `.ipynb`는 JSON이라 git diff가 읽기 어려움 → `nbstripout`으로 출력 제거 후 커밋
- **코드 품질**: 실험용 코드가 프로덕션 코드보다 품질 낮아질 수 있음
- **메모리 누수**: 커널이 변수를 계속 유지하므로 대용량 데이터 시 주의

---

## 참고

- [[LLM]] — Jupyter에서 자주 실험하는 언어 모델 API
- [[RAG]] — Jupyter로 프로토타이핑하는 검색 증강 생성
- [[AI Coding Assistant]] — GitHub Copilot 등 노트북 코딩 지원
- [[VS Code]] — VS Code에서 `.ipynb` 파일 직접 실행 가능
