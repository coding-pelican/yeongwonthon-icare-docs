# I-CARE | 사업 모델 및 구독·계정 연동 명세

2026-11-29 · 영원톤 1팀

## 1. 사업 모델

I-CARE는 자녀의 스마트폰 사용 관리를 초기 이용 동기로 삼고, 자동 수집된 활동 통계의 분석과 가족 소통 지원을 지속 이용 가치로 제공한다. 학부모 커뮤니티는 정보 교류와 재방문을 지원한다.

수익원은 학부모의 월 구독료와 교육기관 광고·제휴다. 해커톤 결과물은 구독 상품 조회, 가상 구독 변경, 계정별 구독 상태 저장 및 화면 반영까지 구현한다. 실제 과금, 자동 갱신, 결제수단 등록 및 광고 판매는 포함하지 않는다.

이번 구현에서는 AI 분석과 커뮤니티 혜택을 하나의 I-CARE PASS로 묶는다. 별도 구독 상품으로의 분리는 후속 사업 범위다.

## 2. I-CARE PASS

| 혜택 | BASIC | BLUE | GOLD |
|---|---|---|---|
| 월 구독료 | 무료 | 9,900원 | 19,900원 |
| 기본 사용 관리 | 제공 | 제공 | 제공 |
| 기본 관심사 TOP 5 | 제공 | 제공 | 제공 |
| 기본 대화·활동 추천 | 제공 | 제공 | 제공 |
| 학부모 커뮤니티 | 제공 | 제공 | 제공 |
| 상세 관심사 분석·추천 | - | 제공 | 제공 |
| 주간 리포트·관심사 변화 | - | 제공 | 제공 |
| 상세 월간 리포트 | - | - | 제공 |
| 다자녀 심층 분석 | - | - | 제공 |
| 구독 배지 | - | BLUE | GOLD |

가격은 기존 팀 기획의 상품 가설이다. 현재 구현된 기본 사용 관리 기능은 사용 기록 조회 및 목표 설정이며 OS 수준의 자동 차단을 의미하지 않는다.

상품에 포함된 혜택과 현재 사용 가능한 기능은 별도로 관리한다. 기존 자녀 연결, 수집 동의, 데이터 열람, 사용 목표 및 기본 분석 기능은 구독 전환이나 해지로 제거하지 않는다. 다자녀 연결 자체는 기존 가족 기능이며 GOLD의 차별점은 다자녀 심층 분석이다.

| 혜택 코드 | 현재 구현 범위 |
|---|---|
| `subscription_badge` | 계정 등급 표시 및 구독 배지 |
| `detailed_interests` | 관측 주제별 이용 시간과 관측 일수 |
| `weekly_report` | 최근 7일 관측과 직전 기간 비교 |
| `monthly_report` | 최근 30일 관측과 직전 기간 비교 |
| `enhanced_recommendations` | 관측 근거가 연결된 규칙 기반 대화 제안 |
| `multi_child_analysis` | 동의한 자녀별 관측과 공통 분류 |

확장 리포트는 부모 앱 분석 화면에서 조회한다. 실제 사용 가능 상태는 서버가 반환하는 `availableBenefits`와 이용 자격을 따른다.

배지는 유료 상품 이용 등급을 나타내며, 신원 인증이나 학부모 자격 인증을 의미하지 않는다. 광고 구매 여부는 AI 추천·교육기관 평가 점수에 영향을 주지 않는다.

## 3. 부모 앱 사용자 경험

기존 `홈 / 분석 / 커뮤니티 / 내 정보` 하단 탭을 유지한다. 구독은 부모의 계정 기능으로 제공한다.

### 3.1 내 정보

로그인된 부모 계정의 현재 이용권, 월 가격, 가상 구독 여부를 표시한다. 이용권 카드를 선택하면 I-CARE PASS 페이지로 이동한다. 로그인 전에는 로그인 진입점을 제공한다. 자녀 연결 및 지원용 계정 ID 기능은 유지한다.

### 3.2 I-CARE PASS

세 상품의 가격·혜택·현재 이용 중인 상품을 한 화면에서 비교한다. 기존 부모 앱의 Pretendard, 색상 팔레트, 카드 스타일, 접근성 및 화면 전환 규칙을 사용한다.

| 상품 | 표시 |
|---|---|
| BASIC | 무료, 기본 기능, 기존 서비스 색상 |
| BLUE | 월 9,900원, 청색 배지 |
| GOLD | 월 19,900원, 금색 배지 |

현재 상품은 선택 상태와 별개로 `이용 중`을 표시한다. 제공 예정 혜택은 `제공 예정`으로 구분한다. 유료 상품 선택 시 `BLUE PASS 체험하기` 또는 `GOLD PASS 체험하기`를 표시한다. 유료 이용권에서 BASIC 선택 시 `BASIC으로 변경`을 표시한다. 현재 상품과 동일한 선택은 변경 버튼을 비활성화한다.

### 3.3 가상 구독 변경

1. 상품을 선택한다.
2. 확인 화면에 선택 상품, 월 표시 가격, 실제 결제가 발생하지 않는다는 내용을 표시한다.
3. 확인 시 서버에 구독 변경을 요청한다. 처리 중에는 중복 제출을 막는다.
4. 서버가 반환한 구독 상태를 반영하고 내 정보와 구독 페이지의 현재 등급을 갱신한다.
5. 구독 페이지를 다시 열거나 동일 계정으로 앱을 재시작해도 변경된 상태가 유지된다.

서버 오류 또는 네트워크 장애 시 기존 확정 등급을 유지하고 다시 조회하거나 재시도할 수 있다. 실제 결제 카드 정보, 비밀번호, 결제 인증 정보는 입력하지 않는다.

## 4. 시스템 구조

```mermaid
flowchart TD
    A[Flutter ParentAccount] --> B[Flutter BillingPage]
    A --> C[기존 CommunityConnection]
    B --> C
    C --> D[Dart Gateway]
    D --> E[Go REST API]
    E --> F[계정 인증 및 구독 서비스]
    F --> G[(SQLite users / subscriptions / billing_events)]
```

기존 부모 Bearer 세션과 계정 ID를 사용한다. Dart 게이트웨이는 기존 `/v1/*` 프록시를 통해 구독 요청을 Go 서버에 전달한다. 구독 상태는 클라이언트의 임시 상태가 아니라 서버 DB가 관리한다. 실제 결제 사업자 대신 서버 내부의 가상 결제 처리가 구독 상태를 변경한다.

구독 주체는 `users.id`로 식별되는 부모 계정이다. 부모의 가족 소속 및 자녀 데이터 접근 권한은 기존 인증·가족 정책을 그대로 따른다. 구독 등급은 가족 접근 권한을 확대하지 않는다.

## 5. 데이터 모델

기존 `users`, `sessions`, `family_members` 테이블은 유지한다. 다음 테이블을 추가한다.

```sql
CREATE TABLE IF NOT EXISTS subscriptions (
    user_id TEXT PRIMARY KEY REFERENCES users(id),
    plan_id TEXT NOT NULL
        CHECK (plan_id IN ('basic', 'blue', 'gold')),
    status TEXT NOT NULL DEFAULT 'active'
        CHECK (status = 'active'),
    updated_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS billing_events (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES users(id),
    request_key TEXT NOT NULL,
    previous_plan_id TEXT NOT NULL
        CHECK (previous_plan_id IN ('basic', 'blue', 'gold')),
    plan_id TEXT NOT NULL
        CHECK (plan_id IN ('basic', 'blue', 'gold')),
    amount_krw INTEGER NOT NULL CHECK (amount_krw >= 0),
    billing_mode TEXT NOT NULL DEFAULT 'simulated'
        CHECK (billing_mode = 'simulated'),
    created_at TEXT NOT NULL,
    UNIQUE (user_id, request_key)
);
```

- 구독 행이 없는 부모 계정은 BASIC이다. 기존 계정에는 별도 데이터 변환이 필요하지 않다.
- 상품 카탈로그와 가격은 서버의 고정된 상품 정의에서 결정한다.
- `billing_events.amount_krw`는 가상 거래의 표시 금액이다. 실제 수납 금액은 항상 0원이다.
- 구독 변경 및 이벤트 저장은 동일 트랜잭션에서 수행한다.
- 날짜와 시각은 RFC 3339 UTC 문자열로 저장한다.
- 자동 갱신일, 실제 결제 상태, 환불 및 결제수단은 이번 모델에 존재하지 않는다.

## 6. REST API

기본 경로 `/v1`, JSON, 기존 `Authorization: Bearer <token>` 인증을 사용한다. 아래 구독 API는 부모 세션만 허용한다. 가상 변경 API는 기존 폐쇄 테스트 환경(`ICARE_DEMO_ENABLED=true` 및 테스트 접속 코드 설정)에서만 활성화한다.

| Method | Endpoint | 설명 |
|---|---|---|
| GET | `/v1/billing/plans` | 상품 카탈로그 조회 |
| GET | `/v1/me/subscription` | 로그인 계정의 구독 조회 |
| POST | `/v1/billing/demo-checkout` | BLUE 또는 GOLD 가상 구독 변경 |
| POST | `/v1/billing/cancel` | BASIC 즉시 전환 |
| GET | `/v1/me` | 기존 응답에 부모의 `subscription` 추가 |

### 6.1 상품 카탈로그

`GET /v1/billing/plans` → `200 OK`

```json
{
  "billingMode": "simulated",
  "currency": "KRW",
  "plans": [
    {
      "planId": "basic",
      "displayName": "BASIC",
      "monthlyPriceKrw": 0,
      "badge": null,
      "benefits": []
    },
    {
      "planId": "blue",
      "displayName": "BLUE",
      "monthlyPriceKrw": 9900,
      "badge": "blue",
      "benefits": ["subscription_badge", "detailed_interests", "weekly_report", "enhanced_recommendations"]
    },
    {
      "planId": "gold",
      "displayName": "GOLD",
      "monthlyPriceKrw": 19900,
      "badge": "gold",
      "benefits": ["subscription_badge", "detailed_interests", "weekly_report", "enhanced_recommendations", "monthly_report", "multi_child_analysis"]
    }
  ],
  "availableBenefits": ["subscription_badge", "detailed_interests", "weekly_report", "enhanced_recommendations", "monthly_report", "multi_child_analysis"]
}
```

`benefits`는 기본 혜택에 추가되는 상품상의 혜택 코드다. `availableBenefits`에 없는 항목은 제공 예정이다. 기본 사용 관리, 기본 분석 및 커뮤니티는 모든 등급에서 제공한다.

### 6.2 현재 구독

`GET /v1/me/subscription` → `200 OK`

```json
{
  "planId": "blue",
  "status": "active",
  "billingMode": "simulated",
  "monthlyPriceKrw": 9900,
  "badge": "blue",
  "entitlements": {
    "subscriptionBadge": true,
    "detailedInterests": true,
    "weeklyReport": true,
    "enhancedRecommendations": true,
    "monthlyReport": false,
    "multiChildAnalysis": false
  },
  "availableBenefits": ["subscription_badge", "detailed_interests", "weekly_report", "enhanced_recommendations", "monthly_report", "multi_child_analysis"],
  "updatedAt": "2026-11-28T20:30:00Z"
}
```

`entitlements`는 상품상의 이용 자격이다. 현재 기능 제공 여부는 `availableBenefits`로 구분한다. `updatedAt`은 기본 무료 계정에 구독 기록이 없으면 `null`이다. 실제 기능 사용 가능 여부는 해당 이용 자격과 기능 구현 여부를 모두 만족할 때 결정된다.

### 6.3 가상 구독 변경

`POST /v1/billing/demo-checkout`

헤더: `Idempotency-Key: <요청별 고유 키>`

```json
{
  "planId": "blue"
}
```

응답 `200 OK`는 §6.2와 동일한 현재 구독 객체다. 계정 ID·가격·결제 성공 여부·혜택은 클라이언트 입력으로 받지 않는다. 서버가 세션과 상품 정의로 결정한다. 현재와 동일한 상품으로의 요청은 추가 거래 없이 현재 상태를 반환한다.

네트워크 장애 후 동일 요청을 재시도할 때 동일 키를 유지한다. 동일 계정 및 키로 이미 처리된 동일 상품 요청은 새로운 변경을 일으키지 않고 현재 구독을 반환한다. 같은 키로 다른 상품을 요청하면 `409 Conflict`를 반환한다. 지연된 재시도가 이후 구독 변경을 되돌리지 않는다.

### 6.4 해지 및 BASIC 전환

`POST /v1/billing/cancel`

헤더: `Idempotency-Key: <요청별 고유 키>`

```json
{}
```

응답은 §6.2의 BASIC 구독 객체다. 가상 환경에서 즉시 BASIC으로 전환하며 실제 환불·위약금·자동 갱신은 발생하지 않는다. 재시도 규칙은 §6.3과 같다.

### 6.5 계정 조회 연동

`GET /v1/me`의 기존 필드와 의미는 유지하고, 부모 응답에 §6.2의 `subscription` 객체를 추가한다. 자녀 응답에는 구독 정보를 추가하지 않는다.

### 6.6 오류 응답

기존 Go API 오류 응답 형식을 유지한다.

| HTTP 상태 | 의미 |
|---|---|
| 400 | 잘못된 상품·요청 본문·요청 키 |
| 401 | 세션 없음 또는 만료 |
| 403 | 자녀 계정 또는 가상 변경 비활성 환경 |
| 409 | 동일 요청 키의 다른 상품 변경 |
| 500 | 저장 또는 서버 내부 오류 |

### 6.7 주간·월간 및 다자녀 분석 API

부모 Bearer 세션을 사용한다. 파라미터 `source`는 `live` 또는 `synthetic`, `period`는 `weekly` 또는 `monthly`, `end`는 `YYYY-MM-DD` 형식의 마지막 날짜다. 세 값은 모두 필수다. 날짜 범위는 `end`를 포함해 주간 7일, 월간 30일이다.

| Method | Endpoint | 이용 자격 및 응답 |
|---|---|---|
| GET | `/v1/children/{childID}/reports/extended?source=live&period=weekly&end=2026-11-29` | 주간은 BLUE·GOLD, 월간은 GOLD. 가족 관계 및 해당 자녀의 사용량 수집 동의가 필요하다. |
| GET | `/v1/reports/multi-child?source=live&period=monthly&end=2026-11-29` | GOLD. 같은 가족에서 사용량 수집에 동의한 자녀만 포함한다. |

단일 자녀 응답은 `source`, `kind`, `period`(`from`, `to`), `coverage`(`observedDays`, `expectedDays`, `quality`), `observedDurationMs`, `topics`, `comparison`, `recommendations`, `limits`를 반환한다. `topics` 항목에는 `keyword`, `category`, `durationMs`, `days`, `evidenceIds`가 들어간다. `recommendations`는 근거가 연결된 규칙 기반 대화 제안이다. `quality`는 `complete`, `partial`, `unavailable` 중 하나다. 현재와 직전 기간의 모든 날짜가 완전 관측되고 시간대가 같을 때만 `comparison`에 이전 기간, 총 이용 시간 증감 및 `topicChanges` 주제별 증감이 들어간다. 그 외에는 `null`이다.

`days`는 날짜별 관측 상태와 이용량을, `categories`는 관측된 분야별 이용량을 제공한다. 월간 `weeklyBuckets`는 실제 시작·종료 날짜를 포함한 최대 7일 구간이며, 주제별 `daily`, `apps`, `sessionCount`와 `score`는 상세 관측 및 기간 내 상대 점수다. 세션 수를 알 수 없으면 `null`이다. 비교할 이전 이용량이 0이면 `changePercent`는 `null`이다. 종료일이 관측 시간대의 오늘인 경우 비교는 어제까지의 완료된 날짜를 기준으로 하며 `currentFrom`과 `currentTo`를 확인한다. 추천은 `recommendationMode: rule_based`와 `conversation`, `activity`, `explore` 유형 및 관측 근거를 포함한다.

다자녀 응답은 같은 `source`, `kind`, `period`와 자녀별 `childId`, `coverage`, `observedDurationMs`, `topics`를 담은 `children`, 두 명 이상의 자녀에게서 관측된 분류를 담은 `sharedCategories`, `limits`를 반환한다. 동의하지 않거나 동의를 철회한 자녀는 결과에서 제외한다. 서로 다른 가족의 데이터는 반환하지 않는다.

`familyActivities`는 두 명 이상의 자녀에게 관측이 있을 때만 제공한다. 공통 분야가 있으면 자녀별 근거를 포함하며, 없으면 특정 관심사를 단정하지 않는 일반 가족 활동을 제안한다.

기록이 없는 날짜를 사용 시간이 0인 날짜로 취급하지 않는다. 부분 관측은 실제 전체 이용량이나 확정된 변화가 아니다. 앱 사용 통계로 앱 내부 콘텐츠나 감정을 알 수 없다. 잘못된 기간·날짜·출처는 `422 INVALID_RANGE`, 자격이나 가족 관계가 없으면 `403 FORBIDDEN`, 단일 자녀의 수집 동의가 없으면 `403 CONSENT_REQUIRED`를 반환한다.

## 7. 계정 상태 및 구독 혜택 반영

Flutter는 현재 `CommunityConnection`의 인증 요청 경로를 사용한다. `ParentAccount`와 `BillingPage`는 동일한 구독 상태를 읽는다. 로그인, 세션 복원, 계정 변경 및 구독 화면 진입 시 서버 상태를 조회한다. 구독 변경 성공 이후 서버 응답으로 화면 상태를 갱신한다. 로그아웃 또는 세션 무효화 시 이전 계정의 구독 상태를 제거한다.

구독 상태를 앱 전역의 고정된 로컬 변수 또는 기기별 결제 여부로 저장하지 않는다. 구독 조회 실패 시 이전 계정의 구독을 표시하지 않으며, 조회 실패와 BASIC을 구분한다.

커뮤니티에서 현재 부모의 회원 배지는 해당 계정의 구독 등급으로 결정한다. 다른 작성자의 배지는 서버가 게시글 작성자 계정의 구독 등급을 제공하는 경우에만 표시한다. 기존 시연 게시글에 임의 유료 배지를 부여하지 않는다.

유료 리포트 및 추천 기능이 실제 구현되면 서버가 이용 자격을 검증한다. UI에서 버튼을 숨기는 방식만으로 이용 자격을 제어하지 않는다.

## 8. 관리자 및 사업 지표

추가 구현 범위는 관리자 웹의 BASIC·BLUE·GOLD 계정별 분포 및 가상 월 구독 매출 환산치다.

`GET /v1/admin/billing/overview`는 기존 관리자 인증으로 보호하며, 정상 상태의 부모 계정을 상품별로 집계한다. 구독 행이 없는 계정은 BASIC으로 분류한다. 자녀 계정은 집계 대상이 아니다.

가상 월 구독 매출 환산치 = BLUE 계정 수 × 9,900원 + GOLD 계정 수 × 19,900원.

이 지표는 실제 수납 매출이나 검증된 고객 수요가 아니다. 관리자 화면에는 `가상 구독 월 환산액`으로 표시하고 실수납액 0원과 구분한다. 구독 변경 이력의 금액을 누적하여 월 매출로 표시하지 않는다.

교육기관 광고 및 제휴는 후속 기능이다. 자녀의 상세 활동 데이터를 광고 타깃팅에 사용하지 않으며 유료 광고와 AI 추천·평점을 구분한다.

## 9. 구현 범위와 파일 구성

| 우선순위 | 기능 |
|---|---|
| P0-BM | 상품 카탈로그, 계정별 구독 조회·저장, 가상 변경·해지, 내 정보·PASS 화면, 계정 등급 배지, 재시도·계정 격리 검증 |
| P1-BM | 커뮤니티 작성자 배지 연동, 관리자 구독 분포 및 가상 월 환산액 |
| P2-BM | 실제 결제, 자동 갱신, 광고 판매 및 제휴 |

```text
server/internal/api/
  billing.go                      # 상품 정의 및 구독 API
  billing_test.go                 # 인증·변경·재시도·계정 격리
  schema.sql                      # subscriptions, billing_events
  server.go                       # 구독 API 라우트
  auth.go                         # /v1/me 구독 응답
app/lib/features/
  billing/
    billing_data.dart             # 상품·구독 DTO 및 상태
    billing_page.dart             # 상품 비교 및 변경 화면
  parent_home/
    community_connection.dart     # 기존 인증 HTTP 경로 및 내 정보 진입
app/test/
  billing_test.dart               # 구독 UI 및 응답 상태 검증
```

기존 Dart 게이트웨이의 `/v1/*` 전달 경로를 재사용한다. 관리자 집계는 P1-BM에 해당하며 별도의 관리자 서버 인증을 사용한다.

## 10. 검증 기준

| ID | 검증 항목 | 완료 조건 |
|---|---|---|
| BM01 | 기본 등급 | 기존 부모 계정에 구독 행이 없어도 BASIC 조회 |
| BM02 | 상품 조회 | 가격 및 혜택이 서버 카탈로그와 일치 |
| BM03 | 가상 변경 | BASIC → BLUE → GOLD 전환 후 DB 및 응답 일치 |
| BM04 | 해지 | GOLD → BASIC 전환 및 배지 제거 |
| BM05 | 영속성 | 동일 계정의 앱 재시작·서버 재시작 후 등급 유지 |
| BM06 | 계정 격리 | 다른 부모 계정에는 변경이 반영되지 않음 |
| BM07 | 접근 제어 | 자녀·미인증·만료 세션의 구독 API 접근 거부 |
| BM08 | 중복·지연 요청 | 동일 요청 키의 재시도가 새 구독을 되돌리지 않음 |
| BM09 | 오류 처리 | 실패한 변경에서 기존 등급을 유지하고 재조회 가능 |
| BM10 | 화면 연동 | 구독 변경 후 내 정보 및 PASS 현재 등급 갱신 |
| BM11 | 혜택 구분 | 미구현 혜택은 제공 예정 표시, 기존 기본 기능 유지 |
| BM12 | 가상 결제 | 실제 결제수단·과금 없음, 가상 결제 표시, 비활성 환경에서 변경 거부 |

Go API 테스트와 Flutter 위젯 테스트를 통과하고, 동일 테스트 부모 계정에서 상품 조회·전환·재접속·해지의 실제 HTTP 흐름이 동작해야 한다. 관리자 집계와 커뮤니티 작성자 배지는 P0-BM 완료 이후 별도로 검증한다.

## 11. 개발 일정

개발 기준 시각 05:05, 코드 동결 09:30, 발표 준비 전환 10:00, 제출 목표 11:45.

| 시각 | 백엔드 | Flutter |
|---|---|---|
| 05:05~05:10 | API 계약 및 상품 정의 | DTO 및 화면 계약 |
| 05:10~05:35 | 구독 스키마·조회·가상 변경 | PASS 상품 비교 화면 |
| 05:35~05:50 | 계정 응답·멱등성·테스트 | 내 정보·구독 상태·배지 연동 |
| 05:50~06:05 | 실제 API 연동 검증 | 변경·재접속·오류 UI 검증 |
| 06:05~06:20 | 문서 및 통합 | 수정 및 통합 |

예상 공수는 90~120인분이며 두 구현 작업의 병렬 수행을 가정한다. 이 일정은 Android 자동 수집과 핵심 AI 분석의 완료 시간을 확보하는 범위에서 적용한다. P0-BM을 먼저 완료하고 관리자 매출 집계 및 게시글 작성자 배지는 잔여 시간에만 반영한다. 08:30 신규 기능 추가 중단, 09:30 코드 동결을 유지한다.

## 12. 발표 시연

부모 계정의 BASIC 이용권에서 I-CARE PASS를 열고, BLUE를 선택해 가상 구독을 변경한다. 내 정보의 BLUE 등급과 배지를 확인한 뒤 동일 계정으로 다시 접속해 서버에 저장된 상태를 확인한다. GOLD 상품의 확장 혜택과 BASIC 전환을 보여준다.

실제 결제가 아닌 가상 구독 처리임을 명시한다. 구독료, 사업 확장 및 제공 예정 혜택을 실제 구현된 기능과 구분한다. 관리자 통계가 구현된 경우 등급 분포와 가상 월 환산액을 추가로 시연한다.

## 관련 문서

- [제품 기획서](02_Product_Requirements.md)
- [기술 아키텍처 및 개발 계획](03_Engineering_and_Execution.md)
- [프런트엔드와 API 작업 분담](04_Frontend_API_Integration.md)
- [작업 브랜치와 서브모듈 통합 안내](05_Integration_Guide.md)
