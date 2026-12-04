---
title: "pytest의 픽스처"
tags:
  - FastAPI
  - python
---

## pytest의 픽스처 기능을 사용한 테스팅

픽스처는 소프트웨어 테스트나 개발 과정에서 특정 상태나 환경을 미리 설정해 두는 것을 의미합니다. 픽스처를 사용하여 테스트나 개발 작업을 더 안정적이고 예측 가능하게 수행할 수 있습니다.

1. 테스트 준비: 테스트 실행 전에 필요한 객체, 데이터, 환경을 정의
`@pytest.fixture 데코레이터를 함수에 적용하여 픽스처를 정의`
2. 수명 주기 범위 설정: function, class, module, package, session 등으로 지정
3. 테스트 함수에 주입

## 테스트 코드에 픽스처 사용하기

![](<attachments/pytest의-픽스처-image.png>)

## Pytest 픽스처 형식

![](<attachments/pytest의-픽스처-image-1.png>)

## Pytest 픽스처를 테스트 함수에 주입 받기

![](<attachments/pytest의-픽스처-image-2.png>)

```python
import pytest

@pytest.fixture
def fixture_a():
	return 1
	
def test_hello(fixture_a):
	assert fixture_a == 1
```

- `@pytest.fixture`
    - `fixture_a`를 fixture로 등록합니다. pytest가 관리하는 준비된 자원입니다.
- `def test_hello(fixture_a):`
    - 테스트 함수의 파라미터 이름이 `fixture_a` 입니다
- pytest는 테스트 실행 시,
    - 같은 이름의 fixture(`fixture_a`)를 자동으로 찾아
    - 먼저 실행한 뒤
    - 그 반환값을 인자로 주입합니다.
- 결과적으로 `fixture_a` 의 반환값 1이 테스트 함수로 들어옵니다.

- 테스트 코드에서 준비 로직 제거
    - DB 연결, 더미 데이터, 설정값 등을 테스트 본문에서 치우기 위함
- 재사용성
    - 여러 테스트가 같은 준비 로직을 공유
- 가독성
    - 이 테스트는 무엇이 필요한가가 함수 시그니처에 드러남

![](<attachments/pytest의-픽스처-image-3.png>)

## 데이터베이스 세션을 픽스처로 분리

![](<attachments/pytest의-픽스처-image-4.png>)

## pytest 픽스처 수명주기

![](<attachments/pytest의-픽스처-image-5.png>)

### 1) scope 종류와 의미 (중요도순)

- function(기본값)
    - 각 테스트 함수마다 새로 생성 → 즉시 파기
    - 가장 안전하고 예측 가능