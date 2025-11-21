# 第3章: 機能一覧と詳細

## 学習目標

この章では、RxDB の全機能を網羅的に理解します。

- すべてのコア機能の使い方を学ぶ
- プラグインエコシステムを理解する
- 各機能のユースケースを把握する
- 実務での活用方法を学ぶ

---

## 3.1 機能マップ

### 全機能一覧

```
RxDB
├── コア機能
│   ├── CRUD 操作
│   ├── クエリシステム
│   ├── リアクティブデータ監視
│   ├── スキーマバリデーション
│   └── インデックス管理
├── データ管理
│   ├── マイグレーション
│   ├── アタッチメント
│   ├── ORM機能
│   └── データクリーンアップ
├── 同期・レプリケーション
│   ├── HTTP レプリケーション
│   ├── GraphQL レプリケーション
│   ├── WebSocket レプリケーション
│   ├── WebRTC P2P レプリケーション
│   └── CouchDB 同期
├── セキュリティ
│   ├── フィールド暗号化
│   ├── データベース暗号化
│   └── 認証統合
├── パフォーマンス
│   ├── キー圧縮
│   ├── クエリ最適化
│   ├── イベントリデュース
│   └── メモリ管理
└── 開発支援
    ├── Dev Mode
    ├── バリデーション
    ├── デバッグツール
    └── TypeScript サポート
```

---

## 3.2 コア機能詳細

### 3.2.1 CRUD 操作

#### Insert（挿入）

```typescript
// 単一ドキュメント挿入
const doc = await myCollection.insert({
  id: 'user1',
  name: 'Alice',
  age: 30
});

// 一括挿入
const result = await myCollection.bulkInsert([
  { id: 'user1', name: 'Alice', age: 30 },
  { id: 'user2', name: 'Bob', age: 25 },
  { id: 'user3', name: 'Charlie', age: 35 }
]);

console.log('成功:', result.success);
console.log('エラー:', result.error);
```

**特徴:**
- プライマリキーの重複チェック
- スキーマバリデーション
- 自動インデックス更新

#### Upsert（挿入または更新）

```typescript
// 存在すれば更新、なければ挿入
await myCollection.upsert({
  id: 'user1',
  name: 'Alice Updated',
  age: 31
});

// 一括 upsert
await myCollection.bulkUpsert([
  { id: 'user1', name: 'Alice' },
  { id: 'user4', name: 'David' }
]);
```

#### Update（更新）

```typescript
// ドキュメント経由で更新
const doc = await myCollection.findOne('user1').exec();
await doc.update({
  $set: { age: 32 },
  $inc: { loginCount: 1 }
});

// incrementalUpdate（部分更新）
await doc.incrementalUpdate({ age: 33 });

// atomicUpdate（アトミック更新）
await doc.atomicUpdate(oldData => {
  oldData.age += 1;
  return oldData;
});
```

**Update オペレーター:**
- `$set`: 値を設定
- `$inc`: 数値を増減
- `$push`: 配列に追加
- `$pull`: 配列から削除
- `$unset`: フィールドを削除

#### Remove（削除）

```typescript
// ドキュメント削除
const doc = await myCollection.findOne('user1').exec();
await doc.remove();

// クエリベース削除
const query = myCollection.find({
  selector: { age: { $lt: 18 } }
});
await query.remove();

// 論理削除（_deleted フラグ）
// 実際には削除せず、マークのみ
```

### 3.2.2 クエリシステム

#### 基本クエリ

```typescript
// 全件取得
const allDocs = await myCollection.find().exec();

// 条件付き取得
const adults = await myCollection.find({
  selector: {
    age: { $gte: 18 }
  }
}).exec();

// ソート
const sorted = await myCollection.find({
  sort: [{ age: 'desc' }]
}).exec();

// リミットとスキップ
const paginated = await myCollection.find({
  selector: { status: 'active' },
  limit: 10,
  skip: 20
}).exec();
```

#### チェーン可能な API

```typescript
const query = myCollection.find()
  .where('age').gt(18)
  .where('status').eq('active')
  .sort('name')
  .limit(10);

const results = await query.exec();
```

#### 複雑なクエリ

```typescript
// AND 条件
const query1 = myCollection.find({
  selector: {
    $and: [
      { age: { $gte: 18 } },
      { age: { $lte: 65 } },
      { status: 'active' }
    ]
  }
});

// OR 条件
const query2 = myCollection.find({
  selector: {
    $or: [
      { role: 'admin' },
      { role: 'moderator' }
    ]
  }
});

// 配列クエリ
const query3 = myCollection.find({
  selector: {
    tags: {
      $all: ['javascript', 'database']
    }
  }
});

// 正規表現
const query4 = myCollection.find({
  selector: {
    email: {
      $regex: '.*@gmail\\.com$'
    }
  }
});
```

#### リアクティブクエリ

```typescript
// クエリ結果を監視
myCollection.find()
  .$.subscribe(results => {
    console.log('現在の結果:', results);
  });

// 単一ドキュメントの監視
myCollection.findOne('user1')
  .$.subscribe(doc => {
    console.log('ドキュメント更新:', doc);
  });

// 特定フィールドの監視
doc.get$('age').subscribe(age => {
  console.log('年齢が変更されました:', age);
});
```

### 3.2.3 スキーマバリデーション

#### 基本的なバリデーション

```typescript
const schema = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: {
      type: 'string',
      maxLength: 100
    },
    email: {
      type: 'string',
      format: 'email' // メール形式チェック
    },
    age: {
      type: 'number',
      minimum: 0,
      maximum: 150,
      multipleOf: 1 // 整数のみ
    },
    website: {
      type: 'string',
      format: 'uri' // URL 形式チェック
    }
  },
  required: ['id', 'email']
};
```

#### カスタムバリデーション

```typescript
const schema = {
  // ...
  properties: {
    password: {
      type: 'string',
      minLength: 8
    }
  },
  // カスタムバリデーター
  validate: (doc: any) => {
    // パスワードの強度チェック
    if (!/[A-Z]/.test(doc.password)) {
      throw new Error('パスワードには大文字を含める必要があります');
    }
    if (!/[0-9]/.test(doc.password)) {
      throw new Error('パスワードには数字を含める必要があります');
    }
  }
};
```

#### 複雑なスキーマ

```typescript
const schema = {
  version: 0,
  primaryKey: 'id',
  type: 'object',
  properties: {
    id: { type: 'string' },
    // ネストされたオブジェクト
    address: {
      type: 'object',
      properties: {
        street: { type: 'string' },
        city: { type: 'string' },
        zipCode: {
          type: 'string',
          pattern: '^[0-9]{5}$'
        }
      },
      required: ['city']
    },
    // 配列
    tags: {
      type: 'array',
      items: {
        type: 'string',
        maxLength: 20
      },
      maxItems: 10,
      uniqueItems: true
    },
    // Enum
    status: {
      type: 'string',
      enum: ['draft', 'published', 'archived']
    }
  }
};
```

### 3.2.4 インデックス

#### インデックスの定義

```typescript
const schema = {
  // ...
  indexes: [
    'email',              // 単一フィールド
    ['lastName', 'firstName'], // 複合インデックス
    ['createdAt']         // タイムスタンプ
  ]
};
```

#### インデックスの効果

```typescript
// インデックスあり（高速）
const query1 = myCollection.find({
  selector: { email: 'alice@example.com' }
});
// → O(log n) の検索速度

// インデックスなし（低速）
const query2 = myCollection.find({
  selector: { bio: { $regex: /developer/ } }
});
// → O(n) の検索速度（全件スキャン）
```

#### 複合インデックスの活用

```typescript
// 複合インデックス: ['status', 'createdAt']
const schema = {
  indexes: [['status', 'createdAt']]
};

// このクエリは高速
const query1 = myCollection.find({
  selector: {
    status: 'active',
    createdAt: { $gt: Date.now() - 86400000 }
  },
  sort: [{ createdAt: 'desc' }]
});

// 部分的にインデックスが使用される
const query2 = myCollection.find({
  selector: { status: 'active' }
});

// インデックスが使用されない
const query3 = myCollection.find({
  selector: { createdAt: { $gt: Date.now() } }
});
// status が指定されていないため
```

---

## 3.3 データ管理機能

### 3.3.1 マイグレーション

#### スキーマバージョン管理

```typescript
// バージョン 0
const schemaV0 = {
  version: 0,
  properties: {
    id: { type: 'string' },
    firstName: { type: 'string' },
    lastName: { type: 'string' }
  }
};

// バージョン 1（フィールド統合）
const schemaV1 = {
  version: 1,
  properties: {
    id: { type: 'string' },
    fullName: { type: 'string' }
  }
};

// マイグレーション戦略
const migrationStrategies = {
  1: (oldDoc: any) => {
    oldDoc.fullName = `${oldDoc.firstName} ${oldDoc.lastName}`;
    delete oldDoc.firstName;
    delete oldDoc.lastName;
    return oldDoc;
  }
};
```

#### 複雑なマイグレーション

```typescript
const migrationStrategies = {
  // v1: フィールド追加
  1: (oldDoc: any) => {
    return {
      ...oldDoc,
      createdAt: Date.now()
    };
  },

  // v2: データ型変更
  2: (oldDoc: any) => {
    return {
      ...oldDoc,
      tags: oldDoc.tags.split(',') // CSV → 配列
    };
  },

  // v3: 非同期マイグレーション
  3: async (oldDoc: any) => {
    // 外部 API 呼び出し
    const geoData = await fetchGeoData(oldDoc.address);
    return {
      ...oldDoc,
      coordinates: geoData
    };
  }
};
```

### 3.3.2 アタッチメント（ファイル添付）

#### 基本的な使い方

```typescript
// アタッチメントを有効化
const schema = {
  version: 0,
  attachments: {
    encrypted: false // 暗号化する場合は true
  },
  // ...
};

// ファイルを添付
const doc = await myCollection.findOne('doc1').exec();
await doc.putAttachment({
  id: 'avatar.jpg',
  data: blobOrBuffer,
  type: 'image/jpeg'
});

// アタッチメント取得
const attachment = doc.getAttachment('avatar.jpg');
const data = await attachment.getData();
const dataAsString = await attachment.getStringData();

// アタッチメント削除
await doc.removeAttachment('avatar.jpg');
```

#### 複数アタッチメント

```typescript
// 全アタッチメント取得
const allAttachments = doc.allAttachments();

for (const attachment of allAttachments) {
  console.log('ID:', attachment.id);
  console.log('Type:', attachment.type);
  console.log('Length:', attachment.length);
}
```

### 3.3.3 ORM 機能

#### メソッドの追加

```typescript
const userSchema = {
  version: 0,
  properties: {
    id: { type: 'string' },
    firstName: { type: 'string' },
    lastName: { type: 'string' }
  }
};

// ドキュメントメソッド
const userDocMethods = {
  getFullName(this: RxDocument) {
    return `${this.firstName} ${this.lastName}`;
  },

  async updateName(this: RxDocument, firstName: string, lastName: string) {
    return this.update({
      $set: { firstName, lastName }
    });
  }
};

// コレクションメソッド
const userCollectionMethods = {
  async findByName(this: RxCollection, name: string) {
    return this.find({
      selector: {
        $or: [
          { firstName: name },
          { lastName: name }
        ]
      }
    }).exec();
  }
};

// 適用
await db.addCollections({
  users: {
    schema: userSchema,
    methods: userDocMethods,
    statics: userCollectionMethods
  }
});

// 使用
const user = await db.users.findOne().exec();
console.log(user.getFullName()); // メソッド呼び出し
```

#### Getters と Setters

```typescript
const schema = {
  version: 0,
  properties: {
    firstName: { type: 'string' },
    lastName: { type: 'string' }
  }
};

const methods = {
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },

  set fullName(value: string) {
    const parts = value.split(' ');
    this.firstName = parts[0];
    this.lastName = parts[1];
  }
};

// 使用
user.fullName = 'Alice Smith'; // setter
console.log(user.fullName);     // getter
```

### 3.3.4 データクリーンアップ

```typescript
// 削除されたドキュメントをクリーンアップ
await myCollection.cleanup(0);

// 一定時間経過後の削除ドキュメントをクリーンアップ
const minimumDeletedTime = Date.now() - (1000 * 60 * 60 * 24 * 30); // 30日前
await myCollection.cleanup(minimumDeletedTime);

// 定期的なクリーンアップ
setInterval(async () => {
  await myCollection.cleanup(Date.now() - (1000 * 60 * 60 * 24 * 7));
}, 1000 * 60 * 60); // 1時間ごと
```

---

## 3.4 レプリケーション機能

### 3.4.1 HTTP レプリケーション

```typescript
import { replicateRxCollection } from 'rxdb/plugins/replication';

const replicationState = await replicateRxCollection({
  collection: myCollection,
  replicationIdentifier: 'my-rest-replication',
  live: true,
  retryTime: 5000,
  autoStart: true,

  pull: {
    async handler(lastCheckpoint, batchSize) {
      const response = await fetch(
        `https://api.example.com/users?since=${lastCheckpoint}&limit=${batchSize}`
      );
      const data = await response.json();

      return {
        documents: data.users,
        checkpoint: data.checkpoint
      };
    },
    batchSize: 100,
    modifier: (doc) => doc // ドキュメント変換
  },

  push: {
    async handler(docs) {
      const response = await fetch('https://api.example.com/users/bulk', {
        method: 'POST',
        body: JSON.stringify(docs),
        headers: { 'Content-Type': 'application/json' }
      });

      return response.json();
    },
    batchSize: 100,
    modifier: (doc) => doc
  }
});

// レプリケーション状態の監視
replicationState.active$.subscribe(active => {
  console.log('レプリケーション中:', active);
});

replicationState.error$.subscribe(error => {
  console.error('レプリケーションエラー:', error);
});
```

### 3.4.2 GraphQL レプリケーション

```typescript
import { RxDBReplicationGraphQLPlugin } from 'rxdb/plugins/replication-graphql';

const replicationState = myCollection.syncGraphQL({
  url: 'https://api.example.com/graphql',
  headers: {
    'Authorization': 'Bearer token123'
  },

  pull: {
    queryBuilder: (checkpoint, limit) => {
      const query = `
        query PullUsers($checkpoint: String, $limit: Int!) {
          users(updatedAfter: $checkpoint, limit: $limit) {
            id
            name
            email
            updatedAt
          }
        }
      `;
      return {
        query,
        variables: {
          checkpoint: checkpoint ? checkpoint.updatedAt : null,
          limit
        }
      };
    },

    modifier: (doc) => {
      // サーバー形式からRxDB形式に変換
      return {
        id: doc.id,
        name: doc.name,
        email: doc.email,
        _meta: {
          updatedAt: doc.updatedAt
        }
      };
    }
  },

  push: {
    queryBuilder: (docs) => {
      const query = `
        mutation PushUsers($users: [UserInput!]!) {
          updateUsers(users: $users) {
            id
            updatedAt
          }
        }
      `;
      return {
        query,
        variables: {
          users: docs
        }
      };
    }
  },

  live: true,
  liveInterval: 10000, // 10秒ごと
  retryTime: 5000
});
```

### 3.4.3 WebSocket レプリケーション

```typescript
import { RxDBReplicationWebsocketPlugin } from 'rxdb/plugins/replication-websocket';

const replicationState = myCollection.syncWebSocket({
  url: 'wss://api.example.com/sync',

  pull: {
    async handler(lastCheckpoint) {
      // WebSocket メッセージで pull リクエスト
      ws.send(JSON.stringify({
        type: 'pull',
        checkpoint: lastCheckpoint
      }));

      // レスポンスを待機
      const response = await waitForMessage();
      return response.documents;
    }
  },

  push: {
    async handler(docs) {
      ws.send(JSON.stringify({
        type: 'push',
        documents: docs
      }));
    }
  }
});
```

### 3.4.4 WebRTC P2P レプリケーション

```typescript
import { RxDBReplicationWebRTCPlugin } from 'rxdb/plugins/replication-webrtc';

const replicationState = await myCollection.syncWebRTC({
  topic: 'my-app-sync',

  connectionHandlerCreator: () => {
    // WebRTC 接続の作成
    const pool = new WebRTCConnectionPool();
    return pool.connectionHandler;
  },

  pull: {},
  push: {}
});

// P2P で複数デバイス間で直接同期
```

### 3.4.5 CouchDB 同期

```typescript
import { RxDBReplicationCouchDBPlugin } from 'rxdb/plugins/replication-couchdb';

const replicationState = myCollection.syncCouchDB({
  remote: 'http://localhost:5984/mydb',
  options: {
    live: true,
    retry: true
  },

  // 認証
  auth: {
    username: 'admin',
    password: 'password'
  }
});
```

---

## 3.5 セキュリティ機能

### 3.5.1 フィールド暗号化

```typescript
import { RxDBEncryptionPlugin } from 'rxdb/plugins/encryption';

const schema = {
  version: 0,
  properties: {
    id: { type: 'string' },
    name: { type: 'string' },
    email: { type: 'string' },

    // 暗号化フィールド
    creditCard: {
      type: 'string',
      encrypted: true
    },
    ssn: {
      type: 'string',
      encrypted: true
    }
  }
};

// データベース作成時に暗号化キーを指定
const db = await createRxDatabase({
  name: 'mydb',
  storage: getRxStorageDexie(),
  password: 'mySecretPassword123' // 暗号化キー
});

await db.addCollections({
  users: { schema }
});

// 使用時は通常通り（自動的に暗号化・復号化）
await db.users.insert({
  id: '1',
  name: 'Alice',
  email: 'alice@example.com',
  creditCard: '1234-5678-9012-3456' // 自動的に暗号化される
});
```

### 3.5.2 データベース全体の暗号化

```typescript
import { wrappedKeyEncryptionStorage } from 'rxdb/plugins/encryption';

const db = await createRxDatabase({
  name: 'mydb',
  storage: wrappedKeyEncryptionStorage({
    storage: getRxStorageDexie()
  }),
  password: 'myVerySecurePassword123'
});

// すべてのデータが暗号化される
```

---

## 3.6 パフォーマンス最適化機能

### 3.6.1 キー圧縮

```typescript
import { wrappedKeyCompressionStorage } from 'rxdb/plugins/key-compression';

const db = await createRxDatabase({
  name: 'mydb',
  storage: wrappedKeyCompressionStorage({
    storage: getRxStorageDexie()
  })
});

// ストレージ内では長いキー名が圧縮される
// { veryLongPropertyName: 'value' } → { _a: 'value' }
```

**効果:**
- ストレージサイズ削減: 約 20-40%
- ネットワーク転送量削減
- パフォーマンス向上

### 3.6.2 クエリ最適化

```typescript
// explain() でクエリプランを確認
const query = myCollection.find({
  selector: { age: { $gt: 18 } }
});

const explanation = query.explain();
console.log('使用されるインデックス:', explanation.index);
console.log('推定コスト:', explanation.cost);
```

### 3.6.3 メモリ管理

```typescript
// 古いドキュメントをメモリから削除
myCollection.cleanup();

// 特定のドキュメントをキャッシュから削除
doc.destroy();
```

---

## 3.7 開発支援機能

### 3.7.1 Dev Mode

```typescript
import { addRxPlugin } from 'rxdb';
import { RxDBDevModePlugin } from 'rxdb/plugins/dev-mode';

// 開発環境でのみ有効化
if (process.env.NODE_ENV === 'development') {
  addRxPlugin(RxDBDevModePlugin);
}

// Dev Mode が提供する機能:
// - スキーマの詳細なバリデーション
// - パフォーマンス警告
// - 一般的なミスの検出
// - デバッグ情報の出力
```

### 3.7.2 バリデーション

```typescript
// 手動バリデーション
import { validate } from 'rxdb';

const doc = {
  id: '1',
  name: 'Alice',
  age: 30
};

const validationErrors = validate(schema, doc);
if (validationErrors.length > 0) {
  console.error('バリデーションエラー:', validationErrors);
}
```

### 3.7.3 デバッグ

```typescript
// すべてのイベントをログ出力
db.$.subscribe(event => {
  console.log('DB Event:', event);
});

myCollection.$.subscribe(event => {
  console.log('Collection Event:', event);
});

// クエリのデバッグ
const query = myCollection.find();
query.$.subscribe(
  results => console.log('Results:', results),
  error => console.error('Error:', error)
);
```

---

## 3.8 高度な機能

### 3.8.1 Population（リレーション）

```typescript
// スキーマでリレーション定義
const messageSchema = {
  version: 0,
  properties: {
    id: { type: 'string' },
    text: { type: 'string' },
    userId: {
      type: 'string',
      ref: 'users' // users コレクションへの参照
    }
  }
};

// ドキュメント取得時にリレーションを解決
const message = await messagesCollection.findOne().exec();
const populatedMessage = await message.populate('userId');

console.log(populatedMessage.userId.name); // User オブジェクト
```

### 3.8.2 Middleware（ミドルウェア）

```typescript
// 挿入前の処理
myCollection.preInsert((docData) => {
  docData.createdAt = Date.now();
  return docData;
}, false);

// 保存前の処理
myCollection.preSave((docData) => {
  docData.updatedAt = Date.now();
  return docData;
}, false);

// 削除前の処理
myCollection.preRemove((docData) => {
  console.log('Removing:', docData.id);
  return docData;
}, false);
```

### 3.8.3 Local Documents

```typescript
// メタデータ用のローカルドキュメント
// レプリケーションされない
await db.insertLocal('settings', {
  theme: 'dark',
  language: 'ja'
});

const settings = await db.getLocal('settings');
console.log(settings.get('theme'));

// 更新
await settings.atomicUpdate(data => {
  data.theme = 'light';
  return data;
});
```

---

## 3.9 まとめ

### 機能の優先度

#### 必須機能（すべてのプロジェクトで使用）
- ✅ CRUD 操作
- ✅ クエリシステム
- ✅ スキーマバリデーション
- ✅ リアクティブデータ監視

#### 推奨機能（多くのプロジェクトで有用）
- ⭐ マイグレーション
- ⭐ インデックス
- ⭐ レプリケーション
- ⭐ Dev Mode

#### オプション機能（必要に応じて）
- 📦 暗号化
- 📦 アタッチメント
- 📦 ORM 機能
- 📦 キー圧縮

### 次のステップ

- ✅ RxDB の全機能を理解した
- ✅ 各機能のユースケースを把握した
- ✅ 実装方法を学んだ

**次**: [ハンズオン教材](../hands-on/basic/01-getting-started.md) で実際にコードを書いて学びます。

---

[📚 目次に戻る](../../README.md) | [⬅️ 前の章](02-technical-principles.md) | [次へ: ハンズオン ➡️](../hands-on/basic/01-getting-started.md)
