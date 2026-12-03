# LinkedIn Article Skill

Get cited by ChatGPT and Google AI Overviews while your own website is still too new to matter. This skill picks a search you can win, finds the page AI cites for it right now, and writes the LinkedIn article that beats it.

A free Claude skill from the [AI Ranking community](https://skool.com/ai-ranking-free).

## Why

A new domain has no authority and takes months to get any. LinkedIn already has it. Earlier in 2026, LinkedIn was the second most cited source in AI search (Semrush, Meltwater), and 75% of the LinkedIn content AI cites comes from personal profiles, not company pages (Meltwater, May 2026).

## What it does

1. **Picks the search:** long-tail and close to buying (alternatives, X vs Y, reviews, best for), and waits for your pick.
2. **Finds the page to beat:** what the AI Overview cites right now, how old and thin it is, and what it misses.
3. **Interviews you first:** five quick questions, so the article carries your real experience. It never invents stories in your name.
4. **Writes the article:** answer in the first lines, headed sections, a comparison, how to choose, FAQ. 800 to 1,500 words, every number sourced.
5. **Gives you the publishing kit:** SEO title and description, the feed post, and an outline if you want a rewritten version for your site.
6. **Tells you how to check:** a daily incognito search, no waiting on Search Console.

## Install

**Claude desktop app or claude.ai:** download `linkedin-article.zip` from the [latest release](https://github.com/NicoSKOOL/linkedin-article/releases/latest) (don't unzip it), then go to Settings > Capabilities > Skills > Upload skill. Turn on web search.

**Claude Code:**

```bash
git clone https://github.com/NicoSKOOL/linkedin-article.git ~/.claude/skills/linkedin-article
```

## Use

> Write me a LinkedIn article that gets me cited. I'm [name], [title] at [business], we sell [service] to [audience].

Already know the search? Add: "The search is [keyword]."

## Data

- **Free:** Claude's web search. You paste the AI Overview sources from an incognito search when it asks.
- **Better (optional):** the [DataForSEO](https://app.dataforseo.com/?aff=182182) connector (`https://mcp.dataforseo.com/mcp`) adds real search volumes and the live AI Overview sources. Pay as you go, a few cents per run.

## Good to know

- Built for B2B and service businesses. The citation data is B2B; a local shop should look elsewhere.
- Publish on your personal profile. The company page can reshare it.
- AI answers change. Check daily for a week, and if you're not cited after two weeks, compare your article with the cited page.

## License

MIT

## Part of AI Ranking

This is one of the free tools from **AI Ranking**, the community where we learn how to get businesses found on Google and recommended by AI (ChatGPT, Google AI Overviews, Perplexity).

**Free community:** [skool.com/ai-ranking-free](https://skool.com/ai-ranking-free)  
Every free skill in one place, with setup guides.

**Premium:** [skool.com/ai-ranking](https://skool.com/ai-ranking)  
For when you want help, not just tools:
- Support when a skill or a site gets stuck
- 1-1 sessions
- Live Q&A calls
- The full training on how to rank in AI search

Built by [Nico Gorrono](https://airankingskool.com/about/)

