# Eniair WebUEFI

ISO / ディスクイメージを投げたらブラウザで起動できる、UEFIファームウェア風の
ブート画面を持つ静的サイト。Eniair Works の新規プロジェクト v0.1 プロトタイプ。

## 使い方

1. ページを開く
2. ISO / IMG イメージをドラッグ&ドロップ（またはクリックして選択）
3. メモリ容量を選んで Boot

拡張子で接続先を自動判定する。

- `.iso` → CD-ROM
- `.ima` / `.vfd`、1.44MB 以下の `.img` → フロッピー
- それ以外 → ハードディスク

イメージはブラウザ内でのみ処理され、どこにも送信されない。
サンプル起動ボタンでは、同梱の小さなブートセクタイメージ（`sample/boot.img`）が起動する。

## 制限事項（正直な話）

- **32ビット（i686）専用。amd64 / x86_64 イメージは起動しない。**
  エミュレータに [v86](https://github.com/copy/v86)（32ビット x86 エミュレータ、
  BIOS 方式）を使っているためで、EniairOS の amd64 ISO もそのままでは起動しない。
- UEFI ではなく BIOS（SeaBIOS）で起動する。「WebUEFI」は見た目とコンセプトの名前。
- 速度は実機よりかなり遅い。大きなイメージは読み込みにも時間がかかる。
- ネットワークは未対応。

64ビット対応の qemu-wasm は存在するが非常に遅く、COOP/COEP ヘッダも必要なため
v0.1 では使っていない。

## 将来構想: EniairOS Web版専用イメージ

EniairOS 本体は amd64 だが、WebUEFI で起動できる 32ビット版の専用イメージ
（i686 向けにビルドした軽量シェル＋最小構成）を用意すれば、
「ブラウザで EniairOS が起動する」体験をそのまま届けられる。
Eniair の憲法「美しいのに軽い」は、ブラウザ内でも効くはず。

- i686 向けカーネル＋initramfs の最小イメージ（数十MB級を目指す）
- フレームバッファ描画のシェル（wlroots は重いので、専用の軽い描画層を検討）
- イメージを GitHub Pages に置き、URL 指定でワンクリック起動

## 構成

ビルド不要の静的サイト。

- `index.html` … 起動画面・ブートメニュー・v86 起動ロジック
- `bios/seabios.bin` / `bios/vgabios.bin` … SeaBIOS / Bochs VGABIOS（v86 リポジトリ同梱物）
- `sample/boot.img` … 自作のサンプルブートイメージ（1.44MB フロッピー形式）

v86 本体は CDN からバージョン固定で読み込む
（`v86@0.5.494`, jsDelivr）。

## ライセンス

- v86: BSD-2-Clause（copy/v86）
- SeaBIOS: LGPLv3
- Bochs VGABIOS: LGPL
- このリポジトリのコードとサンプルイメージ: Eniair Works
