## 1. ERD 다이어그램
- ERD Cloud 링크 또는 이미지 첨부 <br />
[ERD Cloud URL](https://www.erdcloud.com/d/SSauy2XBMtMhpHnNf)
<details>
<summary>ERD 다이어그램 보기</summary>

<img width="900" alt="AUDIGO ERD" src="https://github.com/user-attachments/assets/7a8d9592-dda7-483a-9f92-eab7c7071065" />

</details>

# AUDIGO 테이블 정의서
<br />

---

# 1. 도메인 분리

| 도메인 | 책임 |
| --- | --- |
| 사용자/인증 도메인 | 카카오 OAuth 로그인, 사용자 식별, 프로필, 계정 상태 관리 |
| 여행 도메인 | 여행 생성 기준 정보, 여행 취향, 희망 장소, AI 추천 일정, 이동 경로 관리 |
| AI 추천 도메인 | 여행 일정, 체크리스트, 여행 영상 생성 작업의 성공/실패 상태 관리 |
| 매칭 도메인 | 매칭 프로필, 매칭 요청 조건, 매칭 연결 결과 관리 |
| 채팅 도메인 | 매칭된 사용자 간 채팅방, 메시지, 읽음 상태 관리 |
| 알림/설정 도메인 | 알림 발송 내역, 사용자별 알림 수신 설정 관리 |

---

# 2. 테이블 정의서

## 2.1 사용자/인증 도메인

## users

테이블 설명:

서비스 사용자의 기본 정보를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 사용자 ID |
| nickname | VARCHAR(20) | NOT NULL | 사용자 닉네임 |
| profile_image_url | VARCHAR(2048) | NULL | 사용자 프로필 이미지 URL |
| status | ENUM | NOT NULL | 사용자 상태 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |
| deleted_at | DATETIME | NULL | 삭제일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| status | ACTIVE, DELETED, SUSPENDED |

설계 이유:

- 사용자 기본 정보는 `users` 테이블에서 관리한다.
- 외부 로그인 정보는 `oauth_accounts`에서 따로 관리한다.
- `deleted_at`을 사용하여 물리 삭제가 아닌 소프트 삭제를 할 수 있다.

---

## oauth_accounts

테이블 설명:

카카오 OAuth 로그인 계정 정보를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | OAuth 계정 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | 사용자 ID |
| provider | ENUM | NOT NULL | OAuth 제공자 |
| provider_user_id | VARCHAR(255) | NOT NULL | 소셜 사용자 고유 ID |
| created_at | DATETIME | NOT NULL | 생성일 |
| deleted_at | DATETIME | NULL | 삭제일 |

제약조건:

```sql
UNIQUE(provider, provider_user_id)
```

값 예시:

| 컬럼 | 값 |
| --- | --- |
| provider | KAKAO |

설계 이유:

- 현재 서비스는 카카오 로그인만 지원하더라도 추후 다른 OAuth 제공자가 추가될 수 있으므로 별도 테이블로 분리한다.
- `provider + provider_user_id` 조합으로 같은 소셜 계정이 중복 가입되는 것을 방지한다.

---

## 2.2 여행 도메인

## regions

테이블 설명:

여행 생성 시 사용자가 선택할 수 있는 지역 목록을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 지역 ID |
| name | VARCHAR(100) | NOT NULL | 지역명 |
| full_name | VARCHAR(150) | UNIQUE, NOT NULL | 전체 지역명 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| name | full_name |
| --- | --- |
| 종로구 | 서울특별시 종로구 |
| 중구 | 서울특별시 중구 |
| 중구 | 대구광역시 중구 |

설계 이유:

- 드롭다운에서 사용하는 지역을 서비스 기준으로 관리할 수 있다.
- `full_name`에 `UNIQUE`를 걸어 같은 지역이 중복 저장되는 것을 방지한다.
- `name`만 중복 방지하면 서울 중구, 대구 중구처럼 이름이 같은 지역을 저장할 수 없으므로 `full_name` 기준으로 중복을 막는다.

---

## travel_plans

테이블 설명:

여행 생성의 기준 정보를 저장하는 중심 테이블이다.

사용자가 선택한 지역, 여행지 도착/출발 일시, 인원 수, 동행 유형, 여행 상태를 저장한다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 여행 계획 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | 생성 사용자 ID |
| region_id | BIGINT | FK → regions.id, NOT NULL | 여행 지역 ID |
| title | VARCHAR(50) | NULL | AI가 생성한 여행 제목 |
| arrival_datetime | DATETIME | NOT NULL | 여행지 도착 일시 |
| departure_datetime | DATETIME | NOT NULL | 여행지 출발 일시 |
| headcount | INT | NOT NULL | 인원 수 |
| companion_type | ENUM | NOT NULL | 동행 유형 |
| status | ENUM | NOT NULL | 여행 계획 상태 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| companion_type | ALONE, COUPLE, FRIEND, FAMILY |
| status | GENERATING, COMPLETED, FAILED |

제약조건:

```sql
CHECK(headcount >= 1)
CHECK(arrival_datetime < departure_datetime)
```

설계 이유:

- 여행 생성의 기준이 되는 핵심 정보이므로 중심 테이블로 둔다.
- 사용자가 여행 제목을 입력하지 않고 AI가 생성하므로 `title`은 생성 전까지 `NULL`일 수 있다.
- 사용자는 입력 단계를 로컬 스토리지에 임시 저장하고, AI 생성 버튼을 누를 때 DB에 최종 저장한다.
- 따라서 `DRAFT` 상태는 필수로 두지 않아도 된다.

---

## travel_preferences

테이블 설명:

여행 생성 시 사용자가 선택한 여행 취향 조건을 저장하는 테이블이다.

AI가 여행 장소와 경로를 추천할 때 사용하는 조건이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 여행 조건 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, UNIQUE, NOT NULL | 여행 계획 ID |
| pace_type | ENUM | NOT NULL | 여행 속도 |
| transport_type | ENUM | NOT NULL | 이동 수단 |
| budget_min | INT | NULL | 최소 예산 |
| budget_max | INT | NULL | 최대 예산 |
| budget_currency | VARCHAR(10) | NOT NULL | 화폐 단위 |
| distance_preference | INT | NOT NULL | 이동 거리 선호도 |
| extra_request | TEXT | NULL | 추가 요청사항 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| pace_type | RELAXED, BALANCED, PACKED |
| transport_type | WALK, CAR, PUBLIC_TRANSPORT |
| budget_currency | KRW |

제약조건:

```sql
UNIQUE(travel_plan_id)
CHECK(budget_min IS NULL OR budget_max IS NULL OR budget_min <= budget_max)
CHECK(distance_preference BETWEEN 0 AND 100)
```

설계 이유:

- 하나의 여행 계획에는 하나의 취향 조건만 존재한다.
- `travel_plan_id`에 `UNIQUE`를 걸어 `travel_plans`와 1:1 관계를 만든다.
- 여행 속도와 이동 수단은 선택지가 고정되어 있으므로 `ENUM`으로 관리해도 된다.

---

## travel_preference_themes

테이블 설명:

여행 조건에서 사용자가 선택한 선호 여행 테마를 저장하는 테이블이다.

테마는 여러 개 선택 가능하며, 최소 1개 이상 선택해야 한다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 선호 여행 테마 ID |
| travel_preference_id | BIGINT | FK → travel_preferences.id, NOT NULL | 여행 조건 ID |
| theme | ENUM | NOT NULL | 선호 여행 테마 |

값 예시:

| theme |
| --- |
| NATURE |
| FOOD |
| CULTURE |
| REST |
| SNS |
| ACTIVITY |

제약조건:

```sql
UNIQUE(travel_preference_id, theme)
```

설계 이유:

- 하나의 여행 조건에서 여러 테마를 선택할 수 있으므로 별도 테이블로 분리한다.
- 같은 여행 조건에 같은 테마가 중복 저장되는 것을 방지한다.

---

## travel_preference_foods

테이블 설명:

여행 조건에서 사용자가 선택한 선호 음식 유형을 저장하는 테이블이다.

음식은 여러 개 선택 가능하지만 선택하지 않아도 된다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 선호 음식 ID |
| travel_preference_id | BIGINT | FK → travel_preferences.id, NOT NULL | 여행 조건 ID |
| food_type | ENUM | NOT NULL | 선호 음식 유형 |

값 예시:

| food_type |
| --- |
| KOREAN |
| JAPANESE |
| CHINESE |
| WESTERN |

제약조건:

```sql
UNIQUE(travel_preference_id, food_type)
```

설계 이유:

- 음식 선택은 선택하지 않을 수 있으므로 행이 아예 없을 수 있다.
- 다만 행이 생성되었다면 어떤 음식 유형인지 반드시 알아야 하므로 `food_type`은 `NOT NULL`이다.

---

## places

테이블 설명:

카카오맵 API에서 가져온 장소 원본 정보를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 장소 ID |
| provider | ENUM | NOT NULL | 장소 제공자 |
| provider_place_id | VARCHAR(100) | NOT NULL | 외부 장소 ID |
| name | VARCHAR(100) | NOT NULL | 장소명 |
| address | VARCHAR(255) | NULL | 지번 주소 |
| road_address | VARCHAR(255) | NULL | 도로명 주소 |
| latitude | DECIMAL(10,7) | NOT NULL | 위도 |
| longitude | DECIMAL(10,7) | NOT NULL | 경도 |
| category | VARCHAR(100) | NULL | 카카오 장소 카테고리 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

제약조건:

```sql
UNIQUE(provider, provider_place_id)
```

설계 이유:

- 같은 카카오 장소가 여러 여행에서 사용될 수 있으므로 장소 원본은 별도 테이블로 관리한다.
- 장소 중복은 `provider + provider_place_id` 조합으로 방지한다.
- 주소는 메모가 아니라 장소 원본 정보이다.

---

## travel_plan_places

테이블 설명:

특정 여행 계획 안에서 사용되는 장소를 저장하는 테이블이다.

사용자가 직접 추가한 희망 장소와 AI가 추천한 장소를 함께 관리한다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 여행 장소 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, NOT NULL | 여행 계획 ID |
| place_id | BIGINT | FK → places.id, NOT NULL | 장소 ID |
| place_role | ENUM | NOT NULL | 장소 역할 |
| source | ENUM | NOT NULL | 장소 추가 주체 |
| sort_order | INT | NOT NULL | 표시 순서 |
| created_at | DATETIME | NOT NULL | 생성일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| place_role | REQUIRED, RECOMMENDED, ACCOMMODATION |
| source | USER, AI |

제약조건:

```sql
UNIQUE(travel_plan_id, place_id)
```

설계 이유:

- 같은 장소가 같은 여행 계획 안에 중복 추가되는 것을 방지한다.
- `place_id` 단독으로 `UNIQUE`를 걸면 같은 장소를 다른 여행에서 사용할 수 없으므로 잘못된 설계이다.
- `source`로 사용자가 추가한 장소인지 AI가 추천한 장소인지 구분한다.

---

## itinerary_days

테이블 설명:

AI가 생성한 여행 일정의 일차 정보를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 일차 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, NOT NULL | 여행 계획 ID |
| day_number | INT | NOT NULL | 여행 일차 |
| date | DATE | NOT NULL | 해당 날짜 |
| created_at | DATETIME | NOT NULL | 생성일 |

제약조건:

```sql
UNIQUE(travel_plan_id, day_number)
UNIQUE(travel_plan_id, date)
```

설계 이유:

- 당일치기라도 일정이 성공적으로 생성되면 최소 1개의 일차가 생성된다.
- 다만 AI 생성 실패 상태의 여행 계획에는 일차가 없을 수 있다.

---

## itinerary_items

테이블 설명:

특정 일차에 포함된 방문 장소와 방문 순서를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 일정 항목 ID |
| itinerary_day_id | BIGINT | FK → itinerary_days.id, NOT NULL | 일차 ID |
| travel_plan_place_id | BIGINT | FK → travel_plan_places.id, NOT NULL | 여행 장소 ID |
| sequence | INT | NOT NULL | 방문 순서 |
| start_time | TIME | NOT NULL | 시작 시간 |
| end_time | TIME | NOT NULL | 종료 시간 |
| item_type | ENUM | NOT NULL | 일정 항목 유형 |
| description | VARCHAR(255) | NULL | 일정 설명 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| item_type | TOUR, RESTAURANT, CAFE, ACCOMMODATION, REST |

제약조건:

```sql
UNIQUE(itinerary_day_id, sequence)
CHECK(start_time < end_time)
```

설계 이유:

- `item_type`은 관광지, 식당, 카페, 숙소, 휴식 등 서비스 화면에서 보여줄 일정 유형이다.
- 이동 수단인 도보, 버스, 자동차는 `itinerary_items`가 아니라 `route_segments`에서 관리한다.
- `description`은 AI가 붙여주는 방문 설명이나 추천 이유이며 없어도 되므로 `NULL`을 허용한다.

---

## route_segments

테이블 설명:

일정 항목과 일정 항목 사이의 이동 경로를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 이동 경로 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, NOT NULL | 여행 계획 ID |
| from_itinerary_item_id | BIGINT | FK → itinerary_items.id, NOT NULL | 출발 일정 항목 ID |
| to_itinerary_item_id | BIGINT | FK → itinerary_items.id, NOT NULL | 도착 일정 항목 ID |
| transport_type | ENUM | NOT NULL | 이동 수단 |
| duration_minutes | INT | NOT NULL | 이동 시간 |
| distance_meter | INT | NOT NULL | 이동 거리 |
| cost | INT | NOT NULL | 이동 비용 |
| sort_order | INT | NOT NULL | 이동 순서 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| transport_type | WALK, CAR, PUBLIC_TRANSPORT |

제약조건:

```sql
CHECK(duration_minutes >= 0)
CHECK(distance_meter >= 0)
CHECK(cost >= 0)
CHECK(from_itinerary_item_id <> to_itinerary_item_id)
```

설계 이유:

- 이동 경로는 장소 자체가 아니라 장소와 장소 사이의 관계이므로 별도 테이블로 관리한다.
- `duration_minutes`는 총 분 단위로 저장한다. 예를 들어 63분은 DB에 `63`으로 저장하고 화면에서 `1시간 3분`으로 변환해 보여준다.
- 무료 이동 비용은 `NULL`이 아니라 `0`으로 저장한다.
- `from_itinerary_item_id`, `to_itinerary_item_id`는 둘 다 `itinerary_items.id`를 참조하므로 ERD에서 같은 테이블과 두 번 연결된다.

---

## 2.3 AI 추천 도메인

## ai_generation_jobs

테이블 설명:

AI 생성 요청의 진행 상태를 저장하는 테이블이다.

여행 일정, 체크리스트, 여행 영상 등 AI 생성 작업의 성공/실패 이력을 관리한다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | AI 생성 작업 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, NOT NULL | 여행 계획 ID |
| job_type | ENUM | NOT NULL | 생성 작업 유형 |
| status | ENUM | NOT NULL | 생성 상태 |
| error_message | VARCHAR(255) | NULL | 실패 사유 |
| started_at | DATETIME | NOT NULL | 시작 시간 |
| finished_at | DATETIME | NULL | 종료 시간 |
| created_at | DATETIME | NOT NULL | 생성일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| job_type | ITINERARY, CHECKLIST, VIDEO |
| status | RUNNING, COMPLETED, FAILED |

설계 이유:

- `job_type`은 어떤 작업인지 구분한다.
- `status`는 그 작업이 현재 진행 중인지, 성공했는지, 실패했는지 구분한다.
- 생성 중 화면의 체크박스 단계는 프론트에서 임시로 보여주는 상태이므로 별도 DB 테이블로 저장하지 않는다.

---

## checklists

테이블 설명:

AI가 생성한 여행 준비물 체크리스트 묶음을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 체크리스트 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, UNIQUE, NOT NULL | 여행 계획 ID |
| generation_job_id | BIGINT | FK → ai_generation_jobs.id, NOT NULL | AI 생성 작업 ID |
| title | VARCHAR(100) | NOT NULL | 체크리스트 제목 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

설계 이유:

- 체크리스트 버튼을 누르지 않으면 체크리스트는 생성되지 않는다.
- 다만 체크리스트가 생성되었다면 어떤 AI 생성 작업의 결과인지 알아야 하므로 `generation_job_id`는 `NOT NULL`이다.
- 하나의 여행 계획에는 하나의 체크리스트 묶음만 가진다.

---

## checklist_items

테이블 설명:

체크리스트에 포함된 개별 준비물 항목을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 체크리스트 항목 ID |
| checklist_id | BIGINT | FK → checklists.id, NOT NULL | 체크리스트 ID |
| content | VARCHAR(100) | NOT NULL | 준비물 내용 |
| is_checked | BOOLEAN | NOT NULL | 체크 여부 |
| sort_order | INT | NOT NULL | 표시 순서 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

설계 이유:

- 사용자가 체크박스를 체크했는지 여부는 `is_checked`로 관리한다.
- `is_completed`와 `is_checked`를 둘 다 두면 같은 의미가 중복되므로 하나만 둔다.

---

## travel_videos

테이블 설명:

AI가 생성한 여행 영상 결과를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 여행 영상 ID |
| travel_plan_id | BIGINT | FK → travel_plans.id, NOT NULL | 여행 계획 ID |
| generation_job_id | BIGINT | FK → ai_generation_jobs.id, NOT NULL | AI 생성 작업 ID |
| title | VARCHAR(100) | NULL | 영상 제목 |
| video_url | VARCHAR(2048) | NULL | 영상 URL |
| thumbnail_url | VARCHAR(2048) | NULL | 썸네일 URL |
| status | ENUM | NOT NULL | 영상 생성 상태 |
| error_message | VARCHAR(255) | NULL | 실패 사유 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| status | RUNNING, COMPLETED, FAILED |

설계 이유:

- 여행 영상은 사용자가 영상 만들기 버튼을 눌렀을 때 생성된다.
- 생성 중이거나 실패한 경우 영상 URL이 없을 수 있으므로 `video_url`, `thumbnail_url`은 `NULL`을 허용한다.

---

## 2.4 매칭 도메인

## matching_profiles

테이블 설명:

사용자가 미리 설정해두는 매칭 세팅 프로필을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 매칭 프로필 ID |
| user_id | BIGINT | FK → users.id, UNIQUE, NOT NULL | 사용자 ID |
| is_active | BOOLEAN | NOT NULL | 매칭 노출 여부 |
| pace | ENUM | NOT NULL | 여행 속도 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| pace | RELAXED, BALANCED, PACKED |

설계 이유:

- 사용자가 매번 조건을 입력하지 않아도 매칭 기본 설정을 저장할 수 있다.
- 사용자 1명당 매칭 프로필은 최대 1개만 가지므로 `user_id`에 `UNIQUE`를 둔다.

---

## matching_profile_themes

테이블 설명:

매칭 프로필에 저장된 선호 여행 테마를 관리하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 매칭 프로필 테마 ID |
| matching_profile_id | BIGINT | FK → matching_profiles.id, NOT NULL | 매칭 프로필 ID |
| theme | ENUM | NOT NULL | 선호 여행 테마 |

제약조건:

```sql
UNIQUE(matching_profile_id, theme)
```

설계 이유:

- 매칭 프로필에서 여러 테마를 선택할 수 있으므로 별도 테이블로 분리한다.
- 같은 프로필에 같은 테마가 중복 저장되는 것을 방지한다.

---

## matching_requests

테이블 설명:

사용자가 여행 메이트를 찾기 위해 실행한 매칭 요청 조건을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 매칭 요청 ID |
| requester_id | BIGINT | FK → users.id, NOT NULL | 매칭을 요청한 사용자 ID |
| preferred_companion_gender | ENUM | NOT NULL | 선호하는 동행자 성별 |
| pace | ENUM | NOT NULL | 여행 속도 |
| budget_min | INT | NULL | 최소 예산 |
| budget_max | INT | NULL | 최대 예산 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| preferred_companion_gender | ANY, FEMALE, MALE |
| pace | RELAXED, BALANCED, PACKED |

설계 이유:

- 사용자가 매칭을 다시 돌릴 수 있으므로 매칭 요청 이력을 별도로 저장한다.
- `requester_id`는 매칭을 요청한 사용자이다.

---

## matching_request_themes

테이블 설명:

매칭 요청 시 사용자가 선택한 선호 여행 테마를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 매칭 요청 테마 ID |
| matching_request_id | BIGINT | FK → matching_requests.id, NOT NULL | 매칭 요청 ID |
| theme | ENUM | NOT NULL | 선호 여행 테마 |

제약조건:

```sql
UNIQUE(matching_request_id, theme)
```

설계 이유:

- 매칭 요청마다 선택한 테마가 달라질 수 있으므로 매칭 프로필 테마와 분리한다.
- 같은 요청 안에 같은 테마가 중복 저장되는 것을 방지한다.

---

## match_connections

테이블 설명:

사용자가 추천 후보 중 한 명을 선택하여 실제 매칭이 성사된 결과를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 매칭 연결 ID |
| matching_request_id | BIGINT | FK → matching_requests.id, NOT NULL | 매칭 요청 ID |
| target_user_id | BIGINT | FK → users.id, NOT NULL | 매칭 상대 사용자 ID |
| selected_at | DATETIME | NOT NULL | 연결된 시점 |
| ended_at | DATETIME | NULL | 매칭 종료 시점 |
| status | ENUM | NOT NULL | 매칭 상태 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| status | ACTIVE, ENDED, CANCELLED |

설계 이유:

- 요청자는 `matching_request_id → matching_requests.id → requester_id`로 확인할 수 있으므로 `match_connections`에 `requester_id`를 중복 저장하지 않는다.
- 사용자는 추천 후보 중 여러 명을 선택할 수 있고, 다시 매칭을 돌릴 수도 있으므로 매칭 요청과 매칭 연결을 분리한다.

---

## 2.5 채팅 도메인

## chat_rooms

테이블 설명:

매칭이 성사된 사용자들이 입장하는 채팅방을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 채팅방 ID |
| match_connection_id | BIGINT | FK → match_connections.id, UNIQUE, NOT NULL | 매칭 연결 ID |
| status | ENUM | NOT NULL | 채팅방 상태 |
| last_message_at | DATETIME | NULL | 마지막 메시지 시간 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| status | ACTIVE, ENDED |

설계 이유:

- 하나의 매칭 연결은 하나의 채팅방을 가진다.
- 채팅 메시지가 아직 없을 수 있으므로 `last_message_at`은 `NULL`을 허용한다.

---

## chat_room_members

테이블 설명:

채팅방에 참여한 사용자 정보를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 채팅방 멤버 ID |
| chat_room_id | BIGINT | FK → chat_rooms.id, NOT NULL | 채팅방 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | 사용자 ID |
| joined_at | DATETIME | NOT NULL | 입장 시간 |
| left_at | DATETIME | NULL | 퇴장 시간 |

제약조건:

```sql
UNIQUE(chat_room_id, user_id)
```

설계 이유:

- 채팅방과 사용자는 N:M 관계가 될 수 있으므로 중간 테이블로 관리한다.
- 현재는 1:1 채팅이어도 추후 단체 채팅 확장이 가능하다.

---

## chat_messages

테이블 설명:

채팅방에서 주고받은 메시지를 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 메시지 ID |
| chat_room_id | BIGINT | FK → chat_rooms.id, NOT NULL | 채팅방 ID |
| sender_id | BIGINT | FK → users.id, NOT NULL | 보낸 사용자 ID |
| content | TEXT | NOT NULL | 메시지 내용 |
| status | ENUM | NOT NULL | 메시지 상태 |
| created_at | DATETIME | NOT NULL | 생성일 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| status | SENT, FAILED, DELETED |

설계 이유:

- 메시지는 반드시 특정 채팅방과 발신자를 가진다.
- 삭제된 메시지도 이력을 남길 수 있도록 상태값으로 관리한다.

---

## chat_message_reads

테이블 설명:

메시지를 사용자가 읽었는지 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 메시지 읽음 ID |
| message_id | BIGINT | FK → chat_messages.id, NOT NULL | 메시지 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | 읽은 사용자 ID |
| read_at | DATETIME | NOT NULL | 읽은 시간 |

제약조건:

```sql
UNIQUE(message_id, user_id)
```

설계 이유:

- 사용자별 메시지 읽음 여부를 개별적으로 관리한다.
- 같은 사용자가 같은 메시지를 중복 읽음 처리하지 않도록 방지한다.

---

## 2.6 알림/설정 도메인

## notifications

테이블 설명:

사용자에게 발송된 알림 내역을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 알림 ID |
| user_id | BIGINT | FK → users.id, NOT NULL | 알림 수신 사용자 ID |
| notification_type | ENUM | NOT NULL | 알림 유형 |
| title | VARCHAR(100) | NOT NULL | 알림 제목 |
| content | VARCHAR(255) | NOT NULL | 알림 내용 |
| target_type | ENUM | NULL | 이동 대상 유형 |
| target_id | BIGINT | NULL | 이동 대상 ID |
| is_read | BOOLEAN | NOT NULL | 읽음 여부 |
| created_at | DATETIME | NOT NULL | 생성일 |
| read_at | DATETIME | NULL | 읽은 시간 |

값 예시:

| 컬럼 | 값 |
| --- | --- |
| notification_type | MATCH_SUCCESS, NEW_MESSAGE, TRAVEL_BEFORE, TRAVEL_COMPLETE |
| target_type | MATCH_CONNECTION, CHAT_ROOM, TRAVEL_PLAN |

설계 이유:

- `notification_type`은 어떤 알림인지 구분한다.
- `target_type`과 `target_id`는 알림 클릭 시 이동할 대상을 저장한다.
- 이동 대상이 여러 테이블일 수 있으므로 직접 FK를 걸기보다는 서비스 로직에서 검증한다.

---

## notification_settings

테이블 설명:

사용자별 알림 수신 설정을 저장하는 테이블이다.

| 컬럼명 | 타입 | 제약조건 | 설명 |
| --- | --- | --- | --- |
| id | BIGINT | PK | 알림 설정 ID |
| user_id | BIGINT | FK → users.id, UNIQUE, NOT NULL | 사용자 ID |
| notification_enabled | BOOLEAN | NOT NULL | 전체 알림 수신 여부 |
| match_success_enabled | BOOLEAN | NOT NULL | 매칭 성공 알림 여부 |
| chat_enabled | BOOLEAN | NOT NULL | 채팅 알림 여부 |
| travel_before_enabled | BOOLEAN | NOT NULL | 여행 전 알림 여부 |
| travel_complete_enabled | BOOLEAN | NOT NULL | 여행 완료 알림 여부 |
| created_at | DATETIME | NOT NULL | 생성일 |
| updated_at | DATETIME | NOT NULL | 수정일 |

설계 이유:

- 사용자 1명당 알림 설정은 1개만 가지므로 `user_id`에 `UNIQUE`를 둔다.
- 알림 종류별로 켜고 끌 수 있도록 분리한다.

---

# 3. 관계 요약

| 부모 테이블 | 자식 테이블 | 부모 기준 자식 개수 | 자식 기준 부모 개수 | 식별/비식별 |
| --- | --- | --- | --- | --- |
| users | oauth_accounts | zero or many | one only | 비식별 |
| users | travel_plans | zero or many | one only | 비식별 |
| regions | travel_plans | zero or many | one only | 비식별 |
| travel_plans | travel_preferences | one only | one only | 비식별 |
| travel_preferences | travel_preference_themes | one or many | one only | 비식별 |
| travel_preferences | travel_preference_foods | zero or many | one only | 비식별 |
| travel_plans | travel_plan_places | zero or many | one only | 비식별 |
| places | travel_plan_places | zero or many | one only | 비식별 |
| travel_plans | ai_generation_jobs | one or many | one only | 비식별 |
| travel_plans | itinerary_days | zero or many | one only | 비식별 |
| itinerary_days | itinerary_items | one or many | one only | 비식별 |
| travel_plan_places | itinerary_items | zero or many | one only | 비식별 |
| travel_plans | route_segments | zero or many | one only | 비식별 |
| itinerary_items | route_segments.from_itinerary_item_id | zero or many | one only | 비식별 |
| itinerary_items | route_segments.to_itinerary_item_id | zero or many | one only | 비식별 |
| travel_plans | checklists | zero or one | one only | 비식별 |
| checklists | checklist_items | one or many | one only | 비식별 |
| travel_plans | travel_videos | zero or many | one only | 비식별 |
| ai_generation_jobs | checklists | zero or one | one only | 비식별 |
| ai_generation_jobs | travel_videos | zero or one | one only | 비식별 |
| users | matching_profiles | zero or one | one only | 비식별 |
| matching_profiles | matching_profile_themes | zero or many | one only | 비식별 |
| users | matching_requests | zero or many | one only | 비식별 |
| matching_requests | matching_request_themes | zero or many | one only | 비식별 |
| matching_requests | match_connections | zero or many | one only | 비식별 |
| users | match_connections.target_user_id | zero or many | one only | 비식별 |
| match_connections | chat_rooms | zero or one | one only | 비식별 |
| chat_rooms | chat_room_members | one or many | one only | 비식별 |
| users | chat_room_members | zero or many | one only | 비식별 |
| chat_rooms | chat_messages | zero or many | one only | 비식별 |
| users | chat_messages.sender_id | zero or many | one only | 비식별 |
| chat_messages | chat_message_reads | zero or many | one only | 비식별 |
| users | chat_message_reads | zero or many | one only | 비식별 |
| users | notifications | zero or many | one only | 비식별 |
| users | notification_settings | zero or one | one only | 비식별 |

---

# 4. 주요 설계 흐름

## 여행 생성 흐름

1. 사용자가 지역, 날짜, 인원, 동행 유형을 선택한다.
2. 사용자가 여행 취향을 선택한다.
3. 사용자가 카카오맵에서 희망 장소를 선택할 수 있다.
4. 사용자가 AI 여행 생성하기 버튼을 누른다.
5. `travel_plans`가 생성된다.
6. `travel_preferences`가 생성된다.
7. 선택된 테마는 `travel_preference_themes`에 저장된다.
8. 선택된 음식은 `travel_preference_foods`에 저장된다.
9. 선택한 희망 장소는 `places`, `travel_plan_places`에 저장된다.
10. `ai_generation_jobs`가 생성되고 `travel_plans.status`는 `GENERATING`이 된다.
11. AI 생성 성공 시 `itinerary_days`, `itinerary_items`, `route_segments`가 생성된다.
12. AI 생성 성공 시 `travel_plans.status`는 `COMPLETED`가 된다.
13. AI 생성 실패 시 `ai_generation_jobs.status`와 `travel_plans.status`는 `FAILED`가 된다.

## 일정 수정 흐름

1. 사용자가 일정 항목을 수정하거나 삭제한다.
2. 변경된 `itinerary_items`를 수정하거나 삭제한다.
3. 영향을 받은 `route_segments`를 삭제한다.
4. 변경된 일정 기준으로 이동 경로를 다시 계산하여 `route_segments`를 재생성한다.

## 체크리스트 생성 흐름

1. 사용자가 체크리스트 만들기 버튼을 누른다.
2. `ai_generation_jobs.job_type = CHECKLIST`인 작업이 생성된다.
3. AI 생성 성공 시 `checklists`가 생성된다.
4. 체크리스트 항목은 `checklist_items`에 저장된다.
5. 사용자의 체크 여부는 `checklist_items.is_checked`로 관리한다.

## 여행 영상 생성 흐름

1. 사용자가 여행 영상 만들기 버튼을 누른다.
2. `ai_generation_jobs.job_type = VIDEO`인 작업이 생성된다.
3. 생성 중에는 `travel_videos.status = RUNNING` 상태로 관리한다.
4. 성공 시 `video_url`, `thumbnail_url`을 저장한다.
5. 실패 시 `status = FAILED`, `error_message`를 저장한다.

## 매칭 흐름

1. 사용자가 매칭 화면에 들어간다.
2. 서버가 매칭 가능한 후보를 추천한다.
3. 사용자가 후보 중 한 명을 선택한다.
4. `matching_requests`에 매칭 요청 조건이 저장된다.
5. `match_connections`에 실제 선택한 상대와의 연결 결과가 저장된다.
6. 매칭 연결을 기준으로 `chat_rooms`가 생성된다.
7. 채팅방 참여자는 `chat_room_members`에 저장된다.

---

# 5. 설계 근거 요약

- 사용자가 입력 중인 여행 생성 값은 로컬 스토리지에 임시 저장하고, AI 생성 버튼을 누를 때 DB에 저장한다.
- 따라서 DB에는 불완전한 여행 초안 상태를 저장하지 않는다.
- 다중 선택 값은 하나의 컬럼에 콤마로 저장하지 않고 별도 테이블로 분리한다.
- 카카오맵 장소 원본은 `places`에 저장하고, 특정 여행에서 사용하는 장소는 `travel_plan_places`에 저장한다.
- 이동 정보는 장소의 속성이 아니라 장소와 장소 사이의 관계이므로 `route_segments`에 저장한다.
- AI 생성 중 화면의 체크박스 단계는 프론트 표시용이므로 DB에 저장하지 않는다.
- 체크리스트와 여행 영상은 버튼을 눌렀을 때만 생성되므로 없을 수 있다.
- 매칭 요청 조건과 실제 매칭 연결 결과는 역할이 다르므로 `matching_requests`와 `match_connections`로 분리한다.
- 대부분의 관계는 자식 테이블이 자체 `id` PK를 가지므로 비식별 관계이다.
