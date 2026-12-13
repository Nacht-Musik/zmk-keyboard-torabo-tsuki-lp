
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

* _centralがついているuf2をトラックボールがついている方に、_peripheralを反対側に書き込んでください
* キーマップはkeymap-editorおよびzmk-studioで編集できます
## DYA Studio 対応

このブランチのファームウェアは [DYA Studio](https://studio.dya.cormoran.works/) に対応しています。
ZMK 本体を [cormoran 版 ZMK](https://github.com/cormoran/zmk/tree/main%2Bdya)(ZMK v0.4 / Zephyr 4.1 ベース、カスタム Studio RPC 対応)に差し替え、以下のモジュールを組み込んでいます。

| モジュール | DYA Studio でできること |
| --- | --- |
| [zmk-module-runtime-input-processor](https://github.com/cormoran/zmk-module-runtime-input-processor) | トラックボールの速度・回転・軸反転・XY 入れ替え・軸スナップ・スクロール変換・オートマウスレイヤーの実行時調整 |
| [zmk-module-ble-management](https://github.com/cormoran/zmk-module-ble-management) | BLE プロファイルの管理 |
| [zmk-module-settings-rpc](https://github.com/cormoran/zmk-module-settings-rpc) | アイドル/スリープ時間などの設定 |
| [zmk-feature-custom-settings](https://github.com/cormoran/zmk-feature-custom-settings) | 上記モジュールの設定値の保存と、ペリフェラル側への中継 |

### 使い方

1. `_central` の uf2 をトラックボール側、`_peripheral` の uf2 を反対側に書き込みます(従来どおり)
2. Chrome / Edge で https://studio.dya.cormoran.works/ を開き、USB または Bluetooth で接続します
3. キーマップ編集に加え、トラックボールの調整画面が使えます
   * シングルボール構成のトラックボールは `mouse`、ダブルボール構成の反対側(ペリフェラル側)のボールは `split` という名前で表示されます

### 注意

* 設定はキーボード内に保存されます。設定を初期化したいときは `settings_reset` を書き込んでください
* ZMK v0.3 から更新する場合、設定の保存形式が変わるため、左右とも書き込む前に `settings_reset` を書き込んでペアリングをやり直すことを推奨します
* 左右で設定を中継するため、**左右とも本ブランチのファームウェアを書き込んでください**
* カスタム Studio RPC は ZMK 公式ではなく cormoran 氏の fork による実験的な機能です。不具合時は master ブランチのファームウェアに戻してください
