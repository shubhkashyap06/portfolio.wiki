# Ask AI Assistant

The chat on the site *feels* like an AI, but there's **no AI service, API key or server** behind it. It's retrieval over my own content, running entirely in the visitor's browser. That makes it free, instant and private, and it can't invent facts about me.

Files: `src/components/AskAI.jsx` (panel), `src/lib/assistant.js` (answers), `src/lib/retrieve.js` (search), `src/data/knowledge.js` (extra Q&As).

## How a question is answered

`getReply(history)` runs this pipeline:

```
question
  │
  ├─ 1. add context        "tell me more about it" → adds the last project/event mentioned
  │
  ├─ 2. own Q&A, near-exact   knowledge.js match covering ≥95% of the question → answer
  ├─ 3. rules (knownAnswer)   greetings, projects, hackathons, EvoDoc, tech, contact, CGPA…
  ├─ 4. search                BM25 over knowledge.js, then over every passage on the site
  ├─ 5. broad fallback        "what has he built?" → project list
  │
  ├─ nothing? fix spelling and run 2–5 again
  │
  └─ still nothing → "I don't have that one… ask him at <email>"
```

### 1. Follow-ups
If the question contains *it / that / more / they*, the assistant looks back through earlier messages for a project, EvoDoc or a hackathon and appends it. So "what's PanelKit?" followed by "how is it secured?" works.

### 3. Rules
`knownAnswer()` handles common intents directly from `profile.js`: projects (with aliases like "kanban" → TaskOrbit), hackathons, EvoDoc, a specific technology ("does he know Solidity?" lists where it was used), links and contact, availability, relocation, CGPA, education and the race. Personal questions (age, salary…) get a polite redirect to email.

### 4. Search (BM25)
`retrieve.js` is a tiny search engine:

- **Tokenising:** lowercase, drop stop words, a light stemmer (`ing/ed/es/s`), and a synonym map (`ml → ai`, `customers → client`, even some Hinglish like `padhai → study`).
- **Scoring:** standard BM25 (k1 = 1.2, b = 0.75), so rare words count more than common ones.
- **Cover:** the share of the question's word weight that a passage contains. An answer is only used if cover ≥ 0.6, which stops weak matches from producing confident nonsense.
- **Two indexes:** `knowledge.js` Q&As first, then site passages (project stories, journey, hackathons, `assistantFacts`).
- **Quoting:** long passages are trimmed to the two sentences closest to the question and quoted in first person ("In his words: …"), with a link to the full project story.

### Spelling correction
`speller()` builds a vocabulary from every word on the site and fixes typos within 1–2 edits (Damerau–Levenshtein, so swapped letters count as one slip): `hackthon → hackathon`, `intership → internship`.

## Why not a real LLM?

- No API bill or key to leak on a static site
- Answers can only come from what I wrote, so there's no hallucinated experience
- Works instantly and offline once the page has loaded

> `.env.example` still mentions `ANTHROPIC_API_KEY` from an earlier experiment, but nothing reads it. See [[Known Issues|Known-Issues]].

## Testing changes

Run `npm run dev`, open the chat and try:

- an exact question from `knowledge.js`
- a reworded version
- a typo version
- a follow-up ("tell me more about it")
- something it shouldn't know. It should say so and point to email.
