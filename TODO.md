# Lab 09 — TODO

Working repo: `labs/IAT806-Lab09` (fork of `IAT-806/Lab09`, upstream remote added).
Deliverable copy already made at `iat806/projects/iat-806/lab-09/` (starter files copied, untracked in git so far).

## Local setup done
- [x] Forked + cloned `IAT-806/Lab09` → `DaoTwenty/IAT806-Lab09`
- [x] Starter files copied into `iat806/projects/iat-806/lab-09/`
- [x] `ollama pull gemma3:1b` (0.8GB, runs on any laptop)
- [ ] `ollama pull gemma3:4b` — blocked, machine disk is almost full (227MB free). Retry once space is freed, or skip and stick with `gemma3:1b`.

## Explore the examples first
- [ ] Open `lab-09/index.html` with Live Server, try **Story**, **Color**, **Adventure**
- [ ] Try at least one example with Ollama or WebLLM, not just OpenRouter (required)
- [ ] Read `story.js`, `color.js`, `adventure.js` — note the pattern each uses (plain answer / validated answer / running conversation history)

## Build the actual app
- [ ] Pick a direction (start from an example or from scratch) — must:
  - [ ] call `chat()` from one of `openrouter.js` / `ollama.js` / `webllm.js`
  - [ ] do more than display the raw answer — it must change a sketch, score, colors, or what happens next
  - [ ] use a prompt you wrote yourself
- [ ] Keep only one `<script>` line active in `index.html` for the chosen backend; comment out the other two
- [ ] Validate/parse the model's answer before using it (see `color.js` for the pattern)
- [ ] Only call `chat()` on an event (click/keypress) — never inside `draw()`
- [ ] Iterate on the prompt; keep brief notes on what you tried and what changed

### Bonus (optional)
- [ ] Same prompt, two backends side by side (e.g. OpenRouter vs Ollama)
- [ ] Mix in ml5.js — describe what the webcam sees, feed that into the prompt

## If using Ollama for the live GitHub Pages version
- [ ] Set `OLLAMA_ORIGINS` so GitHub Pages can reach `localhost` (see README "Putting it on your website")
- [ ] Record a screenshot/short screen recording as a fallback for graders without Ollama running

## Hand-in
- [ ] In `lab-09/index.html`: replace title/`<h1>` with the app's name
- [ ] Under the app, write: which backend + model used, the prompt text, 2–3 sentences of reflection (what worked, what surprised you, Ollama/WebLLM vs OpenRouter)
- [ ] Add a card/link for lab-09 in `iat806/projects/iat-806/index.html`
- [ ] Commit + push `iat806` repo, verify it loads on GitHub Pages
- [ ] Canvas submission: live page link + `lab-09` GitHub folder link
