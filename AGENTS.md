# open-web-server — Codex / ChatGPT

## VersionLessAPI / 互換性

Before changing public types, schemas, routes or RPC methods, check POLICY.md and PORTING.md. Add optional contracts first, keep existing clients working, and record deprecation and usage checks. Do not add REST or a versioned URL. Existing versioned names remain compatibility surface until a safe, measured migration is complete.

公開型、スキーマ、経路、RPC メソッドを変更する前に POLICY.md と PORTING.md を確認します。先に任意の契約を追加し、既存クライアントを維持し、非推奨化と利用状況の確認を記録します。REST と版付き URL は追加しません。既存の版付き名称は安全性と利用状況を確認した段階移行が完了するまで互換面として保ちます。

## Cloudflare の自動更新 / Cloudflare auto update (2026-12-29)

**日本語**: `Admin/SetupFreeDomain` の `domain` にドット入りの名前(例 home.example.com)、`token` に DNS 編集だけの Cloudflare API トークンを渡すと、DuckDNS と同じ5分間隔の更新ループで A(既存なら AAAA も)を更新します。`ddns` feature が必要。`OPEN_WEB_SERVER_FREE_DOMAINS_PATH` を指定すると登録を保存して再起動後も続けます(トークンを含むので権限 0600)。実アカウントでは未確認。
**English**: Pass a dotted name (e.g. home.example.com) as `domain` and a DNS-edit-only Cloudflare API token as `token` to `Admin/SetupFreeDomain`; the same 5-minute loop updates A (and AAAA if present). Needs the `ddns` feature. Set `OPEN_WEB_SERVER_FREE_DOMAINS_PATH` to persist registrations across restarts (contains tokens, mode 0600). Not verified with a real account.
