# KLAB FIDO Key

ESP32-S3と0.96インチのST7735S LCD（80 × 160）を搭載したボード向けのUSB FIDO2キーです。LCDに登録や認証の状態を表示します。

## 通常版のビルド手順

現時点では手順を先に登録しています。以下のコマンドを実行するには、対応するソース、LCDの変更、ビルドスクリプト、依存関係のロックファイルが必要です。

1. WSL2のUbuntuにESP-IDF v5.5.1を用意します。
2. ソースがそろったら、`tools/esp32-build-lock.json` と `tools/esp32-dependencies.lock` で依存バージョンを確認します。
3. リポジトリのルートでESP-IDFの環境を読み込み、通常版をビルドします。

```sh
. ~/esp/esp-idf-v5.5.1/export.sh
sh tools/build-pico-fido-esp32s3.sh
```

参考資料で確認した出力先は `build/pico-fido-esp32s3/` です。書き込みに使う候補は `bootloader/bootloader.bin`、`partition_table/partition-table.bin`、`pico_fido.bin` です。3点は同じビルドの出力を使います。

対象ボードのフラッシュ容量と書き込み設定の照合は未完了です。書き込み手順と配布用バイナリは照合後に追加します。

## 参考元

- [Milix-M/diy-fido-key](https://github.com/Milix-M/diy-fido-key)
- [polhenarejos/pico-fido](https://github.com/polhenarejos/pico-fido)
- [Espressif ESP-IDF](https://github.com/espressif/esp-idf)
