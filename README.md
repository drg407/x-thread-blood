# x-thread-blood

Blood port of `nyanshiba/muse-tan`'s `x_thread.py` (MIT, pinned commit
`52619956593c0ad99b9024ac7f564bed973b4528`).

Reads public X posts, threads, replies, quotes, and Articles via the
unauthenticated X Web GraphQL (guest token + `TweetResultByRestId` /
`TweetDetail` / `ArticleByTweetId`). No browser, no account, no API key,
no cookies. Egress is limited to `x.com`, `api.twitter.com`, and (with `--media` only) `https://pbs.twimg.com` — media URLs are allowlist-checked before any fetch.

## Use

```
blood run -- <status URL or post ID> [--json] [--mode thread|post] [--media]
```

`--media` downloads photo attachments (small variant, cap 20 per run) to
`~/x-thread-media/<post id>/` and lists them as `[media] photo <w>x<h> -> <path>`
lines in the digest (and a `media` array in `--json`).

Exit codes: 0 ok, 2 bad usage/URL, 3 start post unavailable.

## Tests

```
blood check
blood test
```

## Review fixes baked in (vs the Python original)

From the 2026-12-29 advisor review (`pr-reviews/muse-tan-review-20261229-1601.md`):

- Thread author anchored to the **start post**, not the oldest ancestor.
- Closure promotes author posts whose parent is in `reply_map` too
  (previously dropped author replies to other users' replies).
- Quote parsing is depth-bounded (`QUOTE_DEPTH_CAP`); quote refetch clears
  the stale `unavailable` flag on success.
- No debug file writes; errors classified by type, not by a direct-mode flag.
- ASCII-digit-only post IDs (path-traversal guard preserved).
- Video/GIF-only posts get a distinct `media_unsupported` state instead of
  looking empty (exit 3). Body posts are flattened in the digest like
  replies/quotes, so untrusted newlines can't forge `[x-thread] notes:`
  headers. Counts fall back from `counts` to `legacy`; GraphQL `errors`
  alongside `data` are preserved as `[x-thread] notes:` diagnostics.

Deferred (see BACKLOG.md): `--direct-network` (DoH), queryId auto-refresh
(embedded query IDs, fail clearly on 404/422), and live fixture capture for
quotes/Articles.
