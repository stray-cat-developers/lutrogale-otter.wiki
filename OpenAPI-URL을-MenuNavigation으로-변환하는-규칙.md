## 기본 구조
URL은 최대 3단계까지 구분되며, 각 단계별로 다음과 같이 분류됩니다:

첫 번째 단계: 카테고리
두 번째 단계: 메뉴
세 번째 단계: 기능

## URL 변환 규칙
URL 분리

URL을 '/' 기준으로 분리
예시: /user/profile/update → user, profile, update

## 메뉴 생성 규칙

각 URL 부분은 새로운 메뉴가 됨
동일한 URL에 여러 HTTP 메서드(GET, POST 등)가 있으면 각각 별도 메뉴로 생성
GET 메서드가 기본이며, 다른 메서드는 추가 메뉴로 생성

메뉴 이름 규칙

형식: [HTTP메서드] 메뉴명
예시: [GET] User, [POST] Update Profile

```
카테고리 (1단계)
    ㄴ 메뉴 (2단계)
        ㄴ 기능 (3단계)
```

실제 예시

URL: /user/profile/update (GET, POST 메서드 있음)
```
- /user (GET) → 카테고리
    - /profile (GET) → 메뉴
        - /update (GET) → 기능
        - /update (POST) → 기능
```