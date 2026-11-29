# I-CARE | 프런트엔드와 API 작업 분담

2026-11-29 기준 부모 앱과 관리자 웹은 같은 로컬 Dart 게이트웨이와 Go API를 사용한다. 브라우저에서 관리자 웹은 `/`, 부모 앱은 `/app/`에서 열린다. [연동 구현 53c8c05](https://github.com/sj03090309/yeongwonthon-icare/tree/53c8c05fa0d71335c13320dd66af934c3d6d2501) · [로컬 실행 방법](https://github.com/sj03090309/yeongwonthon-icare/blob/53c8c05fa0d71335c13320dd66af934c3d6d2501/admin_server/README.md#부모-앱과-로컬-api)

부모 Flutter 화면, 자녀 Android 수집, 서버 분석을 동시에 개발할 수 있다. 팀이 함께 정할 것은 세션으로 접근할 수 있는 가족 범위, 자녀 식별자, 응답 필드와 데이터가 비어 있는 경우의 의미다. 현재 규모에서는 한 Go 서버와 SQLite를 사용하고, 서버 안에서 리포트 생성 작업과 조회를 분리하는 것으로 충분하다. [기술 명세 §2–3](03_Engineering_and_Execution.md#2-기술-스택-및-시스템-구조)

## 담당별로 볼 문서와 맡을 일

| 담당 | 문서 | 맡을 일 |
|---|---|---|
| 부모 Flutter | 제품 기획서 §3.1, §3.3–3.4 / 기술 명세 §4.4 | 홈에서 관심사를 펼쳐 서버 리포트의 근거를 확인하고 하단 대화 카드에서 질문을 한 번 읽는다. 분석 요약 카드에서 전체 화면 ‘날짜별 이용 기록’을 열어 하루나 기간을 고른다. 로컬 API 연결 시 앱별 실사용 기록을, 예시 모드에서는 앱에 담긴 예시 기록을 확인한다. 커뮤니티에서는 게시글을 전체 화면으로 확인한다. 세션, 빈 상태, 이전 리포트, 동의 변경, 재시도를 화면에 반영한다. |
| 자녀 Android와 Flutter 브리지 | 제품 기획서 §3.2 / 기술 명세 §4.1–4.3 | 자녀 단말에서 사용정보 접근 권한을 확인하고 OS가 허용한 통계를 집계한다. 동의한 범위 안에서 자녀 세션으로 업로드한다. |
| 서버와 분석 | 제품 기획서 §4 / 기술 명세 §5–8 | 가족 권한과 동의를 검증하고 SQLite에 저장한다. 새 사용량을 받으면 규칙 기반 특징량을 계산하고 리포트를 갱신한다. AI 연동은 보류한다. |
| 공통 | 기술 명세 §6, §10 | JSON 필드·단위·상태·권한을 맞추고 같은 합성 데이터로 검증한다. 서버 담당은 내부 분석 방법을 바꿔도 합의한 응답을 제공한다. |

[부모·자녀 화면 요구사항](02_Product_Requirements.md#31-부모-앱) · [단말 브리지와 Flutter UI](03_Engineering_and_Execution.md#41-android-플랫폼-접근) · [REST 계약](03_Engineering_and_Execution.md#6-rest-api-개괄-계약-v1)

## API를 호출하는 시점

| 시점 | 현재 서버 경로 | 화면에서 사용할 값 |
|---|---|---|
| 부모 로그인 후 홈·분석을 열거나 새로고침 | `GET /v1/me` | 가족 유무와 `children[].id`, 선택적인 `children[].displayName`을 확인한다. 여러 자녀 중 선택한 ID를 두 탭에서 함께 사용한다. 이름이 없으면 ID 일부를 표시한다. |
| 부모 홈을 열거나 새로고침 | `GET /v1/children/{childId}/reports/latest?source=live` | `interests`, `situation`, `actions`, `generatedAt`. 결과가 없을 때는 `status`, 기존 결과를 갱신 중이면 `stale`·`refreshStatus`도 읽는다. |
| 관심사 근거 펼치기 | 홈에서 받은 최신 리포트를 재사용 | 관심사의 `description`을 표시한다. `actions`는 리포트 수준의 배열이고 비어 있을 수 있다. |
| 분석에서 앱별 이용시간 조회 | `GET /v1/children/{childId}/usage?from=YYYY-MM-DD&to=YYYY-MM-DD&source=live` | 요약에 필요한 날짜 범위를 조회한다. 달력에서는 분석 화면이 불러온 기간 안에서 `localDate`별 앱 키 또는 분류, `durationMs`와 관측 합계를 확인한다. 기록이 없는 날과 관측된 0분을 구분한다. |
| 분석에서 사용 목표 열기·저장 | `GET`·`PUT /v1/children/{childId}/usage-goals` | 저장된 하루 목표를 읽고 `dailyLimitMs`를 보낸다. 목표는 기기에서 자동으로 제한하지 않는다고 안내한다. |
| 커뮤니티 목록·상세 열기 | `GET /v1/posts?source=live`, `GET /v1/posts/{postId}?source=live` | 실사용 출처의 공개 글과 댓글만 표시한다. 숨김 처리한 원문은 목록과 상세에서 제외된다. |
| 자녀 단말의 새 집계 도착 | `POST /v1/activity/batches` | 서버가 업로드를 수락하고 리포트 갱신을 예약한다. 부모 홈은 저장된 최신 결과를 조회한다. |

자녀의 리포트와 사용량을 조회하려면 부모의 Bearer 세션, 해당 자녀와의 가족 관계, 유효한 수집 동의가 필요하다. 합성 시연은 `source=synthetic`을 명시해 실사용 결과와 구분한다. 현재는 AI 호출 없이 저장된 규칙 기반 리포트를 조회한다. [실제 등록된 라우트](https://github.com/sj03090309/yeongwonthon-icare/blob/53c8c05fa0d71335c13320dd66af934c3d6d2501/server/internal/api/server.go#L89) · [업로드 후 갱신](https://github.com/sj03090309/yeongwonthon-icare/blob/53c8c05fa0d71335c13320dd66af934c3d6d2501/server/internal/api/activity.go#L185) · [최신 리포트 조회](https://github.com/sj03090309/yeongwonthon-icare/blob/53c8c05fa0d71335c13320dd66af934c3d6d2501/server/internal/api/reports.go#L559)

### 확장 리포트 연동 계약

확장 리포트 서버와 부모 앱 화면 연동을 진행 중이다. 화면에서 제공 가능 여부는 부모 구독 응답의 `entitlements`와 `availableBenefits`를 함께 확인하고, 서버도 이용 자격을 검증한다. 기존 무료 최신 리포트는 유지한다.

| 사용자 동작 | API | 조건 |
|---|---|---|
| 주간 확장 분석 | `GET /v1/children/{childID}/reports/extended?source=live&period=weekly&end=2026-11-29` | BLUE 또는 GOLD, 해당 가족 및 수집 동의 |
| 월간 확장 분석 | 같은 경로에서 `period=monthly` | GOLD, 해당 가족 및 수집 동의 |
| 다자녀 분석 | `GET /v1/reports/multi-child?source=live&period=monthly&end=2026-11-29` | GOLD, 동의한 같은 가족의 자녀만 포함 |

`source`는 `live` 또는 `synthetic`, `period`는 `weekly` 또는 `monthly`, `end`는 마지막 날짜이며 모두 필수다. 각각 최근 7일 또는 최근 30일을 포함한다. 단일 자녀 응답은 `coverage`, `observedDurationMs`, `topics`, `comparison`, `limits`를 포함한다. 다자녀 응답의 `children`은 자녀별 관측과 관심 분류를 담고 `sharedCategories`는 두 명 이상에게 관측된 공통 분류만 담는다. 비교 결과는 관측 조건을 만족하지 않으면 `null`이다. 빈 데이터와 부분 관측을 완전한 0 또는 실제 전체 이용량으로 표시하지 않는다. 상세 필드와 오류 코드는 [사업 모델 명세 §6.7](06_Business_Model_and_Billing.md#67-주간월간-및-다자녀-분석-api)을 따른다.

예시 모드에서는 11월 27일·28일에 해당하는 앱 내 예시 기록을 날짜별 이용 기록에서 볼 수 있다. 로컬 API에 연결된 경우 보호자 세션에서 선택한 자녀의 오늘 포함 최근 7일 범위 안에서 받은 실사용 기록을 보여준다. 날짜는 서버가 반환한 `localDate`를 기준으로 그룹화한다.

## 가족 연결과 데이터 상태

‘내 정보’에서 보호자 테스트 세션을 열고 자녀 연결 코드를 발급한다. 자녀 기기에서 ‘자녀 기기 연결’을 열어 10분 이내에 초대를 수락하고 이름을 선택적으로 입력한 뒤 `usage` 공유에 동의하면 부모의 `/v1/me`에 해당 자녀가 나타난다. 연결 후 자녀는 동의를 철회하거나 다시 설정할 수 있다. 홈과 분석은 가족이 없을 때 연결 방법을, 자녀는 있으나 기록이 없을 때 해당 탭의 빈 상태를 표시한다. 동의를 철회하면 서버가 해당 조회를 거부하고 화면이 동의 안내로 바뀐다.

Android의 부모·자녀 테스트 세션은 역할별 보안 저장소에서 복원한다. 다른 플랫폼에서는 앱 프로세스나 브라우저 페이지를 다시 열 때 새로 발급된다. 자동 수집과 전송은 아직 구현 중이다. [부모 앱 동작과 엔드포인트](https://github.com/sj03090309/yeongwonthon-icare/blob/d352ab8/app/README.md#실행)

## 관리자 서비스 활동과 회원 현황

운영자 설정 없이 `./tool/run_admin.sh --local`을 실행하면 별도 로컬 DB에서 관리자 웹과 부모 앱이 열린다. 보호자 접속 코드는 `build/parent-access-code.txt`에서 확인한다. 기존 합성 자료는 `--demo`에서 볼 수 있다.

회원 현황은 보호자와 자녀를 두 줄로 나누어 인원과 전체 회원 대비 비율을 표시한다. 서비스 활동에서는 선택한 기간과 출처의 일별 수신·완료·오류 건수를 그래프와 표로 읽을 수 있다. 분석 대기는 현재 작업 수이며, 최근 수신과 리포트 완료는 해당 출처의 마지막 성공 시각이다.

## 맥에서 확인한 범위

2026-11-29에 맥의 Chrome과 Android 16 에뮬레이터에서 부모 앱을 각각 열었다. 두 환경은 같은 로컬 게이트웨이와 검증 전용 SQLite를 사용했고, 각 부모는 서로 다른 테스트 가족을 연결했다.

| 확인 항목 | 서버 응답과 앱 화면 |
|---|---|
| 가족 연결 전·업로드 전 | 자녀가 없으면 홈에서 연결을 안내했다. 초대 수락과 동의 후 첫 업로드 전에는 리포트가 `empty`, 이용 기록이 빈 배열이었고 각 탭에 해당 안내가 표시됐다. |
| 홈 | 각 가족의 업로드 후 `reports/latest?source=live`가 생성된 규칙 기반 리포트를 반환했다. 두 앱에서 서버가 보낸 관심사 ‘기타’와 대화 제안을 확인했다. |
| 분석 | Android의 사용 통계에서 설정 앱의 전경 진입·종료 시각을 두 번 측정했다. 각각 84,000ms와 39,000ms를 전송했고, Chrome은 ‘1분 24초’, Android 앱은 ‘39초’를 표시했다. |
| 커뮤니티 | 로컬 검증 DB에 운영 공지를 등록했다. 두 앱에서 `source=live` 목록과 상세 응답의 제목·본문을 확인했고 합성 출처의 게시글은 표시되지 않았다. |

서버 로그에서 두 앱의 가족, 리포트, 이용시간, 커뮤니티 목록·상세 조회가 HTTP 200으로 끝난 것을 확인했다. 기기에서 측정한 값을 자녀 테스트 클라이언트가 동의 후 `POST /v1/activity/batches`로 전송했다. 자녀 앱 자체의 자동 수집·백그라운드 전송은 이번 검증 범위 밖이다.

## Android 빌드 확인

Google의 macOS ARM64 명령줄 도구를 설치했다. Flutter에서 Android SDK 플랫폼 36, Build Tools 36.0.0, JDK 21을 정상 인식했다. 앱이 지정한 NDK는 28.2.13676358이다.

부모 앱의 ARM64 릴리스 빌드로 시연용 APK를 만들었다. 최소 Android 10(API 29), 타깃 API 36이며 개발용 인증서의 APK 서명 및 ZIP 정렬을 확인했다. 빌드에서 Cupertino 아이콘 폰트 경고가 한 건 나왔고, 현재 탭에서 사용하는 Material 아이콘과 한글 폰트는 APK에 포함되어 있다. 2026-11-29에는 맥의 Android 16 ARM64 에뮬레이터에서 관심사 먼저 홈과 예시 게시글 전체 화면, 시스템 뒤로가기로 목록 복귀까지 확인했다. 이전 시안의 API 본문·댓글 표시는 모의 HTTP 위젯 테스트로 확인했고, 위 로컬 연동 검증에서는 실제 서버의 게시글을 열었다. [실행 화면과 결정 기록](02_Product_Requirements.md#부모-android-화면-결정-기록)

앱 저장소의 루트에서 다음 명령으로 같은 대상을 빌드할 수 있다. 검증에 사용한 버전은 Flutter 3.50.1과 Dart 3.14.0이다. [앱 실행 안내](https://github.com/sj03090309/yeongwonthon-icare/blob/53c8c05fa0d71335c13320dd66af934c3d6d2501/app/README.md)

```sh
cd app
flutter doctor -v
flutter pub get --enforce-lockfile
flutter build apk --release --target-platform=android-arm64
```
