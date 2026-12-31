# BetterGaming Knowledge

Open gaming knowledge, maintained by the BetterGaming community. Markdown guides are portable and usable without an account, API, MCP server, or application. The [BetterGaming application](https://github.com/willylatorre/bettergaming) provides chat, MCP and contribution review.

Original community guide prose is licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Third-party material, trademarks, and linked works retain their separate rights. Never submit private player data, raw transcripts, or unlicensed third-party material.

Knowledge lives under `games/<game-id>/`. Each `game.json` contains the title, genre and description, plus optional `releaseDate` (validated calendar date in `YYYY-MM-DD`; omit when unknown, preserving an existing database date) and optional `logo` (public HTTPS URL, preferably a first-party BetterGaming asset; the URL does not grant an asset license) and `knowledgeHubs` (an array of `{url, title}` source bookmarks). These curated starter links are references, not proof of claims or permission to copy linked content. BetterGaming's existing approved or removed links may differ until its full bookmark migration is completed.

## Approved public links

A reviewed `games/<game-id>/links.json` is the canonical source and KnowledgeHub bookmark list for that game. It has this format:

```json
{
  "version": 1,
  "knowledgeHubs": [{"url": "https://example.org/wiki", "title": "Game wiki"}],
  "sources": [{"url": "https://example.org/guide", "title": "Guide", "kind": "web"}]
}
```

Source kinds: `web`, `video`, or `image`. Only include reviewed public HTTPS URLs and titles; never credentials, signed links, user identities, thumbnails, raw transcripts, or private notes. A link is not verification of a gameplay claim. Do not delete a migrated links file; use empty arrays when appropriate. Existing games require reconciliation with their published BetterGaming export before the first links manifest is merged; the earlier `game.json` starter hubs are no longer authoritative once `links.json` exists. See the [app migration instructions](https://github.com/willylatorre/bettergaming/blob/main/docs/community-git.md). Knowledge commits do not require a BetterGaming deployment.
