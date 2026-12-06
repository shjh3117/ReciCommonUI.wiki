# 초기 설정 & 실전 조립 치트시트

새 C++ 프로젝트에 `Plugins/ReciCommonUI`를 복사한 뒤, 가장 먼저 챙겨야 할 **필수 설정 4가지**와 **자주 쓰는 위젯 조립 패턴**을 모았습니다.  
스크린샷과 함께 처음부터 따라 만들고 싶다면 [Guide.ko.md](https://github.com/shjh3117/ReciCommonUI/blob/develop/Docs/Guide.ko.md)를 참고하세요.

---

## 필수 프로젝트 설정 4가지

| 위치 | 설정값 | 왜 필요한가 |
| --- | --- | --- |
| Engine > General Settings > Default Classes | **Game Viewport Client Class** = `CommonGameViewportClient` | CommonUI 버튼 키·Back·persistent binding 라우팅 |
| Engine > User Interface > Focus | **Render Focus Rule** = `Never` | 스타일 포커스 외곽선 위에 Slate 점선 사각형이 겹치는 것 방지 |
| Game > Common Input Settings > Input | **Enable Enhanced Input Support** ✓ + **Input Data** = `ReciUIInputData` BP | 플레이어별 Enhanced Input 매핑을 Slate 방향키/Accept/Back에 연결 |
| `Config/DefaultEngine.ini` (`[ConsoleVariables]`) | `CommonUI.ShouldVirtualAcceptSimulateMouseButton=0` | 게임패드 Accept가 마우스 커서 위치 클릭으로 바뀌어 유실되는 현상 방지 |

- Viewport Client / Enhanced Input Support / Input Data 변경 후에는 **에디터를 재시작**하세요.
- C++ 모듈에서 캐러셀·어드밴스드·2단계 리스트를 직접 참조할 때만 `.Build.cs`에 `"ReciCommonUIWidgets"`를 추가합니다(Blueprint는 불필요).

---

## 자주 쓰는 위젯 계층 패턴

```text
[스크롤 리스트]
ReciScrollBox > ReciVerticalBox (또는 Horizontal/Tile) > ReciList (Is Variable ✓)

[루핑 캐러셀]
ReciCarouselScrollBox > ReciHorizontalBox > ReciList 또는 ReciAdvancedList (Looping Entries ✓)

[2단계 직교 리스트]
ReciTwoLevelListBase
 └── [선택: Scroll/Carousel] > ReciVerticalBox > ParentList (BindWidget)
      └── Row (ReciTwoLevelItemBase)
           └── [선택: Scroll/Carousel] > ReciHorizontalBox > ChildList (BindWidget)

[드롭다운 팝업]
ReciDropdownPopup > ReciVerticalBox > Options (ReciList, BindWidget)
```

---

## 상황별 조립 레시피

### 1. Screen과 초기 포커스
- Screen·Dialog 부모 클래스를 **`ReciActivatableWidget`** 으로 지정 (Screen은 `Auto Activate` 꺼짐).
- `Class Defaults > Interaction > Desired Focus Widget`에 첫 포커스 대상(예: `Items` 리스트나 `Cancel` 버튼) 지정 → `Get Desired Focus Target` 오버라이드 없이도 장치 전환 시 포커스가 유지됩니다.
- 시작 포커스가 `Desired Focus Widget`과 다르면 `Construct`에서 `Set List Items` 뒤 `Set Driven Item Index(0, Give Focus ✓)` 호출.

### 2. 엔트리 위젯 (`ReciFocusStyleButtonBase` + `IReciListItem`)
- 부모 `ReciFocusStyleButtonBase`, 인터페이스 **`ReciListItem`** 구현.
- `Event Set List Item Object`에서 데이터 오브젝트를 캐스팅해 표시 갱신.
- 엔트리 안에 `−`/`+` 버튼이 있으면 안쪽 버튼의 **`Is Focusable`을 꺼서** 포커스가 엔트리에 머물게 합니다.
- 좌우 방향키/좌우 드래그로 값을 바꿀 때는 리스트의 `On Navigation Input`에서 `Get Hosted Entry Button(Get Driven Item Index)`로 대상 엔트리에 명령합니다.

### 3. 버튼 단축키 & 키 힌트
- 버튼 자체 단축키(예: `Reset`) → **`Triggering Enhanced Input Action`** 지정 + 버튼 트리에 이름이 정확히 **`InputActionWidget`** 인 `ReciMappedKeyText` 배치.
- 화면이 대신 처리하는 키(예: `Back`) → 표시 전용 **`Hint Input Action`** 지정.
- 리스트 조작 안내줄 → 별도 `ReciMappedKeyText`를 두고 `On Shows Keys Changed`에서 `Shows Keys == false`일 때 `Hidden`으로 전환(터치에서 자리 유지).

### 4. Modal Dialog & Back
- Dialog: `Is Modal` ✓, `Is Back Handler` ✓, `Desired Focus Widget` 지정.
- Screen은 `On…Requested` 디스패처만 발생시키고, Composer가 `ModalStack`에 push한 뒤 `On Closed` 결과를 Screen 함수로 돌려줍니다.
- Back 액션은 `Escape`와 **`Backspace`** 를 함께 매핑하세요(PIE에서는 `Escape`가 에디터 Stop으로 가므로 `Backspace`나 패드 `B`로 확인).

---

## 피해야 할 안티패턴
- 엔트리 안에 포커스할 컨트롤이 있는데 CommonUI `ListView` / `TileView` 쓰기 → **`ReciList`** 사용 (반대로 수백 개 단순 목록은 `ListView`).
- 엔트리나 공용 위젯이 `CommonActivatableWidget` 상속하기 → Reci가 엔트리를 소속 Screen으로 착각합니다.
- 키 이름을 텍스트에 직접 적거나 `Hide When Unmapped` 끄기.
- 버튼 단축키를 `Hint Input Action` + Screen 분기문으로 우회 구현하기 → `Triggering Enhanced Input Action` 사용.
