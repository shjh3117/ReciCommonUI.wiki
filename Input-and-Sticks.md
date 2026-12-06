# 1. 입력 라우팅 · 아날로그 스틱 · Screen Input

CommonUI는 화면 안 입력을 **포커스된 위젯 하나**에만 전달합니다. Reci는 그 앞에 경량 입력 전처리기를 두고 **열린 팝업 → 스크린 입력 → 포커스된 Reci 컨트롤 → CommonUI/Slate 기본 경로** 순으로 입력을 한 곳에만 정확히 보냅니다.

---

## 기능 ↔ 코드 매핑

| 기능 | 핵심 클래스 / 함수 | 구현 파일 | 자동화 테스트 |
| --- | --- | --- | --- |
| **입력 라우팅 코디네이터** | `FReciInputFocusCoordinator`, `FReciFocusSnapshotProcessor`, `FReciInputFocusProcessor`, `SetEventTimeResolver` | [`ReciInputFocusCoordinator.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Interaction/ReciInputFocusCoordinator.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciInputFocusCoordinator.cpp) | [`ReciInputRoutingTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciInputRoutingTest.cpp) · [`ReciInstallOnDemandTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciInstallOnDemandTest.cpp) |
| **키 라우팅 & 선점 키 계산** | 키 소비/반복 차단, 힌트용 `Left-out keys` 판정 | [`ReciKeyRouting.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciKeyRouting.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciKeyRouting.cpp) | [`ReciKeyRoutingTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciKeyRoutingTest.cpp) · [`ReciEventTimeResolverTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciEventTimeResolverTest.cpp) |
| **라우팅 환경 판정** | `Menu`/`All`/`Game` Input Mode, Active Root, `Is Modal`, Raw Input(Text/KeySelector) 체크 | [`ReciRoutingEnvironment.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciRoutingEnvironment.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciRoutingEnvironment.cpp) | [`ReciInputRoutingTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciInputRoutingTest.cpp) |
| **Enhanced Input 내비게이션 & 스틱 주축** | `UReciUIInputData`, `UReciEnhancedInputNavigationSubsystem`, `FReciEnhancedInputNavigationConfig` (`Stick Dominant Axis`) | [`ReciUIInputData.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Settings/ReciUIInputData.h) · [`ReciEnhancedInputNavigationSubsystem.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Navigation/ReciEnhancedInputNavigationSubsystem.cpp) · [`ReciEnhancedInputNavigationConfig.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Navigation/ReciEnhancedInputNavigationConfig.cpp) | [`ReciNavigationConfigTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciNavigationConfigTest.cpp) · [`ReciStickRoutingTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciStickRoutingTest.cpp) |
| **Screen Input & Raw 키 캡처** | `IReciScreenInput`, `RegisterScreenInput`, `UnregisterScreenInput`, `CheckScreenReachability`, `IsKeyMappedToAction` | [`ReciScreenInput.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Input/ReciScreenInput.h) · [`ReciScreenInputMapping.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Input/ReciScreenInputMapping.cpp) · [`ReciScreenInputReports.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Input/ReciScreenInputReports.cpp) · [`ReciCommonUIBlueprintLibrary.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/ReciCommonUIBlueprintLibrary.cpp) | [`ReciScreenInputTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciScreenInputTest.cpp) |
| **프로젝트 설정** | `UReciCommonUISettings` (`bTabNavigation`, `bStickDominantAxis`, `DefaultMotionScale`) | [`ReciCommonUISettings.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Settings/ReciCommonUISettings.h) · [`ReciUIInputDataAccess.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Settings/ReciUIInputDataAccess.cpp) | [`ReciNavigationConfigTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciNavigationConfigTest.cpp) |

---

## 코드가 실제로 돌아가는 흐름

### 1. 두 개의 Preprocessor 버킷 배치
`ReciInputFocusCoordinator.cpp`는 `FCommonInputPreprocessor`(`PreGame`)를 감싸도록 전처리기 2개를 배치합니다:

1. **`FReciFocusSnapshotProcessor`** (`PreGame`, Priority 0): `FCommonInputPreprocessor`가 입력 장치를 전환하기 **직전**의 포커스를 스냅샷합니다. 이 덕분에 장치 전환으로 포커스가 이동한 첫 키 입력이 의도치 않게 버튼을 눌러버리는 사고를 차단합니다.
2. **`FReciInputFocusProcessor`** (`Game`, Index 0): 실제 라우팅을 수행합니다. 등록된 Reci 컨트롤/스크린/팝업이나 눌린 키·스틱이 모두 사라지면 **다음 프레임에 스스로 해제**되어 미사용 화면에서 비용이 0입니다.

```mermaid
flowchart TD
  In["키 / 스틱 / 포인터 입력"] --> Mode{"Input Mode가 Menu 또는 All?"}
  Mode -->|No: Game| Stock["CommonUI / Slate / 게임 Enhanced Input"]
  Mode -->|Yes| Raw{"Text Field 또는 선택 중인 Key Selector?"}
  Raw -->|Yes| Stock
  Raw -->|No| Guard{"장치 변경으로 포커스 이동한 첫 키\n또는 Non-dominant 스틱 키?"}
  Guard -->|Yes| Consume["소비 (repeat·release까지 차단)"]
  Guard -->|No| Popup{"열린 Popup 있음?"}
  Popup -->|Yes| PopupPath["Popup Back 닫기 → Popup 안 Reci List"]
  PopupPath -->|미처리| Stock
  Popup -->|No| Screen["가장 안쪽 등록 Screen부터\n1. Raw Key Capture → 2. Screen Action (Is Modal에서 종료)"]
  Screen -->|미처리| Ctrl["포커스된 Reci Control"]
  Ctrl -->|미처리| Stock
```

### 2. 아날로그 스틱 주축 제한 (`Stick Dominant Axis`)
`ReciEnhancedInputNavigationConfig.cpp`에서 Unity uGUI의 `StandaloneInputModule` 규칙을 Slate threshold/repeat timing 위에 구현했습니다:
- X/Y 중 더 많이 민 1개 축만 이동해 대각선 입력 시 2방향으로 튀지 않습니다.
- 직전 이동과 90도 이내 방향이면 `RepeatDelay` 후 반복, 90도 이상 틀면 즉시 `RepeatRate`로 반응, 중립 복귀 시 리셋됩니다.
- 스크린 액션이 매핑한 방향키(`Gamepad Left Stick Up` 등)도 주축이 아닐 때는 Reci layer에서 차단됩니다.

### 3. Screen Input & Event Time Seam
- 포커스가 다른 곳에 있어도 작동해야 하는 스크린 단축키(예: 포커스를 유지한 채 다른 리스트 이동, 리듬/타이밍 입력의 key-down 시각 측정)는 `IReciScreenInput`을 구현해 `RegisterScreenInput`으로 등록합니다.
- 외부 타이밍 소스가 필요하면 게임 코드가 `FReciInputFocusCoordinator::SetEventTimeResolver`에 콜백을 연결합니다(미연결 시에도 정상 동작).

---

## 데모에서 확인하기
- `Plugins/ReciCommonUI/Content/Demo/Input/DemoInputData.uasset` — `UReciUIInputData` 서브클래스 (상하좌우·Select·Back 액션 연결)
- `Plugins/ReciCommonUI/Content/Demo/Input/IMC_ReciDemo.uasset` — 데모 키보드/게임패드 Input Mapping Context
- `Plugins/ReciCommonUI/Content/Demo/WBP_DemoScreen.uasset` — `IA_DemoPreviousPage` / `IA_DemoNextPage` 탭 전환 및 화면 입력 구성
