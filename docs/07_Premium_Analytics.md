# I-CARE | 유료 분석 혜택 구현 명세

2026-11-29 · 영원톤 1팀  
기준: 애플리케이션 main `861b4873251932f6ed861d42218f5d2baea4ae87` · [사업 모델 및 구독·계정 연동 명세](06_Business_Model_and_Billing.md)

> 이 문서는 위 기준 시점에 작성된 상세 목표 명세다. 이후 주간·월간 관측 집계, 완전 관측 기간의 총량·주제별 비교, 관측 근거가 있는 규칙 기반 대화 제안과 다자녀 공통 분류가 구현됐다. 현재 API와 Android 화면의 실제 계약은 [사업 모델 명세 §6.7](06_Business_Model_and_Billing.md#67-주간월간-및-다자녀-분석-api)과 [프런트 연동 명세](04_Frontend_API_Integration.md)를 따른다. 이 문서의 날짜별 상세 통계, 활동·확장 소재 추천, 가족 공통 활동 제안, AI 추천 캐시 및 그 밖의 세부 계약은 구현 완료를 뜻하지 않는다. AI 연동은 별도 담당자가 진행한다.

## 1. 제품 범위

I-CARE PASS의 유료 혜택은 자동 수집된 자녀의 앱 이용 기록을 더 상세하게 이해하고, 부모가 자녀와 대화하거나 함께 활동할 수 있게 하는 분석 기능이다. 구독 상품의 선택 및 가상 결제에 이어 실제 분석 결과를 제공함으로써 BASIC, BLUE, GOLD의 가치 차이를 형성한다.

기존 부모 계정, 가족 관계, 수집 동의, Go 백엔드, SQLite, Flutter 앱을 재사용한다. 자녀의 추가 입력이나 공유, 별도 서버, 신규 수집 권한, 실제 결제는 필요하지 않다. 기본 이용 기록과 관심사 TOP 5, 기본 대화 추천, 자녀 연결 및 사용 목표는 무료로 유지한다.

| 혜택 코드 | BASIC | BLUE | GOLD | 구현 결과 |
|---|---|---|---|---|
| `subscription_badge` | - | 제공 | 제공 | 기존 구현 유지 |
| `detailed_interests` | - | 제공 | 제공 | 관심사별 이용 근거와 날짜별 통계 |
| `weekly_report` | - | 제공 | 제공 | 최근 7일과 직전 7일의 이용 패턴 비교 |
| `enhanced_recommendations` | - | 제공 | 제공 | 관심사별 대화 질문·함께할 활동·확장 소재 |
| `monthly_report` | - | - | 제공 | 최근 30일 집계와 직전 30일 비교 |
| `multi_child_analysis` | - | - | 제공 | 가족 내 자녀별 분석 및 공통 활동 제안 |

BLUE 월 9,900원, GOLD 월 19,900원이라는 기존 가격 가설과 가상 구독 변경·해지 정책을 유지한다. 기본 기능을 유료로 이동하지 않는다. 배지는 구독 등급이며 신원이나 학부모 자격 인증이 아니다.

## 2. 시스템 구조 및 구현 기준

```mermaid
flowchart TD
    A[부모 Flutter 앱: 홈 / 분석 / PASS] --> B[Dart Gateway]
    B --> C[Go API: 부모 인증 및 가족·동의 검사]
    C --> D[구독 이용 자격 검사]
    D --> E[Premium Analytics]
    E --> F[(기존 SQLite: usage_daily / families / subscriptions)]
    E --> G[공개 주제 기반 AI 추천 캐시]
```

현재 `billing.go`는 6개 유료 혜택을 정의하고 있으며 구현된 기본 범위를 `availableBillingBenefits`에 등록한다. `entitlements`는 이용 자격을 나타내며, 각 혜택의 실제 범위는 사업 모델 명세를 따른다.

현재 `GET /v1/children/{childID}/usage`는 날짜 범위로 일별 기록을 조회한다. `POST /v1/children/{childID}/reports`의 기간은 최대 7일이며 `reports`의 기본키는 `(child_id, source)`이다. 기간별 유료 분석은 이 최신 리포트 저장 및 갱신 흐름과 분리한다. 기존 `reports` 및 `report_jobs`를 덮어쓰지 않는다. 초기 구현은 요청 시 집계하여 반환하며 별도 리포트 테이블이나 백그라운드 작업을 추가하지 않는다.

### 2.1 공통 분석 모델

분석의 원천은 `usage_daily`의 앱별·날짜별 누적 스냅샷이다. 동일 날짜와 앱의 갱신은 기존 업로드·저장 규칙을 따른다. 전송 배치 수 또는 스냅샷 수를 사용량으로 합산하지 않는다.

| 데이터 | 의미 |
|---|---|
| `localDate` | 단말의 현지 관측 날짜 |
| `durationMs` | 관측된 앱 이용시간 |
| `sessionCount` | 관측된 이용 세션 수, 알 수 없으면 `null` |
| `nightDurationMs` | 관측된 야간 이용시간, 알 수 없으면 `null` |
| `timeBands` | 시간대별 이용량, 관측값이 있을 때만 사용 |
| `quality`, `fullDay`, `timeZone` | 관측의 품질·기간·시간대 |
| `appKey`, `category` | 공개 앱 식별 이름 및 분류 |
| `id` | 분석 결과의 원천 행 근거 |

서버의 `publicTopic()`으로 대표 주제를 정규화한다. 알 수 없는 앱은 기타로 집계하고 앱 내부 콘텐츠의 세부 주제, 실제 기분, 친구 관계, 학습 성취도를 앱 이용량만으로 확정하지 않는다. 관심 점수는 기존 규칙 기반 상대 점수이며 확률이 아니다.

### 2.2 관측 범위와 비교

기간의 시작일과 종료일은 모두 포함한다. 주간은 최근 7일, 월간은 최근 30일의 이동 구간으로 통일한다. 달력상 주·월이 아닌 이동 구간임을 화면에 표시한다. 기간의 종료일은 단말 현지 날짜 기준으로 결정하며 오늘은 아직 끝나지 않은 날짜일 수 있다.

- 기록이 없는 날짜는 미관측이다. 관측된 0분과 구분한다.
- 총합은 관측 합계다. 전체 기간의 실제 사용량으로 표현하지 않는다.
- 일평균의 분모는 이용시간이 확인된 관측 날짜 수다. 관측일이 0이면 `null`이다.
- 기간 비교는 동일 길이의 직전 기간을 사용한다. 오늘이 진행 중이면 비교에서 제외하거나 동일 현지 시각까지의 비교 자료를 사용한다. 현재 구현에서는 완료된 날짜 기준 비교를 선택한다.
- 완료 날짜 기준의 비교 구간은 기준 종료일이 오늘이면 어제까지의 N일과 직전 N일이다. 화면에는 요약 구간과 비교 구간의 날짜를 각각 표시한다.
- 비교 구간은 날짜별 관측 유무, 시간대, 관측 품질 및 관측 범위가 확인되어야 한다. 부분 관측끼리 비교 가능한 범위가 확인되면 `partial`로 표시한다. 단순히 양쪽에 행이 존재한다는 이유로 관측 범위가 같다고 간주하지 않는다. 비교 가능한 범위를 확인할 수 없으면 변화량과 변화율은 `null`이다.
- 비교 기준의 합계가 0이고 현재 합계가 양수인 경우에는 변화율을 `null`로 두고 신규 관측을 표시한다. 0으로 나누거나 무한대를 표시하지 않는다.
- 기존 일별 관측 행에서 확인할 수 없는 누락 구간은 복구하거나 추정하지 않는다. 서로 다른 시간대의 기간 비교가 명확하지 않으면 비교를 보류한다.

관측이 부족해도 확인된 이용시간과 이용일은 표시한다. 기록 부족은 정상적인 분석 상태다. 추가로 30일 또는 60일의 실제 사용 이력이 쌓여야 검증할 수 있는 결과는 초기 설치 직후 제공할 수 없다.

## 3. 유료 분석 기능

### 3.1 상세 관심사 분석 (BLUE·GOLD)

홈의 기존 관심사 카드에서 상세 분석 화면으로 이동한다. 기본 관심사 목록과 대화 질문은 BASIC에서도 유지된다.

상세 화면은 관심사 이름, 관측 기간, 총 이용시간, 이용일 수, 세션 수, 날짜별 관측 이용시간, 관측 근거를 제공한다. 관련 앱 이름은 공개 앱 분류로 식별된 경우에만 표시한다. 기존 `buildReportForDay()`의 주제별 집계와 동일한 점수 계산 규칙을 공통 함수로 재사용한다. 상대 점수를 시각화할 때는 기간 내부 순위라는 의미를 유지한다.

| 화면 항목 | 표시 규칙 |
|---|---|
| 총 이용시간 | 관측 합계, 시간·분 단위 |
| 이용일 | 해당 주제의 양수 이용시간이 관측된 날짜 수 |
| 세션 | 누락된 세션 행이 있으면 전체 합계 미확정, `null` |
| 날짜별 기록 | 관측 합계 및 기록 없음 구분 |
| 관련 앱 | 허용된 공개 앱 이름과 관측 이용량 |
| 근거 | 기간, 관측일, 관측 품질, 원천 행 ID |

관심사에 해당하는 행이 없는 날은 해당 주제의 이용이 관측되지 않은 날로 표시한다. 해당 날짜 전체가 미관측이면 `기록 없음`으로 표시한다. 실제로 해당 주제를 사용하지 않았다는 단정은 하지 않는다.

### 3.2 주간 리포트 (BLUE·GOLD)

분석 탭의 기존 최근 7일 이용 기록, 일평균, 가장 오래 이용한 날, 달력 기능은 무료로 유지한다. 유료 주간 리포트는 직전 주와의 비교와 관심사별 변화, 카테고리별 분포, 관측 범위 설명을 제공한다.

- 최근 7일의 관측 합계, 관측일, 일평균, 주제별 순위 및 날짜별 추이를 제공한다.
- 비교 가능한 경우에만 직전 7일과의 차이 및 변화율을 제공한다.
- 양 기간의 상대 점수를 직접 차감하여 관심도 변화로 해석하지 않는다. 같은 주제의 관측 이용시간, 이용일 및 비교 조건을 사용한다.
- 비교 불가 상태에서는 현재 기록과 부족한 관측 조건을 표시한다.

### 3.3 상세 월간 리포트 (GOLD)

주간 리포트와 동일한 기간 집계 모듈을 30일 범위로 실행한다. 날짜별 이용량, 7일 단위 구간별 카테고리 합계, 주제 순위, 비교 가능한 직전 30일 대비 변화를 표시한다. 마지막 7일 미만 구간은 실제 기간을 명시한다. 월간 기록이 부족한 계정은 관측된 날짜만 표시한다.

최근 30일 리포트와 직전 30일 비교는 서로 다른 분석 결과가 아니라 하나의 공통 기간 분석 API의 결과다. 데이터 수집 및 보관 정책을 변경하지 않는다. 저장된 이력이 없으면 빈 상태를 제공한다.

### 3.4 심화 대화 및 활동 추천 (BLUE·GOLD)

현재 `CodexAnalyzer`는 공개 주제별 질문을 생성한 후 메모리에 캐싱하고, 서버가 자녀의 대표 관심사와 연결한다. 이 구조를 질문·활동·관심 확장 소재로 확장한다. 생성형 AI 입력에는 공개 주제 목록과 출력 스키마만 전달하며 자녀별 원천 기록, 가족 식별자, 개인 식별 정보는 전달하지 않는다.

| 항목 | 역할 |
|---|---|
| `conversation` | 부모가 바로 사용할 수 있는 열린 질문 |
| `activity` | 부모와 자녀가 함께할 수 있는 구체적 활동 |
| `explore` | 관련 관심 분야를 탐색할 수 있는 소재 |

서버는 관측된 관심사와 일치하는 추천만 선택하고 근거 ID를 부착한다. 특정 게임에서 실제로 수행한 행동이나 실제 감정을 전제로 하지 않는다. 예를 들어 Minecraft 사용이 관측된 경우 블록으로 상상 속 집을 만드는 활동을 제안할 수 있지만, 실제 게임에서 아이가 집을 지었다고 표현하지 않는다.

기존 기본 대화 질문 캐시의 동작을 유지한다. 심화 추천은 별도 캐시 버전으로 관리하며 초기 생성 실패 시 공개 주제별 검증된 기본 추천으로 대체한다. `recommendationMode`는 `ai_cached` 또는 `rule_based`로 구분한다. Codex 연동은 기존 로컬·시연 모드에서만 실행된다. 운영 모드에서는 규칙 기반 추천을 제공하며 AI 제공 여부를 명확히 표시한다. 신규 외부 AI 공급자 연동은 포함하지 않는다.

### 3.5 다자녀 심층 분석 (GOLD)

가족 내 모든 자녀의 분석 결과를 계정 기준으로 조회한다. 기존 다자녀 연결·선택 기능은 BASIC과 BLUE에도 유지한다.

자녀별 관측 기간과 관측일, 이용시간, 대표 관심사, 추천 활동을 요약한다. 둘 이상의 동의한 자녀에게 공통 관심 주제가 있으면 해당 주제 기반의 가족 활동을 제안한다. 공통 주제가 없으면 자녀별 활동을 번갈아 선택할 수 있도록 일반적인 가족 활동을 제공한다. 자녀 간 이용시간이나 관심 점수로 우열을 판단하지 않는다.

수집 동의가 없는 자녀는 통계와 추천을 반환하지 않는다. 기록이 없는 자녀는 빈 상태로 표시한다. 한 자녀만 연결된 경우 해당 자녀의 요약과 추가 자녀 연결 안내를 제공한다. 두 자녀의 관측 범위가 달라도 이를 합쳐 동일한 완전 관측 기간인 것처럼 표시하지 않는다.

## 4. REST API

기존 `/v1` 경로, Bearer 세션, JSON 및 Dart 프록시를 유지한다. 아래 경로는 신규 구현 계약이다. 모든 조회는 서버에서 부모 역할, 활성 계정, 가족 관계, 수집 동의, 구독 이용 자격을 검증한다. 가격·등급·혜택은 클라이언트 입력으로 받지 않는다.

| Method | Endpoint | 필요 혜택 |
|---|---|---|
| GET | `/v1/children/{childID}/premium/interests?end=YYYY-MM-DD` | `detailed_interests` |
| GET | `/v1/children/{childID}/premium/report?period=week&end=YYYY-MM-DD` | `weekly_report` |
| GET | `/v1/children/{childID}/premium/report?period=month&end=YYYY-MM-DD` | `monthly_report` |
| GET | `/v1/children/{childID}/premium/recommendations?end=YYYY-MM-DD` | `enhanced_recommendations` |
| GET | `/v1/me/premium/family-report?end=YYYY-MM-DD` | `multi_child_analysis` |

`source`는 기존의 `live`를 기본값으로 사용한다. `synthetic`은 폐쇄 시연 환경에서만 명시적으로 허용하며 실제 기록과 섞지 않는다. `end`는 단말 현지 기준일이며 필수 날짜 파라미터다. 가족 분석은 같은 요청 날짜를 사용하되 자녀별 관측 시간대와 범위를 표시한다. 주·월 리포트의 조회 범위는 서버가 고정된 7일·30일로 결정하며 임의의 기간 확대 요청을 받지 않는다.

### 4.1 상세 관심사 응답

예시의 수치와 내용은 합성 자료다. `observedDays`는 날짜 집합의 크기이며 `activeDays`는 주제의 양수 이용시간 관측일 수다. 세션 수가 불완전하면 `null`을 반환한다.

```json
{
  "status": "ready",
  "source": "synthetic",
  "period": {"from": "2026-11-23", "to": "2026-11-29"},
  "coverage": {"observedDays": 3, "expectedDays": 7, "quality": "partial"},
  "interests": [
    {
      "keyword": "마인크래프트",
      "category": "game",
      "score": 100,
      "durationMs": 10800000,
      "activeDays": 3,
      "sessionCount": null,
      "days": [
        {"date": "2026-11-23", "durationMs": 3600000, "state": "observed"},
        {"date": "2026-11-24", "durationMs": null, "state": "unobserved"},
        {"date": "2026-11-25", "durationMs": 5400000, "state": "observed"},
        {"date": "2026-11-26", "durationMs": null, "state": "unobserved"},
        {"date": "2026-11-27", "durationMs": 1800000, "state": "observed"},
        {"date": "2026-11-28", "durationMs": null, "state": "unobserved"},
        {"date": "2026-11-29", "durationMs": null, "state": "unobserved"}
      ],
      "apps": [{"name": "Minecraft", "durationMs": 10800000}],
      "evidenceIds": ["sample-23", "sample-25", "sample-27"]
    }
  ]
}
```

### 4.2 기간별 리포트 응답

`status`는 `ready`, `insufficient`, `empty` 중 하나다. `insufficient`는 관측 기록은 있지만 기간 비교가 성립하지 않는 경우다. `empty`에서도 요청 기간 및 관측 범위를 반환하고 집계와 변화값은 `null` 또는 빈 배열로 구분한다. `days`는 요청 기간의 모든 날짜를 오름차순으로 제공한다. 아래는 비교 기준이 부족한 주간 리포트 예시다.

```json
{
  "status": "insufficient",
  "source": "synthetic",
  "periodKind": "week",
  "period": {"from": "2026-11-23", "to": "2026-11-29"},
  "coverage": {"observedDays": 3, "expectedDays": 7, "quality": "partial"},
  "summary": {"totalDurationMs": 10800000, "averageObservedDayMs": 3600000},
  "days": [
    {"date": "2026-11-23", "durationMs": 3600000, "state": "observed"},
    {"date": "2026-11-24", "durationMs": null, "state": "unobserved"},
    {"date": "2026-11-25", "durationMs": 5400000, "state": "observed"},
    {"date": "2026-11-26", "durationMs": null, "state": "unobserved"},
    {"date": "2026-11-27", "durationMs": 1800000, "state": "observed"},
    {"date": "2026-11-28", "durationMs": null, "state": "unobserved"},
    {"date": "2026-11-29", "durationMs": null, "state": "unobserved"}
  ],
  "categories": [{"category": "game", "durationMs": 10800000}],
  "topics": [{"keyword": "마인크래프트", "durationMs": 10800000, "activeDays": 3}],
  "comparison": {
    "status": "insufficient",
    "current": {"from": "2026-11-22", "to": "2026-11-28"},
    "previous": {"from": "2026-11-15", "to": "2026-11-21"},
    "deltaDurationMs": null,
    "changePercent": null,
    "topics": [],
    "reason": "INSUFFICIENT_OBSERVATION"
  }
}
```

월간 응답은 `periodKind: "month"`와 30일 기간을 사용하고 `weeklyBuckets`를 추가한다. 각 구간은 `from`, `to`, `observedDays`, `durationMs`, `categories`를 제공한다. 비교 가능할 경우 `comparison.status`는 `ready`, `quality`는 `complete` 또는 `partial`이며 양 기간의 관측일과 비교 대상의 합계를 제공한다. 비교 범위가 요약 범위와 다를 경우 각 수치를 해당 날짜와 함께 표시한다.

### 4.3 심화 추천 응답

```json
{
  "status": "ready",
  "source": "synthetic",
  "recommendationMode": "rule_based",
  "topic": "마인크래프트",
  "items": [
    {"kind": "conversation", "text": "마인크래프트에서 가장 마음에 드는 것은 뭐야?", "evidenceIds": ["sample-23"]},
    {"kind": "activity", "text": "함께 상상 속 집을 종이에 그리고 블록으로 만들어 보세요.", "evidenceIds": ["sample-23"]},
    {"kind": "explore", "text": "건축과 공간 설계에 관한 그림책을 함께 살펴보세요.", "evidenceIds": ["sample-23"]}
  ]
}
```

위 예시는 규칙 기반 추천이며 실제 AI 응답이 아니다. 관측된 대표 주제가 없으면 `status: "empty"`, `items: []`를 반환한다.

### 4.4 가족 분석 응답

```json
{
  "status": "ready",
  "source": "synthetic",
  "period": {"from": "2026-11-23", "to": "2026-11-29"},
  "children": [
    {
      "childId": "sample-child-1",
      "displayName": "첫째",
      "status": "ready",
      "coverage": {"observedDays": 3, "expectedDays": 7, "quality": "partial"},
      "summary": {"totalDurationMs": 10800000, "primaryTopic": "마인크래프트"}
    },
    {
      "childId": "sample-child-2",
      "displayName": "둘째",
      "status": "consent_required"
    }
  ],
  "familyActivities": []
}
```

가족 분석은 요청 계정이 속한 가족만 대상으로 한다. 동의가 철회된 자녀의 분석 필드는 응답에서 제외한다. 일부 자녀의 기록이 부족해도 다른 자녀의 결과는 반환한다. 모든 자녀가 미관측 또는 미동의이면 가족 활동 추천을 반환하지 않는다.

### 4.5 접근 제어와 오류

| HTTP | 코드 | 처리 |
|---|---|---|
| 401 | 기존 인증 오류 코드 | 세션 재검증 또는 로그인 |
| 403 | `FORBIDDEN` | 부모 역할 또는 가족 관계 불일치 |
| 403 | `CONSENT_REQUIRED` | 수집 동의 없음 |
| 403 | `BENEFIT_REQUIRED` | 현재 상품에 해당 이용 자격 없음 |
| 422 | `INVALID_RANGE` | 날짜·기간·출처 입력 오류 |
| 503 | `BENEFIT_UNAVAILABLE` | 이용 자격은 있지만 구현 기능 비활성화 |
| 500 | `INTERNAL_ERROR` | 기존 오류 처리 및 재시도 |

`readSubscription()`과 기존 `parentOf()`, `consentOK()`를 재사용한다. 권한 판정과 조회는 같은 DB 읽기 트랜잭션에서 수행한다. 긴 AI 생성 작업을 트랜잭션 내에서 수행하지 않는다. 비동기 추천 생성 이후 응답 전에 현재 인증·구독·동의를 다시 확인하며, 동의 철회 및 계정 변경 이후 새 요청에 이전 결과를 반환하지 않는다.

유료 기능은 서버에서 차단한다. `availableBenefits`에 등록되지 않은 기능을 Flutter에서 임의로 활성화하지 않는다. 기존 무료 API는 계속 제공하므로 유료 기능의 권한 제어는 무료 원천 데이터 자체를 비밀로 만드는 보안 경계가 아니라 서버가 제공하는 추가 분석 서비스에 대한 이용 자격 제어다.

## 5. Flutter 화면 및 상태

하단 4개 탭은 유지한다. 기존 홈의 관심사 카드, 분석 탭의 기록 요약, 내 정보의 PASS 페이지에서 유료 분석에 접근한다. Android와 iOS는 동일한 Flutter 화면을 공유하며 부모 웹에도 동일한 API를 적용한다.

| 화면 | 진입 | BASIC | BLUE | GOLD |
|---|---|---|---|---|
| 상세 관심사 | 홈 관심사 카드 | 혜택 안내 | 상세 | 상세 |
| 주간 리포트 | 분석 탭 | 혜택 안내 | 리포트 | 리포트 |
| 심화 추천 | 홈 대화 한 장 | 기본 질문 유지 | 추천 | 추천 |
| 월간 리포트 | 분석 탭 | 혜택 안내 | 혜택 안내 | 리포트 |
| 가족 리포트 | 분석 탭 | 자녀 선택 유지 | 자녀 선택 유지 | 통합 요약 |

혜택 안내에서 기존 PASS 화면으로 이동한다. 구독 변경 후 돌아오면 `BillingData`의 갱신된 서버 응답을 사용하여 접근 가능 상태를 변경하고 해당 데이터를 조회한다. 구독 해지 이후 유료 화면의 이전 결과를 제거하며 무료 화면은 유지한다.

로그인 전, 구독 조회 중, 유료 혜택 미제공, 관측 기록 없음, 관측 부족, 동의 없음, 조회 실패, 정상 결과를 구분한다. 기존 오류 복구 UX를 재사용한다. 계정 ID·자녀 ID·구독 상태 변경 시 진행 중 요청의 결과를 폐기하고 화면 상태를 초기화한다. 관측 날짜·단위·데이터 출처를 모든 분석 카드에서 표시한다.

## 6. 구현 구성

```text
server/internal/api/
  premium.go                  # 인증·이용 자격·신규 API
  premium_analytics.go        # 공통 기간 집계와 상세 관심사
  premium_recommendations.go  # 공개 주제 추천 및 규칙 기반 대체
  premium_test.go             # 계약·권한·관측·구독 변경 검증
  billing.go                  # 검증된 혜택 활성화
  server.go                   # 신규 API 라우트
  reports.go                  # 기존 주제 집계 공통화
  model_codex.go              # 공개 주제 추천 캐시 확장
app/lib/features/
  premium/
    premium_data.dart         # 응답 모델·요청·상태
    interest_detail_page.dart # 상세 관심사
    period_report_page.dart   # 주간·월간 공통 화면
    recommendation_card.dart  # 심화 추천
    family_report_page.dart    # 자녀별 통합 화면
  billing/billing_data.dart   # 혜택 조회 및 이용 자격 상태 공유
  parent_home/family_insights.dart  # 기존 화면 진입점
app/test/
  premium_test.dart           # 화면·권한 변화·오류·관측 범위
```

파일명은 신규 구현의 책임 분리를 나타낸다. 기존 파일에 같은 책임의 기능이 존재하면 해당 구현을 재사용한다. Dart 관리자 서버, Android 네이티브 수집, DB 스키마의 변경은 초기 기능 구현에 필요하지 않다. 추천 캐시는 공개 주제별 결과만 보관한다. 개인정보를 포함하는 분석 결과는 별도의 장기 캐시를 생성하지 않는다.

## 7. 개발 순서와 완료 기준

| 순서 | 작업 | 예상 공수(인분) |
|---|---|---:|
| 1 | 공통 이용 자격 검증 및 API 계약 | 10~20 |
| 2 | 상세 관심사 집계 및 화면 | 20~30 |
| 3 | 주간·월간 공통 집계 및 화면 | 30~50 |
| 4 | 심화 추천 캐시 및 화면 | 20~40 |
| 5 | 가족 통합 분석 및 화면 | 20~40 |
| 6 | 권한·관측·통합 회귀 검증 | 30~60 |
| 합계 | 최소 구현 범위 | 130~240 |

공수는 기존 컴포넌트 재사용을 전제로 한 추정이며 실측값이 아니다. 백엔드와 Flutter 작업은 API 계약 확정 후 병렬로 진행한다. 제출 마감이 임박한 상태에서 전체 기능을 한꺼번에 활성화하지 않는다. 상세 관심사부터 구현과 검증을 완료하고 다음 기능으로 진행한다.

| ID | 검증 기준 |
|---|---|
| PA01 | BASIC의 기존 홈·분석·목표·가족 기능 유지 |
| PA02 | BASIC의 신규 유료 API 접근 거부, BLUE의 월간·가족 분석 접근 거부 |
| PA03 | BLUE·GOLD의 허용된 신규 API 성공, 미구현 혜택은 비활성 상태 유지 |
| PA04 | 다른 가족의 자녀 ID 및 자녀 역할 요청 거부 |
| PA05 | 수집 동의 철회 및 회원 정지 이후 신규 분석 조회 거부 |
| PA06 | 동일 날짜·앱 누적 스냅샷을 중복 합산하지 않음 |
| PA07 | 기록 없음, 관측 0분, 누락 세션 및 부분 관측 구분 |
| PA08 | 주간 7일·월간 30일의 기간 합계와 평균 일치 |
| PA09 | 비교 가능한 기간의 차이·변화율 정확성, 기준 0 및 관측 부족 처리 |
| PA10 | 부분 관측 범위·시간대 불일치 시 잘못된 증가·감소 표현 방지 |
| PA11 | AI 추천은 공개 주제만 입력하며 근거 ID가 실제 조회 행에 대응 |
| PA12 | AI 실패 시 규칙 기반 추천으로 대체하고 출처 표시 |
| PA13 | 가족 분석에서 미동의 자녀의 활동 데이터 미반환 |
| PA14 | 가상 구독 변경·해지 직후 화면 및 서버 권한 일치 |
| PA15 | 계정·자녀 변경, 늦은 응답, 네트워크 장애 시 이전 계정 데이터 미노출 |
| PA16 | 합성 데이터와 실사용 데이터의 분리 및 화면 출처 표시 |
| PA17 | 기존 Go·Dart·Flutter·Android·iOS 검증 유지 |

기능 활성화는 각 혜택의 서버 구현, 화면 연결, 권한·관측 검증이 모두 완료된 뒤 수행한다. `availableBillingBenefits`에 코드만 추가하거나 예시 화면만 표시하는 것은 완료가 아니다.

## 8. 발표 및 시연 범위

부모의 기본 분석 화면에서 관심사를 확인하고, 가상 BLUE 구독으로 변경한 후 상세 관심사와 주간 리포트를 확인한다. GOLD로 변경하면 월간 리포트와 가족 분석을 확인한다. BASIC으로 전환하면 유료 분석 접근은 제한되고 기본 기록 조회는 유지된다. 해당 기능이 모두 구현되었을 때의 시연 흐름이다.

실제 이용 기록은 해커톤 기간에 관측된 범위만 표시한다. 14일·60일 비교 및 다자녀 분석의 기능 검증에는 명시적인 합성 가족과 데이터 출처를 사용한다. 합성 시연을 실사용 고객 데이터, 실제 매출, 실제 장기 분석 결과로 표현하지 않는다. 실제 결제 금액은 0원이다.

## 9. 구현 기준 참조

- [기존 구독·계정 명세](06_Business_Model_and_Billing.md)
- [제품 기획서](02_Product_Requirements.md)
- [기술 아키텍처 및 API 명세](03_Engineering_and_Execution.md)
- [구독 상품 및 이용 자격](https://github.com/sj03090309/yeongwonthon-icare/blob/861b4873251932f6ed861d42218f5d2baea4ae87/server/internal/api/billing.go)
- [일별 이용 기록 조회](https://github.com/sj03090309/yeongwonthon-icare/blob/861b4873251932f6ed861d42218f5d2baea4ae87/server/internal/api/activity.go#L436)
- [기존 분석 및 기간 제한](https://github.com/sj03090309/yeongwonthon-icare/blob/861b4873251932f6ed861d42218f5d2baea4ae87/server/internal/api/reports.go)
- [Codex 공개 주제 추천 구조](https://github.com/sj03090309/yeongwonthon-icare/blob/861b4873251932f6ed861d42218f5d2baea4ae87/server/internal/api/model_codex.go)
- [부모 분석 화면](https://github.com/sj03090309/yeongwonthon-icare/blob/861b4873251932f6ed861d42218f5d2baea4ae87/app/lib/features/parent_home/family_insights.dart)
