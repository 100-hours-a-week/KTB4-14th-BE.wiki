# 인증/사용자 도메인 테크스펙

# 배경 (Background)

AUDIGO는 카카오 OAuth 2.0을 이용해 사용자 로그인을 처리한다.

카카오 OAuth는 사용자가 카카오 계정으로 인증된 사용자인지 확인하기 위한 외부 인증 절차이다. 카카오 인증이 완료된 이후 AUDIGO 서비스 내부의 로그인 상태는 AUDIGO 백엔드가 자체 발급한 Access Token과 Refresh Token으로 관리한다.

카카오에서 발급받은 Access Token은 카카오 사용자 정보 조회에만 사용하며, AUDIGO API 인증에는 사용하지 않는다.

즉, 카카오 로그인은 “사용자 신원 확인”을 담당하고, AUDIGO 서비스 내부의 인증과 세션 유지는 AUDIGO 자체 토큰으로 처리한다.

# 목표 (Objective)

- 카카오 OAuth 2.0 기반 로그인 구현
- 기존 사용자 로그인 및 신규 사용자 생성 처리
- `provider`, `provider_user_id` 기준 사용자 식별
- AUDIGO Access Token / Refresh Token 발급
- Refresh Token의 Redis 기반 유효성 관리
- MySQL 기반 사용자 정보 및 OAuth 계정 정보 관리
- 필요 시 MySQL에 Refresh Token 발급/폐기 이력 저장
- 로그아웃 시 Refresh Token 폐기
- 내 정보 조회 및 닉네임 수정 API 제공
- 인증 실패, 토큰 만료, 사용자 상태 이상 등 예외 조건 정의

# 목표가 아닌 것 (Non-goals) (Optional)

- 자체 이메일/비밀번호 회원가입은 포함하지 않는다.
- 카카오 외 구글, 네이버, 애플 로그인은 초기 범위에 포함하지 않는다.
- 관리자 계정 관리 기능은 포함하지 않는다.
- 사용자 탈퇴 기능은 본 문서의 핵심 범위에서 제외한다.
- Access Token blacklist는 초기 범위에 포함하지 않는다.
- Refresh Token Rotation은 초기 필수 구현이 아니라 보안 강화 고려사항으로 둔다.
- 카카오맵 장소 검색 API 연동은 인증 도메인의 범위에 포함하지 않는다.

# 설계 및 기술 자료 (Architecture and Technical Documentation)

## 1. 인증 흐름

### 카카오 OAuth 로그인 흐름

1. 사용자가 프론트엔드에서 카카오 로그인 버튼을 클릭한다.
2. 카카오 로그인 성공 후 프론트엔드는 `authorization_code`를 받는다.
3. 프론트엔드는 `authorization_code`를 백엔드에 전달한다.
4. 백엔드는 해당 code로 카카오 서버에 카카오 Access Token을 요청한다.
5. 백엔드는 카카오 Access Token으로 카카오 사용자 정보를 조회한다.
6. 백엔드는 `provider = KAKAO`, `provider_user_id` 기준으로 `oauth_accounts`를 조회한다.
7. 기존 OAuth 계정이 있으면 연결된 `users`를 조회한다.
8. 기존 OAuth 계정이 없으면 `users`와 `oauth_accounts`를 생성한다.
9. 백엔드는 AUDIGO Access Token과 Refresh Token을 발급한다.
10. Refresh Token hash를 Redis에 저장한다.
11. 필요 시 Refresh Token 발급 이력을 MySQL에 저장한다.
12. Access Token과 Refresh Token은 HttpOnly Secure Cookie로 내려준다.

### 토큰 구분

| 토큰 | 용도 | 저장 위치 |
|---|---|---|
| 카카오 Access Token | 카카오 사용자 정보 조회 | 저장하지 않음 |
| 카카오 Refresh Token | 사용하지 않음 | 저장하지 않음 |
| AUDIGO Access Token | AUDIGO API 인증 | HttpOnly Secure Cookie |
| AUDIGO Refresh Token | Access Token 재발급 | HttpOnly Secure Cookie + Redis hash |

카카오맵 장소 검색 API는 OAuth Token이 아니라 서버에 저장된 Kakao REST API Key를 사용한다.

---

## 2. API 목록

| 기능 | Method | URL | 설명 |
|---|---|---|---|
| 카카오 OAuth 로그인 | POST | `/users/login` | 카카오 인가 코드로 로그인 처리 |
| Access Token 재발급 | POST | `/users/refresh` | Refresh Token으로 Access Token 재발급 |
| 로그아웃 | POST | `/users/logout` | Refresh Token 폐기 |
| 내 정보 조회 | GET | `/api/users/me` | 현재 로그인한 사용자 정보 조회 |
| 닉네임 수정 | PATCH | `/api/users/me/nickname` | 현재 로그인한 사용자 닉네임 수정 |

---

## 3. 데이터베이스 설계

### users

`users` 테이블은 AUDIGO 서비스 내부 사용자 정보를 저장한다.

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | 사용자 ID |
| nickname | VARCHAR(20) | 사용자 닉네임 |
| profile_image_url | VARCHAR(2048) | 프로필 이미지 URL |
| status | VARCHAR(20) | 회원 상태. 예: ACTIVE, INACTIVE, DELETED |
| created_at | DATETIME | 생성일 |
| updated_at | DATETIME | 수정일 |
| deleted_at | DATETIME | 삭제일 |

### oauth_accounts

`oauth_accounts` 테이블은 외부 OAuth 계정과 AUDIGO 사용자의 연결 정보를 저장한다.

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | OAuth 계정 ID |
| user_id | BIGINT | 사용자 ID |
| provider | VARCHAR(20) | OAuth 제공자. 예: KAKAO |
| provider_user_id | VARCHAR(255) | 소셜 사용자 고유 ID |
| created_at | DATETIME | 연동일 |
| deleted_at | DATETIME | 삭제일 |

### refresh_tokens

`refresh_tokens` 테이블은 Refresh Token의 발급/폐기 이력을 저장한다.

현재 유효한 Refresh Token 검증은 Redis에서 처리한다. MySQL의 `refresh_tokens`는 감사 로그, 디버깅, 이상 로그인 추적, 기기별 로그인 관리가 필요할 때 사용하는 이력 테이블이다.

| 컬럼 | 타입 | 설명 |
|---|---|---|
| id | BIGINT | refresh token 이력 ID |
| user_id | BIGINT | 토큰을 발급받은 사용자 ID |
| token_hash | VARCHAR(128) | refresh token 원문을 SHA-256으로 해시한 값 |
| expires_at | DATETIME | refresh token 만료 시간 |
| revoked_at | DATETIME | 로그아웃 또는 재발급으로 토큰이 폐기된 시간 |
| created_at | DATETIME | refresh token 발급 시간 |

### 테이블 관계

| 관계 | 설명 |
|---|---|
| `users.id = oauth_accounts.user_id` | 사용자와 OAuth 계정 연결 |
| `users.id = refresh_tokens.user_id` | 사용자와 Refresh Token 이력 연결 |
| `provider + provider_user_id` | OAuth 계정 식별 기준 |

---

## 4. Redis 설계

### Refresh Token 저장

| 항목 | 값 |
|---|---|
| Key | `refresh:{user_id}:{token_id}` |
| Value | `hash(refresh_token)` |
| TTL | Refresh Token 만료 시간과 동일 |

Refresh Token 원문은 서버 저장소에 저장하지 않는다.

브라우저의 HttpOnly Secure Cookie에는 Refresh Token 원문이 저장되고, Redis에는 해당 토큰의 hash 값만 저장한다. 재발급 요청 시 서버는 Cookie로 전달된 Refresh Token을 hash 처리한 뒤 Redis에 저장된 hash와 비교한다.

### Redis와 MySQL 역할 분리

| 저장소 | 역할 |
|---|---|
| Redis | 현재 유효한 Refresh Token 관리 |
| MySQL | 사용자 정보, OAuth 계정 정보, Refresh Token 이력 저장 |

Redis는 Refresh Token의 현재 유효성을 빠르게 검증하기 위한 저장소로 사용한다. TTL을 이용해 만료 시간을 자동 관리할 수 있고, 로그아웃 시 key 삭제를 통해 Refresh Token을 즉시 폐기할 수 있다.

MySQL은 사용자 정보와 OAuth 계정 정보를 저장하는 주 저장소로 사용한다. Refresh Token의 발급/폐기 이력을 남길 필요가 있는 경우 MySQL에 로그 형태로 저장한다. 단, Refresh Token 검증 요청마다 MySQL을 조회하지는 않는다.

---

## 5. API 상세 설계

## 5.1 카카오 OAuth 로그인

### API

POST `/users/login`

### Request Body

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| provider | String | Y | OAuth 제공자. 현재는 KAKAO |
| authorization_code | String | Y | 카카오 로그인 후 발급받은 인가 코드 |

### Controller Request DTO

- `OAuthLoginRequest`
- `provider: String`
- `authorizationCode: String`

### 검증

| 구분 | 검증 내용 | 처리 위치 |
|---|---|---|
| 입력값 검증 | `provider`, `authorization_code` 필수 여부 | DTO Bean Validation |
| 지원 provider 검증 | `provider`가 KAKAO인지 확인 | Service |
| 외부 인증 검증 | authorization code가 카카오에서 유효한지 확인 | Kakao OAuth Client |
| 계정 검증 | `provider`, `provider_user_id` 기준 기존 계정 확인 | Service / Repository |

### 유효성 검사

| 조건 | 처리 |
|---|---|
| provider가 null 또는 빈 문자열 | 400 |
| authorization_code가 null 또는 빈 문자열 | 400 |
| provider가 KAKAO가 아님 | 400 |
| 카카오 authorization_code가 만료 또는 유효하지 않음 | 401 |

### 처리 흐름

1. Request Body에서 `provider`, `authorization_code`를 받는다.
2. provider가 KAKAO인지 검증한다.
3. authorization_code로 카카오 Access Token을 요청한다.
4. 카카오 Access Token으로 카카오 사용자 정보를 조회한다.
5. 카카오 응답에서 `provider_user_id`, `nickname`, `profile_image_url`을 추출한다.
6. `oauth_accounts`에서 `provider`, `provider_user_id` 조건으로 조회한다.
7. 기존 계정이 있으면 `users`를 조회한다.
8. 기존 계정이 없으면 `users`를 생성하고 `oauth_accounts`를 생성한다.
9. AUDIGO Access Token과 Refresh Token을 발급한다.
10. Refresh Token hash를 Redis에 저장한다.
11. 필요 시 MySQL에 Refresh Token 발급 이력을 저장한다.
12. Access Token과 Refresh Token을 HttpOnly Secure Cookie로 내려준다.

### Response DTO

- `OAuthLoginResponse`
- `userId`
- `nickname`
- `profileImageUrl`
- `isNewUser`

### Response Body

```json
{
  "message": "login_success",
  "data": {
    "user_id": 1,
    "nickname": "사용자",
    "profile_image_url": "https://...",
    "is_new_user": false
  }
}
```

### 예외 응답

| 상태 코드 | message | 발생 조건 |
|---:|---|---|
| 400 | provider_required | provider가 없을 때 |
| 400 | authorization_code_required | authorization_code가 없을 때 |
| 400 | unsupported_oauth_provider | 지원하지 않는 OAuth 제공자일 때 |
| 401 | oauth_authentication_failed | 카카오 인가 코드가 만료되었거나 유효하지 않을 때 |
| 409 | oauth_account_conflict | 동일 소셜 계정이 다른 사용자에게 연결된 경우 |
| 500 | internal_server_error | 서버 내부 오류 |
| 502 | external_api_error | 카카오 OAuth 서버 응답 오류 |
| 503 | service_unavailable | 인증 서비스 일시 사용 불가 |

---

## 5.2 Access Token 재발급

### API

POST `/users/refresh`

### Request

Refresh Token은 HttpOnly Cookie로 전달된다.  
별도 Request Body는 사용하지 않는다.

### Controller에서 받는 값

| 위치 | 값 |
|---|---|
| Cookie | refresh_token |

### 검증

| 구분 | 검증 내용 | 처리 위치 |
|---|---|---|
| 쿠키 검증 | refresh token Cookie 존재 여부 | Controller / Filter |
| 토큰 검증 | Refresh Token 서명과 만료 시간 확인 | Token Service |
| 저장소 검증 | Redis에 token_id가 존재하는지 확인 | Redis |
| hash 검증 | 요청 token hash와 Redis hash 비교 | Token Service |
| 사용자 검증 | 사용자가 존재하고 ACTIVE 상태인지 확인 | Service / Repository |

### 유효성 검사

| 조건 | 처리 |
|---|---|
| refresh_token Cookie 없음 | 400 |
| Refresh Token 형식 오류 | 401 |
| Refresh Token 만료 | 401 |
| Redis에 token_id 없음 | 401 |
| 요청 token hash와 Redis hash 불일치 | 401 |
| 사용자 상태가 ACTIVE가 아님 | 403 |

### 처리 흐름

1. Cookie에서 Refresh Token을 추출한다.
2. Refresh Token의 서명과 만료 시간을 검증한다.
3. Refresh Token에서 `user_id`, `token_id`를 추출한다.
4. Redis에서 `refresh:{user_id}:{token_id}` 값을 조회한다.
5. 요청 Refresh Token을 hash 처리한다.
6. Redis에 저장된 hash와 비교한다.
7. 사용자를 조회하고 상태가 ACTIVE인지 확인한다.
8. 새 AUDIGO Access Token을 발급한다.
9. Access Token을 HttpOnly Secure Cookie로 내려준다.
10. 필요 시 MySQL에 재발급 이력을 저장한다.

### Response DTO

- `TokenRefreshResponse`
- `accessTokenExpiresIn`

### Response Body

```json
{
  "message": "token_refreshed",
  "data": {
    "access_token_expires_in": 3600
  }
}
```

### 예외 응답

| 상태 코드 | message | 발생 조건 |
|---:|---|---|
| 400 | refresh_token_required | Refresh Token Cookie가 없을 때 |
| 401 | invalid_refresh_token | Refresh Token이 만료되었거나 유효하지 않을 때 |
| 401 | refresh_token_not_found | Redis에 Refresh Token 정보가 없을 때 |
| 401 | user_not_found | 토큰의 user_id에 해당하는 사용자가 없을 때 |
| 403 | user_inactive | 정지 또는 탈퇴 상태 사용자일 때 |
| 409 | refresh_token_reuse_detected | 이미 폐기된 Refresh Token이 재사용된 경우 |
| 500 | internal_server_error | 서버 내부 오류 |
| 503 | service_unavailable | Redis 또는 인증 서비스 사용 불가 |

---

## 5.3 로그아웃

### API

POST `/users/logout`

### Request

Refresh Token은 HttpOnly Cookie로 전달된다.

### 처리 흐름

1. Cookie에서 Refresh Token을 추출한다.
2. Refresh Token에서 `user_id`, `token_id`를 추출한다.
3. Redis에서 `refresh:{user_id}:{token_id}`를 삭제한다.
4. MySQL 이력 테이블을 사용하는 경우 `revoked_at`, `revoke_reason`을 기록한다.
5. Access Token Cookie와 Refresh Token Cookie를 만료 처리한다.

### Response

HTTP 204 No Content

### 예외 응답

| 상태 코드 | message | 발생 조건 |
|---:|---|---|
| 204 | no_content | 로그아웃 성공 |
| 400 | refresh_token_required | Refresh Token이 없을 때 |
| 401 | invalid_refresh_token | Refresh Token이 유효하지 않을 때 |
| 500 | internal_server_error | 서버 내부 오류 |

---

## 5.4 내 정보 조회

### API

GET `/api/users/me`

### Request

인증된 Access Token으로 현재 사용자 정보를 조회한다.

### Controller에서 받는 값

| 위치 | 값 |
|---|---|
| 인증 객체 | user_id |

### 사용 테이블

- `users`
- `oauth_accounts`

### 테이블 조인

`users.id = oauth_accounts.user_id`

### 조회 조건

- `users.id = 인증된 user_id`
- `users.deleted_at IS NULL`
- `oauth_accounts.deleted_at IS NULL`

### 검증

| 구분 | 검증 내용 | 처리 위치 |
|---|---|---|
| 인증 검증 | Access Token 존재 여부 | Security Filter |
| 토큰 검증 | Access Token 서명과 만료 시간 확인 | Token Service |
| 사용자 검증 | 사용자 존재 여부, 삭제 여부, 상태 확인 | Service / Repository |

### 처리 흐름

1. Access Token에서 `user_id`를 추출한다.
2. `users`에서 사용자를 조회한다.
3. `oauth_accounts`와 연결 정보를 조회한다.
4. 사용자 정보를 응답한다.

### Response DTO

- `MyPageResponse`
- `userId`
- `nickname`
- `profileImageUrl`
- `provider`
- `status`

### Response Body

```json
{
  "message": "my_page_found",
  "data": {
    "user_id": 1,
    "nickname": "사용자",
    "profile_image_url": "https://...",
    "provider": "KAKAO",
    "status": "ACTIVE"
  }
}
```

### 예외 응답

| 상태 코드 | message | 발생 조건 |
|---:|---|---|
| 401 | unauthorized | Access Token이 없거나 만료되었을 때 |
| 403 | forbidden | 인증은 되었지만 접근 권한이 제한된 사용자일 때 |
| 404 | user_not_found | 사용자 정보가 존재하지 않을 때 |
| 500 | internal_server_error | 서버 내부 오류 |

---

## 5.5 닉네임 수정

### API

PATCH `/api/users/me/nickname`

### Request Body

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| nickname | String | Y | 변경할 닉네임 |

### Controller Request DTO

- `NicknameUpdateRequest`
- `nickname: String`

### 검증

| 구분 | 검증 내용 | 처리 위치 |
|---|---|---|
| 입력값 검증 | null, blank, 길이, 형식 | DTO Bean Validation |
| 사용자 검증 | 사용자 존재 여부와 ACTIVE 상태 확인 | Service / Repository |
| 중복 검증 | 동일 닉네임 사용 여부 확인 | Service / Repository |

### 유효성 검사

| 조건 | 처리 |
|---|---|
| nickname이 null 또는 빈 문자열 | 400 |
| nickname이 2자 미만 또는 20자 초과 | 422 |
| 이미 사용 중인 닉네임 | 409 |

### 처리 흐름

1. Access Token에서 `user_id`를 추출한다.
2. `users`에서 사용자를 조회한다.
3. 사용자 상태가 ACTIVE인지 확인한다.
4. nickname 길이와 형식을 검증한다.
5. 동일 닉네임 사용자가 있는지 확인한다.
6. `users.nickname`을 수정한다.
7. `updated_at`을 갱신한다.

### Response DTO

- `NicknameUpdateResponse`
- `userId`
- `nickname`

### Response Body

```json
{
  "message": "nickname_updated",
  "data": {
    "user_id": 1,
    "nickname": "새닉네임"
  }
}
```

### 예외 응답

| 상태 코드 | message | 발생 조건 |
|---:|---|---|
| 400 | invalid_request | 요청 형식이 잘못된 경우 |
| 401 | unauthorized | 인증 토큰이 없거나 만료된 경우 |
| 403 | forbidden | 정지 또는 탈퇴한 사용자일 경우 |
| 404 | user_not_found | 사용자 정보가 존재하지 않는 경우 |
| 409 | nickname_duplicated | 이미 사용 중인 닉네임인 경우 |
| 422 | validation_failed | 닉네임 길이 또는 형식 조건을 만족하지 않는 경우 |
| 500 | internal_server_error | 서버 내부 오류 |

---

## 사용 기술 (Optional)

| 기술 | 사용 이유 |
|---|---|
| Spring Boot | REST API 서버 구현 |
| Spring Security | 인증/인가 처리 |
| Bean Validation | DTO 입력값 검증 |
| JWT | AUDIGO Access Token / Refresh Token 발급 |
| MySQL | 사용자 정보, OAuth 계정 정보, 인증 이력 저장 |
| Redis | Refresh Token 유효성 관리 |
| Kakao OAuth 2.0 | 카카오 계정 기반 사용자 인증 |

# 이외 고려사항들 (Other Considerations) (Optional)

## Refresh Token을 사용하는 이유

Access Token은 API 인증에 사용되며 짧은 만료 시간을 가진다. Access Token이 만료될 때마다 사용자가 다시 로그인하면 UX가 나빠지므로, Refresh Token을 이용해 새로운 Access Token을 재발급한다.

## Refresh Token을 Redis에 저장하는 이유

Refresh Token은 만료 시간이 있는 인증 데이터이다. Redis는 TTL을 지원하므로 토큰 만료 시간을 자동으로 관리할 수 있고, 로그아웃 시 key 삭제로 즉시 폐기할 수 있다. 또한 조회 속도가 빠르기 때문에 재발급 요청 검증에 적합하다.

## MySQL을 함께 고려하는 이유

Redis는 현재 유효한 Refresh Token 검증에 적합하지만 장기 이력 관리에는 약하다.

따라서 로그인 이력, 토큰 발급 이력, 폐기 이력, 이상 로그인 추적이 필요한 경우 MySQL에 별도 로그 형태로 저장할 수 있다.

단, MySQL은 Refresh Token 유효성 검증 경로에 포함하지 않는다. 재발급 요청마다 MySQL을 조회하면 DB 부하가 커질 수 있으므로, 현재 유효성 검증은 Redis에서 처리하고 MySQL은 감사 로그와 이력 관리 용도로 사용한다.

## Refresh Token hash 저장

서버 저장소에는 Refresh Token 원문을 저장하지 않고 hash만 저장한다.

브라우저 Cookie에는 Refresh Token 원문이 저장되지만 HttpOnly 속성으로 JavaScript 접근을 차단한다. 서버는 요청으로 받은 Refresh Token을 hash 처리한 뒤 Redis에 저장된 hash와 비교한다.

이렇게 하면 Redis 또는 MySQL 이력 저장소가 유출되더라도 Refresh Token 원문이 직접 노출되지 않는다.

## CSRF 고려

Access Token과 Refresh Token을 HttpOnly Cookie에 저장하면 XSS로 인한 토큰 탈취 위험은 줄일 수 있다.

하지만 Cookie는 요청 시 자동 전송되므로 CSRF 위험을 고려해야 한다.

대응 방안은 다음과 같다.

- `HttpOnly` 설정
- `Secure` 설정
- `SameSite=Lax` 또는 `SameSite=Strict` 설정
- CORS 허용 도메인 제한
- Origin 또는 Referer 검증
- 필요 시 CSRF Token 적용

## Refresh Token Rotation 고려

Refresh Token Rotation은 Access Token 재발급 시 기존 Refresh Token을 폐기하고 새로운 Refresh Token을 발급하는 방식이다.

장점은 탈취된 Refresh Token의 재사용을 탐지할 수 있다는 점이다. 단점은 여러 브라우저 탭에서 동시에 재발급 요청이 발생할 경우 race condition이 생길 수 있고, 네트워크 오류 시 서버와 클라이언트의 토큰 상태가 어긋날 수 있다는 점이다.

따라서 초기 구현에서는 Redis 기반 Refresh Token 유효성 관리와 로그아웃 시 폐기를 우선 적용하고, 보안 강화 단계에서 RTR 도입을 검토한다.

# 함께 논의하고 싶은 내용 (Open Questions) (Optional)

- Access Token도 HttpOnly Cookie에 저장할지, 메모리에 저장하고 Authorization Header로 보낼지 결정이 필요하다.
- Refresh Token Rotation을 초기 구현에 포함할지 결정이 필요하다.
- MySQL에 인증 이력 로그 테이블을 둘지 결정이 필요하다.
- SameSite 정책을 Lax로 할지 Strict로 할지 결정이 필요하다.
- CSRF Token을 별도로 적용할지 결정이 필요하다.
- 추후 네이버, 구글, 애플 OAuth 확장 가능성을 고려할지 결정이 필요하다.
- 로컬 개발 환경에서는 Secure Cookie 사용이 제한될 수 있으므로 개발/운영 환경별 Cookie 정책 분리가 필요하다.

# 용어 정의 (Glossary) (Optional)

| 용어 | 설명 |
|---|---|
| OAuth 2.0 | 외부 서비스 계정으로 사용자를 인증하는 표준 프로토콜 |
| Authorization Code | 카카오 로그인 성공 후 발급되는 인가 코드 |
| 카카오 Access Token | 카카오 사용자 정보 조회에 사용하는 토큰 |
| AUDIGO Access Token | AUDIGO API 인증에 사용하는 자체 토큰 |
| AUDIGO Refresh Token | AUDIGO Access Token 재발급에 사용하는 자체 토큰 |
| HttpOnly Cookie | JavaScript에서 접근할 수 없는 Cookie |
| Secure Cookie | HTTPS 환경에서만 전송되는 Cookie |
| SameSite | Cross-site 요청에서 Cookie 전송을 제한하는 속성 |
| JWT | JSON Web Token. 서명된 토큰 형식 |
| Redis TTL | Redis key의 자동 만료 시간 |
| RTR | Refresh Token Rotation. 재발급 시 Refresh Token을 교체하는 방식 |
| Hash | 원문 값을 되돌리기 어렵게 변환한 고정 길이 값 |
| DTO | API 요청 또는 응답 데이터를 전달하기 위한 객체 |
| Bean Validation | `@NotBlank`, `@Size`, `@Pattern` 같은 애노테이션으로 입력값을 검증하는 방식 |