# Ask Me Anything — Lauren Sumoba

A portfolio that doesn't sit still. Instead of another scroll-and-skim resume site, this is a single-page chat interface — you ask questions, I (well, a scripted version of me) answer them.

**[→ Live site](#)** &nbsp;·&nbsp; [Résumé](./Lauren-Sumoba-Resume.pdf) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/lauren-sumoba-9323191a4/)

---

## Why a chatbot?

I'm a digital strategist trying to pivot into product marketing, and one of the roles I want most (Wealthsimple's Product Marketing team) specifically asks for someone who acts as an "AI-native marketer." I could write that on a resume. Or I could build something that proves it.

So: no framework, no backend, no API calls to a real LLM. Just HTML, CSS, and vanilla JavaScript, running entirely in the browser. It's a small, honest flex — the kind of thing that's more convincing built than described.

## How it actually works

It's simpler than it looks, on purpose:

- **Keyword-matched intents.** Every question gets scored against a set of hand-written response objects, each with a list of trigger keywords. Highest score wins; ties and misses fall back to a default nudge toward the suggested questions.
- **No real AI, no pretending otherwise.** Ask it "are you a real AI?" and it'll tell you straight — it's a very organized FAQ with good UX, not a language model. Transparency felt more on-brand than the illusion.
- **Real proof, not just claims.** The "show me your work" intent pulls in live Instagram embeds of actual campaigns, not screenshots or descriptions.
- **Single file, zero dependencies.** The whole thing — markup, styling, and logic — lives in one HTML file. Open it, no build step required.

## Stack

`HTML` · `CSS` · `Vanilla JS` · Google Fonts (Bricolage Grotesque, Inter, Space Mono) · Instagram oEmbed

## Running it locally

No install, no server. Clone the repo and open `index.html` in a browser — or, since it's named `index.html`, GitHub Pages will serve it automatically at your repo's Pages URL.

```bash
git clone <this-repo>
cd <this-repo>
open index.html
```

## What's next

- Expanding the intent library as new questions come up in real conversations
- Considering a lightweight fuzzy-match layer instead of pure keyword scoring

---

Built by Lauren Sumoba — [laursumoba@gmail.com](mailto:laursumoba@gmail.com)
