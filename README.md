# Rock-Paper-Scissors

[![Play in your browser](https://img.shields.io/badge/Play-in%20your%20browser-2ea44f)](https://danielstephenson.dev/play/rock-paper-scissors-2d)

This application allows the user to play a simple graphical version of Rock Paper Scissors against the computer.

## Play in your browser
The game is also built for the browser with [pygbag](https://pygame-web.github.io) and served at https://rock-paper-scissors.play.danielstephenson.dev, alongside the other games at https://danielstephenson.dev/play. Nothing needs to be installed: the page loads Python and pygame (pygbag's build of it is pygame-ce) compiled to WebAssembly, then asks for a click or tap to start. The buttons work with a mouse or a tap on a phone. Usage reporting is off in the browser build (see below).

To build and serve it locally:
```
python3 -m pip install pygbag==0.9.3
python3 -m pip install --no-deps --target src "$(grep -E '^graphik @ ' requirements.txt)"
python3 -m pygbag --build src
python3 -m http.server 8000 --bind 127.0.0.1 --directory src/build/web
```
then open http://localhost:8000. pygbag packs only what is under `src/`, so the second line copies the pinned graphik release into `src/preponderous/` first (as `.github/workflows/browser.yml` does). `src/main.py` is the browser entry point; `src/rockpaperscissors.py` stays the desktop one. Neither the build output in `src/build/` nor `src/preponderous/` is committed.

## High scores
In the browser build, a signed-in player's longest run of consecutive wins in a session is reported to the "Best win streak" leaderboard (`best-streak`) of [arcade-social](https://github.com/Stephenson-Software/arcade-social) at `https://api.play.danielstephenson.dev`, and two achievements are unlocked: `first-win` (the first win) and `streak-5` (five wins in a row). The page also announces how far a player got, as an `arcade:reached` event that arcade counts without saying who: `first-round` (the first round played), `first-win` and `streak-5`. A loss or a tie ends the streak, which is shown under the tally as `Streak: n`, above the longest one as `Best: n`. In the browser build that best is also kept between visits, in the browser's `localStorage` (`arcade-best:best-streak`), with no sign-in and without being sent anywhere; the desktop game keeps it until it is closed. Only a new best of the session is sent. Sign-in happens on arcade-social's own page; the game never sees a password. Before sending a score or an achievement the client asks arcade-social whether the player is signed in, and sends nothing when the answer is no. It also sends nothing from a page that is not served over HTTPS from a `<game>.play.danielstephenson.dev` address (the game itself is served from https://rock-paper-scissors.play.danielstephenson.dev), and nothing is sent from the desktop game. Scores are reported by the player's browser and can be forged, so the board is labelled "not verified".

The client is `src/arcade-scores.js`, vendored unchanged from arcade-social's `clients/js`; pygbag packs it into the game's archive, and `src/arcade_scores.py` loads it into the page and calls it through pygbag's `platform.window`. Its calls never throw, and the game carries on whatever happens to a score: one arcade-social refuses is dropped, and one lost to a network failure or a server error is tried once more 30 seconds later and then dropped.

## Prerequisites
- Python 3.9 or newer (the pinned graphik release is built with setuptools 77 or newer, which does not run on 3.8, so `pip install -r requirements.txt` fails there; the game also uses `asyncio.run` and `time.time_ns`, and the tests use `unittest.mock.AsyncMock`; CI runs 3.13)
- A display (the game opens a 900x600 window)

## Installation
```
python3 -m pip install -r requirements.txt
```

## Usage
```
python3 src/rockpaperscissors.py
```
A window titled "Rock Paper Scissors" opens with Rock, Paper, and Scissors buttons, and a running Wins / Losses / Ties tally in the top left, with the current win streak (`Streak: n`, the number of consecutive wins; a loss or a tie resets it to 0) underneath. A round is played by clicking a button; the result is shown for two seconds and the tally updates. The game is exited by closing the window.

## Tests
```
python3 -m unittest discover -s tests
```
The suite covers `getComputerChoice` (including that its three choices are equally likely) and all nine `whoWon` outcome pairs (and that a choice other than rock, paper or scissors plays nothing), the Wins / Losses / Ties counters, the render loops — that a frame is drawn even when the event queue is empty, that a result screen ends after its configured duration (two seconds) without blocking, that every frame of every screen is cleared, shown and capped at 60 frames per second, that the window is 900x600, and that a quit request during the decision screen or any of the three result screens is honoured (while any other event during a result screen is not taken for one) — that each result screen shows its heading ("You win!", "You lost!" or "It was a tie!") with the player's and the computer's choices, that every frame of every screen yields to the event loop (the browser build freezes otherwise), and the decision screen's wiring: that the Rock, Paper, and Scissors buttons are labelled and laid out left to right as 100-pixel squares with Paper in the middle, a click plays exactly one round with the move of the button it landed on even when the mouse button is held down afterwards, a tap or quick click whose press and release land in the same frame still plays it (while a press outside every button, in the gap between two buttons, or with the right button, plays nothing), that a press lands on a button exactly where `Graphik.drawButton` sees the cursor on it (on the left and top edges and inside, never just past the right or bottom edge), and the tally shows the current counters and win streak. The browser-only behaviour is covered too: under pygbag (`sys.platform == "emscripten"`) `main()` starts no usage reporting, seeds the computer's choices from the clock and starts the high-score bridge (the desktop launch does not), and `tests/test_main.py` checks that the browser entry point `src/main.py` imports pygame (pygbag loads only the packages it imports) and runs the game once as a launch, `main(reportUsage=True)`, as `src/rockpaperscissors.py` does when run as a script. `StreakTest` covers the win streak: a loss or a tie ends it, only a new best of the session is submitted to `best-streak`, `first-win` is unlocked on the first win and `streak-5` on the fifth in a row, and nothing is reported without the bridge; `tests/test_arcade_scores.py` checks the bridge itself (the calls it makes into the page, JSON-quoted arguments, that a failing call never reaches the game, that the desktop gets no bridge, and that the vendored client is arcade-social's). `tests/test_graphik.py` characterises the installed graphik the game relies on: `drawRectangle` fills exactly the requested area, `drawText` is centred on the given point, `drawButton` centres its label in the box, and it fires its callback only while the cursor is inside the box (its edges included) with the left button down. The usage reporting described below is covered too: `tests/test_usage_reporting.py` checks the `settings.json` block, the first-launch notice, the opt-outs (including that an `enabled` value other than `true` turns reporting off), that a `settings.json` which cannot be read, is not a JSON object or cannot be written never raises, the startup event, that the client is closed when the interpreter exits, and that the reported version matches `version.txt` (the version the browser build deploys as), `tests/test_trace_client.py` checks the vendored client, and `tests/test_rockpaperscissors.py` checks that each round reports its result and that only `main(reportUsage=True)` starts reporting. Only the standard library `unittest` module is used, so no additional dependency is required. No window is opened by the tests: `src/rockpaperscissors.py` creates its window in `main()`, which runs only when the file is executed directly, and the tests that call `main()` do so under the dummy SDL video and audio drivers.

## Continuous integration
`.github/workflows/ci.yml` runs on every push to `master` and on every pull request. It installs the dependencies, runs the suite above, and launches the game under the dummy SDL video and audio drivers to confirm it starts and keeps running. Clicking a button still requires a display, so the desktop play-through remains a manual check.

`.github/workflows/browser.yml` runs on the same events and builds the browser version with pygbag, checking that `src/build/web/index.html` was produced. On a manual run (`workflow_dispatch`), or on a push to `master` once the repository variable `ARCADE_ENABLED` is `true`, it deploys the build to [arcade](https://github.com/Stephenson-Software/arcade) with [arcade-deploy](https://github.com/Stephenson-Software/arcade-deploy), as version `<version.txt>+g<short commit>`; the upload token is the `ARCADE_TOKEN` secret.

## Usage reporting
Usage reporting is on by default: the game sends its name (`Rock-Paper-Scissors-2D`), its version and the events `startup` (when the game is launched) and `round-played` (after each round, tagged with its `result`: `win`, `lose` or `tie`) to [trace](https://github.com/Stephenson-Software/trace) at `https://trace.danielstephenson.dev`. Every event also carries a random installation ID (the tag `install`) so installations can be counted rather than events. Nothing about you, your machine, your IP address or your choices is sent. The report is made from a background thread, never blocks the game, and is dropped silently if the service is unreachable.

The first launch writes a `settings.json` at the repository root and prints a one-line notice. If the file cannot be written, reporting stays on for that launch, a message says so, and the notice is shown again on the next launch.

The installation ID is a random UUID kept in a file named `trace-install-id` in the user data directory: `~/.local/share/rock-paper-scissors-2d/` on Linux (or `$XDG_DATA_HOME/rock-paper-scissors-2d/`), `~/Library/Application Support/rock-paper-scissors-2d/` on macOS and `%APPDATA%\rock-paper-scissors-2d\` on Windows. It identifies no person, account or address; delete the file to get a new one. Setting the environment variable `TRACE_INSTALL_ID` sends that value instead and leaves the file alone. The file is only created while reporting is on, so every opt-out below also stops it. The browser build never reports, so it has no ID.

To turn reporting off, any one of these is enough:

- `"usage_reporting": {"enabled": false}` in `settings.json`:

  ```json
  {
    "usage_reporting": {
      "enabled": false
    }
  }
  ```

- the environment variable `TRACE_USAGE_REPORTING=off`, which turns off every program that reports to trace; any value but blank, `true`, `on`, `yes` or `1` does (`false`, `0`, `no`, a typo, ...)
- the environment variable `DO_NOT_TRACK=1` (see [consoledonottrack.com](https://consoledonottrack.com)); any value but blank, `0`, `false`, `off` or `no` does

The environment variables win over `settings.json`. In `settings.json`, only `true` or a missing `enabled` entry leaves reporting on; any other value, such as the string `"false"`, turns it off, and so does `"usage_reporting": false` in place of the block. An existing `usage_reporting` entry is never rewritten, so an opt-out stays put. Other spellings count as off too: a block written as `"usage-reporting"`, `"usageReporting"` or `"UsageReporting"` (or any spelling of "usage reporting") holding `false` or `"enabled": false`, and inside the block `"enable": false`, `"Enabled": false` or `"disabled": true`; the real `usage_reporting` block is then written with `"enabled": false` next to it rather than with reporting on. If `settings.json` exists but cannot be read as a JSON object, nothing is reported, a message says so, and the file is left untouched. The `endpoint` and `key` entries in the same block select where reports go and the key they are sent with. The client is `src/trace_client.py`, vendored from [trace-client-python](https://github.com/Stephenson-Software/trace-client-python); the settings handling is in `src/usage_reporting.py`. Only a launch of `src/rockpaperscissors.py` reports to the real service: `main()` called directly reports nothing, the tests that call `main(reportUsage=True)` either replace `startUsageReporting` with a mock or run as the browser build (which skips reporting), `tests/test_main.py` replaces `main` itself or `asyncio.run` with a mock, the reporting tests send only to a stub server on `127.0.0.1` (and `tests/test_usage_reporting.py` keeps its `settings.json` in a temporary directory), and the CI smoke launch sets `TRACE_USAGE_REPORTING=off`. The browser build never reports: the client sends from a background thread, which the browser cannot start, so `main()` skips reporting when running under pygbag.

Details: https://danielstephenson.dev/usage-reporting

## Dependencies
- pygame
- graphik

### pygame
This project uses [pygame](https://www.pygame.org/) for windowing, drawing, and input. It is declared in `requirements.txt`; the usage-reporting client in `src/trace_client.py` uses only the standard library.

### graphik
This project uses the free and open source [graphik](https://github.com/Stephenson-Software/graphik) library, installed from its `v0.3.0` release archive pinned in `requirements.txt` and imported as `preponderous.graphik`. The browser build installs the same pinned release into `src/` before pygbag packs it (`.github/workflows/browser.yml`).
