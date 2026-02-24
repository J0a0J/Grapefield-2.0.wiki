
> GrapeField 2.0 데이터베이스 설계

---

## 설계 의도

조회 성능 최적화와 외부 API 데이터의 유연한 연동을 최우선으로 설계했습니다.  
공연 기본/상세 정보를 1:1 테이블 분리하여 목록 조회 부하를 줄이고,  
외부 API 데이터인 박스오피스는 Soft Link로 연결하여 수집 장애 시에도 기존 데이터에 영향이 없도록 했습니다.

**성능 최적화 요약**
- `performances`: 가벼운 메타데이터 위주 → 목록 조회(인덱스 기반 조회) 최적화
- `performance_detail`: 무거운 텍스트 위주 → 상세 조회 시에만 접근(I/O 절약)

---

## 전체 ERD

```mermaid
erDiagram
    users {
        bigint idx PK
        varchar email UK
        varchar password
        varchar username UK
        varchar profile_img
        varchar login_type
        varchar provider_id
        boolean is_email_verified
        datetime created_at
        datetime updated_at
    }
    performances {
        bigint idx PK
        varchar performance_id UK
        varchar title
        varchar subtitle
        varchar start_date
        varchar end_date
        varchar venue_name
        varchar genre_name
        varchar state
        varchar area
        varchar ticket_price
        varchar poster_url
        datetime created_at
    }
    performance_detail {
        bigint idx PK
        bigint performance_id FK
        text cast_info
        text crew_info
        varchar runtime
        varchar age_limit
        text show_times
        varchar producer
        varchar agency
        text story
        varchar venue_id
        varchar is_daehakro
        text ticket_urls
        text intro_image_urls
    }
    box_office {
        bigint idx PK
        int rnum
        varchar performance_id
        varchar genre
        datetime updated_at
    }
    chat_room {
        bigint idx PK
        varchar category UK
        varchar title
        varchar description
        datetime created_at
    }
    chat_message {
        bigint idx PK
        bigint room_idx FK
        bigint user_idx FK
        text content
        datetime created_at
    }
    email_verify {
        bigint idx PK
        bigint user_idx FK
        varchar email
        varchar verify_code
        datetime expires_at
        tinyint is_verified
        datetime created_at
    }

    performances ||--|| performance_detail : "1:1"
    chat_room ||--o{ chat_message : "1:N"
    users ||--o{ chat_message : "1:N"
    users ||--o{ email_verify : "1:N"
    performances }o--o{ box_office : "느슨한 연결"
```

---

## 핵심 설계 결정

### 1. performances ↔ performance_detail 1:1 테이블 분리
목록 조회 시 줄거리, 이미지 URL 등 대용량 TEXT 컬럼 로딩을 방지하기 위해 테이블을 분리했습니다.  
현재 공연 데이터 5,000건 이상으로, 목록 API는 performances만 조회하고 상세 페이지 진입 시에만 performance_detail을 JOIN합니다.

### 2. box_office Soft Link (FK 없는 느슨한 연결)
KOPIS API에서 수집한 박스오피스 데이터는 물리적 FK 없이 `performance_id` 문자열로 연결했습니다.  
FK 제약이 없으므로 수집 실패나 공연 데이터 미존재 시에도 기존 데이터에 영향을 주지 않으며, 배치 처리 성능도 향상됩니다.  
`(performance_id, genre)` 복합 Unique 제약으로 중복 수집을 방지합니다.

### 3. 채팅 세션 분리 (DB + Redis)
채팅 메시지 이력은 `chat_message` 테이블에 영구 저장하되, 실시간 접속자 세션은 Redis SET으로 관리합니다.  
Redis는 애플리케이션 서버와 별도 프로세스로 동작하므로, 애플리케이션 서버 재시작 시에도 세션 데이터가 유지됩니다.  
Redis SET 자료구조의 특성상 접속자 수 조회 및 멤버 존재 확인이 O(1)로 처리됩니다.

---

## 인덱싱 전략

| 테이블 | 컬럼 | 인덱스 종류 | 목적 |
|--------|------|------------|------|
| performances | idx | PK | 기본 조회 |
| performances | performance_id | Unique | KOPIS API 중복 수집 방지, 빠른 단건 조회 |
| performance_detail | performance_id | Unique | performances와 1:1 조인 성능 |
| users | email | Unique | 로그인 시 이메일 조회 성능, 중복 가입 방지 |
| users | username | Unique | 사용자명 중복 방지 |
| box_office | (performance_id, genre) | Composite Unique | 장르별 박스오피스 중복 수집 방지 |
| chat_room | category | Unique | 장르별 채팅방 단건 조회 |
| chat_message | room_idx | FK Index | 특정 채팅방 메시지 목록 조회 |
| chat_message | user_idx | FK Index | 사용자별 메시지 조회 |
| email_verify | user_idx | FK Index | 사용자별 인증 이력 조회 |

---

## 데이터 사전

### performances (공연 기본 정보)

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| idx | bigint | PK, AUTO_INCREMENT | 내부 식별자 |
| performance_id | varchar(255) | UK, NOT NULL | KOPIS API 공연 고유 ID (외부 키) |
| title | varchar(300) | NOT NULL | 공연명 (300자: 장문 제목 대응) |
| start_date | varchar(255) | NULL | 공연 시작일 (KOPIS 문자열 그대로 저장) |
| end_date | varchar(255) | NULL | 공연 종료일 |
| state | varchar(255) | NULL | 공연 상태 (공연중/공연완료 등) |
| genre_name | varchar(255) | NULL | 장르명 |

> `start_date`, `end_date`를 DATE 타입이 아닌 varchar로 저장한 이유: KOPIS API 응답이 문자열 형식이며, 변환 시 예외 처리 부담을 줄이기 위해 원본 형태 유지  
> **Trade-off**: varchar 저장 시 날짜 범위 쿼리에서 문자열 비교가 발생하여 성능 저하 및 포맷 혼재 문제가 생길 수 있습니다. 현재는 OpenSearch에서 날짜 필터링을 처리하므로 MariaDB 직접 날짜 쿼리 빈도가 낮아 허용 가능한 수준으로 판단됩니다. 향후 DB 단독 날짜 연산 요구가 늘 경우 DATE 컬럼 추가 또는 마이그레이션 예정입니다.

### performance_detail (공연 상세 정보)

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| idx | bigint | PK | 내부 식별자 |
| performance_id | bigint | UK, NULL 허용 | performances.idx 참조 (물리 컬럼명: performance_id) |

> `performance_detail.performance_id`는 NULL 허용으로 설계되어, 상세 정보 수집 실패 시에도 기본 공연 데이터는 유지됩니다.

### users (사용자)

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| idx | bigint | PK | 내부 식별자 |
| email | varchar(255) | UK, NOT NULL | 로그인 이메일 |
| login_type | varchar(255) | NULL | LOCAL / KAKAO 구분 |
| provider_id | varchar(255) | NULL | Kakao OAuth 제공자 ID |
| is_email_verified | boolean | NOT NULL | 이메일 인증 여부 |

### box_office (박스오피스)

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| idx | bigint | PK | 내부 식별자 |
| performance_id | varchar(255) | Composite UK | KOPIS 공연 ID (FK 없음, Soft Link) |
| genre | varchar(255) | Composite UK | 장르 (performance_id + genre 복합 Unique) |
| rnum | int | NULL | 박스오피스 순위 |
| updated_at | datetime | NULL | 마지막 수집 시각 |
