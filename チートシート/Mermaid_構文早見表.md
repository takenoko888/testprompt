# Mermaid 構文早見表

---

## フローチャート（最も頻出）

```mermaid
flowchart TD
    A[開始] --> B{条件分岐}
    B -->|Yes| C[処理A]
    B -->|No| D[処理B]
    C --> E[終了]
    D --> E
```

### ノードの形

| 書式 | 形 | 用途 |
|------|---|------|
| `A[テキスト]` | 四角 | 処理・ステップ |
| `A{テキスト}` | ひし形 | 条件分岐 |
| `A(テキスト)` | 角丸 | 汎用 |
| `A([テキスト])` | スタジアム型 | 開始/終了 |
| `A((テキスト))` | 円 | 接続点 |
| `A[[テキスト]]` | 二重四角 | サブルーチン |
| `A[(テキスト)]` | 円柱 | データベース |
| `A>テキスト]` | 旗型 | 非対称 |

### 矢印の種類

| 書式 | 見た目 | 用途 |
|------|--------|------|
| `-->` | 実線矢印 | 通常フロー |
| `-.->` | 点線矢印 | フィードバック・参照 |
| `==>` | 太線矢印 | 重要なフロー |
| `---` | 実線（矢印なし） | 関連 |
| `-- テキスト -->` | ラベル付き矢印 | 条件・説明 |
| `-->|テキスト|` | ラベル付き矢印（別記法） | 同上 |

### 方向

| 書式 | 方向 |
|------|------|
| `TD` / `TB` | 上→下 |
| `LR` | 左→右 |
| `BT` | 下→上 |
| `RL` | 右→左 |

### サブグラフ（グループ化）

```mermaid
flowchart LR
    subgraph エージェント群
        A[エージェントA]
        B[エージェントB]
    end
    subgraph 統合層
        C[統合モジュール]
    end
    A --> C
    B --> C
```

### スタイル

```mermaid
flowchart TD
    A[重要ノード]:::important --> B[通常ノード]
    classDef important fill:#f96,stroke:#333,stroke-width:2px
    classDef default fill:#bbf,stroke:#333
```

---

## シーケンス図

```mermaid
sequenceDiagram
    participant U as ユーザー
    participant A as エージェントA
    participant B as エージェントB

    U->>A: リクエスト
    activate A
    A->>B: 処理依頼
    activate B
    B-->>A: 結果返却
    deactivate B
    A-->>U: 最終回答
    deactivate A

    Note over A,B: ここに補足説明
    
    alt 条件Aの場合
        A->>U: パターンA
    else 条件Bの場合
        A->>U: パターンB
    end

    loop 毎回実行
        A->>B: 定期チェック
    end
```

### 矢印の種類

| 書式 | 意味 |
|------|------|
| `->>` | 実線（リクエスト） |
| `-->>` | 点線（レスポンス） |
| `-x` | 実線×（失敗） |
| `--x` | 点線×（失敗レスポンス） |

---

## 状態遷移図

```mermaid
stateDiagram-v2
    [*] --> 待機
    待機 --> 処理中: トリガー受信
    処理中 --> 完了: 成功
    処理中 --> エラー: 失敗
    エラー --> 待機: リトライ
    完了 --> [*]
```

---

## クラス図（構造設計に便利）

```mermaid
classDiagram
    class エージェントA {
        +入力: string
        +出力: string
        +処理()
        +検証()
    }
    class エージェントB {
        +入力: string
        +出力: string
        +処理()
    }
    エージェントA --> エージェントB: 依頼
```

---

## ガントチャート（ロードマップ用）

```mermaid
gantt
    title プロジェクト計画
    dateFormat YYYY-MM-DD
    section フェーズ1
    タスクA :a1, 2026-04-01, 30d
    タスクB :after a1, 20d
    section フェーズ2
    タスクC :2026-05-01, 25d
```

---

## 円グラフ

```mermaid
pie title 配点の推定
    "対話ログ" : 30
    "成果物の正確さ" : 25
    "構造的思考" : 25
    "ツール活用" : 15
    "手書き図" : 5
```

---

## HTML埋め込み（スクショ用）

```html
<!DOCTYPE html>
<html><head>
<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
<style>
  body { background: #fff; font-family: sans-serif; padding: 40px; }
  .mermaid { max-width: 900px; margin: 0 auto; }
</style>
</head><body>
<div class="mermaid">
ここにMermaid記法を貼る
</div>
<script>mermaid.initialize({startOnLoad:true});</script>
</body></html>
```
