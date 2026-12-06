# 5. 팝업 레이어 & 드롭다운

일반 UMG `ComboBox`는 게임패드/키보드 포커스 복원, Back 키 취소, 모달/리스트 간 포인터 격리가 어긋나기 쉽습니다. Reci는 **`ReciDropdownBase` + `ReciDropdownPopup`**을 코디네이터의 **최상위 팝업 레이어**와 통합해 4종 디바이스 모두 일관되게 동작하게 구현했습니다.

---

## 기능 ↔ 코드 매핑

| 기능 | 핵심 클래스 / 함수 | 구현 파일 | 자동화 테스트 |
| --- | --- | --- | --- |
| **드롭다운 토글 버튼** | `UReciDropdownBase` (`SetDropdownOptions`, `SetDropdownEnum`, `SetSelectedIndex`, `Open/Close/ToggleDropdown`, `OnSelectionChanged`, `OnDropdownOpenChanged`) | [`ReciDropdownBase.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciDropdownBase.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciDropdownBase.cpp) | [`ReciDropdownTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciDropdownTest.cpp) |
| **드롭다운 팝업 (`Options`)** | `UReciDropdownPopup` (`Options` `ReciList` `BindWidget`, 컴파일 시 레이아웃 박스 배치 검사) | [`ReciDropdownPopup.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciDropdownPopup.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciDropdownPopup.cpp) | [`ReciDropdownTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciDropdownTest.cpp) |
| **텍스트 리스트 기본 엔트리** | `UReciTextListItemButtonBase` (`ItemTextBlock` 바인딩, `IReciTextListItem` 구현) | [`ReciTextListItemButtonBase.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciTextListItemButtonBase.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciTextListItemButtonBase.cpp) | [`ReciDropdownTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciDropdownTest.cpp) · [`ReciTextListTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTextListTest.cpp) |

---

## 동작 & 안전장치 구현

1. **최상위 팝업 레이어 등록**: 팝업이 열리면 `FReciInputFocusCoordinator`에 해당 유저의 팝업 레이어로 등록됩니다.
   - `Back` 입력은 화면보다 먼저 팝업을 1단 닫습니다(선택값 유지).
   - 열린 동안 아래 스크린의 Screen Action·스틱·아래 리스트의 포인터/휠이 차단됩니다.
2. **포커스 복원 우선순위**: 옵션 안에서 닫히면 ① 팝업을 열기 직전 포커스를 쥐고 있던 위젯(드롭다운을 품은 리스트 행 등) → ② 사라졌으면 드롭다운 버튼 자체 → ③ 그대로 유지 순으로 복원합니다.
3. **토글 버튼 계약 강제**: 드롭다운 버튼은 `Click Method = Mouse Down`, `Is Selectable`, `Is Toggleable`, `Interactable When Selected` 4개 설정을 유지합니다. 블루프린트에서 실수로 바꾸면 컴파일·런타임 경고 후 자동 재설정하며, 열린 앵커를 눌러 닫을 때 release에서 다시 열리는 사고를 방지합니다.

---

## 데모에서 확인하기
- **Choices 탭**: `Plugins/ReciCommonUI/Content/Demo/Pages/WBP_DemoChoicesPage.uasset` (텍스트 드롭다운 + `E_DemoSize` Enum 드롭다운)
- `Plugins/ReciCommonUI/Content/Demo/Widgets/W_DemoDropdown.uasset` / `W_DemoDropdownPopup.uasset` / `W_DemoDropdownOption.uasset`
