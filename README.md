# RxDB 学習カリキュラム

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 概要

このリポジトリは、RxDB（Reactive Database）の包括的な学習カリキュラムです。技術的原理から実務応用まで、体系的に学習できる教材を提供します。

## RxDBとは

RxDB は、JavaScript アプリケーション向けの**ローカルファースト、リアクティブ NoSQL データベース**です。ブラウザ、Node.js、React Native、Electron など、あらゆる JavaScript 環境で動作します。

### 主な特徴

- **リアクティブ**: RxJS ベースで、データ変更を自動的に監視・通知
- **オフラインファースト**: ネットワークなしでも完全に機能
- **マルチプラットフォーム**: 単一のコードベースで複数の環境に対応
- **柔軟なストレージ**: IndexedDB、SQLite、メモリなど多様なストレージバックエンド
- **強力なレプリケーション**: HTTP、GraphQL、WebSocket、Supabase など多数のプロトコル対応

## カリキュラム構成

### 📚 理論編

| 章 | タイトル | 内容 | 所要時間 |
|---|---------|------|---------|
| 1 | [RxDB の概要と歴史](curriculum/chapters/01-overview-and-history.md) | RxDB の誕生背景、発展の歴史、設計思想 | 1時間 |
| 2 | [技術的原理とアーキテクチャ](curriculum/chapters/02-technical-principles.md) | コアアーキテクチャ、リアクティブプログラミング、ストレージ抽象化 | 2時間 |
| 3 | [機能一覧と詳細](curriculum/chapters/03-features-overview.md) | 全機能の網羅的解説、ユースケース | 3時間 |

### 💻 実践編（ハンズオン）

| レベル | タイトル | 内容 | 所要時間 |
|--------|---------|------|---------|
| 基礎 | [はじめての RxDB](curriculum/hands-on/basic/01-getting-started.md) | セットアップ、基本的な CRUD 操作 | 1-2時間 |
| 基礎 | [スキーマとバリデーション](curriculum/hands-on/basic/02-schema-validation.md) | データモデル設計、バリデーション | 1時間 |
| 基礎 | [クエリとリアクティブ購読](curriculum/hands-on/basic/03-queries-reactive.md) | クエリ API、リアルタイムデータ監視 | 2時間 |
| 中級 | [レプリケーション実装](curriculum/hands-on/intermediate/01-replication.md) | サーバー同期、競合解決 | 2-3時間 |
| 中級 | [暗号化とセキュリティ](curriculum/hands-on/intermediate/02-encryption-security.md) | データ暗号化、セキュアな実装 | 2時間 |
| 中級 | [パフォーマンス最適化](curriculum/hands-on/intermediate/03-performance.md) | インデックス、圧縮、チューニング | 2時間 |
| 実務 | [タスク管理アプリ](curriculum/hands-on/advanced/01-task-manager-app.md) | フル機能のタスク管理アプリ構築 | 4-6時間 |
| 実務 | [オフライン対応 EC サイト](curriculum/hands-on/advanced/02-ecommerce-offline.md) | オフライン対応のショッピングカート | 6-8時間 |
| 実務 | [リアルタイムコラボレーション](curriculum/hands-on/advanced/03-realtime-collaboration.md) | マルチユーザー同期、CRDT 活用 | 6-8時間 |

## 学習の進め方

### 推奨学習パス

```
1. 理論編（1章 → 2章 → 3章）を通読
   ↓
2. 基礎ハンズオン（3つ全て）を実施
   ↓
3. 中級ハンズオン（興味のあるテーマを選択）
   ↓
4. 実務ハンズオン（プロジェクトを1つ完成）
```

### 学習目標レベル

- **初級**: RxDB の基本概念を理解し、簡単な CRUD アプリケーションを作成できる
- **中級**: レプリケーション、暗号化、最適化を実装できる
- **上級**: 実務レベルの複雑なアプリケーションを設計・実装できる

## 環境構築

### 必要な前提知識

- JavaScript (ES6+) の基本文法
- Promise / async-await の理解
- npm / yarn の基本的な使い方
- 基本的な HTML/CSS の知識

### 推奨学習環境

```bash
# Node.js のバージョン
Node.js: v18.x 以上

# パッケージマネージャー
npm: v8.x 以上 または yarn: v1.22.x 以上

# エディタ
Visual Studio Code (推奨)
```

### クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/yourusername/rxdb-curriculum.git
cd rxdb-curriculum

# 基礎ハンズオンのセットアップ例
cd curriculum/hands-on/basic/01-getting-started
npm install
npm run dev
```

## リソース

### 公式ドキュメント

- [RxDB 公式サイト](https://rxdb.info/)
- [GitHub リポジトリ](https://github.com/pubkey/rxdb)
- [API リファレンス](https://rxdb.info/rx-database.html)

### コミュニティ

- [Discord サーバー](https://discord.gg/rxdb)
- [GitHub Discussions](https://github.com/pubkey/rxdb/discussions)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/rxdb)

### 関連技術

- [RxJS](https://rxjs.dev/) - リアクティブプログラミングライブラリ
- [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) - ブラウザストレージ API
- [JSON Schema](https://json-schema.org/) - データバリデーション

## プロジェクト構成

```
rxdb-curriculum/
├── README.md                      # このファイル
├── curriculum/
│   ├── chapters/                  # 理論編
│   │   ├── 01-overview-and-history.md
│   │   ├── 02-technical-principles.md
│   │   └── 03-features-overview.md
│   └── hands-on/                  # 実践編
│       ├── basic/                 # 基礎レベル
│       ├── intermediate/          # 中級レベル
│       └── advanced/              # 実務レベル
└── LICENSE
```

## 貢献

このカリキュラムへの貢献を歓迎します。Issue や Pull Request をお気軽にお送りください。

## ライセンス

MIT License - 詳細は [LICENSE](LICENSE) を参照してください。

## 作者

このカリキュラムは、RxDB の学習を効率化し、実務での活用を促進することを目的として作成されました。

---

**学習を始める**: [第1章: RxDB の概要と歴史](curriculum/chapters/01-overview-and-history.md) から始めましょう。
