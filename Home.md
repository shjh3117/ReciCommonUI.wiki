English · [한국어](#한국어)

## Introduction

**Reci Common UI** is an Unreal Engine plugin built on CommonUI that unifies input and sets out a structure for building game menus.

CommonUI's default input path offers no screen-level key handling ahead of focus, and cannot reflect Enhanced Input mappings in UI directional navigation. Reci Common UI puts an **input coordination layer** in front of the default path to fill these gaps, and provides components that run on top of it, handling input flow such as Back that closes an open popup first, screen focus that survives input device changes, stick input that counts only the dominant axis, and key hints that leave out keys already taken.

```mermaid
%%{init: {'theme': 'neutral', 'flowchart': {'useMaxWidth': false}}}%%
flowchart TB
    Key["Key input"]
    Widgets["Reci widgets<br/>Dropdown · Screen<br/>List · Key hint"]
    Layer["<b>Input Coordination Layer</b><br/>InputFocusCoordinator<br/><br/>Screen-level keys<br/>before focus<br/>UI navigation<br/>via Enhanced Input"]
    Handled["Handled by Reci"]
    Stock["Default input path<br/>CommonUI · Slate"]

    Key -->|input| Layer
    Widgets -.->|register| Layer
    Layer -->|handled| Handled
    Layer -->|not handled| Stock
    style Layer stroke-width:2px
```

In addition, it provides production components and a menu design structure that you can put on top of Reci Common UI with minimal project setup, while the visuals and styles unique to your game stay freely customizable in Widget Blueprints.

## Main Features

### InputFocusCoordinator

- Coordinates input with a single process-wide, on-demand input preprocessor.
- Decides a single destination in this order: popup, screen key capture, screen action, focused control.
- Reflects each player's Enhanced Input mappings in Slate navigation, and leaves keys that are already taken out of key hints.

### Core Reci Widget

- Keeps a valid focus inside the screen when the input device changes, with no override.
- Provides persistent lists whose focus reaches the controls inside an entry, and frame-rate-independent scrolling.
- Provides dynamic key hints, focus-style buttons, and dropdowns on the topmost popup layer.

### Presentation Reci Widget

- A presentation widget module implemented only with the Core Reci public API and extension points.
- Provides Reci Carousel Scroll Box, Reci Advanced List, and Reci Two Level List Base.

## Requirements

- Unreal Engine 5.8
- CommonUI and Enhanced Input plugins (Reci Common UI enables both)

---

## 한국어

## Introduction

**Reci Common UI**는 CommonUI를 기반으로 입력을 통합하고 게임 메뉴 제작 구조를 제시하는 Unreal Engine 플러그인입니다.

CommonUI의 기본 입력 경로는 포커스보다 앞서는 화면 단위 키 처리를 제공하지 않고, UI 방향 이동에 Enhanced Input 매핑을 반영하지 못합니다. Reci Common UI는 기본 경로 앞단에 **입력 조정 레이어**를 두어 이를 보완하고, 그 위에서 동작하는 컴포넌트를 제공하며, 열린 팝업을 먼저 닫는 Back 처리, 입력 장치가 바뀌어도 유지되는 화면 포커스, 스틱 주축 방향만 이동으로 인정하는 처리, 이미 쓰인 키를 뺀 키 힌트 같은 입력 흐름을 다룹니다.


추가적으로, Reci Common UI 위에 최소한의 프로젝트 설정으로 얹어 쓸 수 있는 프로덕션 컴포넌트와 메뉴 설계 구조를 함께 제공하며, 게임 고유의 비주얼과 스타일은 Widget Blueprint에서 자유롭게 커스터마이징할 수 있습니다.

## Main Features

### InputFocusCoordinator

- 프로세스 전역 온디맨드 입력 전처리기 하나로 입력을 조정합니다.
- 팝업 → 스크린 키 캡처 → 스크린 액션 → 포커스 컨트롤 순으로 단일 목적지를 결정합니다.
- 플레이어별 Enhanced Input 매핑을 Slate 내비게이션에 반영하고, 선점된 키를 힌트에서 제외합니다.

### Core Reci Widget

- 입력 장치가 바뀌어도 화면 안의 유효한 포커스를 오버라이드 없이 유지합니다.
- 엔트리 내부 컨트롤까지 포커스가 닿는 Persistent 리스트와 프레임 독립 스크롤을 제공합니다.
- 동적 키 힌트, 포커스 스타일 버튼, 최상위 팝업 레이어 드롭다운을 제공합니다.

### Presentation Reci Widget

- Core Reci Public API와 확장 포인트만으로 구현된 프레젠테이션 위젯 모듈입니다.
- Reci Carousel Scroll Box, Reci Advanced List, Reci Two Level List Base를 제공합니다.

## Requirements

- Unreal Engine 5.8
- CommonUI, Enhanced Input 플러그인 (Reci Common UI가 함께 활성화합니다)
