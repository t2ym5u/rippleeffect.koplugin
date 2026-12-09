# Changelog

All notable changes to this project will be documented in this file.

## [1.7.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.7.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.7.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved per size and level, and the
  streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.6.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.6.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.6.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.6.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.6.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.6.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.6.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.6.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.6.0] - 2026-11-05

### Changed
- Difficulty levels now really differ, and no puzzle needs guessing.
  Before, levels only showed fewer digits, and digging only checked that
  the answer stayed unique: every level called for the same kinds of
  steps, and a few puzzles (7×7 Hard: 3%, 5×5 Hard: 2%) could only be
  finished by trial and error. Each puzzle is now graded by a human-style
  solver:
  - Easy: the basic rules only (a placed digit rules itself out of its
    room and of the cells touching it; a cell with one digit left, or a
    digit with one place left in its room). About 40% of the cells shown.
  - Medium: also needs the long reach of 2s, 3s and 4s (counting cells
    along a row or column), and now and then a digit whose every place in
    a room is within reach of the same outside cell. About a quarter of
    the cells shown.
  - Hard: almost no digits shown (often none) and many more of those
    steps.
- Puzzles differ from 1.5.x for the same seed (today's Daily Challenge
  puzzle changes once after updating). Saved games still load.
- Faster generation: the room layout builder does the same work in about
  half the time (7×7 worst case over 50 seeds ~60 ms → ~28 ms on a
  desktop). Same puzzles for the same seed.

## [1.5.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.5.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.5.0] - 2026-11-04

### Changed
- Much faster 7×7 puzzles: up to 4.8 s on a desktop (about 2 minutes on a
  Kobo) down to under 0.1 s; 6×6 from 0.08 s to 0.04 s. The room builder
  rebuilds just the rooms around a cell it got stuck on instead of starting
  the whole grid over (about 30,000 restarts per 7×7 grid), so 7×7 no
  longer falls back to one of a few fixed grids (about 1 game in 12 did).
  Puzzles are new, with the same look.
- Opening the game no longer builds a puzzle it then throws away, and New
  game builds one puzzle instead of two.
- A "Generating puzzle…" progress bar shows when a puzzle takes more than a
  moment. Needs game-common 1.12.0.

## [1.4.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.4.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.4.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.4.0] - 2026-10-30

### Added
- "Daily Challenge" in the menu, right after "New game": today's puzzle at
  your size and difficulty, the same grid for everyone playing it today.
  Needs game-common 1.7.0.

## [1.3.0] - 2026-10-30

### Changed
- Redesigned play screen: the board is larger, filling the room the controls
  leave, with one even digit pad and a full-width action bar under the status
  line. In landscape the five actions are split over two rows so they fit the
  side panel.
- The status line reads "7×7 · Medium · Empty: 12" and wraps in landscape
  instead of being cut off. How to clear a cell (long-press) is now in the
  rules.
- The title-bar menu shows "Difficulty: …" (was "Diff: …"), like every other
  game.
- Once the puzzle is solved (or revealed), the action bar shows "New game" in
  place of the game's buttons, so the next round no longer needs the menu.

### Fixed
- Digits overflowed their cells: the shared font fit accepted every size.
  They now fit the cell on every screen.
- The grid's right and bottom border lines were drawn past the board's edge.
- Using a hint wiped the saved game; it is now kept. When a hint fills the
  last cell, the status shows the win message.

## [1.2.2] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.
- `i18n_fr.lua` shipped to the device but was never loaded: nothing called
  `i18n.extend()` on it, so the whole table was dead weight. main.lua now
  merges it in before the menu entry is built.


## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- **Hint** button. Two taps, not one: the first says which cell is about to
  give, the second acts on it -- a player who is told where to look usually
  finds the rest themselves, and only pays for the full reveal if they want
  it. A cell that contradicts the solution is always reported before a fresh
  one is revealed, and on a mistake the hint empties the cell rather than
  solving it.

## [1.1.12] - 2026-07-31

### Fixed
- `board_widget.lua` referenced Blitbuffer color constants that don't
  exist (COLOR_GRAY_A), which evaluated to `nil` and crashed the
  color-comparison in `paintTo()` as soon as the corresponding
  highlight was drawn. Now uses the correct constant name(s)
  (COLOR_GRAY).

## [1.1.9] - 2026-07-29

### Fixed
- Generated puzzles had no uniqueness verification — clue removal simply
  dropped a fixed fraction of cells at random, so the resulting puzzle
  could have more than one valid room+ripple assignment. Clue digging
  now removes cells one at a time and re-checks solution count with a
  bounded backtracking solver after each removal, putting a cell back
  if removing it breaks uniqueness. Every generated puzzle is now
  guaranteed to have exactly one solution.
