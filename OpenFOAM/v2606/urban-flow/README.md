# 市街地模型の歩行者高さの風速（AIJ Case C、街路の局所細分化）

## 精度の判定

**検証中。** AIJ Case Cで歩行者高さの風速分布を再現する条件を検証中です。判定には各建物配置の120測点を使用します。

## 比較条件と照合結果

風向0°、測定高さ20 mm。中央建物高さ0D・1D・2Dを区別します。2D非定常ケースは街路の格子幅12.5 mm、時間刻み0.0025 sです。スカラー風速には乱流エネルギーから等方的な未解像速度変動を推定した値を用い、流入風速2.434 m/sでRMSEを正規化します。

2D非定常の1.5～4.0 sの125標本では、120点平均は1.584 m/s（実験1.750 m/s）、正規化RMSEは13.14%。0D・1D定常もそれぞれ13.98%・18.72%でした。

## 比較用の計算ケース

[2D非定常・再開設定](cutmesh_only/urban2D_review_time/)

先行ケース `cutmesh_only/urban2D_accuracy` を計算し、`restart.json` とv2606の `prepare_restart.py` で終了場を初期化します。続いて `pimpleFoam` を実行します。

[比較用の入力一覧](cutmesh_only/)

詳細はNotionの検証記事にまとめています。[市街地模型の歩行者高さの風速（AIJ Case C、街路の局所細分化）](https://app.notion.com/p/42201b8ccff18115bc31d20e07e3a788)

## 出典

[AIJデータセット](https://zenodo.org/records/15401792) ・ [風洞実験の指定文献（野々村ほか、2003）](https://doi.org/10.14887/jaweam.2003.0.41.0) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

風洞データはY. Nonomura、Y. Tominaga、H. Kikumoto、T. OkazeによるAIJデータセットを使用しました。風向0°の測点を抽出して比較しています。
