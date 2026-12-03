# 28-Day Coach — Research Brief for Cowork Agents

Goal: a voice-enabled AI life coach that runs a 28-day anti-procrastination program, chases you before deadlines chase you, runs on the Claude subscription only (no API fees), speaks in a voice you choose or create, and never has to go through the App Store.

Each track below is a standalone brief. Paste one per Cowork agent. Every agent should return: findings with source links, a one-paragraph recommendation, and open risks. Dates matter: anything older than mid-2026 about Anthropic plans, Safari, or WebGPU should be re-verified.

---

## Track A — Reference product teardown ("28 Day Challenge" and neighbors)

Find the exact app the user saw (search App Store and Google Play for "28 day challenge" + AI coach / life coach / procrastination; it may be branded differently). Then tear it down:
- Core loop: onboarding questions, daily structure, how it coaches (chat, voice, calls, push nudges), what it tracks, how it escalates when you slip.
- The 28-day arc: what happens week 1 vs week 4, how it handles missed days, what "graduation" looks like.
- Pricing, reviews (1-star and 5-star themes), screenshots.
- Compare against: Attainify, Face It, Daimonion (Focus & Discipline), Hapday, CallCoach, Project 75, Life Maxxing AI.
Deliver: a feature matrix and a list of the 10 behaviors worth copying and the 5 worth avoiding.

## Track B — Coaching methodology (what actually works for procrastination)

Build the coaching playbook the AI will run from. Ground it in evidence, not vibes:
- Temporal Motivation Theory (Steel), Pychyl and Sirois on procrastination as emotion regulation, self-compassion vs. self-criticism outcomes.
- Implementation intentions (Gollwitzer), WOOP / mental contrasting (Oettingen), Tiny Habits (Fogg), habit stacking, "two-minute rule."
- Commitment devices and accountability (stickK, Beeminder, Focusmate): what the effect sizes look like, what backfires.
- Deadline-driven people: how to manufacture ethical urgency early instead of panic late (self-imposed interim deadlines, public commitments, pre-commitment of consequences).
- Business owner specifics: separating "run the business" tasks from "grow the business" tasks; the weekly review.
Deliver: (1) a 28-day arc by week with daily themes, (2) a daily check-in script (morning plan, midday nudge, evening review), (3) escalation rules from gentle to firm with no shaming, (4) a system prompt draft for the coach persona, (5) safety boundaries (not therapy; what to say if the user mentions crisis).

## Track C — Running Claude on the subscription only (no API key)

Verify current Anthropic policy as of December 2026. Primary sources only:
- support.claude.com article 15036540 ("Use the Claude Agent SDK with your Claude plan"): monthly Agent SDK credit amounts per plan, what counts (Agent SDK, `claude -p`, third-party apps authenticated via Claude Code login), and whether an October 2026 revision changed the model to linked-Console API credits.
- code.claude.com legal-and-compliance page: what personal vs. product use is permitted on subscription OAuth.
- Claude Artifacts "Claude-powered" pages: the `sample` capability (page asks Claude using the viewer's subscription). Confirm: rate limits, consent prompt behavior, model tiers, and whether it works when the artifact is opened inside the Claude iOS app, in mobile Safari, and when installed as a Mac app from Claude Desktop.
- Claude Code cloud scheduled tasks (claude.ai/code/scheduled): confirm they run on Pro/Max with the computer off, can push a notification to the phone and send email on completion, and can read/write a GitHub repo for state.
Deliver: a decision matrix of the four runtimes (artifact `sample`, cloud scheduled task, Agent SDK on subscription credit, Claude Desktop + MCP) with cost, policy risk, and mobile reach.

## Track D — Custom voice output (TTS with a voice you create)

The user does not want Anthropic's built-in voices. Find the lightest path to a cloned or custom voice.
In-browser (no server, free):
- VoxShot (github.com/m96-chan/voxshot): Chatterbox ONNX via Transformers.js on WebGPU. Quality, latency, model download size, license.
- Pocket TTS / pocket-voice (github.com/hemanth/pocket-voice, Kyutai Pocket TTS ONNX): clone from 5-10 s of audio, voices saved in IndexedDB.
- Sopro TTS (github.com/samuel-vitorino/sopro, @soprotts/onnx-web): 120M params, 5-20 s reference.
- Kokoro-js (fixed voices, no cloning) as a quality fallback. Browser speechSynthesis (system voices) as the zero-download fallback.
Local on a Mac (free, higher quality): Chatterbox, F5-TTS, Fish Speech, Qwen3-TTS, XTTS v2, Kyutai Pocket TTS on Apple Silicon. Hosted (paid, cheapest tier): ElevenLabs, Cartesia, Fish Audio, Hume. Give monthly cost at ~15 minutes of speech per day.
Must answer:
- Does WebGPU work in iOS Safari 26+ and inside a sandboxed iframe (Claude artifact pages)? Does WASM fallback hit acceptable latency on an iPhone?
- Can an artifact page fetch a 100-400 MB ONNX model from Hugging Face (CSP / cross-origin), or must the model be uploaded as an artifact asset?
- Licenses for commercial-ish personal use; consent and disclosure obligations when cloning a real person's voice (ELVIS Act and similar).
Deliver: one primary and one fallback TTS path, with a 10-line integration sketch for each.

## Track E — Voice input (speech to text)

- Claude artifact `dictation` capability: confirmed for Chromium tabs and the Claude desktop app. Test whether it exists in the Claude iOS app and mobile Safari.
- Web Speech API SpeechRecognition on iOS Safari and in Home Screen web apps on iOS 26 (reports conflict; test on device).
- In-browser Whisper / Moonshine via Transformers.js: size, latency, iPhone viability.
- Fallback: iOS keyboard dictation into a text box (always works).
Deliver: the voice-input path per surface (iPhone in Claude app, iPhone Safari, Mac desktop app).

## Track F — Distribution without the App Store, and how the app "chases" you

- Claude artifact opened from the Claude iOS app: can it be pinned, does it keep login and `db` state, how many taps to reach it.
- iOS Home Screen web app (PWA) in iOS 26: install steps, Web Push support, what breaks (speech, storage eviction).
- Claude Desktop "install as app" for Mac: notifications, menu bar item, global shortcut.
- Push nudges without a native app: cloud scheduled task push notifications to the Claude mobile app, email, Google Calendar events with alerts, Slack DM. Which arrive reliably, and which can be tapped to open the coach.
- If a native shell is ever wanted: TestFlight and ad hoc install with a $99 developer account, AltStore / Sideloadly with a free account (7-day re-sign). Cost and friction.
Deliver: the day-one path and the upgrade path.

## Track G — State, memory and privacy design

- Claude artifact `db` capability: per-user private documents, rules, limits. What to store: goals, the 28-day plan, daily commitments, check-ins, slips and reasons, streaks, deadlines, voice settings.
- `sample` is memoryless: design the context pack sent on every call (profile + plan + last 7 days + today's state), with a token budget and a nightly summarization step.
- Where the data lives, who at Anthropic/org can see it, export and delete.
Deliver: a data model and the context-packing template.

## Track H — Guardrails

- Coach vs. therapist boundary; crisis language detection and routing.
- Tone rules: firm, specific, never shaming; how to handle repeated failure days without the user quitting.
- Voice cloning consent record (who the voice is, that they agreed, date).
