# ArtCraft Launcher の調査

Craft App Suite を一括で導入・更新するランチャー。Rust 製・早期アルファ

> 📅 作成: 2026-12-21 / 更新: 2026-12-21

[README へ戻る](../../README.md)

1. [ArtCraft Launcher とは](#1-artcraft-launcher-とは)
2. [導入先と更新](#2-導入先と更新)
3. [配布形式と対応 OS](#3-配布形式と対応-os)
4. [開発と構成](#4-開発と構成)
5. [Craft App Suite の一覧と出典](#5-craft-app-suite-の一覧と出典)

## 1. ArtCraft Launcher とは

Craft App Suite の各アプリを、一つの窓から導入・起動・更新するデスクトップ向けのランチャー。各アプリは OS ごとに別々のリリースを出すため、ランチャーが対象のビルドを選んでインストールする。ネイティブ UI は egui で作られ、Electron や Web ビューを使わない。メニューバーやシステムトレイに常駐できる。

| 項目 | 内容 |
|---|---|
| リポジトリ | [storytold/craft-launcher](https://github.com/storytold/craft-launcher) (2026-12-21 確認: Star 6,192 ・ Fork 1,671 ・ Open issues 1,028) |
| 作成・最終更新 | 作成 2026-10-09 ・ 最終 push 2026-12-19 (GitHub API) |
| 言語 | Rust (GitHub の言語欄で確認)。Web 版は WebAssembly (trunk でビルド) |
| ライセンス | Apache-2.0 (GitHub API の判定)。リポジトリに `LICENSE-APACHE` と `LICENSE-MIT` の両方があり、README は MIT OR Apache-2.0 と書く。ArtCraft 本体と同じく、LICENSE 本文の最終確認は未実施 |
| 版 | 最新リリース v0.21.0 (2026-12-14)。直近は v0.20.6 〜 v0.20.9 (2026-11-30 〜 12-09) |
| 状態 | README の表記は「early alpha」。Issue の報告先は GitHub と Discord |

## 2. 導入先と更新

ランチャーは各アプリを、そのシステムで普通に使われる場所へ入れる。公式の配布パッケージを使うため、ランチャーで入れたアプリと手で入れたアプリは同じになる。手で入れたアプリも検出する。

| OS | 導入先 | 方法 |
|---|---|---|
| macOS | `/Applications/<App>.app` | 署名・公証済みの DMG からコピー |
| Windows | `C:\Program Files\ArtCraft\<App>` | リリースの MSI を Windows Installer で入れる。新規の導入ごとに管理者権限を求められる。利用者単位で入ったアプリはその場所を維持する |
| Linux | `/usr/bin` ・ `/usr/share/applications` | .deb (apt) ・ .rpm (dnf・zypper)。無ければ Flatpak、または `~/Applications` の AppImage |
| Linux (Flatpak 版のランチャー) | ランチャーのサンドボックス内 | ホストに Flatpak が無ければ tarball を展開してサンドボックス内で実行 |
| FreeBSD | `/usr/local` | ネイティブ .pkg。対応する古いリリースは tarball |

- 各ダウンロードは、リリースに載る SHA-256 と照合してから入れる。実行中のアプリは置き換えない。
- 「Update and restart」で、ランチャー自身も新版に更新して開き直せる。
- ログは各 OS のデータフォルダの `logs/artcraft-launcher.log` に書く。直近 2 回分を残す。

## 3. 配布形式と対応 OS

| OS | 形式 | 備考 |
|---|---|---|
| Windows 10・11 | x64 ・ arm64 ・ x86 の MSI と portable zip | MSI は利用者単位で入り、管理者権限は不要 |
| macOS 11 以降 | aarch64 ・ x86_64 ・ universal の DMG | Apple silicon と Intel |
| Linux (glibc 2.35 以上) | AppImage ・ .deb ・ .rpm ・ Flatpak ・ tar.gz | x86_64 と aarch64。RISC-V は .deb ・ .rpm ・ tar.gz (glibc 2.39 以上) |
| FreeBSD 15.1 以上 | .pkg ・ tar.gz | x86_64 と aarch64 |
| Web (WebAssembly) | 静的サイトの zip | アプリのカタログを表示。インストールはデスクトップ版のみ |

Windows では、MSI 版と portable 版のどちらにも対応する。Linux のトレイアイコンは StatusNotifierItem の規格に従い、GNOME では AppIndicator 拡張が要る。

UI は英語を含む 15 言語 (日本語を含む)。既定は OS の言語に従い、設定で変えられる。

## 4. 開発と構成

### ビルド

Rust 1.90 以上が要る。デスクトップ版は `cargo run --release -p artcraft-launcher`、CI 相当の検査は `cargo xtask ci`。Nix の開発シェルもある (実験的)。

### リポジトリの構成 (直下)

`apps/` ・ `crates/` ・ `assets/` ・ `docs/` ・ `packaging/` ・ `xtask/` ・ `.github/` ほか。AI エージェント向けに `AGENTS.md` と `CLAUDE.md` がある。

### ローカルのミラー

Craft App の作業コピーを隣に置き、`cargo xtask local sync` と `cargo xtask local serve` で、手元のビルドを配るミラーを作れる。`local-mirror` の機能を付けたビルドだけがこのミラーを参照する。

### 未確認

> [!NOTE]
> **未確認。** 実際に導入・更新を動かしての試験は、この調査では行っていない。Windows での MSI 導入の挙動、Craft App の導入の成否は、README の記述のみに基づく。

## 5. Craft App Suite の一覧と出典

Launcher の README が挙げる一覧 (2026-12-21 確認)。「未確認」は Launcher の README に説明が無く、この調査では確かめていないもの。

| アプリ | 用途 (README の記載) | リポジトリ |
|---|---|---|
| PhotoCraft | 画像編集。レイヤー・マスク・文字・PSD | storytold/photocraft |
| VectorCraft | ベクターイラスト | storytold/vectorcraft |
| FilmCraft | 動画編集・色・音 | storytold/filmcraft |
| LightCraft | 写真のライブラリと RAW 現像 | storytold/lightcraft |
| PdfCraft | PDF の閲覧・整理・保護 | storytold/pdfcraft |
| EffectCraft | モーショングラフィックス・合成 | storytold/effectcraft |
| AniCraft | 未確認 (README の表に記載あり) | storytold/anicraft |
| DesignCraft | 未確認 (README の表に記載あり) | storytold/designcraft |
| FigCraft | 未確認 (README の表に記載あり) | storytold/figcraft |
| WordCraft | 未確認 (README の表に記載あり) | storytold/wordcraft |
| SoundCraft | 未確認 (README の表に記載あり) | storytold/soundcraft |
| DeckCraft | 未確認 (README の表に記載あり) | storytold/deckcraft |
| CADCraft | 未確認 (README の表に記載あり) | storytold/cadcraft |
| GridCraft | 未確認 (README の表に記載あり) | storytold/gridcraft |
| TextureCraft | 未確認 (README の表に記載あり) | storytold/texturecraft |
| MaterialCraft | 未確認 (README の表に記載あり) | storytold/materialcraft |
| Craft Anything | ソフトの仕組みを見て、自分で作る | storytold/craft-anything |
| FontCraft | フォントの閲覧・比較・管理 | storytold/fontcraft |
| LoopCraft | ビートとパターン、曲 | storytold/loopcraft |
| StencilCraft | ステンシルの設計と切り出しの準備 | storytold/stencilcraft |
| ArtCraft | AI による画像・動画制作 | storytold/artcraft |
| SolidCraft (コミュニティ) | パラメトリック 3D CAD (Tangency Labs) | tangency-labs/solidcraft |
| MailCraft (コミュニティ) | メール・予定・連絡先 (UCS Labs) | UCS-Care-Group/mailcraft |
| NoteCraft (コミュニティ) | ローカルのノート。OneNote の取り込み (AlienTech Software) | AlienTechSoftware/notecraft |

README は、各アプリの配布の有無は案件ごとに変わると注記している。コミュニティ製の 3 本は storytold の org には無く、別の組織のリポジトリ。

### 出典

- [storytold/craft-launcher](https://github.com/storytold/craft-launcher) (README・リリース・ライセンス。2026-12-21 確認)
- [getartcraft.com/apps](https://getartcraft.com/apps) (README からの参照先。未確認)

[README へ戻る](../../README.md)
