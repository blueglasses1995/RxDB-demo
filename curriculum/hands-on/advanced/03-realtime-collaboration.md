# ハンズオン実務 3: リアルタイムコラボレーション

## プロジェクト概要

複数ユーザーがリアルタイムで共同編集できるドキュメントエディタを構築します。CRDT を活用した競合のない同期を実装します。

**所要時間**: 6-8時間
**難易度**: エキスパート

---

## 機能要件

### コア機能
- ✅ リアルタイムドキュメント編集
- ✅ マルチユーザー同時編集
- ✅ カーソル位置の共有
- ✅ オンラインユーザー表示

### 高度な機能
- ✅ CRDT による競合解決
- ✅ 操作履歴（Undo/Redo）
- ✅ WebSocket リアルタイム同期
- ✅ オフライン編集対応

---

## データモデル

```typescript
// Document
export interface DocumentType {
  id: string;
  title: string;
  content: string;
  version: number;
  lastEditedBy: string;
  lastEditedAt: number;
  collaborators: string[];
  operations: Operation[];
}

interface Operation {
  id: string;
  type: 'insert' | 'delete' | 'update';
  position: number;
  content?: string;
  userId: string;
  timestamp: number;
  version: number;
}

// User Presence（オンライン状態）
export interface UserPresence {
  userId: string;
  userName: string;
  cursorPosition: number;
  color: string;
  lastSeen: number;
}
```

---

## CRDT 実装

```typescript
// crdt/textCRDT.ts
export class TextCRDT {
  private operations: Operation[] = [];
  private currentVersion = 0;

  // 操作を適用
  applyOperation(op: Operation): string {
    this.operations.push(op);
    this.currentVersion = Math.max(this.currentVersion, op.version);

    // 操作をタイムスタンプ順にソート
    this.operations.sort((a, b) => a.timestamp - b.timestamp);

    // 最終的なテキストを再構築
    return this.rebuild();
  }

  private rebuild(): string {
    let text = '';

    for (const op of this.operations) {
      switch (op.type) {
        case 'insert':
          text = text.slice(0, op.position) + op.content + text.slice(op.position);
          break;
        case 'delete':
          text = text.slice(0, op.position) + text.slice(op.position + 1);
          break;
      }
    }

    return text;
  }

  // 2つの CRDT をマージ
  merge(other: TextCRDT): void {
    for (const op of other.operations) {
      if (!this.operations.find(o => o.id === op.id)) {
        this.applyOperation(op);
      }
    }
  }
}
```

---

## WebSocket 同期

```typescript
// sync/websocketSync.ts
export class CollaborationSync {
  private ws: WebSocket;
  private collection: RxCollection<DocumentType>;

  constructor(url: string, collection: RxCollection<DocumentType>) {
    this.collection = collection;
    this.ws = new WebSocket(url);

    this.setupListeners();
  }

  private setupListeners() {
    // サーバーからの操作を受信
    this.ws.addEventListener('message', async (event) => {
      const data = JSON.parse(event.data);

      if (data.type === 'operation') {
        await this.applyRemoteOperation(data.operation);
      }

      if (data.type === 'presence') {
        await this.updateUserPresence(data.presence);
      }
    });

    // ローカルの変更を送信
    this.collection.$.subscribe(async (changeEvent) => {
      if (changeEvent.isLocal) {
        this.ws.send(JSON.stringify({
          type: 'operation',
          operation: changeEvent.documentData
        }));
      }
    });
  }

  private async applyRemoteOperation(operation: Operation) {
    const doc = await this.collection.findOne(operation.documentId).exec();

    if (doc) {
      const crdt = new TextCRDT();
      crdt.applyOperation(operation);

      await doc.incrementalUpdate({
        content: crdt.rebuild(),
        version: operation.version
      });
    }
  }

  private async updateUserPresence(presence: UserPresence) {
    // プレゼンス情報を更新
    // UI に反映
  }

  // カーソル位置を送信
  sendCursorPosition(position: number) {
    this.ws.send(JSON.stringify({
      type: 'cursor',
      position,
      userId: getCurrentUserId()
    }));
  }
}
```

---

## UI 実装

```typescript
// components/CollaborativeEditor.tsx
import React, { useEffect, useRef, useState } from 'react';

export function CollaborativeEditor({ documentId }: { documentId: string }) {
  const editorRef = useRef<HTMLTextAreaElement>(null);
  const [collaborators, setCollaborators] = useState<UserPresence[]>([]);
  const [syncStatus, setSyncStatus] = useState<'synced' | 'syncing' | 'offline'>('synced');

  useEffect(() => {
    const sync = new CollaborationSync('ws://localhost:8080', collection);

    // ドキュメントの変更を監視
    const subscription = collection.findOne(documentId)
      .$.subscribe(doc => {
        if (doc && editorRef.current) {
          editorRef.current.value = doc.content;
        }
      });

    return () => {
      subscription.unsubscribe();
      sync.disconnect();
    };
  }, [documentId]);

  const handleChange = async (e: React.ChangeEvent<HTMLTextAreaElement>) => {
    const newContent = e.target.value;
    const cursorPosition = e.target.selectionStart;

    // ローカル更新
    const doc = await collection.findOne(documentId).exec();
    if (doc) {
      await doc.update({
        $set: {
          content: newContent,
          lastEditedAt: Date.now(),
          lastEditedBy: getCurrentUserId()
        }
      });
    }

    // カーソル位置を送信
    sync.sendCursorPosition(cursorPosition);
  };

  return (
    <div className="collaborative-editor">
      <div className="editor-header">
        <SyncStatus status={syncStatus} />
        <CollaboratorList collaborators={collaborators} />
      </div>

      <textarea
        ref={editorRef}
        onChange={handleChange}
        className="editor-content"
      />

      <CursorOverlay collaborators={collaborators} />
    </div>
  );
}
```

---

## 操作履歴（Undo/Redo）

```typescript
// services/historyService.ts
export class HistoryService {
  private undoStack: Operation[] = [];
  private redoStack: Operation[] = [];

  async undo(collection: RxCollection) {
    if (this.undoStack.length === 0) return;

    const operation = this.undoStack.pop()!;
    this.redoStack.push(operation);

    // 逆操作を適用
    const inverseOp = this.getInverseOperation(operation);
    await this.applyOperation(collection, inverseOp);
  }

  async redo(collection: RxCollection) {
    if (this.redoStack.length === 0) return;

    const operation = this.redoStack.pop()!;
    this.undoStack.push(operation);

    await this.applyOperation(collection, operation);
  }

  private getInverseOperation(op: Operation): Operation {
    switch (op.type) {
      case 'insert':
        return { ...op, type: 'delete' };
      case 'delete':
        return { ...op, type: 'insert' };
      default:
        return op;
    }
  }
}
```

---

## まとめ

このハンズオンで実装した機能：

- ✅ リアルタイムコラボレーション
- ✅ CRDT による競合解決
- ✅ WebSocket 同期
- ✅ カーソル位置共有
- ✅ 操作履歴

---

[📚 目次に戻る](../../../README.md) | [⬅️ 前](02-ecommerce-offline.md)
