# 3. 리스트 · 레이아웃 · 스크롤 · 모션

CommonUI의 `ListView`는 엔트리 위젯을 재활용(가상화)하기 때문에 **엔트리 안쪽의 버튼·슬라이더·드롭다운에 포커스를 줄 수 없습니다.**  
Reci는 아이템마다 살아 있는 위젯을 유지하는 **`ReciList`**와, 역할이 명확히 분리된 **레이아웃 호스트 / 스크롤 박스 / 프레임 독립 모션 엔진**으로 이 한계를 해결합니다.

---

## 기능 ↔ 코드 매핑

| 기능 | 핵심 클래스 / 함수 | 구현 파일 | 자동화 테스트 |
| --- | --- | --- | --- |
| **Persistent 리스트 본체** | `UReciList`, `UReciListBase`, `SetListItems`, `SetTextListItems`, `SetLoopingEntries`, `ConfirmFocusedItem` | [`ReciList.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciList.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciList.cpp) · [`ReciListBase.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListBase.cpp) | [`ReciInteractionContractTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciInteractionContractTest.cpp) · [`ReciTextListTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTextListTest.cpp) · [`ReciListExtensionPointTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListExtensionPointTest.cpp) |
| **선택 / 포커스 복원 / 엔트리 수명** | `FReciListSelectionController`, `FReciListFocusReturnController`, `FReciListEntryRuntime`, `UReciListPanel` | [`ReciListSelectionController.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListSelectionController.cpp) · [`ReciListFocusReturnController.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListFocusReturnController.cpp) · [`ReciListEntryRuntime.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListEntryRuntime.cpp) · [`ReciListPanel.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListPanel.cpp) | [`ReciListFocusReturnTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListFocusReturnTest.cpp) · [`ReciListRebuildFocusTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListRebuildFocusTest.cpp) · [`ReciListReportTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListReportTest.cpp) |
| **엔트리 인터페이스** | `IReciListItem`, `IReciTextListItem`, `IReciListEntryEmphasis`, `IReciListController` | [`ReciListItem.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciListItem.h) · [`ReciTextListItem.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciTextListItem.h) · [`ReciListEntryEmphasis.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciListEntryEmphasis.h) · [`ReciListController.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciListController.h) | [`ReciListExtensionPointTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListExtensionPointTest.cpp) |
| **레이아웃 호스트 3종** | `UReciVerticalBox`, `UReciHorizontalBox`, `UReciTileBox` | [`ReciListLayoutBox.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciListLayoutBox.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciListLayoutBox.cpp) | [`ReciTileBoxTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTileBoxTest.cpp) · [`ReciListNavigationInputTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListNavigationInputTest.cpp) |
| **프레임 독립 스크롤 박스** | `UReciScrollBox` (교차축 드래그 → `OnNavigationInput`, rebuild 후 뷰포트 스크롤 유지) | [`ReciScrollBox.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciScrollBox.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciScrollBox.cpp) | [`ReciScrollBoxRebuildIntoViewTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciScrollBoxRebuildIntoViewTest.cpp) · [`ReciListNavigationInputTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListNavigationInputTest.cpp) |
| **모션 엔진 & 스케일** | `ReciMotion` (해석적 감쇠·보간), `UReciMotionSubsystem` (`SetMotionScale`) | [`ReciMotion.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Motion/ReciMotion.h) · [`ReciMotion.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Motion/ReciMotion.cpp) · [`ReciMotionSubsystem.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Motion/ReciMotionSubsystem.cpp) | [`ReciMotionTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciMotionTest.cpp) · [`ReciMotionScaleSettingTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciMotionScaleSettingTest.cpp) |

---

## 내부 구조 한눈에 보기

```mermaid
flowchart LR
  Viewport["ReciScrollBox\n(드래그 · 관성 · ReciMotion)"] --> Box["ReciVertical/Horizontal/TileBox\n(배치 · 방향키 핸들러)"]
  Box --> List["ReciList\n(Selection · FocusReturn · EntryRuntime)"]
  List --> Entries["Persistent Entries\n(ReciFocusStyleButtonBase + IReciListItem)"]
```

### 주요 구현 포인트
1. **관심사 분리**: `ReciListBase`가 모든 걸 다 하지 않고, 선택 상태는 `ReciListSelectionController`, 포커스 복원은 `ReciListFocusReturnController`, 엔트리 풀/복제(Looping) 관리는 `ReciListEntryRuntime`이 각각 전담합니다.
2. **Rebuild 후 포커스 & 스크롤 보존**: `SetListItems`를 다시 불러도 살아남은 `UObject` identity를 추적해 선택과 driven item을 유지하고, `ReciScrollBox`도 직전 스크롤 목표를 새 엔트리에 이어받아 선택 항목이 화면 밖으로 나가지 않게 합니다.
3. **프레임 독립 모션 (`ReciMotion`)**: Slate의 `FInterpTo`/`FInertialScrollManager`는 FPS에 따라 이동 거리가 달라지므로 쓰지 않습니다. `ReciMotion.cpp`가 FPS와 무관한 보간·관성 거리를 계산하고, `UReciMotionSubsystem::SetMotionScale(0~1)`(접근성 모션 축소)을 적용합니다.

---

## 데모에서 확인하기
- **Lists 탭**: `Plugins/ReciCommonUI/Content/Demo/Pages/WBP_DemoListPage.uasset` + `Widgets/W_DemoEntry.uasset` (상하 이동, 좌우 키·−/+ 버튼·좌우 드래그로 값 조절, `Reset` 후 포커스 유지)
- **Grid 탭**: `Plugins/ReciCommonUI/Content/Demo/Pages/WBP_DemoGridPage.uasset` + `Widgets/W_DemoTile.uasset` (`ReciTileBox` + `Selection Mode = Multi`)
- 데모 통합 테스트: [`ReciDemoListPageTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciDemoListPageTest.cpp) · [`ReciDemoGridPageTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciDemoGridPageTest.cpp)
