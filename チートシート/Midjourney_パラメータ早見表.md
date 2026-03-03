# Midjourney パラメータ早見表

---

## 基本パラメータ

| パラメータ | 書式 | 説明 | よく使う値 |
|-----------|------|------|-----------|
| `--v` | `--v 6.1` | モデルバージョン | `6` `6.1`（最新版を使う） |
| `--ar` | `--ar 16:9` | アスペクト比 | `1:1` `4:3` `16:9` `9:16` `3:2` |
| `--s` | `--s 250` | スタイライズ（芸術性） | `0`=忠実 `100`=デフォ `250`=芸術的 `750`=最大 |
| `--c` | `--c 50` | カオス（多様性） | `0`=安定 `50`=中 `100`=予測不能 |
| `--q` | `--q 1` | 品質（生成時間） | `.25`=速い `1`=標準 `2`=高品質 |
| `--no` | `--no text, blur` | 除外要素 | カンマ区切りで複数指定可 |
| `--seed` | `--seed 12345` | シード値（再現用） | 任意の整数 |

---

## 画像入力パラメータ（i2i / ブレンド）

| パラメータ | 書式 | 説明 | よく使う値 |
|-----------|------|------|-----------|
| `--iw` | `--iw 1.5` | 画像の影響度 | `0.5`=テキスト優先 `1`=デフォ `2`=画像優先 |
| `/blend` | `/blend img1 img2` | 画像合成 | 2〜5枚 |

---

## よく使うスタイル語彙

### 写真系
```
cinematic photography, film grain, bokeh,
golden hour, blue hour, studio lighting,
soft natural light, dramatic shadows,
wide angle lens, 85mm portrait lens,
aerial view, bird's eye view, low angle
```

### 色調
```
warm tones, cool tones, muted colors,
vibrant saturated, pastel, monochrome,
film noir, cross-processed, teal and orange
```

### ジャンル
```
photorealistic, hyperrealistic,
watercolor painting, oil painting,
flat vector illustration, isometric,
anime style, pixel art, sketch, blueprint
```

### 品質ブースター
```
masterpiece, award-winning, professional,
8k uhd, highly detailed, sharp focus
```

---

## プロンプト構造の型

```
[被写体], [環境/場所], [照明], [カメラ/構図],
[スタイル], [色調], [雰囲気]
--ar [比率] --v 6 --s [値]
```

**例**:
```
A cozy mountain cabin coffee shop with wooden interior,
morning sunlight streaming through large windows,
steaming cup of coffee on a rustic table,
warm amber tones, cinematic photography,
inviting and peaceful atmosphere
--ar 16:9 --v 6 --s 200
```

---

## よくある失敗と対策

| 失敗 | 対策 |
|------|------|
| テキストが変になる | テキスト表示が必要 → DALL-E 3 に切り替え |
| 人物の指が多い | `--v 6` 以降を使う / 手を隠す構図にする |
| 色味が違う | `--s 0` でスタイライズを下げる |
| 毎回結果が違いすぎる | `--c 0` でカオスを下げる + `--seed` 固定 |
| 日本語テキストが出ない | 英語プロンプトのみ使用（MJは英語専用） |

---

## /describe（画像→プロンプト逆引き）

```
/describe [画像をアップロード]
→ 4つのプロンプト候補を生成
→ 気に入ったものをベースに修正して使う
```

---

## Inpainting（部分修正）

```
1. 生成した画像を選択
2. Vary (Region) をクリック
3. 修正したい領域を選択
4. 修正内容をプロンプトに記述
5. → 選択領域のみ再生成
```

## Pan / Zoom Out（Outpainting）

```
1. 生成した画像を選択
2. 矢印ボタン ←↑↓→ で方向を選択（Pan）
3. または Zoom Out ボタンで全方向に拡張
```
