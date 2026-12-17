# EniairOS 32ビット版（i386 Web版）作業記録

2026-12-17 作成。Eniair Forge案件（お金はかけない、手間は惜しまない）。
目的: ブラウザ内エミュレータ v86（32ビット専用、SeaBIOS、メモリ512MB）で起動できるEniairOS。

## 成果物

- ISO: `eniairos-0.4-i386-web.iso` 189MB、SHA-256 `b95344de04d0415aecd4550832f694c657ca25ed2c3cf634090a4bc4f94ce14c`
- 配布: GitHub Pages（eniair-webuefiリポジトリ）に70MB×2＋49MBの3分割で同梱し、
  WebUEFIページの「EniairOS 32bit版を起動」ボタンが結合して起動する
  （GitHubの100MBファイル上限対策）
- 起動検証: v86ヘッドレス（harness/boot-test.js）で
  SeaBIOS→ISOLINUX→カーネル→systemd→自動ログイン→eniair-shell起動、
  1024x768ダムバッファ確保、WAYLAND_DISPLAY=wayland-0 まで確認。
  メモリ使用量 59〜61MB（512MB割当時、シェルRSS約21MB）。
  起動所要はヘッドレス検証環境で約5分（実ブラウザでは未検証）。

## 土台選定

- ユーザーランド: Debian trixie i386（libwlroots-0.18 0.18.2、foot 1.21、
  thunar、mousepad、imv、systemd 257、seatd、libseat等が揃うことを
  Packagesインデックスで確認。amd64版と同一wlrootsなのでシェル無改変）
- カーネル: Debian bookworm の linux-image-686-pae 6.1
  （trixieはi386カーネルを廃止。v86はPAE対応を実測確認）
- 構築: mmdebstrap unshareモード＋qemu-i386-static（binfmt登録）。
  ホストはIA32実行不可・chown不可のためこの方式。
- シェル: 既存ソース（eniairos-base/eniair-shell、dev39時点）を
  gcc -m32 + i386 sysroot でクロスコンパイル。全18ターゲット成功。

## 一番の山場: bochs-drm + wlroots

- v86のVGAはPCI 1234:1111（Bochs）。カーネル6.1のbochs-drmは
  KMS＋ダムバッファ対応だがPRIME（dma-buf）非対応で、
  wlroots 0.18はPRIME必須チェックで起動を拒否した。
- 対策: wlroots 0.18.2に自前パッチ（環境変数 WLR_DRM_ALLOW_NO_PRIME=1 のときのみ有効）
  1. backend/drm/drm.c: PRIME無しでも継続を許可
  2. render/allocator/drm_dumb.c: PRIME export失敗時、GEMハンドルを負数fdに符号化
  3. backend/drm/fb.c: 負数fdを復号してハンドル直接使用（閉じない）
  4. render/allocator/allocator.c: アロケータは新規openでなくdup()で
     バックエンドと同じdrm_fileを共有（ハンドル名前空間一致のため）
  5. render/dmabuf.c: 負数fdのclose/dupを回避
- 描画: WLR_RENDERER=pixman、ダムバッファ直接スキャンアウト、1024x768。
  Mesa/LLVMは不要として除去済み。
- パッチ済みwlrootsソース: work/wlroots-0.18.2/（上流0.18.2＋上記差分）

## 削ったもの（Web版）

- Firefox ESR（81MB DL/318MB展開、v86では実用速度にならないため）
- mpv/ffmpeg一式、Mesa/LLVM（pixman描画のため）、fcitx5（日本語入力なし）
- fonts-noto-cjk全体の代わりにJIS X 0208範囲へサブセットした
  Noto Sans JP Regular/Bold（計7.5MB、OFL）
- カーネルモジュール（media/bluetooth/wireless/他社GPU等）、docs/man/locale
- Calamares等のインストーラ（ライブ起動のみ）、NetworkManager
  （systemd-networkdでDHCP。ただしブラウザ内では実ネットワーク未接続）

## 構成メモ

- ライブ方式: ISOLINUX → live-boot → squashfs（zstd）+ overlay tmpfs
- tty1自動ログイン（eniair）→ .bash_profile で環境変数を揃えて eniair-shell 起動
- seatd + LIBSEAT_BACKEND=seatd、WLR_BACKENDS=drm,libinput、
  WLR_DRM_DEVICES=/dev/dri/card0、WLR_NO_HARDWARE_CURSORS=1、effects=reduced固定
- 診断サービス eniair-diag が起動90秒後にシリアルへ状態を出す（検証用）
- 入力: PS/2キーボード/マウスとも input デバイス化を確認（event0-3、mouse0/1）

## 未検証・残課題

- 実ブラウザでの起動・操作感（智輝の実証待ち）。描画が実際に見えるか、
  マウス/キーボード入力がシェルに届くかは未確認
- foot/thunar等のアプリ起動、ランチャー操作
- 起動時間の短縮（initrd/モジュール削減、quiet化の余地）
- ネットワーク（v86のNE2000＋リレー未接続）
- シェルソースがdev39時点（amd64版の最新devとは差分あり）
- 音声なし

## 再構築手順（概要）

1. sysroot: mmdebstrap chrootless extract（devパッケージ一式）
2. シェル: meson cross-i386.txt でクロスビルド（build-i386/）
3. wlroots: work/wlroots-0.18.2 にパッチ適用済み、build-wlroots/ でビルド
   （venvのmeson 1.12使用。hwdata.pcとpnp.idsの手当てが必要だった）
4. rootfs: build-rootfs.sh（mmdebstrap unshare、約27分）
5. finalize.sh（シェル配置、ユーザー、サービス、軽量化）
6. make-iso.sh（squashfs＋initrd削減＋xorriso）
7. 検証: node harness/boot-test.js --iso eniairos-0.4-i386-web.iso --mem 512
