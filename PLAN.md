# Knock Twice — Lab 09 implementation plan

## Context

Lab 09 asks for a small creative app that uses the `chat()` function from the
starter (`openrouter.js` / `ollama.js` / `webllm.js`), does more than just
display the model's raw answer, and uses a prompt written by the student. The
brainstorm settled on **Knock Twice**: a horror deduction game where something
on the other side of a door can only answer yes/no questions by knocking —
two knocks for yes, one for no, silence if it won't/can't answer. The model's
only job each turn is a strict 3-way classification, which keeps it reliable
even on the small local model already pulled (`gemma3:1b`), and keeps the
validation trivial — exactly the kind of "ask for answers your code can use"
pattern the lab's own `color.js` example demonstrates.

Working repo: `labs/IAT806-Lab09` (reference copy of the starter, untouched).
Deliverable folder: `iat806/projects/iat-806/lab-09/` — this is where the game
gets built, since that's what ships to GitHub Pages and gets linked from
`projects/iat-806/index.html` at hand-in time.

## Game design

**Secret.** At `setup()`, randomly pick one hidden truth from a fixed array
in `knock.js`:
```js
const SECRETS = [
  { id: "lamp",     text: "It wants the lamp on the shelf turned off." },
  { id: "forgive",  text: "It wants to be forgiven for something." },
  { id: "leave",    text: "It wants you to leave the house." },
  { id: "notalone", text: "It is not alone." },
  { id: "open",     text: "It wants you to open the door." },
  { id: "name",     text: "It wants you to say its name out loud." },
];
```
The secret is decided by **your code**, not the model — this sidesteps the
reliability problem of asking a model to stay self-consistent across many
turns, especially on a small local model. The model's job per turn is pure
reading comprehension: "given this fact, does this yes/no question's claim
hold?"

**Asking a question (calls `chat()`):**
```
You are a thing that can only answer by knocking, through a door.
This is secretly true about you: "${secret.text}"
Someone just asked: "${question}"
Decide: given that truth, is the honest answer YES, NO, or is this not
something you can answer with a plain yes or no (too vague, not really
a question, or unrelated to the truth)?
Reply with exactly one word: TWO, ONE, or NONE. Nothing else.
```
Response is trimmed/uppercased and checked against `{"TWO","ONE","NONE"}`;
anything else falls back to `"NONE"` (treated as "it won't answer" rather than
crashing) — same defensive pattern as `color.js`'s `CSS.supports()` check.

- `TWO` → two knock thuds + two knock-marks flash by the door, door jitters once.
- `ONE` → one knock thud + one knock-mark flashes.
- `NONE` → a hiss sound + brief static/glitch overlay, nothing flashes.

Every question — regardless of the answer — costs one pip of a candle/light
meter (default budget: 6). The `draw()` loop (pure p5 animation, **no model
calls inside it**, per the lab's hard rule) renders the candle glow shrinking
and ramps up screen-shake/flicker as pips run low, so tension escalates from
pacing alone, independent of what's actually been said.

**Accusing (no `chat()` call — resolved entirely in JS):** a button per
`SECRETS` entry (shuffled display order so array order doesn't leak the
answer) is always visible. Clicking one compares its `id` to the real
secret's `id`:
- Correct, before the budget hits 0 → **win**: knocking stops, light steadies,
  a short canned calm line is shown (not model-generated, so the win text is
  stable across every backend/model).
- Wrong, or budget reaches 0 with no correct accusation → **lose**: jump-scare
  state (fullscreen flash, low thud, door graphic bursts, a canned dread line).

Keeping the *final* judgment deterministic and model-free is deliberate: the
one place where correctness really matters (did you win or lose) shouldn't
depend on an LLM call succeeding or on fuzzy text matching. The model is only
ever used for the lower-stakes, easy-to-validate per-question signal.

A transcript list on the page logs each question and its knock result, since
a deduction game needs the player to review what they've learned so far.

## Files

In `iat806/projects/iat-806/lab-09/`:

- **Delete**: `story.html`, `story.js`, `color.html`, `color.js`,
  `adventure.html`, `adventure.js`, and the current example-index `index.html`.
  (Untouched reference copies remain in `labs/IAT806-Lab09/starter/`.) The
  lab README explicitly says the examples can be deleted once you have your
  own app.
- **Rewrite `index.html`** as the game shell: title/`<h1>` "Knock Twee" →
  "Knock Twice", the OpenRouter key box (kept, same as every example, just
  unused by the other two backends), question input + Ask button, the
  accusation button row, a light-budget indicator, a transcript `<pre>`, the
  p5 CDN script, **one active backend script** (`ollama.js` uncommented,
  `openrouter.js`/`webllm.js` commented — see below), then `knock.js`. Below
  the game: the hand-in writeup (backend/model used, the prompt, reflection) —
  left as a placeholder to fill in after playtesting.
- **New `knock.js`**: `SECRETS`, state (`secret`, `budget`, `knockState`,
  `shakeTimer`, `gameOver`/`gameWon`), `setup()`/`draw()` for the p5 canvas
  (candle glow, door rectangle, knock-mark glyphs, shake/static effects),
  `askQuestion()` as the click/Enter handler that builds the prompt and calls
  `chat()` (the only place `chat()` is called), `renderAccusations()` /
  `resolveAccusation(id)` for the win/lose check, and three tiny Web Audio
  helpers (`thud()`, `hiss()`, `scream()`) synthesized with oscillators —
  no external audio files needed, keeping the folder dependency-free like the
  rest of the starter.
- **Edit `style.css`**: small additions for the dark/horror look (black
  background, flicker-friendly contrast). It's only used by this game now
  that the other examples are gone, so editing it directly is fine.
- **Untouched**: `openrouter.js`, `ollama.js`, `webllm.js`.

**Default backend while building:** `ollama.js` active (model `gemma3:1b`,
already pulled on this machine, no key to paste, fastest iteration loop).
Swap to `openrouter.js` or `webllm.js` the same way the examples do — comment
one script tag, uncomment another — before deciding what to feature in the
final hand-in write-up. The lab requires trying at least one non-OpenRouter
backend at least once, so part of verification is swapping backends and
re-running a few questions to confirm the enum parsing holds up on each.

## Verification

No automated tests in this static-site repo — verification is manual,
browser-based:

1. Serve the folder over `http://`, not `file://` (Ollama's CORS needs a real
   origin): e.g. `python3.14 -m http.server` from inside `lab-09/`.
2. Confirm Ollama is reachable (`curl localhost:11434`) and `gemma3:1b` is
   pulled (already done).
3. Playtest: ask a question whose answer is obviously true for the chosen
   secret → expect `TWO`; obviously false → expect `ONE`; a non-yes/no
   question ("what's your favorite color?") → expect `NONE`. Confirm the
   budget pip count, candle glow, shake/static, and sounds all react
   correctly, and that it ends correctly both on a correct accusation and on
   running out of budget.
4. Swap the active backend script to `openrouter.js`, repeat a couple of the
   same questions to confirm the fallback-to-`NONE` validation still holds on
   a different model's output formatting.
5. Only after it plays correctly: fill in the hand-in write-up text in
   `index.html`, then add the lab-09 card to
   `iat806/projects/iat-806/index.html` and commit/push — left for a separate
   step after you've reviewed the gameplay, not part of this implementation
   pass.
