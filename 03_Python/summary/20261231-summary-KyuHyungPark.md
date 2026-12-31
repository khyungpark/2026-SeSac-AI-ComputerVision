# Python 프로그래밍 및 데이터 처리 기초

## Day 07. Python 데코레이터와 클래스 (2026-12-31)

### 오늘 배운 내용

- **데코레이터(Day 6 이어서)** 원래 함수는 그대로 두고 앞뒤에 기능을 덧붙이기, `@이름`으로 붙이기
- **객체와 클래스** 데이터와 기능을 하나로 묶기, 클래스(설계도)로 객체(실제 대상) 만들기
- **생성자 `__init__`** 객체를 만들 때 자동으로 실행되어 처음 속성을 정하기
- **`self`** 메서드를 실행하는 그 객체 자신
- **속성의 종류** 클래스 속성과 인스턴스 속성
- **메서드의 종류** 인스턴스 메서드, 클래스 메서드, 정적 메서드

### 핵심 개념

**데코레이터 한 줄 정리**

- **`greet`와 `greet()`**: 괄호가 없으면 함수 자체, 괄호가 있으면 실행이다
- **데코레이터**: 함수를 받아서 기능을 덧붙인 새 함수를 돌려주는 함수
- **`@timer`**: 함수 위에 붙이면 `greet = timer(greet)`와 같은 뜻이다

```python
import time

def timer(func):                 # 꾸밀 함수를 받는다
    def wrapper():               # 기능을 덧붙인 새 함수
        start = time.time()
        func()                   # 원래 함수 실행
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")
    return wrapper               # 괄호 없이 함수 자체를 돌려준다

@timer                           # greet = timer(greet) 와 같다
def greet():
    print("안녕하세요!")

greet()                          # 안녕하세요! 출력 후 실행 시간 출력
```

**클래스 용어 정리**

| 용어 | 뜻 | 예 |
|---|---|---|
| 클래스 | 객체를 만드는 설계도 | `class Patient:` |
| 객체 (인스턴스) | 클래스로 만든 실제 대상 | `minjun = Patient(...)` |
| 속성 | 객체가 가진 데이터 | `minjun.name` |
| 메서드 | 클래스 안에 정의한 함수 | `minjun.bmi()` |
| `__init__` | 객체를 만들 때 자동으로 실행되는 메서드 | `def __init__(self, name):` |
| `self` | 메서드를 실행하는 그 객체 자신. 호출할 때는 쓰지 않는다 | `self.name = name` |

**클래스 속성과 인스턴스 속성**

| 구분 | 클래스 속성 | 인스턴스 속성 |
|---|---|---|
| 만드는 위치 | 클래스 안, 메서드 바깥 | 주로 `__init__` 안 |
| 만드는 방법 | `count = 0` | `self.name = name` |
| 특징 | 모든 객체가 함께 쓴다 | 객체마다 따로 가진다 |

**메서드 3종류**

| 종류 | 표시 | 첫 번째 매개변수 | 언제 쓰나 |
|---|---|---|---|
| 인스턴스 메서드 | 없음 | `self` | 객체마다 다른 데이터를 쓸 때 |
| 클래스 메서드 | `@classmethod` | `cls` | 클래스 전체와 관련된 일을 할 때 |
| 정적 메서드 | `@staticmethod` | 없음 | 객체의 데이터가 필요 없을 때 |

```python
class BloodPressure:
    count = 0                                # 클래스 속성

    def __init__(self, patient_id, sbp, dbp):
        self.patient_id = patient_id         # 인스턴스 속성
        self.sbp = sbp
        self.dbp = dbp
        BloodPressure.count += 1

    def level(self):                         # 인스턴스 메서드
        if self.sbp >= 140 or self.dbp >= 90:
            return "고혈압"
        if self.sbp >= 120 or self.dbp >= 80:
            return "주의"
        return "정상"

    @classmethod
    def total_count(cls):                    # 클래스 메서드
        return cls.count

    @staticmethod
    def is_valid(sbp, dbp):                  # 정적 메서드
        return sbp > dbp and dbp >= 40 and sbp <= 250

bp = BloodPressure("P001", 148, 94)
print(bp.level())                            # 고혈압
print(BloodPressure.total_count())           # 1
print(BloodPressure.is_valid(94, 148))       # False
```

### 실습 내용

- **실습 7-1 클래스와 객체**: 빈 `Animal` 클래스로 객체 두 개를 만들고, `type()`과 `is`로 서로 다른 객체인지 확인했다.
- **실습 7-2 `__init__`과 `self`**: 이름, 나이, 종류를 저장하고 기본값을 넣은 `Animal` 클래스를 만들었다.
- **실습 7-3 클래스 속성과 인스턴스 속성**: 등록된 동물 수를 세고, 클래스와 객체로 각각 병원 이름을 바꾸어 결과를 비교했다.
- **실습 7-4 메서드 3종류**: 사람 나이로 바꾸기, 전체 동물 수 확인, 올바른 나이인지 확인하는 메서드를 만들었다.
- **종합 실습 / 과제 7-1 환자 클래스**: BMI 계산, 미성년자 확인, 환자 정보 요약 기능이 있는 `Patient` 클래스를 만들었다.
- **과제 7-2 복용 약 관리**: 알레르기 약과 이미 먹는 약이 추가되지 않게 막는 `MedicationRecord` 클래스를 만들었다.
- **과제 7-3 혈압 측정 기록**: 메서드 3종류를 모두 쓰는 `BloodPressure` 클래스를 만들었다.
- **과제 7-4 의원 클래스**: `Patient` 객체를 리스트에 담아 접수, 호출, 진료 현황을 관리하는 `Clinic` 클래스를 만들었다.

### 새롭게 알게 된 점

- 지금까지 써 온 숫자, 문자열, 리스트, 딕셔너리도 모두 클래스로 만든 객체이다. `type(1)`은 `<class 'int'>`이다.
- `Animal.clinic`을 바꾸면 모든 객체에 반영되지만, `dog1.clinic`에 값을 넣으면 `dog1`에만 새 속성이 생긴다.
- 같은 객체의 다른 메서드를 부를 때도 `self.bmi()`처럼 `self.`을 붙인다.
- 객체도 리스트에 담을 수 있고, `for`문으로 꺼내서 `p.summary()`처럼 메서드를 바로 쓸 수 있다.
- `@classmethod`와 `@staticmethod`도 데코레이터이다.

### 어려웠던 점

- 전체적으로 객체에 대한 개념을 이해하는 데 어려움이 있었다.
- `bmi()`에서 `self.weight_kg`가 아니라 `weight_kg`라고 써서 `NameError`가 났다.
  → `__init__`의 매개변수는 그 안에서만 쓸 수 있다. 다른 메서드에서는 `self.`을 붙여 꺼낸다.
- `self.patient_id = id`라고 써서 환자 번호 대신 `<built-in function id>`가 출력되었다.
  → `id`는 Python의 내장 함수 이름이라 에러 없이 실행된다. 매개변수 이름 `patient_id`를 그대로 쓴다.

### 추가로 공부할 내용

- `Patient` 클래스를 정답 없이 처음부터 다시 만들어 보기
- 인스턴스 메서드, 클래스 메서드, 정적 메서드 중 무엇을 써야 하는지 구분하는 연습하기
- `@timer` 데코레이터를 직접 만들어 다른 함수에 붙여 보기
