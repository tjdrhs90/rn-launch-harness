# RN Launch Harness

React Native 모바일 앱을 아이디어부터 스토어 출시까지 자동화하는 Claude Code 플러그인.

## Architecture

Anthropic의 [Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) 원칙 기반:

- **Generator-Evaluator 분리**: 빌드하는 에이전트와 평가하는 에이전트를 분리
- **Agent subprocess per phase**: 각 Phase는 독립 에이전트로 실행 (컨텍스트 리셋)
- **파일 기반 핸드오프**: 에이전트 간 통신은 `docs/harness/` 파일로 수행
- **Hard Threshold**: 주관적 판단을 구체적 PASS/FAIL 기준으로 변환
- **Contract Negotiation**: 빌드 전 Generator↔Evaluator 완료 기준 합의

## Pipeline

```
/rn-harness "앱 아이디어" → Research → Plan → Design → Contract → Build → QA → AdMob → Accept(사용자 승인) → Build → Screenshots → Submit
```

## Key Directories

- `skills/` — 각 Phase의 SKILL.md 정의
- `hooks/` — 레이트 리밋 자동 재개 스크립트
- 파이프라인 산출물 — **런별 격리**: Phase 1~4는 유니크한 `.rn-harness/<run-id>/`에 스테이징, Phase 5에서 최상위 `<app-slug>/`로 졸업하며 `docs/harness/`를 그 안으로 이동 (같은 폴더에서 여러 런 동시 실행 시 충돌 방지)

## Hard Gates

- TypeScript 에러 0개
- ESLint 에러 0개
- `any` 타입 사용 0개
- 스텁 구현 = FAIL
- 콘솔 에러 = FAIL
- SafeAreaView 미사용 = FAIL
- 화면 전환 시 PanResponder/JS 커스텀 흉내 = FAIL (반드시 `@react-navigation/native-stack` + `react-native-screens` 순정 네이티브 스택 사용)
- 임의의 커스텀 뒤로가기 헤더 바 남발 및 '(tabs)', '취소' 등 오표기 = FAIL (순정 네이티브 스택 헤더 우선, 루트 Stack 및 각 Screen에 `headerBackButtonDisplayMode: 'minimal'`, `headerBackTitle: ''`, `(tabs)` 스크린에 `title: ''` 설정 필수)
- 바이너리 언어 설정 누락 = FAIL — prebuild 된 `Info.plist` 의 `CFBundleLocalizations` 에 앱이 지원하는 모든 언어(한국어 전용이면 `["ko"]`)와 `CFBundleDevelopmentRegion` 이 있어야 하고, 다국어 앱은 `expo.locales`·`CFBundleAllowMixedLocalizations` 와 언어별 번역 사전 키 100% 까지. 빠지면 App Store 에 "English" 만 표시된다
- 읽기 실패를 빈 데이터로 다뤄 저장된 내용을 덮어씀 = FAIL (계약 DF-2, `safeStorage` 사용)
- 하단 배너가 뜨면서 화면이 밀림 = FAIL (높이를 미리 비움)
- 가로 분할 버튼 내 텍스트 오버플로우/잘림 방지(`adjustsFontSizeToFit`, `numberOfLines={1}`) 미적용 = FAIL

## Store Submission

### iOS (완전 자동)
- App Store Connect API (JWT 인증)
- Bundle ID 등록 → 앱 생성 → 메타데이터 → 스크린샷 → 빌드 → 연령 등급 → 심사 제출
- **첫 빌드 내부 테스터 자동화**: `POST /v1/betaGroups` 시 반드시 `isInternalGroup: true` 지정 후 개발자 계정 연결 → 빌드 처리 완료 즉시 심사 없이 TestFlight 배포
- 심사 제출은 `reviewSubmissions` **3-call 플로우**. `appStoreVersionSubmissions` CREATE 는
  폐기됨(403)
- 메타데이터는 `WAITING_FOR_REVIEW`·`IN_REVIEW` 까지 수정 가능, `READY_FOR_SALE` 에서 잠김

### Android (일부 수동)
- Google Play Developer API (Service Account)
- 수동 필요: 앱 생성, IARC 콘텐츠 등급, 데이터 안전 섹션, **내부 테스트 테스터 이메일 목록 연결 (1회 필수 — API는 내부 트랙 테스터 지정 거부함)**
- 수동 완료 후 AskUserQuestion으로 재개 → AAB 업로드 → 릴리즈

### AdMob (수동 생성 → 자동 통합)
- 광고 단위는 AdMob 콘솔에서 수동 생성 (API 미지원)
- 파이프라인이 필요한 광고 단위 목록을 안내
- 사용자가 Ad Unit ID 입력 → 코드에 자동 삽입
- **연령 등급의 `advertising` 을 반드시 Yes 로** — 배너만 있어도 해당. 누락 시 Apple 자동
  분석이 사람 심사 전에 반려한다

### 제출 전 필수 점검

리젝을 실제로 부른 것들. 자세한 내용은 `docs/store-gotchas.md`.

- **Expo 는 의존성에 있으면 config plugin 을 자동 적용한다** — `plugins` 배열에 없어도.
  `expo-image-picker`/`expo-camera` 의 기본 마이크 문구가 그대로 나가 5.1.1 반려를 부른다.
  `plugins` 가 아니라 prebuild 로 생성된 `Info.plist` 를 봐야 한다
- 도달할 수 없는 기능의 권한은 넣지 않는다
- 반려되면 **App Store Connect 심사 스레드(Resolution Center)에 먼저 답장**하고 나서 새 빌드 업로드·메타데이터 수정을 한다 — 업로드하면 답장 창이 잠길 수 있다
- 첫 Android 프로덕션 출시는 비공개 테스트를 먼저 검토에 보내고 **곧바로 관리형 게시를 켠다**(첫 게시엔 못 켜고, 내부 테스트는 대상이 아니다)
- Play 에서 반려된 앱은 API 커밋이 `changesNotSentForReview` 로만 남는다 — 콘솔 게시 개요에서 사람이 '검토를 위해 변경사항 전송'을 눌러야 한다
- Android 는 **병합된 매니페스트**를 본다 — 의존성이 밀어 넣은 `FOREGROUND_SERVICE_*` 등은
  Play Console 별도 선언 대상이고, 선언에는 데모 영상이 필수다
