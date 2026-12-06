# Reci Common UI 위키

**Reci Common UI**는 Unreal Engine 5.8의 `CommonUI` + `Enhanced Input` + `Slate` 위에 **실무 게임 메뉴에서 자주 부딪히는 한계만 정확히 메우는 플러그인**입니다.  
이 위키는 **"현재 무엇이 구현되어 있고, 실제 어느 C++ 파일과 블루프린트가 그 기능을 담당하는지"**를 한눈에 연결해 볼 수 있도록 정리했습니다.

---

## 구현된 기능 한눈에 보기 (Feature ↔ Code)

| 영역 | 구현된 기능 | 한 줄 설명 | 핵심 구현 파일 | 상세 페이지 |
| --- | --- | --- | --- | --- |
| **입력 · 포커스** | 통합 입력 전처리기 | 팝업 → 스크린 입력 → 포커스 컨트롤 → 스톡 순 단일 라우팅 (미사용 시 비용 0) | [`ReciInputFocusCoordinator.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciInputFocusCoordinator.cpp) | [입력 · 스틱](Input-and-Sticks) |
| | Enhanced Input 내비게이션 | 플레이어별 Enhanced Input 키 매핑을 Slate 방향키/Accept/Back에 반영 | [`ReciEnhancedInputNavigationConfig.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Navigation/ReciEnhancedInputNavigationConfig.cpp) | [입력 · 스틱](Input-and-Sticks) |
| | 아날로그 스틱 주축 제한 | 대각선 흔들림 없이 더 많이 민 1축으로만 이동 (`Stick Dominant Axis`) | [`ReciEnhancedInputNavigationConfig.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Navigation/ReciEnhancedInputNavigationConfig.cpp) | [입력 · 스틱](Input-and-Sticks) |
| | Screen Input & Raw 키 캡처 | 포커스 위치와 무관한 스크린 단축키·타이밍 측정·키바인딩 캡처 | [`ReciScreenInput.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Input/ReciScreenInput.h) | [입력 · 스틱](Input-and-Sticks) |
| | 장치 전환 포커스 유지 | `Desired Focus Widget`만 지정하면 키보드·패드·마우스 전환 시 포커스 고정 | [`ReciActivatableWidget.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciActivatableWidget.cpp) | [포커스 · 화면](Focus-and-Screens) |
| **리스트 · 모션** | Persistent 리스트 (`ReciList`) | 엔트리를 재활용하지 않아 엔트리 안 버튼·드롭다운에도 포커스 가능, rebuild 복원 | [`ReciList.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciList.cpp) | [리스트 · 모션](Lists-and-Motion) |
| | 레이아웃 호스트 3종 | `Vertical` / `Horizontal` / `Tile Box`가 리스트 배치와 방향키 이동 담당 | [`ReciListLayoutBox.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListLayoutBox.cpp) | [리스트 · 모션](Lists-and-Motion) |
| | 프레임 독립 스크롤 & 모션 | FPS에 무관한 스크롤 보간·관성, 교차축 드래그 입력, 플레이어별 `Motion Scale` | [`ReciScrollBox.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciScrollBox.cpp) · [`ReciMotion.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Motion/ReciMotion.cpp) | [리스트 · 모션](Lists-and-Motion) |
| **컨트롤 · 힌트** | 포커스 스타일 버튼 & 텍스트 | CommonUI Style slot으로 포커스 외곽선 표시, 스케일 래퍼, `Max Lines` 텍스트 | [`ReciFocusStyleButtonBase.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciFocusStyleButtonBase.cpp) | [버튼 · 키 힌트](Buttons-and-Key-Hints) |
| | 동적 키 힌트 (`ReciMappedKeyText`) | 현재 장치 키/글리프 표시, 선점된 키 자동 제외, 터치 자동 숨김(공간 고정) | [`ReciMappedKeyText.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciMappedKeyText.cpp) | [버튼 · 키 힌트](Buttons-and-Key-Hints) |
| | 팝업 레이어 & 드롭다운 | 텍스트·Enum 드롭다운, Back 1단 닫기, 아래 리스트 차단, 직전 포커스 복원 | [`ReciDropdownBase.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciDropdownBase.cpp) | [팝업 · 드롭다운](Popups-and-Dropdowns) |
| **선택 모듈 위젯** | 루핑 캐러셀 (`ReciCarouselScrollBox`) | 선택 카드를 부드럽게 중앙 정렬, 루핑 복제 및 강조(Emphasis) 연동 | [`ReciCarouselScrollBox.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciCarouselScrollBox.cpp) | [선택 위젯](Optional-Widgets) |
| | 이중 프레젠테이션 (`ReciAdvancedList`) | 아이템마다 일반(Normal) / 강조(Main) 2종의 위젯 디자인 전환 | [`ReciAdvancedList.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciAdvancedList.cpp) | [선택 위젯](Optional-Widgets) |
| | 직교 2단계 리스트 (`ReciTwoLevelListBase`) | 세로 카테고리 × 가로 아이템(또는 캐러셀)의 데이터·선택·확정 통합 | [`ReciTwoLevelListBase.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciTwoLevelListBase.cpp) | [선택 위젯](Optional-Widgets) |
| **검증 · 데모** | 6개 탭 데모 & 102개 자동화 테스트 | `DemoMap` 6개 탭 예제 + `FReciTestHarness` 격리 자동화 테스트 102건 통과 | [`ReciTestHarness.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTestHarness.h) | [테스트 · 운영](Testing-and-Ops) |

---

## "이럴 땐 뭘 쓰면 되나?" 빠른 선택표

| 만들고 싶은 UI | 쓸 위젯 / 기능 | 참고 데모 탭 |
| --- | --- | --- |
| 항목 안에 −/+ 버튼·드롭다운이 있는 설정 목록 | `ReciScrollBox` > `ReciVerticalBox` > `ReciList` | **Lists** (`WBP_DemoListPage`) |
| 텍스트/Enum 선택 드롭다운 + 키바인딩 표시줄 | `ReciDropdownBase` + `ReciMappedKeyText` (고정 장치) | **Choices** (`WBP_DemoChoicesPage`) |
| 좌우 무한 루핑 카드 선택 (캐릭터·모드 선택) | `ReciCarouselScrollBox` > `ReciHorizontalBox` > `ReciList` (`Looping Entries ✓`) | **Carousel** (`WBP_DemoCarouselPage`) |
| 2D 격자 다중 선택 (필터·태그·인벤토리 타일) | `ReciTileBox` > `ReciList` (`Selection Mode = Multi`) | **Grid** (`WBP_DemoGridPage`) |
| 확인/취소 팝업 모달 (뒤 화면 입력·힌트 차단) | `ReciActivatableWidget` (`Is Modal ✓`) + Composer `ModalStack` | **Modal** (`WBP_DemoConfirmModal`) |
| 카테고리(상하) × 옵션 캐러셀(좌우) 2단 메뉴 | `ReciTwoLevelListBase` + `ReciTwoLevelItemBase` | **Two-Level** (`WBP_DemoTwoLevelPage`) |

---

## 코드 모듈 구조

```mermaid
flowchart LR
  Game["게임 / 데모 Blueprint"] --> Widgets["ReciCommonUIWidgets (선택 모듈)"]
  Game --> Core["ReciCommonUI (Core 모듈)"]
  Widgets -->|"Public API만 사용"| Core
  Core --> Engine["CommonUI · Enhanced Input · Slate · UMG"]
```

- **Core (`Plugins/ReciCommonUI/Source/ReciCommonUI`)**: 입력 라우팅, 포커스, 리스트, 스크롤, 모션, 버튼, 키 힌트, 드롭다운, 진단 보고(`ReciReport`).
- **선택 모듈 (`Plugins/ReciCommonUI/Source/ReciCommonUIWidgets`)**: Core의 Public API와 확장 포인트만 사용해 만든 캐러셀, 어드밴스드 리스트, 2단계 리스트.
- **데모 (`Plugins/ReciCommonUI/Content/Demo`)**: `DemoMap` + `WBP_DemoComposer` + `WBP_DemoScreen`(6개 페이지) + Material 3 기반 데모 스타일.
