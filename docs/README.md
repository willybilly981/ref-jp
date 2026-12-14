# REFramework Japanese Build Notes

REFramework の公式 Nightly ソースを取得し、日本語辞書とパッチを適用して `dinput8.dll` を生成するビルド用フォークです。

## ベースプロジェクト

- [praydog/REFramework](https://github.com/praydog/REFramework)
- [xuyuhong996/reframework-chinese-builder](https://github.com/xuyuhong996/reframework-chinese-builder)

## 主な変更点

- 内蔵辞書を日本語 (`translations.txt`) に差し替え、ハッシュ辞書 (`hash_dict.txt`) を空にした構成
- 外部辞書 (`translations.txt` / `reframework/translations.txt`) の参照基準をゲーム実行ファイル配置ディレクトリに統一
- 起動時の解像度比例による `FontSize` 再計算・保存を無効化し、`re2_fw_config.txt` の設定値を維持
- `##` 識別子のみへの展開誤適用を抑止、About の中国語リポジトリリンクおよび ZIP 内画像添付を除去

## ビルド手順 (GitHub Actions)

1. Actions の `build-release.yml` を `workflow_dispatch` で手動実行する
2. テストビルドのみ取得する場合は `publish_release=false` を指定し、生成された artifact から `REFramework-Nightly-*.zip` をダウンロードする

## 配置

- `dinput8.dll` をゲーム実行ファイルと同じディレクトリに配置する
- 外部辞書で上書きする場合は `translations.txt` または `reframework/translations.txt` を配置する
- 日本語フォント (例: `NotoSansJP-Regular.otf`) を `reframework/fonts/` に置き、`re2_fw_config.txt` で `REFrameworkConfig_FontFile`・`REFrameworkConfig_FontSize`・`REFrameworkConfig_UIFontSize` を指定する
