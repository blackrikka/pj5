# 02. 클라이언트 아키텍처

> 이 문서의 수치와 결정은 초기 가설이며, Phase 0 측정 후 확정합니다. [문서 확인] 표시 항목은 실제 Unity·패키지 문서 확인 후 갱신하세요.

## 2.1 계층
```
┌──────────────────────────────────────────────────────────┐
│ Presentation : UI(MVP), Camera, VFX, Audio, Input 바인딩  │
├──────────────────────────────────────────────────────────┤
│ Gameplay     : Combat, Character, World, Quest, Gacha 등   │
│                (모델·시스템, 테이블 데이터 기반)          │
├──────────────────────────────────────────────────────────┤
│ Core         : 인터페이스, 이벤트, 상태 머신, 수학, 공용 타입 │
├──────────────────────────────────────────────────────────┤
│ Infra        : Network(TCP+Protobuf), AssetLoader(Addr.),  │
│                Storage, Platform SDK, Logging, Telemetry  │
└──────────────────────────────────────────────────────────┘
          App(LifetimeScope) 계층이 전부를 조립
```

## 2.2 DI (VContainer)
- `RootLifetimeScope`(Boot에서 생성, `DontDestroyOnLoad`)에는 로깅, 설정, 네트워크, 에셋 로더, 테이블, 세이브, 텔레메트리, MessagePipe를 둡니다.
- `SessionLifetimeScope`는 로그인 이후에 생성되며 플레이어 데이터 모델과 서버 동기화를 담당합니다.
- `WorldLifetimeScope`는 월드에 진입할 때 생성되며 스트리밍, 전투, 퀘스트 런타임, 카메라를 담당합니다.
- 스코프를 벗어나면 전부 Dispose되므로 씬 전환 때 정적 상태가 남지 않습니다. 정적 싱글톤은 금지합니다(로깅의 정적 퍼사드만 예외).
- 게임 로직의 틱은 MonoBehaviour `Update` 대신 VContainer의 `ITickable`/`IFixedTickable`/`ILateTickable` 엔트리 포인트로 받습니다.

## 2.3 게임 루프와 앱 상태 머신
```
[Boot] ─► [VersionCheck] ─► [Patch/Download] ─► [Login] ─► [Lobby*] ─► [WorldLoading] ─► [World]
   │            │ 강제 업데이트 시 스토어로        │ 실패/킥 시 ◄──────────────────────────┘
   └ 크래시/로그 초기화          │                 └─► [Maintenance]
* Lobby: 별도 씬 없이 World_Persistent 위의 메뉴 상태로 처리 가능 (Genshin식 즉시 월드 진입)
```
- 결정: 로비 씬은 따로 두지 않습니다. 로그인 후 곧바로 마지막 위치의 월드로 진입하고, 메뉴는 UI 오버레이로 띄웁니다. 오픈월드 몰입과 로딩 최소화를 위해서입니다.
- `IAppState`는 `EnterAsync(CancellationToken)`, `ExitAsync`, `Tick`을 갖고, `AppStateMachine`이 전환과 예외 처리를 맡습니다. 예외가 나면 `ErrorState`로 보내 재시도나 타이틀 복귀를 처리합니다.
- 월드 안의 게임플레이 상태(탐험·전투·대화·컷신·UI 모달)는 별도의 `WorldModeStack`으로 관리합니다. 스택 구조여서 컷신 도중 일시정지 메뉴를 겹쳐 띄울 수 있습니다.

## 2.4 ECS와 OOP: 하이브리드로 결정
- **기본은 OOP(MonoBehaviour + 순수 C# 시스템)이고, 대량 처리 구간만 Burst/Jobs 데이터 지향**으로 작성합니다. Entities(DOTS) 패키지는 쓰지 않습니다.
- 근거: 플레이어블 캐릭터와 보스는 개수가 적고 연출 의존도가 높아(애니메이터, 타임라인, Cinemachine) GameObject 생태계가 유리합니다. 한편 투사체, 군집 몬스터 AI 틱, 식생 컬링, 히트 쿼리는 수가 많아 Burst의 이득이 큽니다. Entities를 쓰면 애니메이션과 툴링 비용이 과도해집니다.
- Burst/Jobs 적용 대상: 투사체 시뮬레이션(NativeArray SoA), 원거리 몬스터의 LOD AI 틱, 히트 판정 배치(`OverlapSphereCommand`/`SpherecastCommand` 등 배치 쿼리. **[문서 확인]** Unity 6에서 제공하는 배치 쿼리 종류), 식생과 HLOD 컬링, 스트리밍 거리 계산.

## 2.5 전투 시스템
- **데이터 정의**: 스킬은 `SkillDef`(테이블: 수치, 쿨다운, 코스트, 태그)와 `SkillTimelineAsset`(SO: 프레임 단위 이벤트 트랙)으로 나눕니다. 이벤트 종류는 HitboxSpawn, ApplyBuff, SpawnProjectile, PlayVFX/SFX, CameraShake, Cancelable window, i-frame, RootMotion 구간입니다.
- **실행**: `SkillRunner`가 30Hz 고정 로직 틱으로 타임라인 이벤트를 소비합니다. 렌더 프레임과 분리하는 이유는 서버 검증 시 결정적으로 재현하기 위해서입니다. 애니메이션은 Playables 기반 `AnimationController`가 재생하고, 로직 틱과의 정합은 정규화 시간으로 맞춥니다.
- **히트 판정**: 물리 콜리전 이벤트는 쓰지 않고, 로직 틱마다 **쿼리 기반**(캡슐·구·박스 오버랩, 전용 `Hurtbox` 레이어)으로 판정합니다. 같은 스킬 인스턴스가 같은 대상을 다시 때리지 않도록 HitRegistry로 중복 히트를 막습니다. 히트스톱과 경직은 Presentation에서 처리합니다.
- **버프/상태이상**: `StatusDef`(테이블) 항목은 스택 규칙(갱신·중첩·독립), 지속시간, 틱 간격, 태그(원소 반응용), 수정자 목록입니다. 스탯은 `StatBlock`(기본값 + 가산 + 승산 + 최종 레이어)으로 계산하고, dirty 플래그 방식으로 재계산합니다.
- **원소 반응**: 태그 조합 테이블(`ReactionDef`)로 정의하고 코드 분기는 쓰지 않습니다.
- **데미지 공식**: `shared/Game.Shared/Combat/DamageFormula.cs`에 두고, 클라이언트와 서버 검증기가 같은 코드를 씁니다.
- **AI**: 비헤이비어 트리는 자체 경량 구현으로 하고 노드는 데이터(SO)로 정의합니다. 원거리나 화면 밖에 있는 몬스터는 틱 빈도를 낮춥니다(LOD AI).

## 2.6 캐릭터, 장비, 가챠 데이터 모델
```
CharacterDef(테이블)  ── id, rarity, element, weaponType, baseStats curve, skills[], constellation[]
CharacterState(서버)  ── charId, level, exp, ascension, talentLv[3], constellation, equip{weapon, artifacts[5]}
WeaponDef / WeaponState ── refine, level, ascension
ArtifactDef / ArtifactState ── setId, slot, mainStat, subStats[≤4], level
BannerDef(서버 테이블) ── id, type, start/end, featured[], rateTableId, pityRuleId
```
- 소유 데이터의 정본은 언제나 서버입니다. 클라이언트는 서버 상태의 캐시와 낙관적 UI만 갖습니다.
- 장비 수치 계산(최종 스탯)은 Shared 코드로 클라이언트와 서버가 동일하게 계산합니다.

## 2.7 UI 프레임워크
- **런타임 UI는 uGUI + TextMeshPro, 패턴은 MVP**로 합니다. UI Toolkit은 에디터 툴에만 씁니다. 근거: 셰이더 이펙트, 파티클 혼합, 애니메이션 툴링, 모바일 실적 모두 uGUI가 앞섭니다.
- `UIManager`는 레이어(HUD, Window, Popup, System, Toast)와 윈도우 스택을 관리하며, 윈도우 프리팹은 Addressables로 지연 로드하고 LRU 캐시에 둡니다.
- 캔버스는 정적·동적 요소를 분리해 리빌드 비용을 최소화합니다. 아틀라스는 Sprite Atlas v2를 씁니다.
- 바인딩은 `ReactiveProperty`(R3 등) 대신 단순 이벤트와 명시적 Refresh로 처리합니다. 디버깅이 쉽기 때문입니다.

## 2.8 입력, 카메라, 오디오
- 입력: Input System 액션 맵을 `Gameplay`, `UI`, `Cutscene`으로 나눕니다. 모바일은 On-Screen Stick/Button 컴포넌트를 쓰고 조이스틱 동작은 자체 확장합니다. 리바인딩 결과는 로컬에 저장합니다.
- 카메라: Cinemachine 3의 `CinemachineCamera`와 OrbitalFollow를 쓰고, 탐험·전투·조준·대화·스킬 연출 카메라는 우선순위로 블렌딩합니다. 벽 충돌은 Deoccluder로 처리합니다. **[문서 확인]** Cinemachine 3 컴포넌트 이름.
- 오디오: Wwise입니다. 사운드뱅크는 Addressables와 별도로 CDN에서 배포하며, 지역(region) 진입 시 해당 뱅크를 로드합니다. 음성은 언어별 뱅크로 선택 다운로드합니다.

## 2.9 로컬라이제이션
- **자체 문자열 테이블(TableGen 파이프라인)**을 씁니다. 키는 `UI_Inventory_Title` 형식이고, 언어별 MemoryPack 바이너리를 핫 업데이트 대상으로 둡니다. 근거: 기획 테이블과 같은 파이프라인에서 검수·핫픽스할 수 있습니다.
- 폰트는 TMP Font Asset 폴백 체인(라틴 → 한국어 → 일본어 → 간체/번체)으로 구성하고, CJK는 Dynamic SDF와 빈도 높은 글자 사전 베이크를 함께 씁니다. **[위험]** CJK 동적 폰트가 메모리를 많이 먹으므로 언어별 폰트 번들을 분리합니다.
- 1차 언어는 한국어, 영어, 일본어, 중국어 간체·번체입니다(06문서 미결 사항).

## 2.10 세이브와 캐시
- 진행 데이터는 전부 서버에 저장하고, 클라이언트 로컬에는 설정·키 바인딩·그래픽 옵션(JSON, `Application.persistentDataPath`)과 테이블·번들 캐시만 둡니다.
- 오프라인 플레이는 지원하지 않습니다. 네트워크가 끊기면 재접속을 시도하며, 짧은 단절에서는 월드 플레이를 계속하고 서버 의존 행동(보상 수령 등)만 큐에 쌓습니다.

## 2.11 테이블 파이프라인 (클라이언트 측)
- `data/*.xlsx` → `tools/TableGen`(.NET 콘솔) 순서로 처리합니다. TableGen은 (a) `shared/Game.Shared/Tables/*.g.cs`(MemoryPack 모델), (b) `.bytes` 바이너리, (c) 리뷰용 JSON을 생성합니다.
- 클라이언트는 `ITableProvider`로 읽습니다. 로딩은 부팅 패치 단계에서 끝나며, 이후 조회는 읽기 전용 Dictionary/배열로 합니다.
- 검증 단계에서 외래키, 범위, 필수값, 열거형을 검사하고, 실패하면 CI도 실패시킵니다.

## 2.12 오류 처리와 로깅
- `Game.Core.Logging.ILog`는 ZLogger 스타일의 구조화 로그로, 카테고리와 레벨을 갖습니다. 릴리스 빌드에서는 Debug 레벨 호출을 조건부 컴파일(`[Conditional]`)로 제거합니다.
- 예외 정책: 비동기 경계마다 `try/catch`로 감싸 `ErrorState` 또는 토스트로 보내고, `UniTaskScheduler.UnobservedTaskException` 및 `Application.logMessageReceived`를 Sentry로 전달합니다.
- 네트워크 오류는 코드 체계로 분류합니다(Retryable, Fatal, Kick, Maintenance). 사용자에게 보이는 메시지는 로컬라이즈된 테이블에서 가져옵니다.
