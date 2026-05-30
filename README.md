# 🧪 Experiment Lab

OpenClaw代替製品の評価実験記録。上場企業向けRobo Clawベース選定のためのベンチマーク。

## 評価対象

| 製品 | repo | Stars | 言語 | ライセンス | Teams | Slack |
|---|---|---|---|---|---|---|
| NanoClaw | nanocoai/nanoclaw | 29.5k | TypeScript | MIT | ✅ | ✅ |
| IronClaw | nearai/ironclaw | 12.4k | Rust+WASM | MIT/Apache | ❌ | ✅ |
| ZeroClaw | zeroclaw-labs/zeroclaw | 31.6k | Rust | MIT/Apache | ❌ | ✅ |
| Hermes Agent | NousResearch/hermes-agent | 173k | Python | MIT | ✅ (msgraph) | ✅ |

## インフラ

- **実験サーバー:** DigitalOcean sgp1 / 2vCPU / 4GB RAM / Ubuntu 24.04
- **IP:** 167.172.84.165
- **Discord:** #test-nanoclaw / #test-ironclaw / #test-zeroclaw / #test-hermes

## 選定要件

1. ライセンス（MIT/Apache — AGPL除外）
2. OpenClaw同等の設計思想（セルフホスト・マルチチャンネル・メモリ）
3. 実在・実動・活発なメンテナンス
4. 完全OSS・セルフホスト可能
5. セキュリティ設計（分離・Vault・監査）
6. クラウドLinux対応
7. Teams/Slack連携対応

## 進捗

- [x] 評価対象選定
- [x] DOドロップレット作成 (167.172.84.165)
- [x] 基盤セットアップ（Docker / Node.js 22 / Python 3.12 / Rust 1.96 / PostgreSQL 16 + pgvector）
- [x] 全製品クローン済み (/opt/nanoclaw, /opt/ironclaw, /opt/zeroclaw, /opt/hermes)
- [ ] 各製品インストール・設定
- [ ] Discord チャンネル接続
- [ ] Phase 1 テスト実行
