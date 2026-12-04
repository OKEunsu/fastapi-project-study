---
title: "SQLModel"
tags:
  - FastAPI
  - python
---

## 선언형

- SQL은 선언형 언어
- 선어형: 어떻게가 아니라 무엇을에 사고 중심을 둔 체계(패러다임)
- 선언형 질의 언어 : SQL
- 선언형 문서 구조 언어: HTML
- 선언형 데이터 흐름 체계: 스프레드시트
- 선언형 관계 기술 언어: 수학 공식

## 절차형, 명령형

- 많은 프로그래밍 언어는 복합 패러다임을 지향하지만, 절차형, 명령형 패러다임이 큰 비중을 차지
- 우리에게 익숙한 사고 체계와 방식
    - 출출한데 간식 먹자 : 행동 중심 사고(명령형/절차형)
    - 배가 고프면 그 상태가 해소된 상태여야 한다 : 선언형 사고

## ORM: 이질적인 패러다임의 대응시키기

- ORM
    - Object 객체
    - Relational 관계
    - Mapping 대응
- 출발점은 Object
    - 객체는 본질적으로 행동 중심적이며, 이는 곧 절차형과 명령형 패러다임
- 도착점은 Mapping
    - 선언형으로 전환하는게 아님.
    - 객체 세계에 관계/선언형을 흡수하는 것이 아니라 얹는 것.

```sql
-- sql
select
	p.name
from
	users u
join
	orders o on u.id = o.user_id
join
	products p on o.product_id = p.id
where u.id = 1;

-- orm
user.orders[0].product.name

1. user 데이터를 가져오고,
2. 그 user의 orders 중 0번 위치의 order를 가져오고
3. 그 order의 product 가져와서
4. product의 name에 접근
```

## SQL (Structured Query Language)

데이터베이스의 데이터를 조작, 관리하는 프로그래밍 언어

```sql
select * from user where id = 1;
```

애플리키에션 코드에서 데이터베이스에 접근하는 로직이 점점 복잡해질수록 SQL과 코드 사이의 전환 비용 증가 그래서 ORM(Object-Relational Mapping) 등장

## ORM (Object-Relational Mapping)

데이터를 저장하고 불러오는 과정에서 SQL을 직접 작성하지 않고도 객체 지향 언어 문법으로 데이터베이스와 상호 작용할 수 있게 해 줍니다.

- Django ORM
- SQLAlchemy

## SQLAlchemy

파이썬에서 사용하는 대표적인 ORM 라이브러리, SQLALchemy는 특정 웹 애플리케이션 서버에 종속되지 않아 여러 프레임워크나 독립 실행형 애플리케이션으로 사용 가능

- 엔진 - 다양한 데이터베이스와 연결
- 세션 - DB 연결 세션 관리

## ORM 흐름도

![](<attachments/SQLModel-image.png>)

## Pydantic

파이썬의 타입 힌트를 적극 활용하여 데이터가 주어졌을 때 해당 데이터가 기대한 형태로 잘 들어왔는지, ㅁ누락된 정보는 없느니, 형식이 올바른지 등을 손쉽게 검증해 주는 데이터 구조체 도구.

```python
from paydantic import BaseModel, EmailStr

class User(BaseModel):
	username: str
	email: EmailStr
	is_host: bool
	
user = User(
	username="hannal",
	email="hannal@puddingcamp.com",
	is_host=true,
)
print(user)

try:
	user = User(
		username="hannal",
		email="invalid-email"
		is_host="넵"
	)
except Exception as e:
	print(e)
```

## SQLModel

![](<attachments/SQLModel-image-1.png>)

Pydantic과 SQLAlchemy를 결합한 ORM이자 데이터 구현체

- Pydantic: 데이터 검증, 스키마 정의, 타입 변환
- SQLAlchemy: 파이썬 객체와 데이터베이스를 연결하여 SQL 없이도 데이터 CRUD가 가능하게 합니다.

```python
from sqlmodel import SQLModel, Field, Boolean # 데이터베이스 테이블 설계와 검증을 동시에 하기 위한 도구
from typing import Optional # 데이터가 비어있을 수도(None) 있음을 명시하기 위한 도구
from datetime import datetime # 날짜와 시간 데이터를 처리하기 위해 가져옴

# SQLModel을 상속받아 실제 DB의 'users' 테이블과 매핑될 클래스 정의
class User(SQLModel, table=True): 
	__tablename__ = "users" # DB에서 실제 테이블 이름을 users로 지정 (명시하지 않으면 클래스명 소문자)
	
	# ID는 자동 생성되므로 기본값은 None, DB에서는 중복 없는 고유 키(PK)로 설정
	id = Optional[int] = Field(default=None, primary_key=True)
	
	# 사용자의 아이디, 문자열 형식이어야 함
	username: str
	
	# 이메일 형식 검증 추가 및 최대 길이를 128자로 제한 (Pydantic의 검증 기능 활용)
	email: EmailStr = Field(max_length=128)
	
  # is_host: bool 이라는 타입 힌트 덕분에 sa_type이 없어도 기본적으로 DB의 Boolean 타입이 됨.
  # 다만, sq_type=Boolean을 명시하면 SQLAlchemy의 타입을 더 확실하게 지정한다는 의미가 있음.
	is_host: bool = Field(default=False, sa_type=Boolean)
```