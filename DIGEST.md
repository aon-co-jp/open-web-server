
## Cloudflare の自動更新 / Cloudflare auto update (2026-12-29)

**日本語**: `Admin/SetupFreeDomain` の `domain` にドット入りの名前(例 home.example.com)、`token` に DNS 編集だけの Cloudflare API トークンを渡すと、DuckDNS と同じ5分間隔の更新ループで A(既存なら AAAA も)を更新します。`ddns` feature が必要。`OPEN_WEB_SERVER_FREE_DOMAINS_PATH` を指定すると登録を保存して再起動後も続けます(トークンを含むので権限 0600)。実アカウントでは未確認。
**English**: Pass a dotted name (e.g. home.example.com) as `domain` and a DNS-edit-only Cloudflare API token as `token` to `Admin/SetupFreeDomain`; the same 5-minute loop updates A (and AAAA if present). Needs the `ddns` feature. Set `OPEN_WEB_SERVER_FREE_DOMAINS_PATH` to persist registrations across restarts (contains tokens, mode 0600). Not verified with a real account.
