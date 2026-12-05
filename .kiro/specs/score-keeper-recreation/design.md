# Design Document

## Overview

Score Keeper will be a native iOS application implemented with Swift and SwiftUI. It will preserve the reference application's observable behavior while replacing browser-specific mechanisms such as DOM event handlers, CSS orientation classes, `localStorage`, and HTML modals with native platform equivalents.

The app is a full-screen scoreboard for:

- Pickleball Rally and Traditional side-out scoring.
- Tennis point, game, deuce, advantage, and no-ad scoring.
- Sequential no-maximum scoring for two, three, or four players.

The design keeps scoring decisions in a pure domain layer and makes the SwiftUI layer a projection of one authoritative match state. This keeps touch, swipe, hardware-keyboard, VoiceOver, and button interactions on the same transition path.

### Scope and goals

The implementation SHALL:

- Start with the defaults and visible controls defined by Requirements 1.1–1.6.
- Preserve all scoring, undo/redo, history, reset, transition-confirmation, palette, naming, accessibility, persistence, and legal-copy behavior in Requirements 2–12.
- Use Apple frameworks only: SwiftUI, Foundation, Observation, UIKit where a narrow iOS event bridge is required, and XCTest/XCUITest for validation.
- Remain usable without a network connection after installation. No remote fonts, analytics, accounts, or network service are required.
- Keep the scoreboard visible while settings, history, palette, confirmation, and legal surfaces are presented, matching the reference's centered overlay behavior.

The design does not add multiplayer, match export, cloud synchronization, notifications, authentication, or an install/update mechanism. The reference file and the existing requirements remain the source of truth for visible content.

### Native-platform research findings

- SwiftUI is Apple's declarative UI framework for Apple platforms, making it appropriate for projecting one observable match store into responsive views. See [SwiftUI](https://developer.apple.com/swiftui/) and Apple's [SwiftUI framework guide](https://developer.apple.com/documentation/swiftui).
- `NavigationStack` is intended for stack-based navigation, but this app has one scoreboard root and transient overlays rather than a navigation hierarchy. The design therefore uses SwiftUI presentation/state primitives for transient surfaces and does not introduce unnecessary navigation depth. See [NavigationStack](https://developer.apple.com/documentation/swiftui/navigationstack).
- SwiftUI accessibility APIs and VoiceOver support allow custom score panels to expose labels, traits, actions, and state descriptions. The design uses those APIs rather than treating the score as decorative text. See Apple's [WWDC24 accessibility in SwiftUI session](https://developer.apple.com/videos/play/wwdc2024/10073/) and [WWDC23 accessibility session](https://developer.apple.com/videos/play/wwdc2023/10036/).
- `FocusState` and SwiftUI keyboard/focus APIs provide native focus movement for name fields and hardware-keyboard operation. See Apple's [Direct and reflect focus in SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10023).
- `UserDefaults` is an Apple-provided persistent preference store and is suitable for this small, versioned Codable state envelope. The reference uses a single local storage record, and this app does not need document browsing or Core Data. See Apple's [About the User Defaults System](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/UserDefaults/AboutPreferenceDomains/AboutPreferenceDomains.html).

### Reference-to-native behavior mapping

| Reference behavior | Native iOS design |
| --- | --- |
| Full-viewport HTML scoreboard with `100dvh` and safe-area CSS | A root `ZStack` that ignores only the background safe area and applies `safeAreaPadding` to controls. Score panels fill the remaining `GeometryReader` size without a `ScrollView`. |
| CSS portrait/landscape classes | A `GeometryReader`-backed `LayoutMetrics` value using available width/height and size classes. It recomputes on rotation and scene resizing. |
| HTML `<button>` score panels | Focusable SwiftUI `Button`-like custom controls with a large content shape, VoiceOver label, and one shared `ScoreCommand` dispatch path. |
| `touchstart`/`touchend` swipe detection with a 35 px threshold | `DragGesture(minimumDistance: 0)` records the start and end points. A vertical delta greater than 35 points and greater than the absolute horizontal delta becomes an up/down command. The threshold is measured in logical points; the visible rule is unchanged. |
| Browser context-menu suppression for downward scoring | No context menu is attached to score panels. A long press does not open an iOS context menu; the supported downward action remains swipe, keyboard, or the explicit native action. |
| `ArrowUp`, `Enter`, space, `ArrowDown`, and `Backspace` handlers | Score panels expose native button activation for Return/Space and a focused-key handler for arrow/backspace keys. A small UIKit `UIKeyCommand` bridge is allowed only if the deployment target cannot deliver all required hardware-keyboard events through SwiftUI. |
| CSS score pop/flash classes | SwiftUI `withAnimation` scale changes and a transient overlay color/opacity driven by `FeedbackState`. Reduce Motion disables nonessential scale motion while retaining a brief color/state change. |
| Visually hidden `aria-live` region | An accessibility announcement/status coordinator posts a polite, atomic announcement and keeps a visually hidden `Text` status view for assistive technologies that consume the accessibility tree. |
| Fixed top-left drawer pill | A safe-area-aware overlay `DrawerView` with a single expanded state. The native control is labeled Open Menu/Close Menu and closes on outside tap or Escape. |
| Bottom floating pill above the home indicator | A bottom overlay with safe-area padding containing History, Lock/Unlock, Reset, and conditional Quick Undo controls. |
| Centered HTML modal with overlay dismissal | A root `ModalHost` in the same `ZStack`, with a dimming hit-testable background, centered card, visible close action where applicable, scrolling content, and Escape dismissal. This avoids changing the scoreboard's orientation or losing the reference's overlay dismissal semantics. |
| `localStorage` JSON payload | A versioned `Codable` `PersistedMatchEnvelope` written to `UserDefaults` under one key after each committed state/configuration mutation. Invalid fields are sanitized independently. Write failures are ignored for the active session. |
| CSS custom colors and hex palette values | SwiftUI `Color` created from validated six-digit RGB values. Palette tokens include the reference colors and a contrast verifier selects black or white text for custom colors. |
| PWA/offline-oriented self-contained page | All SwiftUI assets, copy, palettes, and scoring logic ship in the app bundle. Core interaction never performs a network request. |

## Architecture

### Architectural style

Use a unidirectional data-flow architecture:

1. Views emit semantic `ScoreCommand` or `UICommand` values.
2. `ScoreKeeperStore`, isolated to the main actor, validates the command and calls the pure `ScoreEngine`.
3. `ScoreEngine` returns a new `MatchState` plus a `TransitionEffect` describing log, feedback, announcement, and persistence work.
4. The store publishes the new state, records transient presentation state, persists the state when required, and asks the accessibility coordinator to announce the effect.
5. SwiftUI redraws the scoreboard, controls, and modal content from the published state.

```mermaid
flowchart TD
    Input[Touch, tap, swipe, keyboard, VoiceOver action] --> Commands[Semantic ScoreCommand / UICommand]
    Commands --> Store[ScoreKeeperStore @MainActor]
    Store --> Engine[Pure ScoreEngine]
    Engine --> Transition[MatchState + TransitionEffect]
    Transition --> Store
    Store --> Views[SwiftUI scoreboard, drawer, modals]
    Store --> Announce[AccessibilityAnnouncer]
    Store --> Persist[LocalStateStore]
    Persist --> Device[UserDefaults on device]
```

The engine owns all rules that can change a score, game count, server state, winner state, pending points, undo stack, redo stack, or score log. Views must never mutate those fields directly.

### App and concurrency boundaries

- `ScoreKeeperApp` creates one `@State`/Observation-backed `ScoreKeeperStore` for the active scene.
- `ScoreKeeperStore` is `@MainActor` because it coordinates UI state, timers, focus, and announcements.
- `ScoreEngine` is a value-type service with pure methods. It can be tested without SwiftUI, UIKit, timers, or persistence.
- `LocalStateStore` performs Codable encoding/decoding and UserDefaults access behind a small interface. It catches read/write failures and returns an optional valid state.
- The sequential accumulation timer is owned by the store, not the engine. The timer dispatches a `commitPending` command after 1,100 milliseconds, matching the reference constant. Any command that changes player or opens history flushes pending points synchronously before continuing.
- Undo and redo stacks are session-only. They are never encoded in the persistence envelope, matching the existing specification's unobserved-behavior note.

### State transition policy

Every mutation follows these rules:

- A locked scoreboard rejects score, reset, Quick Undo, Undo, and Redo state changes, and emits no score log entry.
- Direct score values are clamped to `0...999`.
- Pickleball winner detection is evaluated after every committed score change and after a win-by-two preference change.
- A completed winner blocks further increases until reset or a score-reducing action makes the winner condition false.
- Configuration changes that are safe to apply immediately update the state and persist it.
- Game changes and Pickleball scoring-mode changes use a pending transition object. If progress exists, the object drives a confirmation modal. Cancel/dismiss restores the prior selection and state with no persistence write.
- A confirmed game or scoring-mode transition creates a new zeroed match while retaining unrelated preferences as required by Requirement 9.
- A new committed scoring action after Undo clears the redo stack.
- Every committed score or game event is appended to `ScoreLog`, then truncated to the newest 200 entries.

### Modal and dismissal strategy

`ModalHost` renders one `ModalRoute?` at a time. The route enum covers Settings, History, Palette, CustomColors, ResetConfirmation, TransitionConfirmation, Terms, and Privacy. The host supplies:

- A full-screen dimming layer with a content shape that dismisses only routes whose requirements allow overlay dismissal.
- A centered card constrained to the viewport and safe-area insets.
- A scrollable content region for Settings, History, and legal text.
- A visible close action for all non-confirmation routes.
- Escape handling that closes every route and the Drawer.
- `.accessibilityAddTraits(.isModal)` and a focus handoff to the modal title/first control where available.

The scoreboard remains in the view tree so the visible match does not reset or change orientation while a modal is shown. Native sheets may be used only as an implementation alternative if testing confirms that their dismissal, sizing, scrolling, and accessibility behavior match the specified overlay contract.

## Components and Interfaces

### Root and scoreboard views

- `ScoreboardRootView`: owns the root `ZStack`, observes the store, applies orientation metrics, and hosts overlays.
- `ScoreboardGridView`: chooses the panel arrangement from `LayoutMetrics` and visible player count.
- `ScorePanelView`: renders name/default label, score or tennis display, pending `+N`, server/winner indicators, and the `Tap / Swipe ↑↓` hint. It handles tap, drag, keyboard, and accessibility actions through `ScoreCommand`.
- `FloatingDrawerView`: renders the top-left Open Menu/Close Menu pill, font controls, Palette entry, and Settings entry.
- `BottomControlPillView`: renders History, conditional Quick Undo, Lock/Unlock, and Reset. Controls remain visible when locked but become disabled-looking and produce no state mutation.
- `FooterView`: renders the required copyright, Terms & Conditions, Privacy Policy, and `v1.0.0` copy.
- `LiveStatusView`: visually hidden status text plus an `AccessibilityAnnouncer` callback.

### Settings and presentation views

- `SettingsModalView`: shows only controls for the active game. It binds fields through commands rather than direct state mutation. Pickleball shows Scoring Mode, Play To, Win by 2, Score Controls, and two names. Tennis shows Deuce Rule, Score Controls, and two names. Sequential shows player count, Accumulate Taps, Score Controls, and one name field per visible player.
- `PalettePopoverView`: lists the six named palettes, previews each side, marks the active palette, exposes Swap, and opens Custom Colors.
- `CustomColorsModalView`: keeps draft colors separate from `MatchState`. Changes update only the split preview. Apply validates and commits; Cancel, overlay dismissal, and Escape discard the draft.
- `HistoryModalView`: commits pending points before reading state, renders the current score summary, newest-first log, empty-state copy, Undo, and Redo. It reads from a stable snapshot while the list is rendered.
- `ConfirmationModalView`: handles reset and game/rule transition confirmations. Reset with no progress does not present a modal. Overlay dismissal and Cancel are no-ops on match state.
- `LegalModalView`: renders the exact Terms & Conditions or Privacy Policy copy from the reference content and returns to the unchanged scoreboard on dismissal.

### Store interfaces

The implementation should expose interfaces equivalent to the following Swift contracts:

```swift
@MainActor
protocol ScoreKeeperStoreProtocol: AnyObject {
    var match: MatchState { get }
    var presentation: PresentationState { get }
    var feedback: FeedbackState { get }

    func send(_ command: ScoreCommand)
    func send(_ command: UICommand)
}

struct ScoreEngine {
    func apply(_ command: ScoreCommand, to state: MatchState) -> EngineResult
}

protocol LocalStateStore {
    func load() -> MatchState?
    func save(_ state: MatchState)
}

protocol AccessibilityAnnouncing {
    func announce(_ message: String)
}
```

`EngineResult` contains the resulting match, an optional `ScoreLogEvent`, an optional `TransitionEffect`, and whether persistence is needed. This keeps visual feedback and accessibility text derived from the same accepted action rather than inferred separately by views.

### Interaction handling

#### Tap and press

A tap on a panel sends `.score(player, source: .tap)`. The command is resolved by the active game's rules. A SwiftUI button activation maps to the same command, so VoiceOver's default Activate action and Return/Space produce identical scoring behavior.

#### Vertical swipe

`ScorePanelView` attaches a drag recognizer that records the initial location and evaluates the final translation:

- Ignore gestures with `abs(vertical) <= 35` points.
- Ignore gestures where `abs(vertical) <= abs(horizontal)`.
- Negative vertical translation sends `.increase`.
- Positive vertical translation sends `.decrease`.
- Under Swipe_Controls, decrease uses direct score reduction.
- Under History_Controls, decrease requests the latest reversible state.
- A handled gesture suppresses any competing context menu or scroll behavior.

The panel's `contentShape(Rectangle())` makes the whole visible panel interactive. The gesture must not be attached to modal cards or the history scroll list.

#### Keyboard and assistive technology

- Each panel is focusable and has an accessible name containing player name, displayed score, winner/server state, and the active downward behavior.
- Return and Space use standard button activation. ArrowUp and ArrowDown map to increase/decrease. Backspace maps to decrease.
- The implementation uses SwiftUI's focused key handling on the minimum supported iOS version. If a required key is not delivered by the chosen SwiftUI API on a hardware keyboard, a small `UIKeyCommand` responder bridge forwards only those five keys to the focused panel. No global key handling is used while a text field is focused.
- Clear-name buttons return focus to their associated text field using `FocusState`.
- The Drawer, Palette, and modal controls expose expanded/pressed state. Escape dismisses all modal routes and the Drawer.

#### Feedback and announcements

A committed action sets `FeedbackState` for the affected player for a short duration, animates score scale up/down, applies a brief opposite-color flash, and updates `LiveStatusView`. Pending sequential taps also show `+N`, haptic feedback when available, and a polite pending announcement, but do not create a log or undo state until committed. The first committed interaction sets `hasInteracted` and hides hints on all visible panels.

## Data Models

All models below are value types, `Codable` where persisted, `Equatable`, and designed for deterministic engine tests. Persisted names are normalized to at most 24 user-perceived characters at input and load boundaries. Persisted score logs are normalized to the newest 200 valid entries.

### Enumerations

```swift
enum GameKind: String, Codable { case pickleball, tennis, sequential }
enum PickleballScoringMode: String, Codable { case rally, traditional }
enum ScoreControlStyle: String, Codable { case swipe, history }
enum TennisDeuceRule: String, Codable { case advantage, noAd }
enum SequentialPlayerCount: Int, Codable { case two = 2, three = 3, four = 4 }
enum PlayerID: String, Codable { case left, right, player3, player4 }
enum ScoreActionSource: Codable { case tap, swipeUp, keyboard, accessibility }
enum ModalRoute: Equatable { case settings, history, palette, customColors, resetConfirmation, transitionConfirmation, terms, privacy }
```

`ModalRoute` is UI-only and need not be persisted. The score engine receives semantic commands rather than raw gesture types.

### Match state

```swift
struct MatchState: Codable, Equatable {
    var game: GameKind = .pickleball
    var pickleballMode: PickleballScoringMode = .rally
    var tennisRule: TennisDeuceRule = .advantage
    var scoreStyle: ScoreControlStyle = .swipe
    var targetScore: Int = 11
    var winByTwo = true

    var scores: [PlayerID: Int] = [.left: 0, .right: 0, .player3: 0, .player4: 0]
    var tennisGames: [PlayerID: Int] = [.left: 0, .right: 0]
    var servingSide: PlayerID = .right
    var serverNumber: Int = 2

    var names: [PlayerID: String] = [.left: "", .right: "", .player3: "", .player4: ""]
    var sequentialPlayers: SequentialPlayerCount = .two
    var accumulateSequentialTaps = true

    var palette: PaletteSelection = .builtIn(index: 0)
    var swappedPaletteSides = false
    var customColors = CustomColors(color1: "#FFFFFF", color2: "#7C3AED")
    var fontScale: Double = 1.0
    var isLocked = false
    var hasInteracted = false

    var scoreLog: [ScoreLogEvent] = []
}
```

`MatchState` contains only visible/persisted match state. Undo and redo are held by the session store as `ScoreSnapshot` arrays and are not persisted. Default labels are derived as Player 1/Player 2/Player 3/Player 4 when a name is blank. For two-player Pickleball and Tennis, the reference's empty visual labels remain visually hidden while the derived accessible names remain available.

### Score snapshots and history

```swift
struct ScoreSnapshot: Equatable {
    var scores: [PlayerID: Int]
    var tennisGames: [PlayerID: Int]
    var servingSide: PlayerID
    var serverNumber: Int
    var scoreLog: [ScoreLogEvent]
}

struct ScoreLogEvent: Codable, Equatable, Identifiable {
    var id: UUID
    var moveNumber: Int
    var player: PlayerID
    var detail: String
    var resultingScoreText: String
    var timestamp: Date?
    var paletteMarker: PaletteMarker
}

struct PendingPoints: Equatable {
    var player: PlayerID?
    var count: Int = 0
}
```

A committed scoring transition pushes the pre-transition `ScoreSnapshot` to the undo stack, clears redo after a new action, mutates match state, and records one log event. Sequential accumulation pushes one snapshot and one log event for the whole committed count. A different sequential player, history opening, reset, or a timer expiry commits pending points before proceeding.

### Presentation, feedback, and persistence models

```swift
struct PresentationState: Equatable {
    var drawerIsOpen = false
    var modal: ModalRoute?
    var pendingTransition: PendingTransition?
    var customColorDraft: CustomColors?
}

struct FeedbackState: Equatable {
    var affectedPlayer: PlayerID?
    var direction: FeedbackDirection?
    var sequence = 0
}

struct PersistedMatchEnvelope: Codable {
    var schemaVersion = 1
    var match: MatchState
}
```

The persistence adapter decodes the envelope, validates each field, and falls back independently to the default value for invalid fields. In particular:

- Scores and tennis games must be integers in `0...999`.
- Target score must be `1...99`, otherwise 11 is used.
- Enumerated options must be known raw values.
- Names are strings truncated to 24 characters.
- Colors must match `#[0-9A-Fa-f]{6}`.
- Font scale is rounded to one decimal place and clamped to `0.4...2.0`.
- Player count is 2, 3, or 4.
- Score logs keep only valid events and the newest 200.

The persisted envelope is stored under a single versioned key in `UserDefaults`. Saving occurs after every committed score, configuration change, name edit, palette change, lock change, font change, and confirmed reset/transition. Load and save failures are swallowed after logging only to the development diagnostic channel; the active session continues.

### Scoring domain model

`ScoreEngine` exposes pure operations for `score`, `decrease`, `undo`, `redo`, `reset`, `commitPending`, and rule evaluation.

#### Pickleball

- Rally mode increments the selected side for every accepted scoring interaction.
- Traditional mode starts with right side serving and server number 2. A serving-side action increments that side and retains the server. A non-serving action changes server 2 to server 1 without scoring, then changes server 1 to the other side's server 1 without scoring.
- Target score is clamped to 1...99. Winner is true when the target is reached and either win-by-two is disabled or the leading margin is at least two.
- A winner blocks increases. Direct decrease or reset can remove the winner state.

#### Tennis

Store raw point counts and completed games. The display formatter maps point states to `0`, `15`, `30`, `40`, or `AD`.

- Advantage rule: at 40–40 display Deuce; the next point gives AD; an opponent point from AD returns to Deuce; a second point with AD wins the game.
- No-ad rule: at 40–40, the next point wins the game.
- Winning a game increments the selected player's completed game count, resets raw points to zero, records a game event, and announces the count.
- Direct decrease under Swipe_Controls reverses raw points first; at zero raw points it reverses one completed game when available. History_Controls uses snapshots instead.

#### Sequential mode

Sequential mode hides target and winner indicators and exposes two, three, or four visible players. Each immediate point or committed pending group increments the selected player's score up to 999. When accumulation is enabled, rapid points for one player are shown as `+N` and commit after 1,100 milliseconds. A different player or opening History commits the existing group first. Disabling accumulation commits each point immediately. Reducing the player count hides removed panels, zeroes removed-player scores, and clears undo/redo state.

### Layout model

`LayoutMetrics` is derived from the available root size:

- Two players: portrait is a vertical split with Player 1 above Player 2; landscape is a horizontal split with Player 1 left and Player 2 right.
- Three players: portrait is one vertical column; landscape is one horizontal row.
- Four players: two-by-two grid in both orientations.
- Score typography uses a clamped size derived from the minimum dimension and `fontScale`, with smaller bounds for three/four panels. Use tabular numerals and scale down only within the specified 40%...200% user range.
- The root uses `GeometryReader` and safe-area insets rather than hard-coded device dimensions. Score panels remain equal-sized and the root never scrolls.

### Palette and contrast model

`PaletteDefinition` stores side background and text tokens. The six built-in palettes use the reference's Black & White, Green & White, Red & White, Red & Black, Blue & Red, and Gold & Navy assignments. Swap exchanges side assignments without touching match data. Custom Colors stores two validated colors, assigns them to the two sides, and chooses contrasting text using relative luminance with a WCAG-style contrast check; if neither candidate passes the target contrast, use the higher-contrast black/white candidate. Sequential panels alternate assignments for three players and use checkerboard assignment for four players.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system, essentially a formal statement about what the system should do. Properties bridge the human-readable requirements and executable correctness guarantees.*

The properties below target the pure score engine, state projections, palette service, pending-point state machine, and persistence sanitizer. Each property is implemented as one SwiftCheck property test with at least 100 generated cases. UI layout, exact copy, accessibility-tree presence, animation, storage availability, and offline execution remain example, integration, or smoke tests in the testing strategy.

### Property 1: Semantic score commands follow the selected scoring rule

For all valid unlocked MatchState values and active players, applying one accepted semantic increase command SHALL produce exactly the selected game's prescribed result: the selected side gains a point in Pickleball Rally and Sequential immediate mode, the serving-side/side-out state machine is followed in Traditional mode, and the Tennis point state is advanced under the selected deuce rule.

**Validates: Requirements 2.1, 3.1, 3.5, 5.10**

### Property 2: Gesture classification is vertical, directional, and thresholded

For all generated drag translations, a score gesture SHALL be classified as increase only when its upward vertical movement is greater than 35 logical points and dominates horizontal movement, classified as decrease only when its downward vertical movement is greater than 35 logical points and dominates horizontal movement, and otherwise classified as no score gesture.

**Validates: Requirements 2.2, 2.3**

### Property 3: Direct decrease is bounded and game-aware

For all valid unlocked states using Swipe_Controls, a direct decrease SHALL never make a score negative; it SHALL reduce a nonzero raw/displayed score by one, and for Tennis at zero points it SHALL reduce a completed game only when one exists.

**Validates: Requirements 2.3, 4.7, 4.8**

### Property 4: Undo restores the preceding reversible snapshot

For all valid states and committed scoring actions that create an undo snapshot, applying Undo SHALL restore the complete preceding scores, Tennis game counts, Server_State, and Score_Log, and SHALL make the undone post-action state available to Redo.

**Validates: Requirements 2.4, 4.9, 8.7**

### Property 5: Score bounds and lock guard are invariant

For all valid score commands and all generated sequences of direct score mutations, every score SHALL remain within 0...999; for all locked MatchState values, applying any scoring, reset, Quick Undo, Undo, or Redo command SHALL leave MatchState and Score_Log unchanged.

**Validates: Requirements 2.11, 2.12, 8.13**

### Property 6: Pickleball terminal determination respects target and margin

For all valid Pickleball states, a side at or above the configured target SHALL be a Winner exactly when win-by-two is disabled or that side leads by at least two; a state at the target with only a one-point lead under win-by-two SHALL remain nonterminal and accept a subsequent valid increase.

**Validates: Requirements 3.2, 3.3, 3.8**

### Property 7: Traditional side-out transitions preserve scores when appropriate

For all valid Traditional_Mode states, a non-serving scoring interaction SHALL leave both scores unchanged, change Server 1 to Server 2 for the same side, and change Server 2 to Server 1 for the opposite side; a serving-side interaction SHALL increment the serving side and preserve its server number unless the state becomes terminal.

**Validates: Requirements 3.5, 3.6, 3.7**

### Property 8: Pickleball target and win-by-two updates are normalized and score-preserving

For all integer target inputs and valid Pickleball states, target normalization SHALL produce a value in 1...99 and map invalid/out-of-range input to 11; for all valid scores, toggling win-by-two SHALL preserve scores while immediately recalculating Winner eligibility.

**Validates: Requirements 3.9, 3.10**

### Property 9: Tennis transitions agree with the deuce-rule model

For all valid Tennis point states and generated point sequences, the engine SHALL match a small reference model: Advantage mode SHALL move 40–40 through Deuce and AD, return AD-versus-40 to Deuce when the 40-side scores, and require two points after Deuce; No-Ad mode SHALL award the game to the next scorer at Deuce. A completed game SHALL increment the winner's game count and reset both raw point states.

**Validates: Requirements 4.2, 4.4, 4.5, 4.6, 4.10**

### Property 10: Tennis display formatting is canonical

For all valid Tennis point states, each side's displayed value SHALL be one of `0`, `15`, `30`, `40`, or `AD`, `AD` SHALL appear only for the advantaged side, Deuce SHALL appear for the Advantage_Rule 40–40 state, and the completed game labels SHALL equal the stored game counts.

**Validates: Requirements 4.1, 4.2, 4.3**

### Property 11: Sequential pending points commit atomically

For all valid Sequential_Mode states with accumulation enabled and generated same-player tap sequences, pending `+N` SHALL equal the number of accepted taps while committed score, Score_Log, and Undo_Stack remain unchanged; when the controlled accumulation window expires, exactly N points, one Score_Log event, and one Undo_Stack snapshot SHALL be committed. If the next tap selects a different player, the first player's pending group SHALL commit before the second player's pending group starts.

**Validates: Requirements 5.6, 5.7, 5.8**

### Property 12: Sequential player-count transitions clear removed state

For all valid Sequential_Mode states, reducing the active player count SHALL hide and zero every removed player's score, discard pending points for removed players, and clear Undo_Stack and Redo_Stack without changing the remaining players' scores.

**Validates: Requirements 5.12**

### Property 13: Names are bounded and default labels are stable

For all generated Unicode name inputs and active player identifiers, normalization SHALL retain no more than 24 user-perceived characters, apply the normalized text immediately when nonempty, expose a clear action only when text is present, and derive the corresponding `Player N` label when the normalized name is empty.

**Validates: Requirements 5.5, 6.7**

### Property 14: Font scale stays within the specified bounds

For all valid font scales in 0.4...2.0 and all sequences of increase/decrease commands, font scale SHALL change by 0.1 per accepted command, never fall below 0.4 or exceed 2.0, and report the corresponding boundary control as disabled-looking.

**Validates: Requirements 6.9, 6.10**

### Property 15: Palette assignment preserves contrast and non-color state

For all valid built-in or custom palette selections and visible player counts, every visible panel SHALL receive a defined background/text assignment meeting the contrast rule; swapping twice SHALL restore the original assignment, and a single swap SHALL leave scores, names, game rules, and player count unchanged.

**Validates: Requirements 1.6, 7.2, 7.3, 7.6, 7.8**

### Property 16: Custom palette drafts are isolated and transactional

For all valid committed palettes and generated valid draft color edits, changing a draft SHALL update only the draft preview, while Cancel or overlay dismissal SHALL restore the exact previously committed palette; Apply SHALL make the two draft colors active and mark the custom palette active.

**Validates: Requirements 7.4, 7.5, 7.6, 7.7**

### Property 17: History projection is newest-first and bounded

For all valid Score_Log arrays, the history projection SHALL show the newest event first, include every required event field when present, show the required empty-state text when there are no events, and retain no more than the newest 200 events after appending.

**Validates: Requirements 8.1, 8.4, 8.5, 11.7**

### Property 18: Redo is the inverse of Undo until a new action

For all valid states with a committed reversible action, Undo followed by Redo SHALL restore the post-action snapshot and log; after Undo, any new committed scoring action SHALL clear Redo_Stack.

**Validates: Requirements 8.8, 8.9**

### Property 19: Reset is a complete transition or a no-op

For all progressed unlocked MatchState values, confirmed reset SHALL produce zero active scores and Tennis game counts, the initial right-serving Server_State `0–0–2`, empty Undo_Stack, Redo_Stack, and Score_Log, and no open confirmation modal; canceled, overlay-dismissed, or no-progress reset SHALL leave MatchState unchanged.

**Validates: Requirements 8.10, 8.11, 8.12**

### Property 20: Confirmed transitions reset only the required match state

For all progressed states and different requested games or Pickleball scoring modes, a confirmed transition SHALL reset scores, Tennis game counts, Server_State, Undo_Stack, Redo_Stack, and Score_Log, select the requested mode, and preserve unrelated preferences; cancel or overlay dismissal SHALL restore the exact prior state and selection.

**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 21: Accessible state descriptions reflect the model

For all valid MatchState values, the accessible label projection for each visible Score_Panel and relevant control SHALL include the applicable displayed score, player label, Winner/Server_State/Tennis deuce state, lock state, and selected configuration description, without reporting a state that is absent from the model.

**Validates: Requirements 10.1, 10.2, 10.6**

### Property 22: Persistence round trips valid visible state and sanitizes invalid fields

For all valid MatchState values, encoding then decoding SHALL restore equivalent visible scores, settings, names, colors, font scale, lock state, and Score_Log; for all persisted envelopes with independently invalid fields, valid fields SHALL survive while invalid fields SHALL fall back to their specified defaults/current valid values, and the retained log SHALL contain at most 200 events.

**Validates: Requirements 11.1, 11.2, 11.3, 11.4, 11.7**

## Error Handling

### User input and scoring

- Ignore score commands for hidden player IDs, inactive panels, invalid target values, or locked state.
- Clamp direct scores to `0...999`; do not wrap or produce negative values.
- Treat malformed gesture translations, zero-length drags, horizontal drags, and drags at or below 35 points as no-op gestures.
- Ignore unsupported keyboard keys and do not intercept keys while a text field is editing.
- A completed winner rejects increases but continues to allow the specified score-reducing behavior and reset.
- If a timer fires after the player count or game changed, the store validates the pending player/mode before committing and otherwise discards the stale pending group.

### Configuration and modal transactions

- Normalize target score, font scale, names, colors, player count, and enum raw values at the command boundary.
- Keep draft palette edits outside `MatchState` until Apply succeeds.
- If a requested game/rule change is canceled, restore both the visible selector and the prior state. Do not persist the unconfirmed selection.
- If a modal route is already open, a new route command is ignored unless it is an explicit replacement from the current flow. Escape and permitted overlay taps are idempotent.
- If a modal cannot fit its content at the current size, constrain the card to the safe viewport and allow its inner content to scroll. The underlying scoreboard remains unchanged.

### Persistence

- Missing persistence uses default `MatchState`.
- Decode failures, unknown schema versions, malformed JSON/Data, invalid individual fields, and invalid log entries fall back field-by-field rather than rejecting the whole match.
- UserDefaults read/write errors, quota failures, and unavailable storage do not surface as scoring failures. The store continues in memory and retries on the next eligible save.
- Undo/redo and timer state are never reconstructed from persistence. A reload restores visible match state and log only, matching the existing requirements assumption.

### Accessibility, haptics, and platform capability

- If VoiceOver is unavailable, visible feedback and ordinary UI behavior remain unchanged.
- If haptics are unavailable or denied, the transition still commits and announces through the accessibility status path.
- If a hardware keyboard is unavailable, touch, swipe, button activation, and VoiceOver actions remain complete alternatives.
- If Reduce Motion is enabled, replace scale animations with a short non-motion flash while preserving the state update and announcement.
- If a color cannot be parsed or has insufficient contrast, reject the draft or fall back to the contrasting black/white text choice; never render unreadable text intentionally.

## Testing Strategy

The testing plan uses a dual approach: pure domain tests verify universal behavior over generated inputs, while example-based UI and integration tests verify native rendering, exact copy, timing, persistence boundaries, and device behavior.

### Test targets and tools

- **Unit/domain target:** `ScoreKeeperCoreTests` tests `ScoreEngine`, gesture classification, formatters, palette/contrast service, name and numeric normalization, state projections, and persistence sanitization without SwiftUI.
- **Property-based testing:** Use [SwiftCheck](https://github.com/typelift/SwiftCheck) only in the test target. Add it through Xcode's Swift Package Manager using the repository URL and an "Up to Next Major Version" requirement so Xcode resolves the latest compatible release instead of pinning a stale version. The application target has no third-party runtime dependency.
- **Unit assertion framework:** Use Apple's XCTest or Swift Testing, whichever matches the chosen Xcode baseline. SwiftCheck properties may be hosted in either test framework.
- **UI target:** `ScoreKeeperUITests` uses XCUITest/accessibility identifiers to verify controls, labels, modal dismissal, focus, keyboard events, orientation, and safe-area layout.
- **Snapshot target:** Use XCTest screenshot attachments and deterministic view-host tests. A third-party snapshot library is not required; screenshots are reviewed for representative device/orientation states.
- **Integration target:** Exercise `LocalStateStore` with an isolated UserDefaults suite, process/relaunch behavior where supported, failing-storage doubles, and offline execution.

### Property-test configuration

- Implement exactly one SwiftCheck property test per numbered correctness property above.
- Configure every property for at least 100 successful generated cases. Keep the minimum at 100 even when a generator uses filtering; prefer constrained generators to avoid discarding most cases.
- Define `Arbitrary` generators for valid MatchState, Tennis point states, server states, ScoreLogEvent, palettes, color pairs, gesture translations, names, command sequences, and malformed persistence fields. Provide shrinking so failures report a minimal state and command sequence.
- Use a deterministic seed in CI when supported and include the seed/counterexample in a failure report.
- Tag each test with a comment in this exact form, using the property text as the tag: `Feature: score-keeper-recreation, Property N: <property text>`.
- For Property 9, compare the engine with a deliberately small reference model rather than duplicating production implementation branches.
- For Property 11, use an injected clock/timer scheduler so the 1,100 ms accumulation rule is tested without sleeping.

### Unit and example coverage

- Verify fresh defaults, initial server state, exact target/font bounds, exact footer/legal copy, empty history text, and palette names.
- Verify all keyboard mappings, including ArrowUp, Enter, Space, ArrowDown, Backspace, and Escape, with text-field focus exclusions.
- Verify 0-score direct-decrease no-ops, Tennis game reversal, winner blocking, traditional server branches, No-Ad deuce, Advantage deuce/AD, pending-point decrease, and removed-player cleanup.
- Verify visual feedback emits one event per committed action, first interaction hides every visible hint, and pending taps do not create a log until commit.
- Verify settings conditionally show the correct controls, name clear returns focus, Drawer/Palette outside taps dismiss, and modal overlay/close/Escape paths preserve state.

### UI, orientation, and accessibility coverage

Run representative UI/snapshot cases on at least one compact iPhone and one large iPhone simulator in portrait and landscape:

- Initial two-player portrait and landscape arrangements.
- Sequential two-player, three-player, and four-player arrangements in both orientations.
- Safe-area control placement above the home indicator and below the top inset.
- Large-font settings and long names/history/legal content without clipped controls.
- All six built-in palettes, custom colors, Swap, Winner/server indicators, pending `+N`, and locked controls.
- Drawer open/closed, Palette open, Settings, History, Reset confirmation, transition confirmation, Terms, Privacy, and Custom Colors.
- VoiceOver/accessibility tree checks for score panels, all action controls, names/numeric inputs, expanded state, lock pressed state, modal traits, and polite announcements.
- Dynamic Type and Reduce Motion checks. Score typography may remain intentionally display-scaled, but modal/control text must remain readable and scrollable.

### Persistence and offline coverage

- Launch with no stored state and assert defaults.
- Save a representative match containing scores, Tennis games, server state, names, palette/custom colors, font scale, lock, options, and 200 log events; relaunch and assert visible equivalence.
- Inject malformed fields independently and assert field-level fallback without losing valid fields.
- Inject a failing persistence adapter and assert scoring continues without a user-facing storage failure.
- Disable network access in the simulator/device and exercise scoring, settings, history, palette, modals, and accessibility. The app must not attempt a network request for core behavior.
- Verify the app target contains no analytics, account, or network dependency and all visible copy/assets are bundled locally.

### Requirement traceability

Every UI test name should include the requirement clause it covers. Every property test should include its numbered design property and requirement references from the design document. The implementation review should reject a change that introduces a new score mutation outside `ScoreEngine` or a new persistence write outside `ScoreKeeperStore`/`LocalStateStore`, because those would bypass the shared correctness and accessibility paths.
