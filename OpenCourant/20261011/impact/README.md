# RD-V 0100　立方体と平板の衝突

Altair 2024の元デッキと加工済みデッキの第三者配布条件を確認できなかったため、入力は各自で準備する。[公式ZIP](https://2024.help.altair.com/2024/simulation/demos/hwsolvers/radioss/verification/contact/RD-V-0100_Impact.zip)

このフォルダの一つ上で `python prepare.py impact` を実行すると、公式ZIPを取得し、SHA-256照合後に `impact/inputs/` を生成する。ダウンロード済みのファイルを使う場合は `--archive ZIPのパス` を付ける。 短時間条件は `python prepare.py impact --fine-impact` で生成する。
