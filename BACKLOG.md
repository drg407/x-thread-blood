# BACKLOG

Deferred / later items for x-thread-blood. Promote into work by moving the line into a commit; mark done under Done.

- [ ] (2026-12-29) queryId auto-refresh from abs.twimg.com JS chunks — embedded query IDs in `query_id_for` fail clearly on 404/422 today; trigger: first live 404/422 from X, then port the chunk scrape with `[A-Za-z0-9_-]+` validation (advisor Medium).
- [ ] (2026-12-29) --direct-network (DoH) mode — Blood's http.ClientFetch already resolves via std.sys.Dns; the Python DoH path was a workaround for broken DNS/proxy and carried 6 advisor findings; trigger: DNS resolution actually fails in practice, not speculative porting.
## Done

- [x] (2026-12-29) --media photo downloads (cap 20, ~/x-thread-media/<id>/) — commit 925c144, live-verified on poteto photo post.
- [x] (2026-12-29) Live fixture capture for X Articles — Note (andre_copati 2137625337273913807, closure fix: 6 posts vs Python's 1), quotes (Kaibahhh 2135758071326749143, 4 quotes incl. nested chain), and Article (addyosmani 2136723307953262903, 'How to hand Claude Code bigger work') all live-verified against the Python original. The Article diff caught a real bug: numeric entity keys dropped all code blocks (fixed with key_str, 23/23 tests, mutation-checked).
