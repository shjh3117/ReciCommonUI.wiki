English · [한국어](https://github.com/shjh3117/ReciCommonUI/blob/develop/Docs/Feature-Specification.ko.md)

## Overview

This is the feature specification of the plugin source (version 0.1.0, Unreal Engine 5.8, beta). Names follow the editor's DisplayName, and defaults follow the defaults in the headers. For setup and assembly steps, see [Getting Started](Getting-Started).

| Module | Type | Role | Required plugins |
| --- | --- | --- | --- |
| `ReciCommonUI` | Runtime | Input coordination layer, Enhanced Input navigation, lists, scrolling, buttons, key hints, dropdowns, motion | CommonUI, Enhanced Input |
| `ReciCommonUIWidgets` | Runtime | Presentation widgets (Carousel Scroll Box, Advanced List, Two Level List Base) | `ReciCommonUI` |

`ReciCommonUIWidgets` uses only the core's public API. The core's private headers are referenced only by tests.

---

## Input Coordination Layer (InputFocusCoordinator)

`FReciInputFocusCoordinator` exists once per process and decides where key, wheel and pointer input goes, through Slate input preprocessors.

### Installation and removal

- There are two preprocessors. One does the routing; the other, ahead of CommonInput, only records each user's focus at the moment a key goes down.
- They are installed when a Reci control, screen or popup is first registered. While nothing is registered, Reci does no work on any input.
- They are removed in a Tick between inputs, once nothing still needs them: a held key, a pointer capture, or a stick deflection whose later input must go to the same place.

### Key routing order

The destination is decided once for each key press, in this order:

| Order | Handler | Condition |
| --- | --- | --- |
| 1 | Open popup | For a Back key, when the user has an open popup, the topmost popup is closed, one layer at a time. |
| 2 | Screen key capture | `Handle Reci Screen Key`. Called only while `Is Capturing Reci Screen Keys` is true. |
| 3 | Screen action | An action of the screen's Input Mapping that maps the pressed key. `Handle Reci Screen Action`. |
| 4 | Focused Reci control | The directional navigation and Accept of an `IReciInputFocusTarget`. |
| 5 | Default input path | If Reci does not handle it, it returns false and CommonUI and Slate handle it. |

- Steps 2 and 3 are called for each registered screen in turn (key capture, then actions), innermost screen first (the one closest to focus).
- The first Is Modal activatable widget outward from focus ends the screen chain. It is included, and screens outside it are not called.
- While a popup is open, screen input is not called.
- An action the screen suspends (`Is Reci Screen Action Suspended`) is offered no key.

### When routing is skipped

| Situation | Behavior |
| --- | --- |
| CommonUI's input mode is Game | Keys and sticks are not routed and go to the default path. They are routed only in Menu or All. |
| A text field, or a key selector that is selecting | The key reaches the widget as it is. Escape and Back too, so a popup stays open. |
| A key press that changed the input device and so moved focus | Inside a Reci layer it goes nowhere and is consumed, with its repeats and release, so it does not act on the new focus. |
| A stick-direction key whose direction is not the stick's, under Stick Dominant Axis | Inside a Reci layer it is consumed; outside, it goes to the default path. |
| Focus on a key selector that is not selecting | Accept is used by the key selector to start selecting, and directional keys go to Slate navigation rather than a Reci control. |

### Repeats and key releases

- A repeat goes to whoever took its press, even if that handler has since opened another screen.
- The repeats and releases of a key Reci handled are consumed. The release of a key sent to the default path passes through.
- The repeats of an Accept or Back that Reci handled reach no handler, so one press confirms only once.
- An Accept or Back handled by the default path inside a Reci layer has its repeats blocked (a stock button clicks on every repeat). If focus moved after the press, its release is consumed as well.
- A screen action's repeats go only to the screen that took the press, and Accept and Back get no repeats.

### Sticks

- A stick's directions reach screens as direction keys such as `Gamepad Left Stick Up`. They count as pressed past the device's dead zone and repeat at the platform's button repeat rate.
- While a press of a stick-direction key that a screen action took is held, the stick moves no focus. A direction no screen action takes goes on to the focused control and CommonUI.
- While a screen is capturing keys, that player's stick moves no focus, and the direction keys reach `Handle Reci Screen Key`.
- Stick values are either handled by the focused Reci control as steps, held back while a screen owns the direction, or passed on to Slate.

### Wheel and pointer

- The wheel goes first to the Reci control under the cursor, and otherwise to the focused control.
- A pointer press is handled only for the left mouse button and touch. A control owns one drag at a time, and while one is captured a second touch cannot replace it.
- While a key selector is selecting, mouse buttons are not routed, so the selector can take them as keys.
- The coordinator owns hit testing against the active layer, pointer-move filtering, pointer capture and hover notification. A control implements only its own behavior.
- After a Reci control handles a key, a stick step or the wheel, starts a drag, or when the pointer leaves a control, a control that holds focus puts it back on its driven item.

### Registration API

| Function | Called by | Meaning |
| --- | --- | --- |
| `RegisterTarget` / `UnregisterTarget` | Reci Scroll Box, Reci List Layout Box, Reci Two Level List Base | Registers an `IReciInputFocusTarget`. Registered on construction, unregistered on destruction or when Slate resources are released. |
| `RegisterScreenInput` / `UnregisterScreenInput` | A screen, through `Reci Screen Input Library` | Puts a screen that implements `IReciScreenInput` into the screen input chain. |
| `RegisterOpenPopup` / `UnregisterOpenPopup` | Reci Dropdown Base | Registers an open popup as the user's topmost input layer. While open, Back closes the popup, screen input is suspended, and only Reci controls inside the popup take focused input. |
| `AddKeyRoutingListener` / `RemoveKeyRoutingListener` | Reci Focus Style Button Base, Reci Mapped Key Text | Subscribes to key routing changes. |
| `SetEventTimeResolver` | An input-timing plugin | A seam for supplying key times from outside. |

- A Reci control registers under these conditions. A Reci List Layout Box registers when it hosts a list, routing is on, and it is not attached to a scroll box (viewport). A Reci Scroll Box registers when it holds a layout box and routing is on. Neither registers at design time.
- Even when registered, a control beneath an open popup takes no focused input.

### Routing information for key hints

- `IsKeyTakenBefore` tells whether a handler earlier than a given stage takes a key, so a hint leaves that key out. Earlier handlers, in order: a text field or key selector; an open popup's Back; a capturing screen; the actions of screens that are not suspended; and, at the Stock stage, Accept and the directions while a widget holds focus.
- `OnKeyRoutingChanged` is broadcast at most once per frame per user. It fires when focus, open popups, raw input, input mode or the focus-path screens change, when a screen's capture or suspended actions change, and when the activatable widget around focus enters or leaves CommonUI's active root.
- A mapping or input method change does not broadcast it. A key text already refreshes itself on those.
- While nothing listens, nothing is checked.

### Event time resolver

- The result of the resolver set with `SetEventTimeResolver` is passed as `TimestampSeconds` to `Handle Reci Screen Action`. Without one, the time Slate received the key is passed.
- The resolver is called on the game thread at most once per key press or repeat, just before the first `Handle Reci Screen Action`, and every action offered that event gets the same time.
- Because Reci consumes some keys without calling the resolver (keys taken by key capture, navigation by a focused control, and so on), a timing plugin that hands out each device time only once must expire the times nobody claims.

---

## Enhanced Input Navigation

### Reci UI Input Data

It extends CommonUI's Input Data so every UI input action is set in one asset. Create a Blueprint subclass, set it as Input Data in Project Settings > Game > Common Input Settings, and turn on Enable Enhanced Input Support.

| Property | Description |
| --- | --- |
| Navigation Up / Down / Left / Right Action | The Enhanced Input action whose active digital keys navigate in that direction in Slate |
| Mapped Keys Replace Default Keys (on by default) | Once an action of this Input Data (a navigation action, or CommonUI's Click or Back action) maps a key of a device (a gamepad, or the keyboard), Slate's default keys for that direction, Accept or Back stop working on that device. Mouse buttons and touch never count as navigation keys. |

- The parent class's Enhanced Input Click Action and Back Action are used as well.
- Keys that the player's applied Mapping Contexts map to a navigation action move focus in that direction, and keys mapped to the Click or Back action act as Accept or Back.
- Slate still handles analog stick input as usual.
- It replaces each local player's Slate navigation config, so it reaches every screen, including screens with no Reci control.
- With other Input Data, Reci follows nothing, Click and Back included.
- It is read when a local player is created.

### Reci Enhanced Input Navigation Subsystem

- A local player subsystem. It wraps and replaces the player's Slate navigation config with one that reflects Enhanced Input mappings, and restores the original on shutdown.
- It is created only under these conditions: a Reci UI Input Data is the Input Data and CommonUI's Enhanced Input support is on, or Tab Navigation is off. With stock Input Data and the settings' defaults it is not created, and no player's navigation config is touched.
- When the project's Input Data is a Reci UI Input Data but CommonUI's Enhanced Input support is off, it warns once that the fields are hidden and ignored.
- It reads the mappings again when control mappings are rebuilt, when the controller ID changes, and when a Slate user is registered.

### Reci Common UI settings

Project Settings > Plugins > Reci Common UI. Every value is read when a local player is created.

| Setting | Default | Description |
| --- | --- | --- |
| Tab Navigation | On | Tab and Shift+Tab move focus to the next and previous widget. Turning it off applies to every player and every screen, and departs from the W3C APG keyboard practices. |
| Stick Dominant Axis | On | A stick moves one direction at a time, along the axis it is pushed further on once that axis is past its navigation threshold. Held, it repeats along the axis that is further at each repeat. A stick-direction key reaches a screen or control only while its direction is the stick's. Applies while Reci replaces the player's navigation config. Off, each axis navigates on its own, as in Slate. |
| Default Motion Scale | 1.0 (0 to 1) | The motion scale for players that set none. |

---

## Screen Input (Reci Screen Input)

An optional feature for screen-level keys that CommonUI's default path cannot handle ahead of focus.

### Interface

A screen widget (`CommonActivatableWidget`) implements `IReciScreenInput` and calls `Register Screen Input` when it activates.

| Function | Description |
| --- | --- |
| `Handle Reci Screen Action(Action, bIsRepeat, TimestampSeconds)` | Receives the actions of the screen's Input Mapping whose keys were pressed. Return true when the screen handled it. |
| `Is Reci Screen Action Suspended(Action)` | Declines an action depending on the screen's state. When true, the action is offered no key, and key hints do not count its keys as taken. Unimplemented, it returns false. |
| `Handle Reci Screen Key(Key, bIsRepeat)` | Captures every key, for a screen such as a key-binding editor. Returning true is valid only while `Is Capturing Reci Screen Keys` is true. |
| `Is Capturing Reci Screen Keys` | While true, the screen receives every key in `Handle Reci Screen Key`. That player's stick moves no focus. |

### Rules

- Actions come from the screen's Input Mapping (the CommonActivatableWidget mapping context applied while the screen is active). So they follow the player's key bindings, and key hints can show the same actions.
- Triggers and modifiers do not apply. An action arrives on every key press and repeat. On registration, a warning is logged once for each mapping or action of the screen's Input Mapping that has a trigger or modifier.
- A screen receives its keys while it is activated, visible and enabled, and the user's; while focus is on it or inside it and it is in CommonUI's active root; while CommonUI's input mode is Menu or All; and while none of the user's Reci popups is open.
- Screens nested in one another are called innermost first, and the first Is Modal activatable widget ends the chain. To silence an outer screen while a dialog is open, make the dialog Is Modal.
- Key hints count an action that is not suspended as taking its keys, so every such action must return true. An exception is an action that is also a button's Triggering Input Action, which is left to the button.
- A screen that implements the interface but has not registered by the tick after it activates is reported once per class (development builds).
- Key hints treat a capturing screen as taking every key, and any other screen as taking none at this stage.

### Library (Reci Screen Input Library)

| Function | Description |
| --- | --- |
| `Register Screen Input(Screen)` | Registers a screen. A null screen, or a widget without the interface, is ignored with a warning logged once. Once per screen class it reports triggers and modifiers in the Input Mapping and the reachability findings. |
| `Unregister Screen Input(Screen)` | Unregisters a screen. |
| `Check Screen Reachability(Screen)` | Checks that, on a screen that takes directional keys, every control and action is reachable by its own hinted key on keyboard and gamepad. |

The result struct `Reci Screen Reachability` of `Check Screen Reachability` holds:

| Field | Description |
| --- | --- |
| Takes Directional Keys | Whether the screen's Input Mapping maps a key that navigates in a direction or a stick-direction key. When false, the screen is not checked and the rest is empty. |
| Controls Without Key | CommonUI buttons of the screen, outside its Reci lists and nested activatable widgets, without their own key on keyboard and gamepad, or without a widget that shows it (`InputActionWidget`) |
| Actions Missing Device | Input Mapping actions without a keyboard key or without a gamepad key |
| Actions Without Hint | Actions that no Reci Mapped Key Text of the screen shows |

It cannot see which screen action reaches a list's entries or the controls nested in them, so that stays a manual check.

### Is Key Mapped To Action (Reci Common UI Blueprint Library)

`Is Key Mapped To Action(SourceWidget, Action, Key)` tells whether Key is one of Action's keys for the player who owns the widget, in the mapping contexts applied now. A screen that captures raw keys uses it to recognize an action's keys without naming them.

---

## Reci Activatable Widget

The base class for screens and dialogs. It extends `CommonActivatableWidget`.

- It keeps focus inside the screen when the input method changes. Author initial focus with Class Defaults > Interaction > Desired Focus Widget (or Get Desired Focus Target); no override is needed to preserve focus.
- When CommonUI asks for the desired focus target while a visible, enabled control of this widget itself (not of a nested activatable widget) already holds its player's focus, it returns that focused widget, so focus does not bounce or fall through to CommonUI's None-target path.
- It binds to input method changes and cancels the redundant focus request for an already-focused widget, so a click on another control is not pulled back.
- Properties such as Is Back Handler and Is Modal are CommonUI's own.

---

## Lists

CommonUI's List View cannot focus widgets inside individual list items, so it is not used. Reci lists keep a persistent widget for every item.

### Composition

```text
Plain scrolling : Reci Scroll Box > Reci Vertical / Horizontal / Tile Box > Reci List
Carousel        : Reci Carousel Scroll Box > Reci Vertical / Horizontal Box > Reci List or Reci Advanced List
```

| Widget | Role |
| --- | --- |
| Reci List Base | The abstract base holding the data, selection and focus-return contract. Concrete widgets decide the layout. |
| Reci List | A list source that creates an entry widget per item. A Blueprint derived from it needs a Reci List Panel `ItemsBox`; a native instance placed in a screen creates its own `ItemsBox`. |
| Reci List Layout Box Base | A layout host with one list source as its child. Owns layout and input. |
| Reci Vertical Box / Reci Horizontal Box / Reci Tile Box | Vertical, horizontal and tile layouts. |
| Reci List Panel | The stable panel that holds the entries. Changing its layout policy (vertical, horizontal, tile) does not recreate or reparent entries. |
| Reci Scroll Box | A scroll viewport with one layout box as its only child. |

### Reci List Base

**Properties**

| Property | Default | Description |
| --- | --- | --- |
| Entry Widget Class | None | The widget class created for each item. It must not derive from `CommonActivatableWidget`. An entry button that requires hold is reported (a list's Accept and the clicks a Reci Scroll Box recognises confirm without hold). |
| Selection Mode | Single | None / Single / Multi |
| Focus On Navigation | On | Off makes a list driven by screen keys: the driven item moves while Slate focus is elsewhere. |
| Show Driven Item Cursor | On | With Focus On Navigation off, shows the focus look (a key cursor) on the driven item while focus is elsewhere. |
| Selection Follows Navigation | Off | Automatic selection on movement, for single-choice lists. Never applies to Multi or None. |
| Confirm On Item Click | Off | A click also fires `On Item Confirmed` (as an action menu does). In a carousel only a click on the centred item counts. |
| Allow Pointer Hover | On | When off, pointer hover does not move focus, emit hover events or apply hover styling. Clicking, dragging and keyboard/gamepad navigation remain independent. |
| Focus On Pointer Hover | Off | Hover moves keyboard/gamepad focus. |
| Clear Selection On Focus Return | Off | Clears the selection when focus returns after leaving the list. Where focus returns does not change. |
| Reset Last Focused Item On Focus Return | Off | Returning focus goes to the first entry that can take focus instead of the driven item. |

By default, focus that returns goes to the driven item. The list keeps no last focused item.

**Events**

| Event | When it fires |
| --- | --- |
| On Item Selection Changed (Item, bIsSelected) | An item's selection state changes |
| On Item Selected (Item) | Only when an item becomes selected |
| On Focused Item Changed (Item, ItemIndex) | Focus moves to another item or leaves the list |
| On Driven Item Changed (Item, ItemIndex) | Logical navigation or centering changes the driven item. Pointer hover does not fire it. |
| On Item Clicked (Item, ItemIndex) | An explicit pointer or programmatic entry click, independent of selection and confirmation |
| On Item Confirmed (Item, ItemIndex) | The focused item is explicitly confirmed |
| On Navigation Input (Direction) | Every cardinal navigation input routed to this list. Keyboard, gamepad and Reci Scroll Box pointer gestures share this event. |

**Functions**

| Group | Functions |
| --- | --- |
| Items | `Set List Items`, `Set Text List Items`, `Add Item`, `Insert Item`, `Remove Item`, `Remove Item At`, `Clear List Items`, `Get Item Count`, `Get Item At` |
| Settings | `Set Selection Mode`, `Set Entry Widget Class`, `Set Allow Pointer Hover`, `Is Pointer Hover Allowed`, `Set Focus On Navigation`, `Set Show Driven Item Cursor` |
| Focus | `Set Focused Item`, `Set Focused Item Index`, `Get Focused Item`, `Get Focused Item Index`, `Confirm Focused Item` |
| Selection | `Set Selected Item`, `Set Selected Item Index`, `Get Selected Item`, `Get Selected Items`, `Get Num Items Selected`, `Get Selected Item Index`, `Clear Selection` |
| Driving | `Set Driven Item Index`, `Get Driven Item Index`, `Confirm Driven Item` |
| Hosting | `Get Hosted Entry Button`, `Get Hosted Focus Target` |

- `Set List Items` replaces the list with one entry widget per non-null item. Focus the owning player had on the list or inside it moves to the driven item's new entry, or, when that entry cannot take focus, to where entering the list puts it: the first enabled entry, or a focusable list itself when no entry can take focus. Focus elsewhere stays where it is.
- `Add Item` and `Insert Item` accept only non-null, unique items.
- The entry class for `Set Text List Items` must implement `Reci Text List Item`.
- `Set Entry Widget Class` keeps the item objects and rebuilds only the widgets.
- `Confirm Driven Item` is called by a screen that owns its keys, in place of Accept.

### Reci List

| Property | Default | Description |
| --- | --- | --- |
| Looping Entries | Off | Repeats presentations while preserving one source object and index per item, for a carousel's row with no end. It takes effect when the items are set while the list's Reci Vertical or Horizontal Box is the content of a scroll box that loops its entries (a carousel). In a Reci Tile Box or a plain Reci Scroll Box the list shows each item once, and this is reported. Each copy keeps its entry class's own Focus On Hover. |

- `Set Looping Entries` changes it at run time. A list that already has items presents them again in the new form. A list a controller composes (a Two Level List) ignores Looping Entries.
- The loop functions (`Ensure Loop Coverage`, `Refresh Loop Presentations`, `Get Loop Cycle Extent`, and so on) are an extension point for the scroll box that loops.

### Reci Vertical Box / Reci Horizontal Box / Reci Tile Box

| Property | Applies to | Default | Description |
| --- | --- | --- | --- |
| Item Spacing | All | 0 | Empty space between adjacent entries |
| Wrap Navigation | All | Off | Moving past an end wraps to the other end |
| Fill Entries | Horizontal | Off | Entries share the allotted width equally and never overflow it |
| Entry Size | Tile | 128 × 128 | The size of one tile |
| Fixed Columns | Tile | 0 | Zero derives the column count from the allotted width |
| Flow Orientation | Tile | Horizontal | Horizontal is row-major; Vertical is column-major |

- The layout box owns the layout of the list it hosts and replaces any Layout Settings set on the list's `ItemsBox`. That is a Blueprint compile warning and is reported once at run time.
- When a directional input arrives, the box first broadcasts it as `On Navigation Input` on the list, then moves the list's driven item one step along its axis (up and down for Vertical, left and right for Horizontal). A direction across the list's axis moves nothing; it counts as handled when the broadcast had a listener. A row that changes its value with left and right uses this.
- A Tile Box navigates by tile center position, and wraps at the ends when Wrap Navigation is on.
- Interpreting a pointer-move gesture as a direction is also done by this class.

### Reci Scroll Box

A viewport that extends `UScrollBox`. The child layout owns navigation topology. This viewport owns the wheel, pointer/touch dragging, inertia and scrolling focused entries into view. It animates only through Reci Motion, so every motion is frame-rate independent and follows the player's motion scale. A drag moves the content 1:1 at any motion scale.

| Property | Default | Description |
| --- | --- | --- |
| Drag Trigger Distance | 10 | Pointer movement required before a press becomes a drag |
| Wheel Scroll Amount | 32 | Slate units moved by one mouse-wheel notch |
| Navigate With Mouse Wheel | Off | Moves the hosted list cursor with the wheel, scrolling it into view as needed |
| Scroll Motion | Exponential, Speed 14 | Smooth motion for routed wheel scrolling and for scrolling the focused entry into view. At motion scale 0 the offset moves straight to its target. |
| Inertia Deceleration | 8 | Exponential rate (1/s) of the glide after a pointer/touch drag. 0 keeps the release speed until an end. At motion scale 0 a released drag does not glide. |
| Minimum Inertia Speed | 5 | A glide starts only at this release speed or above, and ends exactly at it (at least 0.01) |

- A press on a button nested in an entry (a stepper's -/+, a dropdown field), or on a stock key selector, belongs to that control.
- This viewport does not drive item emphasis or move the copies of a looping list. A carousel does both.
- Extension points for a derived viewport: `HandleHostedMouseWheel`, hooks for drag start, update, end and cancel, and hooks for scroll update and settle.
- For a composite that routes pointer input itself (after `Set Input Routing Enabled` turns the viewport's own routing off), it provides external drag (`Begin / Update / End External Drag`) and `Route External Mouse Wheel`.

### Entry widgets

| Class / Interface | Description |
| --- | --- |
| Reci List Item (interface) | Receives the item's data object in `Set List Item Object(ItemObject)`. |
| Reci Text List Item (interface) | Extends Reci List Item with `Set List Item Text(ItemText)`. Called when the list is filled with `Set Text List Items`. |
| Reci List Entry Emphasis (interface) | `On Item Emphasis Changed(Emphasis)`. A viewport that drives item emphasis (a carousel) sets it from 0 to 1, and every widget presenting the item receives it, each copy of a looping item included. Outside such a viewport the entry receives none. What emphasis looks like (scale, opacity, an animation's current time) belongs to the entry's Widget Blueprint. |
| Reci Text List Item Button Base | A Reci Focus Style Button Base that is also a Reci Text List Item. It needs a Text Block or Common Text Block named `ItemTextBlock` (BindWidget), which it updates automatically with the text the list supplies. |

### List controller seam (`IReciListController`)

An interface a widget that composes Reci lists (a Two Level List) attaches to each of its lists. While a controller is attached, the list keeps its entries, layout, driven item and focus, and hands the controller the decisions a composite makes for all its lists. The list then applies no selection of its own on navigation, and a controller never owns layout.

| Function | Role |
| --- | --- |
| `SupportsEntryClass` | Whether the list may create entries of a class, in place of the Reci List Item interface check |
| `InitializeEntry` | How a new entry gets its data, in place of `Set List Item Object` |
| `IsSelectionOnly` | Whether the list moves its driven item without focusing its entries |
| `ClickItem` | A click on the item, after the list applied its selection mode |
| `DrivenItemChanged` | When `Set Driven Item Index` was called |
| `ConfirmItem` | Confirms in place of `Confirm Driven Item` and Accept |

---

## Focus Style Button and Key Hints

### Reci Focus Style Button Base

A `CommonButtonBase` variant that renders keyboard or gamepad focus with the Hovered state of its single Common Button Style.

- Backgrounds come from Normal Hovered / Selected Hovered. Text comes from Normal Hovered Text Style / Selected Hovered Text Style, applied to every descendant Common Text Block when the button style defines a normal-state text style. Otherwise each text block keeps its own style.
- Hover, focus and the key cursor deliberately resolve to the same Hovered style, while enabled.

| Property | Default | Description |
| --- | --- | --- |
| Focus On Hover | Off | Moves user focus to this button when CommonUI reports it as hovered. |
| Reserve Outline For Focus | On | Rounded style outlines identify keyboard/gamepad focus, not pointer hover. |
| Use Pointer Hover Visual | On | Uses the pointer-hover state for visual styling. Turn it off for selection-driven controls such as carousels. |
| Hint Input Action | None | The action the key hint shows. It only shows keys and binds nothing. Use it for a key the screen handles on the button's behalf, such as Back. |
| Show Triggering Action In Action Bar | On | Shows the Triggering Input Action in CommonUI's Bound Action Bar while the button is active, named by the action's Action Description. |
| Max Display Scale | 1 | Above 1 the whole button (style background, outline and content) is laid out at its own size and scaled, so it grows as one piece and its text stays sharp. |

| Function | Description |
| --- | --- |
| `Set Key Cursor Visual(bShow)` / `Is Showing Key Cursor` | Shows the focus look without holding Slate focus, such as for an option a screen's own keys drive. |
| `Set Display Scale(Scale)` / `Get Display Scale` | Scales the whole button between 1 and Max Display Scale (clamped). It applies at once and never animates; a Blueprint that animates it reads `Get Motion Scale For Widget` and follows it. |
| `Set Hint Input Action` | Changes Hint Input Action. |
| `Set Use Pointer Hover Visual` | Turns hover styling on or off and refreshes immediately. |

- Above 1, Max Display Scale makes Initialize insert a Horizontal Box named `DisplayScaleRow` above CommonUI's internal root button. It holds a Spacer, a Scale Box named `DisplayScaleBox` (Stretch: User Specified) that holds the button, and a Spacer. The Designer's Hierarchy does not show them; the Designer preview does. The value at initialisation decides; changing it later neither adds nor removes them.
- The button's `InputActionWidget` (the Input Action Widget, named `InputActionWidget`) should be a Reci Mapped Key Text. Otherwise the Blueprint compiler warns.
- Where Hide When Unmapped is off, Reci turns it on and warns once, so Unmapped Text never shows inside a button.

**How a button's key hint is chosen**

In CommonUI's order (Triggering Input Action, then Triggered Input Action), Reci adds:

1. The Hint Input Action.
2. CommonUI's click action while the button holds focus (when Should Use Fallback Default Input Action is on). CommonUI shows it on pointer hover instead, where keys do not act, so Reci follows focus. Without focus its keys are left out, while the button keeps their reserved width as focus moves.

- A disabled button shows none, and touch hides every hint. An action with no keys shows nothing. Keys come from input actions, so they follow remapping.
- CommonUI's Hide Input Action and Hide Input Action With Keyboard apply as on any CommonUI button.
- The hint leaves out each key that a handler earlier in the routing order takes now: an open popup's Back, a capturing screen (every key), the actions of the screens on the focus path that are not suspended (other than the button's own action), and, for a Triggering Input Action, the Accept and direction keys while a widget holds focus.
- A Hint Input Action that a screen on the focus path maps shows only while that screen gets its keys and does not suspend it.
- While the button's activatable widget is activated but outside CommonUI's active root (beneath an Is Modal dialog nested in its screen, say), the hint shows no key.

### Reci Mapped Key Text

A CommonUI action widget that shows every key the player's mappings bind to its actions, in a row.

**How it draws**

- Keys always come from input actions, so they follow the player's key bindings.
- Each key is drawn as a glyph from CommonUI's controller data when the project provides one for the key and the shown device (on gamepad, the current gamepad type), and as a name otherwise: the instance's Key Name Overrides, else a built-in short name (ESC, BS, LMB / RMB / MMB, arrows, the XInput A / B / X / Y, LB, MENU, D-pad and stick directions, ...), else the key's display name.
- Without controller data CommonUI cannot tell gamepad types apart, so the built-in gamepad names are the XInput (Xbox) names.
- A key named in Key Name Overrides is always drawn with that name, never as a glyph.

**Properties**

| Property | Default | Description |
| --- | --- | --- |
| Enhanced Input Action | None | The represented action (a property of CommonUI's Action Widget) |
| Additional Input Actions | None | Actions whose keys follow the represented action's, for one hint over several actions, such as previous and next, or the four directions |
| Key Device | Current | Current (the device the player is using; touch shows none) / Keyboard And Mouse / Gamepad. A fixed device suits a key-binding row. |
| Reserve All Device Widths | On | Reserves room for the widest keys across keyboard and gamepad, glyphs included, so a button's layout never shifts. Turn it off inside a running hint line. |
| Style | None | Text style (a Common Text Style) for the key names and separators. When set, its font, color and drop shadow are used instead of Font, Color And Opacity, Shadow Offset and Shadow Color And Opacity. |
| Key Separator | Empty | Text inserted between one action's keys, for example `BS / ESC` |
| Action Separator | Empty | Text inserted between the actions' keys, for example the spaces in `W A S D` |
| Unmapped Text | Empty | Text shown when the represented action currently has no matching mapping |
| Hide When Unmapped | Off | Hides the text while preserving its slot when no key is mapped. Reci turns it on for the `InputActionWidget` of a Reci Focus Style Button. |
| Key Capture Hint | Off | A hint line for a key that a screen's key capture handles itself, such as the key that ends the capture: it shows the keys the capture gets while it captures and none otherwise. |
| Maximum Displayed Keys | 0 | Maximum number of keys to display for each action. Zero displays every matching key. |
| Use Long Display Names | Off | Uses FKey's long display name for a key without a built-in name |
| Uppercase Key Names | On | Converts the final key names to uppercase |
| Padding | (6, 2) | Internal padding around the text |
| Minimum Reserved Height | 24 | Minimum hint row height. Width follows the parent fill slot and content. |
| Justification | Center | Horizontal alignment of the rendered key text |
| Design Time Preview Text | Empty | Preview text shown in the UMG designer before a runtime binding exists |
| Font / Color And Opacity / Shadow Offset / Shadow Color And Opacity | — | Appearance, unless Style is set |

| Function / Event | Description |
| --- | --- |
| `Set Enhanced Input Actions(Actions)` | Shows these actions' keys in order: the first becomes the represented action, the rest follow it. |
| `Set Key Device(KeyDevice)` | Changes the device shown. |
| `Refresh Mapped Key Text` | Re-reads the active mappings and updates immediately. |
| `Get Mapped Key Text` | Returns the keys that would currently be displayed, as names (a key drawn as a glyph too). |
| `Shows Keys` | Whether the text shows at least one key now: not hidden, and not Unmapped Text. |
| `On Shows Keys Changed(bShowsKeys)` | Fires when the text starts or stops showing keys, for example when the device changes or an earlier handler takes its keys, so a label beside the keys can hide with them. |
| `Set Key Filter` (C++) | Leaves out of the shown keys each key for which the filter returns false. It applies before Maximum Displayed Keys counts. A filter replaces the text's own routing, and a text whose keys the filter all leaves out hides, whatever Hide When Unmapped says. |

**Which keys a hint shows**

A hint shows only keys that reach its action now (a key that a handler earlier in the routing order takes is left out). Where the keys go depends on where the text is:

| Where | Where the keys go |
| --- | --- |
| A hint line (a text for the current device outside a CommonUI button) | Each action's keys go to the screen action a registered screen on the focus path maps it to; else to the focused widget for CommonUI's click action and, while Reci follows a Reci UI Input Data, its navigation actions; else to CommonUI's bindings after the focused widget. While its activatable widget is activated but outside CommonUI's active root, the line shows no key. |
| The Input Action Widget of a Common Bound Action Button | CommonUI's binding after the focused widget |
| A Reci button | The button sets its own filter (`Set Key Filter`). |
| A text fixed to a device (a key-binding row) and the Input Action Widget of another CommonUI button | Shows every key. |

In a CommonUI button (a Reci Focus Style Button, or the Common Bound Action Button of an action bar), name this widget `InputActionWidget` so CommonUI binds it as the button's Input Action Widget. There is no naming requirement when it is used independently.

---

## Dropdown

### Reci Dropdown Base

A button that extends Reci Focus Style Button Base and opens a Reci Dropdown Popup in a Menu Anchor.

**Widget Blueprint requirements**

| Name | Type | Required |
| --- | --- | --- |
| `DropdownAnchor` | Menu Anchor | Required (its regular child is the visible button content) |
| `SelectedValueText` | Text Block or Common Text Block | Optional (receives the selected value automatically) |

**Properties**

| Property | Description |
| --- | --- |
| Dropdown Popup Class | A Widget Blueprint derived from Reci Dropdown Popup. It supplies the popup's panel, scrolling and size. A dropdown placed in a Widget Blueprint without one is a compile warning. |
| Dropdown Entry Widget Class | Optional per-entry class override. It must implement Reci Text List Item, and the entry itself or its Desired Focus Widget must derive from `CommonButtonBase`. Unset, it uses the Entry Widget Class of the popup's Options list. |
| Selected Index | Read-only. The selected option index, or -1 when no option exists. |

**Button settings**

The button is the popup's toggle, so it needs Click Method Mouse Down (as Slate's combo button, so that a press on the open anchor closes it rather than opening it again), Is Selectable, Is Toggleable and Interactable When Selected. These are its defaults; one changed from them is a Blueprint compile warning, and is reported once and set back when the dropdown is constructed. A touch, which clicks on its release, also closes the popup when it begins on the open anchor: the press closes it, and its release does not open it again.

**Functions and events**

| Function / Event | Description |
| --- | --- |
| `Set Dropdown Enum(Enum, CurrentEnumValue)` | Builds options from a runtime enum. Hidden and MAX values are omitted, and Current Enum Value selects the initial item. |
| `Set Dropdown Options(Options, SelectedIndex)` | Builds options from display texts. Selected Index picks the shown option without emitting On Selection Changed, so a widget can refresh its options from its data at any time. |
| `Set Selected Index(Index)` | Selects an option by index and emits On Selection Changed. |
| `Get Selected Enum Value` | The selected enum member name, or None when nothing is selected. |
| `Open Dropdown` / `Close Dropdown` / `Toggle Dropdown` / `Is Dropdown Open` | Open, close, toggle, and open state. Opening transfers focus to the popup's list; closing returns focus to the widget that held it when the popup opened. |
| `On Selection Changed(SelectedEnum, SelectedValue, SelectedIndex)` | When the selected option changes. Options set from texts report a None enum value. |
| `On Dropdown Open Changed(bIsOpen)` | Whenever the popup opens or closes |

- A pointer click or an Accept on an option chooses it and closes the popup. Moving the cursor does not.
- While open, the popup is registered with the input coordination layer, so Back closes the popup first.

### Reci Dropdown Popup

The popup a Reci Dropdown opens. A derived Widget Blueprint supplies the popup's presentation (panel, scrolling, size) and holds the option list.

- It needs a Reci List named `Options` (BindWidget).
- Options must be the content of a Reci Vertical Box, Reci Horizontal Box or Reci Tile Box; any other placement is a compile error. A Selection Mode other than the Single the dropdown sets is a warning.
- While the popup is open the dropdown sets Options' items and its Selection Mode (Single), and its Entry Widget Class when the dropdown has a Dropdown Entry Widget Class.

---

## Reci Text Block

A Common Text Block that shows at most Max Lines lines.

| Property | Default | Description |
| --- | --- | --- |
| Max Lines | 0 | Most lines shown. One line never wraps and ends in an ellipsis when it runs long. More lines wrap, and the last line that fits ends in the ellipsis. The height limit is the font's own line height times the line count (with Line Height Percentage and Margin), so it follows the text style. Zero leaves wrapping and overflow as authored. |

`Set Max Lines` / `Get Max Lines` change and read it at run time.

---

## Motion

### Reci Motion

Widgets own semantic state and presentation. A motion channel only owns the value, target and timing required to move between them.

| Item | Description |
| --- | --- |
| Interpolation | Exponential (frame-rate independent, follows a moving target) / Linear / Ease In / Ease Out / Ease In Out. Duration-based modes restart from the current sampled value when retargeted. |
| Speed (default 14) | Exponential response speed. Zero snaps to the target. |
| Duration (default 0.2) | Playback time used by non-exponential modes |
| Ease Exponent (default 2) | Curve exponent used by Ease In, Ease Out and Ease In Out |
| Completion Tolerance (default 0.01) | Remaining distance at which the channel settles exactly on its target |

- `FReciMotionSettings` is the struct used by Reci Scroll Box's Scroll Motion and Reci Carousel Scroll Box's Center Motion. Under a motion scale s, Speed is divided by s and Duration is multiplied by s. At 0 both are 0, which snaps to the target.
- `FReciFloatMotion` is a float motion channel with a value, target and timing. `FReciInertiaMotion` computes the velocity a drag leaves and the glide after release (internal), and does not depend on the frame rate or the pointer's event rate.

### Reci Motion Subsystem

A subsystem that holds one motion scale per local player.

| Function | Description |
| --- | --- |
| `Set Motion Scale(Scale)` | Sets it from 0 (off) to 1 (full). Any other value, or one that is not finite, is rejected: the scale stays as it was, the call returns false, and this is reported once. |
| `Get Motion Scale` | The player's motion scale, or the project's Default Motion Scale while the player has set none. |
| `Get Motion Scale For Widget(Widget)` (static) | The scale of the widget's owning local player, or the project's Default Motion Scale for a widget with no owning player (one made without a player, or at design time). |

- At motion scale 0 a viewport or carousel moves straight to its target, and a released drag does not glide. Between 0 and 1, durations, time constants and glides shorten by that factor. A drag itself stays 1:1.
- The plugin stores nothing. A game that offers a motion preference stores it and sets it on each player every session.

---

## Presentation Widgets (ReciCommonUIWidgets)

### Reci Carousel Scroll Box

A scroll viewport that extends Reci Scroll Box and adds centered carousel motion. Item data, selection, focus and confirmation remain in the contained Reci list source.

- It drives item emphasis: it sets each item's emphasis (0 to 1) on the list by how near the item is to the centre.
- As a viewport that loops its entries, it moves the copies of a Reci List with Looping Entries on.
- Because it drives emphasis, a click on a non-centred item first makes it the driven item (with focus), and only a click on the centred (driven) item confirms.

| Property | Default | Description |
| --- | --- | --- |
| Snap To Closest Item | On | Snaps the nearest hosted item to the viewport center after scrolling. |
| Snap Delay | 0.12 s | Idle time before automatic snap begins |
| Presentation Blend Distance | 0 | Distance from the viewport center where the presentation blend reaches zero. Zero uses half of the viewport extent. |
| Center Motion | Exponential, Speed 14 | Motion used when an item is centered programmatically. At motion scale 0 the item is centred at once. |

| Function / Event | Description |
| --- | --- |
| `Set Centered Item Index(Index, bAnimate)` | Scrolls a hosted item to the center. Animate has no effect while the motion scale is 0. |
| `Get Centered Item Index` / `Get Centered Item` / `Get Centered Entry Widget` | The index, source item and live entry widget nearest the viewport center |
| `Is Centering Programmatically` | True while a requested item is being moved to the center |
| `Snap To Closest Item(bAnimate)` | Snaps the nearest hosted item to the center. |
| `Refresh Carousel` | Recomputes the centered item and presentation blends. |
| `On Centered Item Changed(Item, ItemIndex)` | When another hosted item becomes closest to the center |

- The wheel moves in discrete steps.

### Reci Advanced List

It extends `Reci List` and keeps two stable widget presentations (normal and main) for every logical item. It switches between them, or mixes them with a continuous blend, without rebuilding either widget tree.

| Property | Default | Description |
| --- | --- | --- |
| Entry Widget Class | None | The normal presentation |
| Main Entry Widget Class | None | The emphasized (main) presentation, created beside each normal entry |
| Initial Main Item Index | 0 | Initial logical item displayed with its main presentation |
| Main Presentation Follows Focus | On | Makes an entry's main presentation follow ordinary focus changes when no external presentation driver is active |
| Confirm Main Item On Click | On | With Confirm On Item Click, a click confirms the item it makes main. In a carousel only a click on the centred (main) item counts; outside one, a click on another item makes it main and confirms it in the same click. |

| Function | Description |
| --- | --- |
| `Set Main Entry Widget Class` | Changes the main entry class and rebuilds only list entries. |
| `Set Item Main Presentation Blend(ItemIndex, MainBlend)` | Updates one entry's continuous normal-to-main presentation blend. |
| `Refresh Advanced List Presentation Sizes` | Remeasures every live normal/main presentation. |
| `Set Initial Main Item Index` | Updates the initial main index, and the live list when populated. |

- The driven item is the item that owns the main presentation.
- While a viewport that drives emphasis (a carousel) hosts it, the main presentation follows that emphasis instead of the main item, and blends the main presentation by the emphasis.

### Reci Two Level List Base

A behavior-only widget for a two-level, parent-child list whose lists run on orthogonal axes. It imposes no hierarchy, size, padding, alignment or motion defaults. The Two Level List Base's Widget Blueprint owns the parent list, and each row owns its child list.

**Composition**

| Name | Owned by | Requirement |
| --- | --- | --- |
| `ParentList` | The Widget Blueprint of the Two Level List Base | A list directly inside a Reci Vertical Box or Reci Horizontal Box (BindWidget) |
| `ChildList` | A row (Reci Two Level Item Base) | A list directly inside a Reci Vertical or Horizontal Box that runs across the parent list's axis (BindWidget) |

- Each list's hosts are its Reci Vertical or Horizontal Box and the Reci Scroll Box that holds that box as its only child, if any. Axes come from those boxes; equal axes are a configuration error.
- The Widget Blueprint compiler checks the placement, the entry classes and, through a row Blueprint, the axes, and warns about a bound list's property that the binding overwrites or ignores and the author changed from its default. Native trees and classes set at run time are checked when the list is built, once per class. The result is read with `Is Configuration Valid`.
- While bound, the Two Level List Base sets the parent list's Selection Mode to None, Clear Selection On Focus Return off, Allow Pointer Hover to its own value and, on a Reci Advanced List, Main Presentation Follows Focus and Confirm Main Item On Click off. The child list gets Selection Mode Single and the rest the same. It restores them when it unbinds, and ignores Confirm On Item Click, Selection Follows Navigation and Looping Entries.
- A row derives from `Reci Two Level Item Base`: a Reci Focus Style Button Base that also implements Reci List Item and Reci Two Level Entry, with the parent's data in `Parent Item`.

**Properties**

| Property | Default | Description |
| --- | --- | --- |
| Synchronize Child Selection | Off | Selects the same child index in every row. Short rows clamp to their last child. |
| Allow Pointer Hover | Off | Allows hover responses. |
| Drag Trigger Distance | 10 (minimum 1) | Pointer movement required before a press becomes a drag |

**Functions**

| Function | Description |
| --- | --- |
| `Set Items(Items, ChildCountProvider)` | Takes parent objects only. The callback returns each parent's child count; no child objects are required. |
| `Refresh Items` | Requeries child counts and recreates entries after the underlying parent data changes. |
| `Refresh Presentation` | Applies edited design properties without changing the logical selection. |
| `Set Focused Parent Index(ParentIndex, bGiveFocus)` | Sets the focused parent. |
| `Set Selected Child Index(ChildIndex)` | Sets the selected child. |
| `Select Child(ParentIndex, ChildIndex, bGiveFocus)` | Changes the parent and child in one transaction (a child click). |
| `Navigate(Direction)` | Moves up, down, left or right. |
| `Confirm Selection` | Confirms. |
| `Get Focused Parent`, `Get Focused Parent Index`, `Get Selected Child Index`, `Get Parent List`, `Get Child List(ParentIndex)` | Read state. |

**Events**

| Event | Description |
| --- | --- |
| On Focused Parent Changed (Parent, ParentIndex) | When the focused parent changes |
| On Selection Changed (Parent, ParentIndex, ChildIndex) | When the selected (parent, child) pair changes. It also fires on parent changes, since the current pair has changed. |
| On Confirmed (Parent, ParentIndex, ChildIndex) | Never emitted by child clicks or dragging; requires an explicit Confirm. |

**Reci Two Level Entry (interface)**

| Function | Description |
| --- | --- |
| `Set Child Item(Parent, ChildIndex)` | A child reads its data from Parent using a zero-based index. No child UObject is created. |
| `Update Two Level State(bParentFocused, bChildSelected, ParentIndex, ChildIndex)` | Both the normal and main designs receive the same state. ChildIndex = -1 denotes a parent design. |

The Two Level List Base itself registers with the input coordination layer as an `IReciInputFocusTarget`, so it routes the keys, wheel and drags of all the parent and child lists inside it in one place.

---

## Diagnostics and Reporting

- Reci reports a configuration it cannot serve to the `LogReciCommonUI` log category. So that a setup seen on every input or rebuild is not reported repeatedly, each key is recorded once per process (Warning and Error). Error is used for a setup that disables a control.
- Where possible, checks also run when the Widget Blueprint compiles: entry classes, required named widgets (BindWidget), layout box placement, a dropdown's button settings, the kind of a button's `InputActionWidget`, and so on.
- In development builds, a screen that implements `IReciScreenInput` but has not registered is reported once per class.
- The modules contain 102 automated tests.
