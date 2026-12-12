# Escape Room — Project Backlog & Milestone Chart

**Status key:** To Do → In Progress → Done
**Rule:** whoever is Driver for a task commits & pushes it from their own GitHub account. Swap Driver/Navigator after each task.

## Backlog (the 9 requirements)

| # | Task | Owner (Driver) | Navigator | Status | How to test |
|---|------|----------------|-----------|--------|-------------|
| 1 | **Running score + game loop** — read a command each turn with `UserInput.getLine()` (static), keep `score` updated | Tanjerr | srr495 | Done | Type commands; loop keeps asking |
| 2 | **Help** — `help` / `?` prints every valid command, score unchanged | srr495 | Tanjerr | Done | Score same before and after `help` |
| 3 | **Invalid command penalty** — unknown command deducts points (final `else`) | srr495 | Tanjerr | Done | Type `xyz`, score goes down |
| 4 | **Move one space** — `right/left/up/down` (`r/l/u/d`) → `score += game.movePlayer(±m, 0 or ±m)`, `score++` on a successful move | Tanjerr | srr495 | Done | Player moves; hitting a wall shows penalty |
| 5 | **Jump** — `jr/jl/ju/jd` → `game.movePlayer(±2*m, …)` | srr495 | Tanjerr | Done | Player moves 2 squares; can't jump walls |
| 6 | **Pick up prize** — `pickup` / `p` → `score += game.pickupPrize()` | Tanjerr | srr495 | Done | On a coin: score up; elsewhere: penalty |
| 7 | **Spring a trap** — add a command (e.g. `spring`), check `game.isTrap(dx, dy)` then `score += game.springTrap(dx, dy)` | srr495 | Tanjerr | Done | Next to a trap: score up; none: penalty |
| 8 | **Replay** — print score + `game.getSteps()` *before* `score += game.replay()` | Tanjerr | srr495 | Done | Board resets, steps shown first |
| 9 | **Quit** — `quit` / `q` sets `play = false` | srr495 | Tanjerr | Done | Game window closes, final score prints |

### Java constructs checklist (graded)
- [x] `.equals()` for every String comparison (never `==`)
- [x] `if` / `else if` / `else` chain for commands
- [x] A compound Boolean (`&&` or `||`), e.g. `cmd.equals("right") || cmd.equals("r")`
- [x] `++` used (e.g. `score++`)
- [x] Calls a static method (`UserInput.getLine()`) and non-static GameGUI methods (`game.movePlayer(...)`)
- [x] Comments explaining each feature; no runtime errors

### Design decisions to make together
- Command name(s) for springing a trap, and which direction it checks (add them to `validCommands`).
- How many points to deduct for an invalid command.

## Milestone Chart

| Milestone | Estimated Time | Actual Time |
|-----------|---------------|-------------|
| 1. Game loop + running score | 30 min | 35 min |
| 2. Help message | 10 min | 10 min |
| 3. Invalid command penalty | 10 min | 10 min |
| 4. Move one space | 30 min | 20 min |
| 5. Jump | 15 min | 10 min |
| 6. Pick up prize | 10 min | 10 min |
| 7. Spring a trap | 25 min | 30 min |
| 8. Replay | 15 min | 10 min |
| 9. Quit | 5 min | 5 min |
| 10. Comments + full retest of all features | 20 min | 20 min |

## Submission checklist
- [x] Repo URL with commits from **both** accounts
- [x] This backlog (link or screenshot) with every task marked Done
- [x] Screenshots: game window + console output
- [x] Live demo (explain two code segments + milestone chart) **or** video with both voices
