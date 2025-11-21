# ハンズオン基礎 3: クエリとリアクティブ購読

## 学習目標

- 高度なクエリテクニックの習得
- リアクティブプログラミングの実践
- パフォーマンスの最適化
- リアルタイムダッシュボードの構築

**所要時間**: 2時間

---

## プロジェクトセットアップ

```bash
mkdir rxdb-queries-reactive
cd rxdb-queries-reactive
npm init -y
npm install rxdb rxjs
npm install -D vite typescript
```

---

## ステップ 1: 複雑なクエリの実装

### 基本的なクエリ復習

```typescript
// 単純な条件
const results = await collection.find({
  selector: {
    age: { $gt: 18 }
  }
}).exec();

// 複数条件（AND）
const results = await collection.find({
  selector: {
    age: { $gte: 18, $lte: 65 },
    status: 'active'
  }
}).exec();
```

### OR クエリ

```typescript
// OR 条件
const results = await collection.find({
  selector: {
    $or: [
      { status: 'active' },
      { status: 'pending' }
    ]
  }
}).exec();

// 複雑な OR/AND 組み合わせ
const results = await collection.find({
  selector: {
    $and: [
      { age: { $gte: 18 } },
      {
        $or: [
          { role: 'admin' },
          { role: 'moderator' }
        ]
      }
    ]
  }
}).exec();
```

### 配列クエリ

```typescript
// 配列に特定の要素を含む
const results = await collection.find({
  selector: {
    tags: { $in: ['javascript', 'typescript'] }
  }
}).exec();

// すべての要素を含む
const results = await collection.find({
  selector: {
    tags: { $all: ['featured', 'published'] }
  }
}).exec();

// 配列のサイズ
const results = await collection.find({
  selector: {
    images: { $size: 3 }
  }
}).exec();
```

### 正規表現

```typescript
// メールドメインで検索
const results = await collection.find({
  selector: {
    email: {
      $regex: '.*@gmail\\.com$'
    }
  }
}).exec();

// 大文字小文字を区別しない検索
const results = await collection.find({
  selector: {
    name: {
      $regex: '^john',
      $options: 'i'
    }
  }
}).exec();
```

---

## ステップ 2: リアクティブクエリの高度な使用

### 基本的なリアクティブクエリ

```typescript
// コレクション全体の監視
collection.find()
  .$.subscribe(docs => {
    console.log('現在のドキュメント数:', docs.length);
  });

// 条件付きクエリの監視
collection.find({
  selector: { status: 'active' }
}).$.subscribe(activeDocs => {
  console.log('アクティブなドキュメント:', activeDocs.length);
});
```

### RxJS オペレーターとの組み合わせ

```typescript
import { map, filter, debounceTime, distinctUntilChanged } from 'rxjs/operators';

// データ変換
collection.find()
  .$.pipe(
    map(docs => docs.map(d => d.name)),
    map(names => names.join(', '))
  )
  .subscribe(nameList => {
    console.log('名前一覧:', nameList);
  });

// 重複削除
collection.find()
  .$.pipe(
    distinctUntilChanged((prev, curr) =>
      JSON.stringify(prev) === JSON.stringify(curr)
    )
  )
  .subscribe(docs => {
    // 実際に変更があった時のみ実行
  });

// デバウンス（頻繁な更新を抑制）
collection.find()
  .$.pipe(
    debounceTime(300) // 300ms待ってから処理
  )
  .subscribe(docs => {
    // 高頻度の更新をまとめて処理
  });
```

### 複数のクエリの組み合わせ

```typescript
import { combineLatest } from 'rxjs';

const activeUsers$ = collection.find({
  selector: { status: 'active' }
}).$;

const premiumUsers$ = collection.find({
  selector: { isPremium: true }
}).$;

// 2つのクエリ結果を組み合わせ
combineLatest([activeUsers$, premiumUsers$])
  .pipe(
    map(([active, premium]) => ({
      totalActive: active.length,
      totalPremium: premium.length,
      activePremium: active.filter(u => premium.some(p => p.id === u.id)).length
    }))
  )
  .subscribe(stats => {
    console.log('統計:', stats);
  });
```

---

## ステップ 3: リアルタイムダッシュボードの構築

### プロジェクト構成

```typescript
// src/types.ts
export interface TaskDocType {
  id: string;
  title: string;
  description: string;
  status: 'todo' | 'in_progress' | 'done';
  priority: 'low' | 'medium' | 'high';
  assignee?: string;
  tags: string[];
  dueDate?: number;
  createdAt: number;
  updatedAt: number;
}

export const taskSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object' as const,
  properties: {
    id: { type: 'string' as const },
    title: { type: 'string' as const },
    description: { type: 'string' as const },
    status: { type: 'string' as const, enum: ['todo', 'in_progress', 'done'] },
    priority: { type: 'string' as const, enum: ['low', 'medium', 'high'] },
    assignee: { type: 'string' as const },
    tags: {
      type: 'array' as const,
      items: { type: 'string' as const }
    },
    dueDate: { type: 'number' as const },
    createdAt: { type: 'number' as const },
    updatedAt: { type: 'number' as const }
  },
  required: ['id', 'title', 'status', 'priority', 'createdAt', 'updatedAt'],
  indexes: ['status', 'priority', ['status', 'priority'], 'dueDate']
};
```

### ダッシュボード UI

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>タスク管理ダッシュボード</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #f0f2f5;
      padding: 20px;
    }

    .dashboard {
      max-width: 1400px;
      margin: 0 auto;
    }

    h1 {
      margin-bottom: 30px;
      color: #1a1a1a;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-bottom: 30px;
    }

    .stat-card {
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    .stat-value {
      font-size: 36px;
      font-weight: bold;
      color: #4CAF50;
      margin: 10px 0;
    }

    .stat-label {
      color: #666;
      font-size: 14px;
    }

    .task-columns {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .task-column {
      background: white;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    .task-column h2 {
      margin-bottom: 15px;
      padding-bottom: 10px;
      border-bottom: 2px solid #eee;
    }

    .task-item {
      background: #f9f9f9;
      padding: 15px;
      margin-bottom: 10px;
      border-radius: 4px;
      border-left: 4px solid #ddd;
    }

    .task-item.high {
      border-left-color: #f44336;
    }

    .task-item.medium {
      border-left-color: #ff9800;
    }

    .task-item.low {
      border-left-color: #4CAF50;
    }

    .task-title {
      font-weight: bold;
      margin-bottom: 5px;
    }

    .task-meta {
      font-size: 12px;
      color: #666;
    }
  </style>
</head>
<body>
  <div class="dashboard">
    <h1>📊 タスク管理ダッシュボード</h1>

    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-label">総タスク数</div>
        <div class="stat-value" id="totalTasks">0</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">完了タスク</div>
        <div class="stat-value" id="doneTasks" style="color: #4CAF50;">0</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">進行中</div>
        <div class="stat-value" id="inProgressTasks" style="color: #2196F3;">0</div>
      </div>
      <div class="stat-card">
        <div class="stat-label">未着手</div>
        <div class="stat-value" id="todoTasks" style="color: #ff9800;">0</div>
      </div>
    </div>

    <div class="task-columns">
      <div class="task-column">
        <h2>📝 TODO</h2>
        <div id="todoColumn"></div>
      </div>
      <div class="task-column">
        <h2>🚀 進行中</h2>
        <div id="inProgressColumn"></div>
      </div>
      <div class="task-column">
        <h2>✅ 完了</h2>
        <div id="doneColumn"></div>
      </div>
    </div>
  </div>

  <script type="module" src="/src/index.ts"></script>
</body>
</html>
```

### リアクティブダッシュボード実装

```typescript
// src/index.ts
import { getDatabase } from './database';
import { combineLatest } from 'rxjs';
import { map } from 'rxjs/operators';

async function initDashboard() {
  const db = await getDatabase();

  // 各ステータスごとのクエリ
  const todoQuery$ = db.tasks.find({
    selector: { status: 'todo' },
    sort: [{ priority: 'desc' }, { createdAt: 'desc' }]
  }).$;

  const inProgressQuery$ = db.tasks.find({
    selector: { status: 'in_progress' },
    sort: [{ priority: 'desc' }]
  }).$;

  const doneQuery$ = db.tasks.find({
    selector: { status: 'done' },
    sort: [{ updatedAt: 'desc' }],
    limit: 10
  }).$;

  // 統計情報を計算
  combineLatest([todoQuery$, inProgressQuery$, doneQuery$])
    .pipe(
      map(([todo, inProgress, done]) => ({
        total: todo.length + inProgress.length + done.length,
        todo: todo.length,
        inProgress: inProgress.length,
        done: done.length,
        todoTasks: todo,
        inProgressTasks: inProgress,
        doneTasks: done
      }))
    )
    .subscribe(stats => {
      // 統計を更新
      document.getElementById('totalTasks')!.textContent = stats.total.toString();
      document.getElementById('todoTasks')!.textContent = stats.todo.toString();
      document.getElementById('inProgressTasks')!.textContent = stats.inProgress.toString();
      document.getElementById('doneTasks')!.textContent = stats.done.toString();

      // タスク一覧を更新
      updateTaskColumn('todoColumn', stats.todoTasks);
      updateTaskColumn('inProgressColumn', stats.inProgressTasks);
      updateTaskColumn('doneColumn', stats.doneTasks);
    });
}

function updateTaskColumn(elementId: string, tasks: any[]) {
  const element = document.getElementById(elementId)!;

  if (tasks.length === 0) {
    element.innerHTML = '<p style="color: #999;">タスクがありません</p>';
    return;
  }

  element.innerHTML = tasks.map(task => `
    <div class="task-item ${task.priority}">
      <div class="task-title">${task.title}</div>
      <div class="task-meta">
        優先度: ${task.priority} | ${task.assignee || '未割当'}
      </div>
    </div>
  `).join('');
}

// サンプルデータ挿入
async function insertSampleData() {
  const db = await getDatabase();

  const sampleTasks = [
    { title: 'UI設計', status: 'done', priority: 'high', assignee: '太郎' },
    { title: 'API実装', status: 'in_progress', priority: 'high', assignee: '花子' },
    { title: 'テストコード作成', status: 'todo', priority: 'medium', assignee: '次郎' },
    { title: 'ドキュメント作成', status: 'todo', priority: 'low' },
    { title: 'デプロイ設定', status: 'in_progress', priority: 'medium', assignee: '太郎' }
  ];

  for (const task of sampleTasks) {
    await db.tasks.insert({
      id: `task_${Date.now()}_${Math.random()}`,
      title: task.title,
      description: '',
      status: task.status as any,
      priority: task.priority as any,
      assignee: task.assignee,
      tags: [],
      createdAt: Date.now(),
      updatedAt: Date.now()
    });
  }
}

// 初期化
initDashboard();
// insertSampleData(); // 必要に応じてコメント解除
```

---

## ステップ 4: パフォーマンス最適化

### インデックスの活用

```typescript
// インデックスなし（遅い）
const slowQuery = collection.find({
  selector: {
    email: 'alice@example.com'
  }
});

// インデックスあり（高速）
const schema = {
  indexes: ['email'] // インデックスを定義
};

// 複合インデックス
const schema = {
  indexes: [
    ['status', 'priority'] // 複合インデックス
  ]
};

// このクエリは高速
const fastQuery = collection.find({
  selector: {
    status: 'active',
    priority: 'high'
  },
  sort: [{ status: 'asc' }, { priority: 'desc' }]
});
```

### Event Reduce の恩恵

```typescript
// Event Reduce が自動的に最適化
const query = collection.find({
  selector: { status: 'active' }
});

// 初回: 全件取得
query.exec(); // O(n)

// 2回目以降: 差分のみ計算
query.exec(); // O(1) - Event Reduce により最適化
```

---

## まとめ

このハンズオンで学んだこと：

- ✅ 高度なクエリテクニック
- ✅ リアクティブプログラミングの実践
- ✅ RxJS オペレーターとの組み合わせ
- ✅ リアルタイムダッシュボードの構築

---

[📚 目次に戻る](../../../README.md) | [⬅️ 前](02-schema-validation.md) | [次: 中級編 ➡️](../intermediate/01-replication.md)
