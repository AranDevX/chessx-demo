# Rive Coach Character Contract (`.riv`)

Drop compiled Rive animation binaries into `public/coaches/` with these exact filenames:

- `public/coaches/napoleon.riv`
- `public/coaches/saladin.riv`
- `public/coaches/hannibal.riv`

## Required State Machine & Inputs

- **State Machine name:** `CoachStateMachine`
- **Base layer:** Subtle continuous blinking & breathing loop
- **Trigger inputs:**
  - `idle` (relaxed confident posture, subtle breathing/blinking)
  - `greeting` (welcoming smile with open-palm wave on load/switch)
  - `thinking` (focused tactical gaze with hand on chin/beard during evaluation)
  - `good_move` (enthusiastic grin, thumbs-up or approving nod on Best/Great/Brilliant)
  - `blunder` (concerned/surprised brow + caution/forehead hand gesture on Blunder or `> 2.0` eval drop)
- **Optional Numeric input:**
  - `state` (`0 = idle`, `1 = greeting`, `2 = thinking`, `3 = good_move`, `4 = blunder`)

When `.riv` binaries are absent, `RiveCoachCanvas` automatically skips loading WASM and renders the transparent flat-2D WebP sprite sheet with code-driven spring-bounce transitions.
