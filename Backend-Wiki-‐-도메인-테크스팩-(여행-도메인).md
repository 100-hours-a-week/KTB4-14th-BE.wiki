# 여행 도메인 테크 스펙
### 참고 자료

- [기술 스택 확정 위키](https://github.com/100-hours-a-week/KTB4-14th-BE/wiki/Backend-Wiki-%E2%80%90-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
- [비동기 실행 방식](https://app.notion.com/p/3dc4430fefce80cf9592ddcc89fab960)
- [ERD 설계](https://erdcloud.com/d/SSauy2XBMtMhpHnNf)
- [화면 설계](https://www.figma.com/design/imALkOo2MSnPbk3KSRV28B/14-audigo?node-id=7-404&t=6UW2XBJnKydfwGqw-1)

- Spring Boot는 `4.0.6`을 사용한다.
- V1 비동기 실행은 Spring `@Async`와 `ThreadPoolTaskExecutor`를 사용한다. 외부 메시지 큐는 도입하지 않는다.
- 클라이언트 진행 상태 전달은 폴링 방식으로 한다.
- AI 완료 확인은 백엔드가 AI 서버의 작업 상태 조회 API를 주기적으로 호출하는 방식으로 한다.
- V1에는 Redis를 도입하지 않는다.
- 생성 상태는 `생성 중`, `생성 완료`, `생성 실패`로 구분한다.
- 외부 장소 API는 카카오맵을 사용한다.
- 장소에는 카카오 제공 장소 ID와 장소 이름만 영속화한다. 카카오맵의 `category`는 사용하지 않는다.
- 장소 타입은 우리 서비스의 분류값인 `식당`, `숙소`, `관광`으로 관리한다. 식당과 숙소로 분류되지 않는 장소는 모두 `관광`으로 통일하며, 간식·디저트 맛집도 `관광`으로 분류한다.
- 위도·경도·지번/도로명 주소는 저장하지 않는다.

## 배경 및 목표

### 문제

사용자가 여행 기간, 동행자, 이동 방식, 예산, 선호 테마와 필수 방문 장소를 직접 조합해 일정을 만들기 어렵다. 장소 선정뿐 아니라 장소 간 이동 시간과 하루별 순서까지 함께 계산해야 하므로 생성 작업이 오래 걸릴 수 있다.

### 목표

1. 사용자의 여행 조건과 필수 장소를 저장하고 개인화된 여행 일정을 생성한다.
2. 오래 걸리는 AI 생성을 동기 요청의 제한 시간에 묶지 않고 비동기 작업으로 처리한다.
3. 사용자가 생성 상태와 실패 여부를 확인할 수 있도록 일관된 상태 모델을 제공한다.
4. 생성된 일정의 장소·시간·순서를 수정하고 필요한 경우 경로를 다시 계산할 수 있도록 한다.
5. V3에서는 완료된 여행을 기반으로 체크리스트와 여행 영상을 추가 생성할 수 있도록 한다.

### 비목표

- AI 모델의 프롬프트, 학습, 추천 알고리즘 내부 구현
- 여행 매칭·채팅의 상세 설계
- 카카오맵 장소 전체 데이터의 자체 저장 및 동기화

## 사용 기술

| 영역 | 기술/시스템 | 책임 |
| --- | --- | --- |
| 언어 | Java 21 LTS | 여행 도메인 비즈니스 로직 및 API 서버 |
| 애플리케이션 | Spring Boot 4.0.6 | REST API, 트랜잭션, 인증·인가 연계, 외부 연동 |
| 영속 저장소 | MySQL 8.4 LTS | 여행 계획과 일정의 기준 데이터 저장 |
| 캐시·임시 저장소 | 사용하지 않음 (V1) | 병목 확인 후 Redis 도입 검토 |
| 장소 검색 | Kakao Map API | 지역 기반 장소 검색, 경로 계산에 필요한 장소 정보 조회 |
| AI 서버 | FastAPI 기반 AI 서버 | 여행 일정·체크리스트·영상 생성 작업 수행 |
| 비동기 실행 | `@Async` + `ThreadPool` | AI 작업을 요청 스레드와 분리하여 백그라운드에서 실행 |
| 클라이언트 상태 전달 | 폴링 | 백엔드 상태 조회 API를 통한 생성 상태 확인 |
| AI 완료 확인 | 백엔드 주기 조회 | AI 서버 작업 상태 API를 호출하여 완료 여부 확인 |

### 핵심 원칙

- MySQL을 여행 계획·일정·생성 작업의 기준 저장소로 사용한다.
- AI 요청이 접수되면 API는 작업을 생성하고 `202 Accepted`를 반환한다.
- 클라이언트에 노출하는 생성 상태는 `GENERATING`, `COMPLETED`, `FAILED`로 통일한다.
- AI 서버의 `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED` 상태는 여행 API 내부에서 매핑한다.
- V1의 AI 작업은 `@Async`와 제한된 `ThreadPool`에서 실행한다.
- AI 완료 여부는 백엔드 작업이 AI 서버의 상태 조회 API를 주기적으로 호출하여 확인한다.
- 클라이언트의 상태 조회 API는 AI 서버를 직접 호출하지 않고 MySQL의 `ai_generation_jobs` 상태를 반환한다.
- V1에는 외부 메시지 큐와 Redis를 도입하지 않으며, 서버 장애 시 작업 자동 복구는 보장하지 않는다.
- 외부 API 응답은 필요한 순간에 조회하며, 저장하지 않는 필드는 요청 처리 중에만 사용한다. 캐시를 도입할 경우에도 원본 데이터 저장소로 사용하지 않는다.

## 여행 도메인 모델

### 주요 엔티티

| 엔티티 | 역할 | 주요 관계 |
| --- | --- | --- |
| `travel_plans` | 사용자의 여행 계획과 생성 상태 | 사용자·지역에 소속 |
| `travel_preferences` | 여행 속도, 이동 수단, 예산, 거리, 추가 요청 | 여행 계획과 1:1 |
| `travel_preference_themes` | 선호 테마 목록 | 여행 선호와 1:N |
| `travel_preference_foods` | 선호 음식 목록 | 여행 선호와 1:N |
| `places` | 외부 장소의 최소 식별 정보(제공자·장소 ID·`place_name`) | 여러 여행 계획에서 공유 가능 |
| `travel_plan_places` | 해당 여행에서 선택한 장소의 서비스 타입·역할·순서 | 여행 계획과 장소의 연결 |
| `ai_generation_jobs` | AI 생성 작업과 결과 상태 | 여행 계획과 N:1 |
| `itinerary_days` | 여행 날짜별 일정 컨테이너 | 여행 계획과 1:N |
| `itinerary_items` | 날짜별 방문 장소와 시간 | 일정 날짜와 장소 연결 |
| `route_segments` | 일정 항목 사이의 이동 경로 | 여행 계획 및 일정 항목 연결 |
| `checklists` | 여행별 체크리스트 | 여행 계획과 1:1 |
| `checklist_items` | 체크리스트 항목 | 체크리스트와 1:N |
| `travel_videos` | 여행 영상 생성 결과와 상태 | 여행 계획과 연결 |

### 장소 기본 정보

`places`에는 다음 값만 저장한다.

```text
provider
provider_place_id
place_name
```

다음 값은 저장하지 않는다.

```text
latitude
longitude
address
road_address
```

최신 ERD의 `places` 테이블에 있는 `place_name` 컬럼을 카카오맵 응답의 `place_name` 값과 그대로 매핑한다. 별도의 이름 정규화나 재가공은 하지 않는다. `category` 컬럼은 추가하지 않는다. `provider_place_id`는 제공자 내에서 유일한 장소 식별자로 사용하고, `provider`와 함께 유니크 제약을 검토한다. 제공된 ERD 스냅샷 JSON과 최신 ERD가 서로 다른 경우에는 최신 ERD를 기준으로 스냅샷을 동기화한다.

AI 서버 계약에서 장소명 필드가 `name`으로 정의되어 있더라도, 백엔드의 도메인·DB 필드는 `place_name`을 기준으로 한다. 이 경우 AI 연동 어댑터에서 필드명만 변환하고 장소명 값 자체는 변경하지 않는다.

### 서비스 장소 타입

카카오맵의 원본 `category`를 저장하거나 서비스 분류 기준으로 사용하지 않는다. 장소 선택·여행 생성 요청·AI 결과 정규화 과정에서 우리 서비스의 `place_type`을 사용한다.

| 서비스 타입 | 분류 규칙 |
| --- | --- |
| `RESTAURANT` (식당) | 일반 식사 장소로 분류된 경우 |
| `ACCOMMODATION` (숙소) | 숙박 시설로 분류된 경우 |
| `TOURISM` (관광) | 식당·숙소가 아닌 모든 장소. 간식·디저트 맛집 등도 포함 |

서비스 타입은 카카오맵의 세부 카테고리와 독립적인 도메인 값이다.

### 주소·좌표가 필요한 경우의 처리 방식은 다음과 같다.

1. 장소 검색 시 카카오맵 응답으로 클라이언트에 전달한다.
2. 사용자가 장소를 선택하거나 일정·경로를 생성할 때 필요한 최소 정보만 API 내부 DTO로 전달한다.
3. 경로 재계산이나 상세 응답에서 좌표·주소가 필요하면 카카오맵에서 다시 조회한다.
4. 반복 조회가 필요하면 캐시 도입 여부와 TTL을 별도로 결정한다. 캐시를 사용하더라도 영구 저장소로 사용하지 않는다.

## 생성 상태 및 작업 모델

### 외부 상태와 내부 상태 매핑

| AI 서버 상태 | 여행 API·DB 상태 | 의미 |
| --- | --- | --- |
| `QUEUED` | `GENERATING` | 작업이 접수되어 실행을 기다리는 중 |
| `RUNNING` | `GENERATING` | AI 작업이 실행 중 |
| `SUCCEEDED` | `COMPLETED` | 일정 결과를 저장하고 사용 가능한 상태 |
| `FAILED` | `FAILED` | 재시도 한도를 초과했거나 복구할 수 없는 실패 |

여행 API와 데이터베이스에는 사용자에게 노출할 세 가지 상태만 저장한다. 세부 단계나 진행률을 제공할 필요가 생기면 `stage`, `progress`, `retry_count`를 별도 컬럼 또는 별도 작업 단계 테이블로 확장한다.

### V1 AI 작업 처리 방식

V1에서는 별도의 메시지 큐나 Redis를 도입하지 않고 `@Async`와 `ThreadPool`를 사용한다. API 요청 스레드는 여행 계획과 생성 작업을 저장한 뒤 `202 Accepted`를 반환하고, AI 서버 호출과 결과 반영은 애플리케이션 내부 작업 스레드에서 수행한다.

```text
트랜잭션 커밋
  → @Async 작업 실행
  → AI 작업 생성 API 호출
  → external_job_id 저장
  → AI 작업 상태 조회 API 주기 호출
  → 결과 검증·정규화
  → 일정·경로 저장 및 상태 변경
```

`ThreadPoolTask`의 스레드 수와 대기 큐 용량은 제한한다. AI 서버의 비동기 작업이 최대 5분까지 지속될 수 있으므로, 상태를 기다리는 동안 작업 스레드가 점유될 수 있다는 점을 V1의 트레이드오프로 인정한다. 실행 중 작업과 대기 작업은 애플리케이션 프로세스 내부에만 존재하므로 서버 재시작 시 자동 복구를 보장하지 않는다.

### 비동기 실행 방식 비교

비동기 처리는 “요청을 즉시 끝내는 방식”과 “작업을 안전하게 보관·재처리하는 방식”을 구분해서 판단한다.

| 방식 | 구현 방식 | 장점 | 단점 | V1 판단 |
| --- | --- | --- | --- | --- |
| `@Async` + `ThreadPoolTaskExecutor` | API가 DB에 작업을 저장한 뒤 Spring 프록시를 통해 제한된 스레드 풀에서 AI 호출·상태 조회를 실행 | 별도 인프라가 없고 구현 범위가 작음. Spring 설정만으로 빠르게 적용 가능 | 작업과 대기 큐가 프로세스 메모리에 있어 재시작 시 유실될 수 있음. 재시도·복구·중복 처리를 직접 구현해야 함. AI 작업이 최대 5분 동안 스레드를 점유할 수 있음 | 채택 |
| 외부 메시지 큐 | 백엔드가 메시지를 발행하고 워커가 소비해 AI 요청·상태 확인·결과 저장을 수행. 필요하면 재시도 큐와 DLQ를 구성 | 작업 보관, 소비자 확장, 장애 시 재처리, 트래픽 완충에 유리 | 브로커·워커·메시지 스키마·멱등성·모니터링·DLQ 운영이 추가됨 | V1 미도입 |

메시지 큐를 선택한다는 것은 큐라는 개념만 정하는 것이 아니다. 향후 도입 시에는 SQS, RabbitMQ, Kafka 등 후보를 내구성, 순서 보장, 재시도·DLQ, 처리량, 운영 부담, 클라우드 종속성 기준으로 비교해야 한다. 현재는 외부 메시지 큐를 사용하지 않으므로 제품 선택도 하지 않는다.

### 클라이언트 진행 상태 전달 방식 비교

| 방식 | 정의 및 구현 | 장점 | 단점 | V1 판단 |
| --- | --- | --- | --- | --- |
| 폴링 | 생성 요청에서 받은 `generation_job_id`로 클라이언트가 `GET /api/ai-generation-jobs/{generation_job_id}`를 일정 간격으로 호출한다. `COMPLETED` 또는 `FAILED`를 받으면 종료하고, 화면을 다시 열면 최신 상태를 한 번 조회한다 | 구현이 단순하고 연결 유지가 필요 없다. 앱이 백그라운드로 가거나 네트워크가 끊겨도 재접속 후 최신 DB 상태를 확인할 수 있다 | 조회 주기만큼 상태 반영이 늦을 수 있고 요청이 반복된다. 주기·백오프·최대 대기 시간을 설정해야 한다 | 채택 |
| SSE | 클라이언트가 서버의 단일 HTTP 스트림을 구독하고 서버가 작업 상태 이벤트를 단방향으로 전송한다. 연결 종료 시 재연결, heartbeat, `Last-Event-ID` 기반 누락 이벤트 처리 등을 구현해야 한다 | 상태 변화가 거의 실시간으로 전달되고 서버에서 변화 시점에만 이벤트를 보낼 수 있다 | 장시간 연결·타임아웃·재연결·이벤트 유실 복구가 필요하다. 다중 서버에서는 이벤트 공유나 Sticky Session 같은 추가 설계가 필요하다 | V1 미도입 |

V1에서 클라이언트에 전달할 상태는 `GENERATING`, `COMPLETED`, `FAILED` 세 가지뿐이다. 세부 단계·진행률을 실시간으로 보내지 않고, 생성 완료 후 연결을 계속 유지할 필요도 없다. 따라서 화면을 벗어나거나 네트워크가 끊긴 뒤에도 최신 상태를 다시 확인할 수 있는 폴링이 요구사항에 맞다. Redis와 별도 이벤트 브로커를 도입하지 않는 V1에서 SSE까지 구현하면 연결 관리와 다중 인스턴스 이벤트 전달 설계가 범위에 추가되므로, 상태 조회 API 기반 폴링을 기본 방식으로 확정한다. 폴링 주기와 클라이언트 최대 대기 시간은 부하 테스트 결과에 따라 설정값으로 조정한다.

## 주요 처리 흐름

### 여행 생성

1. 사용자의 인증 정보와 요청 본문을 검증한다.
2. 지역 존재 여부, 여행 기간, 인원, 선호 조건, 필수 장소 중복 여부를 검증한다.
3. 하나의 트랜잭션에서 `travel_plans`, `travel_preferences`, 선호 테마·음식, 선택 장소, `ai_generation_jobs`를 생성한다.
4. 여행 계획과 생성 작업의 상태를 `GENERATING`으로 저장한다.
5. 트랜잭션 커밋 이후 `@Async`와 `ThreadPoolTaskExecutor`를 통해 AI 생성 명령을 전달한다.
6. AI 서버에 전달할 요청 DTO를 생성한다. 주소·좌표는 필요할 때만 전달하고 DB에는 저장하지 않는다.
7. API는 `travel_plan_id`, `generation_job_id`, `GENERATING` 상태를 포함해 `202 Accepted`를 반환한다.
8. `@Async` 작업은 AI 서버 작업 생성 API의 응답으로 받은 `external_job_id`를 `ai_generation_jobs`에 저장한다.
9. `@Async` 작업은 AI 서버의 상태 조회 API를 주기적으로 호출한다. `QUEUED`·`RUNNING`은 `GENERATING`으로 유지한다.
10. AI 작업이 `SUCCEEDED`이면 결과를 도메인 DTO로 변환하고, 성공 시 일정 날짜·항목·경로를 하나의 트랜잭션으로 저장한다.
11. 성공하면 작업과 여행 계획을 `COMPLETED`로 변경하고, 재시도 한도를 초과하거나 복구할 수 없는 오류가 발생하면 오류 요약을 저장한 뒤 `FAILED`로 변경한다.

AI 서버는 장소별 추천 결과가 아니라 날짜별 방문 장소, 방문 시간, 추천 이유, 이동 경로 등 하나의 완성된 여행 일정 결과를 반환한다. 단, 백엔드는 AI 응답을 그대로 신뢰하지 않고 다음을 검증한 뒤 사용자에게 반환한다.

- 요청한 필수 장소가 결과에 포함되어 있는지
- 모든 장소 ID가 요청 컨텍스트 또는 카카오맵 검증 결과와 일치하는지
- 장소 타입이 `RESTAURANT`, `ACCOMMODATION`, `TOURISM` 중 하나인지
- 여행 기간을 벗어난 날짜·시간이 없는지
- 같은 날짜의 일정 순서와 시간 범위가 유효한지
- 이동 경로의 출발지·도착지와 일정 순서가 일치하는지

AI가 반환한 주소·좌표는 응답 조합과 경로 검증에만 사용하고 저장하지 않는다.

AI 작업 전달이 커밋 전에 실행되면 DB 롤백 후에도 AI 작업이 남을 수 있으므로, 기본 설계는 “로컬 저장 커밋 후 작업 전달”로 한다. `@Async` 작업이 거부되거나 커밋 이후 프로세스가 중단되면 해당 작업은 성공으로 처리하지 않으며, 작업 상태와 오류를 확인할 수 있도록 한다. V1에서는 외부 메시지 큐를 통한 자동 재전달·복구는 구현하지 않는다.

### 진행 상태 조회 및 전달

현재 확정된 기본 기능은 상태 조회 API를 통한 폴링이다.

- `GET /api/ai-generation-jobs/{generation_job_id}`
- `GET /api/travel-plans/{travel_plan_id}`

클라이언트는 일정한 간격으로 백엔드 상태 조회 API를 호출한다. 백엔드 상태 조회 API는 AI 서버를 직접 호출하지 않고 `ai_generation_jobs`에 저장된 상태를 반환한다. 생성 상태가 `COMPLETED` 또는 `FAILED`가 되면 클라이언트는 폴링을 종료한다.

AI 서버 완료 확인은 백엔드 `@Async` 작업이 AI 서버의 작업 상태 조회 API를 주기적으로 호출하는 방식으로 처리한다. 클라이언트 폴링과 AI 서버 상태 폴링은 서로 다른 호출 흐름이며, 클라이언트의 상태 조회 요청이 AI 서버 호출을 직접 유발하지 않는다.

### 일정 다시 만들기

1. 여행 계획 소유자와 대상 여행 계획을 확인한다.
2. 기존 생성 작업이 `GENERATING`이더라도 `deadline_at`을 초과한 만료 작업이면 `FAILED`로 정리한 후 새 요청을 허용한다. 만료되지 않은 활성 작업이면 중복 생성 요청을 거부한다.
3. 기존 선호 조건과 필수 장소를 유지하거나 요청 본문으로 변경한다.
4. 기존 파생 일정·경로를 교체할 정책을 적용하고 새 `ai_generation_jobs`를 생성한다.
5. 여행 계획 상태를 `GENERATING`으로 변경하고 `202 Accepted`를 반환한다.
6. 새 결과가 성공하면 일정과 경로를 저장하고 `COMPLETED`로 변경한다.
7. 실패하면 `FAILED`로 변경하고 사용자가 여행 조건 화면으로 돌아갈 수 있도록 한다.

생성 중 취소는 지원하지 않는다. 기존 일정 삭제 시점과 실패 시 이전 일정 보존 여부는 데이터 유실 가능성이 있으므로 별도 결정이 필요하다. 현재 API 명세는 기존 일정을 삭제하고 다시 생성하는 흐름에 가깝다.

### 장소 검색 및 선택

1. `region_id`, 검색어, 페이지, 크기를 검증한다.
2. 지역 범위가 반영된 검색어로 카카오맵 장소 검색 API를 호출한다.
3. 검색 결과는 최대 45건 범위에서 페이지 단위로 반환한다.
4. 검색 API 호출만으로는 장소를 저장하지 않는다.
5. 사용자가 장소를 선택하거나 여행 생성 요청에 포함했을 때 `provider`, `provider_place_id`, 카카오 응답의 `place_name`과 서비스 타입(`RESTAURANT`, `ACCOMMODATION`, `TOURISM`)을 반영한다. 카카오맵의 원본 `category`는 저장하지 않는다.

카카오맵 장애·제한 초과는 외부 연동 오류로 분류하고, 검색 결과를 MySQL에 적재해 자체 검색 인덱스로 사용하는 방식은 현재 범위에서 제외한다.

### 일정 수정 및 경로 재계산

일정 항목의 장소·순서·시간을 수정하거나 항목을 삭제하면 기존 경로가 더 이상 유효하지 않을 수 있다. 따라서 변경 API는 `route_recalculation_required`를 반환하고, 사용자가 명시적으로 경로 재계산을 요청하도록 한다.

경로 재계산은 다음 순서로 처리한다.

1. 여행 계획의 소유권과 일정 항목 수를 확인한다.
2. 각 장소의 좌표를 카카오맵에서 조회한다.
3. 이동 수단과 일정 순서를 기준으로 외부 경로 계산 API를 호출한다.
4. 성공 시 기존 `route_segments`를 새 결과로 원자적으로 교체한다.
5. 외부 호출 실패 시 기존 경로를 임의로 삭제하지 않고 오류를 반환한다.

카카오맵의 정확한 경로 API와 이동 수단별 제한은 구현 시 확인한다.

### 비동기 처리 고려 부분

```text
POST 생성 요청
  → 백엔드가 여행 계획과 generation_job 저장
  → 202 Accepted + generation_job_id 반환
  → `@Async` 작업이 AI 서버에 전체 컨텍스트 전달
  → AI 서버가 `external_job_id` 반환
  → `@Async` 작업이 AI 상태 조회 API를 주기적으로 호출
  → AI 서버가 완성된 여행 일정 반환
  → 백엔드가 응답 검증·정규화·저장
  → 작업 상태 COMPLETED 또는 FAILED 변경
  → 클라이언트가 상태 확인 후 일정 조회
```

V1에서 확정한 실행·전달 방식은 다음과 같다.

- 비동기 실행: `@Async` + 제한된 `ThreadPoolTaskExecutor`
- 클라이언트 상태 전달: 백엔드 상태 조회 API 폴링
- AI 완료 확인: 백엔드가 AI 서버 상태 조회 API를 주기적으로 호출
- 메시지 큐: V1에는 도입하지 않음
- Redis: V1에는 도입하지 않음

`@Async` 작업은 애플리케이션 프로세스 내부에서 관리된다. 서버가 재시작되면 실행 중이거나 Thread Pool 대기 큐에 있던 작업을 자동 복구하지 않는다. V1에서는 이 상황을 별도 작업 복구 시스템으로 해결하지 않고, 사용자가 다시 여행 생성 또는 일정 다시 만들기를 요청하는 방식으로 대응한다. 제한 시간을 초과한 작업은 `FAILED`로 간주하고, 기존 작업이 만료된 경우 새 생성 요청을 막지 않도록 구현한다.

AI 서버 상태 조회 API의 일시적인 오류는 다음 조회 주기에 재시도한다. 전체 생성 시간이 5분을 초과하거나 자동 재시도 한도를 초과하면 `FAILED`로 변경한다.

### 체크리스트 생성

- 완료된 여행 계획에 대해서만 생성한다.
- 여행 계획당 체크리스트 하나를 유지한다(`travel_plan_id` 유니크).
- REST API 명세의 백엔드 공개 API는 `202 Accepted`로 요청을 접수하고, 백엔드가 `@Async` 작업에서 AI 연동을 수행할 수 있다.
- 현재 AI API 계약의 `POST /api/ai/v1/checklists`는 결과를 `200 OK`로 반환하는 동기 계약이다. REST API 명세의 내부 경로 `/internal/ai/checklists/generate`를 사용하더라도 공개 API의 비동기 여부와 AI 서버 내부 호출의 동기 여부를 분리한다.
- 생성 완료 후 항목 추가·수정·삭제와 체크 상태 변경은 API 서버가 MySQL에 직접 반영한다.

### 여행 영상 생성

- 완료된 여행 계획에 대해서만 생성한다.
- AI 서버의 `POST /api/ai/v1/video-jobs`에 여행 계획 식별자, 제목, 미디어 URL, 선택 음악 정보를 전달하고 `job_id`를 저장한다.
- AI 서버의 공통 작업 상태 조회 API `GET /api/ai/v1/jobs/{job_id}`에서 `SUCCEEDED`를 확인한 뒤 결과를 반영한다.
- 생성 작업의 상태와 실패 메시지는 `travel_videos`에 저장한다.
- 성공 시 영상 URL과 썸네일 URL을 저장한다.

## API 상세 설계

상세 요청·응답 스키마는 REST API 명세서를 기준으로 하며, 아래에는 각 API의 책임·검증·상태 변화·외부 연동 정책을 기록한다. JSON 예시는 공통 응답 래퍼를 제외한 `data` payload 기준이다.

### 공통 규칙

- 모든 여행 API는 인증된 사용자만 호출할 수 있다.
- 여행 계획을 직접 또는 간접적으로 조회·수정·삭제하는 API는 대상 여행의 `user_id`가 현재 사용자와 일치하는지 확인한다.
- ID는 서버가 발급한 식별자를 사용하며, 존재하지 않는 ID와 권한이 없는 ID를 구분해 외부에 노출할지 여부는 보안 정책에 맞춰 결정한다.
- 날짜·시간은 API에서 ISO 8601 형식을 사용하고, DB 저장 시 애플리케이션의 기준 시간대를 일관되게 적용한다.
- 외부 API의 주소·좌표·원본 카테고리는 요청 처리에만 사용한다. `places`에는 `provider`, `provider_place_id`, `place_name`만 저장한다.
- 서비스 장소 타입은 `RESTAURANT`, `ACCOMMODATION`, `TOURISM` 중 하나이며, 카카오맵 `category`를 그대로 전달하거나 저장하지 않는다.
- 장시간 생성 API는 작업 생성 후 `202 Accepted`를 반환한다. 작업의 최종 성공·실패는 상태 조회 API에서 확인한다.
- 체크리스트·영상 API 명세에 기존에 사용된 `RUNNING`도 여행 도메인의 외부 상태에서는 `GENERATING`으로 통일한다.

### `GET /api/regions` — 지역 목록 조회

#### 목적

여행 생성과 장소 검색에 사용할 수 있는 서비스 지원 지역 목록을 조회한다.

#### 요청

- Query/body 없음
- 인증 필요

#### 처리

1. 서비스가 지원하는 `regions`를 조회한다.
2. V1에서는 Redis를 사용하지 않고 MySQL에서 지역 목록을 조회한다.
3. 이후 캐시를 도입하더라도 캐시 장애 시 MySQL 조회로 대체할 수 있어야 한다.

#### 성공 응답 `200 OK`

```json
{
  "regions": [
    {
      "region_id": 1,
      "name": "제주",
      "full_name": "제주특별자치도"
    }
  ]
}
```

지원 지역이 없으면 오류로 처리하지 않고 빈 배열을 반환한다.

#### 주요 오류

`401` 인증 실패, `403` 접근 불가, `429` 호출 제한 초과, `500` 내부 오류, `503` 일시적 사용 불가.

### `GET /api/places/search` — 카카오맵 장소 검색

#### 목적

특정 지역 안에서 사용자가 필수 장소 또는 일정 장소를 검색한다.

#### 요청

```text
GET /api/places/search?region_id=1&keyword=성산일출봉&page=1&size=15
```

| 파라미터 | 필수 | 설명 |
| --- | --- | --- |
| `region_id` | O | 검색 대상 서비스 지역 ID |
| `keyword` | O | 검색어. 최소 길이 등 입력 조건은 API 명세에 따른다 |
| `page` | X | 1부터 시작하는 페이지 번호 |
| `size` | X | 페이지 크기. 카카오맵 및 서비스 상한을 적용 |

#### 처리

1. 지역 존재 여부와 검색어·페이지·크기를 검증한다.
2. 지역명이 검색 범위에 반영되도록 카카오맵 키워드 검색을 호출한다.
3. 카카오 응답을 서비스 응답 DTO로 변환한다.
4. 검색 결과는 조회 API의 부수 효과로 저장하지 않는다.
5. 카카오 원본 `category`는 사용하지 않는다. 장소 타입이 필요한 경우 사용자가 선택한 서비스 타입을 별도 입력받아 `place_type`으로 정규화한다.

#### 성공 응답 `200 OK`

```json
{
  "places": [
    {
      "provider": "KAKAO",
      "provider_place_id": "123456789",
      "place_name": "성산일출봉",
      "address": "제주특별자치도 ...",
      "road_address": "제주특별자치도 ...",
      "latitude": 33.4581,
      "longitude": 126.9426
    }
  ],
  "page": 1,
  "size": 15,
  "is_end": true,
  "pageable_count": 1
}
```

검색 응답의 주소·좌표는 화면 표시와 후속 요청을 위한 일시적 값이며 DB에 저장하지 않는다. 카카오맵이 반환하는 전체 검색 결과 상한은 45건으로 제한한다.

#### 주요 오류

`400` 파라미터 형식 오류, `401` 인증 실패, `403` 접근 불가, `404` 지역 없음, `422` 검색어 검증 실패, `429` 카카오 호출 제한 초과, `502` 카카오맵 오류, `503` 서비스 일시 불가.

### `POST /api/travel-plans` — 여행 생성 요청

#### 목적

사용자의 여행 조건을 저장하고 AI 일정 생성 작업을 시작한다.

#### 요청

```json
{
  "region_id": 1,
  "arrival_datetime": "2026-10-01T10:00:00+09:00",
  "departure_datetime": "2026-10-04T18:00:00+09:00",
  "headcount": 2,
  "companion_type": "FRIENDS",
  "preference": {
    "pace_type": "BALANCED",
    "transport_type": "RENTAL_CAR",
    "budget_min": 300000,
    "budget_max": 600000,
    "budget_currency": "KRW",
    "distance_preference": 3,
    "themes": ["NATURE", "FOOD"],
    "foods": ["KOREAN"],
    "extra_request": "아침은 여유롭게 시작하고 싶어요."
  },
  "required_places": [
    {
      "provider": "KAKAO",
      "provider_place_id": "123456789",
      "place_name": "성산일출봉",
      "place_type": "TOURISM",
      "order": 1
    }
  ]
}
```

공개 여행 생성 요청에는 `address`, `road_address`, `latitude`, `longitude`를 포함하지 않는다. 백엔드는 저장된 `provider_place_id`를 기준으로 AI 작업 실행 직전에 카카오맵에서 필요한 장소 정보를 조회하고, 주소·좌표를 내부 AI 요청 DTO에만 일시적으로 포함한다. 클라이언트가 전달한 주소·좌표를 장소의 기준값으로 신뢰하지 않는다.

#### 장소 타입 검증

- `place_type`은 `RESTAURANT`, `ACCOMMODATION`, `TOURISM` 중 하나만 허용한다.
- 일반 식당은 `RESTAURANT`로 분류한다.
- 숙박 시설은 `ACCOMMODATION`으로 분류한다.
- 그 외 장소는 모두 `TOURISM`으로 분류한다.
- 간식·디저트·간식 맛집 등은 `RESTAURANT`로 세분화하지 않고 `TOURISM`으로 통일한다.
- 카카오맵의 원본 `category` 값은 검증 기준이 아니다.

#### 처리

1. 인증·소유자 정보를 확인한다.
2. 지역, 여행 기간, 인원, 동행자, 예산, 선호값을 검증한다.
3. 필수 장소 ID 중복과 순서를 검증하고 서비스 타입을 정규화한다.
4. 하나의 트랜잭션으로 여행 계획, 선호 조건, 선호 테마·음식, 장소 연결, 생성 작업을 저장한다.
5. 여행 계획과 생성 작업을 `GENERATING`으로 저장한다.
6. 트랜잭션 커밋 이후 `@Async`와 `ThreadPool`를 통해 AI 작업을 전달한다.
7. `@Async` 작업이 저장된 장소 ID를 기준으로 카카오맵에서 AI 요청에 필요한 주소·좌표를 조회하고, 내부 요청 DTO를 생성한다.
8. `@Async` 작업이 AI 작업 생성 API를 호출하고, 응답으로 받은 `external_job_id`를 `ai_generation_jobs`에 저장한다.
9. `@Async` 작업이 AI 작업 상태 조회 API를 주기적으로 호출한다.
10. AI 결과 반영 시 일정 날짜·항목·경로를 저장하고 작업과 여행 계획을 `COMPLETED`로 변경한다.

#### 성공 응답 `202 Accepted`

```json
{
  "travel_plan_id": 55,
  "generation_job_id": 101,
  "status": "GENERATING"
}
```

#### 주요 오류

`400` 요청 형식 오류, `401` 인증 실패, `403` 접근 불가, `404` 지역 없음, `409` 중복 필수 장소 또는 활성 생성 작업 존재, `422` 도메인 값 검증 실패, `500` 저장 오류, `502` AI·카카오맵 연동 오류, `503` 의존 시스템 사용 불가.

### `GET /api/ai-generation-jobs/{generation_job_id}` — AI 생성 상태 조회

#### 목적

여행 일정 생성 작업의 현재 상태와 실패 메시지를 조회한다. 클라이언트가 폴링할 수 있는 기준 API이며, AI 서버 상태 조회 API를 직접 호출하지 않고 백엔드 `ai_generation_jobs`에 저장된 상태를 반환한다.

#### 요청

- Path: `generation_job_id`
- Body 없음
- 해당 작업이 현재 사용자 소유의 여행에 연결되어 있는지 확인

#### 성공 응답 `200 OK`

```json
{
  "generation_job_id": 101,
  "job_type": "ITINERARY_GENERATION",
  "status": "GENERATING",
  "travel_plan_id": 55,
  "error_message": null
}
```

작업이 실패한 경우에도 작업 리소스가 존재하면 HTTP `200`과 `status: FAILED`를 반환한다.

AI 명세의 `QUEUED`와 `RUNNING`은 모두 여행 API의 `GENERATING`으로 매핑하고, `SUCCEEDED`는 일정 결과 저장 성공 후 `COMPLETED`, `FAILED`는 재시도 한도 확인 후 `FAILED`로 매핑한다. 현재 응답에는 세 가지 공개 상태만 포함하며, `stage`와 `progress`는 단계별 상태 저장 구조를 도입할 때 확장한다.

#### 주요 오류

`400` 잘못된 작업 ID, `401` 인증 실패, `403` 소유권 부족, `404` 작업 없음, `409` 작업 상태를 조회할 수 없는 충돌, `500` 내부 오류, `503` 일시 불가.

### `GET /api/travel-plans/{travel_plan_id}` — 여행 생성 상태 조회

#### 목적

여행 계획을 기준으로 생성 상태를 조회한다. 결과 화면 진입 전 작업 상태를 확인할 때 사용한다.

#### 성공 응답 `200 OK`

```json
{
  "travel_plan_id": 55,
  "title": "제주도 여행",
  "status": "COMPLETED",
  "generation_job_id": 101,
  "error_message": null
}
```

`GENERATING`, `COMPLETED`, `FAILED`를 반환한다. 실패 상태는 리소스 자체가 존재하므로 HTTP `200`으로 응답한다.

#### 주요 오류

`400` 잘못된 여행 ID, `401` 인증 실패, `403` 소유권 부족, `404` 여행 계획 없음, `500` 내부 오류, `503` 일시 불가.

### `GET /api/travel-plans/{travel_plan_id}/itinerary` — 일정 조회

#### 목적

AI 생성이 완료된 여행의 날짜별 일정과 장소 간 경로를 조회한다.

#### 처리

1. 여행 계획의 소유권과 상태를 확인한다.
2. 상태가 `COMPLETED`가 아니면 일정을 반환하지 않는다.
3. `itinerary_days`, `itinerary_items`, `route_segments`를 조회해 날짜·순서 기준으로 정렬한다.
4. 응답에 주소·좌표가 필요하면 카카오맵에서 읽기 시 보강한다. 해당 값을 DB에 저장하지 않는다.

#### 성공 응답 `200 OK`

```json
{
  "travel_plan_id": 55,
  "days": [
    {
      "itinerary_day_id": 501,
      "day_number": 1,
      "date": "2026-10-01",
      "items": [
        {
          "itinerary_item_id": 9001,
          "travel_plan_place_id": 7001,
          "place_name": "성산일출봉",
          "place_type": "TOURISM",
          "address": "제주특별자치도 ...",
          "start_time": "11:00",
          "end_time": "13:00",
          "item_type": "PLACE"
        }
      ],
      "routes": [
        {
          "route_segment_id": 3001,
          "from_itinerary_item_id": 9001,
          "to_itinerary_item_id": 9002,
          "transport_type": "CAR",
          "duration_minutes": 25,
          "distance_meter": 12000,
          "cost": 0,
          "sort_order": 1
        }
      ]
    }
  ]
}
```

#### 주요 오류

`401` 인증 실패, `403` 소유권 부족, `404` 여행 계획 없음, `409` 생성 중 또는 생성 실패로 일정 미준비, `500` 조회 오류, `503` 외부 정보 보강 불가.

### `PATCH /api/itinerary-items/{itinerary_item_id}` — 일정 항목 수정

#### 목적

생성된 일정의 장소, 순서, 시작·종료 시간을 수정한다.

#### 요청

```json
{
  "travel_plan_place_id": 7002,
  "sequence": 2,
  "start_time": "14:00",
  "end_time": "16:00"
}
```

#### 처리

1. 일정 항목과 대상 여행의 소유권을 확인한다.
2. `travel_plan_place_id`가 동일 여행에 속하는지 확인한다.
3. 해당 날짜에서 순서가 중복되지 않는지, 시간 범위가 유효한지 검증한다.
4. 일정 항목을 트랜잭션으로 수정한다.
5. 기존 경로는 자동으로 새로 계산하지 않고 `route_recalculation_required: true`를 반환한다.

#### 성공 응답 `200 OK`

```json
{
  "itinerary_item_id": 9001,
  "travel_plan_place_id": 7002,
  "sequence": 2,
  "start_time": "14:00",
  "end_time": "16:00",
  "route_recalculation_required": true
}
```

#### 주요 오류

`400` 요청 형식 오류, `401` 인증 실패, `403` 소유권 부족, `404` 일정 항목·장소 없음, `409` 순서 충돌, `422` 시간·값 검증 실패, `500` 수정 오류, `503` 일시 불가.

### 8.9 `PATCH /api/itinerary-items/{itinerary_item_id}/completion` — 일정 항목 완료 상태 수정

#### 요청

```json
{
  "is_completed": true
}
```

#### 처리 및 응답

- 일정 항목 소유권을 확인한다.
- 현재 API 계약의 여행 상태 조건에 따라 완료 가능한 여행인지 검증한다.
- `itinerary_item_id`와 변경된 `is_completed`를 반환한다.

```json
{
  "itinerary_item_id": 9001,
  "is_completed": true
}
```

#### 주요 오류

`400` 요청 형식 오류, `401` 인증 실패, `403` 소유권 부족, `404` 일정 항목 없음, `409` 완료 처리할 수 없는 여행 상태, `500` 수정 오류, `503` 일시 불가.

### `DELETE /api/itinerary-items/{itinerary_item_id}` — 일정 항목 삭제

#### 처리

1. 일정 항목과 여행 소유권을 확인한다.
2. 해당 날짜에 최소 1개의 일정 항목이 남는지 검증한다.
3. 일정 항목과 직접 연결된 기존 경로 구간을 함께 정리한다.
4. 여행의 전체 경로는 자동 재계산하지 않고 재계산 필요 상태를 반환한다.

#### 성공 응답 `200 OK`

```json
{
  "itinerary_item_id": 9001,
  "route_recalculation_required": true
}
```

#### 주요 오류

`401` 인증 실패, `403` 소유권 부족, `404` 일정 항목 없음, `409` 하루 최소 일정 수 위반, `500` 삭제 오류, `503` 일시 불가.

### `POST /api/travel-plans/{travel_plan_id}/routes/recalculate` — 경로 재계산

#### 목적

일정 수정·삭제·장소 교체 이후 일정 순서에 맞춰 이동 경로를 다시 계산한다.

#### 요청

- Body 없음
- 여행 계획의 소유권 확인

#### 처리

1. 여행 계획에 경로 계산이 가능한 일정 항목 수가 있는지 확인한다.
2. 일정 순서에 따라 장소의 좌표를 카카오맵에서 조회한다.
3. 이동 수단과 순서를 기준으로 카카오맵 경로 API를 호출한다.
4. 외부 호출이 성공한 경우 짧은 DB 트랜잭션에서 `route_segments`를 새 결과로 교체한다.
5. 외부 호출이 실패한 경우 기존 경로를 임의로 삭제하지 않고 오류를 반환한다.

#### 성공 응답 `200 OK`

```json
{
  "travel_plan_id": 55,
  "routes": [
    {
      "route_segment_id": 3101,
      "from_itinerary_item_id": 9001,
      "to_itinerary_item_id": 9002,
      "transport_type": "CAR",
      "duration_minutes": 25,
      "distance_meter": 12000,
      "cost": 0,
      "sort_order": 1
    }
  ]
}
```

#### 주요 오류

`401` 인증 실패, `403` 소유권 부족, `404` 여행 계획 없음, `409` 경로 계산에 필요한 일정 부족, `422` 경로 계산 결과 검증 실패, `500` 저장 오류, `502` 카카오맵 경로 API 오류, `503` 일시 불가.

### `POST /api/travel-plans/{travel_plan_id}/regeneration` — 일정 다시 만들기

#### 목적

기존 여행 조건 또는 사용자가 수정한 조건으로 새로운 AI 일정을 생성한다.

#### 요청

여행 생성 API와 동일한 구조를 사용한다.

```json
{
  "region_id": 1,
  "arrival_datetime": "2026-10-01T10:00:00+09:00",
  "departure_datetime": "2026-10-04T18:00:00+09:00",
  "headcount": 2,
  "companion_type": "FRIENDS",
  "preference": { "pace_type": "BALANCED", "themes": ["NATURE"] },
  "required_places": [
    {
      "provider": "KAKAO",
      "provider_place_id": "123456789",
      "place_name": "성산일출봉",
      "place_type": "TOURISM",
      "order": 1
    }
  ]
}
```

#### 처리

1. 여행 계획 소유권과 현재 생성 작업 상태를 확인한다.
2. 기존 작업이 `GENERATING`이더라도 `deadline_at`을 초과한 만료 작업이면 `FAILED`로 정리한다. 만료되지 않은 활성 작업이면 중복 요청을 거부한다.
3. 기존 선호·필수 장소를 유지하거나 새 요청으로 변경한다.
4. 기존 파생 일정과 경로의 교체 시점은 별도 정책에 따른다.
5. 새 생성 작업을 저장하고 여행 계획 상태를 `GENERATING`으로 변경한다.
6. 커밋 이후 `@Async`와 `ThreadPoolTaskExecutor`를 통해 AI 작업을 전달한다.

#### 성공 응답 `202 Accepted`

```json
{
  "travel_plan_id": 55,
  "generation_job_id": 102,
  "status": "GENERATING"
}
```

생성 중 취소는 지원하지 않는다. 실패 시 이전 일정 보존 여부는 `Open Questions`에서 결정한다.

#### 주요 오류

`400` 요청 형식 오류, `401` 인증 실패, `403` 소유권 부족, `404` 여행 계획·지역 없음, `409` 활성 생성 작업 또는 교체 불가 상태, `422` 조건 검증 실패, `500` 저장 오류, `502` AI·카카오맵 오류, `503` 일시 불가.

### `PATCH /api/itinerary-items/{itinerary_item_id}/place` — 일정 장소 교체

#### 요청

```json
{
  "place": {
    "provider": "KAKAO",
    "provider_place_id": "987654321",
    "place_name": "협재해수욕장",
    "place_type": "TOURISM"
  }
}
```

#### 처리

1. 일정 항목과 여행 계획의 소유권을 확인한다.
2. 새 장소의 제공자·장소 ID·이름과 서비스 타입을 검증한다.
3. 동일 여행에서 중복 장소가 되는지 확인한다.
4. `places`를 제공자와 장소 ID로 조회하거나 생성하고, 이름을 저장한다.
5. 카카오 원본 `category`, 주소, 좌표는 저장하지 않는다.
6. 일정 항목의 장소 연결을 변경하고 경로 재계산 필요 여부를 반환한다. 주소·좌표가 필요한 경우 백엔드가 `provider_place_id`로 카카오맵에서 다시 조회하며, 요청 본문에 포함된 외부 위치 정보는 저장하지 않는다.

#### 성공 응답 `200 OK`

```json
{
  "itinerary_item_id": 9001,
  "travel_plan_place_id": 7003,
  "place_name": "협재해수욕장",
  "place_type": "TOURISM",
  "route_recalculation_required": true
}
```

#### 주요 오류

`400` 요청 형식 오류, `401` 인증 실패, `403` 소유권 부족, `404` 일정 항목 없음, `409` 여행 내 장소 중복, `422` 서비스 타입·장소 값 검증 실패, `500` 저장 오류, `502` 카카오맵 오류, `503` 일시 불가.

### `GET /api/travel-plans` — 여행 목록 조회

#### 요청

```text
GET /api/travel-plans?page=1&size=10&status=COMPLETED
```

| 파라미터 | 설명 |
| --- | --- |
| `page` | 페이지 번호 |
| `size` | 페이지 크기 |
| `status` | `GENERATING`, `COMPLETED`, `FAILED` 필터 |

#### 처리 및 응답

- 현재 사용자 소유의 여행만 조회한다.
- 생성일 또는 여행 시작일 기준 정렬을 API 명세에 맞춰 고정한다.
- 결과에는 여행 ID, 제목, 도착·출발 일시, 인원, 상태 등을 포함한다.

```json
{
  "travel_plans": [
    {
      "travel_plan_id": 55,
      "title": "제주도 여행",
      "arrival_datetime": "2026-10-01T10:00:00+09:00",
      "departure_datetime": "2026-10-04T18:00:00+09:00",
      "headcount": 2,
      "status": "COMPLETED"
    }
  ],
  "page": 1,
  "size": 10,
  "total_elements": 1,
  "total_pages": 1
}
```

현재 명세는 여행 목록과 여행 이력 조회가 동일한 경로를 사용하고 `trip_type` 필터를 추가로 사용한다. 두 기능의 필터·정렬·응답이 달라지면 경로 또는 명세를 분리한다.

#### 주요 오류

`400` 페이지·필터 검증 실패, `401` 인증 실패, `500` 조회 오류, `503` 일시 불가.

### `GET /api/travel-plans/{travel_plan_id}/detail` — 여행 상세 조회

#### 처리

여행 계획, 선호 조건, 필수 장소를 한 번에 조회한다. 모든 데이터는 대상 여행의 소유권을 확인한 후 반환한다.

#### 성공 응답 `200 OK`

```json
{
  "travel_plan_id": 55,
  "region_id": 1,
  "title": "제주도 여행",
  "arrival_datetime": "2026-10-01T10:00:00+09:00",
  "departure_datetime": "2026-10-04T18:00:00+09:00",
  "headcount": 2,
  "companion_type": "FRIENDS",
  "status": "COMPLETED",
  "preference": {
    "pace_type": "BALANCED",
    "transport_type": "RENTAL_CAR",
    "budget_min": 300000,
    "budget_max": 600000,
    "distance_preference": 3,
    "themes": ["NATURE"],
    "foods": ["KOREAN"],
    "extra_request": "아침은 여유롭게 시작하고 싶어요."
  },
  "required_places": [
    {
      "provider": "KAKAO",
      "provider_place_id": "123456789",
      "place_name": "성산일출봉",
      "place_type": "TOURISM",
      "order": 1
    }
  ]
}
```

상세 응답에 주소·좌표를 포함해야 한다면 카카오맵 실시간 보강으로 제공하고, 저장된 값인 것처럼 반환하지 않는다. 원본 카테고리는 반환하지 않는다.

#### 주요 오류

`401` 인증 실패, `403` 소유권 부족, `404` 여행 계획 없음, `500` 조회 오류, `503` 외부 정보 보강 불가.

### `DELETE /api/travel-plans/{travel_plan_id}` — 여행 삭제

#### 처리

1. 여행 계획 소유권과 생성 상태를 확인한다.
2. `GENERATING`이면 AI 작업과 로컬 데이터의 처리 정책에 따라 삭제를 제한한다.
3. 여행 계획에 종속된 선호·장소 연결·일정·경로·생성 작업·체크리스트를 정리한다.
4. 여러 여행에서 공유되는 `places` 기준 데이터는 참조가 남아 있을 수 있으므로 함께 삭제하지 않는다.

현재 API 명세는 cascade 또는 soft delete 표현이 혼재하고, ERD에는 여행 계획용 `deleted_at`이 명확하지 않다. 실제 구현 전 물리 삭제와 논리 삭제 중 하나를 결정한다.

#### 주요 오류

`401` 인증 실패, `403` 소유권 부족, `404` 여행 계획 없음, `409` 생성 중 삭제 불가, `500` 삭제 오류, `503` 일시 불가.

### `POST /api/travel-plans/{travel_plan_id}/checklists/generation` — 체크리스트 생성

#### 처리

- 여행 계획이 `COMPLETED`인지 확인한다.
- 기존 체크리스트가 있으면 새 작업을 만들지 않고 기존 결과를 반환한다.
- 기존 생성 작업이 실행 중이면 중복 요청을 거부한다.
- 새 작업을 AI 서버에 전달하고 `GENERATING` 상태를 저장한다.
- AI 결과의 항목은 `content`, `is_checked`, `sort_order`로 정규화한다.

#### 응답

- 기존 체크리스트 존재: `200 OK`
- 새 생성 작업 접수: `202 Accepted`

```json
{
  "travel_plan_id": 55,
  "status": "GENERATING",
  "checklist_id": null
}
```

여행 미완료, 이미 실행 중인 작업은 `409`로 처리한다. AI 요청 오류는 `502`, 서버 일시 장애는 `503`으로 처리한다.

### `GET /api/travel-plans/{travel_plan_id}/checklist` — 체크리스트 조회

#### 처리 및 응답

- 여행 소유권을 확인한다.
- 체크리스트 생성 중이면 결과가 없더라도 `GENERATING` 상태를 반환한다.
- 생성 완료 시 항목을 `order` 순서로 반환한다.

```json
{
  "checklist_id": 801,
  "travel_plan_id": 55,
  "status": "COMPLETED",
  "title": "제주 여행 준비물",
  "items": [
    {
      "checklist_item_id": 8101,
      "content": "신분증 준비",
      "is_checked": false,
      "sort_order": 1
    }
  ]
}
```

체크리스트가 아직 생성되지 않았으면 `404`, 여행 계획이 없으면 `404`, 권한이 없으면 `403`을 반환한다.

### `PATCH /api/checklist-items/{checklist_item_id}` — 체크리스트 완료 상태 수정

#### 요청 및 처리

```json
{
  "is_checked": true
}
```

체크리스트 항목과 여행 계획의 소유권을 확인한 후 `is_checked`만 수정한다. 콘텐츠 수정과 다른 API로 분리해 책임을 명확히 한다.

#### 성공 응답 `200 OK`

```json
{
  "checklist_item_id": 8101,
  "is_checked": true
}
```

주요 오류는 `401`, `403`, `404`, `422`, `500`이다.

### `POST /api/travel-plans/{travel_plan_id}/checklist/items` — 체크리스트 항목 추가

#### 요청 및 처리

```json
{
  "content": "보조 배터리 준비"
}
```

여행 소유권과 체크리스트 존재 여부를 확인하고 새 항목을 저장한다. `is_checked`는 `false`로, `sort_order`는 마지막 순서 다음 값으로 설정한다.

#### 성공 응답 `201 Created`

```json
{
  "checklist_item_id": 8102,
  "content": "보조 배터리 준비",
  "is_checked": false,
  "order": 2
}
```

### `PATCH /api/checklist-items/{checklist_item_id}/content` — 체크리스트 항목 내용 수정

#### 요청 및 처리

```json
{
  "content": "보조 배터리와 충전 케이블 준비"
}
```

내용의 공백·길이 조건을 검증한 뒤 항목 내용만 수정한다. 완료 상태는 변경하지 않는다.

#### 성공 응답 `200 OK`

```json
{
  "checklist_item_id": 8102,
  "content": "보조 배터리와 충전 케이블 준비"
}
```

### `DELETE /api/checklist-items/{checklist_item_id}` — 체크리스트 항목 삭제

항목과 여행 소유권을 확인한 뒤 삭제한다. 삭제 후 `sort_order`를 재정렬할지 여부는 클라이언트 표시 정책에 맞춰 결정한다.

#### 성공 응답 `200 OK`

```json
{
  "checklist_item_id": 8102
}
```

### `POST /api/travel-plans/{travel_plan_id}/videos/generation` — 여행 영상 생성

#### 처리

- 여행 계획이 `COMPLETED`인지 확인한다.
- 기존 완료 영상이 있으면 중복 생성하지 않고 기존 결과를 반환한다.
- 이미 `GENERATING`인 작업이 있으면 중복 요청을 거부한다.
- AI 서버에 여행 계획 ID, 제목, 미디어 URL, 선택 음악 정보를 전달한다.
- 영상 생성 중에는 `travel_videos.status`를 `GENERATING`으로 관리한다.

#### 응답

- 기존 영상 존재: `200 OK`
- 새 작업 접수: `202 Accepted`

```json
{
  "travel_plan_id": 55,
  "status": "GENERATING",
  "video_id": null
}
```

미디어 형식 오류는 `400` 또는 `422`, 여행 미완료·중복 작업은 `409`, AI 연동 오류는 `502`, 일시 장애는 `503`으로 처리한다.

### `GET /api/travel-plans/{travel_plan_id}/videos` — 여행 영상 조회

#### 성공 응답 `200 OK`

```json
{
  "travel_plan_id": 55,
  "status": "COMPLETED",
  "video_url": "https://example.com/video/55.mp4",
  "thumbnail_url": "https://example.com/video/55.jpg",
  "error_message": null
}
```

영상 생성 중이면 URL 없이 `GENERATING`을 반환하고, 실패하면 URL 없이 `FAILED`와 사용자용 오류 메시지를 반환한다. 생성 요청 자체가 없으면 `404`로 처리한다.

### `POST /api/travel-plans/{travel_plan_id}/videos/regeneration` — 여행 영상 다시 생성

기존 영상이 있더라도 새 영상 작업을 생성한다. 여행 완료 여부와 기존 영상 생성 작업의 활성 여부를 먼저 검증한다. 응답은 새 `video_id` 또는 생성 작업 ID와 `GENERATING` 상태를 포함한 `202 Accepted`로 한다. 상세한 미디어 교체·기존 URL 보존 정책은 영상 저장 정책과 함께 결정한다.

### `GET /api/travel-plans/{travel_plan_id}/music` — 여행 음악 조회

여행에 저장된 음악 추천 결과가 있을 때 음악 ID, 제목, 아티스트, YouTube URL 등을 반환한다. 결과가 없으면 `404`를 반환한다.

### API 상태 코드 원칙

- `202`: 장시간 생성 작업이 접수됨
- `200`: 상태·결과 조회 성공. 작업 상태가 `FAILED`인 경우도 리소스가 존재하면 `200`
- `201`: 체크리스트 항목 등 하위 리소스 생성 성공
- `400`/`422`: 요청 형식 또는 도메인 값 검증 실패
- `401`/`403`: 인증 실패 또는 소유권 부족
- `404`: 지역·여행·일정·생성 작업 등 대상 리소스 없음
- `409`: 생성 중, 일정 미완료, 중복 작업, 경로 계산 불가 등 현재 상태와 충돌
- `502`: 카카오맵·AI 등 외부 시스템 응답 오류
- `503`: 서버 또는 의존 시스템을 현재 사용할 수 없음

## 트랜잭션 및 멱등성

### 로컬 데이터 트랜잭션

- 여행 생성 요청의 계획·선호·장소 연결·생성 작업 생성은 하나의 트랜잭션으로 처리한다.
- AI 성공 결과의 날짜·일정 항목·경로 저장과 상태 변경은 하나의 트랜잭션으로 처리한다.
- 경로 재계산은 성공한 새 경로를 기준으로 기존 경로와 원자적으로 교체한다.
- 공용 `places`를 삭제해도 다른 여행 계획의 장소 연결에는 영향을 주지 않도록 한다.

### 중복 요청 방지

- 클라이언트 또는 서버가 생성 요청에 멱등성 키를 부여한다.
- 동일 여행 계획에 활성 상태의 일정 생성 작업이 하나만 존재하도록 애플리케이션 검증과 DB 제약을 함께 검토한다.
- AI 서버 호출에도 AI 명세의 `Idempotency-Key`를 사용하고, 외부 작업 ID를 내부 `ai_generation_jobs`와 연결한다.
- AI 상태를 여러 번 조회해도 동일 결과를 두 번 저장하지 않도록 `external_job_id`와 결과 반영 상태를 확인한다.

### 비동기 작업 안정성

- `@Async` 메서드는 같은 클래스 내부에서 직접 호출하지 않고 Spring 프록시를 통해 호출한다.
- `ThreadPool`의 스레드 수와 대기 큐 용량을 제한하여 AI 작업 동시 실행 수를 통제한다.
- 작업 제출이 거부되면 `ai_generation_jobs`를 성공으로 남기지 않고 오류를 기록한다.
- AI 작업 생성 요청의 응답을 받지 못한 경우 중복 작업이 생성되지 않도록 AI API의 `Idempotency-Key` 동작을 사용한다.
- 서버 재시작으로 유실된 `@Async` 작업은 V1에서 자동 복구하지 않는다. 제한 시간 초과 작업은 `FAILED`로 처리하여 사용자가 재생성을 요청할 수 있게 한다.

## 10. 이외 고려사항

### 보안

- AI 서버와 카카오맵 API 키는 코드나 응답에 노출하지 않는다.
- 사용자가 입력한 추가 요청은 로그에 원문을 남길 때 개인정보와 민감정보를 고려한다.
- AI 요청의 주소·위도·경도는 내부 DTO에만 일시적으로 포함하고 MySQL, 로그, 재시도 데이터에 저장하지 않는다.
- 외부 API 오류 응답을 그대로 사용자에게 노출하지 않고 내부 오류와 사용자 메시지를 분리한다.

### 주소·좌표 보존 범위

`places`와 여행 관련 영속 테이블에는 `latitude`, `longitude`, `address`, `road_address`를 저장하지 않는다. 공개 여행 생성 요청에도 해당 값을 기준 데이터로 포함하지 않으며, `provider_place_id`로 카카오맵에서 필요한 정보를 다시 조회한다.

AI 요청 DTO에 주소·좌표가 필요할 경우 다음 범위에서만 사용한다.

1. `@Async` 작업이 AI 서버 호출 직전에 카카오맵에서 조회한다.
2. 조회 결과를 메모리상의 내부 DTO에 포함해 AI 서버에 전달한다.
3. AI 요청 완료 후 백엔드에서 해당 값을 별도로 저장하지 않는다.
4. 작업 재시도 시 장소 ID로 카카오맵 정보를 다시 조회한다.

V1에는 메시지 큐와 Redis를 도입하지 않으므로 비동기 작업 저장 데이터에는 작업 ID와 여행 ID 등 최소 식별자만 포함한다. AI 서버가 비동기 처리를 위해 요청 정보를 보관하는 기간과 삭제 정책은 AI 서버 담당자와 협의한다.

### 성능 및 비용

- V1에서는 Redis를 사용하지 않는다. 지역 목록과 반복 조회되는 외부 데이터의 캐시는 트래픽과 병목을 확인한 후 별도로 검토한다.
- 장소 검색은 카카오맵의 페이지·호출 제한을 준수한다.
- 자동 재시도는 최대 3회와 전체 5분 제한을 함께 적용한다.
- 여행 목록 조회에는 사용자·상태·생성일 기준 인덱스를 검토한다.
- AI 상태 조회는 일정한 주기로 수행하되, 동일 작업에 대한 불필요한 중복 호출을 줄이도록 작업별 다음 조회 시각을 관리한다.

## 11. Open Questions

| 번호 | 질문 | 현재 상태 |
| --- | --- | --- |
| 1 | AI 서버 배포 base URL과 상태 조회 권장 주기는 무엇인가? | API 경로·응답 형식은 AI API 문서에 정의되어 있고, 배포 환경·조회 주기는 AI 담당자와 확정 필요 |
| 2 | AI 상태 `FAILED` 시 재시도는 동일 외부 작업 재조회인가, 새 외부 작업 생성인가? | AI API 계약 확정 필요 |
| 3 | AI 작업 생성 요청의 `Idempotency-Key` 동작과 외부 작업 ID 보존 기간은 무엇인가? | AI 담당자와 확인 필요 |
| 4 | V3 단계별 진행 상태를 별도 테이블·JSON·AI 응답 조합 중 어떤 방식으로 저장할 것인가? | 현재는 공개 상태만 저장 |
| 5 | 여행 영상의 `media_urls`는 어느 도메인이 생성·관리하는가? | 업로드/보관 경계 미정 |

## 12. Glossary

| 용어 | 설명 |
| --- | --- |
| 여행 계획(`Travel Plan`) | 여행 기간·지역·동행자·생성 상태를 포함하는 사용자 단위 여행 |
| 여행 선호(`Travel Preference`) | 속도, 이동 수단, 예산, 거리, 테마, 음식 등 생성 조건 |
| 필수 장소(`Required Place`) | 사용자가 일정에 포함하기를 요청한 장소 |
| 여행 장소(`Travel Plan Place`) | 공용 장소와 특정 여행 계획을 연결하고 서비스 타입·역할·순서를 기록하는 데이터 |
| 일정 일자(`Itinerary Day`) | 여행 날짜별 일정 그룹 |
| 일정 항목(`Itinerary Item`) | 특정 날짜에 방문할 장소와 방문 시간 |
| 경로 구간(`Route Segment`) | 두 일정 항목 사이의 이동 정보 |
| 생성 작업(`AI Generation Job`) | AI 서버에 전달된 여행·체크리스트·영상 생성 작업 |
| 생성 단계(`Stage`) | 장소 추천, 숙소 계산, 경로 연결 등 생성 중 세부 단계 |
| 서비스 장소 타입(`Place Type`) | `RESTAURANT`, `ACCOMMODATION`, `TOURISM`으로 구성된 AUDIGO의 장소 분류값 |
| 제공자 장소 ID(`Provider Place ID`) | 카카오맵 등 외부 제공자가 부여한 장소 식별자 |
| 읽기 시 보강(`Read-time Enrichment`) | 저장하지 않은 주소·좌표 등을 외부 API에서 조회해 응답에 보충하는 방식 |
| 멱등성 키(`Idempotency Key`) | 같은 요청을 여러 번 보내도 작업이 중복 생성되지 않도록 하는 키 |
