<div align="center">

# 공학용 계산기

CASIO 공학용 계산기 UI를 참고해 만든 **Python 데스크톱 계산기**

`Python` · `Flet`

<img src="images/screenshot_result.png" alt="계산 결과" width="260" />

</div>

---

## 1. 프로젝트 개요

- **배경:** CASIO 공학용 계산기 UI를 Python으로 직접 구현
- **목표:** 삼각·로그·팩토리얼 등 공학 함수, 수식 편집, 오류 메시지를 갖춘 계산기
- **기간:** 2026.06.04
- **규모:** 단일 파일 / 함수 20종 / 오류 메시지 4종

| 영역 | 기술 | 사용 이유 |
| --- | --- | --- |
| GUI | Flet | Flutter 기반 크로스플랫폼, Python에서 직접 위젯 구성 |
| 수식 계산 | Python `eval` + 표준 라이브러리 | 추가 패키지 없이 수식 평가, `__builtins__` 제거로 실행 범위 제한 |

---

## 2. 주요 화면

| 시작 화면 | 계산 결과 |
| --- | --- |
| <img src="images/screenshot.png" width="100%" alt="시작 화면"> | <img src="images/screenshot_result.png" width="100%" alt="계산 결과"> |

| 괄호 오류 1 | 괄호 오류 2 |
| --- | --- |
| <img src="images/screenshot_error1.png" width="100%" alt="괄호 오류 1"> | <img src="images/screenshot_error2.png" width="100%" alt="괄호 오류 2"> |

---

## 3. 주요 기능

### 3-1. 연산
- 사칙연산, 괄호, 거듭제곱(`^`), 루트, 상용로그(`log`), 자연로그(`ln`)
- 팩토리얼(`n!`), eˣ, ×10ˣ, Abs, %, π

### 3-2. 삼각·쌍곡선 함수
- SHIFT로 역삼각함수 전환, hyp로 쌍곡선함수 전환

### 3-3. 수식 편집
- 방향키로 커서 이동 후 중간 수정, DEL, AC
- 커서 위치 기준 문자열 슬라이싱으로 줄 편집기 구현

### 3-4. 기록과 메모리
- 위·아래 방향키로 이전 계산식 탐색
- M+, RCL, Ans 메모리 기능

---

## 4. 문제 해결 경험

### 1) eval 임의 코드 실행 위험

- **문제:** 사용자 수식에 `eval`을 그대로 적용하면 임의 코드 실행 가능
- **원인 분석:** `eval`은 기본적으로 모든 내장 함수에 접근 가능
- **해결:** `{"__builtins__": {}}` 로 내장 함수 차단, 허용 함수만 담은 `SAFE_FUNCTIONS` 딕셔너리만 전달
- **결과:** 삼각·로그 등 허용 함수 외 실행 차단

<details>
<summary>코드: SAFE_FUNCTIONS와 eval 범위 제한</summary>

<br />

```python
SAFE_FUNCTIONS = {
    'sin':  lambda x: math.sin(math.radians(x)),
    'log':  math.log10,
    'sqrt': math.sqrt,
    # ...
}

result = eval(processed, {"__builtins__": {}}, SAFE_FUNCTIONS)
```

</details>

### 2) 화면 기호 → Python 문법 변환

- **문제:** 화면 수식(`2^3×sin(30)`)을 Python이 바로 계산할 수 없음
- **원인 분석:** `^`, `×`, `n!` 등이 Python 문법과 다름
- **해결:** `preprocess` 함수로 기호 치환 (`^`→`**`, `×`→`*`, `5!`→`factorial(5)`)
- **결과:** 사용자 입력 그대로 화면에 표시하면서 내부에서 Python 문법으로 변환

### 3) 오류 메시지 세분화

- **문제:** 단순 `except`만으로는 "오류"만 표시, 사용자가 원인 파악 불가
- **원인 분석:** 괄호 불일치, 0 나누기, 음수 루트 등 오류 종류가 다양
- **해결:** `eval` 전에 괄호 검사 선행, 예외 종류별(`ZeroDivisionError`, `SyntaxError` 등) 메시지 분기
- **결과:** 오류 종류에 맞는 메시지 표시

---

## 5. 한계와 개선 방향

- **단일 파일:** 수식 처리·UI·상태가 한 파일에 혼재, 모듈 분리로 개선 가능
- **각도 단위 고정:** degree 고정, rad/deg 전환 미지원
- **웹 배포 미구성:** Flet 웹 배포 가능하나 현재 로컬 실행만

---

<details>
<summary><b>실행 방법과 파일 구조</b></summary>

<br />

Python 3.x, Flet 0.80.0 이상.

```bash
pip install flet
python engineering_calculator.py
```

```
engineering_calculator/
├── engineering_calculator.py   # 수식 전처리, 계산, UI 전체
├── images/                     # README 스크린샷
└── README.md
```

</details>

---

## 6. 프로젝트를 통해 얻은 경험

- **수식 전처리:** 사용자 입력 기호를 Python 문법으로 치환하는 파이프라인 설계
- **eval 보안:** `__builtins__` 제거 + 허용 함수만 전달해 실행 범위 제한
- **오류 처리:** 예외 종류별 메시지 분기, 괄호 검사를 `eval` 이전에 선행
