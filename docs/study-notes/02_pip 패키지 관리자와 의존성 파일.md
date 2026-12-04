---
title: "pip 패키지 관리자와 의존성 파일"
tags:
  - FastAPI
  - python
---

메모: poetry 사용법

## 패키지 관리자: pip

소프트웨어 패키지를 설치하고, 업데이트하고, 삭제하는 데 사용하는 도구

pip 사용 방법

> pip install 패키지 이름: 패키지 설치
pip uninstall 패키지 이름: 설치한 패키지 삭제
pip list: 현재 설치된 패키지 목록 출력
> 

의존성 파일

> pip freeze: pip list 파일 동결
pip freeze > requirements.txt: 의존성 파일 생성
pip install -r requirements.txt: 의존성 파일 패키지 설치
> 

## 패키지 관리자: Poetry

```jsx
pip install poetry
```

```jsx
poetry init
```

프로젝트 초기화 명령어: init

파이썬 프로젝트 표준 설정 파일: pyproject.toml

프로젝트의 전체적인 메타데이터와 설치된 패키지 목록을 담는 핵심 파일

### 패키지 추가하기: add

pip install 명령어에 해당

```jsx
poetry add <패키지명>
```

### 패키지 제거하기: remove

```jsx
poetry remove <패키지명>
```

### 프로젝트 패키지 설치하기: install

```jsx
poetry install
```