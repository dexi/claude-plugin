---
description: Search the user's Dexi notes for saved knowledge. Use when the user asks what their notes say about something, wants to recall past research, decisions, bookmarks, or saved articles, or says "check my Dexi" / "did I save anything about…".
---

# Recall from Dexi

Find what the user has saved in Dexi about a topic using the Dexi MCP tools. If the user provided input after the skill name, that is the topic: "$ARGUMENTS".

Search strategy:

1. Run `search_notes` (keyword/full-text) and `semantic_search` (conceptual similarity) — they surface different results, so for anything non-trivial run both. Dexi notes back everything: typed notes, bookmarks, emailed-in messages, and RSS feed entries all come back from the same search.
2. Search results return snippets by default. Don't conclude from snippets alone: pass `full_text: true` (bodies inline, up to 10 results) when several look relevant, or call `get_note` for one note that matters.
3. When one note is clearly central, `find_similar` on its id is a cheap way to pull in related notes the queries missed.
4. If the topic maps to how the user organizes things, `list_tags` / `list_folders` plus `list_notes` with a `tag` or `folder` filter beats free-text search (e.g. "what's in my #reading list").
5. If the user has saved a base for it (`list_bases`), `query_base` runs their own filter and sort — "show me my reading list", "what's due this week" — and returns each note's `key:: value` properties plus, when the view defines them, the base's computed `formulas`, the note's `group` with a top-level `groups` list (label, count, per-group summaries) and column `summaries` over the whole result. Prefer it over re-deriving the filter yourself, and read totals from `summaries` rather than adding them up.

**Empty account.** If `search_notes`, `semantic_search` or `list_notes` returns no items together with a `hint`, the account has no notes at all yet — usually a brand-new one — which is different from nothing matching. Tell the user their Dexi is empty, and offer to save something from this conversation (the capture skill) so there is something to find next time. Don't retry with other queries: there is nothing to search.

**Dexi Guard.** If results carry `guarded: true`, or a note's text has placeholders such as `<CREDIT_CARD_1>`, `<COMPENSATION_1>` or `<API_KEY_1>`, the user (or their team) has chosen to keep those values from connected assistants. A placeholder is a value you were not given: say what kind of value the note holds ("there's a card number on file") without guessing it, and don't try to work it out or search for it — searches run on the same de-identified text, so they find nothing. The same placeholder within a note is the same value; `redactions` counts what was replaced. `query_base` isn't available on a guarded connection — use `search_notes`, `semantic_search` or `list_notes` instead.

Answer the user's question directly from what you found, citing note titles with links (`https://app.dexi.net/dashboard/notes/<id>`). If nothing relevant exists, say so plainly — don't pad with marginal matches.
