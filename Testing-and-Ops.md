# 빌드 · 테스트 하네스 · 트러블슈팅

Reci Common UI의 **자동화 테스트 하네스 구조, CLI 빌드/테스트 커맨드, 진단 로그 코드(`ReciReport`), 증상별 해결법, 엔진 업그레이드 접점**을 코드와 함께 정리했습니다.

---

## 1. 자동화 테스트 하네스 구조 (총 102개)

| 구성 요소 | 역할 | 구현 파일 |
| --- | --- | --- |
| **`FReciTestHarness`** | 에디터 User 0을 건드리지 않고 **User Index 7 + `SVirtualWindow`** 로 완전 격리 테스트. `Advance(Seconds)`로 1/60초 단위 결정적 모션·타이머 진행, 종료 시 코디네이터·`ReciReport`·설정 CDO 자동 복원 | [`ReciTestHarness.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTestHarness.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests/ReciTestHarness.cpp) |
| **Core 단위·통합 테스트 (97개)** | 포커스, 입력 라우팅, 스틱 주축, 리스트 rebuild/복원, 드롭다운, 키 힌트, 모션, 캐러셀, Two-Level, 경고 보고 전수 검증 | [`ReciCommonUI/Private/Tests/`](https://github.com/shjh3117/ReciCommonUI/tree/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Tests) |
| **데모 에셋 통합 테스트 (5개)** | 실제 데모 Blueprint(`WBP_DemoScreen`, `WBP_DemoConfirmModal`, 5개 페이지) 로드·컴파일·인터랙션 검증 | [`ReciCommonUIWidgets/Private/Tests/`](https://github.com/shjh3117/ReciCommonUI/tree/develop/Plugins/ReciCommonUI/Source/ReciCommonUIWidgets/Private/Tests) |
| **진단 보고 유틸 (`ReciReport`)** | Shipping 크래시 없이 잘못된 구성을 `LogReciCommonUI`에 1회만 보고(`RECI_WARN_ONCE` / `RECI_ERROR_ONCE`) | [`ReciReport.h`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Public/ReciReport.h) · [`.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/ReciReport.cpp) |

---

## 2. 빌드 & 테스트 실행 커맨드 (PowerShell)

### 에디터 빌드
```powershell
& 'C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\Build.bat' `
  ReciCommonUIDemoEditor Win64 Development `
  'c:\Users\jhn71\ReciCommonUIDemo\ReciCommonUIDemo.uproject' -WaitMutex -NoHotReload
```

### 전체 자동화 테스트 (102개)
```powershell
& 'C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor-Cmd.exe' `
  'c:\Users\jhn71\ReciCommonUIDemo\ReciCommonUIDemo.uproject' `
  -ExecCmds="Automation RunTests ReciCommonUI; Quit" `
  -unattended -nop4 -nosplash -NullRHI -stdout -FullStdOutLogOutput
```
- **통과 기준**: `EXIT CODE: 0`, 실패 0건, `LogBlueprint: Error:` 0건.
- **빠른 부분 실행**: `ReciCommonUI.Focus+ReciCommonUI.Input`, `ReciCommonUI.Demo`, `ReciCommonUI.List`.

---

## 3. 수동 QA가 필요한 영역 (Known Deviation)

Slate가 테스트 하네스의 `SVirtualWindow`를 hit-test하지 않으므로 **포인터·휠 라우팅**은 `/ReciCommonUI/Demo/DemoMap` PIE에서 수동으로 확인합니다([GitHub Issue #1](https://github.com/shjh3117/ReciCommonUI/issues/1)):
- 리스트 위 호버·이탈·마우스 휠이 포커스를 빼앗지 않는지
- 엔트리 교차축 드래그 시 클릭이 취소되고 `On Navigation Input`이 1회만 발생하는지
- 스크롤 축 드래그 시 클릭이 취소되고 관성 glide가 이어지는지
- 드롭다운 열린 동안 바깥 리스트의 포인터·휠이 차단되고, 앵커 클릭 시 닫힌 뒤 release에서 재오픈되지 않는지

---

## 4. 자주 겪는 증상 & 해결

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 게임패드 A(Accept)가 첫 입력에서 무시됨 | `CommonUI.ShouldVirtualAcceptSimulateMouseButton=1` | `Config/DefaultEngine.ini` `[ConsoleVariables]`에 `=0` 추가 후 에디터 재시작 |
| 장치 전환 시 포커스가 첫 항목/탭으로 튐 | Screen/Dialog가 `CommonActivatableWidget` 직접 상속 | **`ReciActivatableWidget`**으로 Reparent 후 `Desired Focus Widget` 지정 |
| 포커스 외곽선 위 점선 사각형 이중 표시 | Slate 기본 포커스 사각형 활성 | `Project Settings > User Interface > Focus > Render Focus Rule = Never` |
| PIE에서 `Escape`가 Back 대신 PIE 종료 | PIE Stop 단축키 선점 | Back에 `Escape`+`Backspace` 매핑, PIE 테스트는 `Backspace`/패드 `B` |
| 키 힌트가 안 보이거나 키가 빠짐 | Enhanced Input 꺼짐 · 모달 아래 · 캡처/팝업/Screen Action 선점 · `Use Mouse for Touch` | `LogReciCommonUI` 확인 → active root·suspend·터치 시뮬레이션 점검 |
| `Set List Items` 후 포커스·스크롤 초기화 | 매번 `NewObject`로 새 인스턴스 생성 | 기존 `UObject` 수정 후 재전달(또는 ID 기준 재매핑) |

---

## 5. UE 버전 업그레이드 시 먼저 볼 코드 접점 (UE 5.8 기준)

1. `FActivatableTreeRoot::HandleInputMethodChanged` / `FocusLeafmostNode()` → [`ReciActivatableWidget.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciActivatableWidget.cpp)
2. `UWidget::SetUserFocus()` 지연 포커스 예약 동작 → [`ReciActivatableWidget.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciActivatableWidget.cpp)
3. `UCommonButtonInternalBase::RebuildWidget()` 내부 `SCommonButton` 부모 계층 → [`ReciFocusUtils.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Focus/ReciFocusUtils.cpp)
4. `FCommonInputPreprocessor`의 `PreGame` 버킷 위치 → [`ReciInputFocusCoordinator.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Interaction/ReciInputFocusCoordinator.cpp)
5. `UCommonInputSubsystem::OnInputMethodChanged` 프로퍼티명 및 브로드캐스트 순서 → [`ReciActivatableWidget.cpp`](https://github.com/shjh3117/ReciCommonUI/blob/develop/Plugins/ReciCommonUI/Source/ReciCommonUI/Private/Widgets/ReciActivatableWidget.cpp)
