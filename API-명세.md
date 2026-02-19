# API 명세
> 라이브 문서: https://grapefield-2.kro.kr/swagger-ui/index.html

엔드포인트 상세 스펙은 Swagger에서 확인 가능합니다.
이 문서는 설계 의도와 주요 사용 흐름을 설명합니다.

---

## 구조 개요

| 도메인 | Base Path | 엔드포인트 수 |
|--------|-----------|--------------|
| 인증 | `/auth` | 8개 |
| 공연 | `/performances` | 8개 |
| 검색 | `/search` | 5개 |
| 채팅 | `/chat` | 7개 + WebSocket 2개 |
| 사용자 | `/user` | 2개 |
| 박스오피스 | `/boxoffice` | 1개 |

대부분의 API는 인증 없이 접근 가능하며,
인증(🔒)이 필요한 경우만 별도 표기합니다.

---

## 인증 방식

JWT Bearer Token 방식을 사용합니다.

```http
Authorization: Bearer {token}
````

인증이 필요한 엔드포인트:

- `GET /chat/rooms/my-rooms` 🔒
- `GET /chat/rooms/my-page` 🔒
- `/user/**` 전체 🔒
- WebSocket 연결 시 헤더로 전달

---

## 주요 흐름

### 공연 탐색

| 사용자 흐름 | API |
|------------|-----|
| 메인 화면 | GET /performances/contents/main |
| 장르별 목록 | GET /performances/?genre=MUSICAL |
| 공연 상세 | GET /performances/{id} |
| 검색 | GET /search/all?keyword=위키드 |
| 자동완성 | GET /search/autocomplete?prefix=위 |


### 채팅 참여

| 사용자 흐름 | API |
|------------|-----|
| 채팅방 목록 | GET /chat/rooms |
| WebSocket 연결 | wss://grapefield-2.kro.kr/ws (JWT 포함) |
| 채팅방 구독 | SUBSCRIBE /topic/chat/{category} |
| 메시지 전송 | SEND /app/chat.send |

### 회원 인증

| 사용자 흐름 | API |
|------------|-----|
| 일반 가입 | POST /auth/signup |
| 이메일 인증 | POST /auth/send-verification → POST /auth/verify-code |
| 로그인 | POST /auth/login (JWT 발급) |
| 카카오 로그인 | POST /auth/kakao |

---

## 에러 처리

### 응답 형식

```json
{
  "errorType": "에러 타입",
  "error": "에러 메시지",
  "path": "/performances/123",
  "method": "GET",
  "timestamp": "2026-02-16T15:30:00"
}
```

### 코드 정책

- 4xx: 사용자 입력 오류 또는 인증 실패
- 5xx: 서버 내부 오류 → Discord 알림 자동 전송

---

## 권한 정책

현재 단일 User Role로 운영됩니다. 인증된 사용자는 모두 동일한 권한을 가집니다.

---

## 관련 문서

- [시스템 아키텍처](./시스템-아키텍처)
