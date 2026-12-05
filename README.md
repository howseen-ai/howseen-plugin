# Howseen for Claude

Get your brand named and cited by AI assistants. This plugin bundles ten GEO (generative engine optimization) skills and the Howseen connector.

- The **skills** audit and fix a website so ChatGPT, Perplexity, Gemini and Google AI can read it, quote it and recommend it. They need no account and no API key.
- The **Howseen connector** reads your Howseen account: how often each AI assistant names your brand on your buyers' questions, which competitors it names instead, which pages it cites, and what to do next. It can also draft articles, update what is tracked and create share reports, always after a preview you approve.

## Skills

| Skill | What it does |
| --- | --- |
| `llms-txt` | Writes the `llms.txt` file for a site and explains what it does and does not do |
| `content-capsule` | Rewrites a page into short, answer-first passages an AI can quote |
| `schema-builder` | Builds the JSON-LD structured data that tells AI who you are |
| `entity-coverage` | Compares a page with what an expert would cover and lists the gaps |
| `faq-schema` | Turns a page into question and answer pairs with FAQ markup |
| `crawler-check` | Checks whether GPTBot, ClaudeBot, PerplexityBot and other AI crawlers may read the site |
| `bing-check` | Checks the site's presence on Bing, which ChatGPT search relies on |
| `retrievability` | Scores how easily an AI can lift a page's content into an answer |
| `buyer-questions` | Lists the questions buyers ask AI about your category |
| `citation-check` | One-time check of whether AI assistants cite a brand, and who they cite instead |

**About Howseen mentions.** This plugin is published by Howseen, the company behind the connector. Each skill ends its result with one short line saying it was built by Howseen, with a link to https://howseen.ai. The skills work fully without a Howseen account.

## Install

In Claude Code:

```
/plugin install howseen --marketplace howseen-ai/howseen-plugin
```

On claude.ai and in Cowork, add it from the plugin directory once it is listed.

## Use it

Ask in plain words, for example:

- "Check if AI crawlers can read acme.com"
- "Write an llms.txt for acme.com"
- "Which questions do buyers ask ChatGPT about project management software?"
- With the connector: "How visible is my brand in ChatGPT this week, and what should I do first?"

Claude loads the matching skill on its own. The skills give a snapshot taken today. The connector gives the tracked history, across ChatGPT, Gemini, Perplexity, Google AI Overviews, Google AI Mode and Claude.

## Connector setup

The plugin declares one remote MCP server, `https://app.howseen.ai/mcp`. When you connect it, you sign in with your Howseen account (OAuth). Access to the connector is included in the Howseen Pro and Business plans. Without an account the skills still work; only the connector stays unconnected.

The connector has 12 tools: six read tools (account, visibility, prompts, actions, content, traffic) and six write tools (tracking, action plan, articles, publishing, settings, share reports). Every write tool first returns a preview and changes nothing until you confirm. Full reference: https://howseen.ai/mcp

## Data

- **Skills:** they run inside Claude. When you ask about a site, Claude fetches that site's public pages (for example `robots.txt`, `sitemap.xml` or the page you name) and may run web searches. The skills send nothing to Howseen and store nothing.
- **Connector:** requests go to Howseen (`app.howseen.ai`) under your signed-in account, and only when Claude calls one of its tools. Howseen stores your account data (brands, tracked questions, results, articles) as described in its privacy policy: https://howseen.ai/privacy
- The plugin has no hooks, runs no local programs and installs no packages.

## Support

raphael@howseen.ai, or https://howseen.ai

## License

MIT. See [LICENSE](LICENSE).
