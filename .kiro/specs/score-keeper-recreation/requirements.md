# Requirements Document

## Introduction

Score Keeper is a full-screen scorekeeping application for two-player pickleball and tennis matches, plus a sequential no-maximum mode for two, three, or four players. This specification defines the observable behavior required to recreate the reference application in `index.html`. The reference application is the source of truth for visible content, state changes, interaction rules, responsive layouts, accessibility behavior, persistence, and offline use.

The recreation SHALL preserve the reference application's default state, visible controls, scoring semantics, confirmation flows, match history, visual feedback, and device-size adaptations. Requirements describe user-visible outcomes rather than implementation mechanisms.

## Glossary

- **Score_Keeper**: The scorekeeping application being recreated.
- **Score_Panel**: A large interactive area representing one active player or side. A tap or supported gesture on a Score_Panel changes that player's score.
- **Active_Player**: A player whose Score_Panel is currently visible and participates in the selected game mode.
- **Match_State**: The current game selection, scores, game counters, server state, player names, display preferences, lock state, and score log.
- **Rally_Mode**: Pickleball scoring in which either side receives a point for every scoring interaction.
- **Traditional_Mode**: Pickleball side-out scoring in which only the serving side receives points and the two-server sequence is displayed.
- **Sequential_Mode**: A no-maximum scoring mode with two, three, or four Active_Players. Each scoring interaction adds a point to the selected player.
- **Advantage_Rule**: Tennis scoring in which a player must win by two points after deuce to win a game.
- **No_Ad_Rule**: Tennis scoring in which the next point after deuce wins the game.
- **Swipe_Controls**: The score-control setting in which upward interaction adds one point and downward interaction directly removes one point.
- **History_Controls**: The score-control setting in which downward interaction undoes the most recent reversible scoring state and the interface exposes undo, redo, and scoring history.
- **Score_Log**: The ordered, human-readable list of scoring events in the current match, with player, detail, score, and time information.
- **Undo_Stack**: The reversible scoring states available to History_Controls.
- **Redo_Stack**: The states available to redo after an undo in History_Controls.
- **Pending_Points**: Temporarily accumulated Sequential_Mode points shown before the points are committed as one scoring event.
- **Palette**: A named or custom pair of side background and text colors applied to visible Score_Panels.
- **Drawer**: The expandable top-left control pill containing font, Palette, and Settings controls.
- **Modal**: A centered overlay surface that temporarily presents confirmation, custom color, Settings, history, or legal content.
- **Winner**: The Pickleball side that meets the target score and win-by-two rule, when that rule is enabled.
- **Server_State**: The Traditional_Mode serving side and server number. The initial state is the right side serving as Server 2.
- **Live_Region**: The visually hidden status area that announces score and state changes to assistive technology.
- **Local_Persistence**: Device-local retention of the last saved Match_State between page loads.
- **Offline_Operation**: Continued use of core Score_Keeper behavior without a network connection after the page is available.

## Requirements

### Requirement 1: Initial scoreboard and responsive presentation

**User Story:** As a player, I want an immediately usable full-screen scoreboard, so that I can track a match without navigating through setup first.

#### Acceptance Criteria

1. THE Score_Keeper SHALL start with Pickleball selected in Rally_Mode, scores of 0 for Player 1 and Player 2, a target score of 11, win-by-two enabled, Swipe_Controls selected, the Black & White Palette selected, the scoreboard unlocked, and score text at 100% size when no Local_Persistence exists.
2. THE Score_Keeper SHALL fill the available viewport without page scrolling and SHALL present two equal Score_Panels for the initial two-player state.
3. WHILE the viewport is portrait, THE Score_Keeper SHALL place Player 1 in the upper panel and Player 2 in the lower panel.
4. WHILE the viewport is landscape, THE Score_Keeper SHALL place Player 1 in the left panel and Player 2 in the right panel.
5. THE Score_Keeper SHALL display a large numeric score, the `Tap / Swipe ↑↓` hint, the top-left Drawer trigger, the bottom-center History, lock, and reset controls, the copyright notice, the Terms & Conditions link, the Privacy Policy link, and version `v1.0.0` on the initial scoreboard.
6. THE Score_Keeper SHALL keep Score_Panel text and background colors high contrast for every built-in Palette and for the default Black & White Palette.

### Requirement 2: Score panel interactions and feedback

**User Story:** As a player, I want several fast ways to record and correct points, so that the scoreboard works on touch screens, pointer devices, and keyboards.

#### Acceptance Criteria

1. WHEN an Active_Player's Score_Panel receives a tap or click, THE Score_Keeper SHALL add one point according to the selected game's scoring rules.
2. WHEN an Active_Player's Score_Panel receives an upward vertical swipe greater than the downward/upward gesture threshold and larger than its horizontal movement, THE Score_Keeper SHALL add one point according to the selected game's scoring rules.
3. WHEN an Active_Player's Score_Panel receives a downward vertical swipe greater than the gesture threshold while Swipe_Controls is selected, THE Score_Keeper SHALL directly decrease that player's displayed score by one when the score is greater than zero.
4. WHEN an Active_Player's Score_Panel receives a downward vertical swipe greater than the gesture threshold while History_Controls is selected, THE Score_Keeper SHALL undo the most recent reversible scoring state.
5. WHEN an Active_Player's Score_Panel receives a keyboard `ArrowUp`, `Enter`, or space key, THE Score_Keeper SHALL add one point according to the selected game's scoring rules.
6. WHEN an Active_Player's Score_Panel receives a keyboard `ArrowDown` or `Backspace` key while Swipe_Controls is selected, THE Score_Keeper SHALL directly decrease that player's score by one when the score is greater than zero.
7. WHEN an Active_Player's Score_Panel receives a keyboard `ArrowDown` or `Backspace` key while History_Controls is selected, THE Score_Keeper SHALL undo the most recent reversible scoring state.
8. WHEN an Active_Player's Score_Panel receives a context-menu gesture, THE Score_Keeper SHALL suppress the browser context menu and SHALL perform the selected downward score behavior.
9. WHEN a score change is committed, THE Score_Keeper SHALL provide a brief score-size change and panel flash, SHALL update the visible score or scoring indicator, and SHALL announce the resulting score or state through the Live_Region.
10. WHEN the first score interaction is committed in a page session, THE Score_Keeper SHALL fade the `Tap / Swipe ↑↓` hints from all visible Score_Panels.
11. THE Score_Keeper SHALL keep every score at or above zero and SHALL cap directly accumulated scores at 999.
12. WHEN a scoring interaction is received while the scoreboard is locked, THE Score_Keeper SHALL leave Match_State unchanged and SHALL not commit a Score_Log event.

### Requirement 3: Pickleball scoring

**User Story:** As a pickleball player, I want rally and traditional side-out scoring, so that the scoreboard matches the rules of the game being played.

#### Acceptance Criteria

1. WHEN Pickleball is selected with Rally_Mode, THE Score_Keeper SHALL award one point to the Score_Panel selected by each scoring interaction, regardless of which side scored previously.
2. WHEN Pickleball is selected with Rally_Mode and a side reaches the target score while win-by-two is disabled, THE Score_Keeper SHALL mark that side as Winner and SHALL prevent further point increases until the match is reset or the score is reduced.
3. WHEN Pickleball is selected with Rally_Mode and a side reaches the target score without a two-point lead while win-by-two is enabled, THE Score_Keeper SHALL continue the match without displaying Winner until a side leads by at least two points.
4. WHEN Pickleball is selected with Traditional_Mode, THE Score_Keeper SHALL start Server_State at 0–0–2 with the right side serving.
5. WHEN Traditional_Mode receives a scoring interaction on the serving side, THE Score_Keeper SHALL add one point to the serving side, retain the current Server_State, and display the serving side's server indicator unless a Winner has been determined.
6. WHEN Traditional_Mode receives a scoring interaction on the non-serving side while Server_State is Server 1, THE Score_Keeper SHALL change Server_State to Server 2 for the current serving side without changing either score.
7. WHEN Traditional_Mode receives a scoring interaction on the non-serving side while Server_State is Server 2, THE Score_Keeper SHALL make the non-serving side the serving side, set Server_State to Server 1, and leave both scores unchanged.
8. WHEN a Traditional_Mode side reaches the configured target and satisfies the win-by-two setting, THE Score_Keeper SHALL display Winner and SHALL prevent further point increases until the match is reset or the score is reduced.
9. THE Score_Keeper SHALL display the configured target score as an integer from 1 through 99 and SHALL normalize an invalid or out-of-range target to 11 through the visible input behavior.
10. WHEN the win-by-two control changes, THE Score_Keeper SHALL immediately apply the new rule to Winner determination and SHALL preserve the current scores.

### Requirement 4: Tennis scoring

**User Story:** As a tennis player, I want point, game, deuce, and advantage displays, so that the scoreboard reflects tennis scoring instead of raw point totals.

#### Acceptance Criteria

1. WHEN Tennis is selected, THE Score_Keeper SHALL display each side's point score using `0`, `15`, `30`, `40`, or `AD` according to the current tennis point state and SHALL display each side's completed game count as `Games: N`.
2. WHEN Tennis uses the Advantage_Rule and both sides reach 40, THE Score_Keeper SHALL display `Deuce` and SHALL require a two-point lead for a side to win the game.
3. WHEN Tennis uses the Advantage_Rule and one side has advantage, THE Score_Keeper SHALL display `AD` for that side and `40` for the other side.
4. WHEN Tennis uses the No_Ad_Rule and both sides reach 40, THE Score_Keeper SHALL make the next scoring point win the game.
5. WHEN a side wins a Tennis game, THE Score_Keeper SHALL increment that side's completed game count, reset both point displays to 0, record a game event, and announce the updated game count.
6. WHEN a Tennis side at 40 faces an opponent at advantage under the Advantage_Rule and the 40-side scores, THE Score_Keeper SHALL return the point state to Deuce rather than award a game.
7. WHEN Tennis receives a downward score action under Swipe_Controls and the selected side has points greater than zero, THE Score_Keeper SHALL decrease that side's raw point state by one and update the displayed tennis score.
8. WHEN Tennis receives a downward score action under Swipe_Controls and the selected side has zero points and at least one completed game, THE Score_Keeper SHALL decrease that side's completed game count by one.
9. WHEN Tennis uses History_Controls, THE Score_Keeper SHALL use the reversible scoring state for downward actions rather than applying the direct Tennis decrease behavior.
10. WHEN the tennis deuce-rule control changes, THE Score_Keeper SHALL update the visible rule description and apply the selected Advantage_Rule or No_Ad_Rule to subsequent points.

### Requirement 5: Sequential no-maximum scoring

**User Story:** As a group playing a sequential scoring game, I want two to four visible player panels and optional grouped taps, so that each player's running total is easy to track.

#### Acceptance Criteria

1. WHEN Sequential_Mode is selected, THE Score_Keeper SHALL offer 2 Players, 3 Players, and 4 Players controls and SHALL not display a target-score or Winner indicator.
2. WHEN Sequential_Mode is set to 2 Players, THE Score_Keeper SHALL display two Score_Panels and SHALL use the two-player portrait or landscape arrangement.
3. WHEN Sequential_Mode is set to 3 Players, THE Score_Keeper SHALL display three Score_Panels in one vertical column in portrait and one horizontal row in landscape.
4. WHEN Sequential_Mode is set to 4 Players, THE Score_Keeper SHALL display four Score_Panels in a two-by-two grid in both orientations.
5. WHEN Sequential_Mode is set to 3 or 4 players and a player has no custom name, THE Score_Keeper SHALL display the default name `Player 1`, `Player 2`, `Player 3`, or `Player 4` on the corresponding Score_Panel.
6. WHEN Sequential_Mode receives a point interaction with Accumulate Taps enabled, THE Score_Keeper SHALL add one Pending_Point to the selected player, display the pending total as `+N`, and defer the committed score change until the accumulation window expires or a commit-triggering action occurs.
7. WHEN the Sequential_Mode accumulation window expires, THE Score_Keeper SHALL add all Pending_Points to the selected player's score as one committed score change and SHALL create one corresponding Undo_Stack and Score_Log entry.
8. WHEN Sequential_Mode receives a point interaction for a different player while Pending_Points exist, THE Score_Keeper SHALL commit the existing Pending_Points before starting Pending_Points for the new player.
9. WHEN the user opens scoring history while Pending_Points exist, THE Score_Keeper SHALL commit the Pending_Points before rendering the history view.
10. WHEN Accumulate Taps is disabled, THE Score_Keeper SHALL commit each selected-player point immediately and SHALL not display Pending_Points.
11. WHEN a pending-point decrease reduces Pending_Points to zero, THE Score_Keeper SHALL clear the pending badge without changing the committed score.
12. WHEN the selected Sequential_Mode player count is reduced, THE Score_Keeper SHALL hide the removed Score_Panels, clear removed-player scores, and clear reversible score states.

### Requirement 6: Settings and player names

**User Story:** As a player, I want to configure the game, rules, controls, and names, so that the scoreboard fits the match being played.

#### Acceptance Criteria

1. WHEN the Drawer is opened, THE Score_Keeper SHALL expose decrease-font, increase-font, Palette, and Settings controls and SHALL change the trigger label to `Close Menu`.
2. WHEN the Drawer is closed, THE Score_Keeper SHALL hide the extended controls, change the trigger label to `Open Menu`, and close the Palette popover.
3. WHEN Settings is opened, THE Score_Keeper SHALL show only the controls relevant to the selected game and SHALL populate all controls with the current Match_State.
4. WHEN the selected game is Pickleball, THE Score_Keeper SHALL show Scoring Mode, Play To, Win by 2, Score Controls, and two player-name inputs.
5. WHEN the selected game is Tennis, THE Score_Keeper SHALL show Deuce Rule, Score Controls, and two player-name inputs.
6. WHEN the selected game is Sequential_Mode, THE Score_Keeper SHALL show player count, Accumulate Taps, Score Controls, and the name input for every visible player.
7. WHEN a player-name input changes, THE Score_Keeper SHALL immediately apply the text to the corresponding Score_Panel, SHALL limit the name to 24 characters, and SHALL show a clear-name control while text is present.
8. WHEN a clear-name control is activated, THE Score_Keeper SHALL remove the corresponding custom name, update the Score_Panel label, and return focus to that name input.
9. WHEN the font decrease control is activated, THE Score_Keeper SHALL reduce score text size by 10 percentage points until reaching 40% and SHALL expose a visibly disabled-looking control at the lower bound.
10. WHEN the font increase control is activated, THE Score_Keeper SHALL increase score text size by 10 percentage points until reaching 200% and SHALL expose a visibly disabled-looking control at the upper bound.
11. WHEN a user clicks outside the Drawer or its Palette popover, THE Score_Keeper SHALL close the open Drawer or Palette popover.
12. WHEN the Escape key is pressed, THE Score_Keeper SHALL close every open Modal and the Drawer.

### Requirement 7: Color palettes and custom colors

**User Story:** As a player, I want recognizable side colors and a custom color option, so that each side remains easy to distinguish.

#### Acceptance Criteria

1. WHEN the Palette popover is opened, THE Score_Keeper SHALL list `Black & White`, `Green & White`, `Red & White`, `Red & Black`, `Blue & Red`, and `Gold & Navy` with color previews and SHALL identify the active Palette.
2. WHEN a built-in Palette is selected, THE Score_Keeper SHALL apply its side backgrounds and text colors to every visible Score_Panel and SHALL save the selection.
3. WHEN Swap is activated, THE Score_Keeper SHALL exchange the side color assignments without changing scores, names, or scoring rules.
4. WHEN Custom Colors is opened, THE Score_Keeper SHALL show two color controls, a split live preview, and Cancel and Apply actions.
5. WHEN a custom color is changed, THE Score_Keeper SHALL update the split preview immediately without applying the colors to the scoreboard.
6. WHEN custom colors are applied, THE Score_Keeper SHALL use Color 1 and Color 2 as the two side backgrounds and contrasting opposite colors as side text, then mark the custom Palette active.
7. WHEN custom color editing is canceled or dismissed by clicking the overlay, THE Score_Keeper SHALL retain the previously applied Palette.
8. WHEN three sequential players are visible, THE Score_Keeper SHALL alternate the two side color assignments across the three panels, and when four sequential players are visible, THE Score_Keeper SHALL use a checkerboard assignment across the two-by-two grid.

### Requirement 8: Scoring history, undo, redo, and reset

**User Story:** As a player, I want a readable match record and safe reset behavior, so that I can correct mistakes without losing the current match accidentally.

#### Acceptance Criteria

1. WHEN scoring history is opened, THE Score_Keeper SHALL show the current score summary, the newest Score_Log event first, and a scrollable list of recorded events.
2. WHEN two players are active, THE Score_Keeper SHALL show the two player labels and a two-side score badge in the history summary.
3. WHEN three or four players are active, THE Score_Keeper SHALL show one labeled score cell for each active player in the history summary.
4. WHEN no Score_Log events exist, THE Score_Keeper SHALL show `No points recorded yet in this game.`.
5. WHEN a Score_Log event exists, THE Score_Keeper SHALL show its move number, side color marker, player name, event detail, resulting score text, and time when available.
6. WHEN History_Controls is selected, THE Score_Keeper SHALL show Quick Undo in the bottom control pill and Undo and Redo actions in the history Modal.
7. WHEN Undo is activated with a reversible state available, THE Score_Keeper SHALL restore the preceding scores, Tennis game counts, and Server_State, remove the corresponding latest log entry, and enable Redo.
8. WHEN Redo is activated with a redo state available and the scoreboard is unlocked, THE Score_Keeper SHALL restore the undone scores, Tennis game counts, Server_State, and log entry.
9. WHEN a new scoring action is committed after Undo, THE Score_Keeper SHALL clear the Redo_Stack.
10. WHEN the reset control is activated with match progress and the scoreboard is unlocked, THE Score_Keeper SHALL show a confirmation Modal before changing Match_State.
11. WHEN reset is confirmed, THE Score_Keeper SHALL set all active scores and Tennis game counts to zero, restore the initial Server_State, clear the Undo_Stack, clear the Redo_Stack, clear the Score_Log, and close the confirmation Modal.
12. WHEN reset is canceled, dismissed by clicking the overlay, or invoked with no match progress, THE Score_Keeper SHALL leave Match_State unchanged.
13. WHEN the scoreboard is locked, THE Score_Keeper SHALL block reset, Quick Undo, Undo, and Redo state changes while keeping the controls visibly present.

### Requirement 9: Safe game and rule transitions

**User Story:** As a player, I want to change the game or scoring rule without accidentally discarding a match, so that setup changes remain predictable.

#### Acceptance Criteria

1. WHEN the user selects a different game while any score, Tennis game count, Server_State change, reversible state, Score_Log event, or Pending_Points exists, THE Score_Keeper SHALL show a confirmation Modal stating that current match scores and history will be reset.
2. WHEN a game switch is confirmed, THE Score_Keeper SHALL reset scores, Tennis game counts, Server_State, Undo_Stack, Redo_Stack, and Score_Log, then select the requested game.
3. WHEN the user switches between Pickleball Rally_Mode and Traditional_Mode while match progress exists, THE Score_Keeper SHALL show a confirmation Modal stating that current match scores and history will be reset.
4. WHEN a Pickleball scoring-mode switch is confirmed, THE Score_Keeper SHALL reset both scores, Server_State, Undo_Stack, Redo_Stack, and Score_Log while retaining the selected game and other unrelated preferences.
5. WHEN a game or scoring-mode switch is canceled or dismissed by clicking the confirmation overlay, THE Score_Keeper SHALL restore the previous selection and Match_State.
6. WHEN the user selects the currently active game or rule mode, THE Score_Keeper SHALL leave Match_State unchanged and SHALL not show a confirmation Modal.

### Requirement 10: Accessibility and observable state communication

**User Story:** As a player using assistive technology or a keyboard, I want controls and score changes announced clearly, so that I can operate the scoreboard without relying only on sight or touch.

#### Acceptance Criteria

1. THE Score_Keeper SHALL expose every score area and visible action as a keyboard-focusable control with a descriptive accessible name.
2. WHEN the displayed score, Winner state, Server_State, Tennis deuce state, lock state, or selected configuration changes, THE Score_Keeper SHALL update the relevant accessible name or state description.
3. WHEN a score or configuration action is committed, THE Score_Keeper SHALL announce a polite, atomic status message through the Live_Region.
4. THE Score_Keeper SHALL associate every Settings name and numeric input with a visible label and SHALL expose clear-name controls with descriptive accessible names.
5. WHEN a menu or popover is opened or closed, THE Score_Keeper SHALL expose the corresponding expanded/collapsed state and control relationship to assistive technology.
6. WHEN the scoreboard is locked or unlocked, THE Score_Keeper SHALL expose the lock control's pressed state and accessible label as `Lock Scoreboard` or `Unlock Scoreboard`.
7. WHEN a Modal is open, THE Score_Keeper SHALL keep the Modal content readable within the viewport, allow the content list to scroll when necessary, and close the Modal through its visible close action where one exists, an overlay click, or Escape.

### Requirement 11: Persistence and offline behavior

**User Story:** As a player, I want the current match and preferences to survive a page reload and remain useful without a network, so that a match can continue at the venue.

#### Acceptance Criteria

1. WHEN Score_Keeper is reloaded after a successful save, THE Score_Keeper SHALL restore scores, the selected game, scoring options, Tennis game counts, Server_State, player names, lock state, font scale, active Palette, swap state, custom colors, and the Score_Log.
2. WHEN a valid Match_State is saved and then loaded, THE Score_Keeper SHALL restore equivalent visible scores, settings, names, colors, and Score_Log content.
3. WHEN the page is loaded without prior Local_Persistence, THE Score_Keeper SHALL use the defaults defined in Requirement 1.
4. WHEN persisted data contains an invalid score, option, color, or name value, THE Score_Keeper SHALL ignore the invalid value and SHALL continue with the corresponding default or valid current value without blocking the scoreboard.
5. WHEN Local_Persistence is unavailable or cannot be written, THE Score_Keeper SHALL continue the current session without displaying a storage exception as a scoring failure.
6. WHEN the page is available without a network connection, THE Score_Keeper SHALL support core scoring, settings, history, palette, modal, and accessibility interactions without requiring a network request.
7. THE Score_Keeper SHALL retain no more than the newest 200 Score_Log events for the current match.
8. THE Score_Keeper SHALL retain the current match and preferences locally on the device and SHALL not require an account or transmit match data to an external service.

### Requirement 12: Footer, legal content, and visible copy

**User Story:** As a user, I want the application's supporting information available from the scoreboard, so that I can read its usage and privacy terms without leaving the match.

#### Acceptance Criteria

1. WHEN the Terms & Conditions link is activated, THE Score_Keeper SHALL open a legal Modal titled `Terms & Conditions` containing the welcome statement, recreational personal/non-commercial use statement, as-is accuracy and availability statement, and Terrence Kelly Mower intellectual-property statement shown by the reference application.
2. WHEN the Privacy Policy link is activated, THE Score_Keeper SHALL open a legal Modal titled `Privacy Policy` containing the local-device storage statement, no-personal-data-collection statement, and data-clearing statement shown by the reference application.
3. THE Score_Keeper SHALL display `© Terrence Kelly Mower. All rights reserved.` and `v1.0.0` in the scoreboard footer.
4. WHEN a legal Modal is dismissed, THE Score_Keeper SHALL return the user to the unchanged scoreboard.

## Assumptions and Unobserved Behavior

- The specification treats Offline_Operation as behavior of the self-contained page after the page is available. The reference file does not expose an install prompt, application manifest, or explicit cache-management interface, so installation and first-load network recovery are outside this specification.
- Vibration feedback is treated as optional device feedback. Core scoring correctness does not depend on a device supporting vibration.
- The reference markup does not expose a formal focus trap or a documented focus-return rule for Modals. This specification requires keyboard access, readable scrolling, visible close behavior, overlay dismissal, and Escape dismissal, but does not infer a stronger focus-management contract.
- The reference application does not persist the Undo_Stack or Redo_Stack across a reload, although it persists the Score_Log and visible Match_State. The recreation should preserve the visible post-reload behavior rather than invent cross-reload undo history.
- The reference application's two-player empty names are visually hidden and use Player 1 and Player 2 for accessible/default labels. Sequential three- and four-player panels display default names when custom names are empty.
- The reference application uses a short accumulation window for Pending_Points. The exact duration is an implementation detail of the reference and is specified behaviorally as expiration of the accumulation window, not as a user-facing setting.
- Static inspection of the supplied reference file is the source for this document. Browser-specific rendering differences, unavailable storage environments, and assistive-technology pronunciation differences remain implementation-validation concerns.
