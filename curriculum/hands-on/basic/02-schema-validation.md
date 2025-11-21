# ハンズオン基礎 2: スキーマとバリデーション

## 学習目標

- JSON Schema による厳密な型定義
- カスタムバリデーションの実装
- スキーママイグレーションの実践
- TypeScript との連携

**所要時間**: 1時間

---

## プロジェクトセットアップ

前回のプロジェクトを継続するか、新規に作成してください。

```bash
mkdir rxdb-schema-validation
cd rxdb-schema-validation
npm init -y
npm install rxdb rxjs
npm install -D vite typescript
```

---

## ステップ 1: 高度なスキーマ定義

### src/schemas/product.schema.ts

```typescript
import type { RxJsonSchema } from 'rxdb';

export interface ProductDocType {
  id: string;
  name: string;
  description: string;
  price: number;
  currency: 'JPY' | 'USD' | 'EUR';
  stock: number;
  categories: string[];
  tags: string[];
  images: {
    url: string;
    alt: string;
  }[];
  specs: {
    weight?: number;
    dimensions?: {
      width: number;
      height: number;
      depth: number;
    };
  };
  status: 'draft' | 'published' | 'archived';
  createdAt: number;
  updatedAt: number;
}

export const productSchema: RxJsonSchema<ProductDocType> = {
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
      minLength: 1,
      maxLength: 200
    },
    description: {
      type: 'string',
      maxLength: 5000
    },
    price: {
      type: 'number',
      minimum: 0,
      multipleOf: 0.01 // 小数点2桁まで
    },
    currency: {
      type: 'string',
      enum: ['JPY', 'USD', 'EUR']
    },
    stock: {
      type: 'number',
      minimum: 0,
      multipleOf: 1 // 整数のみ
    },
    categories: {
      type: 'array',
      items: {
        type: 'string',
        maxLength: 50
      },
      minItems: 1,
      maxItems: 5
    },
    tags: {
      type: 'array',
      items: {
        type: 'string',
        maxLength: 30
      },
      maxItems: 10,
      uniqueItems: true
    },
    images: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          url: {
            type: 'string',
            format: 'uri'
          },
          alt: {
            type: 'string',
            maxLength: 200
          }
        },
        required: ['url', 'alt']
      },
      maxItems: 10
    },
    specs: {
      type: 'object',
      properties: {
        weight: {
          type: 'number',
          minimum: 0
        },
        dimensions: {
          type: 'object',
          properties: {
            width: { type: 'number', minimum: 0 },
            height: { type: 'number', minimum: 0 },
            depth: { type: 'number', minimum: 0 }
          },
          required: ['width', 'height', 'depth']
        }
      }
    },
    status: {
      type: 'string',
      enum: ['draft', 'published', 'archived']
    },
    createdAt: {
      type: 'number',
      minimum: 0
    },
    updatedAt: {
      type: 'number',
      minimum: 0
    }
  },
  required: [
    'id',
    'name',
    'description',
    'price',
    'currency',
    'stock',
    'categories',
    'status',
    'createdAt',
    'updatedAt'
  ],
  indexes: [
    'name',
    'price',
    ['status', 'createdAt'],
    'categories' // 配列フィールドのインデックス
  ]
};
```

---

## ステップ 2: カスタムバリデーション

### バリデーション関数の追加

```typescript
// src/validators/product.validator.ts
export function validateProduct(product: any): void {
  // ビジネスルールのバリデーション

  // 1. 公開状態の商品は在庫必須
  if (product.status === 'published' && product.stock === 0) {
    throw new Error('公開状態の商品には在庫が必要です');
  }

  // 2. 画像が必須
  if (product.status === 'published' && (!product.images || product.images.length === 0)) {
    throw new Error('公開状態の商品には最低1つの画像が必要です');
  }

  // 3. 価格の妥当性
  if (product.price < 0) {
    throw new Error('価格は0以上である必要があります');
  }

  // 4. タグの重複チェック
  if (product.tags && new Set(product.tags).size !== product.tags.length) {
    throw new Error('タグに重複があります');
  }

  // 5. カテゴリの検証
  const validCategories = ['electronics', 'clothing', 'food', 'books', 'toys'];
  for (const category of product.categories) {
    if (!validCategories.includes(category)) {
      throw new Error(`無効なカテゴリ: ${category}`);
    }
  }
}
```

### スキーマに統合

```typescript
export const productSchema: RxJsonSchema<ProductDocType> = {
  // ...既存の定義...

  // カスタムバリデーターを追加
  validate: validateProduct
};
```

---

## ステップ 3: データベースとコレクションの作成

### src/database.ts

```typescript
import { createRxDatabase, addRxPlugin } from 'rxdb';
import { getRxStorageDexie } from 'rxdb/plugins/storage-dexie';
import { RxDBDevModePlugin } from 'rxdb/plugins/dev-mode';
import { productSchema } from './schemas/product.schema';
import type { RxDatabase, RxCollection } from 'rxdb';
import type { ProductDocType } from './schemas/product.schema';

if (import.meta.env.DEV) {
  addRxPlugin(RxDBDevModePlugin);
}

export type ProductCollection = RxCollection<ProductDocType>;

export interface MyDatabase {
  products: ProductCollection;
}

let dbInstance: RxDatabase<MyDatabase> | null = null;

export async function getDatabase(): Promise<RxDatabase<MyDatabase>> {
  if (dbInstance) {
    return dbInstance;
  }

  const db = await createRxDatabase<MyDatabase>({
    name: 'productdb',
    storage: getRxStorageDexie(),
    eventReduce: true
  });

  await db.addCollections({
    products: {
      schema: productSchema
    }
  });

  dbInstance = db;
  return db;
}
```

---

## ステップ 4: バリデーションのテスト

### src/test-validation.ts

```typescript
import { getDatabase } from './database';
import type { ProductDocType } from './schemas/product.schema';

// テストデータ
const validProduct: ProductDocType = {
  id: 'prod_001',
  name: 'ノートPC',
  description: '高性能ノートパソコン',
  price: 129800,
  currency: 'JPY',
  stock: 10,
  categories: ['electronics'],
  tags: ['laptop', 'computer', 'work'],
  images: [
    {
      url: 'https://example.com/image1.jpg',
      alt: 'ノートPC 正面'
    }
  ],
  specs: {
    weight: 1.2,
    dimensions: {
      width: 30,
      height: 2,
      depth: 21
    }
  },
  status: 'published',
  createdAt: Date.now(),
  updatedAt: Date.now()
};

async function testValidation() {
  const db = await getDatabase();

  console.log('=== バリデーションテスト開始 ===\n');

  // テスト 1: 正常なデータ
  try {
    console.log('✓ テスト 1: 正常なデータの挿入');
    await db.products.insert(validProduct);
    console.log('  → 成功\n');
  } catch (error) {
    console.error('  → 失敗:', error);
  }

  // テスト 2: 必須フィールド不足
  try {
    console.log('✗ テスト 2: 必須フィールド不足（name なし）');
    await db.products.insert({
      ...validProduct,
      id: 'prod_002',
      name: undefined as any
    });
    console.log('  → バリデーションが機能していません！\n');
  } catch (error) {
    console.log('  → 期待通りエラー:', (error as Error).message, '\n');
  }

  // テスト 3: 型の不一致
  try {
    console.log('✗ テスト 3: 型の不一致（price が文字列）');
    await db.products.insert({
      ...validProduct,
      id: 'prod_003',
      price: '99999' as any
    });
    console.log('  → バリデーションが機能していません！\n');
  } catch (error) {
    console.log('  → 期待通りエラー:', (error as Error).message, '\n');
  }

  // テスト 4: Enum 制約違反
  try {
    console.log('✗ テスト 4: Enum 制約違反（無効な status）');
    await db.products.insert({
      ...validProduct,
      id: 'prod_004',
      status: 'invalid' as any
    });
    console.log('  → バリデーションが機能していません！\n');
  } catch (error) {
    console.log('  → 期待通りエラー:', (error as Error).message, '\n');
  }

  // テスト 5: カスタムバリデーション（在庫0で公開）
  try {
    console.log('✗ テスト 5: カスタムバリデーション（在庫0で公開）');
    await db.products.insert({
      ...validProduct,
      id: 'prod_005',
      stock: 0,
      status: 'published'
    });
    console.log('  → バリデーションが機能していません！\n');
  } catch (error) {
    console.log('  → 期待通りエラー:', (error as Error).message, '\n');
  }

  // テスト 6: 配列の最大数超過
  try {
    console.log('✗ テスト 6: タグ数制限超過（11個）');
    await db.products.insert({
      ...validProduct,
      id: 'prod_006',
      tags: Array.from({ length: 11 }, (_, i) => `tag${i}`)
    });
    console.log('  → バリデーションが機能していません！\n');
  } catch (error) {
    console.log('  → 期待通りエラー:', (error as Error).message, '\n');
  }

  // テスト 7: ネストされたオブジェクトのバリデーション
  try {
    console.log('✗ テスト 7: 寸法の負の値');
    await db.products.insert({
      ...validProduct,
      id: 'prod_007',
      specs: {
        dimensions: {
          width: -10,
          height: 20,
          depth: 30
        }
      }
    });
    console.log('  → バリデーションが機能していません！\n');
  } catch (error) {
    console.log('  → 期待通りエラー:', (error as Error).message, '\n');
  }

  console.log('=== バリデーションテスト完了 ===');
}

// 実行
testValidation().catch(console.error);
```

---

## ステップ 5: スキーママイグレーション

### バージョン 1 への移行

```typescript
// src/schemas/product.schema.v1.ts
export interface ProductDocTypeV1 {
  id: string;
  name: string;
  description: string;
  price: number;
  currency: 'JPY' | 'USD' | 'EUR';
  stock: number;
  categories: string[];
  tags: string[];
  images: {
    url: string;
    alt: string;
    isPrimary?: boolean; // 新規追加
  }[];
  specs: {
    weight?: number;
    dimensions?: {
      width: number;
      height: number;
      depth: number;
      unit: string; // 新規追加
    };
  };
  status: 'draft' | 'published' | 'archived';
  rating?: number; // 新規追加
  reviewCount?: number; // 新規追加
  createdAt: number;
  updatedAt: number;
}

export const productSchemaV1: RxJsonSchema<ProductDocTypeV1> = {
  version: 1, // バージョンアップ
  primaryKey: 'id',
  type: 'object',
  properties: {
    // ...既存のプロパティ...

    // images に isPrimary を追加
    images: {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          url: { type: 'string', format: 'uri' },
          alt: { type: 'string', maxLength: 200 },
          isPrimary: { type: 'boolean' } // 追加
        },
        required: ['url', 'alt']
      }
    },

    // dimensions に unit を追加
    specs: {
      type: 'object',
      properties: {
        weight: { type: 'number', minimum: 0 },
        dimensions: {
          type: 'object',
          properties: {
            width: { type: 'number', minimum: 0 },
            height: { type: 'number', minimum: 0 },
            depth: { type: 'number', minimum: 0 },
            unit: { type: 'string', enum: ['cm', 'inch'] } // 追加
          },
          required: ['width', 'height', 'depth', 'unit']
        }
      }
    },

    // 評価関連を追加
    rating: {
      type: 'number',
      minimum: 0,
      maximum: 5
    },
    reviewCount: {
      type: 'number',
      minimum: 0
    }

    // ...残りのプロパティ...
  }
};
```

### マイグレーション戦略

```typescript
// src/database.ts に追加
import { productSchemaV1 } from './schemas/product.schema.v1';

await db.addCollections({
  products: {
    schema: productSchemaV1,
    migrationStrategies: {
      // v0 から v1 への移行
      1: (oldDoc: any) => {
        console.log('マイグレーション実行:', oldDoc.id);

        // images に isPrimary を追加（最初の画像を主画像に）
        if (oldDoc.images && oldDoc.images.length > 0) {
          oldDoc.images = oldDoc.images.map((img: any, index: number) => ({
            ...img,
            isPrimary: index === 0
          }));
        }

        // dimensions に unit を追加（デフォルトは cm）
        if (oldDoc.specs?.dimensions) {
          oldDoc.specs.dimensions.unit = 'cm';
        }

        // 評価情報を初期化
        oldDoc.rating = 0;
        oldDoc.reviewCount = 0;

        return oldDoc;
      }
    }
  }
});
```

---

## ステップ 6: 実践的な UI の構築

### index.html

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>商品管理システム</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; padding: 20px; background: #f5f5f5; }
    .container { max-width: 1200px; margin: 0 auto; }
    h1 { margin-bottom: 20px; color: #333; }

    .form-section {
      background: white;
      padding: 20px;
      border-radius: 8px;
      margin-bottom: 20px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    .form-group {
      margin-bottom: 15px;
    }

    label {
      display: block;
      margin-bottom: 5px;
      font-weight: bold;
      color: #555;
    }

    input, textarea, select {
      width: 100%;
      padding: 8px;
      border: 1px solid #ddd;
      border-radius: 4px;
      font-size: 14px;
    }

    textarea {
      min-height: 80px;
      resize: vertical;
    }

    button {
      background: #4CAF50;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-size: 14px;
    }

    button:hover {
      background: #45a049;
    }

    .error {
      color: red;
      margin-top: 10px;
      padding: 10px;
      background: #ffebee;
      border-radius: 4px;
    }

    .success {
      color: green;
      margin-top: 10px;
      padding: 10px;
      background: #e8f5e9;
      border-radius: 4px;
    }

    .product-list {
      background: white;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    .product-item {
      border-bottom: 1px solid #eee;
      padding: 15px 0;
    }

    .product-item:last-child {
      border-bottom: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>商品管理システム</h1>

    <div class="form-section">
      <h2>商品登録</h2>
      <form id="productForm">
        <div class="form-group">
          <label>商品名 *</label>
          <input type="text" name="name" required>
        </div>

        <div class="form-group">
          <label>説明 *</label>
          <textarea name="description" required></textarea>
        </div>

        <div class="form-group">
          <label>価格 *</label>
          <input type="number" name="price" step="0.01" min="0" required>
        </div>

        <div class="form-group">
          <label>通貨 *</label>
          <select name="currency" required>
            <option value="JPY">JPY (円)</option>
            <option value="USD">USD (ドル)</option>
            <option value="EUR">EUR (ユーロ)</option>
          </select>
        </div>

        <div class="form-group">
          <label>在庫数 *</label>
          <input type="number" name="stock" min="0" required>
        </div>

        <div class="form-group">
          <label>カテゴリ * (カンマ区切り)</label>
          <input type="text" name="categories" placeholder="electronics, gadgets" required>
        </div>

        <div class="form-group">
          <label>タグ (カンマ区切り)</label>
          <input type="text" name="tags" placeholder="new, featured, sale">
        </div>

        <div class="form-group">
          <label>ステータス *</label>
          <select name="status" required>
            <option value="draft">下書き</option>
            <option value="published">公開</option>
            <option value="archived">アーカイブ</option>
          </select>
        </div>

        <button type="submit">商品を登録</button>
      </form>

      <div id="formMessage"></div>
    </div>

    <div class="product-list">
      <h2>商品一覧</h2>
      <div id="productList"></div>
    </div>
  </div>

  <script type="module" src="/src/index.ts"></script>
</body>
</html>
```

### src/index.ts

```typescript
import { getDatabase } from './database';
import type { ProductDocType } from './schemas/product.schema';

const form = document.getElementById('productForm') as HTMLFormElement;
const messageDiv = document.getElementById('formMessage')!;
const productListDiv = document.getElementById('productList')!;

// フォーム送信
form.addEventListener('submit', async (e) => {
  e.preventDefault();
  messageDiv.innerHTML = '';

  try {
    const formData = new FormData(form);
    const db = await getDatabase();

    const product: ProductDocType = {
      id: `prod_${Date.now()}`,
      name: formData.get('name') as string,
      description: formData.get('description') as string,
      price: parseFloat(formData.get('price') as string),
      currency: formData.get('currency') as any,
      stock: parseInt(formData.get('stock') as string),
      categories: (formData.get('categories') as string).split(',').map(s => s.trim()),
      tags: (formData.get('tags') as string).split(',').map(s => s.trim()).filter(Boolean),
      images: [], // 簡略化のため空配列
      specs: {},
      status: formData.get('status') as any,
      createdAt: Date.now(),
      updatedAt: Date.now()
    };

    await db.products.insert(product);

    messageDiv.innerHTML = '<div class="success">商品を登録しました</div>';
    form.reset();
  } catch (error) {
    messageDiv.innerHTML = `<div class="error">エラー: ${(error as Error).message}</div>`;
  }
});

// リアルタイム表示
(async () => {
  const db = await getDatabase();

  db.products.find({
    sort: [{ createdAt: 'desc' }]
  }).$.subscribe(products => {
    if (products.length === 0) {
      productListDiv.innerHTML = '<p>商品がありません</p>';
      return;
    }

    productListDiv.innerHTML = products.map(p => `
      <div class="product-item">
        <h3>${p.name}</h3>
        <p>${p.description}</p>
        <p><strong>価格:</strong> ${p.price.toLocaleString()} ${p.currency}</p>
        <p><strong>在庫:</strong> ${p.stock}</p>
        <p><strong>カテゴリ:</strong> ${p.categories.join(', ')}</p>
        <p><strong>ステータス:</strong> ${p.status}</p>
      </div>
    `).join('');
  });
})();
```

---

## まとめ

このハンズオンで学んだこと：

- ✅ JSON Schema による厳密な型定義
- ✅ カスタムバリデーションの実装
- ✅ スキーママイグレーション
- ✅ 実践的なフォームバリデーション

---

[📚 目次に戻る](../../../README.md) | [⬅️ 前](01-getting-started.md) | [次へ ➡️](03-queries-reactive.md)
