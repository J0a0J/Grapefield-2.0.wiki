# GrapeField 2.0 Wiki

## 프로젝트 소개

**국내 모든 공연 정보 통합 플랫폼**

GrapeField 2.0은 팀 프로젝트를 개선하여 재구축한 공연 정보 플랫폼으로, "동작하는 단순함"의 가치를 배운 프로젝트입니다.

---

## 🎯 왜 2.0을 만들었는가?

### GrapeField 1.0의 개선점

**데이터 수집의 한계**
- Python 크롤링으로 Interpark만 수집
- 전국 공연의 30%만 커버
- HTML 구조 변경에 취약

**시스템 리소스 제약**
- 공연별 채팅방 설계 (최대 4000개)
- Oracle Cloud Free Tier 메모리 부족
- 복잡한 MSA 구조 유지보수 부담

---

### GrapeField 2.0의 해결

| 영역 | 1.0 | 2.0 | 개선 효과 |
|------|-----|-----|-----------|
| 데이터 수집 | 크롤링 30% | KOPIS API 100% | +70% 증가 |
| 메모리 사용 | 채팅방 1000개 | 장르별 5개 | 99% 절감 |
| 인프라 복잡도 | Kubernetes | Docker Compose | 2배 빠른 완성 |
| 기술 이해도 | 제공받은 ES | 직접 구축 OS | 깊이 향상 |

**핵심 교훈**: "완벽한 설계보다 동작하는 시스템"

---

## 📖 주요 문서

### 기술 결정
- [데이터 수집: 크롤링 → KOPIS API](./기술-결정-데이터-수집-전환)
- [채팅방 설계: 1000개 → 5개](./기술-결정-채팅방-설계)
- [검색 엔진: OpenSearch 직접 구축](./기술-결정-검색-엔진-구축)
- [인프라: Kubernetes → Docker Compose](./기술-결정-인프라-단순화)

### 운영 & 개발
- [시스템 아키텍처](./시스템-아키텍처)
- [트러블슈팅](./트러블슈팅)
- [API 명세](./API-명세)

---

## 🛠️ 기술 스택

### Backend
- Java 17
- Spring Boot 3.3.6
- Spring Security + JWT (jjwt 0.12.6)
- Spring Data JPA
- Spring WebSocket (STOMP)

### Database & Cache
- MariaDB (메인 DB)
- Redis (채팅 세션 관리)
- OpenSearch 2.19.4 (검색 엔진)

### Infrastructure
- Docker Compose
- Oracle Cloud Free Tier
- Ubuntu 22.04 (ARM64)

### External APIs
- KOPIS API (공연예술통합전산망)
- Kakao OAuth 2.0

---

## 🚀 빠른 시작

### 1. 저장소 클론
```bash
git clone https://github.com/J0a0J/Grapefield-2.0.git
cd Grapefield-2.0
```

### 2. 환경 변수 설정
```bash
cp .env.example .env
```

필수 환경 변수:
- `KOPIS_API_KEY`: [KOPIS 오픈API](https://www.kopis.or.kr/por/cs/openapi/openApiList.do)에서 발급
- `KAKAO_REST_API_KEY`: [Kakao Developers](https://developers.kakao.com/)
- `JWT_SECRET`: 32자 이상 랜덤 문자열
- `DB_URL`, `DB_USER`, `DB_PASSWORD`: MariaDB 설정

### 3. Docker 서비스 실행
```bash
docker-compose up -d
```

실행되는 서비스:
- Redis (6379)
- OpenSearch (9200)
- OpenSearch Dashboards (5601)

### 4. 애플리케이션 실행
```bash
./gradlew bootRun
```

### 5. 접속
- Frontend: http://localhost:8080
- 배포 버전: https://grapefield-2.kro.kr/
- API 문서: https://grapefield-2.kro.kr/swagger-ui/index.html
---

## 📊 프로젝트 구조

```
src/main/java/com/example/grapefield2/
├── config/          # Security, WebSocket, Redis 등
├── controller/      # REST API & WebSocket
├── service/         # 비즈니스 로직
├── repository/      # DB 접근
├── entity/          # JPA 엔티티
├── dto/             # 데이터 전송 객체
├── scheduler/       # 자동 데이터 수집
└── document/        # OpenSearch 매핑
```

---

## 🔗 관련 링크

- **배포 사이트**: https://grapefield-2.kro.kr/
- **GitHub 저장소**: https://github.com/J0a0J/Grapefield-2.0
- **GrapeField 1.0** (팀 프로젝트): https://github.com/beyond-sw-camp/be12-fin-Catcher-GrapeField-BE

---

## 👤 개발자

**김지원** - Backend Developer

문의: [GitHub Issues](https://github.com/J0a0J/Grapefield-2.0/issues)

---

© 2026 김지원. All rights reserved.

본 프로젝트는 포트폴리오 용도로 제작되었습니다.
