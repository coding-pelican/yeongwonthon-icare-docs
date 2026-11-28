# I-CARE | 프런트엔드와 API 작업 분담

2026-11-29에 부모 화면과 서버 API를 검증했다. 구현 현황은 [앱 저장소의 커밋 `6c707fa`](https://github.com/sj03090309/yeongwonthon-icare/tree/6c707fafa5cb75094ff225118ea0d8e1b5832651)를 기준으로 한다.

부모 Flutter 화면, 자녀 Android 수집, 서버 분석을 동시에 개발할 수 있다. 팀이 함께 정할 것은 세션으로 접근할 수 있는 가족 범위, 자녀 식별자, 응답 필드와 데이터가 비어 있는 경우의 의미다. 현재 규모에서는 한 Go 서버와 SQLite를 사용하고, 서버 안에서 리포트 생성 작업과 조회를 분리하는 것으로 충분하다. [기술 명세 §2–3](03_Engineering_and_Execution.md#2-기술-스택-및-시스템-구조)

## 담당별로 볼 문서와 맡을 일

| 담당 | 문서 | 맡을 일 |
|---|---|---|
| 부모 Flutter | 제품 기획서 §3.1, §3.3–3.4 / 기술 명세 §4.4 | 관심사 먼저 홈에서는 선택한 관심사의 설명과 이용 기록을 카드 아래에 펼치고, 마인크래프트 질문을 영상 콘텐츠 행 아래 대화 카드에 표시한다. 분석에서는 기록 카드와 관심사 칩으로 상세 바텀시트를 열고, 커뮤니티 목록에서 게시글 전체 화면으로 이동한다. 세션을 사용해 API를 호출하고 로딩, 정보 부족, 오래된 결과, 동의 철회, 재시도를 화면에 표시한다. |
| 자녀 Android와 Flutter 브리지 | 제품 기획서 §3.2 / 기술 명세 §4.1–4.3 | 자녀 단말에서 사용정보 접근 권한을 확인하고 OS가 허용한 통계를 집계한다. 동의한 범위 안에서 자녀 세션으로 업로드한다. |
| 서버와 분석 | 제품 기획서 §4 / 기술 명세 §5–8 | 가족 권한과 동의를 검증하고 SQLite에 저장한다. 새 사용량을 받으면 규칙 기반 특징량을 계산하고 리포트를 갱신한다. AI 연동은 보류한다. |
| 공통 | 기술 명세 §6, §10 | JSON 필드·단위·상태·권한을 맞추고 같은 합성 데이터로 검증한다. 서버 담당은 내부 분석 방법을 바꿔도 합의한 응답을 제공한다. |

[부모·자녀 화면 요구사항](02_Product_Requirements.md#31-부모-앱) · [단말 브리지와 Flutter UI](03_Engineering_and_Execution.md#41-android-플랫폼-접근) · [REST 계약](03_Engineering_and_Execution.md#6-rest-api-개괄-계약-v1)

## API를 호출하는 시점

| 시점 | 현재 서버 경로 | 화면에서 사용할 값 |
|---|---|---|
| 부모 앱 세션을 복원할 때 | `GET /v1/me` | 부모 역할과 가족 연결 상태를 확인한다. 이 커밋의 `family`에는 가족 ID만 있다. |
| 부모 홈을 열거나 새로고침 | `GET /v1/children/{childId}/reports/latest?source=live` | `interests`, `situation`, `actions`, `generatedAt`. 결과가 없을 때는 `status`, 기존 결과를 갱신 중이면 `stale`·`refreshStatus`도 읽는다. |
| 관심사 근거 펼치기 | 홈에서 받은 리포트를 재사용하고, 필요한 기간의 `usage`를 조회 | 관심사의 `description`과 `evidenceIds`를 사용한다. `actions`는 리포트 수준의 배열이고 비어 있을 수 있다. |
| 분석에서 앱별 이용시간 조회 | `GET /v1/children/{childId}/usage?from=YYYY-MM-DD&to=YYYY-MM-DD&source=live` | 날짜별 행의 `durationMs`를 분으로 변환해 표시한다. |
| 별도 사용관리 기능의 목표 저장 | `PUT /v1/children/{childId}/usage-goals` | `dailyLimitMs`를 보내고 `enforced: false`이면 화면에는 목표 저장으로 표시한다. |
| 커뮤니티 목록·상세 열기 | `GET /v1/posts?topic=…`, `GET /v1/posts/{postId}` | 현재 서버가 제공하는 글은 `synthetic` 샘플이다. |
| 자녀 단말의 새 집계 도착 | `POST /v1/activity/batches` | 서버가 업로드를 수락하고 리포트 갱신을 예약한다. 부모 홈은 저장된 최신 결과를 조회한다. |

자녀의 리포트와 사용량을 조회하려면 부모의 Bearer 세션, 해당 자녀와의 가족 관계, 유효한 수집 동의가 필요하다. 합성 시연은 `source=synthetic`을 명시해 실사용 결과와 구분한다. 현재는 AI 호출 없이 저장된 규칙 기반 리포트를 조회한다. [실제 등록된 라우트](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/server/internal/api/server.go#L61) · [업로드 후 갱신](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/server/internal/api/activity.go#L206) · [최신 리포트 조회](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/server/internal/api/reports.go#L414)

## 첫 연동에서 맞출 세 가지

현재 개발 중인 Go 서버에는 부모 `/v1/me`의 `children` ID 목록과 `GET /v1/children/{childId}/usage-goals`가 추가되어 있다. 자녀 별칭은 아직 제공하지 않으며, 목표 조회에는 가족 권한과 활성 사용량 동의가 필요하다. 아래 설명은 명시된 커밋 시점의 검증 결과다.

1. **연결된 자녀 찾기.** 부모의 `GET /v1/me`는 가족 ID를 돌려주고, 리포트·사용량의 경로는 자녀 ID를 요구한다. 부모 세션에 허용된 자녀의 ID와 별칭을 `/v1/me`에 포함하면 앱이 다시 열렸을 때도 올바른 자녀를 선택할 수 있다. [현재 내 정보 응답](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/server/internal/api/auth.go#L181)
2. **화면의 예시 데이터 교체.** 현재 Flutter는 `Topic`과 고정 기준 시각을 사용한다. 홈과 분석이 공통으로 읽는 리포트 자료형을 정하고, 예시 데이터와 HTTP 응답을 그 자료형에 맞춘다. 홈을 열 때 최신 리포트를 조회하면 된다. 부모 Android 앱의 기본 매니페스트에는 HTTPS 호출에 필요한 `android.permission.INTERNET`이 선언되어 있다. [부모 홈 예시 데이터](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/app/lib/features/parent_home/design.dart#L26) · [앱 기본 매니페스트](https://github.com/sj03090309/yeongwonthon-icare/blob/511157686ccf110f0b9d92ce30993e28698962fa/app/android/app/src/main/AndroidManifest.xml) · [Flutter 네트워크 권한 안내](https://docs.flutter.dev/cookbook/networking/fetch-data)
3. **빈 추천과 저장된 목표 읽기.** 규칙 기반 리포트에서 `actions`가 비어 있으면 관심사·관측 근거를 우선 표시할 수 있다. 사용 목표를 다음 접속에서도 표시하려면 저장 API와 함께 조회 응답을 정해야 한다. 현재 사용량 조회가 반환하는 값은 날짜별 사용량 행과 데이터 출처다. [규칙 기반 리포트](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/server/internal/api/reports.go#L214) · [사용량·목표 응답](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/server/internal/api/activity.go#L273)

## 로컬에서 확인한 범위

별도 SQLite 데이터베이스와 합성 부모·자녀 계정으로 실제 Go 서버를 실행하고 Dart HTTP 클라이언트에서 호출했다. 게임 90분과 영상 30분을 같은 날짜의 합성 기록으로 업로드한 뒤 부모 조회에서 합계 120분, 관심사 2개, `ready`인 리포트를 받았다. 모델 키를 사용하지 않은 실행에서 `analysisMode=rule_based`, `actions=[]`였고 같은 자녀의 실사용 데이터 조회는 `empty`였다. 사용 목표 저장과 커뮤니티 글 상세도 확인했다. 이 검증은 로컬 서버와 Dart 클라이언트 사이의 통신에 해당한다.

## Android 빌드 확인

Google의 macOS ARM64 명령줄 도구를 설치했다. Flutter에서 Android SDK 플랫폼 36, Build Tools 36.0.0, JDK 21을 정상 인식했다. 앱이 지정한 NDK는 28.2.13676358이다.

부모 앱의 ARM64 릴리스 빌드로 시연용 APK를 만들었다. 최소 Android 10(API 29), 타깃 API 36이며 개발용 인증서의 APK 서명 및 ZIP 정렬을 확인했다. 빌드에서 Cupertino 아이콘 폰트 경고가 한 건 나왔고, 현재 탭에서 사용하는 Material 아이콘과 한글 폰트는 APK에 포함되어 있다. 2026-11-29에는 맥의 Android 16 ARM64 에뮬레이터에서 관심사 먼저 홈과 예시 게시글 전체 화면, 시스템 뒤로가기로 목록 복귀까지 확인했다. API 게시글의 본문·댓글 표시와 새로고침은 모의 HTTP 응답을 사용한 Flutter 위젯 테스트로 확인했다. [실행 화면과 결정 기록](02_Product_Requirements.md#부모-android-화면-결정-기록)

앱 저장소의 루트에서 다음 명령으로 같은 대상을 빌드할 수 있다. 검증에 사용한 버전은 Flutter 3.50.1과 Dart 3.14.0이다. [앱 실행 안내](https://github.com/sj03090309/yeongwonthon-icare/blob/6c707fafa5cb75094ff225118ea0d8e1b5832651/app/README.md)

```sh
cd app
flutter doctor -v
flutter pub get --enforce-lockfile
flutter build apk --release --target-platform=android-arm64
```
