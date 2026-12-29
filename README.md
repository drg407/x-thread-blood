<p align="center">
  <img src="assets/banner.png" width="1280" alt="Crimson stream of code flowing through a terminal window">
</p>

# x-thread-blood

Blood port of `nyanshiba/muse-tan`'s `x_thread.py` (MIT, pinned commit
`52619956593c0ad99b9024ac7f564bed973b4528`).

Reads public X posts, threads, replies, quotes, and Articles via the
unauthenticated X Web GraphQL (guest token + `TweetResultByRestId` /
`TweetDetail` / `ArticleByTweetId`). No browser, no account, no API key,
no cookies. Egress is limited to `x.com`, `api.twitter.com`, and (with
`--media` only) `https://pbs.twimg.com` — media URLs are allowlist-checked
before any fetch, and downloaded files are written symlink-safely.

Requires the [Blood](https://github.com/anomalyco/blood) toolchain on PATH.

## Use

```
blood run -- <status URL or post ID> [--json] [--mode thread|post] [--media]
```

`--media` downloads photo attachments (small variant, cap 20 attempts per
run) to `~/x-thread-media/<post id>/` and lists them as
`[media] photo <w>x<h> -> <path>` lines in the digest (and a `media`
array in `--json`). Writes refuse any pre-existing symlink at the output
path or its parent directories.

Exit codes: 0 ok, 2 bad usage/URL, 3 start post unavailable.

## Tests

```
blood check
blood test
```

35 tests covering the pure helpers: ID validation, link expansion,
HTML entity decoding, article `entity_map` handling (list and dict
shapes, numeric keys), media allowlisting, chain diagnostics, and
rendering.

## Review fixes baked in (vs the Python original)

From two 2026-12-29 advisor reviews (of the Python original and of this
port):

- Thread author anchored to the **start post**, not the oldest ancestor.
- Closure promotes author posts whose parent is in `reply_map` too
  (previously dropped author replies to other users' replies).
- Quote parsing is depth-bounded; quote refetch clears the stale
  `unavailable` flag on success.
- No debug file writes; errors classified by type, not by a direct-mode flag.
- ASCII-digit-only post IDs (path-traversal guard preserved).
- Video/GIF-only posts get a distinct `media_unsupported` state instead of
  looking empty (exit 3). Body posts are flattened in the digest like
  replies/quotes, so untrusted newlines can't forge `[x-thread] notes:`
  headers. Counts fall back from `counts` to `legacy`; GraphQL `errors`
  alongside `data` are preserved as `[x-thread] notes:` diagnostics.
- Media URLs are validated against `https://pbs.twimg.com` exactly (no
  subdomains, ports, or userinfo) before any fetch; downloads align by
  media index so one failed photo can't shift later paths.
- `chain_ok` accounts for promoted author replies; numeric HTML entities
  reject surrogates, overflow, and values above `0x10FFFF`.

Live-verified against the Python original on: a single post with replies,
a 6-post Note thread, multi-post threads, nested quotes, and an Article
with fenced code blocks.

Deferred (see BACKLOG.md): `--direct-network` (DoH) and queryId
auto-refresh (embedded query IDs, fail clearly on 404/422).

## License

MIT + NO CLAUDE License (MITNC-1.0) — see [LICENSE](LICENSE).
