---
title: "자기 자신의 정보를 가져오는 API"
tags:
  - FastAPI
  - python
---

## FastAPI의 의존성 주입이란

객체나 함수에 필요한 외부 자원

데이터베이스 연결, 설정 정보, 인증 토큰 등을 함수 내부에서 직접 생성하거나 관리하지 않고

외부에서 함수 내부로 주입하는 프로그래밍 기법

의존성 주입 기법을 이용하면 외부에 의존하는 결합도를 낮추고, 코드의 재사용성과 유지 보수성을 높이며, 무엇보다도 테스트를 쉽게 만들어 주는 장점있습니다.

### FastAPI가 의존성을 다루는 방식

함수 기반 라우팅 구조를 사용하기 때문에 의존성 주입(DI)을 매우 직관적으로 적용

의존성 주입은 종단점 함수의 인자를 통해 이루어짐. 함수에 필요한 객체를 함수 인자를 사용하여 자료형 각주로 선언하면, 

FastAPI가 해당 인자의 자료형이나 기본값 등 시그니처를 참고하여 일치하는 의존성 함수를 찾아 호출하고, 그 결과 값을 자동으로 주입

### Depends 함수와 객체

```python
async def user_session():
	async with async_session_factory() as session:
		yield session
	
DbSessionDep = Annotated[AsyncSession, Depends(use_session)]
```

```python
@router.post("/login", status_code=status.HTTP_200_OK)
async def login(payload: LoginPayload, session=Depends(use_session))-> JSONResponse:
	stmt = select(User).where(User.username==payload.username)
```

- 함수 인자에 기본값을 지정한 것이기 때문에 API가 아닌 함수로 login()을 사용할 경우 의도치 않은 실수를 할 여지가 있음
- session을 호출할 때 전달하지 않아도 함수의 인자 전달과 관련한 TypeError 예외 오류가 발생하지 않기 때문

### Annotated 활용 이해

이런 단점은 Annotate를 사용하여 해결

```python
async def use_session():
	async with asnyc_session_factory() as session:
		yield session
		
DbSessionDep = Annotated[AsyncSession, Depends(use_session)]

# A. Depends를 기본값으로 직접 사용하여 의존성 힌트를 주는 경우
@router.post("/login", status_code=status.HTTP_200_OK)
async def login(payload: LoginPayload, session=Depends(use_session)) -> JSONResponse:
	stmt = select(User).where(User.username==payload.username)
	
# B. Annotated를 사용하여 자료형 각주로 의존성 힌트를 주는 경우
@router.post("/login", status_code=status.HTTP_200_OK)
async def login(payload: LoginPayload, session: DbSessionDep) -> JSONResponse:
	stmt = select(User).where(User.username==payload.username)
```

### 쿠키와 의존성 주입

```python
from typing import Annotated
from fastapi import FastAPI, Cookie

app = FastAPI()

@router.get("/@me", response_model=UserOut)
async def me(user: auth_token: Annotated[str, Cookie()] -> User:
	# 생략
```

![](<attachments/자기-자신의-정보를-가져오는-API-image.png>)