# 01. 프로젝트 구조와 규칙

> 이 문서의 수치와 결정은 초기 가설이며, Phase 0 측정 후 확정합니다. [문서 확인] 표시 항목은 실제 Unity·패키지 문서 확인 후 갱신하세요.

## 1.1 리포지토리 레이아웃 (모노레포)
```
pj5/
├─ client/                 # Unity 프로젝트 루트 (Assets/, Packages/, ProjectSettings/)
├─ server/                 # .NET 솔루션 (services/, libs/, tests/, deploy/)
├─ shared/                 # 클라·서버 공용 순수 C# (프로토콜, 공식, 테이블 스키마)
│   ├─ Proto/              # .proto 원본
│   └─ Game.Shared/        # .csproj + package.json (Unity 로컬 패키지 겸용)
├─ tools/                  # TableGen, HLOD 베이커, 빌드 스크립트, 봇 클라이언트
├─ data/                   # 기획 테이블 원본(.xlsx), 내보낸 JSON(diff 리뷰용)
├─ art-source/             # 아트 원본(PSD/PNG), AI 생성 원본, 프롬프트 템플릿 (LFS, 락)
├─ docs/
└─ .github/                # workflows/, CODEOWNERS, PR 템플릿
```
- `shared/` 추가 근거: 데미지 공식·프로토콜·테이블 모델을 클라·서버가 한 소스로 컴파일해야 검증 로직이 어긋나지 않습니다. Unity에서는 `Packages/manifest.json`에 `"com.pj5.shared": "file:../../shared/Game.Shared"`로 참조합니다.
- `shared/`에는 `UnityEngine` 참조를 금지하고 C# 9 이하 문법만 씁니다. Unity가 지원하는 언어 버전에 맞추기 위해서입니다. **[문서 확인]** 사용 중인 Unity 버전이 지원하는 C# 버전.

## 1.2 Unity 버전과 패키지
| 항목 | 결정 | 근거 |
|---|---|---|
| Unity | **Unity 6.3 LTS (6000.3.x)**, 마이너 버전은 분기마다 팀 합의로 올림 | 가장 최신 LTS이며 GPU Resident Drawer·APV가 성숙. **[문서 확인]** 최신 LTS 패치 |
| 렌더 | URP (Forward+) | GPU Resident Drawer·GPU 오클루전 컬링의 전제 조건 |
| 에셋 | Addressables 2.x | 핫 업데이트·스트리밍의 표준 경로 |
| 입력 | Input System 1.x | 모바일·패드·키마우스를 하나의 액션 맵으로 처리 |
| 카메라 | Cinemachine 3.x | 3.x는 API가 크게 바뀌었으므로(네임스페이스 `Unity.Cinemachine`) 2.x 예제를 쓰지 말 것 |
| 연출 | Timeline | 컷신과 스킬 연출 프리뷰 |
| 비동기 | UniTask (Cysharp, OpenUPM) | 할당 없는 async, PlayerLoop 연동 |
| DI | **VContainer** | Zenject보다 빠르고 할당이 적으며 IL2CPP 친화적. 현재도 유지보수 중 |
| 메시징 | MessagePipe (Cysharp) | VContainer와 통합된 Pub/Sub |
| 직렬화 | MemoryPack (테이블·세이브), Google.Protobuf (네트워크) | 소스 생성기 기반이라 IL2CPP에서 안전 |
| 고성능 | Burst, Collections, Mathematics, Jobs | 하이브리드 ECS 정책(02문서) |
| 텍스트 | TextMeshPro (Unity 6에서는 uGUI 패키지에 통합) | |
| 테스트 | Unity Test Framework, Performance Testing | |
| 오디오 | Wwise | 대규모 인터랙티브 사운드의 업계 표준. **[위험]** 라이선스 비용(06문서 미결 사항) |
| 크래시 | Sentry Unity SDK | 모바일과 PC 네이티브 크래시를 한 곳에서 수집 |

## 1.3 Assets 폴더 (기능 단위)
```
Assets/
├─ _Project/
│  ├─ Runtime/
│  │  ├─ Core/            # Game.Core.asmdef  (순수 C#, noEngineReferences=true)
│  │  ├─ Infra/           # Game.Infra.asmdef (Network, Assets, Storage, Platform, Logging)
│  │  ├─ Data/            # Game.Data.asmdef  (TableGen 생성 코드, 손으로 수정 금지)
│  │  ├─ Gameplay/        # Game.Gameplay.asmdef
│  │  │   ├─ Combat/ Character/ World/ Quest/ Gacha/ Inventory/
│  │  ├─ Presentation/    # Game.Presentation.asmdef (UI/, Camera/, VFX/, Audio/)
│  │  └─ App/             # Game.App.asmdef (LifetimeScope, 부트, 상태 머신)
│  ├─ Editor/             # Game.Editor.asmdef (툴, 임포터, 검증기)
│  └─ Tests/ EditMode/ PlayMode/
├─ Art/                   # Characters/<CharId>/, Environment/<Region>/, VFX/, UI/
├─ Audio/                 # Wwise 생성 사운드뱅크 (SoundBanks는 CI에서 생성)
├─ Scenes/                # Boot.unity, Login, World/<Region>/...
├─ AddressableAssetsData/
└─ ThirdParty/            # 외부 에셋 격리. 원본 수정 금지, 패치는 래퍼로
```
- 규칙: 기능 폴더 안에 `Scripts/Prefabs/Art`를 섞지 않습니다. 코드는 `_Project/Runtime`, 아트는 `Art/`로 나눕니다. 아트와 코드의 소유권이 달라 CODEOWNERS 적용이 쉬워지기 때문입니다.

## 1.4 asmdef 계층과 의존 방향
```
        ┌──────────── Game.App (Composition Root) ───────────┐
        │                                                     │
   Game.Presentation ───────►  Game.Gameplay  ◄──── Game.Infra
        │                         │                    │
        └────────► Game.Data ◄────┘                    │
                       │                               │
                       ▼                               ▼
                   Game.Core  ◄──────── Game.Shared (shared/)
```
- 허용되는 방향은 화살표 방향뿐입니다. 순환 참조와 역방향 참조는 금지합니다.
- `Gameplay`는 `Infra`를 직접 참조하지 않습니다. `Core`에 정의된 인터페이스(`INetworkClient`, `IAssetLoader`, `IClock`)에 의존하고, 구현체는 `App`에서 바인딩합니다.
- `Presentation`은 `Gameplay`의 상태를 읽기만 하며, 변경은 커맨드나 이벤트로 요청합니다.
- `Core`와 `Shared`는 `noEngineReferences: true`로 둡니다. 서버 재사용과 빠른 EditMode 테스트가 가능해집니다.
- CI에서 asmdef 참조 그래프 검증 스크립트를 실행해, 금지된 참조가 들어간 PR은 실패시킵니다.

## 1.5 네이밍 규칙
- C#: 타입·메서드·프로퍼티는 PascalCase, private 필드는 `_camelCase`, 인터페이스는 `I` 접두사, 비동기 메서드는 `Async` 접미사(UniTask 반환), 네임스페이스는 asmdef 이름과 같게(`Game.Gameplay.Combat`).
- 에셋 접두사: `SM_`(스태틱 메시), `SK_`(스킨드 메시), `T_`(텍스처, 접미사 `_D/_N/_M/_E`), `M_`(머티리얼), `MI_`(머티리얼 변형), `A_`(애니메이션), `AC_`(애니메이터 컨트롤러), `P_`(프리팹), `VFX_`, `UI_`, `SFX_`, `TL_`(타임라인), `SO_`(ScriptableObject).
- 캐릭터 ID: `C{4자리}`(예: `C1001`). 폴더는 `Art/Characters/C1001_Name/`.
- 월드 씬: `W_{Region}_{X}_{Y}_{Layer}`(예: `W_R01_012_034_Static`).
- Addressables 주소는 경로 대신 키 규칙을 씁니다: `char/C1001/model`, `ui/window/Inventory`.

## 1.6 씬 전략
- 빌드 설정에는 **`Boot.unity` 하나만** 넣습니다. 나머지 씬은 모두 Addressable 씬입니다.
- `Boot`: DI 루트 생성, 로깅·크래시 초기화, 버전 게이트·패치 단계까지 담당합니다. 아트 에셋은 넣지 않습니다.
- `Login`, `World_Persistent`(조명 설정, 하늘, 시간대, 플레이어 루트, 월드 스트리밍 매니저)는 Additive로 로드합니다.
- 월드 타일은 **타일 하나당 레이어별 Additive 씬**으로 만듭니다: `_Terrain`, `_Static`, `_Props`, `_Gameplay`(스폰·트리거·퀘스트 마커). 근거: 여러 사람이 같은 타일의 다른 레이어를 동시에 편집할 수 있고 LFS 락 충돌이 최소화됩니다.
- **[위험]** 씬 활성화 시점의 메인 스레드 스파이크(Awake와 통합 단계). 대응: 타일 씬의 MonoBehaviour 수를 제한하고, 활성화를 프레임당 하나로 제한하며, `Application.backgroundLoadingPriority`를 조정합니다(03문서).

## 1.7 Git, LFS 정책
- `.gitattributes`
  - LFS 대상: `*.png *.tga *.psd *.exr *.hdr *.fbx *.blend *.wav *.ogg *.mp4 *.ttf *.otf *.asset(바이너리일 때) *.bank *.bnk *.wem *.xlsx *.so *.dll *.a`
  - lockable 지정: `*.unity *.prefab`은 텍스트로 두되 `lockable` 속성을 붙이고, `*.psd *.fbx *.xlsx`도 lockable로 지정합니다.
  - Unity YAML: `*.unity *.prefab *.asset *.mat *.anim *.controller merge=unityyamlmerge eol=lf`. UnityYAMLMerge(Smart Merge) 드라이버 설정 방법은 문서에 적어 둡니다.
- Unity 설정: Asset Serialization은 **Force Text**, Version Control은 **Visible Meta Files**.
- `.gitignore`: `client/[Ll]ibrary/ [Tt]emp/ [Oo]bj/ [Bb]uild*/ [Ll]ogs/ UserSettings/ *.csproj *.sln(Unity 생성분) ServerData/ AddressableAssetsData/*/addressables_content_state.bin(로컬)`, `server/**/bin obj`, `.vs .idea`.
- `addressables_content_state.bin`은 릴리스마다 CI 아티팩트 저장소에 보관합니다(05문서). Git에는 커밋하지 않습니다.
- **[위험]** 아트 데이터가 TB 단위로 커지면 Git LFS의 성능과 비용이 한계에 부딪힙니다. 대응: Phase 0에서 LFS 호스팅(GitHub LFS 또는 자체 LFS 서버) 비용을 측정하고, 알파 이전에 원본 아트(psd, 고폴리 등)를 별도 저장소로 분리할지 결정합니다.

## 1.8 브랜치, 리뷰, CI 기본
- 브랜치는 **트렁크 기반**입니다. `main`은 항상 빌드 가능해야 하고, `feature/<jira>-<desc>` 브랜치는 3일 이내에 머지합니다. 릴리스마다 `release/x.y` 브랜치를 자르고, 핫픽스는 `hotfix/x.y.z`에서 작업해 `main`에 체리픽합니다.
- PR 규칙: 승인 1명 이상, CODEOWNERS 경로 소유자 승인 필수, 스쿼시 머지, PR 템플릿에 성능 영향과 테이블 변경 여부를 체크하게 합니다.
- PR CI 항목: (1) Unity 컴파일과 EditMode 테스트(game-ci, self-hosted), (2) asmdef 의존 규칙 검증, (3) 테이블 검증(TableGen `--validate`), (4) 서버 빌드와 xUnit, (5) 에셋 임포트 규칙 린트(텍스처 크기·압축 포맷·네이밍).
- 야간 CI: 플랫폼별 전체 빌드(Android, iOS, Windows), PlayMode 테스트, 성능 씬 자동 캡처.
