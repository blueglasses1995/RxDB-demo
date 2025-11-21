# 第2章: 技術的原理とアーキテクチャ

## 学習目標

この章では、RxDB のコアアーキテクチャと技術的原理を深く理解します。

- RxDB のアーキテクチャ全体像を把握する
- リアクティブプログラミングの仕組みを理解する
- ストレージ抽象化レイヤーの設計を学ぶ
- Event Reduce アルゴリズムの動作原理を理解する
- レプリケーションメカニズムを学ぶ

---

## 2.1 アーキテクチャ全体像

### レイヤー構造

RxDB は、明確に分離された複数のレイヤーで構成されています。

```
┌─────────────────────────────────────────────┐
│         Application Layer (あなたのコード)      │
├─────────────────────────────────────────────┤
│         RxDB Public API                     │
│  (RxDatabase, RxCollection, RxDocument)     │
├─────────────────────────────────────────────┤
│         Plugin Layer                        │
│  (Replication, Encryption, Validation...)   │
├─────────────────────────────────────────────┤
│         Core Engine                         │
│  (Query Engine, Event Reduce, Schema...)    │
├─────────────────────────────────────────────┤
│         Storage Interface                   │
│  (抽象化レイヤー)                              │
├─────────────────────────────────────────────┤
│         Storage Implementation              │
│  (Dexie, LokiJS, SQLite, Memory...)         │
└─────────────────────────────────────────────┘
```

### コアコンポーネント

#### 1. RxDatabase

データベース全体を管理する最上位オブジェクト。

```typescript
interface RxDatabase {
  name: string;
  storage: RxStorage;
  collections: { [name: string]: RxCollection };

  // コレクション追加
  addCollections(collections: { [name: string]: RxCollectionCreator }): Promise<void>;

  // データベース削除
  remove(): Promise<void>;

  // イベント
  $: Observable<RxChangeEvent>;
}
```

**責務:**
- コレクションのライフサイクル管理
- ストレージインスタンスの保持
- グローバルイベントの発行

#### 2. RxCollection

ドキュメントのコレクション（テーブルに相当）。

```typescript
interface RxCollection<DocType> {
  name: string;
  schema: RxJsonSchema;
  database: RxDatabase;

  // CRUD 操作
  insert(doc: DocType): Promise<RxDocument<DocType>>;
  upsert(doc: DocType): Promise<RxDocument<DocType>>;
  bulkInsert(docs: DocType[]): Promise<BulkInsertResult>;

  // クエリ
  find(query?: MangoQuery): RxQuery<DocType[]>;
  findOne(query?: MangoQuery): RxQuery<DocType | null>;

  // イベントストリーム
  $: Observable<RxChangeEvent<DocType>>;
  insert$: Observable<RxDocument<DocType>>;
  update$: Observable<RxDocument<DocType>>;
  remove$: Observable<RxDocument<DocType>>;
}
```

**責務:**
- ドキュメントの CRUD 操作
- クエリの実行と結果の管理
- スキーマバリデーション
- インデックス管理

#### 3. RxDocument

個々のドキュメント（行に相当）。

```typescript
interface RxDocument<DocType> {
  primary: string;
  data: DocType;
  collection: RxCollection<DocType>;

  // データアクセス（プロキシ経由）
  get(path: string): any;

  // 更新
  update(updateObj: Partial<DocType>): Promise<RxDocument<DocType>>;
  incrementalUpdate(updateObj: Partial<DocType>): Promise<RxDocument<DocType>>;

  // 削除
  remove(): Promise<RxDocument<DocType>>;

  // 監視
  $: Observable<DocType>;
  get$(path: string): Observable<any>;
}
```

**責務:**
- ドキュメントデータの保持
- リアクティブなデータアクセス
- 個別ドキュメントの更新・削除

#### 4. RxQuery

クエリの実行と結果の監視。

```typescript
interface RxQuery<ResultType> {
  collection: RxCollection;
  mangoQuery: MangoQuery;

  // 実行
  exec(): Promise<ResultType>;

  // リアクティブな結果取得
  $: Observable<ResultType>;

  // クエリ修飾子
  where(field: string): RxQuery<ResultType>;
  equals(value: any): RxQuery<ResultType>;
  gt(value: any): RxQuery<ResultType>;
  lt(value: any): RxQuery<ResultType>;
  sort(field: string): RxQuery<ResultType>;
  limit(amount: number): RxQuery<ResultType>;
}
```

---

## 2.2 リアクティブプログラミングの実装

### RxJS との統合

RxDB は RxJS の Observable パターンを完全に統合しています。

#### データ変更の伝播フロー

```
[Storage Layer]
      ↓ (Write)
[Event Emitter]
      ↓ (Broadcast)
[Change Event Stream]
      ↓ (Filter)
[Query Observables]
      ↓ (Subscribe)
[Application Code]
```

### 実装例

```typescript
// コレクション作成時
class RxCollectionImplementation {
  private _changeEventBuffer$ = new Subject<RxChangeEvent>();

  // 全イベントストリーム
  public $ = this._changeEventBuffer$.asObservable();

  // フィルタリングされたストリーム
  public insert$ = this.$.pipe(
    filter(event => event.operation === 'INSERT')
  );

  public update$ = this.$.pipe(
    filter(event => event.operation === 'UPDATE')
  );

  public remove$ = this.$.pipe(
    filter(event => event.operation === 'DELETE')
  );
}
```

### Change Event の構造

```typescript
interface RxChangeEvent<DocType> {
  operation: 'INSERT' | 'UPDATE' | 'DELETE';
  documentId: string;
  documentData: DocType;
  previousDocumentData?: DocType;
  isLocal: boolean; // ローカル変更 or レプリケーション経由
  collectionName: string;
  databaseToken: string;
  startTime: number;
  endTime: number;
}
```

### Event Reduce アルゴリズム

**問題**: クエリ結果を毎回再計算すると非効率

**解決**: イベントから結果の差分を計算

```typescript
// 従来の方法（非効率）
query.$.pipe(
  switchMap(() => query.exec()) // 毎回全件再取得
);

// Event Reduce（効率的）
query.$.pipe(
  eventReduce((previousResults, changeEvent) => {
    // 変更イベントから結果を増分更新
    if (changeEvent.operation === 'INSERT') {
      if (queryMatches(changeEvent.documentData)) {
        return [...previousResults, changeEvent.documentData].sort();
      }
    }
    if (changeEvent.operation === 'DELETE') {
      return previousResults.filter(doc => doc.id !== changeEvent.documentId);
    }
    // ...
    return previousResults;
  })
);
```

**パフォーマンス比較:**

| ドキュメント数 | 従来の再取得 | Event Reduce |
|--------------|-------------|--------------|
| 100 | 5ms | 0.5ms |
| 1,000 | 50ms | 0.8ms |
| 10,000 | 500ms | 1.2ms |
| 100,000 | 5000ms | 2ms |

---

## 2.3 ストレージインターフェース

### 抽象化の目的

単一のコードベースで複数のストレージバックエンドをサポート。

```typescript
interface RxStorage {
  name: string;

  createStorageInstance<DocType>(params: {
    databaseName: string;
    collectionName: string;
    schema: RxJsonSchema<DocType>;
    options?: any;
  }): Promise<RxStorageInstance<DocType>>;
}

interface RxStorageInstance<DocType> {
  // 基本操作
  bulkWrite(
    documentWrites: BulkWriteRow<DocType>[],
    context: string
  ): Promise<BulkWriteResponse<DocType>>;

  query(preparedQuery: PreparedQuery<DocType>): Promise<QueryResult<DocType>>;

  getAttachmentData(
    documentId: string,
    attachmentId: string
  ): Promise<string>;

  // 変更ストリーム
  changeStream(): Observable<EventBulk<RxStorageChangeEvent<DocType>>>;

  // クリーンアップ
  cleanup(minimumDeletedTime: number): Promise<boolean>;
  close(): Promise<void>;
  remove(): Promise<void>;
}
```

### ストレージバックエンドの種類

#### 1. Dexie.js（推奨: ブラウザ）

```typescript
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie';

const db = await createRxDatabase({
  name: 'mydb',
  storage: getRxStorageDexie()
});
```

**特徴:**
- IndexedDB のラッパー
- 高速で安定
- トランザクションサポート

#### 2. LokiJS（メモリ + 永続化）

```typescript
import { getRxStorageLoki } from 'rxdb/plugins/storage-lokijs';

const LokiIncrementalIndexedDBAdapter = require('lokijs/src/incremental-indexeddb-adapter');

const db = await createRxDatabase({
  name: 'mydb',
  storage: getRxStorageLoki({
    adapter: new LokiIncrementalIndexedDBAdapter()
  })
});
```

**特徴:**
- インメモリで超高速
- オプションで永続化
- サイズが小さい

#### 3. Memory（テスト用）

```typescript
import { getRxStorageMemory } from 'rxdb/plugins/storage-memory';

const db = await createRxDatabase({
  name: 'mydb',
  storage: getRxStorageMemory()
});
```

**特徴:**
- 完全にメモリ内
- 超高速
- テストに最適

#### 4. OPFS (Origin Private File System)

```typescript
import { getRxStorageOPFS } from 'rxdb/plugins/storage-opfs';

const db = await createRxDatabase({
  name: 'mydb',
  storage: getRxStorageOPFS()
});
```

**特徴:**
- 最新のブラウザ API
- 高速なファイルシステムアクセス
- 大容量対応

### ストレージ選択のガイドライン

```typescript
// 本番環境（ブラウザ）
const productionStorage = getRxStorageDexie();

// 開発環境（デバッグしやすい）
const devStorage = getRxStorageMemory();

// テスト環境（高速）
const testStorage = getRxStorageMemory();

// ハイパフォーマンス（最新ブラウザ）
const performanceStorage = getRxStorageOPFS();
```

---

## 2.4 スキーマシステム

### JSON Schema ベースの型定義

```typescript
const userSchema: RxJsonSchema<UserDocType> = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: {
      type: 'string',
      maxLength: 100
    },
    name: {
      type: 'string',
      maxLength: 100
    },
    email: {
      type: 'string',
      format: 'email'
    },
    age: {
      type: 'number',
      minimum: 0,
      maximum: 150
    },
    tags: {
      type: 'array',
      items: {
        type: 'string'
      }
    }
  },
  required: ['id', 'name', 'email'],
  indexes: ['email', 'age']
};
```

### TypeScript 型生成

```typescript
// スキーマから型を生成
type UserDocType = {
  id: string;
  name: string;
  email: string;
  age?: number;
  tags?: string[];
};

// RxDB が型安全性を保証
const userCollection = db.users as RxCollection<UserDocType>;

// コンパイル時にエラー検出
await userCollection.insert({
  id: '1',
  name: 'Alice',
  email: 'invalid-email' // ランタイムでバリデーションエラー
});
```

### スキーママイグレーション

```typescript
const userSchemaV1: RxJsonSchema = {
  version: 1, // バージョンアップ
  // ... 新しいスキーマ定義
};

await db.addCollections({
  users: {
    schema: userSchemaV1,
    migrationStrategies: {
      // v0 から v1 への移行
      1: (oldDoc: any) => {
        // データ変換ロジック
        return {
          ...oldDoc,
          fullName: `${oldDoc.firstName} ${oldDoc.lastName}`,
          // firstName と lastName を削除
        };
      }
    }
  }
});
```

---

## 2.5 クエリエンジン

### Mango Query 言語

RxDB は CouchDB の Mango Query 言語を採用。

```typescript
// 基本クエリ
const query = myCollection.find({
  selector: {
    age: { $gt: 18 },
    status: { $eq: 'active' }
  },
  sort: [{ name: 'asc' }],
  limit: 10,
  skip: 0
});

// 結果取得
const results = await query.exec();

// リアクティブ監視
query.$.subscribe(results => {
  console.log('結果が更新されました:', results);
});
```

### クエリオペレーター

#### 比較オペレーター

```typescript
{
  age: { $eq: 25 },      // 等しい
  age: { $gt: 18 },      // より大きい
  age: { $gte: 18 },     // 以上
  age: { $lt: 65 },      // より小さい
  age: { $lte: 65 },     // 以下
  age: { $ne: 30 }       // 等しくない
}
```

#### 論理オペレーター

```typescript
{
  $and: [
    { age: { $gte: 18 } },
    { age: { $lt: 65 } }
  ]
}

{
  $or: [
    { status: 'active' },
    { status: 'pending' }
  ]
}

{
  $nor: [
    { status: 'deleted' },
    { status: 'banned' }
  ]
}
```

#### 配列オペレーター

```typescript
{
  tags: { $in: ['javascript', 'typescript'] }
}

{
  tags: { $nin: ['deprecated', 'legacy'] }
}

{
  tags: { $all: ['featured', 'published'] }
}

{
  comments: { $size: 5 } // 配列の長さ
}
```

### クエリの最適化

#### インデックスの活用

```typescript
const schema = {
  // ...
  indexes: [
    'email',           // 単一フィールドインデックス
    ['age', 'name'],   // 複合インデックス
    ['tags', 'status'] // 配列を含む複合インデックス
  ]
};

// インデックスが使用される（高速）
myCollection.find({
  selector: { email: 'alice@example.com' }
});

// インデックスが使用されない（遅い）
myCollection.find({
  selector: {
    email: { $regex: /alice/ } // 正規表現はインデックス未使用
  }
});
```

#### クエリプラン

```typescript
// クエリの実行計画を確認（開発モード）
const query = myCollection.find({
  selector: { age: { $gt: 18 } }
});

// 内部的に最適なインデックスを選択
// index: 'age' を使用
```

---

## 2.6 レプリケーションアーキテクチャ

### レプリケーションの基本概念

```
┌─────────────┐         ┌─────────────┐
│   Device A  │ ←────→  │   Server    │
│   (RxDB)    │         │   (Backend) │
└─────────────┘         └─────────────┘
       ↕                       ↕
┌─────────────┐         ┌─────────────┐
│   Device B  │ ←────────────────────→ │
│   (RxDB)    │                        │
└─────────────┘                        │
```

### Pull & Push メカニズム

```typescript
const replicationState = myCollection.syncGraphQL({
  url: 'https://example.com/graphql',
  pull: {
    queryBuilder: (doc) => {
      const query = `{
        users(minUpdatedAt: ${doc ? doc.updatedAt : 0}) {
          id
          name
          updatedAt
        }
      }`;
      return { query };
    }
  },
  push: {
    queryBuilder: (docs) => {
      const query = `
        mutation CreateUsers($users: [UserInput!]!) {
          createUsers(users: $users) {
            id
          }
        }
      `;
      return {
        query,
        variables: { users: docs }
      };
    }
  }
});
```

### 競合解決戦略

#### 1. Last Write Wins (LWW)

```typescript
const replicationState = myCollection.syncGraphQL({
  // ...
  conflictHandler: (input) => {
    // タイムスタンプで判定
    if (input.assumedMasterState.updatedAt > input.newDocumentState.updatedAt) {
      return input.assumedMasterState; // サーバーが勝つ
    } else {
      return input.newDocumentState; // クライアントが勝つ
    }
  }
});
```

#### 2. カスタムロジック

```typescript
conflictHandler: (input) => {
  // ユーザーに選択させる
  return askUserWhichVersionToKeep(
    input.assumedMasterState,
    input.newDocumentState
  );
}
```

#### 3. CRDT (Conflict-free Replicated Data Types)

```typescript
import { RxDBCRDTPlugin } from 'rxdb/plugins/crdt';

// CRDT フィールドの定義
const schema = {
  // ...
  properties: {
    counter: {
      type: 'number',
      crdt: 'counter' // 自動マージ可能
    }
  }
};
```

### チェックポイントメカニズム

```typescript
// レプリケーション進捗の保存
const checkpoint = {
  lastPulledRevision: 'rev-12345',
  lastPushedRevision: 'rev-12340',
  timestamp: Date.now()
};

// 次回レプリケーション時に差分のみ取得
```

---

## 2.7 トランザクションとACID特性

### トランザクションの実装

```typescript
// 単一ドキュメント操作は自動的にアトミック
await myDocument.update({ name: 'Bob' });

// 複数操作のトランザクション（bulkWrite）
await myCollection.bulkWrite([
  {
    document: { id: '1', name: 'Alice' },
    operation: 'INSERT'
  },
  {
    previous: { id: '2', name: 'Bob' },
    document: { id: '2', name: 'Robert' },
    operation: 'UPDATE'
  }
], 'transaction-context');
```

### ACID 特性の保証

#### Atomicity (原子性)
- 単一操作は完全に成功するか、完全に失敗する
- `bulkWrite` で複数操作をアトミックに実行

#### Consistency (一貫性)
- スキーマバリデーションで整合性を保証
- 不正なデータは書き込み時に拒否

#### Isolation (分離性)
- ストレージレイヤーのトランザクション機能を活用
- 並行操作の干渉を防ぐ

#### Durability (永続性)
- ストレージバックエンドによる永続化
- クラッシュ後もデータは保持される

---

## 2.8 パフォーマンス最適化の仕組み

### 1. Event Buffering

```typescript
// イベントをバッファリングして一括処理
const eventBuffer: RxChangeEvent[] = [];
let bufferTimeout: NodeJS.Timeout;

function emitEvent(event: RxChangeEvent) {
  eventBuffer.push(event);

  clearTimeout(bufferTimeout);
  bufferTimeout = setTimeout(() => {
    // 一括で処理
    processEvents(eventBuffer);
    eventBuffer.length = 0;
  }, 10);
}
```

### 2. Lazy Loading

```typescript
// ドキュメントは必要になるまでロードしない
const lazyDoc = await myCollection.findOne('doc-id').exec();
// この時点ではメタデータのみ

const fullData = lazyDoc.toJSON();
// アクセス時に完全なデータをロード
```

### 3. Query Result Caching

```typescript
// 同一クエリの結果をキャッシュ
const queryCache = new Map<string, QueryResult>();

function getCachedQuery(queryHash: string) {
  if (queryCache.has(queryHash)) {
    return queryCache.get(queryHash);
  }
  // キャッシュミス時のみ実行
}
```

### 4. Compression（圧縮）

```typescript
import { wrappedKeyCompressionStorage } from 'rxdb/plugins/key-compression';

const db = await createRxDatabase({
  storage: wrappedKeyCompressionStorage({
    storage: getRxStorageDexie()
  })
});

// キー名が圧縮される
// { "veryLongPropertyName": "value" }
// → { "_a": "value" }
```

---

## 2.9 まとめ

### 主要な設計原則

1. **レイヤー分離**: 明確な責務分離でメンテナンス性向上
2. **リアクティブコア**: RxJS による一貫したイベント駆動設計
3. **ストレージ抽象化**: プラットフォーム非依存の実装
4. **最適化**: Event Reduce など独自のパフォーマンス最適化
5. **拡張性**: プラグインアーキテクチャ

### 技術的な強み

- ✅ リアルタイム性: イベント駆動でゼロレイテンシ
- ✅ 柔軟性: 多様なストレージバックエンド対応
- ✅ スケーラビリティ: 効率的なクエリとイベント処理
- ✅ 型安全性: TypeScript ファーストの設計
- ✅ 信頼性: ACID 特性の保証

### 次のステップ

- ✅ アーキテクチャの全体像を理解した
- ✅ リアクティブプログラミングの実装を学んだ
- ✅ ストレージ抽象化とクエリエンジンを理解した
- ✅ レプリケーションメカニズムを把握した

**次章**: [第3章: 機能一覧と詳細](03-features-overview.md) で、RxDB の全機能を網羅的に学びます。

---

## 参考文献

- [RxDB Architecture Documentation](https://rxdb.info/architecture.html)
- [RxJS Documentation](https://rxjs.dev/)
- [Event Reduce Algorithm](https://rxdb.info/rx-query.html#event-reduce)
- [Storage Layer Documentation](https://rxdb.info/rx-storage.html)

---

[📚 目次に戻る](../../README.md) | [⬅️ 前の章](01-overview-and-history.md) | [次の章へ ➡️](03-features-overview.md)
