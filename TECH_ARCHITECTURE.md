# 기술 아키텍처 명세서: Stock Analysis Alert Service

작성일: 2026-05-20
상태: Draft
기준 문서: `PRD.md`, `USER_FLOW.md`, `SCREEN_SPEC.md`, `API_SPEC.md`, `DATA_MODEL.md`

## 1. 목적

이 문서는 국내주식과 미국주식 관심종목 자동 분석/카카오 알림 서비스의 시스템 아키텍처, 주요 컴포넌트, 데이터 흐름, 배포 구조, 보안 경계를 정의한다.

제품은 정보성 모니터링과 카카오 알림 제공에 집중한다. 증권사 계좌 연동, 주문 실행, 자동매매, 매수/매도 지시 기능은 아키텍처 범위에 포함하지 않는다.

## 2. 아키텍처 목표

- 미국주식 우선 MVP를 빠르게 구현한다.
- 국내주식 확장을 위해 시장 구분 구조를 처음부터 포함한다.
- LLM 분석, 데이터 수집, 카카오 발송은 비동기 워커로 분리한다.
- 사용자별 카카오 토큰과 개인정보를 안전하게 관리한다.
- 외부 API 장애가 웹 서비스 전체 장애로 번지지 않게 한다.
- 같은 종목의 공통 분석 결과를 재사용해 비용을 줄인다.
- 로컬 프로토타입에서 SaaS 구조로 단계적으로 확장 가능하게 한다.

## 3. 권장 기술 스택

### 3.1 MVP 권장안

| 영역 | 기술 | 이유 |
| --- | --- | --- |
| Frontend | Next.js + TypeScript | 화면/라우팅/SSR 지원, SaaS UI 구현 용이 |
| Backend API | FastAPI + Python | 데이터 수집, LLM, 카카오 연동과 궁합 좋음 |
| Worker | Celery + Redis | 스케줄/재시도/비동기 작업 처리 |
| Scheduler | Celery Beat 또는 APScheduler | 장 전/장 후/주기 작업 관리 |
| DB | PostgreSQL | 관계형 데이터, 인덱스, JSONB 지원 |
| Cache/Queue | Redis | 작업 큐, 짧은 캐시, rate limit |
| LLM | OpenAI Responses API | 구조화 출력, 분석 워크플로우 |
| Notification | Kakao Developers API | 카카오톡 나에게 보내기 |
| Deployment | Docker Compose -> Cloud Run/ECS/Fly.io 등 | 로컬과 운영 환경 일관성 |

### 3.2 대안

Node.js 중심으로 가려면:

- Backend API: NestJS
- Worker: BullMQ + Redis
- ORM: Prisma

단, 데이터 수집과 LLM 후처리 스크립트가 Python 생태계와 잘 맞으므로 MVP는 Python 백엔드가 더 단순하다.

## 4. 전체 구성

```text
사용자 브라우저
  ↓
Next.js Web App
  ↓
FastAPI Backend
  ├─ PostgreSQL
  ├─ Redis
  ├─ Kakao OAuth/API
  ├─ OpenAI Responses API
  ├─ Market Data Provider
  └─ News Provider

Redis Queue
  ↓
Worker Processes
  ├─ Market Data Collector
  ├─ News Collector
  ├─ Event Collector
  ├─ LLM Analyzer
  └─ Notification Sender

Scheduler
  └─ 주기 작업 생성
```

## 5. 컴포넌트 책임

### 5.1 Web App

책임:

- 카카오 로그인 시작
- 온보딩 화면
- 관심종목 CRUD 화면
- 알림 설정 화면
- 알림 이력 화면
- 계정 설정 화면
- 관리자 화면 Phase 2

비책임:

- 외부 API key 보관
- 카카오 토큰 직접 보관
- LLM 직접 호출
- 데이터 수집 직접 수행

### 5.2 Backend API

책임:

- 세션 인증
- 사용자/약관/카카오 연결 관리
- 관심종목 및 알림 설정 API
- 대시보드/알림 이력 API
- 내부 워커 작업 enqueue
- 권한 검증
- 입력 검증

비책임:

- 장시간 데이터 수집 작업 직접 실행
- LLM 분석을 동기 요청에서 직접 수행
- 카카오 알림 대량 발송을 요청/응답 흐름에서 처리

### 5.3 Worker

책임:

- 시장 데이터 수집
- 뉴스 수집
- 국내주식 이벤트 수집 Phase 1.5
- LLM 분석 생성
- 카카오 알림 발송
- 실패 재시도
- 수집/분석/발송 로그 기록

### 5.4 Scheduler

책임:

- 미국주식 장 마감 후 일일 요약 작업 생성
- 가격 변동 체크 작업 생성
- 뉴스 수집 작업 생성
- 카카오 토큰 만료 점검 작업 생성
- 보존 기간 만료 데이터 정리 작업 생성

### 5.5 Database

책임:

- 사용자, 세션, 카카오 토큰, 관심종목, 알림 설정 저장
- 시장 데이터, 뉴스, 이벤트, LLM 분석 저장
- 알림 이력, 수집 로그, 작업 로그 저장

### 5.6 Redis

책임:

- Celery 작업 큐
- 짧은 캐시
- rate limit 카운터
- 중복 작업 방지 lock

## 6. 주요 데이터 흐름

### 6.1 신규 사용자 온보딩

```text
Web
  → GET /auth/kakao/login
  → Kakao OAuth
  → GET /auth/kakao/callback
  → Backend: user/session 생성
  → Web: 약관 동의
  → POST /users/me/terms
  → Web: 카카오 알림 연결
  → GET /kakao/connect
  → Kakao OAuth scope 동의
  → GET /kakao/callback
  → Backend: token 암호화 저장
  → Worker: test message 발송
  → Web: 관심종목 등록
  → POST /watchlists
```

### 6.2 대시보드 조회

```text
Web
  → GET /dashboard
  → Backend
      → users 상태 조회
      → watchlists 조회
      → latest market_snapshots 조회
      → latest llm_analyses 조회
      → recent notification_logs 조회
  → Web 렌더링
```

### 6.3 일일 요약 알림

```text
Scheduler
  → collect-market-data job
  → collect-news job
  → analyze job
  → send-notifications job

Worker
  → 활성 관심종목 조회
  → 시장 데이터 수집
  → 뉴스 수집
  → input_hash 생성
  → 기존 llm_analyses 캐시 확인
  → OpenAI Responses API 호출
  → JSON Schema 검증
  → llm_analyses 저장
  → 사용자별 알림 설정 필터
  → Kakao API 발송
  → notification_logs 저장
```

### 6.4 가격 변동 알림

```text
Scheduler
  → price-change-check job

Worker
  → 활성 관심종목 조회
  → 최신 가격 수집
  → 기준 가격 대비 변동률 계산
  → 사용자별 threshold 확인
  → 중복 제한 확인
  → 필요 시 분석 생성
  → 알림 발송
```

### 6.5 카카오 토큰 갱신

```text
Scheduler
  → token-refresh-check job

Worker
  → 만료 임박 kakao_tokens 조회
  → refresh token으로 갱신
  → 성공: 암호화 저장
  → 실패: 사용자 상태 notification_disconnected
  → 필요 시 시스템 알림 후보 생성
```

## 7. 작업 큐 설계

### 7.1 Queue 목록

| Queue | 작업 | 우선순위 |
| --- | --- | --- |
| `market_data` | 가격 데이터 수집 | 높음 |
| `news` | 뉴스 수집 | 중간 |
| `events` | 국내 공시/거래소 이벤트 수집 | 중간 |
| `analysis` | LLM 분석 | 중간 |
| `notifications` | 카카오 발송 | 높음 |
| `maintenance` | 정리/토큰 갱신/보존 정책 | 낮음 |

### 7.2 Job 종류

| Job | 입력 | 출력 |
| --- | --- | --- |
| `collect_market_data` | `market`, `tickers`, `reason` | `market_snapshots` |
| `collect_news` | `market`, `tickers`, `lookback_hours` | `news_items` |
| `collect_market_events` | `market`, `tickers` | `market_events` |
| `analyze_symbol` | `market`, `ticker`, `snapshot_id`, `news_item_ids` | `llm_analyses` |
| `send_notification` | `user_id`, `watchlist_id`, `analysis_id`, `type` | `notification_logs` |
| `refresh_kakao_token` | `user_id` | updated `kakao_tokens` |
| `purge_expired_data` | `table`, `retention_days` | deleted count |

### 7.3 재시도 정책

| 작업 | 재시도 | Backoff | 비고 |
| --- | --- | --- | --- |
| 시장 데이터 수집 | 3회 | exponential | provider 장애 가능 |
| 뉴스 수집 | 3회 | exponential | 중복 저장 허용 안 됨 |
| LLM 분석 | 2회 | exponential | JSON 검증 실패 포함 |
| 카카오 발송 | 3회 | exponential | 토큰 오류는 재연결 처리 |
| 토큰 갱신 | 2회 | exponential | 실패 시 상태 변경 |

## 8. 외부 연동

### 8.1 Kakao

사용 목적:

- 카카오 로그인
- 카카오톡 나에게 보내기

보안:

- access token과 refresh token은 암호화 저장
- API 응답/로그에 토큰 원문 출력 금지

실패 처리:

- access token 만료: refresh token으로 갱신
- refresh token 실패: `notification_disconnected`
- 발송 실패: `notification_logs.status = failed`

### 8.2 OpenAI

사용 목적:

- 뉴스 요약
- 가격/뉴스 이벤트 요약
- 리스크 플래그 생성
- 사용자 알림 문구 생성

호출 방식:

- Responses API
- Structured Outputs
- `temperature`는 낮게 설정
- 출력 JSON Schema 검증

금지:

- LLM이 주문 또는 매수/매도 지시를 결정하지 않음
- LLM 출력만으로 알림 발송하지 않고 후처리 검증 수행

비용 최적화:

- 같은 `market + ticker + analysis_type + input_hash` 분석 재사용
- 공통 종목 분석 후 사용자별 필터만 별도 적용
- 불필요한 장문 뉴스 본문 입력 제한

### 8.3 Market Data Provider

MVP:

- 미국주식 현재가/종가/변동률/거래량 제공자 1개 선택

Phase 1.5:

- 국내주식 가격 데이터 제공자 추가
- 데이터 재배포 가능 범위 확인

### 8.4 News Provider

MVP:

- 미국주식 관련 뉴스 제목, URL, 발행시각, 출처 수집

주의:

- 뉴스 원문 전문 저장 금지
- 저작권 정책에 따라 제목/URL/짧은 요약만 저장

### 8.5 Domestic Event Provider

Phase 1.5:

- 국내 공시
- 거래정지
- 투자주의/투자경고
- 상한가/하한가 근접
- 거래량 급증

## 9. 보안 아키텍처

### 9.1 인증

사용자:

- 카카오 OAuth
- 서버 세션 쿠키
- 세션 토큰은 해시로 저장

관리자:

- Phase 2에서 별도 관리자 인증
- 일반 사용자 세션으로 관리자 API 접근 불가

내부 워커:

- 같은 네트워크 내부 통신
- 필요 시 내부 bearer token 사용

### 9.2 권한

모든 사용자 리소스는 `user_id`를 기준으로 검사한다.

예:

- `/watchlists/{id}` 조회 시 watchlist.user_id == current_user.id
- `/notifications/{id}` 조회 시 notification.user_id == current_user.id

### 9.3 Secret 관리

Secret:

- Kakao client secret
- OpenAI API key
- 데이터 공급자 API key
- 내부 워커 토큰
- 토큰 암호화 키

저장:

- 로컬: `.env`
- 운영: Secret Manager 또는 플랫폼 secret

금지:

- git commit
- DB 평문 저장
- 로그 출력

### 9.4 CSRF/CORS

쿠키 기반 세션을 사용하므로 POST/PATCH/DELETE 요청은 CSRF 보호가 필요하다.

권장:

- SameSite=Lax 또는 Strict
- HttpOnly secure cookie
- CSRF token header

CORS:

- 운영 도메인만 허용
- 내부 API는 외부 origin 허용 금지

## 10. 관측성

### 10.1 로그

구조화 로그 필드:

- `request_id`
- `user_id` hashed or omitted
- `job_id`
- `market`
- `ticker`
- `operation`
- `status`
- `duration_ms`
- `error_code`

금지:

- 카카오 토큰
- API key
- 뉴스 전문
- 개인정보 원문

### 10.2 메트릭

서비스 메트릭:

- API latency
- API error rate
- queue depth
- job success/failure rate
- market data collector success rate
- LLM analysis failure rate
- notification success rate
- Kakao token refresh failure count

비용 메트릭:

- OpenAI input tokens
- OpenAI output tokens
- OpenAI request count
- data API call count
- notifications sent count

### 10.3 알림

운영자 알림 조건:

- 카카오 발송 성공률 급락
- 시장 데이터 수집 실패율 증가
- LLM 분석 실패율 증가
- Redis queue backlog 증가
- DB connection saturation

## 11. 배포 구조

### 11.1 로컬 개발

```text
docker compose
  ├─ web
  ├─ api
  ├─ worker
  ├─ scheduler
  ├─ postgres
  └─ redis
```

Phase 0에서는 더 단순하게 시작할 수 있다.

```text
python scripts/run_daily_summary.py
  ├─ config/watchlist.yaml
  ├─ SQLite 또는 PostgreSQL
  └─ Kakao test message
```

### 11.2 MVP 운영

권장 최소 구성:

```text
Web App
API Server
Worker
Scheduler
PostgreSQL
Redis
```

동일 리전에 배치한다.

### 11.3 확장 운영

사용자 수 증가 시:

- Web App scale out
- API Server scale out
- Worker queue별 scale out
- Redis managed service
- PostgreSQL managed service
- Read replica는 Phase 3 이후 검토

## 12. 환경 변수

### 12.1 공통

```text
APP_ENV=local
APP_BASE_URL=http://localhost:3000
API_BASE_URL=http://localhost:8000
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
SESSION_SECRET=...
TOKEN_ENCRYPTION_KEY=...
```

### 12.2 Kakao

```text
KAKAO_CLIENT_ID=...
KAKAO_CLIENT_SECRET=...
KAKAO_REDIRECT_URI=...
KAKAO_MESSAGE_REDIRECT_URI=...
```

### 12.3 OpenAI

```text
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-5.5
OPENAI_ANALYSIS_PROMPT_VERSION=analysis-v1
```

### 12.4 Data Providers

```text
US_MARKET_DATA_API_KEY=...
US_NEWS_API_KEY=...
KR_MARKET_DATA_API_KEY=...
KR_EVENT_API_KEY=...
```

## 13. Phase별 아키텍처

### 13.1 Phase 0: 로컬 프로토타입

목표:

- 단일 사용자
- 미국주식 관심종목 하드코딩
- 일일 요약 알림 검증

구성:

```text
Python script
  → Market data provider
  → News provider
  → OpenAI
  → Kakao memo API
  → local DB/log file
```

이 단계에서는 웹 앱과 사용자 인증이 없어도 된다.

### 13.2 Phase 1: 폐쇄 베타

목표:

- 사용자 로그인
- 관심종목 CRUD
- 사용자별 알림

구성:

```text
Next.js
FastAPI
PostgreSQL
Redis
Celery Worker
Scheduler
```

### 13.3 Phase 1.5: 국내주식 확장

추가:

- 국내주식 데이터 provider
- 국내 종목 검색
- 국내 공시/이벤트 collector
- 국내주식 전용 알림 옵션

### 13.4 Phase 2: 공개 베타

추가:

- 관리자 화면
- 초대 코드
- 운영 지표
- 장애 알림
- 개인정보처리방침/이용약관 게시

### 13.5 Phase 3: 유료화 검토

추가:

- 요금제/구독
- 사용량 집계
- 비용 대시보드
- 결제 provider
- 금융 규제 검토 반영

## 14. 장애 처리

### 14.1 Market Data 장애

처리:

- 최근 저장된 스냅샷 사용
- `MARKET_DATA_DELAYED` 상태 표시
- collector 재시도
- 반복 실패 시 운영자 알림

### 14.2 News Provider 장애

처리:

- 가격 기반 알림은 계속 동작
- 뉴스 요약은 생략 또는 지연
- 사용자 메시지에는 "뉴스 데이터 수집 지연" 문구 사용

### 14.3 OpenAI 장애

처리:

- LLM 분석 재시도
- 실패 시 기본 템플릿 알림 사용 가능
- `LLM_ANALYSIS_FAILED` 로그 기록
- 분석 없는 가격 알림은 제한적으로 허용

### 14.4 Kakao 장애

처리:

- 발송 재시도
- 실패 로그 저장
- 재시도 초과 시 알림 실패 상태 유지
- 전체 장애일 경우 운영자 알림

### 14.5 Redis 장애

처리:

- API 기본 조회 기능은 유지 가능
- 신규 작업 enqueue 실패 시 503 응답
- worker 작업 일시 중지

### 14.6 PostgreSQL 장애

처리:

- 서비스 핵심 기능 중단
- API 503 응답
- 운영자 알림
- 백업/복구 절차 수행

## 15. 비용 관리

### 15.1 LLM 비용

전략:

- 종목 단위 공통 분석 캐시
- 동일 `input_hash` 재사용
- 긴 뉴스 본문 입력 제한
- 요약 대상 뉴스 개수 제한
- 사용자별 문구 생성 최소화

### 15.2 데이터 API 비용

전략:

- 같은 시장/종목은 한 번 수집 후 사용자별 재사용
- 관심종목 tickers를 dedupe해서 수집
- 장중 수집 빈도 제한
- 무료 베타 사용자 관심종목 수 제한

### 15.3 카카오 발송 비용/쿼터

전략:

- 중복 알림 제한
- 일일 요약과 이벤트 알림 분리
- 테스트 메시지 rate limit
- 실패 재시도 횟수 제한

## 16. 데이터 라이프사이클

```text
외부 데이터 수집
  → 원천 데이터 최소 저장
  → LLM 입력 구성
  → 분석 결과 저장
  → 알림 로그 저장
  → 보존 기간 경과
  → purge job 삭제 또는 비식별화
```

보존 기준은 `DATA_MODEL.md`를 따른다.

## 17. 확장성 고려

### 17.1 시장 추가

새 시장 추가 시 필요한 작업:

- `market` enum 확장
- 종목 검색 provider 추가
- 가격 collector 추가
- 이벤트 collector 추가
- 통화/거래 시간 처리 추가
- 메시지 템플릿 추가

### 17.2 알림 채널 추가

추가 가능한 채널:

- 이메일
- 앱 푸시
- SMS
- 카카오 알림톡 Phase 3 이후 검토

필요 변경:

- `notification_logs.channel` 확장
- 발송 provider 인터페이스 추가
- 사용자 채널 설정 추가

### 17.3 관리자 기능 확장

- 사용자별 알림 중지
- 특정 종목 알림 중지
- 장애 공지
- 데이터 provider 상태 모니터링
- LLM 분석 품질 리뷰

## 18. 개발 순서 제안

### 18.1 Step 1: Phase 0 CLI

- 설정 파일 기반 관심종목
- 미국주식 가격 수집
- 뉴스 수집
- OpenAI 구조화 분석
- 카카오 나에게 보내기
- 로컬 로그 저장

### 18.2 Step 2: DB 도입

- PostgreSQL 스키마
- market_snapshots/news_items/llm_analyses/notification_logs 저장
- input_hash 캐싱

### 18.3 Step 3: Web/API

- 카카오 로그인
- 관심종목 CRUD
- 알림 설정
- 대시보드

### 18.4 Step 4: Worker/Scheduler

- Redis/Celery
- 주기 작업
- 재시도/로그

### 18.5 Step 5: 폐쇄 베타

- 사용자 3~5명
- 운영 로그
- 오류 처리
- 개인정보/토큰 관리 점검

## 19. 금지 아키텍처

현재 범위에서는 다음 구조를 만들지 않는다.

- 증권사 앱 자동 클릭/화면 조작
- 증권사 계좌 연동
- 주문 API 연동
- 포트폴리오 보유 수량 저장
- 개인별 매수/매도 판단 엔진
- 목표가/수익률 추천 엔진

이 기능들은 법적/운영 리스크가 크므로 별도 제품 범위와 검토가 필요하다.

## 20. 미정 사항

- 최종 백엔드 프레임워크
- 배포 플랫폼
- 미국주식 가격 데이터 provider
- 뉴스 provider
- 국내주식 데이터 provider
- 카카오 알림 연결을 필수로 둘지 여부
- 관리자 인증 방식
- LLM 모델과 비용 한도
- worker scale out 기준

