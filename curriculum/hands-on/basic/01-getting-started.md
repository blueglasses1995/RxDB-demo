# ハンズオン基礎 1: はじめての RxDB

## 学習目標

このハンズオンでは、RxDB の基礎を実際に手を動かして学びます。

- 開発環境のセットアップ
- 初めてのデータベースとコレクションの作成
- 基本的な CRUD 操作の実装
- リアクティブクエリの体験

**所要時間**: 1-2時間

---

## ステップ 1: プロジェクトのセットアップ

### 新規プロジェクト作成

```bash
# プロジェクトディレクトリを作成
mkdir rxdb-getting-started
cd rxdb-getting-started

# package.json を初期化
npm init -y

# 必要なパッケージをインストール
npm install rxdb rxjs

# TypeScript と開発ツール（オプション）
npm install -D typescript @types/node ts-node

# ブラウザ用のバンドラー（Vite推奨）
npm install -D vite
```

### プロジェクト構成

```
rxdb-getting-started/
├── package.json
├── index.html
├── src/
│   ├── index.ts          # メインファイル
│   ├── database.ts       # データベース設定
│   └── types.ts          # 型定義
└── tsconfig.json
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM"],
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### index.html

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>RxDB Getting Started</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 800px;
      margin: 50px auto;
      padding: 20px;
    }
    button {
      margin: 5px;
      padding: 10px 15px;
      cursor: pointer;
    }
    #output {
      margin-top: 20px;
      border: 1px solid #ccc;
      padding: 15px;
      min-height: 200px;
      background: #f5f5f5;
    }
    .user-item {
      padding: 10px;
      margin: 5px 0;
      background: white;
      border-radius: 4px;
    }
  </style>
</head>
<body>
  <h1>RxDB はじめてのアプリ</h1>

  <div>
    <h2>操作</h2>
    <button id="addUser">ユーザー追加</button>
    <button id="listUsers">ユーザー一覧</button>
    <button id="updateUser">最初のユーザーを更新</button>
    <button id="deleteUser">最初のユーザーを削除</button>
  </div>

  <div id="output">
    <p>操作結果がここに表示されます</p>
  </div>

  <script type="module" src="/src/index.ts"></script>
</body>
</html>
```

### package.json のスクリプト

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

---

## ステップ 2: 型定義とスキーマ

### src/types.ts

```typescript
export interface UserDocType {
  id: string;
  name: string;
  email: string;
  age: number;
  createdAt: number;
}

export const userSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object' as const,
  properties: {
    id: {
      type: 'string' as const,
      maxLength: 100
    },
    name: {
      type: 'string' as const,
      maxLength: 100
    },
    email: {
      type: 'string' as const,
      format: 'email'
    },
    age: {
      type: 'number' as const,
      minimum: 0,
      maximum: 150
    },
    createdAt: {
      type: 'number' as const
    }
  },
  required: ['id', 'name', 'email', 'age', 'createdAt'],
  indexes: ['email', 'createdAt']
} as const;
```

---

## ステップ 3: データベースのセットアップ

### src/database.ts

```typescript
import { createRxDatabase, addRxPlugin } from 'rxdb';
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie';
import { RxDBDevModePlugin } from 'rxdb/plugins/dev-mode';
import { userSchema, UserDocType } from './types';
import type { RxDatabase, RxCollection } from 'rxdb';

// 開発モードプラグイン（本番では削除）
addRxPlugin(RxDBDevModePlugin);

export type UserCollection = RxCollection<UserDocType>;

export interface MyDatabase {
  users: UserCollection;
}

let dbPromise: Promise<RxDatabase<MyDatabase>> | null = null;

export async function getDatabase(): Promise<RxDatabase<MyDatabase>> {
  // シングルトンパターン
  if (dbPromise) {
    return dbPromise;
  }

  dbPromise = createDatabase();
  return dbPromise;
}

async function createDatabase(): Promise<RxDatabase<MyDatabase>> {
  console.log('データベースを作成中...');

  // データベース作成
  const db = await createRxDatabase<MyDatabase>({
    name: 'myfirstdb',
    storage: getRxStorageDexie(),
    multiInstance: true,
    eventReduce: true, // パフォーマンス最適化
    ignoreDuplicate: false
  });

  console.log('データベースが作成されました');

  // コレクション追加
  await db.addCollections({
    users: {
      schema: userSchema
    }
  });

  console.log('コレクションが追加されました');

  return db;
}

// クリーンアップ関数
export async function cleanupDatabase() {
  if (dbPromise) {
    const db = await dbPromise;
    await db.destroy();
    dbPromise = null;
  }
}
```

---

## ステップ 4: CRUD 操作の実装

### src/index.ts

```typescript
import { getDatabase } from './database';
import type { UserDocType } from './types';
import type { RxDocument } from 'rxdb';

const output = document.getElementById('output')!;

// ユーザー名のリスト（ランダムに選択）
const sampleNames = ['太郎', '花子', '一郎', '次郎', '美咲', '健太'];
const sampleDomains = ['example.com', 'test.com', 'demo.com'];

// 出力エリアに表示
function displayOutput(content: string) {
  output.innerHTML = content;
}

// ユーザー一覧を表示
function displayUsers(users: RxDocument<UserDocType>[]) {
  if (users.length === 0) {
    displayOutput('<p>ユーザーが見つかりません</p>');
    return;
  }

  const html = users.map(user => `
    <div class="user-item">
      <strong>${user.name}</strong> (${user.age}歳)<br>
      Email: ${user.email}<br>
      ID: ${user.id}<br>
      作成日時: ${new Date(user.createdAt).toLocaleString('ja-JP')}
    </div>
  `).join('');

  displayOutput(html);
}

// ランダムなユーザーデータを生成
function generateRandomUser(): UserDocType {
  const name = sampleNames[Math.floor(Math.random() * sampleNames.length)];
  const domain = sampleDomains[Math.floor(Math.random() * sampleDomains.length)];
  const id = `user_${Date.now()}_${Math.random().toString(36).substring(7)}`;

  return {
    id,
    name,
    email: `${name.toLowerCase()}@${domain}`,
    age: Math.floor(Math.random() * 60) + 18, // 18-77歳
    createdAt: Date.now()
  };
}

// ユーザーを追加
async function addUser() {
  try {
    const db = await getDatabase();
    const userData = generateRandomUser();

    const doc = await db.users.insert(userData);

    displayOutput(`
      <p style="color: green;">✓ ユーザーを追加しました</p>
      <div class="user-item">
        <strong>${doc.name}</strong> (${doc.age}歳)<br>
        Email: ${doc.email}
      </div>
    `);

    console.log('追加されたドキュメント:', doc.toJSON());
  } catch (error) {
    console.error('エラー:', error);
    displayOutput(`<p style="color: red;">エラー: ${error}</p>`);
  }
}

// ユーザー一覧を取得
async function listUsers() {
  try {
    const db = await getDatabase();

    // 全ユーザーを取得（作成日時の降順）
    const users = await db.users.find({
      sort: [{ createdAt: 'desc' }]
    }).exec();

    console.log(`${users.length}人のユーザーを取得しました`);
    displayUsers(users);
  } catch (error) {
    console.error('エラー:', error);
    displayOutput(`<p style="color: red;">エラー: ${error}</p>`);
  }
}

// 最初のユーザーを更新
async function updateUser() {
  try {
    const db = await getDatabase();

    // 最初のユーザーを取得
    const user = await db.users.findOne({
      sort: [{ createdAt: 'desc' }]
    }).exec();

    if (!user) {
      displayOutput('<p>更新するユーザーがいません</p>');
      return;
    }

    const oldName = user.name;
    const newAge = user.age + 1;

    // 更新（incrementalUpdate）
    await user.incrementalUpdate({
      age: newAge
    });

    displayOutput(`
      <p style="color: blue;">✓ ユーザーを更新しました</p>
      <div class="user-item">
        <strong>${oldName}</strong><br>
        年齢: ${user.age - 1} → ${user.age}
      </div>
    `);

    console.log('更新後のドキュメント:', user.toJSON());
  } catch (error) {
    console.error('エラー:', error);
    displayOutput(`<p style="color: red;">エラー: ${error}</p>`);
  }
}

// 最初のユーザーを削除
async function deleteUser() {
  try {
    const db = await getDatabase();

    // 最初のユーザーを取得
    const user = await db.users.findOne({
      sort: [{ createdAt: 'desc' }]
    }).exec();

    if (!user) {
      displayOutput('<p>削除するユーザーがいません</p>');
      return;
    }

    const name = user.name;
    await user.remove();

    displayOutput(`
      <p style="color: orange;">✓ ユーザーを削除しました</p>
      <p><strong>${name}</strong> を削除しました</p>
    `);

    console.log('削除されたユーザー:', name);
  } catch (error) {
    console.error('エラー:', error);
    displayOutput(`<p style="color: red;">エラー: ${error}</p>`);
  }
}

// リアクティブクエリの設定
async function setupReactiveQuery() {
  const db = await getDatabase();

  // ユーザー数をリアルタイムで監視
  db.users.find()
    .$.subscribe(users => {
      console.log(`現在のユーザー数: ${users.length}`);

      // タイトルにユーザー数を表示
      document.title = `RxDB (${users.length}人)`;
    });
}

// イベントリスナーの設定
document.getElementById('addUser')!.addEventListener('click', addUser);
document.getElementById('listUsers')!.addEventListener('click', listUsers);
document.getElementById('updateUser')!.addEventListener('click', updateUser);
document.getElementById('deleteUser')!.addEventListener('click', deleteUser);

// 初期化
(async () => {
  try {
    displayOutput('<p>データベースを初期化中...</p>');
    await getDatabase();
    await setupReactiveQuery();
    displayOutput('<p>準備完了！操作ボタンをクリックしてください</p>');
  } catch (error) {
    console.error('初期化エラー:', error);
    displayOutput(`<p style="color: red;">初期化エラー: ${error}</p>`);
  }
})();
```

---

## ステップ 5: 実行とテスト

### 開発サーバー起動

```bash
npm run dev
```

ブラウザで `http://localhost:5173` を開きます。

### テストシナリオ

1. **ユーザー追加**: 「ユーザー追加」ボタンを数回クリック
2. **一覧表示**: 「ユーザー一覧」ボタンをクリックして全ユーザーを確認
3. **更新**: 「最初のユーザーを更新」ボタンをクリックして年齢を変更
4. **削除**: 「最初のユーザーを削除」ボタンをクリック
5. **再度一覧**: 削除されたことを確認

### デベロッパーツールでの確認

ブラウザのデベロッパーツールを開いて：

```javascript
// Application タブ → IndexedDB → myfirstdb
// データが保存されていることを確認

// Console で直接クエリ
const db = await getDatabase();
const users = await db.users.find().exec();
console.log(users.map(u => u.toJSON()));
```

---

## ステップ 6: リアクティブ機能の追加

### src/index.ts に追加

```typescript
// リアルタイム更新の表示エリアを追加
const realtimeOutput = document.createElement('div');
realtimeOutput.id = 'realtime';
realtimeOutput.style.cssText = `
  margin-top: 20px;
  padding: 15px;
  background: #e3f2fd;
  border-radius: 4px;
`;
document.body.appendChild(realtimeOutput);

// リアクティブクエリで自動更新
async function setupRealtimeDisplay() {
  const db = await getDatabase();

  // ユーザーの変更を監視
  db.users.find({
    sort: [{ createdAt: 'desc' }],
    limit: 5
  }).$.subscribe(users => {
    const html = `
      <h3>📊 リアルタイム表示（最新5件）</h3>
      ${users.map(user => `
        <div style="padding: 5px; background: white; margin: 5px 0; border-radius: 3px;">
          ${user.name} (${user.age}歳) - ${user.email}
        </div>
      `).join('')}
      <p style="color: #666; font-size: 12px;">
        合計: ${users.length}人 | 自動更新中...
      </p>
    `;
    realtimeOutput.innerHTML = html;
  });

  // 個別のイベント監視
  db.users.insert$.subscribe(doc => {
    console.log('✅ INSERT:', doc.name);
  });

  db.users.update$.subscribe(doc => {
    console.log('🔄 UPDATE:', doc.name);
  });

  db.users.remove$.subscribe(doc => {
    console.log('🗑️ DELETE:', doc.name);
  });
}

// 初期化時に呼び出し
(async () => {
  // ...既存のコード...
  await setupRealtimeDisplay();
})();
```

これで、CRUD 操作を実行すると自動的に画面が更新されます！

---

## チャレンジ課題

### 初級
1. 「全ユーザー削除」ボタンを追加してください
2. 年齢でフィルタリングする機能を追加してください（例: 30歳以上）
3. メールアドレスで検索する機能を実装してください

### 中級
4. ユーザー編集フォームを作成してください
5. ページネーション（10件ずつ表示）を実装してください
6. ユーザーをソートする機能を追加してください（名前順、年齢順など）

### 上級
7. 複数条件でのフィルタリング（AND/OR）を実装してください
8. 統計情報（平均年齢、最年長、最年少）を表示してください
9. データのエクスポート/インポート機能を追加してください

---

## 解答例（初級課題1）

```typescript
// 全ユーザー削除
async function deleteAllUsers() {
  try {
    const db = await getDatabase();
    const users = await db.users.find().exec();

    if (users.length === 0) {
      displayOutput('<p>削除するユーザーがいません</p>');
      return;
    }

    const count = users.length;

    // 一括削除
    await Promise.all(users.map(user => user.remove()));

    displayOutput(`
      <p style="color: orange;">✓ 全ユーザーを削除しました</p>
      <p>${count}人のユーザーを削除しました</p>
    `);
  } catch (error) {
    console.error('エラー:', error);
    displayOutput(`<p style="color: red;">エラー: ${error}</p>`);
  }
}

// HTML にボタンを追加
// <button id="deleteAll">全ユーザー削除</button>

document.getElementById('deleteAll')!
  .addEventListener('click', deleteAllUsers);
```

---

## まとめ

このハンズオンで学んだこと：

- ✅ RxDB のセットアップ方法
- ✅ スキーマの定義
- ✅ CRUD 操作の基本
- ✅ リアクティブクエリの実装
- ✅ イベント監視

### 次のステップ

- [基礎 2: スキーマとバリデーション](02-schema-validation.md)
- [基礎 3: クエリとリアクティブ購読](03-queries-reactive.md)

---

[📚 目次に戻る](../../../README.md) | [次のハンズオン ➡️](02-schema-validation.md)
