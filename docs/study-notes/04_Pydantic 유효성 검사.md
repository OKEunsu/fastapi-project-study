---
title: "Pydantic 유효성 검사"
tags:
  - FastAPI
  - python
---

## 유효성 검사 수준

- 필드 수준 유효성 검사
- 모델 수준 유효성 검사

Pydantic에서 유효성 검사(Validation)는 크게 필드 수준(Field-level)과 **모델 수준(Model-level)** 두 가지로 나뉩니다. 이 둘의 핵심적인 차이는 "어느 정도의 범위를 한 번에 검사하느냐"와 "언제 실행되느냐"에 있습니다.

이해하기 쉽게 표와 예시로 정리해 드릴게요.

| **구분** | **필드 수준 유효성 검사 (@field_validator)** | **모델 수준 유효성 검사 (@model_validator)** |
| --- | --- | --- |
| **검사 범위** | **특정 하나의 필드**만 검사 | **모델 전체(모든 필드)**를 검사 |
| **전달 인자** | 해당 필드의 **값(value)** | 모델 데이터 전체 (**dict** 또는 **객체**) |
| **주요 목적** | 이메일 형식, 비밀번호 길이 등 단일 값 체크 | **필드 간의 관계** 비교 (예: 비밀번호 일치 확인) |
| **유연성** | 특정 필드에 집중되어 있어 단순함 | 데이터 전처리나 여러 필드 조합 검사에 강력함 |

### 2. 필드 수준 유효성 검사 (Field-level)

특정 필드 하나하나를 꼼꼼하게 검사할 때 사용합니다.

- **특징:** Pydantic이 기본적으로 제공하는 타입 검사(int인지 str인지 등)가 끝난 후에 실행됩니다.
- **예시:** "사용자 아이디에는 특수문자가 들어가면 안 된다."

```python
from pydantic import BaseModel, field_validator

class User(BaseModel):
username: str
	
	@field_validator("username")
	@classmethod
	def validate_username(cls, v: str):
	    if " " in v:
	        raise ValueError("공백을 포함할 수 없습니다.")
	    return v
```

### 3. 모델 수준 유효성 검사 (Model-level)

여러 필드를 동시에 고려해야 하거나, 모델 생성 전후의 전체 흐름을 제어할 때 사용합니다.

- **특징:** `mode="before"`(검사 전)와 `mode="after"`(검사 후) 옵션을 통해 실행 시점을 정할 수 있습니다.
- **예시:** "비밀번호와 비밀번호 확인 필드가 서로 일치하는지 확인해야 한다."

```python
from pydantic import BaseModel, model_validator

class Signup(BaseModel):
password: str
confirm_password: str
	@model_validator(mode="after")
	def check_passwords_match(self):
	    # self를 통해 모든 필드에 접근 가능
	    if self.password != self.confirm_password:
	        raise ValueError("비밀번호가 일치하지 않습니다.")
	    return self
```

### 4. 검사 실행 순서 (Lifecycle)

데이터가 들어와서 모델 인스턴스가 생성되기까지의 과정은 다음과 같습니다.

1. **`@model_validator(mode="before")`**: 데이터가 들어오자마자 가장 먼저 실행 (주로 데이터 가공/기본값 생성).
2. **기본 타입 검사**: 각 필드가 선언된 타입(str, int 등)에 맞는지 확인.
3. **`@field_validator`**: 개별 필드들에 대한 상세 검사 실행.
4. **`@model_validator(mode="after")`**: 모든 필드 검사가 끝난 후, 최종적으로 필드 간의 논리 관계 확인.