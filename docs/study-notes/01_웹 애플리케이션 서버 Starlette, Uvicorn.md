---
title: "웹 애플리케이션 서버 Starlette, Uvicorn"
tags:
  - FastAPI
  - python
---

### 1. 한 줄 요약 (콜아웃 블록 활용)

> 💡 FastAPI = Starlette(웹 엔진) + Pydantic(데이터 검증) + @(편의기능)
> 
> - 고성능 비동기 처리를 위해 **ASGI** 표준을 따르며, 실행은 **Uvicorn**이 담당한다.

### 2. 역할 비교표 (데이터베이스 또는 표 기능 활용)

각 구성 요소가 **어느 레벨**에서 일하는지 구분하는 것이 핵심입니다.

| **분류** | **이름** | **레벨** | **주요 역할** |
| --- | --- | --- | --- |
| **서버 (Server)** | **Uvicorn** | 인프라/서버 레벨 | ASGI 서버 구현체. HTTP 요청을 앱으로 전달, 고성능 단일 스레드/프로세스 관리. |
| **엔진 (Toolkit)** | **Starlette** | 프레임워크 기초 | FastAPI의 본체. 비동기 요청 처리, 라우팅, 미들웨어, 웹소켓 등 웹의 기본 기능 담당. |
| **검증 (Validation)** | **Pydantic** | 데이터 레벨 | 파이썬 타입 힌트를 이용한 데이터 검증 및 직렬화. |
| **최종 (Framework)** | **FastAPI** | 애플리케이션 레벨 | Starlette을 확장하여 API 개발에 최적화된 기능(Swagger 자동 생성, 의존성 주입 등) 제공. |

### 3. ASGI 개념 정리

- **ASGI (Asynchronous Server Gateway Interface)**
    - **정의:** 비동기 서버와 애플리케이션 사이의 표준 인터페이스.
    - **특징:** 기존 WSGI와 달리 비동기(`async`) 요청을 처리할 수 있어 고성능 웹 서비스에 적합.