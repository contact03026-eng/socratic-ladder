# Socratic Ladder

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**A tutor that only asks questions.**

[Open the app](https://contact03026-eng.github.io/socratic-ladder/) · [Pollinations](https://pollinations.ai)

Socratic Ladder helps you learn by climbing a ladder of questions instead of being handed answers. You choose a topic, the tutor asks one to three short questions, and every reply you send moves you one rung up: **Clarify → Assumptions → Evidence → Consequences → Own it**. At the top, you state the idea in your own words — because you found it, not because it was told to you.

## Why it is different

- **No answers, ever.** The system prompt forbids statements, explanations and hints. A second pass checks the reply contains a real question; if it does not, the tutor corrects itself before you see it, and a question ladder fallback guarantees the conversation never turns into a lecture.
- **The ladder makes progress visible.** Each rung is a different kind of question, so learners see that "learning" is a sequence of better questions, not a wall of text.
- **Your balance, your keys.** Sign-in uses [Pollinations Pay](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md): the app never asks for a key, never stores one, and never sees your password. You approve a small budget in the official consent screen.

## How it works

1. Click **Connect to learn** (top right). The official `<polli-connect>` component runs the OAuth + PKCE flow and hands the page a scoped `sk_…` key with a **$1 budget** for 7 days.
2. Type what you want to understand and what you already think.
3. The app calls `https://gen.pollinations.ai/v1/chat/completions` (model `openai/gpt-5.4-nano`) with your key. Each request costs a fraction of a cent.
4. Answer the questions. Every two answers, the ladder moves up.

Nothing is stored on a server. The key lives in `sessionStorage` (the component's default), the conversation lives in the tab's memory, and closing the tab ends both. The app is a static site: no backend, no database, no analytics.

## Privacy

- No accounts of its own, no cookies, no tracking scripts.
- The tutor is instructed never to ask for names, ages, locations or school details.
- Messages are sent only to Pollinations to generate the next question.

## Run locally

```bash
python -m http.server 8080
# open http://localhost:8080
```

Any static file server works. There is no build step.

## Stack

Vanilla HTML, CSS and JavaScript. One dependency, loaded from a CDN: [`@pollinations/ui` connect component](https://cdn.jsdelivr.net/npm/@pollinations/ui@0.1.0-alpha.20/dist/connect.js).

## Quest

Built for the Pollinations community quest **“A tutor that only asks questions”**: [#23941](https://github.com/pollinations/pollinations/issues/23941).

## License

MIT
