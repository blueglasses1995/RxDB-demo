# ハンズオン中級 2: 暗号化とセキュリティ

## 学習目標

- フィールド単位の暗号化
- データベース全体の暗号化
- セキュアな認証統合
- データ保護のベストプラクティス

**所要時間**: 2時間

---

## ステップ 1: フィールド暗号化

### 基本的なフィールド暗号化

```typescript
import { RxDBEncryptionPlugin } from 'rxdb/plugins/encryption';
import { addRxPlugin } from 'rxdb';

addRxPlugin(RxDBEncryptionPlugin);

const userSchema = {
  version: 0,
  type: 'object',
  properties: {
    id: { type: 'string' },
    name: { type: 'string' },
    email: { type: 'string' },

    // 暗号化フィールド
    creditCardNumber: {
      type: 'string',
      encrypted: true
    },
    ssn: {
      type: 'string',
      encrypted: true
    },
    bankAccount: {
      type: 'string',
      encrypted: true
    }
  }
};

// パスワードを指定してDB作成
const db = await createRxDatabase({
  name: 'securedb',
  storage: getRxStorageDexie(),
  password: 'myVerySecurePassword123!' // 暗号化キー
});
```

### 使用例

```typescript
// 挿入時（自動暗号化）
await db.users.insert({
  id: 'user1',
  name: 'Alice',
  email: 'alice@example.com',
  creditCardNumber: '1234-5678-9012-3456', // 自動的に暗号化される
  ssn: '123-45-6789'
});

// 取得時（自動復号化）
const user = await db.users.findOne('user1').exec();
console.log(user.creditCardNumber); // '1234-5678-9012-3456' （復号化済み）

// ストレージには暗号化された状態で保存されている
```

---

## ステップ 2: データベース全体の暗号化

```typescript
import { wrappedKeyEncryptionStorage } from 'rxdb/plugins/encryption';

const db = await createRxDatabase({
  name: 'fullyencrypted',
  storage: wrappedKeyEncryptionStorage({
    storage: getRxStorageDexie()
  }),
  password: 'SuperSecurePassword456!'
});

// すべてのコレクションが自動的に暗号化される
```

---

## ステップ 3: セキュアな認証統合

### JWT トークンベース認証

```typescript
// 認証ヘルパー
class AuthService {
  private token: string | null = null;

  async login(username: string, password: string): Promise<boolean> {
    const response = await fetch('https://api.example.com/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password })
    });

    const data = await response.json();
    if (data.token) {
      this.token = data.token;
      localStorage.setItem('auth_token', data.token);
      return true;
    }
    return false;
  }

  getToken(): string | null {
    return this.token || localStorage.getItem('auth_token');
  }

  logout() {
    this.token = null;
    localStorage.removeItem('auth_token');
  }
}

// レプリケーションでトークンを使用
const replicationState = await replicateRxCollection({
  collection: myCollection,
  pull: {
    async handler(lastCheckpoint, batchSize) {
      const token = authService.getToken();

      const response = await fetch('https://api.example.com/sync', {
        headers: {
          'Authorization': `Bearer ${token}`
        }
      });

      return await response.json();
    }
  },
  // ...
});
```

---

## ステップ 4: データ保護のベストプラクティス

### 1. パスワード強度

```typescript
function validatePassword(password: string): boolean {
  // 最低要件
  if (password.length < 12) return false;
  if (!/[A-Z]/.test(password)) return false; // 大文字
  if (!/[a-z]/.test(password)) return false; // 小文字
  if (!/[0-9]/.test(password)) return false; // 数字
  if (!/[^A-Za-z0-9]/.test(password)) return false; // 特殊文字

  return true;
}
```

### 2. パスワード変更

```typescript
async function changePassword(
  db: RxDatabase,
  oldPassword: string,
  newPassword: string
) {
  // 既存のデータベースを閉じる
  await db.destroy();

  // 新しいパスワードで再作成
  const newDb = await createRxDatabase({
    name: 'securedb',
    storage: getRxStorageDexie(),
    password: newPassword
  });

  return newDb;
}
```

### 3. センシティブデータのマスキング

```typescript
function maskCreditCard(cardNumber: string): string {
  return cardNumber.slice(0, 4) + ' **** **** ' + cardNumber.slice(-4);
}

function maskEmail(email: string): string {
  const [name, domain] = email.split('@');
  return name[0] + '***@' + domain;
}

// 使用例
console.log(maskCreditCard('1234567890123456')); // "1234 **** **** 3456"
console.log(maskEmail('alice@example.com')); // "a***@example.com"
```

---

## まとめ

- ✅ フィールド暗号化の実装
- ✅ データベース全体の暗号化
- ✅ セキュアな認証
- ✅ データ保護のベストプラクティス

---

[📚 目次に戻る](../../../README.md) | [⬅️ 前](01-replication.md) | [次へ ➡️](03-performance.md)
