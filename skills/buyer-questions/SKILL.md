---
name: buyer-questions
description: Surface the real questions a company's buyers ask AI about its category, mined from where people actually ask them. Use this whenever the user wants to know what their customers ask ChatGPT/Perplexity, what prompts they should be visible for, what content to write, or what questions their category gets. Give Claude a brand, product, or industry — it mines real questions from public discussion and returns a prioritized, trackable set.
---

# buyer-questions

You can't optimize for AI answers until you know the questions being asked. This skill mines the **real** questions buyers ask about a category — the ones worth being the recommended answer to.

## Steps

1. **Frame the category.** From the brand/product/industry given, define what buyers are actually trying to do (e.g. "choose a tool for X", "understand whether Y is worth it", "compare A vs B").
2. **Mine real sources with web search.** Look where people ask out loud: Reddit threads, forums, Quora, Hacker News, "people also ask", comparison and review pages, community discussions. Pull the questions people actually phrase — verbatim where possible — not made-up ones. **Cite the source for each cluster** so the list is grounded, not invented.
3. **Cluster and classify** the questions by buyer stage:
   - **Problem-aware** ("why does X keep happening")
   - **Solution-aware** ("what's the best way to do X")
   - **Comparison** ("A vs B", "alternatives to A")
   - **Decision** ("is A worth it", "does A do Y")
4. **Turn each cluster into a trackable prompt** — the way a buyer would actually type it into ChatGPT ("what's the best tool for X for a small team"). These are the prompts to be visible for.
5. **Prioritize**: which questions are highest-intent (closest to a buying decision) and highest-volume. Mark the top ones.

## Output format

```
## Buyer questions — [category]

### Comparison / decision (highest intent)
- "[real question]"  — source: [where], trackable prompt: "[how a buyer types it]"

### Solution-aware
- "[real question]"  — source: [...]

### Problem-aware
- "[real question]"  — source: [...]

### Track these first
1. "[prompt]" — why: [intent + volume]
```

## Honest note

Only include questions you actually found in real sources. If a cluster is thin, say the signal is thin rather than padding it with plausible-sounding invented questions.

---

*Built by Raphaël Aubry, founder of Howseen (https://howseen.ai). This gives you the questions. Whether AI recommends you as the answer to them — today and as it shifts — is what Howseen tracks, prompt by prompt. → https://howseen.ai*
