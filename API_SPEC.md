# API 명세서: Stock Analysis Alert Service

작성일: 2026-05-20
상태: Draft
기준 문서: `PRD.md`, `USER_FLOW.md`, `SCREEN_SPEC.md`

## 1. 목적

이 문서는 국내주식과 미국주식 관심종목 자동 분석/카카오 알림 서비스의 API 계약을 정의한다. API는 웹 클라이언트, 백그라운드 워커, 관리자 화면에서 사용된다.

본 서비스는 정보성 모니터링과 알림 제공을 위한 API만 제공한다. 증권사 계좌 연동, 주문, 자동매매, 매수/매도 지시 API는 제공하지 않는다.

## 2. 범위

### 2.1 MVP 범위

- 카카오 로그인 및 세션 관리
- 약관 동의
- 카카오 알림 연결/해제/재연결
- 사용자 프로필 조회
- 미국주식 관심종목 CRUD
- 관심종목별 알림 설정
- 대시보드 조회
- 알림 이력 조회
- 계정 설정 및 탈퇴
- 내부 워커용 데이터 수집/분석/알림 처리 계약

### 2.2 확장 범위

- 국내주식 종목 검색 및 관심종목 등록
- 국내주식 공시/거래소 이벤트 조회
- 관리자 API
- 초대 코드
- 구독/요금제

## 3. API 기본 규칙

### 3.1 Base URL

```text
Local: https://localhost:3000/api
Production: https://{domain}/api
```

백엔드가 별도 서버로 분리될 경우:

```text
Production API: https://api.{domain}/v1
```

### 3.2 Versioning

MVP에서는 경로에 `/v1`을 포함하는 방식을 권장한다.

```text
/api/v1/users/me
```

### 3.3 Content Type

```http
Content-Type: application/json
Accept: application/json
```

### 3.4 인증 방식

웹 클라이언트는 서버 세션 쿠키 기반 인증을 사용한다.

```http
Cookie: session={session_id}
```

내부 워커와 관리자 API는 별도 서비스 토큰 또는 관리자 세션을 사용한다.

```http
Authorization: Bearer {internal_or_admin_token}
```

### 3.5 시간 형식

모든 API 시간은 ISO 8601 문자열로 반환한다.

```text
2026-05-20T09:10:00+09:00
```

저장 기준은 UTC를 권장하고, 사용자 표시 시 한국 시간으로 변환한다.

### 3.6 통화 및 가격

- 미국주식 가격: USD
- 국내주식 가격: KRW
- API는 `currency` 필드를 함께 반환한다.

## 4. 공통 응답 형식

### 4.1 성공 응답

```json
{
  "data": {},
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

목록 응답:

```json
{
  "data": [],
  "pagination": {
    "limit": 20,
    "cursor": "next_cursor",
    "has_more": true
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 4.2 오류 응답

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "요청 값이 올바르지 않습니다.",
    "details": [
      {
        "field": "price_change_threshold_percent",
        "message": "1 이상 20 이하 값을 입력하세요."
      }
    ]
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 4.3 공통 HTTP 상태 코드

| Status | 의미 |
| --- | --- |
| `200` | 성공 |
| `201` | 생성 성공 |
| `202` | 비동기 처리 접수 |
| `204` | 응답 본문 없음 |
| `400` | 잘못된 요청 |
| `401` | 인증 필요 |
| `403` | 권한 없음 |
| `404` | 리소스 없음 |
| `409` | 중복 또는 상태 충돌 |
| `422` | 검증 실패 |
| `429` | 요청 제한 |
| `500` | 서버 오류 |
| `503` | 외부 서비스 또는 점검 오류 |

### 4.4 공통 오류 코드

| Code | 설명 |
| --- | --- |
| `UNAUTHENTICATED` | 로그인 필요 |
| `FORBIDDEN` | 접근 권한 없음 |
| `NOT_FOUND` | 리소스 없음 |
| `VALIDATION_ERROR` | 입력값 검증 실패 |
| `DUPLICATE_WATCHLIST` | 이미 등록된 관심종목 |
| `UNSUPPORTED_MARKET` | 현재 지원하지 않는 시장 |
| `WATCHLIST_LIMIT_EXCEEDED` | 관심종목 수 제한 초과 |
| `KAKAO_AUTH_FAILED` | 카카오 인증 실패 |
| `KAKAO_TOKEN_EXPIRED` | 카카오 토큰 만료 |
| `KAKAO_MESSAGE_FAILED` | 카카오 메시지 발송 실패 |
| `MARKET_DATA_DELAYED` | 시장 데이터 지연 |
| `LLM_ANALYSIS_FAILED` | LLM 분석 실패 |
| `RATE_LIMITED` | 요청 제한 |
| `INTERNAL_ERROR` | 내부 오류 |

## 5. 공통 Enum

### 5.1 Market

```json
["US", "KR"]
```

MVP에서는 `US`만 등록 가능하다. `KR`은 Phase 1.5에서 활성화한다.

### 5.2 User Status

```json
[
  "anonymous",
  "authenticated",
  "onboarding_required",
  "active",
  "notification_disconnected",
  "suspended",
  "deleted"
]
```

### 5.3 Watchlist Status

```json
["active", "paused", "invalid", "unsupported", "deleted"]
```

### 5.4 Alert Level

```json
["info", "watch", "important", "system"]
```

### 5.5 Notification Status

```json
[
  "pending",
  "sent",
  "failed",
  "skipped_duplicate",
  "skipped_quiet_hours",
  "requires_reconnect"
]
```

### 5.6 Notification Type

```json
[
  "daily_summary",
  "price_change",
  "news",
  "earnings",
  "disclosure",
  "trading_halt",
  "investment_warning",
  "volume_spike",
  "system"
]
```

## 6. 주요 리소스 스키마

### 6.1 User

```json
{
  "id": "usr_01HX...",
  "kakao_user_id": "123456789",
  "email": "user@example.com",
  "nickname": "사용자",
  "status": "active",
  "terms_accepted_at": "2026-05-20T09:00:00+09:00",
  "created_at": "2026-05-20T09:00:00+09:00"
}
```

### 6.2 Kakao Connection

```json
{
  "connected": true,
  "status": "connected",
  "expires_at": "2026-05-20T15:00:00+09:00",
  "last_test_sent_at": "2026-05-20T09:05:00+09:00",
  "requires_reconnect": false
}
```

토큰 원문은 API 응답에 포함하지 않는다.

### 6.3 Watchlist

```json
{
  "id": "wl_01HX...",
  "market": "US",
  "ticker": "NVDA",
  "display_name": "NVIDIA Corp.",
  "memo": "AI 반도체 관심종목",
  "status": "active",
  "is_alert_enabled": true,
  "created_at": "2026-05-20T09:10:00+09:00"
}
```

### 6.4 Alert Setting

```json
{
  "watchlist_id": "wl_01HX...",
  "daily_summary_enabled": true,
  "price_change_enabled": true,
  "price_change_threshold_percent": 3,
  "news_alert_enabled": true,
  "earnings_alert_enabled": true,
  "disclosure_alert_enabled": false,
  "trading_event_alert_enabled": false,
  "quiet_hours_enabled": false,
  "quiet_hours_start": null,
  "quiet_hours_end": null,
  "updated_at": "2026-05-20T09:10:00+09:00"
}
```

### 6.5 Market Snapshot

```json
{
  "market": "US",
  "ticker": "NVDA",
  "price": 924.3,
  "currency": "USD",
  "change_percent": 4.2,
  "volume": 41230000,
  "market_status": "closed",
  "captured_at": "2026-05-20T08:30:00+09:00",
  "source": "market_data_provider"
}
```

### 6.6 News Item

```json
{
  "id": "news_01HX...",
  "market": "US",
  "ticker": "NVDA",
  "title": "AI chip demand boosts semiconductor sector",
  "summary": "AI 반도체 수요 관련 뉴스 요약",
  "url": "https://example.com/news/1",
  "source": "news_provider",
  "published_at": "2026-05-20T07:30:00+09:00"
}
```

### 6.7 LLM Analysis

```json
{
  "id": "ana_01HX...",
  "market": "US",
  "ticker": "NVDA",
  "analysis_type": "price_news_summary",
  "alert_level": "watch",
  "summary": "주요 뉴스와 가격 변동이 동시에 발생했습니다.",
  "risk_flags": ["high_volatility", "earnings_week"],
  "user_message": "NVDA 변동성 확대. 장 시작 후 거래량과 추가 뉴스를 확인하세요.",
  "model": "gpt-5.5",
  "created_at": "2026-05-20T09:10:00+09:00"
}
```

### 6.8 Notification

```json
{
  "id": "noti_01HX...",
  "watchlist_id": "wl_01HX...",
  "market": "US",
  "ticker": "NVDA",
  "type": "price_change",
  "alert_level": "watch",
  "channel": "kakao_memo",
  "title": "NVDA 변동성 확대",
  "message": "[미국주식 모니터링]\nNVDA 변동성 확대\n\n현재 흐름: 전일 대비 +4.2%\n...",
  "status": "sent",
  "error_message": null,
  "sent_at": "2026-05-20T09:10:10+09:00",
  "created_at": "2026-05-20T09:10:00+09:00"
}
```

## 7. 인증 API

### 7.1 카카오 로그인 시작

```http
GET /api/v1/auth/kakao/login
```

카카오 OAuth 인증 URL로 리다이렉트한다.

응답:

```http
302 Location: https://kauth.kakao.com/oauth/authorize?...
```

### 7.2 카카오 인증 콜백

```http
GET /api/v1/auth/kakao/callback?code={code}&state={state}
```

카카오 인증 코드를 처리하고 서비스 세션을 생성한다.

성공 응답:

```http
302 Location: /terms
```

라우팅 규칙은 사용자 상태에 따라 결정한다.

| 사용자 상태 | Redirect |
| --- | --- |
| 약관 미동의 | `/terms` |
| 카카오 알림 미연결 | `/connect/kakao` |
| 온보딩 미완료 | `/onboarding/watchlist` |
| 활성 사용자 | `/dashboard` |

### 7.3 로그아웃

```http
POST /api/v1/auth/logout
```

응답:

```json
{
  "data": {
    "success": true
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

## 8. 사용자 API

### 8.1 내 정보 조회

```http
GET /api/v1/users/me
```

응답:

```json
{
  "data": {
    "id": "usr_01HX...",
    "email": "user@example.com",
    "nickname": "사용자",
    "status": "active",
    "kakao_connection": {
      "connected": true,
      "requires_reconnect": false
    },
    "notification_paused_until": null,
    "created_at": "2026-05-20T09:00:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 8.2 약관 동의 저장

```http
POST /api/v1/users/me/terms
```

요청:

```json
{
  "service_terms_accepted": true,
  "privacy_policy_accepted": true,
  "investment_disclaimer_accepted": true
}
```

응답:

```json
{
  "data": {
    "terms_accepted_at": "2026-05-20T09:05:00+09:00",
    "next_step": "connect_kakao"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:05:00+09:00"
  }
}
```

검증:

- 모든 필수 동의 값은 `true`여야 한다.

### 8.3 전체 알림 일시중지

```http
PATCH /api/v1/users/me/notification-preferences
```

요청:

```json
{
  "notifications_enabled": true,
  "paused_until": null
}
```

오늘 하루 일시중지 예시:

```json
{
  "notifications_enabled": false,
  "paused_until": "2026-05-20T23:59:59+09:00"
}
```

응답:

```json
{
  "data": {
    "notifications_enabled": false,
    "paused_until": "2026-05-20T23:59:59+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 8.4 서비스 탈퇴

```http
DELETE /api/v1/users/me
```

요청:

```json
{
  "confirm": true
}
```

응답:

```http
204 No Content
```

처리 정책:

- 카카오 토큰 삭제
- 관심종목 비활성화 또는 삭제
- 사용자 개인정보 삭제 또는 비식별화
- 세션 만료

## 9. 카카오 알림 API

### 9.1 카카오 알림 연결 상태 조회

```http
GET /api/v1/kakao/connection
```

응답:

```json
{
  "data": {
    "connected": true,
    "status": "connected",
    "expires_at": "2026-05-20T15:00:00+09:00",
    "last_test_sent_at": "2026-05-20T09:05:00+09:00",
    "requires_reconnect": false
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 9.2 카카오 알림 연결 시작

```http
GET /api/v1/kakao/connect
```

카카오 메시지 권한 동의 URL로 리다이렉트한다.

응답:

```http
302 Location: https://kauth.kakao.com/oauth/authorize?...
```

### 9.3 카카오 알림 연결 콜백

```http
GET /api/v1/kakao/callback?code={code}&state={state}
```

카카오 메시지 권한 토큰을 저장하고 테스트 메시지 발송을 예약한다.

성공 응답:

```http
302 Location: /connect/kakao?status=connected
```

### 9.4 테스트 메시지 발송

```http
POST /api/v1/kakao/test-message
```

응답:

```json
{
  "data": {
    "status": "sent",
    "sent_at": "2026-05-20T09:06:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:06:00+09:00"
  }
}
```

### 9.5 카카오 알림 연결 해제

```http
DELETE /api/v1/kakao/connection
```

응답:

```http
204 No Content
```

처리 정책:

- 저장된 카카오 access token, refresh token 삭제
- 사용자 상태를 `notification_disconnected`로 변경
- 알림 발송 중지

## 10. 종목 검색 API

### 10.1 종목 검색

```http
GET /api/v1/instruments/search?market=US&q=NVDA&limit=10
```

Query:

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `market` | string | 예 | `US`, `KR` |
| `q` | string | 예 | 티커, 종목명, 종목코드 |
| `limit` | number | 아니오 | 기본 10, 최대 20 |

응답:

```json
{
  "data": [
    {
      "market": "US",
      "ticker": "NVDA",
      "display_name": "NVIDIA Corp.",
      "exchange": "NASDAQ",
      "currency": "USD",
      "is_supported": true
    }
  ],
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

국내주식 Phase 1.5 예시:

```json
{
  "data": [
    {
      "market": "KR",
      "ticker": "005930",
      "display_name": "삼성전자",
      "exchange": "KOSPI",
      "currency": "KRW",
      "is_supported": true
    }
  ],
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

MVP 정책:

- `market=KR` 요청은 `UNSUPPORTED_MARKET` 또는 `is_supported=false` 응답으로 처리할 수 있다.

## 11. 관심종목 API

### 11.1 관심종목 목록 조회

```http
GET /api/v1/watchlists?market=US&status=active
```

Query:

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `market` | string | 아니오 | `US`, `KR` |
| `status` | string | 아니오 | 기본 `active` |

응답:

```json
{
  "data": [
    {
      "id": "wl_01HX...",
      "market": "US",
      "ticker": "NVDA",
      "display_name": "NVIDIA Corp.",
      "memo": "AI 반도체 관심종목",
      "status": "active",
      "is_alert_enabled": true,
      "latest_snapshot": {
        "price": 924.3,
        "currency": "USD",
        "change_percent": 4.2,
        "captured_at": "2026-05-20T08:30:00+09:00"
      },
      "latest_analysis": {
        "alert_level": "watch",
        "summary": "주요 뉴스와 가격 변동이 동시에 발생했습니다.",
        "created_at": "2026-05-20T09:10:00+09:00"
      },
      "last_notification_at": "2026-05-20T09:10:10+09:00",
      "created_at": "2026-05-20T09:00:00+09:00"
    }
  ],
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 11.2 관심종목 생성

```http
POST /api/v1/watchlists
```

요청:

```json
{
  "market": "US",
  "ticker": "NVDA",
  "display_name": "NVIDIA Corp.",
  "memo": "AI 반도체 관심종목",
  "alert_setting": {
    "daily_summary_enabled": true,
    "price_change_enabled": true,
    "price_change_threshold_percent": 3,
    "news_alert_enabled": true,
    "earnings_alert_enabled": true,
    "quiet_hours_enabled": false,
    "quiet_hours_start": null,
    "quiet_hours_end": null
  }
}
```

응답:

```json
{
  "data": {
    "id": "wl_01HX...",
    "market": "US",
    "ticker": "NVDA",
    "display_name": "NVIDIA Corp.",
    "memo": "AI 반도체 관심종목",
    "status": "active",
    "is_alert_enabled": true,
    "created_at": "2026-05-20T09:10:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

검증:

- `market`은 `US` 또는 활성화된 `KR`이어야 한다.
- `ticker`는 시장별 형식에 맞아야 한다.
- 동일 사용자 내 `market + ticker`는 중복 등록할 수 없다.
- 가격 변동 기준은 1~20 사이 숫자여야 한다.

### 11.3 관심종목 상세 조회

```http
GET /api/v1/watchlists/{watchlist_id}
```

응답:

```json
{
  "data": {
    "watchlist": {
      "id": "wl_01HX...",
      "market": "US",
      "ticker": "NVDA",
      "display_name": "NVIDIA Corp.",
      "memo": "AI 반도체 관심종목",
      "status": "active",
      "is_alert_enabled": true,
      "created_at": "2026-05-20T09:00:00+09:00"
    },
    "alert_setting": {
      "daily_summary_enabled": true,
      "price_change_enabled": true,
      "price_change_threshold_percent": 3,
      "news_alert_enabled": true,
      "earnings_alert_enabled": true,
      "quiet_hours_enabled": false,
      "quiet_hours_start": null,
      "quiet_hours_end": null
    },
    "latest_snapshot": {
      "price": 924.3,
      "currency": "USD",
      "change_percent": 4.2,
      "volume": 41230000,
      "market_status": "closed",
      "captured_at": "2026-05-20T08:30:00+09:00"
    },
    "latest_analysis": {
      "alert_level": "watch",
      "summary": "주요 뉴스와 가격 변동이 동시에 발생했습니다.",
      "risk_flags": ["high_volatility", "earnings_week"],
      "user_message": "NVDA 변동성 확대. 장 시작 후 거래량과 추가 뉴스를 확인하세요.",
      "created_at": "2026-05-20T09:10:00+09:00"
    },
    "recent_news": [],
    "recent_events": [],
    "recent_notifications": []
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 11.4 관심종목 수정

```http
PATCH /api/v1/watchlists/{watchlist_id}
```

요청:

```json
{
  "display_name": "NVIDIA",
  "memo": "실적 발표 전후 확인",
  "is_alert_enabled": true
}
```

응답:

```json
{
  "data": {
    "id": "wl_01HX...",
    "display_name": "NVIDIA",
    "memo": "실적 발표 전후 확인",
    "is_alert_enabled": true,
    "updated_at": "2026-05-20T09:20:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:20:00+09:00"
  }
}
```

수정 불가:

- `market`
- `ticker`

### 11.5 관심종목 삭제

```http
DELETE /api/v1/watchlists/{watchlist_id}
```

응답:

```http
204 No Content
```

## 12. 알림 설정 API

### 12.1 종목별 알림 설정 조회

```http
GET /api/v1/watchlists/{watchlist_id}/alert-setting
```

응답:

```json
{
  "data": {
    "watchlist_id": "wl_01HX...",
    "daily_summary_enabled": true,
    "price_change_enabled": true,
    "price_change_threshold_percent": 3,
    "news_alert_enabled": true,
    "earnings_alert_enabled": true,
    "disclosure_alert_enabled": false,
    "trading_event_alert_enabled": false,
    "quiet_hours_enabled": false,
    "quiet_hours_start": null,
    "quiet_hours_end": null,
    "updated_at": "2026-05-20T09:10:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 12.2 종목별 알림 설정 수정

```http
PUT /api/v1/watchlists/{watchlist_id}/alert-setting
```

요청:

```json
{
  "daily_summary_enabled": true,
  "price_change_enabled": true,
  "price_change_threshold_percent": 5,
  "news_alert_enabled": true,
  "earnings_alert_enabled": true,
  "disclosure_alert_enabled": false,
  "trading_event_alert_enabled": false,
  "quiet_hours_enabled": true,
  "quiet_hours_start": "23:00",
  "quiet_hours_end": "07:00"
}
```

응답:

```json
{
  "data": {
    "watchlist_id": "wl_01HX...",
    "price_change_threshold_percent": 5,
    "quiet_hours_enabled": true,
    "quiet_hours_start": "23:00",
    "quiet_hours_end": "07:00",
    "updated_at": "2026-05-20T09:25:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:25:00+09:00"
  }
}
```

검증:

- `price_change_threshold_percent`: 1~20
- `quiet_hours_enabled=true`이면 시작/종료 시간이 필수
- `market=US`인 관심종목은 국내주식 전용 옵션을 무시하거나 `false`로 저장한다.

## 13. 대시보드 API

### 13.1 대시보드 요약 조회

```http
GET /api/v1/dashboard
```

응답:

```json
{
  "data": {
    "user_status": "active",
    "kakao_connection": {
      "connected": true,
      "requires_reconnect": false
    },
    "summary": {
      "active_watchlists_count": 5,
      "notifications_today_count": 3,
      "data_delay_count": 0,
      "important_alert_count": 1
    },
    "watchlists": [],
    "recent_notifications": []
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

## 14. 알림 이력 API

### 14.1 알림 목록 조회

```http
GET /api/v1/notifications?market=US&status=sent&limit=20&cursor={cursor}
```

Query:

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `market` | string | 아니오 | `US`, `KR` |
| `ticker` | string | 아니오 | 종목 코드 |
| `type` | string | 아니오 | 알림 유형 |
| `alert_level` | string | 아니오 | 알림 단계 |
| `status` | string | 아니오 | 발송 상태 |
| `date_from` | string | 아니오 | ISO 8601 |
| `date_to` | string | 아니오 | ISO 8601 |
| `limit` | number | 아니오 | 기본 20, 최대 100 |
| `cursor` | string | 아니오 | 다음 페이지 커서 |

응답:

```json
{
  "data": [
    {
      "id": "noti_01HX...",
      "watchlist_id": "wl_01HX...",
      "market": "US",
      "ticker": "NVDA",
      "display_name": "NVIDIA Corp.",
      "type": "price_change",
      "alert_level": "watch",
      "title": "NVDA 변동성 확대",
      "status": "sent",
      "sent_at": "2026-05-20T09:10:10+09:00",
      "created_at": "2026-05-20T09:10:00+09:00"
    }
  ],
  "pagination": {
    "limit": 20,
    "cursor": null,
    "has_more": false
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 14.2 알림 상세 조회

```http
GET /api/v1/notifications/{notification_id}
```

응답:

```json
{
  "data": {
    "id": "noti_01HX...",
    "watchlist_id": "wl_01HX...",
    "market": "US",
    "ticker": "NVDA",
    "display_name": "NVIDIA Corp.",
    "type": "price_change",
    "alert_level": "watch",
    "channel": "kakao_memo",
    "title": "NVDA 변동성 확대",
    "message": "[미국주식 모니터링]\nNVDA 변동성 확대\n...",
    "status": "sent",
    "error_message": null,
    "related_news": [],
    "related_events": [],
    "sent_at": "2026-05-20T09:10:10+09:00",
    "created_at": "2026-05-20T09:10:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

## 15. 내부 워커 API/계약

내부 워커는 외부 사용자에게 노출하지 않는다. 같은 코드베이스의 작업 큐로 처리하는 것을 우선하고, 별도 워커 서버를 둘 경우 내부 토큰으로 보호한다.

### 15.1 시장 데이터 수집 작업 생성

```http
POST /api/internal/jobs/collect-market-data
Authorization: Bearer {internal_token}
```

요청:

```json
{
  "market": "US",
  "tickers": ["NVDA", "AAPL"],
  "reason": "scheduled",
  "requested_at": "2026-05-20T09:00:00+09:00"
}
```

응답:

```json
{
  "data": {
    "job_id": "job_01HX...",
    "status": "queued"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:00:00+09:00"
  }
}
```

### 15.2 뉴스 수집 작업 생성

```http
POST /api/internal/jobs/collect-news
Authorization: Bearer {internal_token}
```

요청:

```json
{
  "market": "US",
  "tickers": ["NVDA", "AAPL"],
  "lookback_hours": 12,
  "reason": "scheduled"
}
```

### 15.3 LLM 분석 작업 생성

```http
POST /api/internal/jobs/analyze
Authorization: Bearer {internal_token}
```

요청:

```json
{
  "market": "US",
  "ticker": "NVDA",
  "analysis_type": "price_news_summary",
  "snapshot_id": "snap_01HX...",
  "news_item_ids": ["news_01HX..."],
  "force": false
}
```

응답:

```json
{
  "data": {
    "job_id": "job_01HX...",
    "status": "queued",
    "cache_hit": false
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:00:00+09:00"
  }
}
```

### 15.4 알림 발송 작업 생성

```http
POST /api/internal/jobs/send-notifications
Authorization: Bearer {internal_token}
```

요청:

```json
{
  "analysis_id": "ana_01HX...",
  "watchlist_ids": ["wl_01HX..."],
  "notification_type": "price_change"
}
```

응답:

```json
{
  "data": {
    "job_id": "job_01HX...",
    "status": "queued",
    "candidate_count": 1
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:00:00+09:00"
  }
}
```

## 16. LLM 분석 출력 계약

LLM 출력은 JSON Schema 기반 구조화 출력으로 검증한다.

### 16.1 Analysis Output Schema

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "market": {
      "type": "string",
      "enum": ["US", "KR"]
    },
    "ticker": {
      "type": "string"
    },
    "alert_level": {
      "type": "string",
      "enum": ["info", "watch", "important", "system"]
    },
    "summary": {
      "type": "string",
      "maxLength": 500
    },
    "risk_flags": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "maxItems": 10
    },
    "user_message": {
      "type": "string",
      "maxLength": 700
    }
  },
  "required": [
    "market",
    "ticker",
    "alert_level",
    "summary",
    "risk_flags",
    "user_message"
  ]
}
```

### 16.2 후처리 검증

LLM 결과 저장 전 다음 검증을 수행한다.

- 금지 문구 포함 여부
- `market`, `ticker` 일치 여부
- `alert_level` enum 일치 여부
- `summary`, `user_message` 길이 제한
- 사용자에게 매수/매도 행동을 직접 지시하는 문장 여부

검증 실패 시:

- 1회 재시도
- 재시도 실패 시 `LLM_ANALYSIS_FAILED` 기록
- 필요하면 기본 템플릿 알림으로 대체

## 17. 관리자 API

관리자 API는 Phase 2 구현 대상이다.

### 17.1 관리자 요약 조회

```http
GET /api/v1/admin/summary
Authorization: Bearer {admin_token}
```

응답:

```json
{
  "data": {
    "active_users_count": 12,
    "active_watchlists_count": 84,
    "collector_success_rate": 98.0,
    "llm_failure_rate": 1.2,
    "notification_success_rate": 96.0,
    "recent_incidents": []
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 17.2 수집 로그 조회

```http
GET /api/v1/admin/collector-logs?market=US&status=failed&limit=50
Authorization: Bearer {admin_token}
```

### 17.3 분석 로그 조회

```http
GET /api/v1/admin/analysis-logs?market=US&status=failed&limit=50
Authorization: Bearer {admin_token}
```

### 17.4 알림 로그 조회

```http
GET /api/v1/admin/notification-logs?status=failed&limit=50
Authorization: Bearer {admin_token}
```

### 17.5 사용자 알림 임시 중지

```http
POST /api/v1/admin/users/{user_id}/suspend-notifications
Authorization: Bearer {admin_token}
```

요청:

```json
{
  "reason": "카카오 발송 오류 반복",
  "until": "2026-05-21T00:00:00+09:00"
}
```

응답:

```json
{
  "data": {
    "user_id": "usr_01HX...",
    "notifications_suspended": true,
    "until": "2026-05-21T00:00:00+09:00"
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

## 18. 국내주식 확장 API

Phase 1.5에서 활성화한다.

### 18.1 국내주식 종목 검색

기존 종목 검색 API를 재사용한다.

```http
GET /api/v1/instruments/search?market=KR&q=삼성전자
```

### 18.2 국내주식 이벤트 조회

```http
GET /api/v1/watchlists/{watchlist_id}/market-events?limit=20
```

응답:

```json
{
  "data": [
    {
      "id": "evt_01HX...",
      "market": "KR",
      "ticker": "005930",
      "event_type": "disclosure",
      "title": "공시 이벤트 제목",
      "description": "공시 요약",
      "source": "event_provider",
      "occurred_at": "2026-05-20T09:00:00+09:00"
    }
  ],
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

### 18.3 국내주식 알림 설정

기존 알림 설정 API를 재사용하고 국내주식 전용 필드를 활성화한다.

```json
{
  "disclosure_alert_enabled": true,
  "trading_event_alert_enabled": true
}
```

## 19. 보안 요구사항

- 카카오 access token과 refresh token은 암호화 저장한다.
- API 응답에 토큰 원문을 포함하지 않는다.
- 운영 로그에 토큰, API key, 개인정보를 기록하지 않는다.
- 사용자 리소스는 `user_id` 기준으로 접근 권한을 검사한다.
- 관리자 API는 일반 사용자 세션으로 접근할 수 없다.
- 내부 워커 API는 외부 인터넷에 공개하지 않거나 내부 토큰으로 보호한다.
- CSRF 보호가 필요한 쿠키 기반 POST/PATCH/DELETE 요청에는 CSRF 토큰을 사용한다.

## 20. Rate Limit 정책

MVP 기본값:

| 대상 | 제한 |
| --- | --- |
| 인증 API | IP당 10회/분 |
| 종목 검색 | 사용자당 60회/분 |
| 관심종목 생성 | 사용자당 30회/시간 |
| 알림 설정 수정 | 사용자당 60회/시간 |
| 테스트 메시지 | 사용자당 5회/시간 |
| 관리자 API | 관리자당 120회/분 |

제한 초과 응답:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "요청이 너무 많습니다. 잠시 후 다시 시도하세요."
  },
  "meta": {
    "request_id": "req_01HX...",
    "timestamp": "2026-05-20T09:10:00+09:00"
  }
}
```

## 21. 알림 발송 정책

### 21.1 발송 전 필터 순서

```text
알림 후보 생성
  → 사용자 전체 알림 상태 확인
  → 카카오 연결 상태 확인
  → 종목 알림 활성화 확인
  → 알림 유형별 설정 확인
  → 중복 제한 확인
  → 방해 금지 시간 확인
  → 카카오 발송
  → 로그 저장
```

### 21.2 중복 제한

MVP 기본값:

- 동일 사용자, 동일 종목, 동일 알림 유형은 60분 내 1회 발송
- `alert_level`이 `important`로 상승한 경우 예외적으로 발송 가능
- 시스템 알림은 별도 정책을 적용한다.

### 21.3 방해 금지 시간

- `quiet_hours_enabled=false`: 즉시 발송
- `quiet_hours_enabled=true`: 해당 시간대에는 일반 알림을 보류하거나 생략
- `important`, `system` 알림은 정책에 따라 즉시 발송 가능

## 22. 추적 이벤트 API/계약

이벤트는 내부 로깅으로 저장하며 외부 응답에는 포함하지 않는다.

```json
{
  "event_name": "watchlist_created",
  "user_id": "usr_01HX...",
  "properties": {
    "market": "US",
    "ticker": "NVDA"
  },
  "created_at": "2026-05-20T09:10:00+09:00"
}
```

기록 대상:

- `user_signed_up`
- `kakao_connected`
- `kakao_reconnect_required`
- `watchlist_created`
- `watchlist_deleted`
- `alert_setting_updated`
- `market_data_collected`
- `news_collected`
- `llm_analysis_created`
- `llm_analysis_failed`
- `notification_sent`
- `notification_failed`
- `notification_skipped_duplicate`
- `user_deleted_account`

## 23. 구현 우선순위

### Phase 0

- 내부 설정 기반 관심종목 로딩
- 시장 데이터 수집 함수
- 뉴스 수집 함수
- LLM 분석 함수
- 카카오 테스트 메시지 발송 함수
- 알림 로그 저장

### Phase 1

- 인증 API
- 사용자 API
- 카카오 알림 API
- 종목 검색 API
- 관심종목 API
- 알림 설정 API
- 대시보드 API
- 알림 이력 API

### Phase 1.5

- 국내주식 검색 활성화
- 국내주식 이벤트 API
- 국내주식 전용 알림 설정

### Phase 2

- 관리자 API
- 초대 코드 API
- 운영 지표 API

### Phase 3

- 구독/요금제 API
- 관심종목 수 제한 정책 API
- 결제 API

## 24. 미정 사항

- 세션 저장 방식
- CSRF 토큰 전달 방식
- API 서버와 웹 서버 분리 여부
- 미국주식 가격 데이터 공급자
- 국내주식 가격 데이터 공급자
- 뉴스 데이터 공급자
- 카카오 토큰 갱신 실패 시 사용자에게 알리는 대체 채널
- 관리자 인증 방식
- 알림 재발송 권한 범위

