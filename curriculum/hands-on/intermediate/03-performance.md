# ハンズオン中級 3: パフォーマンス最適化

## 学習目標

- インデックス最適化
- クエリパフォーマンスの改善
- メモリ管理
- バンドルサイズの削減

**所要時間**: 2時間

---

## ステップ 1: インデックス最適化

### 適切なインデックスの設計

```typescript
const schema = {
  version: 0,
  indexes: [
    'email',                    // 単一フィールド
    ['status', 'createdAt'],    // 複合インデックス
    'tags'                      // 配列フィールド
  ]
};

// ✅ 良い例: インデックスを活用
const fastQuery = collection.find({
  selector: {
    status: 'active',
    createdAt: { $gt: Date.now() - 86400000 }
  },
  sort: [{ status: 'asc' }, { createdAt: 'desc' }]
});

// ❌ 悪い例: インデックスが使えない
const slowQuery = collection.find({
  selector: {
    // 複合インデックスの2番目のフィールドのみ指定
    createdAt: { $gt: Date.now() - 86400000 }
  }
});
```

---

## ステップ 2: キー圧縮

```typescript
import { wrappedKeyCompressionStorage } from 'rxdb/plugins/key-compression';

const db = await createRxDatabase({
  name: 'optimizeddb',
  storage: wrappedKeyCompressionStorage({
    storage: getRxStorageDexie()
  })
});

// ストレージサイズが約20-40%削減される
```

---

## ステップ 3: クエリ最適化

### クエリプランの確認

```typescript
const query = collection.find({
  selector: { age: { $gt: 18 } }
});

// クエリの実行計画を確認
const plan = query.explain();
console.log('使用インデックス:', plan.index);
console.log('推定コスト:', plan.cost);
```

### ページネーション

```typescript
// ✅ 効率的なページネーション
async function loadPage(page: number, pageSize: number) {
  return await collection.find({
    sort: [{ createdAt: 'desc' }],
    limit: pageSize,
    skip: page * pageSize
  }).exec();
}

// さらに効率的: カーソルベース
async function loadPageCursor(lastId: string, pageSize: number) {
  return await collection.find({
    selector: {
      id: { $gt: lastId }
    },
    sort: [{ id: 'asc' }],
    limit: pageSize
  }).exec();
}
```

---

## ステップ 4: メモリ管理

### クリーンアップ

```typescript
// 削除済みドキュメントのクリーンアップ
await collection.cleanup(0);

// 古い削除ドキュメントのみクリーンアップ
const oneWeekAgo = Date.now() - (7 * 24 * 60 * 60 * 1000);
await collection.cleanup(oneWeekAgo);

// 定期的なクリーンアップ
setInterval(async () => {
  await collection.cleanup(Date.now() - (7 * 24 * 60 * 60 * 1000));
}, 24 * 60 * 60 * 1000); // 1日ごと
```

---

## ステップ 5: バンドルサイズ削減

### Tree Shaking

```typescript
// ❌ 全体をインポート（大きい）
import RxDB from 'rxdb';

// ✅ 必要なもののみインポート（小さい）
import { createRxDatabase } from 'rxdb';
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie';
```

### プラグインの選択的使用

```typescript
// 必要なプラグインのみ追加
import { RxDBDevModePlugin } from 'rxdb/plugins/dev-mode';
import { RxDBValidatePlugin } from 'rxdb/plugins/validate';

if (process.env.NODE_ENV === 'development') {
  addRxPlugin(RxDBDevModePlugin);
}
```

---

## まとめ

- ✅ インデックス最適化
- ✅ キー圧縮
- ✅ クエリパフォーマンス改善
- ✅ メモリ管理
- ✅ バンドルサイズ削減

---

[📚 目次に戻る](../../../README.md) | [⬅️ 前](02-encryption-security.md) | [次: 実務編 ➡️](../advanced/01-task-manager-app.md)
