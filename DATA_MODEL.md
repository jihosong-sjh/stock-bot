# 데이터 모델 명세서: Stock Analysis Alert Service

작성일: 2026-05-20
상태: Draft
기준 문서: `PRD.md`, `API_SPEC.md`

## 1. 목적

이 문서는 국내주식과 미국주식 관심종목 자동 분석/카카오 알림 서비스의 데이터 모델, 테이블 구조, 인덱스, 제약조건, 보존 정책을 정의한다.

MVP는 미국주식 우선이지만, 모든 핵심 테이블은 `market` 필드를 포함하여 국내주식 확장을 지원한다.

## 2. 설계 원칙

- 사용자 데이터는 `user_id` 기준으로 분리한다.
- 카카오 access token과 refresh token은 암호화된 값만 저장한다.
- API key, 카카오 토큰 원문, OpenAI 응답 원문 중 민감 정보는 로그 테이블에 저장하지 않는다.
- 관심종목은 실제 삭제보다 소프트 삭제를 우선한다.
- 시장 데이터, 뉴스, LLM 분석 결과는 사용자별 중복 저장을 피하고 공통 데이터로 재사용한다.
- 알림 발송 이력은 사용자별로 저장한다.
- 가격/뉴스/분석 데이터는 보존 기간을 둔다.
- 자동 주문, 계좌, 보유 수량, 평균 단가 관련 테이블은 만들지 않는다.

## 3. DB 선택

권장 DB:

- PostgreSQL 16+

권장 확장:

- `pgcrypto`: UUID 생성 또는 암호화 보조
- `citext`: 이메일 대소문자 무시 검색이 필요할 경우

ID 전략:

- 애플리케이션 레벨에서 접두사 있는 ID 생성 권장
- 예: `usr_`, `wl_`, `noti_`, `ana_`
- DB에서는 `text` 타입으로 저장

시간 전략:

- 모든 시간 컬럼은 `timestamptz` 사용
- DB 저장은 UTC
- 사용자 표시 시 Asia/Seoul로 변환

## 4. Enum

PostgreSQL enum 또는 check constraint로 관리한다. 초기에는 migration 유연성을 위해 `text + check constraint`를 권장한다.

### 4.1 market

```text
US
KR
```

### 4.2 user_status

```text
authenticated
onboarding_required
active
notification_disconnected
suspended
deleted
```

### 4.3 watchlist_status

```text
active
paused
invalid
unsupported
deleted
```

### 4.4 alert_level

```text
info
watch
important
system
```

### 4.5 notification_status

```text
pending
sent
failed
skipped_duplicate
skipped_quiet_hours
requires_reconnect
```

### 4.6 notification_type

```text
daily_summary
price_change
news
earnings
disclosure
trading_halt
investment_warning
volume_spike
system
```

## 5. ERD 초안

```text
users
  ├─ kakao_tokens
  ├─ sessions
  ├─ user_terms
  ├─ watchlists
  │    └─ alert_settings
  ├─ notification_logs
  └─ audit_events

instruments
  ├─ market_snapshots
  ├─ news_items
  ├─ market_events
  └─ llm_analyses

llm_analyses
  └─ notification_logs
```

공통 종목 데이터는 `market + ticker`로 연결한다. 관심종목은 사용자별 구독 관계다.

## 6. 테이블 상세

## 6.1 users

서비스 사용자.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `usr_` 접두사 ID |
| `kakao_user_id` | text | no | 카카오 사용자 ID |
| `email` | text | yes | 카카오 계정 이메일 |
| `nickname` | text | yes | 사용자 표시명 |
| `status` | text | no | 사용자 상태 |
| `notifications_enabled` | boolean | no | 전체 알림 활성화 여부 |
| `notification_paused_until` | timestamptz | yes | 전체 알림 일시중지 만료 |
| `created_at` | timestamptz | no | 생성 시각 |
| `updated_at` | timestamptz | no | 수정 시각 |
| `deleted_at` | timestamptz | yes | 탈퇴/삭제 시각 |

제약:

- `id` primary key
- `kakao_user_id` unique
- `status in (...)`
- `notifications_enabled default true`

인덱스:

- `idx_users_status`
- `idx_users_deleted_at`

DDL 초안:

```sql
create table users (
  id text primary key,
  kakao_user_id text not null unique,
  email text,
  nickname text,
  status text not null default 'authenticated',
  notifications_enabled boolean not null default true,
  notification_paused_until timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  constraint users_status_check check (
    status in (
      'authenticated',
      'onboarding_required',
      'active',
      'notification_disconnected',
      'suspended',
      'deleted'
    )
  )
);
```

## 6.2 user_terms

약관 및 고지 동의 이력.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `term_` 접두사 ID |
| `user_id` | text | no | 사용자 ID |
| `service_terms_accepted` | boolean | no | 이용약관 동의 |
| `privacy_policy_accepted` | boolean | no | 개인정보 처리 동의 |
| `investment_disclaimer_accepted` | boolean | no | 투자 판단 책임 고지 동의 |
| `terms_version` | text | no | 약관 버전 |
| `accepted_at` | timestamptz | no | 동의 시각 |

제약:

- `user_id references users(id)`
- 필수 동의는 모두 true

인덱스:

- `idx_user_terms_user_id_accepted_at`

## 6.3 kakao_tokens

카카오 알림 발송 토큰. 원문 토큰 저장 금지.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `kkt_` 접두사 ID |
| `user_id` | text | no | 사용자 ID |
| `access_token_encrypted` | text | no | 암호화된 access token |
| `refresh_token_encrypted` | text | no | 암호화된 refresh token |
| `expires_at` | timestamptz | no | access token 만료 시각 |
| `refresh_token_expires_at` | timestamptz | yes | refresh token 만료 시각 |
| `scope` | text | yes | 카카오 동의 scope |
| `status` | text | no | `connected`, `expired`, `revoked` |
| `last_test_sent_at` | timestamptz | yes | 테스트 메시지 발송 시각 |
| `created_at` | timestamptz | no | 생성 시각 |
| `updated_at` | timestamptz | no | 수정 시각 |
| `deleted_at` | timestamptz | yes | 연결 해제 시각 |

제약:

- 사용자당 활성 토큰 1개
- `status in ('connected', 'expired', 'revoked')`

인덱스:

- `idx_kakao_tokens_user_id`
- `idx_kakao_tokens_expires_at`
- unique partial index: active token per user

```sql
create unique index uniq_kakao_tokens_active_user
on kakao_tokens (user_id)
where deleted_at is null;
```

## 6.4 sessions

웹 세션.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | 세션 ID |
| `user_id` | text | no | 사용자 ID |
| `session_hash` | text | no | 세션 토큰 해시 |
| `ip_address` | inet | yes | 로그인 IP |
| `user_agent` | text | yes | User-Agent |
| `expires_at` | timestamptz | no | 만료 시각 |
| `created_at` | timestamptz | no | 생성 시각 |
| `revoked_at` | timestamptz | yes | 폐기 시각 |

제약:

- 세션 원문 저장 금지
- `session_hash` unique

인덱스:

- `idx_sessions_user_id`
- `idx_sessions_expires_at`

## 6.5 instruments

시장별 종목 마스터. 사용자 관심종목이 아니어도 검색 결과 캐시로 저장할 수 있다.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `ins_` 접두사 ID |
| `market` | text | no | `US`, `KR` |
| `ticker` | text | no | 티커 또는 종목코드 |
| `display_name` | text | no | 종목명 |
| `exchange` | text | yes | NASDAQ, NYSE, KOSPI 등 |
| `currency` | text | no | USD, KRW |
| `is_supported` | boolean | no | 서비스 지원 여부 |
| `metadata` | jsonb | no | 추가 정보 |
| `created_at` | timestamptz | no | 생성 시각 |
| `updated_at` | timestamptz | no | 수정 시각 |

제약:

- unique `(market, ticker)`
- `market in ('US', 'KR')`

인덱스:

- `idx_instruments_market_display_name`
- `idx_instruments_market_ticker`
- GIN index on `metadata`는 필요 시 추가

## 6.6 watchlists

사용자별 관심종목.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `wl_` 접두사 ID |
| `user_id` | text | no | 사용자 ID |
| `instrument_id` | text | yes | 종목 마스터 ID |
| `market` | text | no | `US`, `KR` |
| `ticker` | text | no | 티커 또는 종목코드 |
| `display_name` | text | no | 표시명 |
| `memo` | text | yes | 사용자 메모 |
| `status` | text | no | 관심종목 상태 |
| `is_alert_enabled` | boolean | no | 종목 알림 활성화 |
| `created_at` | timestamptz | no | 생성 시각 |
| `updated_at` | timestamptz | no | 수정 시각 |
| `deleted_at` | timestamptz | yes | 삭제 시각 |

제약:

- 사용자별 활성 관심종목 중복 금지: `(user_id, market, ticker)` where `deleted_at is null`
- `market in ('US', 'KR')`
- `status in (...)`

인덱스:

- `idx_watchlists_user_id_status`
- `idx_watchlists_market_ticker`
- `idx_watchlists_deleted_at`

```sql
create unique index uniq_watchlists_active_user_symbol
on watchlists (user_id, market, ticker)
where deleted_at is null;
```

## 6.7 alert_settings

관심종목별 알림 설정.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `as_` 접두사 ID |
| `user_id` | text | no | 사용자 ID |
| `watchlist_id` | text | no | 관심종목 ID |
| `daily_summary_enabled` | boolean | no | 일일 요약 |
| `price_change_enabled` | boolean | no | 가격 변동 알림 |
| `price_change_threshold_percent` | numeric(5,2) | no | 가격 변동 기준 |
| `news_alert_enabled` | boolean | no | 뉴스 알림 |
| `earnings_alert_enabled` | boolean | no | 실적 알림 |
| `disclosure_alert_enabled` | boolean | no | 국내 공시 알림 |
| `trading_event_alert_enabled` | boolean | no | 거래정지/투자주의 등 |
| `quiet_hours_enabled` | boolean | no | 방해 금지 시간 사용 |
| `quiet_hours_start` | time | yes | 시작 시간 |
| `quiet_hours_end` | time | yes | 종료 시간 |
| `created_at` | timestamptz | no | 생성 시각 |
| `updated_at` | timestamptz | no | 수정 시각 |

제약:

- `watchlist_id` unique
- `price_change_threshold_percent between 1 and 20`
- `quiet_hours_enabled=true`이면 시작/종료 시간 필수

인덱스:

- `idx_alert_settings_user_id`
- `idx_alert_settings_watchlist_id`

## 6.8 market_snapshots

시장 가격 스냅샷.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `snap_` 접두사 ID |
| `market` | text | no | `US`, `KR` |
| `ticker` | text | no | 티커 또는 종목코드 |
| `price` | numeric(20,6) | no | 현재가 |
| `currency` | text | no | USD, KRW |
| `change_percent` | numeric(8,4) | yes | 기준 대비 변동률 |
| `volume` | bigint | yes | 거래량 |
| `market_status` | text | yes | open, closed, premarket 등 |
| `source` | text | no | 데이터 출처 |
| `captured_at` | timestamptz | no | 데이터 기준 시각 |
| `created_at` | timestamptz | no | 저장 시각 |

인덱스:

- `idx_market_snapshots_symbol_time (market, ticker, captured_at desc)`
- `idx_market_snapshots_captured_at`

보존:

- MVP: 90일
- 장기 차트가 필요하면 일봉 집계 테이블 분리

## 6.9 news_items

종목 관련 뉴스.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `news_` 접두사 ID |
| `market` | text | no | `US`, `KR` |
| `ticker` | text | no | 티커 또는 종목코드 |
| `title` | text | no | 제목 |
| `summary` | text | yes | 짧은 요약 |
| `url` | text | no | 원문 URL |
| `url_hash` | text | no | 중복 제거용 URL 해시 |
| `source` | text | no | 출처 |
| `published_at` | timestamptz | no | 발행 시각 |
| `created_at` | timestamptz | no | 저장 시각 |

제약:

- unique `(market, ticker, url_hash)`

인덱스:

- `idx_news_items_symbol_published_at (market, ticker, published_at desc)`
- `idx_news_items_url_hash`

보존:

- MVP: 180일
- 저작권 정책에 따라 제목/URL만 보존하고 요약 삭제 가능

## 6.10 market_events

공시, 거래정지, 투자주의, 실적 일정 등 이벤트.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `evt_` 접두사 ID |
| `market` | text | no | `US`, `KR` |
| `ticker` | text | no | 티커 또는 종목코드 |
| `event_type` | text | no | 이벤트 유형 |
| `title` | text | no | 제목 |
| `description` | text | yes | 설명 |
| `source` | text | no | 출처 |
| `source_event_id` | text | yes | 출처 이벤트 ID |
| `occurred_at` | timestamptz | no | 발생 시각 |
| `created_at` | timestamptz | no | 저장 시각 |

이벤트 유형:

- `earnings`
- `disclosure`
- `trading_halt`
- `investment_warning`
- `limit_price_near`
- `volume_spike`

제약:

- source_event_id가 있으면 `(source, source_event_id)` unique
- 없으면 애플리케이션에서 `market + ticker + event_type + title + occurred_at` 해시로 중복 제거

인덱스:

- `idx_market_events_symbol_time (market, ticker, occurred_at desc)`
- `idx_market_events_type_time (event_type, occurred_at desc)`

## 6.11 llm_analyses

LLM 분석 결과. 사용자별 데이터가 아니라 종목/입력 데이터 기준 공통 결과다.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `ana_` 접두사 ID |
| `market` | text | no | `US`, `KR` |
| `ticker` | text | no | 티커 또는 종목코드 |
| `analysis_type` | text | no | 분석 유형 |
| `input_hash` | text | no | 입력 데이터 해시 |
| `snapshot_id` | text | yes | 관련 가격 스냅샷 |
| `alert_level` | text | no | 알림 단계 |
| `summary` | text | no | 요약 |
| `risk_flags` | text[] | no | 리스크 플래그 |
| `user_message` | text | no | 사용자 알림 문구 |
| `model` | text | no | 사용 모델 |
| `prompt_version` | text | no | 프롬프트 버전 |
| `validation_status` | text | no | valid, rejected, fallback |
| `created_at` | timestamptz | no | 생성 시각 |

제약:

- unique `(market, ticker, analysis_type, input_hash)`
- `alert_level in (...)`
- `validation_status in ('valid', 'rejected', 'fallback')`

인덱스:

- `idx_llm_analyses_symbol_created_at (market, ticker, created_at desc)`
- `idx_llm_analyses_input_hash`
- `idx_llm_analyses_alert_level`

보존:

- MVP: 180일
- 비용 분석을 위해 모델명과 프롬프트 버전은 유지

## 6.12 llm_analysis_sources

LLM 분석에 사용된 뉴스/이벤트 참조.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `anasrc_` 접두사 ID |
| `analysis_id` | text | no | 분석 ID |
| `source_type` | text | no | `news`, `market_event`, `snapshot` |
| `source_id` | text | no | 참조 리소스 ID |
| `created_at` | timestamptz | no | 생성 시각 |

제약:

- unique `(analysis_id, source_type, source_id)`

인덱스:

- `idx_llm_analysis_sources_analysis_id`
- `idx_llm_analysis_sources_source`

## 6.13 notification_logs

사용자별 알림 발송 이력.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `noti_` 접두사 ID |
| `user_id` | text | no | 사용자 ID |
| `watchlist_id` | text | yes | 관심종목 ID |
| `analysis_id` | text | yes | 관련 분석 ID |
| `market` | text | yes | `US`, `KR` |
| `ticker` | text | yes | 티커 또는 종목코드 |
| `type` | text | no | 알림 유형 |
| `alert_level` | text | no | 알림 단계 |
| `channel` | text | no | `kakao_memo` 등 |
| `title` | text | no | 알림 제목 |
| `message` | text | no | 발송 메시지 |
| `status` | text | no | 발송 상태 |
| `error_code` | text | yes | 실패 코드 |
| `error_message` | text | yes | 실패 메시지 |
| `dedupe_key` | text | yes | 중복 방지 키 |
| `scheduled_at` | timestamptz | yes | 예정 시각 |
| `sent_at` | timestamptz | yes | 발송 시각 |
| `created_at` | timestamptz | no | 생성 시각 |

제약:

- `status in (...)`
- `type in (...)`
- `alert_level in (...)`

인덱스:

- `idx_notification_logs_user_created_at (user_id, created_at desc)`
- `idx_notification_logs_user_status`
- `idx_notification_logs_watchlist_created_at`
- `idx_notification_logs_dedupe_key`

중복 제한 인덱스는 시간 윈도우 조건이 필요하므로 DB unique만으로 처리하지 않고 애플리케이션에서 최근 발송 이력을 조회해 판단한다.

## 6.14 collector_logs

시장 데이터/뉴스/이벤트 수집 로그.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `clog_` 접두사 ID |
| `job_id` | text | yes | 작업 ID |
| `market` | text | yes | 시장 |
| `ticker` | text | yes | 종목 |
| `collector_type` | text | no | market_data, news, event |
| `source` | text | no | 데이터 출처 |
| `status` | text | no | success, failed, skipped |
| `records_count` | integer | no | 처리 건수 |
| `error_code` | text | yes | 오류 코드 |
| `error_message` | text | yes | 오류 메시지 |
| `started_at` | timestamptz | no | 시작 시각 |
| `finished_at` | timestamptz | yes | 종료 시각 |
| `created_at` | timestamptz | no | 생성 시각 |

인덱스:

- `idx_collector_logs_created_at`
- `idx_collector_logs_status`
- `idx_collector_logs_market_ticker`

보존:

- MVP: 90일

## 6.15 job_runs

백그라운드 작업 실행 이력.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `job_` 접두사 ID |
| `job_type` | text | no | 작업 유형 |
| `status` | text | no | queued, running, success, failed, cancelled |
| `payload` | jsonb | no | 작업 입력 |
| `result` | jsonb | yes | 작업 결과 |
| `error_code` | text | yes | 오류 코드 |
| `error_message` | text | yes | 오류 메시지 |
| `attempts` | integer | no | 시도 횟수 |
| `scheduled_at` | timestamptz | yes | 예정 시각 |
| `started_at` | timestamptz | yes | 시작 시각 |
| `finished_at` | timestamptz | yes | 종료 시각 |
| `created_at` | timestamptz | no | 생성 시각 |

인덱스:

- `idx_job_runs_status_scheduled_at`
- `idx_job_runs_type_created_at`

## 6.16 audit_events

제품/운영 이벤트 로그.

| 컬럼 | 타입 | Null | 설명 |
| --- | --- | --- | --- |
| `id` | text | no | `aud_` 접두사 ID |
| `event_name` | text | no | 이벤트명 |
| `user_id` | text | yes | 사용자 ID |
| `actor_type` | text | no | user, admin, system |
| `actor_id` | text | yes | 행위자 ID |
| `properties` | jsonb | no | 추가 속성 |
| `created_at` | timestamptz | no | 생성 시각 |

금지:

- 카카오 토큰
- API key
- 원문 개인정보
- 외부 API 응답 원문 중 민감 정보

인덱스:

- `idx_audit_events_event_name_created_at`
- `idx_audit_events_user_id_created_at`

보존:

- MVP: 1년

## 7. 관계 및 삭제 정책

### 7.1 사용자 탈퇴

탈퇴 시 처리:

- `users.status = 'deleted'`
- `users.deleted_at = now()`
- `kakao_tokens.deleted_at = now()`
- `sessions.revoked_at = now()`
- `watchlists.deleted_at = now()`
- `watchlists.status = 'deleted'`
- `alert_settings`는 watchlist 삭제와 함께 비활성화 상태로 취급

보존:

- 알림 로그는 운영/분쟁 대응 정책에 따라 일정 기간 보존 가능
- 보존 시 사용자 식별 가능 정보는 최소화하거나 비식별화한다.

### 7.2 관심종목 삭제

관심종목 삭제 시:

- `watchlists.status = 'deleted'`
- `watchlists.deleted_at = now()`
- 이후 알림 후보 생성에서 제외

기존 `notification_logs`는 유지한다.

### 7.3 공통 데이터 삭제

`market_snapshots`, `news_items`, `market_events`, `llm_analyses`는 사용자 탈퇴와 직접 연동해 삭제하지 않는다. 공통 데이터로 보존 기간에 따라 삭제한다.

## 8. 인덱스 전략

### 8.1 대시보드

필요 쿼리:

- 사용자 활성 관심종목 목록
- 각 관심종목의 최신 가격
- 각 관심종목의 최신 분석
- 최근 알림

필요 인덱스:

```sql
create index idx_watchlists_user_id_status
on watchlists (user_id, status)
where deleted_at is null;

create index idx_market_snapshots_symbol_time
on market_snapshots (market, ticker, captured_at desc);

create index idx_llm_analyses_symbol_created_at
on llm_analyses (market, ticker, created_at desc);

create index idx_notification_logs_user_created_at
on notification_logs (user_id, created_at desc);
```

### 8.2 종목 검색

초기에는 외부 API 검색 결과를 바로 사용할 수 있다. 캐시를 사용할 경우:

```sql
create index idx_instruments_market_ticker
on instruments (market, ticker);

create index idx_instruments_market_display_name
on instruments (market, display_name);
```

한국어 종목명 검색 품질이 필요하면 별도 full-text 또는 trigram 인덱스를 검토한다.

### 8.3 중복 뉴스 제거

```sql
create unique index uniq_news_items_symbol_url_hash
on news_items (market, ticker, url_hash);
```

### 8.4 분석 캐시

```sql
create unique index uniq_llm_analyses_input
on llm_analyses (market, ticker, analysis_type, input_hash);
```

### 8.5 관심종목 중복 방지

```sql
create unique index uniq_watchlists_active_user_symbol
on watchlists (user_id, market, ticker)
where deleted_at is null;
```

## 9. 보존 정책

| 데이터 | 기본 보존 기간 | 비고 |
| --- | --- | --- |
| `sessions` | 만료 후 30일 | 보안 감사 목적 |
| `kakao_tokens` | 연결 해제 또는 탈퇴 즉시 삭제 | 원문 토큰 없음 |
| `market_snapshots` | 90일 | 장기 차트는 집계 테이블 분리 |
| `news_items` | 180일 | 저작권 정책에 따라 요약 삭제 가능 |
| `market_events` | 1년 | 공시/이벤트 확인 목적 |
| `llm_analyses` | 180일 | 비용/품질 분석 |
| `notification_logs` | 1년 | 사용자 이력 및 운영 대응 |
| `collector_logs` | 90일 | 운영 로그 |
| `job_runs` | 90일 | 운영 로그 |
| `audit_events` | 1년 | 감사 로그 |

## 10. 개인정보 및 민감정보

### 10.1 개인정보

개인정보 가능성이 있는 컬럼:

- `users.email`
- `users.nickname`
- `users.kakao_user_id`
- `sessions.ip_address`
- `sessions.user_agent`

처리 원칙:

- 필요한 최소 컬럼만 저장한다.
- 탈퇴 시 삭제 또는 비식별화한다.
- 운영 로그에 그대로 복사하지 않는다.

### 10.2 민감 운영정보

민감 운영정보:

- 카카오 access token
- 카카오 refresh token
- OpenAI API key
- 데이터 공급자 API key
- 내부 워커 토큰

처리 원칙:

- DB에는 암호화된 카카오 토큰만 저장한다.
- API key는 DB 저장 금지, Secret Manager 또는 환경변수 사용.
- 로그와 audit event에 저장 금지.

## 11. 마이그레이션 순서

### Phase 0

필수 테이블:

- `users`는 생략 가능
- `market_snapshots`
- `news_items`
- `llm_analyses`
- `notification_logs`
- `collector_logs`
- `job_runs`

로컬 단일 사용자에서는 설정 파일로 관심종목을 관리할 수 있다.

### Phase 1

추가 필수 테이블:

- `users`
- `user_terms`
- `kakao_tokens`
- `sessions`
- `instruments`
- `watchlists`
- `alert_settings`
- `audit_events`

### Phase 1.5

확장:

- `market_events` 활성 사용
- 국내주식 종목 마스터 확장
- 국내주식 이벤트 유형 추가

### Phase 2

확장:

- 관리자 계정 테이블 또는 외부 인증 연동
- 운영 지표 집계 테이블
- 초대 코드 테이블

### Phase 3

확장:

- 구독/요금제 테이블
- 결제 이력 테이블
- 사용량 집계 테이블

## 12. 향후 확장 테이블

### 12.1 invite_codes

공개 베타 초대 코드.

예상 컬럼:

- `id`
- `code_hash`
- `max_uses`
- `used_count`
- `expires_at`
- `created_at`

### 12.2 usage_counters

사용자별 비용/사용량 집계.

예상 컬럼:

- `id`
- `user_id`
- `period`
- `llm_input_tokens`
- `llm_output_tokens`
- `llm_cost`
- `data_api_calls`
- `notifications_sent`

### 12.3 subscriptions

Phase 3 유료화 검토 이후 추가.

예상 컬럼:

- `id`
- `user_id`
- `plan_id`
- `status`
- `current_period_start`
- `current_period_end`

## 13. 금지 테이블

현재 제품 범위에서는 다음 테이블을 만들지 않는다.

- `broker_accounts`
- `orders`
- `positions`
- `trades`
- `portfolio_holdings`
- `auto_trading_rules`

이 테이블들은 계좌 연동, 자동매매, 투자일임 영역으로 해석될 수 있으므로 별도 제품/법률 검토 전까지 제외한다.

## 14. 미정 사항

- ID 생성 라이브러리
- 카카오 토큰 암호화 방식
- 세션 저장소를 PostgreSQL로 둘지 Redis로 둘지 여부
- `instruments` 검색 품질 개선 방식
- 국내주식 데이터 공급자의 종목 마스터 포맷
- 뉴스 요약 보존 범위
- 장기 가격 데이터 집계 테이블 필요 여부
- 관리자 인증 테이블 설계

