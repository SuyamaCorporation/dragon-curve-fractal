# 737. Dragon Curve Fractal

カテゴリ: E-visual / トラック: visual

## サマリ
古典 paper folding fractal「ハイウェイ・ドラゴン曲線」を反復 1-16 で可視化。L-system 同等の bit-flip 法による高速生成と HSL グラデーション着色の静的 SPA。

## 機能
- 反復段数 1-16 スライダ（最大 2^16 = 65,536 セグメント）
- 配色 6 種（Violet→Pink / Aqua→Teal / Amber→Crimson / Lime→Cyan / Rainbow Full / Monochrome Glow）
- 位置依存 HSL グラデ着色
- 線幅 0.3-3 px / 回転 0-360°
- 段ごとアニメ（n=1→2→...→現在段数を 350 ms 間隔で再生）
- セグメント数・描画時間表示
- PNG 出力
- localStorage に反復段数・配色を永続化
- キーボード操作（← → で反復段数）

## 使い方
1. 反復段数を 1-16 で変更すると即座に再描画
2. 配色を選んで好みのスタイルへ
3. 「回転」で全体を回転（複数同時表示の試行用）
4. 「段アニメ再生」で n=1 から現在段数まで段階表示
5. PNG ボタンで画像ファイル出力

## アルゴリズム
- bit-flip 法（公知・反復ペーパー折り）: i 番目のセグメントの後の回転方向は (i+1) の二進表現で最下位 1 ビットの直前のビットで決まる
- 等価 L-system 定義（公知）: 公理 F X、規則 X → X+YF+, Y → −FX−Y、角度 90°
- セグメント数 = 2^n、自己相似次元 = 2（境界次元 ≈ 1.5236）
- 反復ごとに境界ボックスは ~√2 倍に拡大 → 自動フィット

## 注記
- 静的 SPA・外部送信ゼロ・Tailwind CDN のみ
- 古典フラクタル（公知・Heighway 1966・Knuth 解析）のみ使用
- localStorage キー prefix: `app737-dragon-`
