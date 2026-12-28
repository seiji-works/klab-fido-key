# KLAB FIDO Key

ESP32-S3と0.96インチのST7735S LCD（80 × 160）を搭載したボード向けのUSB FIDO2キーです。LCDに登録や認証の状態を表示します。

## 通常版のビルド手順

1. WSL2のUbuntuにESP-IDF v5.5.1を用意します。
2. このリポジトリのルートで上流ソースとサブモジュールを取得します。

```sh
git clone https://github.com/polhenarejos/pico-fido.git vendor/pico-fido
git -C vendor/pico-fido checkout 99337e1204348921452a3ce6613e8e17617d4c7d
git -C vendor/pico-fido submodule update --init --recursive
```

3. ESP-IDFの環境を読み込み、通常版をビルドします。ビルドスクリプトが `tools/esp32-build-lock.json` と `tools/esp32-dependencies.lock` を使って依存関係を確認します。

```sh
. ~/esp/esp-idf-v5.5.1/export.sh
sh tools/build-pico-fido-esp32s3.sh
```

参考資料で確認した出力先は `build/pico-fido-esp32s3/` です。書き込みに使う候補は `bootloader/bootloader.bin`、`partition_table/partition-table.bin`、`pico_fido.bin` です。3点は同じビルドの出力を使います。

対象ボードのフラッシュ容量と書き込み設定の照合は未完了です。書き込み手順と配布用バイナリは照合後に追加します。このリポジトリからの実ビルドは未検証です。

## パスキーの登録・認証

Microsoftアカウントへの紐づけは不要です。Windowsの確認画面が出たら、保存先に物理USBの「セキュリティ キー」を選んでください。

USBセキュリティキーのPINと、PCへのサインインに使うWindows HelloのPINは別の設定です。USBキーのPINを求められたら、そのキーに設定したPINを入力してください。

## 参考元

- [Milix-M/diy-fido-key](https://github.com/Milix-M/diy-fido-key)
- [polhenarejos/pico-fido](https://github.com/polhenarejos/pico-fido)
- [Espressif ESP-IDF](https://github.com/espressif/esp-idf)
