# 4. 버튼 · 텍스트 · 동적 키 힌트

Reci는 **"화면에 표시된 키 힌트는 지금 실제로 눌렀을 때 동작하는 키만 보여줘야 한다"**는 원칙을 코드로 강제합니다. 키 이름을 텍스트에 하드코딩하지 않고, 현재 입력 장치와 라우팅 우선순위를 실시간 계산해 글리프나 짧은 이름으로 표시합니다.

---

## 기능 ↔ 코드 매핑

| 기능 | 핵심 클래스 / 함수 | 구현 파일 | 자동화 테스트 |
| --- | --- | --- | --- |
| **포커스 스타일 버튼** | `UReciFocusStyleButtonBase` (`HintInputAction`, `ShowTriggeringActionInActionBar`, `MaxDisplayScale`, `SetKeyCursorVisual`, `SetDisplayScale`) | [`ReciFocusStyleButtonBase.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciFocusStyleButtonBase.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciFocusStyleButtonBase.cpp) | [`ReciKeyHintTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciKeyHintTest.cpp) · [`ReciFocusStyleButtonTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciFocusStyleButtonTest.cpp) |
| **동적 키 힌트 위젯** | `UReciMappedKeyText` (`EnhancedInputAction`, `AdditionalInputActions`, `KeyDevice`, `HideWhenUnmapped`, `KeyCaptureHint`, `KeyNameOverrides`, `OnShowsKeysChanged`) | [`ReciMappedKeyText.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciMappedKeyText.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciMappedKeyText.cpp) · [`ReciKeyTextSegments.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciKeyTextSegments.h) | [`ReciKeyTextTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciKeyTextTest.cpp) · [`ReciKeyHintTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciKeyHintTest.cpp) |
| **줄 수 제한 텍스트** | `UReciTextBlock` (`MaxLines`) | [`ReciTextBlock.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciTextBlock.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciTextBlock.cpp) | [`ReciTextBlockTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTextBlockTest.cpp) |

---

## 코드 구현 핵심 포인트

### 1. 버튼 위 키 힌트 결정 규칙 (`ReciFocusStyleButtonBase.cpp`)
버튼 트리에 이름이 정확히 **`InputActionWidget`**인 `ReciMappedKeyText`를 두면 C++가 자동으로 다음 우선순위로 키를 결정합니다:
1. **`Triggering(ed) Enhanced Input Action`** (버튼 전용 단축키 — 예: `Reset`의 `R`/Y) → 항상 표시
2. **`Hint Input Action`** (화면이 대신 처리하는 키 — 예: `Back`) → 해당 화면이 입력을 받을 수 있을 때 표시
3. **일반 버튼** → **포커스된 동안에만** Click 액션 표시 (호버 시 비표시, 비활성 시 비표시)

### 2. 선점된 키 자동 제외 (`Left-out keys`)
`ReciKeyRouting.cpp`와 `ReciMappedKeyText.cpp`가 협력해 **지금 앞선 핸들러가 가로채는 키는 힌트에서 자동으로 뺍니다**:
- 열린 팝업의 Back, 키 캡처 중인 화면(모든 키), suspend되지 않은 스크린 액션, 모달(`Is Modal`) 아래의 비활성 루트 화면 → 1프레임 안에 자동 반영.
- 터치 입력 시 키바인딩 표시 행(고정 장치) 외 모든 힌트를 숨기되 **예약 폭(reserved width)을 유지**해 포커스·장치 전환 시 레이아웃이 흔들리지 않습니다.

### 3. `MaxDisplayScale` 래퍼 (`ReciFocusStyleButtonBase.cpp`)
`MaxDisplayScale > 1.0`으로 설정하면(예: 캐러셀 중앙 카드 확대) C++가 런타임 래퍼를 끼워 넣어 선택 카드 확대 시 레이아웃 크기를 안전하게 확보합니다(`SetDisplayScale`은 애니메이션 없이 즉시 적용).

---

## 데모에서 확인하기
- `Plugins/ReciCommonUI/Content/Demo/Widgets/W_DemoKeyHint.uasset` — `ReciMappedKeyText` 기반 키 힌트 위젯
- `Plugins/ReciCommonUI/Content/Demo/Widgets/W_DemoActionButton.uasset` / `W_DemoButton.uasset` — `InputActionWidget`을 품은 포커스 스타일 버튼
- `Plugins/ReciCommonUI/Content/Demo/Pages/WBP_DemoChoicesPage.uasset` — 키보드/게임패드별 고정 장치 키바인딩 행
