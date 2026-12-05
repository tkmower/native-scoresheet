# Implementation Plan: Score Keeper Recreation

## Overview

Build the reference Score Keeper as a native Swift/SwiftUI iOS application. Keep scoring, normalization, persistence sanitization, palette assignment, pending-point behavior, and transition rules in a testable domain layer. Make SwiftUI views projections of one `@MainActor` store so touch, swipe, keyboard, VoiceOver, and button actions share the same state-transition path.

Implementation prompts must build incrementally, preserve the observable behavior in `requirements.md`, and use the native platform mapping in `design.md`. Test-only subtasks are optional and marked with `*`; core implementation subtasks are required.

## Tasks

- [ ] 1. Establish the native iOS project and deterministic core foundations
  - [ ] 1.1 Create the SwiftUI iOS application and test targets
    - Create the native app target, SwiftUI app entry point, application module, unit-test target, and XCUITest target under the new native project structure.
    - Bundle all visible copy and assets locally, keep the core app free of network services, and configure a repeatable scheme for unit and UI tests.
    - _Requirements: 1.1, 1.2, 11.6, 11.8_

  - [ ] 1.2 Define the Codable domain models and default MatchState
    - Add `GameKind`, `PickleballScoringMode`, `ScoreControlStyle`, `TennisDeuceRule`, `SequentialPlayerCount`, `PlayerID`, `ScoreActionSource`, and the state models described in the design.
    - Implement `MatchState` defaults for Rally Pickleball, 0–0, target 11, win-by-two, Swipe Controls, Black & White, unlocked state, 100% font scale, initial right-serving Server 2, empty names, and empty log.
    - Implement `ScoreSnapshot`, `ScoreLogEvent`, `PendingPoints`, `PresentationState`, `FeedbackState`, `PendingTransition`, palette/custom-color models, and `PersistedMatchEnvelope` as value types with the required `Codable`/`Equatable` behavior.
    - _Requirements: 1.1, 3.4, 6.3–6.6, 8.1–8.5, 11.1–11.3_

  - [ ] 1.3 Implement input normalization and field-level validation
    - Normalize scores and Tennis games to `0...999`, target score to `1...99` with invalid values falling back to 11, font scale to `0.4...2.0` in 0.1 increments, and names to 24 user-perceived characters.
    - Validate enum raw values, player counts, six-digit hex colors, and log entries independently so invalid persisted fields fall back without discarding valid fields.
    - Provide default-label derivation for blank names and retain only the newest 200 valid log events.
    - _Requirements: 3.9, 5.5, 6.7, 6.9, 6.10, 7.6, 11.4, 11.7_

  - [ ]* 1.4 Add domain test infrastructure and generated fixtures
    - Add SwiftCheck to the test target through Xcode Swift Package Manager using the latest compatible release with an “Up to Next Major Version” requirement; do not add it to the application target or pin a stale release.
    - Add constrained generators and shrinking for valid MatchState values, player IDs, Tennis states, server states, palettes, colors, gestures, Unicode names, score logs, command sequences, and malformed persisted fields.
    - Add an injected clock/scheduler fixture for the 1,100 ms sequential accumulation window and configure each property test for at least 100 successful cases.
    - _Requirements: 2.1–2.4, 3.1–3.10, 4.1–4.10, 5.5–5.12, 7.2–7.8, 8.1–8.13, 9.1–9.6, 11.1–11.7_

- [ ] 1.5 Checkpoint - Ensure the native targets and core model tests pass
  - Ensure the app and test targets build, defaults and normalization tests pass, and ask the user if questions arise.

- [ ] 2. Implement shared commands, gesture classification, and score guards
  - [ ] 2.1 Implement semantic commands and engine result contracts
    - Add `ScoreCommand`, `UICommand`, `EngineResult`, transition effects, and score-log/persistence effect metadata as defined by the design.
    - Define the pure `ScoreEngine` entry points for score, decrease, undo, redo, reset, pending commit, rule changes, and player-count changes without allowing views to mutate MatchState directly.
    - _Requirements: 2.1–2.12, 8.6–8.13, 9.1–9.6_

  - [ ] 2.2 Implement thresholded vertical gesture classification
    - Classify only vertical translations whose absolute vertical movement is greater than 35 logical points and dominates horizontal movement.
    - Map upward movement to increase, downward movement to decrease, and all horizontal, zero-length, or threshold-boundary movements to no-op.
    - _Requirements: 2.2, 2.3_

  - [ ]* 2.3 Write the gesture-classification property test
    - **Property 2: Gesture classification is vertical, directional, and thresholded.** Generate translations and assert that only dominant movements beyond 35 points produce increase/decrease commands.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 2: Gesture classification is vertical, directional, and thresholded` and run at least 100 successful cases.
    - **Validates: Requirements 2.2, 2.3**

  - [ ] 2.4 Implement common active-player, lock, winner, and score-bound guards
    - Reject hidden/inactive player IDs, unsupported keys, locked score mutations, and increases after a winner while allowing the specified score-reducing paths and reset.
    - Clamp directly accumulated scores to `0...999`, keep scores nonnegative, and ensure rejected commands produce no Score_Log event or persistence mutation.
    - _Requirements: 2.11, 2.12, 5.1, 8.13_

  - [ ]* 2.5 Write the score-bound and lock-guard property test
    - **Property 5: Score bounds and lock guard are invariant.** Generate score mutations and locked commands; assert scores remain in `0...999` and locked scoring/reset/undo/redo leave MatchState and Score_Log unchanged.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 5: Score bounds and lock guard are invariant` and run at least 100 successful cases.
    - **Validates: Requirements 2.11, 2.12, 8.13**

  - [ ]* 2.6 Write the bounded-name and default-label property test
    - **Property 13: Names are bounded and default labels are stable.** Generate Unicode names, normalize them to 24 user-perceived characters, expose clear only for nonempty names, and derive `Player N` for empty names.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 13: Names are bounded and default labels are stable` and run at least 100 successful cases.
    - **Validates: Requirements 5.5, 6.7**

- [ ] 2.7 Checkpoint - Ensure shared command and guard tests pass
  - Ensure gesture classification, lock handling, score bounds, and normalization tests pass before implementing game-specific scoring.

- [ ] 3. Implement Pickleball Rally and Traditional scoring
  - [ ] 3.1 Implement Pickleball scoring transitions
    - Implement Rally mode point awards, target/win-by-two winner detection, winner blocking, and score-reduction recovery.
    - Implement Traditional mode’s initial right-side Server 2 state, serving-side scoring, Server 1 to Server 2 transitions, Server 2 side-out transitions, server indicators, and terminal winner handling.
    - Normalize Play To and apply Win by 2 changes immediately without changing scores.
    - _Requirements: 2.1, 3.1–3.10_

  - [ ]* 3.2 Write the Pickleball terminal-determination property test
    - **Property 6: Pickleball terminal determination respects target and margin.** Generate valid target/score/margin combinations and verify winner eligibility, win-by-two continuation, and subsequent valid increases.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 6: Pickleball terminal determination respects target and margin` and run at least 100 successful cases.
    - **Validates: Requirements 3.2, 3.3, 3.8**

  - [ ]* 3.3 Write the Traditional side-out property test
    - **Property 7: Traditional side-out transitions preserve scores when appropriate.** Verify non-serving Server 1/Server 2 branches preserve scores and serving-side actions increment only the serving side.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 7: Traditional side-out transitions preserve scores when appropriate` and run at least 100 successful cases.
    - **Validates: Requirements 3.5–3.7**

  - [ ]* 3.4 Write the target and Win by 2 normalization property test
    - **Property 8: Pickleball target and win-by-two updates are normalized and score-preserving.** Verify target fallback to 11, valid `1...99` bounds, and score preservation while winner eligibility is recalculated.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 8: Pickleball target and win-by-two updates are normalized and score-preserving` and run at least 100 successful cases.
    - **Validates: Requirements 3.9, 3.10**

  - [ ]* 3.5 Add example-based Pickleball engine tests
    - Cover fresh Rally and Traditional states, target 1 and 99, win-by-two at one-point and two-point leads, winner blocking, direct decrease recovery, all server branches, and invalid target input.
    - Assert exact Score_Log details and server/winner announcements for representative transitions.
    - _Requirements: 3.1–3.10, 8.5, 10.3_

- [ ] 4. Implement Tennis point, game, deuce, and advantage scoring
  - [ ] 4.1 Implement the Tennis engine and display formatter
    - Store raw point states and completed game counts, format points as `0`, `15`, `30`, `40`, or `AD`, and expose `Games: N` labels.
    - Implement Advantage deuce/AD transitions, the two-point game requirement, the AD-versus-40 return to Deuce, and No-Ad next-point game wins.
    - Implement game completion logging, game-count announcements, point reset, and Swipe Controls decrease behavior for raw points and completed games.
    - _Requirements: 2.1, 4.1–4.10_

  - [ ]* 4.2 Write the Tennis transition-model property test
    - **Property 9: Tennis transitions agree with the deuce-rule model.** Compare generated Advantage and No-Ad sequences with a small independent reference model, including game completion and raw-point reset.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 9: Tennis transitions agree with the deuce-rule model` and run at least 100 successful cases.
    - **Validates: Requirements 4.2, 4.4–4.6, 4.10**

  - [ ]* 4.3 Write the Tennis display-formatting property test
    - **Property 10: Tennis display formatting is canonical.** Verify legal point strings, exclusive AD display, Deuce at Advantage 40–40, and game labels matching stored counts.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 10: Tennis display formatting is canonical` and run at least 100 successful cases.
    - **Validates: Requirements 4.1–4.3**

  - [ ]* 4.4 Add example-based Tennis engine tests
    - Cover 0/15/30/40 progression, Advantage Deuce and AD, AD-versus-40 reversal, No-Ad deuce, game-count increment/reset, direct decrease, and History Controls delegating decrease to snapshots.
    - _Requirements: 4.1–4.10_

  - [ ]* 4.5 Write the direct-decrease property test
    - **Property 3: Direct decrease is bounded and game-aware.** Generate valid unlocked Swipe Controls states and verify decreases never go below zero, reduce nonzero raw/displayed scores by one, and reduce a Tennis completed game only from zero raw points when a game exists.
    - Put this property in its own test file so it can run independently from the example-based Tennis tests. Tag it exactly as `Feature: score-keeper-recreation, Property 3: Direct decrease is bounded and game-aware` and run at least 100 successful cases.
    - **Validates: Requirements 2.3, 4.7, 4.8**

- [ ] 5. Implement Sequential no-maximum scoring and pending points
  - [ ] 5.1 Implement Sequential mode state transitions
    - Implement two-, three-, and four-player active sets, default labels, immediate scoring, score cap, and absence of target/winner indicators.
    - Implement Accumulate Taps pending `+N`, injected 1,100 ms expiration, same-player grouping, different-player synchronous commit, pending decrease to zero, and immediate mode when accumulation is disabled.
    - Reducing player count must hide and zero removed players and clear pending, undo, and redo state without changing remaining players.
    - _Requirements: 5.1–5.12_

  - [ ]* 5.2 Write the Sequential pending-point atomicity property test
    - **Property 11: Sequential pending points commit atomically.** Generate same-player tap sequences and different-player switches; assert pending totals remain uncommitted until commit, then produce exactly one grouped score/log/undo transition.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 11: Sequential pending points commit atomically` and run at least 100 successful cases with the injected scheduler.
    - **Validates: Requirements 5.6–5.8**

  - [ ]* 5.3 Write the Sequential player-count cleanup property test
    - **Property 12: Sequential player-count transitions clear removed state.** Generate valid Sequential states and lower player counts; assert removed scores/pending state are cleared and undo/redo are discarded while remaining scores persist.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 12: Sequential player-count transitions clear removed state` and run at least 100 successful cases.
    - **Validates: Requirements 5.12**

  - [ ]* 5.4 Add example-based Sequential engine tests
    - Cover each player count, portrait/landscape-visible player sets, grouped taps, timer expiry, different-player flush, pending decrease, disabled accumulation, 999 cap, and removed-player cleanup.
    - _Requirements: 5.1–5.12_

- [ ] 6. Implement undo, redo, reset, history projection, and safe transitions
  - [ ] 6.1 Implement reversible snapshots and undo/redo
    - Push pre-transition snapshots for committed score changes, restore scores/Tennis games/Server_State/Score_Log on Undo, restore them on Redo, and clear Redo after a new committed action.
    - Treat History Controls downward actions as Undo and ensure Quick Undo, modal Undo, and modal Redo use the same engine path.
    - _Requirements: 2.4, 4.9, 8.6–8.9_

  - [ ] 6.2 Implement reset and configuration-transition state machines
    - Define match-progress detection, reset confirmation state, complete confirmed reset, no-progress reset no-op, and locked reset blocking.
    - Define game and Pickleball mode transition requests, pending confirmation, cancellation/overlay dismissal restoration, confirmed match reset, requested selection, and retention of unrelated preferences.
    - _Requirements: 8.10–8.13, 9.1–9.6_

  - [ ] 6.3 Integrate pending-point flushes with history and transitions
    - Commit Sequential pending points synchronously before opening History, resetting, switching games/modes, changing player count, or otherwise leaving the active scoring context.
    - Ensure stale timer callbacks cannot commit points after a game/player-count transition.
    - _Requirements: 5.7–5.9, 5.12, 8.1, 9.1–9.5_

  - [ ]* 6.4 Write the undo snapshot property test
    - **Property 4: Undo restores the preceding reversible snapshot.** Generate committed actions and assert Undo restores scores, Tennis games, Server_State, and Score_Log while making the post-action state redoable.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 4: Undo restores the preceding reversible snapshot` and run at least 100 successful cases.
    - **Validates: Requirements 2.4, 4.9, 8.7**

  - [ ]* 6.5 Write the Undo/Redo inverse property test
    - **Property 18: Redo is the inverse of Undo until a new action.** Verify Undo followed by Redo restores the post-action snapshot and that a new committed action clears Redo.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 18: Redo is the inverse of Undo until a new action` and run at least 100 successful cases.
    - **Validates: Requirements 8.8, 8.9**

  - [ ]* 6.6 Write the reset transaction property test
    - **Property 19: Reset is a complete transition or a no-op.** Verify confirmed reset clears active scores, Tennis games, server state, stacks, and log, while canceled, dismissed, locked, and no-progress resets preserve state.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 19: Reset is a complete transition or a no-op` and run at least 100 successful cases.
    - **Validates: Requirements 8.10–8.12**

  - [ ]* 6.7 Write the safe game/rule transition property test
    - **Property 20: Confirmed transitions reset only the required match state.** Verify confirmed game/mode changes reset match data and select the request while preserving unrelated preferences; cancellation restores the exact prior state.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 20: Confirmed transitions reset only the required match state` and run at least 100 successful cases.
    - **Validates: Requirements 9.1–9.5**

  - [ ]* 6.8 Add example-based history/reset/transition tests
    - Cover newest-first history, empty history, locked controls, every confirmation dismissal path, no-progress reset, pending-point flush, current-game/rule no-op, and exact Score_Log removal/restoration.
    - _Requirements: 8.1–8.13, 9.1–9.6_

  - [ ]* 6.9 Write the semantic command property test
    - **Property 1: Semantic score commands follow the selected scoring rule.** Generate valid unlocked states and active players and verify one accepted increase follows Rally, Traditional, Tennis, and Sequential rules.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 1: Semantic score commands follow the selected scoring rule` and run at least 100 successful cases.
    - **Validates: Requirements 2.1, 3.1, 3.5, 5.10**

  - [ ]* 6.10 Write the history projection property test
    - **Property 17: History projection is newest-first and bounded.** Generate logs and assert newest-first order, required event fields, empty-state text, and retention of no more than 200 newest events.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 17: History projection is newest-first and bounded` and run at least 100 successful cases.
    - **Validates: Requirements 8.1, 8.4, 8.5, 11.7**

- [ ] 6.11 Checkpoint - Ensure all domain scoring and transition tests pass
  - Ensure Pickleball, Tennis, Sequential, history, reset, transition, property-based, and example-based domain tests pass before building the SwiftUI projection.

- [ ] 7. Implement palettes, contrast, and local persistence
  - [ ] 7.1 Implement built-in/custom palette assignment and contrast service
    - Add the six named palettes with previews, active selection, Swap, custom draft colors, split preview, transactional Apply/Cancel/dismissal, and side-assignment rules for two, three, and four panels.
    - Assign contrasting opposite text colors using validated color values and relative luminance; keep scores, names, rules, and player count unchanged during palette operations.
    - _Requirements: 1.6, 7.1–7.8_

  - [ ]* 7.2 Write the palette assignment property test
    - **Property 15: Palette assignment preserves contrast and non-color state.** Generate palette selections and visible player counts; verify every visible panel has a valid contrasting assignment, double Swap restores assignments, and Swap preserves non-color match state.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 15: Palette assignment preserves contrast and non-color state` and run at least 100 successful cases.
    - **Validates: Requirements 1.6, 7.2, 7.3, 7.6, 7.8**

  - [ ]* 7.3 Write the custom-palette transaction property test
    - **Property 16: Custom palette drafts are isolated and transactional.** Verify draft edits affect only the preview, Cancel/dismissal restores the committed palette, and Apply activates both colors as the custom palette.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 16: Custom palette drafts are isolated and transactional` and run at least 100 successful cases.
    - **Validates: Requirements 7.4–7.7**

  - [ ]* 7.4 Add example-based palette and contrast tests
    - Verify all six exact palette names, previews, active markers, Swap behavior, sequential alternation/checkerboard assignment, invalid color fallback, and readable custom text choices.
    - _Requirements: 1.6, 7.1–7.8_

  - [ ] 7.5 Implement LocalStateStore and persistence sanitization
    - Store a versioned Codable envelope in `UserDefaults`, load field-by-field with defaults for invalid data, save after committed score/configuration mutations, and swallow unavailable-storage failures for the active session.
    - Exclude Undo_Stack, Redo_Stack, pending timers, and modal presentation from persistence while retaining visible match state and Score_Log.
    - _Requirements: 6.7, 6.9, 6.10, 7.2, 8.1–8.5, 11.1–11.8_

  - [ ]* 7.6 Write the persistence round-trip and sanitization property test
    - **Property 22: Persistence round trips valid visible state and sanitizes invalid fields.** Verify valid visible state round-trips and independently invalid fields fall back without losing valid data; retained logs never exceed 200 events.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 22: Persistence round trips valid visible state and sanitizes invalid fields` and run at least 100 successful cases.
    - **Validates: Requirements 11.1–11.4, 11.7**

  - [ ]* 7.7 Add persistence boundary tests
    - Use an isolated UserDefaults suite to test fresh defaults, representative reload equivalence, malformed data, invalid individual fields, unavailable storage doubles, 200-event truncation, and exclusion of session-only undo/redo state.
    - _Requirements: 11.1–11.8_

- [ ] 8. Implement the main-actor store and shared mutation pipeline
  - [ ] 8.1 Implement ScoreKeeperStore
    - Create the `@MainActor` store with MatchState, PresentationState, FeedbackState, undo/redo stacks, pending scheduler, LocalStateStore, and AccessibilityAnnouncing dependencies.
    - Route every score/configuration/reset/transition command through ScoreEngine, publish effects, persist only accepted mutations, schedule/flush pending points, and announce the same accepted effect shown by the UI.
    - Initialize from sanitized persistence or defaults and maintain the first-interaction hint state.
    - _Requirements: 2.9–2.12, 5.6–5.9, 6.1–6.12, 8.6–8.13, 9.1–9.6, 10.2–10.7, 11.1–11.5_

  - [ ]* 8.2 Add store-level unit tests
    - Verify command routing, persistence timing, locked no-ops, pending timer cancellation, first-interaction hint hiding, announcement content, modal state changes, and failed-storage continuation.
    - _Requirements: 2.9, 2.12, 5.7–5.9, 6.11–6.12, 8.6–8.13, 10.3, 11.5_

- [ ] 8.3 Checkpoint - Ensure the store and persistence boundary tests pass
  - Ensure command routing, persistence, pending-point scheduling, and accessibility-announcement tests pass before wiring the scoreboard views.

- [ ] 9. Build the responsive scoreboard and persistent controls
  - [ ] 9.1 Implement root layout metrics, panel arrangements, and ScorePanelView
    - Build `ScoreboardRootView`, `ScoreboardGridView`, `LayoutMetrics`, and `ScorePanelView` using GeometryReader and safe-area-aware overlays rather than hard-coded device dimensions.
    - Implement equal two-player portrait/landscape panels, three-player column/row layouts, four-player checkerboard layouts, large score typography with 40%–200% scale, player labels, pending `+N`, Tennis displays, server/winner indicators, and initial hints.
    - Keep the root non-scrolling and fill the viewport while retaining all required visible controls and footer copy.
    - _Requirements: 1.1–1.6, 5.1–5.5, 5.10, 7.8, 12.3_

  - [ ] 9.2 Implement FooterView and BottomControlPillView
    - Render History, conditional Quick Undo, Lock/Unlock, and Reset controls with safe-area padding, disabled-looking locked states, pressed/accessible state, copyright, legal links, and `v1.0.0`.
    - _Requirements: 1.5, 6.6, 8.6, 8.10–8.13, 10.6, 12.1–12.4_

  - [ ]* 9.3 Add initial layout and responsive UI tests
    - Use XCUITest and deterministic screenshots to verify initial defaults, two-player portrait/landscape order, equal panels, score/footer/control visibility, three-/four-player arrangements, safe-area placement, and no page scrolling.
    - Include compact and large iPhone configurations in portrait and landscape.
    - _Requirements: 1.1–1.6, 5.2–5.4, 12.3_

- [ ] 10. Add score input, feedback, and accessibility projections
  - [ ] 10.1 Wire taps, swipes, keyboard actions, and accessibility actions to ScoreCommand
    - Make each ScorePanel a keyboard-focusable semantic control with tap/button activation, ArrowUp/Enter/Space increase, ArrowDown/Backspace decrease, vertical swipe classification, and no context menu on supported downward gestures.
    - Exclude text-field editing from global key handling and use the narrow UIKit UIKeyCommand bridge only if the supported SwiftUI key API cannot deliver required hardware-keyboard events.
    - _Requirements: 2.1–2.8, 10.1, 10.6_

  - [ ] 10.2 Implement score feedback and LiveStatusView
    - Add transient scale/flash feedback, reduce-motion fallback, optional haptics, visually hidden live status, polite atomic announcements, and first-committed-interaction hint fading across all visible panels.
    - _Requirements: 2.9, 2.10, 10.2, 10.3, 11.6_

  - [ ] 10.3 Implement accessible label/state projections
    - Generate descriptive panel labels containing player label, displayed score, pending state, Winner/Server State/Tennis Deuce state, and active downward behavior.
    - Add visible-label associations for settings fields, clear-name buttons, expanded/collapsed menu state, lock pressed state, and modal traits/scroll behavior.
    - _Requirements: 10.1–10.7_

  - [ ]* 10.4 Write the accessible-state projection property test
    - **Property 21: Accessible state descriptions reflect the model.** Generate valid MatchState values and verify each visible panel/control reports applicable score, label, winner/server/deuce/lock/configuration state without reporting absent state.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 21: Accessible state descriptions reflect the model` and run at least 100 successful cases.
    - **Validates: Requirements 10.1, 10.2, 10.6**

  - [ ]* 10.5 Add input, feedback, and accessibility UI tests
    - Verify all keyboard mappings, text-field exclusions, tap/swipe thresholds, locked no-ops, winner blocking, hint fade, feedback/announcement state, VoiceOver labels/actions, lock pressed state, and reduced-motion behavior through XCUITest/accessibility identifiers.
    - _Requirements: 2.1–2.12, 10.1–10.6_

- [ ] 11. Implement Drawer, Settings, font controls, and palette presentation
  - [ ] 11.1 Implement FloatingDrawerView and font controls
    - Render Open Menu/Close Menu, decrease/increase font, Palette, and Settings controls; close on outside tap and Escape; close the Palette popover when the Drawer closes.
    - Clamp font changes to 40%–200% by 10 percentage points and expose visibly disabled-looking lower/upper-bound controls.
    - _Requirements: 6.1, 6.2, 6.9–6.12_

  - [ ] 11.2 Implement SettingsModalView and player-name editing
    - Show only controls relevant to Pickleball, Tennis, or Sequential mode and populate them from current MatchState.
    - Wire scoring mode, target, Win by 2, deuce rule, player count, accumulation, score controls, and per-visible-player names through commands.
    - Apply names immediately with 24-character limits; expose clear-name buttons that clear the label and return focus to the associated field.
    - _Requirements: 3.9, 3.10, 4.10, 5.1, 5.5, 5.10–5.12, 6.3–6.8_

  - [ ] 11.3 Implement PalettePopoverView and CustomColorsModalView
    - Render exact built-in palette names, previews, active indicator, Swap, Custom Colors, split live draft preview, color controls, Cancel, Apply, overlay dismissal, and Escape dismissal.
    - Keep draft edits outside MatchState until Apply and render the resulting side assignments through the same palette service as the scoreboard.
    - _Requirements: 7.1–7.8_

  - [ ]* 11.4 Write the font-boundary property test
    - **Property 14: Font scale stays within the specified bounds.** Generate valid scales and increase/decrease sequences; verify 0.1 changes, `0.4...2.0` clamping, and disabled-looking boundary state.
    - Tag the test exactly as `Feature: score-keeper-recreation, Property 14: Font scale stays within the specified bounds` and run at least 100 successful cases.
    - **Validates: Requirements 6.9, 6.10**

  - [ ]* 11.5 Add Drawer, Settings, naming, font, and palette UI tests
    - Verify conditional controls, populated values, outside/Escape dismissal, focus return, name limits/clear actions, all palette choices, Swap, custom draft isolation, Apply/Cancel, and visible disabled bounds.
    - _Requirements: 6.1–6.12, 7.1–7.8_

- [ ] 12. Implement modal host, history, confirmations, and legal content
  - [ ] 12.1 Implement ModalHost and modal dismissal behavior
    - Add centered overlay routes for Settings, History, Palette, Custom Colors, Reset Confirmation, Transition Confirmation, Terms, and Privacy.
    - Keep the scoreboard in the view tree, constrain cards to the safe viewport, make long content scrollable, expose modal accessibility traits, and implement visible close, permitted overlay dismissal, and Escape behavior.
    - _Requirements: 6.3, 6.11, 6.12, 7.4, 7.7, 8.1, 8.10–8.12, 9.1–9.6, 10.7, 12.1, 12.2, 12.4_

  - [ ] 12.2 Implement HistoryModalView
    - Flush pending points before rendering, show the current score summary for two/three/four active players, newest-first events, side markers, names, details, resulting score text, timestamps, empty-state copy, Undo, and Redo.
    - Keep controls visible but state-blocked when locked and route all actions through the store.
    - _Requirements: 5.9, 8.1–8.9, 8.13, 10.7_

  - [ ] 12.3 Implement reset and game/rule ConfirmationModalView flows
    - Render the required reset and transition warning copy, confirm/cancel actions, overlay dismissal, and state restoration behavior.
    - Ensure selecting the active game/rule does not open confirmation and that reset with no progress is a no-op.
    - _Requirements: 8.10–8.12, 9.1–9.6_

  - [ ] 12.4 Implement exact Terms, Privacy, and footer legal presentation
    - Add the reference application's exact Terms & Conditions and Privacy Policy titles and required statements, with readable scrolling and unchanged-score dismissal.
    - Verify copyright and version copy remains visible on the scoreboard.
    - _Requirements: 1.5, 10.7, 12.1–12.4_

  - [ ]* 12.5 Add modal, history, confirmation, and legal UI tests
    - Verify every route opens from its control, flushes pending points where required, scrolls within the viewport, dismisses through close/overlay/Escape as specified, preserves state on cancel, and exposes accessible names/traits.
    - _Requirements: 5.9, 8.1–8.13, 9.1–9.6, 10.7, 12.1–12.4_

- [ ] 13. Wire the complete app and validate persistence, accessibility, and offline behavior
  - [ ] 13.1 Wire ScoreKeeperApp and the root view hierarchy
    - Instantiate one ScoreKeeperStore per active scene, inject the engine, persistence adapter, scheduler, and accessibility announcer, and connect the root scoreboard, Drawer, bottom controls, footer, and ModalHost.
    - Verify every view action routes through semantic commands and no view mutates score, server, log, stack, or persistence state directly.
    - _Requirements: 1.1–1.6, 2.1–2.12, 6.1–6.12, 8.1–8.13, 10.1–10.7, 11.1–11.8_

  - [ ]* 13.2 Add persistence, relaunch, storage-failure, and offline integration tests
    - Launch with no state and assert defaults; save and reload a representative match with scores, games, server, names, palette/custom colors, font scale, lock, options, and 200 log events; assert visible equivalence.
    - Inject malformed fields and failing storage adapters and assert field-level recovery and continued scoring without a user-facing storage failure.
    - Exercise core scoring, settings, history, palettes, modals, and accessibility with network access disabled; assert no network request is needed.
    - _Requirements: 11.1–11.8_

  - [ ]* 13.3 Add full-flow XCUITest and snapshot validation
    - Cover Pickleball Rally/Traditional, Tennis Advantage/No-Ad, Sequential two/three/four-player flows, scoring and corrections, winner/server/deuce displays, all modal routes, palette choices, lock behavior, safe-area layout, dynamic text, Reduce Motion, and accessibility identifiers.
    - Run representative compact and large iPhone portrait/landscape cases and attach deterministic screenshots for initial, configured, pending, winner, locked, and modal states.
    - _Requirements: 1.1–1.6, 2.1–2.12, 3.1–3.10, 4.1–4.10, 5.1–5.12, 6.1–6.12, 7.1–7.8, 8.1–8.13, 9.1–9.6, 10.1–10.7, 12.1–12.4_

  - [ ] 13.4 Final checkpoint - run the complete automated validation suite
    - Ensure unit, property, UI, snapshot, persistence, and offline integration tests pass; confirm all required task outputs are wired into the app target and no requirements or design documents were modified.

## Notes

- Tasks marked with `*` are optional test tasks and may be skipped for a faster MVP; required implementation tasks must still be completed.
- Every numbered correctness property in `design.md` has its own property-test subtask. Each property test must use the exact feature/property tag and at least 100 successful generated cases.
- The implementation language is Swift and the UI framework is SwiftUI, with Foundation, Observation, UIKit only for the narrow keyboard bridge if needed, XCTest/XCUITest, and the design-approved latest-compatible SwiftCheck test dependency.
- Keep scoring mutations in `ScoreEngine`, UI/presentation coordination in `ScoreKeeperStore`, and persistence writes in `LocalStateStore`/the store. Do not introduce parallel score state in views.
- Convert the feature design into a series of prompts for a code-generation LLM that will implement each step with incremental progress. Make sure that each prompt builds on the previous prompts, and ends with wiring things together. There should be no hanging or orphaned code that isn't integrated into a previous step. Focus ONLY on tasks that involve writing, modifying, or testing code.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2"] },
    { "id": 2, "tasks": ["1.3", "1.4"] },
    { "id": 3, "tasks": ["1.5"] },
    { "id": 4, "tasks": ["2.1"] },
    { "id": 5, "tasks": ["2.2"] },
    { "id": 6, "tasks": ["2.3"] },
    { "id": 7, "tasks": ["2.4"] },
    { "id": 8, "tasks": ["2.5"] },
    { "id": 9, "tasks": ["2.6"] },
    { "id": 10, "tasks": ["2.7"] },
    { "id": 11, "tasks": ["3.1"] },
    { "id": 12, "tasks": ["3.2"] },
    { "id": 13, "tasks": ["3.3"] },
    { "id": 14, "tasks": ["3.4"] },
    { "id": 15, "tasks": ["3.5"] },
    { "id": 16, "tasks": ["4.1"] },
    { "id": 17, "tasks": ["4.2"] },
    { "id": 18, "tasks": ["4.3"] },
    { "id": 19, "tasks": ["4.4", "4.5"] },
    { "id": 20, "tasks": ["5.1"] },
    { "id": 21, "tasks": ["5.2"] },
    { "id": 22, "tasks": ["5.3"] },
    { "id": 23, "tasks": ["5.4"] },
    { "id": 24, "tasks": ["6.1"] },
    { "id": 25, "tasks": ["6.2"] },
    { "id": 26, "tasks": ["6.3"] },
    { "id": 27, "tasks": ["6.4"] },
    { "id": 28, "tasks": ["6.5"] },
    { "id": 29, "tasks": ["6.6"] },
    { "id": 30, "tasks": ["6.7"] },
    { "id": 31, "tasks": ["6.8"] },
    { "id": 32, "tasks": ["6.9"] },
    { "id": 33, "tasks": ["6.10"] },
    { "id": 34, "tasks": ["6.11"] },
    { "id": 35, "tasks": ["7.1"] },
    { "id": 36, "tasks": ["7.2"] },
    { "id": 37, "tasks": ["7.3"] },
    { "id": 38, "tasks": ["7.4"] },
    { "id": 39, "tasks": ["7.5"] },
    { "id": 40, "tasks": ["7.6"] },
    { "id": 41, "tasks": ["7.7"] },
    { "id": 42, "tasks": ["8.1"] },
    { "id": 43, "tasks": ["8.2"] },
    { "id": 44, "tasks": ["8.3"] },
    { "id": 45, "tasks": ["9.1"] },
    { "id": 46, "tasks": ["9.2"] },
    { "id": 47, "tasks": ["9.3"] },
    { "id": 48, "tasks": ["10.1"] },
    { "id": 49, "tasks": ["10.2"] },
    { "id": 50, "tasks": ["10.3"] },
    { "id": 51, "tasks": ["10.4"] },
    { "id": 52, "tasks": ["10.5"] },
    { "id": 53, "tasks": ["11.1"] },
    { "id": 54, "tasks": ["11.2"] },
    { "id": 55, "tasks": ["11.3"] },
    { "id": 56, "tasks": ["11.4"] },
    { "id": 57, "tasks": ["11.5"] },
    { "id": 58, "tasks": ["12.1"] },
    { "id": 59, "tasks": ["12.2"] },
    { "id": 60, "tasks": ["12.3"] },
    { "id": 61, "tasks": ["12.4"] },
    { "id": 62, "tasks": ["12.5"] },
    { "id": 63, "tasks": ["13.1"] },
    { "id": 64, "tasks": ["13.2"] },
    { "id": 65, "tasks": ["13.3"] },
    { "id": 66, "tasks": ["13.4"] }
  ]
}
```
