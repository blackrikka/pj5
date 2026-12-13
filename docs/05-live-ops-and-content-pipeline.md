# 05. 라이브 운영과 콘텐츠 파이프라인

> 이 문서의 수치(기간, 인원, 목표치)는 초기 가설이며, Phase 0 측정과 사업팀 확정 후 갱신합니다. [문서 확인] 표시 항목은 실제 문서 확인 후 갱신하세요.

## 5.1 핫 업데이트와 패치 흐름
```
앱 실행 → Config/Version API 조회 {minAppVersion, latestContentVersion, catalogUrl, maintenance}
   ├ appVersion < minAppVersion → 스토어 강제 업데이트
   ├ maintenance → 점검 공지
   └ Addressables.CheckForCatalogUpdates / UpdateCatalogs
        → 필수 그룹 다운로드 크기 계산(GetDownloadSizeAsync) → 사용자 동의(셀룰러 경고)
        → DownloadDependenciesAsync (재시도·이어받기) → 테이블/문자열 리로드 → Login
```
- **코드 핫 업데이트는 하지 않습니다**(HybridCLR, Lua 미사용). 근거: 스토어 정책 위험과 디버깅 복잡도 때문입니다. 버그 수정은 서버 플래그, 테이블, 에셋으로 처리하고, 코드 수정은 스토어 업데이트로 배포합니다. **[위험]** 긴급 클라이언트 로직 버그는 스토어 심사 기간이 걸립니다. 대응: 기능별 킬 스위치 플래그를 의무화합니다.
- 핫 업데이트 대상: Addressables 번들(아트·씬·UI), 테이블 바이너리, 문자열, Wwise 뱅크.
- Addressables 콘텐츠 업데이트 절차: 릴리스 빌드 시 `addressables_content_state.bin`을 아티팩트로 보관 → 패치 빌드는 "Update a Previous Build"로 변경된 번들만 생성. **[문서 확인]** Addressables 2.x의 Check for Content Update Restrictions 동작과 카탈로그 포맷(바이너리/JSON) 옵션.
- 번들 보호: 커스텀 `IResourceProvider`로 오프셋·XOR 경량 난독화를 적용합니다(완전한 보호는 불가하며, 데이터마이닝 지연이 목적).

## 5.2 버전 체계
- 앱 버전: `MAJOR.MINOR.PATCH`(예: 1.2.0). MINOR는 콘텐츠 업데이트(6주 주기), PATCH는 스토어 핫픽스입니다. 빌드 번호는 CI 런 번호로 단조 증가시킵니다.
- 콘텐츠 버전: `{appMinor}.{contentSeq}`(예: 1.2.7). 앱 MINOR 라인 안에서만 호환됩니다.
- 서버 프로토콜 버전: 정수이며, Gateway가 호환 범위(N, N-1)를 허용합니다.
- 테이블 버전: 콘텐츠 버전에 포함되며, 서버 테이블과 클라이언트 테이블 해시를 로그인 시 대조합니다.

## 5.3 CDN
- 오브젝트 스토리지 + CDN(CloudFront 등)을 씁니다. 경로는 `/{platform}/{appMinorLine}/bundles/{hash}.bundle`(불변, 장기 캐시)과 `/{platform}/{appMinorLine}/catalog_{contentVersion}.bin`(짧은 캐시)입니다.
- 배포 순서: 번들 업로드 → 검증 봇 다운로드 테스트 → Version API의 latestContentVersion 전환(원자적 전환). 롤백은 포인터만 되돌리면 됩니다.
- 중국 등 특수 지역 CDN은 별도로 결정합니다(06 미결 사항).

## 5.4 초기 설치 용량 정책
- 스토어 바이너리: **Android AAB 기본 모듈 150MB 이하**(Google Play 기본 모듈 한도 200MB 대비 여유), iOS 200MB 이하, PC 런처 50MB 이하로 둡니다.
- 바이너리에는 Boot, 로그인, 패처 UI, 필수 셰이더, 기본 폰트, 오프닝 영상(저용량)만 넣습니다.
- 첫 실행 필수 다운로드("Core Pack")는 3GB 이하입니다. 공용 에셋, 첫 지역의 튜토리얼 구역, 필수 캐릭터가 들어갑니다.
- 이후 지역 팩, 음성 팩(언어별), 고해상도 텍스처 팩(PC/High)은 선택형이거나 진입 시 백그라운드 다운로드합니다.
- Play Asset Delivery는 쓰지 않습니다(CDN 단일 경로). 근거: iOS·PC와 파이프라인을 통일하기 위해서입니다.

## 5.5 테이블 파이프라인
```
data/*.xlsx ─► TableGen (CI) ─┬─► shared/Game.Shared/Tables/*.g.cs   (MemoryPack 모델, 클라·서버 공통)
  (기획 편집, LFS 락)          ├─► client 번들용 *.bytes  (클라 필요 시트만, 서버 전용 컬럼 제거)
                              ├─► server 배포용 *.bytes (전체 컬럼, 가챠 확률 등 서버 전용 포함)
                              └─► data/export/*.json (리뷰·diff용)
```
- 시트 헤더 규칙: 1행 컬럼명, 2행 타입(`int`, `string`, `ref:Item`, `list<int>`, `enum:Element`), 3행 대상(`C`, `S`, `CS`), 4행 설명입니다.
- `.xlsx`는 diff가 어려우므로 PR 리뷰는 JSON diff로 합니다. 엑셀 동시 편집 충돌은 LFS 락으로 막습니다.
- 서버 전용 데이터(확률, 드롭 가중치)는 클라이언트 번들에 포함하지 않습니다(데이터마이닝 방지).

## 5.6 이벤트와 배너 스케줄링
- `EventSchedule`과 `BannerDef`는 서버 테이블로 관리합니다. 시작·종료 시각은 UTC로 저장하고, 리전 오프셋 규칙을 따로 둡니다.
- 이벤트 에셋은 출시 2주 전 콘텐츠 패치로 미리 배포하고(숨김 상태), 서버 시간에 맞춰 활성화합니다. 클라이언트 시간은 신뢰하지 않습니다.
- GM 툴: 스케줄 조회, 즉시 종료(킬 스위치), 보상 메일 일괄 발송(승인 2인 워크플로).

## 5.7 원격 설정, 피처 플래그, A/B
- Config 서비스에서 로그인 응답으로 플래그 묶음을 내려줍니다. 클라이언트에서는 `IFeatureFlags.IsOn("gacha.newUi")`로 조회합니다.
- 타겟팅: 플랫폼, 앱 버전, 리전, 사용자 해시 버킷(0~999)으로 A/B 실험군을 나눕니다. 실험 할당은 텔레메트리에 기록합니다.
- 기능 모듈별 킬 스위치를 의무화합니다(가챠, 상점, 멀티, 이벤트, 메일).
- 자체 구축을 기본으로 하되 상용(LaunchDarkly 등) 검토는 미결 사항에 넣습니다. 자체 구축 근거는 서버 테이블 배포와 같은 경로를 쓰기 때문입니다.

## 5.8 분석과 텔레메트리
- 클라이언트 SDK는 배치로 모아 HTTPS 전송하고, 서버는 Kafka를 거쳐 BigQuery(또는 ClickHouse. 06 미결)로 보냅니다. 이벤트 스키마는 `shared/Telemetry/*.yaml`에서 코드를 생성합니다.
- 필수 이벤트: `install`, `patch_start/complete/fail`(용량·시간), `login`, `tutorial_step`, `session_start/end`, `quest_start/complete`, `level_up`, `gacha_pull`(서버 측), `purchase`(서버 측), `currency_change`(서버 측), `perf_sample`(FPS 분포, 메모리, 기기, 품질 티어, 1분 간격), `loading_time`(타일, 순간이동), `crash`/`error`(Sentry 연계 ID), `ab_assign`.
- 개인정보: 기기 광고 ID는 동의를 받은 경우에만 수집합니다. iOS ATT 대응이 필요합니다.

## 5.9 크래시 리포팅
- Sentry(Unity SDK)를 씁니다. IL2CPP 심볼과 Android/iOS 네이티브 심볼은 CI에서 업로드합니다. 릴리스 태그는 앱 버전 + 콘텐츠 버전입니다.
- 목표: 크래시 없는 세션 비율 99.8% 이상, ANR 0.47% 미만(Google Play 기준. **[문서 확인]** 최신 임계값).

## 5.10 빌드 파이프라인과 CI/CD
- **GitHub Actions + game-ci(unity-builder) + self-hosted 러너**로 결정합니다. 러너는 Windows(PC), macOS(iOS), Linux(Android, 테스트)이며, Library 캐시 볼륨을 영구 보존합니다. 근거: 모노레포와 같은 곳에서 동작하고, Unity Cloud Build(Unity Build Automation)보다 대규모 프로젝트의 캐시와 비용을 통제하기 쉽습니다.
- Unity Accelerator(에셋 임포트 캐시)를 사내에 두고 개발자와 CI가 공유합니다.
- 파이프라인 단계: PR(컴파일, 테스트, 린트) → main 야간 빌드(전 플랫폼, Development) → `release/*` 브랜치 빌드(Release, 심볼 업로드, Addressables 빌드, 콘텐츠 상태 파일 보관) → 스테이징 CDN 배포 → QA 승인 → 프로덕션 배포(수동 승인 게이트).
- 서버: GitHub Actions에서 테스트 → 컨테이너 이미지 → 스테이징 자동 배포 → 프로덕션은 Argo CD로 승인 후 배포합니다.
- Unity 라이선스: CI용 Pro/Enterprise 시트가 필요합니다. 라이선스 활성화 방식은 **[문서 확인]**(game-ci 문서와 Unity 라이선싱 정책).

## 5.11 QA와 테스트 전략
- 단위: Shared/Core의 xUnit과 EditMode 테스트(공식, 천장 로직, 테이블 검증). Shared 커버리지 목표는 80% 이상입니다.
- 통합: PlayMode 테스트(상태 머신 전환, 스트리밍 순회 씬), 서버 통합 테스트(Testcontainers로 Postgres와 Redis).
- 봇: `tools/BotClient`(Shared 프로토콜 재사용)로 로그인, 가챠, 퀘스트 시나리오 부하 테스트를 합니다(동시 1만 봇).
- 성능: 고정 카메라 경로 자동 플레이로 Performance Testing 패키지 메트릭을 수집해 야간 대시보드에 올리고, 회귀가 10% 넘으면 알립니다. 실기기 팜(사내 기기 랙 + Firebase Test Lab/AWS Device Farm)을 씁니다.
- 수동 QA: 릴리스 체크리스트, 결제 샌드박스 테스트, 로컬라이제이션 LQA, 컴플라이언스 체크(확률 공시 일치 여부).

## 5.12 스토어 릴리스 흐름
- iOS: TestFlight(내부 → 외부) → 심사(여유 1주) → 단계적 출시(Phased Release 7일).
- Android: Play Console 내부 테스트 → 비공개 → 프로덕션 단계적 출시(1% → 10% → 50% → 100%, 크래시 지표 게이트).
- PC: **자체 런처**(Windows, 차등 패치)를 1차 경로로 합니다. Steam/Epic 동시 출시는 미결 사항입니다.
- 출시 당일 순서: 서버 점검 → 서버 배포 → 콘텐츠 CDN 전환 → 스토어 출시 활성화 → minAppVersion 상향 → 점검 해제.
