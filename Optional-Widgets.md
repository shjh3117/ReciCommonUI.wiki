# 6. 선택 모듈 위젯 (`ReciCommonUIWidgets`)

`ReciCommonUIWidgets`는 Core(`ReciCommonUI`)의 **Public API와 확장 포인트만** 사용해 만든 고급 프레젠테이션 위젯 모듈입니다. Core는 이 모듈을 전혀 참조하지 않으며, 배치하지 않은 위젯은 비용이 0입니다.

---

## 기능 ↔ 코드 매핑

| 위젯 | 역할 | 핵심 구현 파일 | 자동화 테스트 |
| --- | --- | --- | --- |
| **`ReciCarouselScrollBox`** | 선택 항목을 중앙에 정렬하는 루핑/비루핑 캐러셀 + `IReciListEntryEmphasis` 구동 | [`ReciCarouselScrollBox.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Public/Widgets/ReciCarouselScrollBox.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciCarouselScrollBox.cpp) | [`ReciCarouselTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciCarouselTest.cpp) · [`ReciDemoCarouselPageTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciDemoCarouselPageTest.cpp) |
| **`ReciAdvancedList`** | 아이템마다 일반(Normal) / 강조(Main) 2종의 위젯 클래스를 전환하는 리스트 | [`ReciAdvancedList.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Public/Widgets/ReciAdvancedList.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciAdvancedList.cpp) · [`ReciAdvancedListEntryHost.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciAdvancedListEntryHost.cpp) | [`ReciAdvancedListContractTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciAdvancedListContractTest.cpp) |
| **`ReciTwoLevelListBase`** | 직교 축(예: 세로 카테고리 × 가로 캐러셀) 2단계 리스트 통합 코디네이터 | [`ReciTwoLevelListBase.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Public/Widgets/ReciTwoLevelListBase.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciTwoLevelListBase.cpp) · [`ReciTwoLevelListBinding.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Widgets/ReciTwoLevelListBinding.cpp) · [`ReciTwoLevelItemBase.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Public/Widgets/ReciTwoLevelItemBase.h) · [`ReciTwoLevelEntry.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Public/Widgets/ReciTwoLevelEntry.h) | [`ReciTwoLevelListTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciTwoLevelListTest.cpp) · [`ReciDemoTwoLevelPageTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciDemoTwoLevelPageTest.cpp) |

---

## 각 위젯의 핵심 구현

### 1. `ReciCarouselScrollBox`
- `ReciScrollBox`를 확장해 선택 항목을 중앙으로 스냅(`CenterMotion`, `SnapToClosestItem`, `SnapDelay`)합니다.
- 하위 `ReciList`의 `Looping Entries`가 켜져 있으면 무한 루핑, 끄면 양 끝 패딩으로 처음/끝 아이템을 중앙에 세웁니다(`SetLoopingEntries`로 런타임 전환 가능).
- 옆 카드를 클릭하면 중앙 정렬+선택만 수행하고, **중앙 카드를 클릭하거나 Accept할 때만 Confirm**합니다.
- `PresentationBlendDistance`에 따라 각 엔트리의 `IReciListEntryEmphasis::OnItemEmphasisChanged(0~1)`를 호출해 크기·투명도 강조를 구동합니다.

### 2. `ReciAdvancedList`
- `ReciAdvancedListEntryHost`가 각 아이템에 대해 `EntryWidgetClass`(일반)와 `MainEntryWidgetClass`(강조) 두 프레젠테이션을 관리합니다.
- `MainPresentationFollowsFocus`로 포커스 이동에 맞춰 Main 디자인을 따라가게 하거나, `ConfirmMainItemOnClick`으로 클릭 확정 동작을 제어합니다.

### 3. `ReciTwoLevelListBase`
- `ParentList`(`BindWidget`)와 각 행의 `ChildList`(`BindWidget`)를 `ReciTwoLevelListBinding.cpp`가 자동 탐색·검증합니다.
- 부모와 자식이 **같은 축이거나 `Tile Box`이면** 컴파일/런타임 오류를 보고하고 `IsConfigurationValid()`가 `false`가 됩니다.
- `SetItems(Items, ChildCountProvider)`로 별도 자식 오브젝트 배열 없이 `(Parent, ChildIndex)` 쌍으로 바인딩하며, `SynchronizeChildSelection`으로 모든 행이 하나의 자식 인덱스를 공유하게 할 수도 있습니다.
- 키보드 포커스는 부모 행(`ReciTwoLevelItemBase`)에만 머물고 자식 엔트리는 선택·클릭만 받아 포커스 꼬임을 원천 차단합니다.

---

## 데모에서 확인하기
- **Carousel 탭**: `Plugins/ReciCommonUI/Content/Demo/Pages/WBP_DemoCarouselPage.uasset` + `Widgets/W_DemoCard.uasset`
- **Two-Level 탭**: `Plugins/ReciCommonUI/Content/Demo/Pages/WBP_DemoTwoLevelPage.uasset` + `Widgets/W_DemoTwoLevelList.uasset` / `W_DemoTwoLevelRow.uasset` / `W_DemoTwoLevelChild.uasset`
