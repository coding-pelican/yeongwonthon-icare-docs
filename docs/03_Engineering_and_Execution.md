# I-CARE | 기술 아키텍처 · 데이터 수집 · API · 개발 계획

영원톤 1팀 · v1.1 · 2026-11-28 23:04

## 1. 개발 규모 및 종료 시각

23:10~01:00과 07:00~09:30의 합계는 4시간 20분이다. 개발자 2명 기준 최대 8시간 40분 인시이며, 통합·검증에 2인시를 배정하면 구현 예산은 약 6시간 40분 인시다. 09:30 코드 동결, 10:00 발표 준비 전환, 11:45 제출 목표를 적용한다.

개발 스트림은 Android 수집·서버·AI, Flutter UI, 디자인·발표 자산으로 나뉜다. 공통 데이터 모델과 API 계약을 공유한다.

## 2. 기술 스택 및 시스템 구조

| 계층 | 기본안 | 비고 |
|---|---|---|
| 부모·자녀 앱 | Flutter/Dart, 같은 APK, 역할별 라우팅 | Android 우선, iOS 네이티브 기능은 미구현 |
| 관리자 | 동일 Flutter 코드베이스의 Web 엔트리포인트/라우트 | P1, 기본 UI와 API 모델 공유 |
| Android 브리지 | Kotlin 또는 기존 Java 코드, MethodChannel | UsageStats 등 안전한 OS 연동 |
| 상태 | ChangeNotifier + ListenableBuilder/InheritedNotifier | 외부 상태관리 의존성 최소화 |
| HTTP | package:http, JSON DTO | timeout, typed error, 인증 토큰 |
| 그래픽 | Material 3, flutter_svg(필요시) | SVG 아이콘, CustomPainter 감정 얼굴 |
| 인증 | 서버 발급 제한된 세션 + 1회용 가족 초대 | 해커톤 테스트 계정, 일반 공개 회원가입은 후속 |
| 백엔드 | Go `net/http` | 단일 프로세스 API, 요청 검증 및 admin route 권한 분리 |
| DB | SQLite, WAL, 단일 서버 인스턴스 | 배포 시 persistent volume; 팀의 기존 PostgreSQL 환경이 있으면 사용 |
| AI | 연동 보류, 규칙 기반 리포트 | Claude Code 토큰 기반 연동은 추후 검토; 지원 여부와 인증 방식 미확정 |
| 장소 | 한국관광공사 국문 TourAPI 또는 출처 있는 목록 | 외부 키 없으면 큐레이션 링크, 가짜 API 응답 금지 |
| 배포 | 공개 GitHub + Android APK, 필요시 HTTPS 호스팅 | 네트워크 실패 시 로컬 서버/명시된 데모 fixture |

Flutter SDK는 팀 환경에 설치된 stable을 사용하고 `flutter --version`, `flutter doctor -v`, `pubspec.lock`을 README에 남긴다. 특정 미래 버전이나 플러그인 버전은 임의 지정하지 않는다. Android 테스트 기준 minSdk는 29다. targetSdk는 프로젝트 생성값과 배포 요건을 적용한다. Android API 29+의 Activity lifecycle 이벤트 지원을 활용한다. Web에서는 네이티브 브리지를 호출하지 않는다.

```mermaid
flowchart LR
    C[Flutter 자녀 앱 Android] --> N[Native Usage Bridge]
    N --> C
    C -->|권한 확인 후 집계 전송| API[공통 HTTPS API]
    P[Flutter 부모 앱 Android] --> API
    W[Flutter Web 관리자 P1] --> API
    API --> DB[(단일 SQLite / PostgreSQL)]
    API --> R[규칙 기반 분석]
    API --> T[장소 정보 P1]
    API -->|가족 권한 범위 리포트| P
```

공통 API/DB를 이용하더라도 부모·자녀·관리자 접근 권한은 분리한다. 관리자 웹은 가족별 개인 활동을 조회하지 않는다. Flutter Web에서 관리자 API 토큰을 클라이언트에 내장하지 않는다.

## 3. 저장소 구조

앱 저장소의 `6c707fa` 기준으로 `app/`에는 Flutter 부모 홈 시안이, `demo/parent-home/`에는 시연 자료가 있다. 아래 트리는 Go 서버 구현과 자녀 단말 브리지·관리자 화면 등 후속 개발 경로를 함께 보여준다.

```text
icare/
  README.md
  .gitignore
  .env.example
  docs/                       # 기획·기술 문서, 사용자 흐름과 API 작업 분담
  app/
    lib/
      main.dart
      main_admin.dart         # P1 Web entry
      core/{theme,api,auth,models}/
      platform/{device_bridge,device_capabilities}/
      features/{onboarding,parent_home,usage,insights,community,settings,child,admin}/
    android/app/src/main/...  # 네이티브 사용 통계 브리지
    test/
  server/
    README.md                 # 서버 실행 방법과 현재 제한
    go.mod
    go.sum
    cmd/server/main.go        # 서버 실행 및 환경 설정
    internal/api/
      server.go               # 서버 구성과 라우팅
      auth.go                 # 데모 세션과 인증
      families.go             # 가족, 초대, 동의 및 권한
      activity.go             # 사용량 배치, 조회, 목표 및 삭제
      reports.go              # 규칙 기반 리포트 및 조회
      model.go                # 보류된 Gemini 연동과 응답 검증
      jobs.go                 # 자동 리포트 작업과 재시작 복구
      posts.go                # 읽기 전용 합성 게시글
      *_test.go               # API 및 분석 테스트
  demo/                       # synthetic fixture ONLY, 스크린샷/영상
```

`.env`, API 키, 토큰, 실사용 DB, 테스트 참가자 기록, signing key는 절대 공개 GitHub에 포함하지 않는다. 비공개 원본 녹취·스케치의 공개 공유 여부는 팀의 판단에 따른다. 배포용 docs는 내부 녹취 부록과 분리한다.

## 4. Android 데이터 인벤토리 및 경로

자동 수집 경로는 Android 사용 통계와 공개 앱 메타데이터를 중심으로 구성한다. 수집·분석 과정에 자녀의 콘텐츠 공유, 텍스트 입력, 기분 체크인 또는 동기화 조작이 없다.

| ID | 데이터 | 경로 | 범위 |
|---|---|---|---|
| D01 | 앱 식별자 | UsageEvents 패키지 식별자 | 기기에서만 원문 처리, 서버에는 해시 식별자 |
| D02 | 포그라운드 시간 | UsageStatsManager 일별 집계 | P0 |
| D03 | 이용 세션·실행 횟수 | UsageEvents lifecycle 기반 근사 | P0, 가능한 구간의 집계 |
| D04 | 이용 날짜·시간대 | 로컬 날짜 및 시간대별 집계 | P0 |
| D05 | 화면 활성 시간 | OS 사용 이벤트 | P1 |
| D06 | 앱 이름·카테고리 | PackageManager의 앱 라벨과 Android `ApplicationInfo.category` | OS에서 확인 가능한 값만 수집, 설명과 콘텐츠는 수집하지 않음 |
| D07 | YouTube 이용 | 앱별 사용 통계 | P0. 영상 제목과 재생 상태는 [별도 검증](#45-youtube-재생-정보-검증)을 진행 중 |
| D08 | 브라우저·검색 앱 이용 | 앱별 사용 통계 | P0; 검색어 원문 제외 |
| D09 | 방문 사이트 | 공식적으로 허용된 별도 데이터 제공 경로 필요 | 후속; URL 원문 추적 없음 |
| D10 | 게임 활동 | 앱 이름·사용시간·세션 | P0; 게임 내부 활동은 공식 제공 데이터가 있는 경우만 확장 |
| D11 | 메신저 | 일반 통계에서의 이용량 집계 | P0; 대화·알림 원문 및 상대방 식별자 제외 |
| D12 | 관심사·상황 | D01~D06의 특징량과 AI 분석 | P0, 파생 데이터 |
| D13 | 위치 | OS 위치 API | 후속, MVP에서는 부모의 지역 설정 |
| D14 | 화면 영상 | MediaProjection | 제외 |
| D15 | 입력 원문 | 입력기·접근성 기능 | 제외 |
| D16 | 단말 상태 | SDK 버전, 권한, 마지막 수집 시각 | P0 |
| D17 | 관리 정책 | 사용 목표와 OS 관리 능력 | P0 목표, P1 실제 제어 조건부 |

### 4.1 Android 플랫폼 접근

| API | 적용 |
|---|---|
| UsageStatsManager | `PACKAGE_USAGE_STATS` 및 사용정보 접근 허용 후 통계 조회 |
| UsageEvents | 수집 가능 기간 내 세션 및 시간대별 근사 집계 |
| PackageManager | 접근 가능한 앱 라벨과 공개 메타데이터 확인 |
| WorkManager | 15분 이상 주기의 자동 수집 예약, 네트워크 복구 후 재전송 |
| DevicePolicyManager | 실제 관리 권한과 지원 기능 확인. 일반 앱 설치만으로 타 앱을 중지할 수 없음 |
| AccessibilityService / NotificationListenerService | 팀 기술 조사 대상. MVP 수집 경로에서 제외 |
| VpnService / MediaProjection / InputMethodService | MVP에서 제외 |

Digital Wellbeing의 기본 사용 제한과 I-CARE의 관리 권한은 별개다. 관리 화면은 실제 적용 상태와 단순 사용 목표를 구분한다. Family Link의 내부 검색·콘텐츠 기록을 가져오는 공개 API에 의존하지 않는다.

### 4.2 자동 수집과 전송

1. 최초 연결에서 가족 관계와 수집 범위를 설정하고 OS 사용정보 접근 권한을 허용한다.
2. 연결 직후 7일간 통계를 자동 조회한다. 이후 앱 시작·복귀 및 WorkManager 예약 작업에서 자동 수집한다. 예약 주기는 15분, OS의 배터리·실행 정책에 따라 지연될 수 있다.
3. 일별 앱 사용시간, 세션 수, 활성 시간대(오전/오후/저녁/야간)를 계산한다. 중복 이벤트를 제거하고 누락된 구간을 표시한다.
4. 관측된 앱의 OS 라벨과 카테고리를 로컬에서 결합한다. 패키지명은 해시로 바꾸고 이름과 카테고리는 수집 동의에 따라 가족에게 제공한다. 이름을 알 수 없는 앱은 분류별로 합산하고 분류를 알 수 없으면 기타로 표시한다. 해시는 익명화가 아니다.
5. 정규화된 일별 스냅샷을 로컬 큐에 넣고 인증된 자녀 세션으로 `POST /v1/activity/batches`를 호출한다. 동일 스냅샷 재전송은 멱등 처리한다. 네트워크 실패 시 지수 백오프로 재시도한다.
6. 서버는 활성 수집 동의와 가족 관계를 검증하고 최신 일별 스냅샷을 병합한다. 새로운 입력이 들어오면 특징량을 계산하고 분석 캐시를 갱신한다. 부모 앱에는 분석 진행 상태와 마지막 갱신 시각이 표시된다.

자녀 앱에서 콘텐츠 입력이나 동기화 버튼을 누르는 과정은 없다. 최초 연결 시 실행되는 수집과 백그라운드 예약 작업은 같은 코드 경로를 사용한다. 실시간 스트리밍이 아닌 지연 가능한 스냅샷 처리다.

### 4.3 Flutter 플랫폼 브리지 계약 (P0)

채널: `icare/device/v1` (Android 전용). Dart에서 공통 인터페이스로 호출한다. Web/iOS는 unsupported 결과를 반환한다. OS 조회 작업은 UI 스레드를 막지 않으며 결과 전달은 플랫폼 채널 규칙을 준수한다.

| 메서드 | 요청 | 결과 |
|---|---|---|
| getCapabilities | {} | {platform, sdkInt, usageAccess, usageQuerySupported, enforcement: 'unsupported' 또는 실제 capability, reason} |
| openUsageAccessSettings | {} | {opened: bool}; 사용 승인 자체를 의미하지 않음 |
| queryDailyUsage | {fromUtcMs,toUtcMs,timeZone} | {status, period, rows:[{localDate, appId, label?, category, durationMs, sessionCount?, timeBands?, nightDurationMs?}], quality, missingIntervals} |
| openSystemUsageSettings | {} | {opened:bool, reason?}; 지원되지 않는 화면이면 일반 설정 안내 |
| getCollectionStatus | {} | {enabled, lastCollectedAt?, lastUploadedAt?, pendingBatches, lastError?} |

공통 오류: `PERMISSION_REQUIRED`, `PERMISSION_REVOKED`, `UNSUPPORTED`, `INVALID_RANGE`, `OS_DATA_UNAVAILABLE`, `IO_ERROR`. `PERMISSION_REQUIRED` 또는 `OS_DATA_UNAVAILABLE`은 빈 정상 데이터와 다르다. 자동 수집 예약과 로컬 큐는 네이티브 작업자가 관리한다.

### 4.4 Flutter UI 구현 규칙

`MaterialApp` + `NavigationBar`/`IndexedStack`로 4탭 상태 보존. `ChangeNotifier`를 AppSession, FamilyStore, UsageStore, ReportStore로 나누고 DTO/Repository는 UI와 분리한다. 키워드 세부는 `showModalBottomSheet`로 처리한다. `SafeArea`, `LayoutBuilder`, `ListView`, `MediaQuery.textScalerOf`, `Semantics`로 화면 크기·큰 글씨 대응. 접근성에는 최소 터치 영역, 명확한 레이블, 텍스트 대비가 포함된다. SVG는 `flutter_svg`를 사용하거나 간단한 얼굴은 `CustomPainter`로 그린다. 유리 효과는 `ClipRRect` + 국소 `BackdropFilter`, `AnimatedScale` + `AnimatedOpacity`로 구현하고 프로파일링 결과에 따라 blur를 끈다. iOS의 Liquid Glass 시스템 컴포넌트를 Android에 그대로 포팅하는 것이 아니라 비슷한 시각 표현을 Flutter로 구성하는 것이다. 화면 360dp 및 폰트 200%, 앱 회전/재진입에서 overflow·정보 소실을 테스트한다.

### 4.5 YouTube 재생 정보 검증

2026-11-29 기준. 아이케어의 앱 이용 기록은 Android 이용 통계를 기반으로 하며, YouTube와 게임의 앱별 이용 시간과 세션을 보여준다. 영상의 제목으로 관심사 근거를 보강할 수 있는지 독립 디버그 APK로 확인한다.

#### 로컬 검증 방식

검증 앱에서 관찰 범위를 고지한 뒤, 사용자가 Android 알림 접근을 켜고 **90초 관찰 시작**을 직접 누른다. Android의 알림 접근은 여러 앱의 알림에 접근할 수 있는 권한이다. 검증 앱은 이 권한으로 활성 미디어 세션을 조회하고 YouTube 패키지(`com.google.android.youtube`)의 제목과 재생 상태만 읽는다. 기록은 기기 메모리와 검증 화면에서만 확인할 수 있다. [Android MediaSessionManager](https://developer.android.com/reference/android/media/session/MediaSessionManager#getActiveSessions(android.content.ComponentName))

#### 확인한 결과

| 항목 | 관찰 결과 |
|---|---|
| 빌드 | 독립 디버그 APK 빌드, Lint 실행, APK 서명 검증 완료 |
| 합성 미디어 세션 | Android 16 에뮬레이터에서 대상 테스트 앱의 제목 전환과 재생·일시정지 상태 표시 확인 |
| 패키지 제한 | 다른 테스트 앱의 미디어 세션을 동시에 활성화했을 때 그 제목이 관찰 기록에 들어오지 않는 것을 확인 |
| 권한 | 권한을 켜기 전 시작 버튼 비활성화, 관찰 중 권한 철회 후 기록 삭제와 시작 버튼 비활성화 확인 |

테스트에 사용한 에뮬레이터에는 YouTube와 Play 스토어가 없었다. 위 결과는 Android 미디어 세션이 제공한 합성 데이터의 처리 검증이다. 실제 YouTube가 제목을 제공하는지와 어느 재생 화면에서 신호가 정확한지는 실기기 확인이 필요하다.

#### 실기기에서 확인할 항목

동의한 성인 테스트 기기에 검증 APK를 설치하고 Android·YouTube 버전을 기록한다. 제목을 알고 있는 공개 영상 두 개를 준비하고 관찰을 시작한다.

| 시험 | 확인할 내용 |
|---|---|
| 일반 영상 재생과 다음 영상 전환 | 화면의 제목과 관찰 제목이 일치하는지, 전환 중 이전 제목이 남거나 중복되는지 |
| 일시정지·재개, 전체화면, 화면 속 화면 | 재생 상태가 실제 동작에 맞게 바뀌는지, 제목이 비거나 다른 값으로 바뀌는지 |
| 홈 추천·검색·자동 미리보기, 광고, Shorts | 제목이 노출되는 범위와 신호를 기록하고 일반 영상 재생 신호로 잘못 해석될 수 있는 경우를 확인 |
| 다른 앱 재생과 권한 철회 | 다른 앱 제목이 기록에 나타나는지, 권한 철회 시 관찰이 종료되고 화면이 비워지는지 |

제목이 안정적으로 확인되고 탐색·광고 신호를 구분할 수 있는 재생 화면에 한해 **영상 제목에서 추정한 주제**로 리포트에 연결하는 방안을 검토한다. 미디어 세션 상태만으로 시청 시간이나 완주 여부를 확정할 수 없다. 제목이 부족할 때는 YouTube 플레이어에 노출되는 접근성 텍스트를 별도 검증한다. 배포 시에는 8절의 모니터링 앱 정책과 수집 고지·동의 요건을 적용한다. Google Data Portability API는 18세 미만 계정을 지원하지 않는다. [Google Play 접근성 정책](https://support.google.com/googleplay/android-developer/answer/16558241?hl=en) · [Google Play 모니터링 앱 정책](https://support.google.com/googleplay/android-developer/answer/9888380?hl=en) · [Data Portability API 지원 범위](https://developers.google.com/data-portability/user-guide/overview)

게임 내 활동은 대상 게임마다 공식 연동에서 확인할 수 있는 모드·맵 등부터 조사한다.

## 5. 데이터 모델 (논리 스키마)

모든 식별자는 UUID/랜덤 ID, UTC timestamp; 날짜 집계는 timezone 명시. SQLite는 외래키 활성화. 비밀은 해시/보안 저장; 데이터 모델을 그대로 외부 응답에 노출하지 않는다.

| 테이블 | 주요 필드 | 경계 |
|---|---|---|
| users | id, role(parent/child/admin), alias, created_at | 역할 서버에서 확정 |
| sessions | token_hash, user_id, expires_at, revoked_at | 토큰 평문 저장 금지 |
| families | id, created_at, region_code? | 주소 대신 선택 지역 |
| family_members | family_id,user_id,role,status | 다른 가족 접근 차단 |
| invites | code_hash,family_id,expires_at,used_at,issuer_id | 1회용, 만료·시도 제한 |
| consents | family_id,child_id,version,scopes,granted_at,revoked_at | 활성 범위가 필수 |
| activity_batches | id,child_id,device_id,from_utc,to_utc,tz,source,received_at | (child_id,id) unique, live/synthetic 분리 |
| usage_daily | batch_id,local_date,app_key?,category,duration_ms,session_count?,time_bands_json?,night_duration_ms?,quality | 단말 필터 적용, 중복 구간 대체/최신 스냅샷 |
| derived_features | id,child_id,period,source,features_json,input_hash | 자동 계산한 관심·변화 지표 |
| reports | id,child_id,period,source,input_hash,status,result_json,generated_at,model_id | 데이터 부족/실패·근거 추적 |
| usage_goals | child_id,app_key?,daily_limit_ms,updated_at | 목표이며 OS 강제 정책 아님 |
| posts | id,author_alias,scope,tags,title,body,created_at,source | P0 seed read-only, P1 쓰기 |
| comments | id,post_id,author_id,body,created_at | P1 |
| ops_events | event_type,created_at,status_code,request_id,latency_ms | P1 관리자 집계 전용, 개인 활동 없음 |

테이블 수를 줄이고 싶으면 P0의 JSON 데이터로 `usage_daily`와 `derived_features`를 배치에 포함할 수 있다. 단, 가족 권한·활성 동의·멱등성 검증은 생략하지 않는다. 세션과 가족 연결 검증에 이미 준비된 인증 서비스를 사용해도 계약은 유지한다.

## 6. REST API 개괄 계약 v1

부모 앱이 각 화면에서 호출할 API, 자녀 단말과 서버의 책임, 합성 데이터로 확인한 연동 결과는 [프런트엔드와 API 작업 분담](04_Frontend_API_Integration.md)에 정리했다.

기본 URL `/v1`, JSON, TLS. 인증 `Authorization: Bearer <session-token>`; 서버가 역할·가족 관계를 판단한다. ID를 전달했다고 권한을 부여하지 않는다. 모든 실데이터 API는 활성 수집 동의를 검증한다. 명시된 테스트 전용 초기화 절차를 사용하며 공개 회원가입/비밀번호 복구는 P0에 포함하지 않는다.

| 우선 | Method / path | 권한 | 요청 핵심 | 응답/기능 |
|---|---|---|---|---|
| P0 | GET /health | public | - | 상태만, DB 비밀 제외 |
| P0 | POST /v1/sessions/demo | 제한된 테스트 환경 | role, demo_access_code | session, user, expiresAt; 공개 배포 시 비활성 |
| P0 | POST /v1/families | parent | alias?, regionCode? | familyId |
| P0 | POST /v1/families/{id}/invites | parent member | - | code, expiresAt |
| P0 | POST /v1/families/join | child | code, consentVersion, scopes | familyId, membershipStatus |
| P0 | GET /v1/me | authenticated | - | role, family, 부모에게 연결된 children ID, scopes, capabilities summary |
| P0 | PUT /v1/me/consent | child | version, scopes, enabled | activeScopes; 철회 즉시 업로드 차단 |
| P0 | POST /v1/activity/batches | child member | batchId, period, source, usage | accepted, duplicate, reportStatus |
| P0 | GET /v1/children/{id}/usage | parent member | from, to, source(기본 live) | source, 기간별 사용량 행과 품질 |
| P0 | PUT /v1/children/{id}/usage-goals | parent member | appKey?, dailyLimitMs | 저장된 목표 + enforced:false |
| P0 | GET /v1/children/{id}/usage-goals | parent member | - | 저장된 목표 목록; 활성 동의 필요 |
| P0 | POST /v1/children/{id}/reports | parent member | period, source | 200 ready / 202 pending |
| P0 | GET /v1/children/{id}/reports/latest | parent member | source(기본 live) | 저장된 리포트에는 `generatedAt`이 있다. 결과가 없으면 `status`와 `source`를 반환한다. |
| P1 | GET /v1/children/{id}/reports/extended | BLUE 주간 / GOLD 월간, 연결 및 동의 | source, period, end | 관측 범위, 관심 분류, 비교 가능한 기간의 증감, 근거 기반 대화 제안 |
| P1 | GET /v1/reports/multi-child | GOLD 부모 | source, period, end | 동의한 자녀별 관측 및 공통 분류 |
| P0 | GET /v1/posts | parent | topic?,cursor? | 목록, synthetic 표시 |
| P0 | GET /v1/posts/{id} | parent | - | 글, comments seed |
| P0 | DELETE /v1/me/activity-data | child | - | 수집 중단 및 관련 집계·리포트 삭제 상태 |
| P1 | POST /v1/posts | parent | title,body,tags | postId |
| P1 | POST /v1/posts/{id}/comments | parent | body | commentId |
| P1 | POST /v1/posts/{id}/reports | parent | reason | moderationId |
| P1 | GET /v1/activities/recommendations | parent | topic,regionCode | 검증된 장소/활동 링크 |
| P1 | GET /v1/admin/overview | admin | period | 집계·실패율·게시글 관리, 개인 활동 미포함 |

구현 예산을 위해 `POST /reports`와 `GET /reports/latest`를 하나의 분석 서비스로 공유하고, P0 커뮤니티는 고정 seed 파일 기반 목록/상세여도 된다. 실제 저장/쓰기라고 발표하지 않는다. P0 API 16개(health 포함); UI에 필요한 endpoint부터 구현한다. 샌드박스의 `sessions/demo`는 환경 변수로 활성화한 폐쇄 테스트 전용이며 범용 공개 서비스의 인증으로 사용하지 않는다. 초대 코드 TTL 10분, rate limit, 단일 사용, 기존 멤버 권한 확인.

### 6.1 집계 업로드 예시

`POST /v1/activity/batches` (합성 예시)

```json
{
  "batchId": "demo-batch-001",
  "deviceId": "demo-device-01",
  "source": "synthetic",
  "period": {"from":"2026-11-22T15:00:00Z","to":"2026-11-28T14:00:00Z","timeZone":"Asia/Seoul"},
  "consentVersion": "v1",
  "usage": [
    {"id":"u1","localDate":"2026-11-27","appKey":"minecraft","category":"game","durationMs":3600000,"sessionCount":4,"nightDurationMs":0,"quality":"estimated"},
    {"id":"u2","localDate":"2026-11-28","appKey":"minecraft","category":"game","durationMs":5400000,"sessionCount":6,"nightDurationMs":1800000,"quality":"estimated"}
  ]
}
```

서버가 인증 세션으로 childId를 결정한다. 최대 7일, 500행, 128KiB. 음수·미래 시간·24시간 초과 이용량·잘못된 시간대별 합계는 422. `sessionCount`가 관측 불가능하면 null이다. 동일 앱·날짜 스냅샷을 중복 합산하지 않는다. `live`와 `synthetic`은 별도 집계 및 표시한다.
수집 기간은 시작을 포함하고 종료를 포함하지 않는다. 종료가 현지 자정이면 그 자정이 시작하는 날짜는 해당 배치의 수집일에 포함되지 않는다. 각 행의 이용시간은 해당 현지 날짜와 수집 기간이 겹치는 시간을 초과할 수 없다.
`timeBands`의 키는 `morning`, `afternoon`, `evening`, `night`이며 값이 0인 시간대는 생략할 수 있다. 합계는 `durationMs`와 같아야 한다.

각 사용량 항목의 `id`는 자녀와 데이터 출처별로 서로 다른 날짜·앱 항목을 구분해야 한다. 동일 날짜·앱의 스냅샷을 갱신할 때는 기존 `id`를 재사용할 수 있으며, 다른 항목과 근거 ID가 충돌하면 409를 반환한다.
동일 날짜·앱에는 수집 종료 시각이 더 오래된 배치를 적용하지 않는다. 종료 시각이 같으면 나중에 도착한 스냅샷을 적용한다.

응답: `{"accepted":true,"duplicate":false,"reportStatus":"pending","batchId":"demo-batch-001"}`.

### 6.2 리포트 결과 예시

`GET /v1/children/{id}/reports/latest?source=synthetic`

```json
{
  "status":"ready",
  "source":"synthetic",
  "generatedAt":"2026-11-28T14:30:00Z",
  "coverage":{"days":2,"quality":"limited"},
  "interests":[{"keyword":"마인크래프트","category":"게임·제작","score":100,"confidence":"low","evidenceIds":["u1","u2"],"description":"이틀 동안 마인크래프트를 반복적으로 이용했습니다. 건축이나 제작 활동에 흥미가 있을 수 있습니다."}],
  "situation":{"kind":"insufficient_baseline","icon":"neutral","evidenceIds":[],"message":"변화 분석에 필요한 충분한 기준 기간이 없습니다."},
  "actions":[{"kind":"conversation","title":"오늘 마인크래프트에서 무엇을 만들었는지 물어보세요.","evidenceIds":["u1","u2"]}],
  "relatedTopics":["마인크래프트","건축·제작"],
  "limits":["게임 내부 행동은 관찰하지 않았습니다.","장기 변화 분석에는 7일 이상의 기준 기간이 필요합니다."]
}
```

점수 100은 관찰된 후보 중 가장 강한 상대 신호를 의미한다. 확률이 아니다. `situation.kind`는 `stable`, `night_increase`, `usage_increase`, `usage_decrease`, `routine_shift`, `insufficient_baseline` 중 하나다. 표정은 상황 표현이며 측정한 기분이 아니다.

### 6.3 오류 및 상태 계약

`{"error":{"code":"FORBIDDEN","message":"해당 가족의 데이터에 접근할 수 없습니다.","requestId":"..."}}`

| HTTP | 코드 |
|---|---|
| 400/422 | INVALID_REQUEST / INVALID_RANGE / INVALID_SIGNAL |
| 401 | UNAUTHENTICATED |
| 403 | FORBIDDEN / CONSENT_REQUIRED |
| 404 | NOT_FOUND |
| 409 | INVITE_USED / CONFLICT |
| 429 | RATE_LIMITED |
| 502/503 | MODEL_UNAVAILABLE / SERVICE_UNAVAILABLE |

`reports.status`: empty/insufficient/pending/ready/error. 이전 ready 결과가 있으면 `stale=true`와 이전 시각을 표시. 모델 오류를 성공 응답으로 위장하지 않는다. 클라이언트는 전송 중 버튼 중복 클릭 방지, timeout, 재시도, 오프라인 상태를 제공한다.

## 7. 통계 특징량 및 분석

### 7.1 관심사 추론

분석 단위는 최근 7일의 앱 활동이다. 앱 이름을 확인할 수 있으면 해당 앱의 이용을 보여주고, 확인하지 못하면 Android가 제공한 분류로 합산한다. 분류는 OS가 제공하는 넓은 분류이며 앱 내용이나 개인의 실제 관심사에 대한 확정적 판단이 아니다. 앱 이름과 식별자는 모델 입력에 보내지 않는다.

각 주제 k에 대해 다음 특징량을 계산한다.

- T(k): 해당 주제 앱들의 최근 7일 이용시간 합계
- D(k): 해당 주제가 관측된 날짜 수 / 실제 수집 가능 날짜 수
- N(k): 해당 주제의 세션 수 합계
- t(k): T(k) / 전체 주제 중 최대 T
- n(k): N(k) / 전체 주제 중 최대 N

원점수 `R(k) = 0.55*t(k) + 0.30*D(k) + 0.15*n(k)`; 세션 데이터가 누락되면 이용시간과 이용일의 가중치를 각각 0.65, 0.35로 재정규화한다. `score(k) = round(100*R(k)/max(R))`. 원점수가 모두 0이면 빈 결과다. 동일 앱이 여러 주제로 분류될 때는 대표 주제 하나에만 이용시간을 귀속해 중복 집계하지 않는다. 관심사 TOP 5는 점수 내림차순으로 선정한다.

신뢰 수준은 관측 범위에 따라 `low`(3일 미만 또는 광범위한 앱 분류), `medium`(3일 이상이며 명확한 앱 주제), `high`(7일 이상 반복 관측되고 명확한 주제)로 구분한다. 신뢰 수준은 데이터 근거의 충분성을 뜻하며 실제 관심사의 통계적 정확도를 검증한 값은 아니다.

### 7.2 상황 추론

오늘의 통계를 이전 7개 완전 관측일의 같은 시간대 통계와 비교한다. 기준일 7개 미만이면 `insufficient_baseline`으로 처리하되 관측 가능한 변화와 일반적인 대화 소재는 제공한다. 전체 이용시간과 야간 이용시간의 증가/감소를 각각 계산한다.

같은 시각까지 비교하려면 사용량 행의 선택 필드 `comparison`에 현지 시각 `until` (`HH:MM`)과 해당 날짜 자정부터 그 시각까지의 `durationMs`, `nightDurationMs`, `timeBands`를 제공한다. 비교 대상일과 이전 7일의 모든 행은 동일한 시각·시간대로 완전 관측되어야 하며, 비교 구간은 배치 수집 범위에 포함되어야 한다. 이 데이터가 없으면 모든 날이 같은 시간대에서 하루 전체를 관측한 경우 일별 값을 비교하고, 그렇지 않으면 `insufficient_baseline`을 반환한다. 수집 클라이언트 연동은 아직 검증되지 않았다.
비교 가능한 경우 상황의 `evidenceIds`에는 비교 대상일과 이전 7일의 사용량 항목 ID를 포함한다. 기준이 부족해 비교하지 못한 경우 근거 목록은 비워 둔다.

- `night_increase`: 야간 이용이 기준 평균의 2배 이상이며 30분 이상 증가.
- `usage_increase`: 전체 사용시간이 기준 평균의 1.5배 이상이며 45분 이상 증가.
- `usage_decrease`: 전체 사용시간이 기준 평균의 0.5배 이하이며 45분 이상 감소.
- `routine_shift`: 4개 시간대 중 이용 비중이 30%p 이상 이동.
- `stable`: 위 조건에 해당하지 않음.

동시에 발생하면 야간 증가 → 총 이용 변화 → 시간대 변화 순으로 대표 상황을 선택한다. 위 임곗값은 초기 제품의 휴리스틱이며, 사용자 감정과의 상관성을 입증한 수치가 아니다. 상황 카드와 표정은 대표 상황에 대응한다. 앱 사용량으로 실제 감정이나 원인을 확정하지 않는다. 기분 확인을 위한 일반적인 대화 제안은 가능하다.

### 7.3 서버 분석 및 향후 AI 연동

1. 서버는 입력의 시간 단위·분류·기간·품질을 검증한 후 특징량을 계산한다.
2. 현재 서버 실행 경로는 규칙 기반 결과만 생성한다. 기존 Gemini 코드는 보류되어 실행 시 연결하지 않는다.
3. Claude Code 토큰 기반 연동은 향후 구상이다. 지원 여부, 서비스 사용 조건, 인증·비용·보안과 실제 연동 방식은 추후 확인하며 현재 구현이나 확정된 계획이 아니다.
4. 리포트는 입력이 바뀌면 갱신하고, 갱신 중 이전 결과의 상태를 표시한다. UI는 설명과 행동을 먼저 표시하고 근거는 상세에서 제공한다.

### 7.4 비용·규모 가설

AI 연동이 보류되어 현재 모델 호출 비용은 산정하지 않는다. 향후 연동 방식이 정해지면 인증 방식과 사용 조건을 확인하고 실제 요금과 호출 규모를 별도로 산정한다.

## 8. 안전·프라이버시·배포 계약

- 해커톤은 성인 테스트 기기와 합성 데이터로 진행. 활성 동의와 수집 내역 확인, 철회, 삭제 기능을 명시한다. 실제 아동 대상 출시 시 연령별 동의 및 법정대리인 동의(한국 만 14세 미만 아동 등)를 비롯한 별도 운영정책이 필요하다.
- 앱의 정체성 및 수집 기능을 사용자에게 명확히 표시한다. 은닉, 비밀 수집, 인증정보 수집, 감시 알림 숨기기, OS 보호 우회를 구현하지 않는다.
- Google Play의 모니터링 앱 정책, 적절한 `isMonitoringTool` 선언과 지속 알림, Accessibility API 공개·동의 요구를 출시 요구사항으로 기록한다. P0에서는 불필요한 접근성/알림 접근 서비스 권한을 요청하지 않는다. APK의 설치 가능 여부와 Play 스토어 심사 승인 여부는 다르다.
- 운영 수집: 집계된 에러율·latency·요청 ID만 저장. 자녀의 사적 활동 원문/AI 입력을 운영 로그에 남기지 않는다. 관리자 역할은 가족 데이터 읽기 권한이 없다.
- 보존: 테스트 기록은 행사 종료 후 삭제하는 것이 기본. 제품 가설로 집계 30일, 리포트 90일 후 삭제 가능성을 제시하지만 출시 정책으로 확정하지 않는다. 공개 저장소에 실데이터·API 키·토큰을 포함하지 않는다.

## 9. 개발 일정 및 중단 기준

| KST | A: 플랫폼·서버·AI | B: Flutter UI | C: 디자인·발표 자산 |
|---|---|---|---|
| 23:10~23:30 | 기존 구현과 API 계약 통합 | 자녀 입력 UI 제거, DTO 정리 | 홈·상황 카드 확정 |
| 23:30~00:15 | 자동 수집·전송 및 특징량 | 부모 홈 및 분석 API 연동 | 관심사·사용 관리 화면 |
| 00:15~01:00 | Gemini 및 리포트 저장·캐시 | 상황 카드·관심사 상세·통합 | 시연 시나리오 |
| 01:00~07:00 | 휴식 | 휴식 | 휴식 |
| 07:00~08:00 | P0 결함 수정·자동 수집 검증 | P0 결함 수정 | UI 검토 |
| 08:00~08:30 | 실제 기기와 API 통합 | 핵심 흐름 재현 | 실제 화면 캡처 |
| 08:30~09:30 | 테스트·배포·README | APK 릴리스·테스트 | 발표 자산 |
| 09:30~10:00 | 코드 동결, 비상 수정 | 동일 | 발표 준비 |
| 10:00~11:30 | 발표·리허설 | 동일 | 발표 자료 및 데모 |
| 11:30~11:45 | 공개 GitHub·발표 링크·제출폼 | 동일 | 동일 |
| 11:45~11:59 | 제출 오류 대응 | 동일 | 동일 |

00:15까지 실제 단말 데이터가 연결되지 않으면 동일 스키마의 합성 통계로 분석을 통합한다. 01:00까지 모델 연결이 안 되면 구조화된 fixture와 규칙 기반 카드로 UI 통합을 유지하고 오전에 실제 모델 연결을 우선한다. 합성 자료는 실데이터와 구분한다. 08:30 이후 신규 기능은 추가하지 않는다. 관리자 웹, 구독 화면, 게시글 쓰기, 외부 장소 API, 확장 리포트는 P0 완료 이후의 범위다.

## 10. 완료 정의 및 테스트

| ID | 검증 | 합격 조건 |
|---|---|---|
| T01 | Android build | `flutter analyze`, `flutter test`, `flutter build apk --release` 성공. 실제 설치 및 시작 |
| T02 | 권한 상태 | 거부·철회 시 조회/전송 중단, 승인 후 조회, 빈 통계와 권한 실패 구분 |
| T03 | 연결 | 초대 재사용·만료 거부, 타 가족 리포트/목표 접근 403 |
| T04 | 집계 | 알려진 fixture ms 변환 정확, 동일 배치 재전송 합계 불변, timezone 경계 일치 |
| T05 | 실단말 | 동의한 성인 단말에서 앱 사용량의 대략적 범위 확인 및 기록; OS 통계의 정확한 일치 보장 아님 |
| T06 | AI | valid JSON, 모든 evidence ID 존재, 0개 신호에서 허위 키워드 없음, 합성 표시 유지 |
| T07 | 실패 | API timeout, 모델 실패, 오프라인, 과거 결과 표시 정상 |
| T08 | UI | 홈에서 관심사 설명과 이용 기록을 펼치고 접는다. 마인크래프트 질문은 두 상태 모두 홈 하단 대화 카드에 한 번 표시한다. 예시 분석과 로컬 API 연결 분석의 요약 카드는 전체 화면 캘린더를 연다. 로컬 API 모드에서는 선택한 자녀와 분석에서 조회한 날짜 범위의 기록을 사용한다. 예시 분석의 관심사 칩은 이용 근거와 활동을 담은 바텀시트를 연다. 캘린더의 달 이동, 하루 및 양 끝을 포함한 기간 선택, 앱별 기록과 합계, 미관측일 표시, 관측 기준일 이후 선택 제한을 확인한다. 캘린더 뒤로가기는 분석 요약으로, 커뮤니티 게시글 뒤로가기는 목록으로 돌아간다. 360dp·글자 200%에서 가로 잘림 없이 스크롤하고, 탭 재진입 시 스크롤 위치를 복원한다. 동작 줄이기에서 화면의 최종 상태와 탐색 동작을 확인한다. |
| T09 | 감정 카드 | 자동 특징량에 따른 상황 유형, 기준 부족 상태, 확대 애니메이션 및 행동 추천 |
| T10 | 관리 | 실제 적용하지 않은 목표는 enforced=false, unsupported 표기 |
| T11 | 보안 | 저장소·로그에 API 키/실데이터 없음, 관리자 가족 데이터 접근 차단, 삭제·철회 동작 |
| T12 | 시연 | 두 번 연속 핵심 흐름 성공, 백업 녹화/합성 모드 확인 |

캘린더 모션은 Flutter 스프링의 질량을 1로 두고 월 이동의 강성·감쇠를 420·41, 월 제목을 420·32, 높이 변화를 260·24로 맞춘다. 선택 날짜의 원과 기간 띠는 190ms 동안 나타나거나 사라진다. 시스템에서 동작 줄이기를 켜면 애니메이션을 생략한다. [Date range 원본](https://designbookmark.com/motion-src/date-range/index.html)

API 테스트 예시: unauthorized=401, unrelated parent=403, revoked consent=403, duplicate batch=200/duplicate:true, negative duration=422, empty usage=insufficient. 반복 게임 이용, 야간 증가, 기준 기간 부족, 빈 기록, 모델 timeout fixture를 준비한다. Flutter widget test는 최소 홈 렌더링·정보 부족·지원 불가 상태. 성능 목표(측정 전): 캐시된 홈 표시 1초 이내, 터치 즉시 피드백, 일반적인 60Hz 단말 프레임 예산 약 16.7ms, AI 분석 20초 내 응답 목표. 실제 측정값을 README에 기록하고 목표를 달성했다고 사전 주장하지 않는다.

## 11. 제출 패키지

- 공개 GitHub URL, README(설치·실행, 아키텍처, 실제/가상 기능, 외부 자료 및 사용 범위, 데이터 처리), 관련 기획 자료.
- APK 및 서버 실행 정보(공개 환경에 데모 비밀을 노출하지 않음), 화면 캡처 또는 시연 영상은 선택이지만 백업 권장.
- 누구나 열람 가능한 발표 링크, 제출 폼의 팀·연락 담당자·프로젝트·사용한 자료/기존 작업 범위.
- 실제 OS 기능으로 동작하지 않은 부분은 명시. 실제 제품 사용자 수, 수익, 감정 정확도, Play 승인, iOS 지원 등의 허위 주장 금지.

## 12. 공식 기술 근거 (2026-11-28 문서 확인)

- Android UsageStatsManager: https://developer.android.com/reference/android/app/usage/UsageStatsManager
- Usage access Settings: https://developer.android.com/reference/android/provider/Settings#ACTION_USAGE_ACCESS_SETTINGS
- Package visibility: https://developer.android.com/training/package-visibility
- DevicePolicyManager: https://developer.android.com/reference/android/app/admin/DevicePolicyManager
- Android DPC Security: https://developer.android.com/work/dpc/security
- WorkManager periodic work: https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work
- Android VPN: https://developer.android.com/develop/connectivity/vpn
- Google Family Link 감독 한계: https://support.google.com/families/answer/9055704
- Google Play 모니터링 정책: https://support.google.com/googleplay/android-developer/answer/9888380
- AccessibilityService 정책: https://support.google.com/googleplay/android-developer/answer/10964491
- Flutter platform channels: https://docs.flutter.dev/platform-integration/platform-channels
- Flutter accessibility: https://docs.flutter.dev/ui/accessibility
- Flutter BackdropFilter: https://api.flutter.dev/flutter/widgets/BackdropFilter-class.html
- Flutter AnimatedScale: https://api.flutter.dev/flutter/widgets/AnimatedScale-class.html
- Gemini structured output: https://ai.google.dev/gemini-api/docs/structured-output
- 한국관광공사 국문 관광정보 서비스: https://www.data.go.kr/data/15101578/openapi.do
- 추가 내부 자료: T1 Android 기술 조사 대화(2026-11-28 21:42 출력), R4/R5/R6, S1 홈 알림 스케치, 기존 v0.3 회의록, 공식 OT.
