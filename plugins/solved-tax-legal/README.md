# Solved Tax & Legal

Solved gives Claude the library a tax specialist works from: law and official
guidance, updated daily. Claude's answers about tax and law are grounded in the
sources themselves, with a link to the page behind every answer.

With Solved, Claude can:

- Search Solved's library of law and official guidance for the sources behind
  a tax or legal question
- Read a source in full, such as a section, guidance page, judgment or treaty
  Article, with a link to it on solved.legal
- Read a source as it stood on an earlier date, and compare how it changed
  between two dates, where the source records its versions

## What the plugin contains

- **The `legal-research` skill.** It has Claude research tax and legal
  questions with Solved's tools, even when a question does not mention Solved,
  and follow the guidance those tools give for choosing sources, dates and
  citations.
- **The Solved connector.** It connects Claude to Solved's MCP server at
  `https://mcp.solved.legal/mcp`. Connect it from the plugin's Connectors tab.

In Claude Code, install it from a terminal with:

```sh
claude plugin install solved-tax-legal --marketplace solvedlegal/solved-plugins
```

## Requirements

A Solved account with agent access. Each person signs in to their own Solved
account the first time they connect Solved. The sources each person can read
depend on their Solved account, and Solved shows which they can use.

## What Solved receives

The plugin runs no code on your device. Claude sends Solved's server the
searches and reads it makes for you, and, when you ask it to, your feedback
about Solved. Solved reads sources; Solved does not give legal advice.

- Privacy policy: https://solved.legal/privacy
- Terms of service: https://solved.legal/terms-of-service
- Help: https://solved.legal/docs/connect-claude or support@solved.legal
