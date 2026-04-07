# CursorMistDemo

SwiftUI と Metal の **stitchable カラーシェーダー** で、画面全体に漂う**霧（ミスト）**のノイズアニメーションを描画するサンプルです。

## 仕組みの概要

1. **背景**にグラデーションを敷く（`LinearGradient`）。
2. そのビューに **`.mistOverlay()`** を適用し、ピクセルごとに **時間で変化するノイズ**を重ねる。
3. ノイズは Metal で **FBM（フラクタルブラウン運動）**として計算し、なめらかで有機的な「霧の塊」に見せる。

データの流れは次のとおりです。

```mermaid
flowchart LR
    A[LinearGradient] --> B[colorEffect + mistFog シェーダー]
    B --> C[画面上の各ピクセル色]
    D[TimelineView 60fps] --> E[経過時間 time]
    E --> B
```

## 必要環境

- Xcode（プロジェクトは **iOS 26.2** をデプロイメントターゲットに設定）
- `ShaderLibrary` と stitchable シェーダー、`colorEffect` を利用できる **対応 OS / SDK** 上でビルド・実行してください。

## ファイル構成

| ファイル | 役割 |
|----------|------|
| `CursorMistDemo/FogShader.metal` | 霧の見た目を計算する Metal 関数 `mistFog` |
| `CursorMistDemo/MistShaderOverlay.swift` | `TimelineView` で時間を渡し `colorEffect` を適用する `ViewModifier` |
| `CursorMistDemo/ContentView.swift` | グラデーション背景とテキストのレイアウト |

`FogShader.metal` はターゲットの **Compile Sources** に含まれ、ビルド時に `ShaderLibrary` から `mistFog` として Swift から参照されます（Xcode のフォルダ同期グループに含まれていれば自動で拾われます）。

---

## 霧のアニメーションの作り方（解説）

### 1. Metal で「stitchable」カラーシェーダーを定義する

`[[ stitchable ]]` 属性付きの関数は、SwiftUI の `Shader` API から呼び出せます。シグネチャは **位置・現在色・任意の uniform** の形に合わせます。

このプロジェクトでは次のような関数を `FogShader.metal` に定義しています。

- 引数 `position`: 画面上の座標（ピクセル）
- 引数 `currentColor`: シェーダー適用前の色（ここではグラデーションの各ピクセル色）
- 引数 `time`: アニメーション用の経過秒

出力は `half4`（RGBA）で、**元の色と霧色をブレンド**した結果を返します。

### 2. ノイズで「霧の濃さ」を作る

単純な乱数だとザラザラしすぎるため、次の手順で **滑らかな雲状パターン**にしています。

1. **`hash21`**: 2D 座標から疑似乱数（0〜1）を得る。
2. **`vnoise`**: 格子点の値を **smoothstep 風の補間**でつなぎ、値ノイズ（Value Noise）にする。
3. **`fbm`**: 同じノイズを **オクターブ（複数スケール）**で足し合わせる。細かい揺らぎと大きな塊の両方が出て、霧らしく見える。

### 3. 時間で UV を動かす

`mistFog` 内では、画面座標をスケールした `uv` に、**時間に比例するオフセット**を足しています。

- `position * 0.002` でノイズのスケール（ズーム）を調整
- `float2(time * 0.12, time * 0.07)` で **流れる方向と速度**を決定（XY で少しずつ変えると自然）

これにより、同じノイズ関数でも **フレームごとにパターンが移動**し、静止画にならない「漂う霧」になります。

### 4. 濃さと色、ブレンド

ノイズ値 `n` をしきい値付近で **`saturate((n - 0.25) * 2.8)`** のように持ち上げ、霧の**マスク** `mist` を作っています。係数を変えると、霧が出やすさ・コントラストが変わります。

霧の色 `fogColor`（薄い青みがかった白）と、`currentColor` を **`mix`** で混ぜ、不透明度 `a` をかけて重ねています。

### 5. SwiftUI 側：時間の供給と `colorEffect`

`MistShaderOverlay.swift` では次を行っています。

1. **`TimelineView(.animation(minimumInterval: 1.0 / 60.0, ...))`**  
   最大約 60fps でビューを更新し、**経過時間**を取得する。
2. **`startDate` からの `timeIntervalSince`** を `time` としてシェーダーに渡す。
3. **`content.colorEffect(ShaderLibrary.mistFog(.float(time)))`**  
   子ビュー（グラデーション）の各ピクセルに `mistFog` を適用する。

`colorEffect` は **レイヤーの色**をシェーダーで変換するため、グラデーションの上に霧を「重ねる」用途に向いています（レイアウトや形状を変えたい場合は `layerEffect` / `distortionEffect` など別 API を検討します）。

### 6. 画面への適用

`ContentView.swift` では、背景の `LinearGradient` に **`.mistOverlay()`** をチェーンしています。前面のテキストは別レイヤー（`ZStack` の上側）に置くことで、**霧のかかった背景だけ**に効果を限定できます。

---

## 調整のヒント

| 変えたい印象 | 触る場所の例 |
|--------------|----------------|
| 霧の粒の大きさ | `position * 0.002` の係数（小さいほど粒が大きく、大きいほど細かい） |
| 流れる速さ・向き | `time * 0.12`, `time * 0.07` |
| 霧の量・はっきり度 | `saturate((n - 0.25) * 2.8)` の `-0.25` と `2.8` |
| 霧の色 | `fogColor` |
| 全体の強さ | `mist * 0.85` の `0.85` |
| アニメの滑らかさ / 負荷 | `TimelineView` の `minimumInterval` |

---

## ライセンス

リポジトリのライセンスに従ってください（未設定の場合はリポジトリ所有者にご確認ください）。
