# 5×5円柱群を通る層流（すきまの自動細分化）

## 精度の判定

**検証中。** 5×5円柱群に流入する線流量と、水路全幅の線流量がともに実験図の誤差棒に入る条件を検証中です。

## 比較条件と照合結果

Re = 6.68、径3.2 mm、中心間隔8 mm。円柱面をレベル2まで細分化し、すきまの目標分割数を6としました。中央面の主流方向速度を群幅・水路全幅の各測線で積分し、PIVから読み取った区間と照合します。

112,824セルで群への線流量は98.66 mm²/s（実験範囲90.16～103.22）、全幅の線流量は119.12 mm²/s（107.31～110.24）でした。

## 比較用の計算ケース

[すきま目標6セル](cutmesh_only/pins_accuracy/)

同梱の発達入口と対称面を使い、`checkMesh`、`simpleFoam` を実行します。比較測線の設定は `system/sampleFinalDict` にあります。

[比較用の入力一覧](cutmesh_only/)

詳細はNotionの検証記事にまとめています。[5×5円柱群を通る層流（すきまの自動細分化）](https://app.notion.com/p/42201b8ccff181d5924ec15f2bff29f4)

## 出典

[原論文](https://arxiv.org/html/2609.00262v1) ・ [実験データの配布先](https://doi.org/10.5061/dryad.xksn02vwk) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

実験値はBohling、Tanikella、Raimondi、Jones、DressaireのPIV測定に基づきます。原論文Fig. 2からの読取り値をReに対して補間しました。
