# ハンズオン実務 2: オフライン対応 EC サイト

## プロジェクト概要

オフラインでも動作するショッピングカート機能を持つ E コマースアプリケーションを構築します。

**所要時間**: 6-8時間
**難易度**: 上級

---

## 機能要件

### コア機能
- ✅ 商品カタログ表示
- ✅ カート管理
- ✅ 在庫管理
- ✅ 注文処理
- ✅ オフライン対応

### 高度な機能
- ✅ 楽観的 UI 更新
- ✅ 競合解決
- ✅ 画像キャッシング
- ✅ 同期ステータス表示

---

## データモデル

```typescript
// Product（商品）
export interface ProductDocument {
  id: string;
  name: string;
  description: string;
  price: number;
  currency: string;
  stock: number;
  images: string[];
  category: string;
  tags: string[];
  rating: number;
  reviewCount: number;
  updatedAt: number;
}

// CartItem（カート商品）
export interface CartItemDocument {
  id: string;
  productId: string;
  quantity: number;
  price: number; // 購入時の価格を保存
  addedAt: number;
}

// Order（注文）
export interface OrderDocument {
  id: string;
  items: OrderItem[];
  totalAmount: number;
  status: 'pending' | 'confirmed' | 'shipped' | 'delivered';
  createdAt: number;
  syncedAt?: number;
}

interface OrderItem {
  productId: string;
  productName: string;
  quantity: number;
  price: number;
}
```

---

## カートサービス実装

```typescript
// services/cartService.ts
export class CartService {
  constructor(
    private cartCollection: RxCollection<CartItemDocument>,
    private productCollection: RxCollection<ProductDocument>
  ) {}

  // カートに追加
  async addToCart(productId: string, quantity: number = 1) {
    const product = await this.productCollection.findOne(productId).exec();

    if (!product) {
      throw new Error('商品が見つかりません');
    }

    if (product.stock < quantity) {
      throw new Error('在庫が不足しています');
    }

    // 既存のカートアイテムを確認
    const existingItem = await this.cartCollection.findOne({
      selector: { productId }
    }).exec();

    if (existingItem) {
      // 数量を更新
      await existingItem.incrementalUpdate({
        quantity: existingItem.quantity + quantity
      });
    } else {
      // 新規追加
      await this.cartCollection.insert({
        id: `cart_${Date.now()}`,
        productId,
        quantity,
        price: product.price,
        addedAt: Date.now()
      });
    }
  }

  // カート合計金額
  getCartTotal() {
    return this.cartCollection.find()
      .$.pipe(
        map(items => items.reduce((sum, item) => sum + (item.price * item.quantity), 0))
      );
  }

  // チェックアウト
  async checkout(orderCollection: RxCollection<OrderDocument>) {
    const cartItems = await this.cartCollection.find().exec();

    if (cartItems.length === 0) {
      throw new Error('カートが空です');
    }

    // 在庫確認
    for (const item of cartItems) {
      const product = await this.productCollection.findOne(item.productId).exec();
      if (!product || product.stock < item.quantity) {
        throw new Error(`${product?.name || '商品'}の在庫が不足しています`);
      }
    }

    // 注文作成
    const order: OrderDocument = {
      id: `order_${Date.now()}`,
      items: await Promise.all(
        cartItems.map(async item => {
          const product = await this.productCollection.findOne(item.productId).exec();
          return {
            productId: item.productId,
            productName: product!.name,
            quantity: item.quantity,
            price: item.price
          };
        })
      ),
      totalAmount: cartItems.reduce((sum, item) => sum + (item.price * item.quantity), 0),
      status: 'pending',
      createdAt: Date.now()
    };

    await orderCollection.insert(order);

    // 在庫を減らす
    for (const item of cartItems) {
      const product = await this.productCollection.findOne(item.productId).exec();
      await product!.incrementalUpdate({
        stock: product!.stock - item.quantity
      });
    }

    // カートをクリア
    await this.clearCart();

    return order;
  }

  // カートをクリア
  async clearCart() {
    const items = await this.cartCollection.find().exec();
    await Promise.all(items.map(item => item.remove()));
  }
}
```

---

## オフライン対応戦略

### 楽観的 UI 更新

```typescript
// 即座に UI を更新し、バックグラウンドで同期
async function optimisticAddToCart(productId: string, quantity: number) {
  // 1. まずローカルに追加（即座に UI 更新）
  await cartService.addToCart(productId, quantity);

  // 2. バックグラウンドで同期
  try {
    await syncWithServer();
  } catch (error) {
    // エラーは静かに処理（後で再試行）
    console.error('同期エラー:', error);
  }
}
```

### 同期ステータス表示

```typescript
// components/SyncStatus.tsx
export function SyncStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  const [isSyncing, setIsSyncing] = useState(false);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return (
    <div className={`sync-status ${isOnline ? 'online' : 'offline'}`}>
      {isSyncing && <span>同期中...</span>}
      {!isOnline && <span>オフライン</span>}
      {isOnline && !isSyncing && <span>オンライン</span>}
    </div>
  );
}
```

---

## 画像キャッシング

```typescript
// utils/imageCache.ts
export class ImageCache {
  private cache = new Map<string, Blob>();

  async getImage(url: string): Promise<string> {
    // キャッシュチェック
    if (this.cache.has(url)) {
      return URL.createObjectURL(this.cache.get(url)!);
    }

    // ダウンロード
    try {
      const response = await fetch(url);
      const blob = await response.blob();
      this.cache.set(url, blob);
      return URL.createObjectURL(blob);
    } catch (error) {
      // オフライン時はプレースホルダー
      return '/placeholder.png';
    }
  }
}
```

---

## まとめ

- ✅ オフライン対応ショッピングカート
- ✅ 楽観的 UI 更新
- ✅ 在庫管理
- ✅ 注文処理

---

[📚 目次に戻る](../../../README.md) | [⬅️ 前](01-task-manager-app.md) | [次へ ➡️](03-realtime-collaboration.md)
