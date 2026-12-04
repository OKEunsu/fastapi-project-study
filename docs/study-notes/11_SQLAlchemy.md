---
title: "SQLAlchemy"
tags:
  - FastAPI
  - python
---

### SQLAlchemy 엔진 객체 생성

```python
from sqlalchemy import create_engine

# SQLite 메모리 데이터 베이스 예제
engine = create_engine(
	"sqlite+pysqlite:///:memory:",
	echo=True,
	future=True,
)
```

### 비동기 방식 엔진 생성

```python
import asyncio
from sqlalchemy.ext.asyncio import create_async_engine

async def async_main():
	async_engine = create_async_engine(
		"sqlite+aiosqlite:///:memory:",
		echo=True,
	)
```

- DSN(str): URL 형식의 문자열로 연결할 데이터베이스를 가리키는 문자열
- echo(bool): True로 설정하면 실행되는 SQL 질의문을 콘솔에 출력
- pool_size: 기본적으로 유지할 DB 연결 개수(기본값: 5)
- max_overflow: pool_size가 꽉 찼을 때 추가로 허용할 임시 연결 개수(기본값: 10)
- pool_recycle: 연결을 유지할 최대 시간(초)입니다.
- pool_pre_ping: 쿼리를 날리기전에 살아있는지 살짝 찔러보는 ping 기능
- connect_args: 데이터 베이스 드라이버에 직접 전달할 추가 설정

## SQLAlchemy로 세션을 생성하는 방법

세션은 ORM을 사용할 때 핵심이 되는 객체로 데이터베이스와 맺어진 대화 창구이며, 트랜잭션 단위를 나타내는 논리적 연결을 제공.

- 객체 상태 관리: ORM으로 관리하는 개체
- 트랜잭션 관리: 세션 객체는 내부적으로 트랜잭션 관리
    - session.commit()을 호출하면 모든 변경 사항을 데이터베이스에 반영
    - session.rollback()으로 실패하면 이전 상태로 되돌릴 수 있음.
    - 질의문 실행

동기식으로 세션 생성

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(bind=engine, expire_on_commit=False)
session = SessionLocal()
```

- expire_on_commit:
    - 커밋한 뒤에도 데이터를 새로고침(DB 재조회)하지 않고, 지금 들고 있는 값을 그대로 쓰겠다라는 설정
    - 설명: 트랜잭션이 끝난 뒤에도 객체의 데이터를 메모리에 남겨둘지 결정
    - 왜 False 인가?: 비동기 환경에서는 commit 후에 다시 DB에 접근해서 데이터를 읽어오는 것이 까다롭기 때문에 ,성능과 편의를 위해 데이터를 날리지 않고 유지하도록 설정하는 것이 관례

with문을 사용하여 세션을 열고 닫는 컨텍스트 매너저 패턴 활용

```python
from sqlalchemy.orm import sessionmaker

SessionLocal = sessionmaker(bind=engine)

with SessionLocal() as session:
	stmt = select(User).where(User.username == 'puddingcamp')
	result = session.execute(stmt)
	user = result.Scalars().first()
	print(user)
```

비동기식으로 세션 생성

```python
import asyncio
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlalchemy.orm import declarative_base, mapped_column, Mapped, sessionmaker

AsyncSessionLocal = async_sessionmaker(
	bind=async_engine,
	expire_on_commit=False,
)

async with AsyncSessionLocal() as session:
	stmt = select(User).where(User.username == "puddingcamp")
	result = await session.execute(stmt)
	user = result.scalars().frist()
	print(user)
```

- bind(엔진 객체): 세션이 연결할 데이터베이스 엔진 혹은 연결 지정
- expire_on_commit(bool): 커밋한 뒤에도 데이터를 새로고침(DB 재조회) 하지 않고, 지금 들고 있는 값을 그대로 쓰겠다는 설정입니다.
- autoflush(bool): True일 경우 대기중인 변경 사항을 자동으로 데이터베이스로 내보내 데이터베이스 상태와 세션 상태를 동기화

## DB.py

```python
from sqlalchemy.ext.asyncio import (
    create_async_engine,
    async_sessionmaker,
    AsyncSession,
    AsyncEngine,
)

def create_engine(dsn: str):
    return create_async_engine(
        dsn,
        echo=True,
    )
    
def create_session(async_engine: AsyncEngine | None = None):
    if async_engine is None:
        async_engine = create_engine()
    return async_sessionmaker(
        async_engine,
        expire_on_commit=False,
        autoflush=False,
        class_=AsyncSession,
    )
    
async def use_session():
    async with async_session_factory() as session:
        yield session
    
engine = create_engine()

async_session_factory = create_session()
```