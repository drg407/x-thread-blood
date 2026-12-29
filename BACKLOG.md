# BACKLOG

Deferred / later items for x-thread-blood. Promote into work by moving the line into a commit; mark done under Done.

- [ ] (2026-12-29) queryId auto-refresh from abs.twimg.com JS chunks — embedded query IDs in `query_id_for` fail clearly on 404/422 today; trigger: first live 404/422 from X, then port the chunk scrape with `[A-Za-z0-9_-]+` validation (advisor Medium).
- [ ] (2026-12-29) --direct-network (DoH) mode — Blood's http.ClientFetch already resolves via std.sys.Dns; the Python DoH path was a workaround for broken DNS/proxy and carried 6 advisor findings; trigger: DNS resolution actually fails in practice, not speculative porting.
- [ ] (2026-12-29) Live fixture capture for X Articles — unit tests pin entry_id/entryId and entity_map list/dict shapes; Note path live-verified 2026-12-29 (andre_copati 2137625337273913807, closure fix confirmed: 6 posts vs Python's 1); quotes live-verified 2026-12-29 (Kaibahhh 2135758071326749143, 4 quotes incl. nested chain, identical to Python); only X Article payloads remain unverified; trigger: next Article URL pasted, run blood --json and diff against the Python original.

## Done

- [x] (2026-12-29) --media photo downloads (cap 20, ~/x-thread-media/<id>/) — commit 925c144, live-verified on poteto photo post.
