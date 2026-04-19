# mobile-app-poc-bridge

業務用デバイスの AAR を Capacitor Custom Plugin 経由で JavaScript / Vue から呼び出すためのブリッジプラグイン。

## 現況

**scaffold 前のプレースホルダ状態**。現時点では実装コードは含まれず、**調査資料のみ**が置かれている。

- [`docs/2026-04-20-mobile-app-poc-bridge-investigation.md`](docs/2026-04-20-mobile-app-poc-bridge-investigation.md) — 実装前の調査資料（AAR連携・Capacitor Plugin機構・ビルド動線・ランタイムシーケンスを Mermaid 図 13 枚で解説）

## 今後の予定

次のフェーズで以下を実施する:

```bash
npx @capacitor/cli plugin:generate
# Plugin npm name          : mobile-app-poc-bridge
# Plugin id                : com.example.bridge
# Plugin class name        : DeviceBridge
```

scaffold 後は `android/`, `src/`, `ios/`, `package.json` 等が生成される。調査資料の **第2章** を参照。

## 関連リポジトリ

| リポジトリ | 役割 |
|---|---|
| [mobile-app-poc-docs](https://github.com/m-miyawaki-m/mobile-app-poc-docs) | マスター設計・原典プロンプト・各リポジトリのspec/plan |
| [mobile-app-poc-api-spec](https://github.com/m-miyawaki-m/mobile-app-poc-api-spec) | OpenAPI 契約 |
| [mobile-app-poc-mock](https://github.com/m-miyawaki-m/mobile-app-poc-mock) | Prism モック |
| mobile-app-poc-frontend | Ionic + Vue + Capacitor（bridge の消費者） |
| mobile-app-poc-backend | Spring Boot（将来） |

## 技術スタック（予定）

- Capacitor 6.x Custom Plugin
- Android: Java 17+ / AGP 8.2.1
- AAR ライブラリ（業務用デバイス提供元提供）
- TypeScript（フロントエンド向けインターフェース）

## ライセンス

社内利用限定。パブリック npm registry への公開はしない。
