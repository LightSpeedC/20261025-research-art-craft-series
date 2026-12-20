# PhotoCraft の調査

Photoshop の代替を目指す、Rust 製のオープンソース画像編集アプリ

> 📅 作成: 2026-12-21 / 更新: 2026-12-21

[README へ戻る](../../README.md)

1. [PhotoCraft とは](#1-photocraft-とは)
2. [機能](#2-機能)
3. [PSD 対応と主張の検証](#3-psd-対応と主張の検証)
4. [導入形式と開発の状況](#4-導入形式と開発の状況)
5. [ライセンスと出典](#5-ライセンスと出典)

## 1. PhotoCraft とは

Adobe Photoshop の代替を目指す画像編集アプリ。README は「clean-room の再実装」と述べ、レイヤー・マスク・文字・ベクターと、実際の PSD ファイルを扱うことを主眼に置く。ネイティブ UI は egui。

| 項目 | 内容 |
|---|---|
| リポジトリ | [storytold/photocraft](https://github.com/storytold/photocraft) (2026-12-21 確認: Star 85,288 ・ Fork 14,789 ・ Open issues 6,259。Issue には PR を含む) |
| 作成・最終更新 | 作成 2026-09-30 ・ 最終 push 2026-12-20 (GitHub API) |
| 言語 | Rust (GitHub の言語欄で確認) |
| ライセンス | MIT OR Apache-2.0 (README と、リポジトリ直下の LICENSE-MIT ・ LICENSE-APACHE の両方)。GitHub API の判定も Apache-2.0 を含む |
| 最新リリース | v0.24.6 (2026-12-10)。nightly のプレリリースが頻繁に出る |
| 状態 | README の表記は「early alpha」 |

## 2. 機能

### 編集

- レイヤー: グループ、クリッピングマスク、ピクセル・ベクターのマスク、塗りつぶしレイヤー、調整レイヤー、スマートオブジェクト (スマートフィルター付き)
- 調整レイヤー 16 種 (Curves、Levels、Vibrance、Hue/Saturation、Color Lookup など)。マスクで範囲を限定できる
- レイヤースタイル: Drop Shadow、Glow、Bevel & Emboss、Stroke、各種 Overlay など。文字レイヤーにも使える
- 選択範囲: 羽化・拡張・収縮、選択からマスクやパスへの変換。スマート選択はローカルで動き、クラウドやアカウントを使わない (README の記載)
- 文字とベクター: 文字レイヤーは編集可能なまま保たれる。シェイプレイヤーと Pen ツール群
- 変形: 拡大縮小・回転・傾斜・遠近、Free Transform
- 書き出し: Export As で形式・品質・縮尺を指定。ファイルサイズの概算を表示

### 作りの特徴 (README の記載)

- ドキュメントモデルとコマンドエンジンを先に作り、その上に egui の UI を載せる。レイヤー構造は 24 のクレートに分けて、ビルド時に強制する
- タイルは 256×256 の疎なタイル。取り消しを軽くし、大きな画像も扱えるようにする
- テストは 1,700 件超 (README の記載)

## 3. PSD 対応と主張の検証

README は、PSD を Adobe の公開仕様から書いた独立のクレートだと述べる。レイヤー付き PSD を開いて編集し、保存し直せるとする。

> [!NOTE]
> **未検証の主張。** README は次の数値を挙げるが、この調査では実際に試していない。 (1) psd-tools の試験ファイル 309 件のうち 307 件で、保存し直しても描画が一致する。 (2) 自社の PSD コーパスの形状レイヤー 116 件が、Photoshop のピクセルと一致する。 (3) 「Photoshop と同じ描画」を、Photoshop 自身の合成結果との比較で確かめているとする。

## 4. 導入形式と開発の状況

| OS | 形式 |
|---|---|
| Windows | x64 ・ arm64 の MSI とポータブル zip |
| macOS | Apple silicon ・ Intel ・ universal の DMG。署名・公証済み。CLI は zip |
| Linux | AppImage ・ .deb ・ .rpm ・ tar.gz ・ Flatpak。x86_64 と aarch64 (riscv64 は tar.gz) |
| FreeBSD | 15.1 以上向けのパッケージ |
| Web | WebAssembly 版 |

- **CLI とエージェント連携**: `photocraft-cli` でヘッドレスに開く・編集・保存ができ、フォルダ単位の一括処理もできる。MCP サーバも同梱し、外部の AI エージェントから操作できるとする (README の記載)。
- Launcher からも導入できる ([ArtCraft Launcher の調査](r261025-02-ArtCraft-Launcher.md))。
- インストーラは各 GitHub リリースに付き、`SHA256SUMS.txt` で照合できる。

> [!NOTE]
> **未確認。** 実際のインストールと起動、CLI の動作は、この調査では行っていない。

## 5. ライセンスと出典

- ライセンス: MIT OR Apache-2.0。同梱のフォント・画像などは、それぞれのオープンなライセンスに従う (ATTRIBUTION.md に一覧)。
- ブランドの素材 (ロゴ) は ArtCraft チームの所有で、別のライセンス (`docs/brand/LICENSE-brand.txt`) に従う。コードのライセンスとは別。
- 商標: README は、Adobe の製品名を「互換性のある作業を説明するためだけに使う」と断っている。

### 出典

- [storytold/photocraft](https://github.com/storytold/photocraft) (README・リリース・ライセンス・構成。2026-12-21 確認)

[README へ戻る](../../README.md)
