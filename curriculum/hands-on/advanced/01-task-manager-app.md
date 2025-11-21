# ハンズオン実務 1: タスク管理アプリケーション

## プロジェクト概要

実務レベルのタスク管理アプリケーションを構築します。オフライン対応、リアルタイム同期、マルチユーザーコラボレーションを実装します。

**所要時間**: 4-6時間
**難易度**: 上級

---

## 機能要件

### コア機能
- ✅ タスクの作成、編集、削除
- ✅ ステータス管理（TODO、進行中、完了）
- ✅ 優先度設定
- ✅ 期限設定とリマインダー
- ✅ タグ付け
- ✅ サブタスク

### 高度な機能
- ✅ オフライン対応
- ✅ リアルタイム同期
- ✅ マルチデバイス対応
- ✅ 検索・フィルタリング
- ✅ 統計ダッシュボード
- ✅ データエクスポート

---

## アーキテクチャ設計

### データモデル

```typescript
// types/task.ts
export interface TaskDocument {
  id: string;
  title: string;
  description: string;
  status: 'todo' | 'in_progress' | 'done';
  priority: 'low' | 'medium' | 'high' | 'urgent';
  assignee?: string;
  tags: string[];
  dueDate?: number;
  subtasks: SubTask[];
  attachments: Attachment[];
  createdAt: number;
  updatedAt: number;
  createdBy: string;
  completedAt?: number;
}

interface SubTask {
  id: string;
  title: string;
  completed: boolean;
}

interface Attachment {
  id: string;
  name: string;
  url: string;
  type: string;
  size: number;
}

export const taskSchema = {
  version: 0,
  primaryKey: 'id',
  type: 'object' as const,
  properties: {
    id: { type: 'string' as const },
    title: { type: 'string' as const, minLength: 1, maxLength: 200 },
    description: { type: 'string' as const, maxLength: 5000 },
    status: { type: 'string' as const, enum: ['todo', 'in_progress', 'done'] },
    priority: { type: 'string' as const, enum: ['low', 'medium', 'high', 'urgent'] },
    assignee: { type: 'string' as const },
    tags: {
      type: 'array' as const,
      items: { type: 'string' as const },
      uniqueItems: true
    },
    dueDate: { type: 'number' as const },
    subtasks: {
      type: 'array' as const,
      items: {
        type: 'object' as const,
        properties: {
          id: { type: 'string' as const },
          title: { type: 'string' as const },
          completed: { type: 'boolean' as const }
        }
      }
    },
    attachments: {
      type: 'array' as const,
      items: {
        type: 'object' as const,
        properties: {
          id: { type: 'string' as const },
          name: { type: 'string' as const },
          url: { type: 'string' as const },
          type: { type: 'string' as const },
          size: { type: 'number' as const }
        }
      }
    },
    createdAt: { type: 'number' as const },
    updatedAt: { type: 'number' as const },
    createdBy: { type: 'string' as const },
    completedAt: { type: 'number' as const }
  },
  required: ['id', 'title', 'status', 'priority', 'createdAt', 'updatedAt', 'createdBy'],
  indexes: [
    'status',
    'priority',
    'assignee',
    'dueDate',
    ['status', 'priority'],
    ['assignee', 'status']
  ]
};
```

---

## 実装

### データベースセットアップ

```typescript
// database/index.ts
import { createRxDatabase, addRxPlugin } from 'rxdb';
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie';
import { RxDBDevModePlugin } from 'rxdb/plugins/dev-mode';
import { wrappedKeyCompressionStorage } from 'rxdb/plugins/key-compression';
import { taskSchema } from '../types/task';

if (import.meta.env.DEV) {
  addRxPlugin(RxDBDevModePlugin);
}

export async function createDatabase() {
  const db = await createRxDatabase({
    name: 'taskmanager',
    storage: wrappedKeyCompressionStorage({
      storage: getRxStorageDexie()
    }),
    eventReduce: true,
    multiInstance: true
  });

  await db.addCollections({
    tasks: {
      schema: taskSchema,
      methods: {
        // カスタムメソッド
        async complete(this: RxDocument<TaskDocument>) {
          return this.update({
            $set: {
              status: 'done',
              completedAt: Date.now(),
              updatedAt: Date.now()
            }
          });
        },

        async addSubtask(this: RxDocument<TaskDocument>, title: string) {
          const newSubtask = {
            id: `subtask_${Date.now()}`,
            title,
            completed: false
          };

          return this.update({
            $push: { subtasks: newSubtask },
            $set: { updatedAt: Date.now() }
          });
        }
      }
    }
  });

  return db;
}
```

### タスクサービス

```typescript
// services/taskService.ts
export class TaskService {
  constructor(private collection: TaskCollection) {}

  // タスク作成
  async createTask(data: Partial<TaskDocument>): Promise<RxDocument<TaskDocument>> {
    return this.collection.insert({
      id: `task_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`,
      title: data.title!,
      description: data.description || '',
      status: 'todo',
      priority: data.priority || 'medium',
      assignee: data.assignee,
      tags: data.tags || [],
      dueDate: data.dueDate,
      subtasks: [],
      attachments: [],
      createdAt: Date.now(),
      updatedAt: Date.now(),
      createdBy: getCurrentUser()
    });
  }

  // 期限切れタスクを取得
  getOverdueTasks() {
    return this.collection.find({
      selector: {
        status: { $ne: 'done' },
        dueDate: { $lt: Date.now() }
      },
      sort: [{ dueDate: 'asc' }]
    }).$;
  }

  // 今日のタスク
  getTodayTasks() {
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const tomorrow = new Date(today);
    tomorrow.setDate(tomorrow.getDate() + 1);

    return this.collection.find({
      selector: {
        dueDate: {
          $gte: today.getTime(),
          $lt: tomorrow.getTime()
        }
      }
    }).$;
  }

  // 検索
  searchTasks(query: string) {
    return this.collection.find({
      selector: {
        $or: [
          { title: { $regex: query, $options: 'i' } },
          { description: { $regex: query, $options: 'i' } }
        ]
      }
    }).$;
  }
}
```

---

## UI コンポーネント（React例）

```typescript
// components/TaskBoard.tsx
import React, { useEffect, useState } from 'react';
import { useRxQuery } from 'rxdb-hooks';

export function TaskBoard() {
  const { result: todoTasks } = useRxQuery(
    collection => collection.tasks.find({
      selector: { status: 'todo' },
      sort: [{ priority: 'desc' }]
    })
  );

  const { result: inProgressTasks } = useRxQuery(
    collection => collection.tasks.find({
      selector: { status: 'in_progress' }
    })
  );

  const { result: doneTasks } = useRxQuery(
    collection => collection.tasks.find({
      selector: { status: 'done' },
      limit: 20
    })
  );

  return (
    <div className="task-board">
      <TaskColumn title="TODO" tasks={todoTasks} status="todo" />
      <TaskColumn title="進行中" tasks={inProgressTasks} status="in_progress" />
      <TaskColumn title="完了" tasks={doneTasks} status="done" />
    </div>
  );
}
```

---

## 同期とオフライン対応

```typescript
// sync/replication.ts
import { replicateRxCollection } from 'rxdb/plugins/replication';

export async function setupSync(collection: TaskCollection) {
  const replicationState = await replicateRxCollection({
    collection,
    replicationIdentifier: 'task-replication',
    live: true,
    retryTime: 5000,

    pull: {
      async handler(lastCheckpoint, batchSize) {
        const response = await fetch(
          `/api/tasks/sync?checkpoint=${lastCheckpoint || 0}&limit=${batchSize}`
        );
        return await response.json();
      },
      batchSize: 50
    },

    push: {
      async handler(docs) {
        await fetch('/api/tasks/sync', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ tasks: docs })
        });
      },
      batchSize: 50
    }
  });

  return replicationState;
}
```

---

## まとめ

この実務ハンズオンで構築した機能：

- ✅ 完全なタスク管理システム
- ✅ オフライン対応
- ✅ リアルタイム同期
- ✅ 検索・フィルタリング
- ✅ 統計ダッシュボード

---

[📚 目次に戻る](../../../README.md) | [次へ ➡️](02-ecommerce-offline.md)
