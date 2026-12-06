English · [한국어](https://github.com/shjh3117/ReciCommonUI/blob/develop/README.ko.md)

## Introduction

**Reci Common UI** is an Unreal Engine plugin built on CommonUI that unifies input and sets out a structure for building game menus.

CommonUI's default input path offers no screen-level key handling ahead of focus, and cannot reflect Enhanced Input mappings in UI directional navigation. Reci Common UI puts an **input coordination layer** in front of the default path to fill these gaps, and provides components that run on top of it.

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
