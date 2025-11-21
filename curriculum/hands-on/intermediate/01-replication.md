# ハンズオン中級 1: レプリケーション実装

## 学習目標

- HTTP レプリケーションの実装
- GraphQL レプリケーションの構築
- 競合解決戦略の実装
- オフライン・オンライン同期の実現

**所要時間**: 2-3時間

---

## プロジェクト概要

このハンズオンでは、RxDB のレプリケーション機能を使って、クライアントとサーバー間でデータを同期するアプリケーションを構築します。

---

## ステップ 1: バックエンド API の準備

### Express サーバーのセットアップ

```bash
mkdir rxdb-replication-server
cd rxdb-replication-server
npm init -y
npm install express cors body-parser
npm install -D typescript @types/express @types/node ts-node
```

### サーバー実装

```typescript
// server/index.ts
import express from 'express';
import cors from 'cors';
import bodyParser from 'body-parser';

const app = express();
app.use(cors());
app.use(bodyParser.json());

// インメモリデータストア（本番環境では DB を使用）
let documents: any[] = [];
let lastCheckpoint = 0;

// Pull エンドポイント
app.get('/sync/pull', (req, res) => {
  const checkpoint = parseInt(req.query.checkpoint as string) || 0;
  const limit = parseInt(req.query.limit as string) || 100;

  // チェックポイント以降の変更を返す
  const changedDocs = documents.filter(doc => doc.updatedAt > checkpoint);
  const limited = changedDocs.slice(0, limit);

  res.json({
    documents: limited,
    checkpoint: limited.length > 0
      ? limited[limited.length - 1].updatedAt
      : checkpoint
  });
});

// Push エンドポイント
app.post('/sync/push', (req, res) => {
  const newDocs = req.body.documents;

  for (const doc of newDocs) {
    const existingIndex = documents.findIndex(d => d.id === doc.id);

    if (existingIndex >= 0) {
      // 更新
      documents[existingIndex] = doc;
    } else {
      // 新規追加
      documents.push(doc);
    }
  }

  res.json({ success: true });
});

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

---

## ステップ 2: HTTP レプリケーションの実装

### クライアント側

```typescript
// src/replication.ts
import { replicateRxCollection } from 'rxdb/plugins/replication';
import type { RxCollection } from 'rxdb';

export async function setupReplication(collection: RxCollection) {
  const replicationState = await replicateRxCollection({
    collection,
    replicationIdentifier: 'my-http-replication',
    live: true,
    retryTime: 5000,
    autoStart: true,

    pull: {
      async handler(lastCheckpoint, batchSize) {
        const response = await fetch(
          `http://localhost:3000/sync/pull?checkpoint=${lastCheckpoint || 0}&limit=${batchSize}`
        );
        const data = await response.json();

        return {
          documents: data.documents,
          checkpoint: data.checkpoint
        };
      },
      batchSize: 10,
      modifier: (doc) => doc
    },

    push: {
      async handler(docs) {
        const response = await fetch('http://localhost:3000/sync/push', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            documents: docs
          })
        });

        return await response.json();
      },
      batchSize: 10,
      modifier: (doc) => doc
    }
  });

  // レプリケーション状態の監視
  replicationState.active$.subscribe(active => {
    console.log('Replication active:', active);
  });

  replicationState.error$.subscribe(error => {
    console.error('Replication error:', error);
  });

  return replicationState;
}
```

---

## ステップ 3: GraphQL レプリケーション

### GraphQL サーバー

```typescript
// server/graphql.ts
import { ApolloServer, gql } from 'apollo-server-express';

const typeDefs = gql`
  type User {
    id: ID!
    name: String!
    email: String!
    updatedAt: Float!
  }

  type Query {
    users(updatedAfter: Float, limit: Int!): [User!]!
  }

  type Mutation {
    updateUsers(users: [UserInput!]!): [User!]!
  }

  input UserInput {
    id: ID!
    name: String!
    email: String!
    updatedAt: Float!
  }
`;

const resolvers = {
  Query: {
    users: (_, { updatedAfter, limit }) => {
      let filtered = documents;
      if (updatedAfter) {
        filtered = documents.filter(d => d.updatedAt > updatedAfter);
      }
      return filtered.slice(0, limit);
    }
  },
  Mutation: {
    updateUsers: (_, { users }) => {
      // ユーザー更新ロジック
      return users;
    }
  }
};

const server = new ApolloServer({ typeDefs, resolvers });
```

### クライアント側 GraphQL レプリケーション

```typescript
import { RxDBReplicationGraphQLPlugin } from 'rxdb/plugins/replication-graphql';
import { addRxPlugin } from 'rxdb';

addRxPlugin(RxDBReplicationGraphQLPlugin);

const replicationState = myCollection.syncGraphQL({
  url: 'http://localhost:4000/graphql',
  headers: {
    'Authorization': 'Bearer YOUR_TOKEN'
  },

  pull: {
    queryBuilder: (checkpoint, limit) => {
      const query = `
        query PullUsers($checkpoint: Float, $limit: Int!) {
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
    modifier: (doc) => doc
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
  liveInterval: 10000 // 10秒ごとに同期
});
```

---

## ステップ 4: 競合解決

### Last Write Wins (LWW) 戦略

```typescript
const replicationState = await replicateRxCollection({
  // ...既存の設定...

  conflictHandler: (input) => {
    // タイムスタンプで判定
    const masterTime = input.assumedMasterState.updatedAt;
    const newTime = input.newDocumentState.updatedAt;

    if (newTime > masterTime) {
      return input.newDocumentState; // クライアントが勝つ
    } else {
      return input.assumedMasterState; // サーバーが勝つ
    }
  }
});
```

### カスタム競合解決

```typescript
conflictHandler: async (input) => {
  // ユーザーに選択させる
  const userChoice = await showConflictDialog({
    local: input.newDocumentState,
    remote: input.assumedMasterState
  });

  return userChoice;
}
```

---

## ステップ 5: オフライン・オンライン検出

```typescript
// オンライン状態の監視
window.addEventListener('online', () => {
  console.log('オンラインになりました');
  replicationState.reSync(); // 再同期
});

window.addEventListener('offline', () => {
  console.log('オフラインになりました');
});

// ネットワーク状態の表示
replicationState.active$.subscribe(active => {
  const statusElement = document.getElementById('sync-status');
  if (statusElement) {
    statusElement.textContent = active ? '同期中...' : '同期完了';
    statusElement.className = active ? 'syncing' : 'synced';
  }
});
```

---

## まとめ

このハンズオンで学んだこと：

- ✅ HTTP レプリケーションの実装
- ✅ GraphQL レプリケーションの構築
- ✅ 競合解決戦略
- ✅ オフライン・オンライン同期

---

[📚 目次に戻る](../../../README.md) | [次へ ➡️](02-encryption-security.md)
