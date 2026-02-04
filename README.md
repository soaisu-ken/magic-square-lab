# magic-square-lab

# 4×4 Magic Square Discovery Lab

An interactive web application for discovering, analyzing, and classifying 4×4 magic squares with advanced mathematical analysis.

![Magic Square Discovery Lab](https://img.shields.io/badge/magic_squares-7040-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)
![License](https://img.shields.io/badge/license-MIT-orange)

## 🎯 Overview

This application allows users to explore the fascinating world of 4×4 magic squares through an interactive interface. It features:

- **Complete Database**: All 7,040 possible 4×4 magic squares
- **Advanced Classification**: Uses APD (Alternating Power Difference) theory and matrix analysis
- **Real-time Analysis**: Instant classification and mathematical property calculation
- **Beautiful UI**: Game-like rarity system with stunning visual effects

## ✨ Features

### Input Methods
- **Manual Input**: Click number palette (1-16) to fill cells
- **Copy & Paste**: Paste 4×4 data directly from Excel or spreadsheets
- **Duplicate Prevention**: Automatic validation and visual feedback

### Magic Square Classification

The app classifies magic squares into the following categories:

| Rank | Class | Count | Cosmic Probability |
|------|-------|-------|-------------------|
| **UR** | Ultra Pan-Magic | 64 | ~1 in 330 billion |
| **SSR** | D4-Invariant Ultra | 64 | ~1 in 330 billion |
| **SR** | Ultra Magic | 64 | ~1 in 330 billion |
| **SR** | Infinite Alternating | 128 | ~1 in 160 billion |
| **R** | Pan-Magic | 320 | ~1 in 65 billion |
| **N** | Regular Magic | 6,400 | ~1 in 3.3 billion |

**Total**: 7,040 magic squares out of 16! ≈ 2.09×10¹³ possible arrangements

### Advanced Analysis

1. **Line Sums**: All 16 lines (4 rows + 4 columns + 8 pan-diagonals)
2. **Matrix Properties**: Trace, rank, determinant, eigenvalues
3. **Power Sum Analysis**: 1st, 2nd, and 3rd power sums across all lines
4. **Visual Explanation**: Interactive visualization of pan-diagonals

## 🔬 Mathematical Concepts

### Ultra-Magic Squares
A magic square A is **ultra-magic** if:
```
A³ = 9826·J
```
where J is a 4×4 matrix of all ones, and 9826 = 34³/4.

### Pan-Magic Squares
A magic square where all **pan-diagonals** (wrapped diagonals in a toroidal structure) sum to 34, in addition to regular rows, columns, and diagonals.

### Infinite Alternating Magic Squares
Magic squares where the **Alternating Power Difference (APD)** equals zero for all power degrees:
```
APD_m(A) = Σ sgn(σ) · f(σ)^m = 0  (∀m ≥ 1)
```
This represents the ultimate algebraic balance between even and odd permutations.

**Important**: Pan-magic and infinite alternating properties are mutually exclusive.

## 📁 Project Structure
```
.
├── README.md
├── README_ja.md
├── generate_final_html.py          # HTML generator (Google Colab compatible)
├── verify_and_correct_magic_squares.py  # Database verification tool
├── 7040_magic_squares_final.csv    # Complete magic square database
├── magic_square_final.html         # Standalone web application
└── docs/
    └── images/                     # Screenshots and diagrams
```

## 🚀 Quick Start

### Option 1: Use Pre-built HTML (Recommended)

1. Download `magic_square_final.html`
2. Open it in any modern web browser
3. Start exploring magic squares!

### Option 2: Generate from Source

#### Requirements
- Python 3.8+
- Required packages: `csv`, `json`, `math.js` (loaded via CDN in HTML)

#### Steps

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/magic-square-lab.git
cd magic-square-lab
```

2. **Generate HTML**
```bash
python generate_final_html.py
```

3. **Open the generated HTML**
```bash
# The file magic_square_final.html will be created
# Open it in your browser
```

### Option 3: Run in Google Colab

1. Upload `generate_final_html.py` and `7040_magic_squares_final.csv` to Google Colab
2. Run the Python script
3. Download the generated HTML file

## 📊 Database Verification

To verify or regenerate the magic square database:
```bash
python verify_and_correct_magic_squares.py
```

This script:
- Validates all 7,040 magic squares
- Calculates APD (Alternating Power Difference) for each
- Verifies ultra-magic properties using matrix operations
- Checks pan-diagonal sums
- Generates a corrected CSV file

## 🎮 How to Use

### Manual Input
1. Click cells in the 4×4 grid
2. Select numbers from the palette (1-16)
3. Click "🔍 解析開始 (Analyze)" when all 16 cells are filled

### Copy & Paste
1. Create a 4×4 table in Excel or similar
2. Copy the range (Ctrl+C / Cmd+C)
3. Click the top-left cell in the app
4. Paste (Ctrl+V / Cmd+V)

### Explore Results
- View rarity ranking and cosmic probability
- Check all line sums (16 lines total)
- Examine matrix properties (eigenvalues, determinant, etc.)
- Analyze power sum patterns

## 📱 Browser Compatibility

- ✅ Chrome (Desktop/Mobile)
- ✅ Firefox (Desktop/Mobile)
- ✅ Safari (Desktop/iOS)
- ✅ Edge
- ⚠️ Paste function works best on desktop browsers

## 🧮 Mathematical Background

### D₄ Dihedral Group
The 8 transformations (4 rotations + 4 reflections) applied to each of the 880 base forms yield all 7,040 magic squares.

### APD Theory
The **Alternating Power Difference** is defined as:
```
APD_m(f) = Σ_{σ∈S_n} sgn(σ) · f(σ)^m
```

Where:
- S_n is the symmetric group
- sgn(σ) is the sign of permutation σ
- f(σ) = Σ A_{i,σ(i)} (sum along permutation σ)

**Infinite alternating magic squares** have APD_m = 0 for all m ≥ 1.

## 📚 References

- Frénicle, B. (1693). *Des quarrez ou tables magiques*
- Andrews, W. S. (1917). *Magic Squares and Cubes*
- APD Theory: Original research on algebraic invariants of magic squares

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Areas for Contribution
- Additional magic square properties analysis
- Performance optimization
- Visualization improvements
- Documentation enhancements
- Test coverage

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Math.js library for matrix calculations
- The mathematical community for magic square research
- All contributors and testers

## 📧 Contact

For questions, suggestions, or bug reports, please open an issue on GitHub.

---

**Note**: Finding a magic square by random input has a probability of ~1 in 3 billion. If you succeed, consider buying a lottery ticket! 🎰

------------------------------------------------
日本語版
# 4×4魔方陣探索ラボ

高度な数学的解析機能を備えた、4×4魔方陣の発見・解析・分類のためのインタラクティブWebアプリケーション

![Magic Square Discovery Lab](https://img.shields.io/badge/magic_squares-7040-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)
![License](https://img.shields.io/badge/license-MIT-orange)

## 🎯 概要

このアプリケーションは、インタラクティブなインターフェースを通じて、4×4魔方陣の魅力的な世界を探索できます。主な特徴：

- **完全なデータベース**: 全7,040種類の4×4魔方陣を収録
- **高度な分類**: APD（交代べき差）理論と行列解析を使用
- **リアルタイム解析**: 即座に分類と数学的性質を計算
- **美しいUI**: ゲーム風のレアリティシステムと美麗なビジュアルエフェクト

## ✨ 機能

### 入力方法
- **手動入力**: 数字パレット（1-16）をクリックしてセルを埋める
- **コピー＆ペースト**: Excelやスプレッドシートからデータをそのままペースト
- **重複防止**: 自動検証とビジュアルフィードバック

### 魔方陣の分類

アプリは魔方陣を以下のカテゴリに分類します：

| ランク | クラス | 個数 | 全宇宙確率 |
|--------|--------|------|------------|
| **UR** | ウルトラ完全魔方陣 | 64 | 約3300億分の1 |
| **SSR** | D4不変ウルトラ魔方陣 | 64 | 約3300億分の1 |
| **SR** | ウルトラ魔方陣 | 64 | 約3300億分の1 |
| **SR** | 無限交代魔方陣 | 128 | 約1600億分の1 |
| **R** | 完全魔方陣 | 320 | 約650億分の1 |
| **N** | 通常の魔方陣 | 6,400 | 約33億分の1 |

**合計**: 16! ≈ 2.09×10¹³通りの配置のうち7,040個が魔方陣

### 高度な解析機能

1. **ラインの和**: 全16本（行4本+列4本+汎対角線8本）
2. **行列特性**: トレース、ランク、行列式、固有値
3. **累乗和解析**: 全ラインの1乗和、2乗和、3乗和
4. **視覚的説明**: 汎対角線のインタラクティブな可視化

## 🔬 数学的概念

### ウルトラ魔方陣
魔方陣Aが**ウルトラ魔方陣**であるとは、以下を満たすこと：
```
A³ = 9826·J
```
ここで、Jは全要素が1の4×4行列、9826 = 34³/4

### 完全魔方陣
通常の行・列・対角線に加えて、すべての**汎対角線**（トーラス構造における回り込み対角線）の和も34になる魔方陣。

### 無限交代魔方陣
すべてのべき乗次数mにおいて**交代べき差（APD）**がゼロとなる魔方陣：
```
APD_m(A) = Σ sgn(σ) · f(σ)^m = 0  (∀m ≥ 1)
```
これは偶置換と奇置換の間の究極の代数的均衡を表します。

**重要**: 完全魔方陣と無限交代魔方陣の性質は両立しません。

## 📁 プロジェクト構成
```
.
├── README.md                       # 英語版README
├── README_ja.md                    # 日本語版README
├── generate_final_html.py          # HTMLジェネレーター（Google Colab対応）
├── verify_and_correct_magic_squares.py  # データベース検証ツール
├── 7040_magic_squares_final.csv    # 完全な魔方陣データベース
├── magic_square_final.html         # スタンドアロンWebアプリケーション
└── docs/
    └── images/                     # スクリーンショットと図
```

## 🚀 クイックスタート

### オプション1: ビルド済みHTMLを使用（推奨）

1. `magic_square_final.html`をダウンロード
2. モダンなWebブラウザで開く
3. 魔方陣探索を始める！

### オプション2: ソースから生成

#### 要件
- Python 3.8+
- 必要なパッケージ: `csv`, `json`, `math.js`（HTMLでCDN経由で読み込み）

#### 手順

1. **リポジトリをクローン**
```bash
git clone https://github.com/yourusername/magic-square-lab.git
cd magic-square-lab
```

2. **HTMLを生成**
```bash
python generate_final_html.py
```

3. **生成されたHTMLを開く**
```bash
# magic_square_final.html が作成されます
# ブラウザで開いてください
```

### オプション3: Google Colabで実行

1. `generate_final_html.py`と`7040_magic_squares_final.csv`をGoogle Colabにアップロード
2. Pythonスクリプトを実行
3. 生成されたHTMLファイルをダウンロード

## 📊 データベース検証

魔方陣データベースを検証または再生成するには：
```bash
python verify_and_correct_magic_squares.py
```

このスクリプトは：
- 全7,040個の魔方陣を検証
- 各魔方陣のAPD（交代べき差）を計算
- 行列演算を使用してウルトラ魔方陣特性を検証
- 汎対角線の和をチェック
- 修正されたCSVファイルを生成

## 🎮 使い方

### 手動入力
1. 4×4グリッドのセルをクリック
2. パレットから数字（1-16）を選択
3. 16個すべてのセルが埋まったら「🔍 解析開始」をクリック

### コピー＆ペースト
1. Excelなどで4×4の表を作成
2. 範囲をコピー（Ctrl+C / Cmd+C）
3. アプリの左上のセルをクリック
4. ペースト（Ctrl+V / Cmd+V）

### 結果を探索
- レアリティランクと宇宙的確率を表示
- すべてのラインの和をチェック（全16本）
- 行列特性を調査（固有値、行列式など）
- 累乗和パターンを解析

## 📱 ブラウザ互換性

- ✅ Chrome（デスクトップ/モバイル）
- ✅ Firefox（デスクトップ/モバイル）
- ✅ Safari（デスクトップ/iOS）
- ✅ Edge
- ⚠️ ペースト機能はデスクトップブラウザで最適に動作

## 🧮 数学的背景

### D₄二面体群
880個の基本形に8つの変換（4回転+4反転）を適用することで、全7,040個の魔方陣が得られます。

### APD理論
**交代べき差**は以下のように定義されます：
```
APD_m(f) = Σ_{σ∈S_n} sgn(σ) · f(σ)^m
```

ここで：
- S_n は対称群
- sgn(σ) は置換σの符号
- f(σ) = Σ A_{i,σ(i)} （置換σに沿った和）

**無限交代魔方陣**は、すべてのm ≥ 1に対してAPD_m = 0となります。

## 📚 参考文献

- Frénicle, B. (1693). *Des quarrez ou tables magiques*
- Andrews, W. S. (1917). *Magic Squares and Cubes*
- APD理論: 魔方陣の代数的不変量に関する独自研究

## 🤝 貢献

貢献を歓迎します！お気軽にPull Requestを送ってください。

### 貢献できる分野
- 追加の魔方陣特性解析
- パフォーマンス最適化
- 可視化の改善
- ドキュメントの充実
- テストカバレッジ

## 📄 ライセンス

このプロジェクトはMITライセンスの下でライセンスされています - 詳細はLICENSEファイルを参照してください。

## 🙏 謝辞

- 行列計算のためのMath.jsライブラリ
- 魔方陣研究のための数学コミュニティ
- すべての貢献者とテスター

## 📧 連絡先

質問、提案、バグレポートについては、GitHubでissueを開いてください。

---

**注意**: ランダム入力で魔方陣を見つける確率は約30億分の1です。成功したら宝くじを買うことをお勧めします！🎰