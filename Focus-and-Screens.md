# 2. 포커스 유지 & 화면 4계층 구조

CommonUI는 입력 장치가 바뀔 때마다(예: 게임패드 조작 중 마우스를 살짝 움직였을 때) 현재 활성 화면의 `GetDesiredFocusTarget()`을 다시 호출합니다. 기본 `UCommonActivatableWidget`만 쓰면 이때 포커스가 매번 첫 번째 위젯으로 튀어 버립니다.

Reci는 **`UReciActivatableWidget`**으로 이 문제를 블루프린트 오버라이드 없이 해결하고, **Composer → Screen → 공용 위젯·데이터 → ReciCommonUI** 4계층 구조를 표준으로 사용합니다.

---

## 기능 ↔ 코드 매핑

| 기능 | 핵심 클래스 / 함수 | 구현 파일 | 자동화 테스트 |
| --- | --- | --- | --- |
| **무오버라이드 포커스 유지** | `UReciActivatableWidget::NativeGetDesiredFocusTarget()`, `DesiredFocusWidget` | [`ReciActivatableWidget.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/Widgets/ReciActivatableWidget.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciActivatableWidget.cpp) | [`ReciDeviceChangeTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciDeviceChangeTest.cpp) |
| **포커스된 UWidget 역탐색** | `ReciFocusUtils::FindFocusedWidget()` (`UNamedSlot`, `UCommonButtonBase` 내부 `SCommonButton`, `UEditableTextBox` 처리) | [`ReciFocusUtils.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Focus/ReciFocusUtils.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Focus/ReciFocusUtils.cpp) | [`ReciDeviceChangeTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciDeviceChangeTest.cpp) |
| **위젯 트리 탐색 · 중첩 검사** | 소속 Activatable 탐색, `CommonActivatableWidget` 파생 엔트리 보고 | [`ReciWidgetTreeUtils.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciWidgetTreeUtils.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciWidgetTreeUtils.cpp) | [`ReciListReportTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciListReportTest.cpp) |

---

## `UReciActivatableWidget` 내부 구현 핵심

`ReciActivatableWidget.cpp`는 3가지 미묘한 엔진 동작을 정확히 처리합니다:

1. **현재 포커스 유지 (`FindFocusedWidget`)**:
   - 현재 화면(중첩된 하위 `CommonActivatableWidget` 제외) 안에 보이고 활성화된 컨트롤이 이미 Slate 포커스를 쥐고 있으면, `DesiredFocusWidget` 대신 **그 포커스된 `UWidget`을 그대로 반환**합니다.
   - `UCommonButtonBase`는 내부 `UCommonButtonInternalBase`(`SBox`) 안에 `SCommonButton`이 들어있으므로, `ReciFocusUtils.cpp`가 부모 `SBox`까지 확인해 바깥 `UCommonButtonBase`를 정확히 찾아 반환합니다.
2. **같은 프레임 클릭 보호 (`OnInputMethodChanged` 지연 포커스 취소)**:
   - 이미 포커스된 위젯에 CommonUI가 `SetFocus`를 호출하면 `UWidget::SetUserFocus`가 `DelayedSlateOperations.SetUserFocus`를 예약해, 마우스로 다른 버튼을 클릭한 같은 프레임에 포커스가 이전 위젯으로 되돌아오는 버그가 생길 수 있습니다.
   - `UReciActivatableWidget`은 `UCommonInputSubsystem::OnInputMethodChanged`를 구독해, 장치 전환 직후 예약된 지연 포커스 요청을 즉시 취소(`CancelSlateUserFocus`)합니다.
3. **복합 편집 위젯 보호 (`UEditableTextBox`)**:
   - `UEditableTextBox` 안의 `SEditableText`처럼 별도 `UWidget` 래퍼가 없는 복합 Slate 자식이 포커스를 쥐고 있을 때는 `nullptr`를 반환해 텍스트 편집 상태가 깨지지 않도록 보호합니다.

---

## 권장 화면 4계층 구조

```mermaid
flowchart TB
  Level["Level BP (BeginPlay: Composer 생성 · Input Mode 설정)"] --> Composer["Composer (CommonActivatableWidget, Auto Activate ✓)"]
  Composer -->|"Push"| Screen["Screen (ReciActivatableWidget, Auto Activate ✗)"]
  Composer -->|"Push"| Modal["Modal Dialog (ReciActivatableWidget, Is Modal ✓)"]
  Screen -.->|"On... Dispatcher"| Composer
  Modal -.->|"On Closed Dispatcher"| Composer
  Screen --> Shared["공용 위젯 · 데이터 (ReciFocusStyleButtonBase / UserWidget / UObject)"]
```

- **참조는 위에서 아래로만**, 아래 계층은 `On…` 이벤트 디스패처로만 의도를 알립니다.
- **공용 위젯·엔트리는 절대 `CommonActivatableWidget`을 상속하지 않습니다** (Reci가 가장 가까운 `CommonActivatableWidget`을 소속 Screen으로 보기 때문).

---

## 데모에서 확인하기
- `Plugins/ReciCommonUI/Content/Demo/WBP_DemoComposer.uasset` — `Stack` + `ModalStack` 관리, `IMC_ReciDemo` 등록
- `Plugins/ReciCommonUI/Content/Demo/WBP_DemoScreen.uasset` — `UReciActivatableWidget` 상속, `DesiredFocusWidget = Pages`, `Get Desired Focus Target` 오버라이드 없음
- `Plugins/ReciCommonUI/Content/Demo/WBP_DemoConfirmModal.uasset` — `UReciActivatableWidget` 상속, `Is Modal ✓`, `DesiredFocusWidget = Cancel`
- 데모 통합 테스트: [`ReciDemoModalPageTest.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests/ReciDemoModalPageTest.cpp)
