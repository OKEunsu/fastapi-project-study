---
title: "Alembic 데이터베이스 마이그레이션"
tags:
  - FastAPI
  - python
---

# 🛠️ 5.4 데이터베이스 마이그레이션 & Alembic

## 1. 데이터베이스 마이그레이션(Migration)이란?

- **정의**: DB 테이블 구조(스키마)의 변화를 **버전 관리**하는 행위입니다.
- **필요성**:
    - 직접 SQL(DDL)을 작성하는 부담과 실수를 줄임.
    - 팀원 간 DB 상태의 일관성과 안정성을 유지.
- **핵심 이점**:
    - **이력 관리**: 누가 무엇을 바꿨는지 기록.
    - **재현성**: 어떤 환경(개발/운영)에서도 똑같은 DB 구조 구축 가능.
    - **의도 표현**: 변경 과정을 코드로 명확히 명시.

## 2. Alembic: SQLAlchemy의 번역가

- **역할**: **SQLAlchemy/SQLModel 코드**를 DB가 이해하는 **SQL(DDL)**로 번역하여 실행하는 도구입니다.
- **Python과 SQL의 간극 해소**:
    - 복잡한 SQL 지식이 없어도 Python 코드로 DB 구조 변경 가능.
    - RDBMS(PostgreSQL, SQLite 등)마다 다른 문법을 Alembic이 대신 처리.
    - **자동화**: `SQLModel 코드 ↔ Alembic 코드 ↔ SQL(DDL)` 흐름의 상당 부분을 자동화.

## 3. 마이그레이션 스크립트와 버전 관리

- **스크립트**: `versions/` 디렉터리에 생성되는 파이썬 파일로, 실제 DB 반영 전의 **작업 지시서** 역할을 합니다.
- **버전 체계**:
    - **Base**: 모든 마이그레이션이 시작되는 초기 지점.
    - **Head**: 현재 가장 최신 상태의 버전.
- **이동 (오르내리기)**:
    - **Upgrade**: 상위 버전(최신)으로 이동하여 변경 사항 반영.
    - **Downgrade**: 이전 버전으로 되돌리기 (**주의**: 스키마 구조는 되돌려도 데이터는 복구되지 않음).

## 4. 핵심 기능: MetaData와 Autogenerate

- **MetaData**: Python 코드 내에 정의된 **DB 설계도의 원본 데이터**입니다.
- **Autogenerate**:
    - **원리**: `현재 코드의 설계도(MetaData)` vs `실제 DB의 현재 상태`를 비교.
    - **장점**: 개발자가 직접 수정 코드를 짤 필요 없이, Alembic이 바뀐 부분만 골라 스크립트를 생성.

## ⚠️ Alembic 실습 주의사항 (Troubleshooting)

### "스크립트 파일은 생겼는데 내용이 비어있다면? (No change detected)"

- **원인**: SQLAlchemy(SQLModel) **MetaData에 모델이 등록되지 않았을 가능성**이 99%입니다.
- **해결**:
    - 단순히 모델 클래스를 정의만 해서는 안 됨.
    - 해당 모델이 포함된 Python 모듈을 `import`하여 **메모리에 적재**시켜야 Alembic이 인식할 수 있음.
    - **실전**: `alembic/env.py` 파일 내에서 우리가 만든 모델 파일들을 명시적으로 불러와야 함.

## 📝 마이그레이션 실행 3단계 (Command)

1. **감지 & 생성**: `alembic revision --autogenerate -m "메시지"`
2. **검토**: 생성된 `versions/` 내 파이썬 파일 내용 확인.
3. **반영**: `alembic upgrade head`

---

### 💡 주석 공부법 한 줄 요약

> "Alembic은 Git이 소스 코드를 관리하듯, DB의 구조를 버전 별로 관리하며 설계도(Python)를 실제 건물(DB)로 지어주는 자동 빌더이다."
> 

```python
poetry add alembic greenlet
alembic init alembic
```

- alembic 디렉터리 생성, alembic.ini
- alembic.ini: Alembic 설정 파일로, 데이터베이스 접속 정보나 Alembic 환경 설정 등을 기술
- alembic 디렉터리: Alembic 관련 스크립트와 설정 파일을 저장하는 디렉터리
- env.py: Alembic 환경 설정 스크립트로, 마이그레이션을 할 때 데이터베이스 연결 및 메타데이터 로딩 로직을 포함
- versions: 마이그레이션 버젼 스크립트가 저장되는 디렉터리

## Alembic 설정하기

```python
prepend_sys_path = .
```

내비게이션에 내 현재 위치를 출발지로 설정하기

Alembic이 내가 만든 모델 코드를 인식할 수 있도록, 프로젝트 루트 경로를 파이썬 검색 경로에 강제로 등록하는 옵션

```python
# sqlalchemy.url = driver://user:pass@localhost/dbname
```

alembic.ini 파일에 있는 DSN을 사용하지 않습니다.

이유는 [db.py](http://db.py) 파일에서 데이터베이스 엔진을 생성해야 하는데, DSN이 두 군데가 되면 사람이 실수할 가능성이 크기 때문에 정보 원천을 하나로 유지하기 위해서입니다.