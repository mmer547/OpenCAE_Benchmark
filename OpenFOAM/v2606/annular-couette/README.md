# 同心二重円筒間の層流（円筒クエット流れ）

## 推奨条件

半径方向32分割、周方向384分割、内外両壁に各4層を置く15,360セルを推奨します。周方向速度・圧力・内筒トルクの3量を同じ定常解で照合しました。

## 設定と照合結果

内半径1 m、外半径2 m、内筒角速度1 rad/s、外筒静止、動粘度1 m²/s、Re = 1です。cutmesh 0.1.0 の円筒背景格子は奥行き1セルで、両端を `empty` とします。層厚の成長率は1.25です。

| 検証量 | 解析解との比較方法 | 誤差 |
| --- | --- | ---: |
| 周方向速度 | 全セルの体積重み付き相対L²誤差 | 0.033% |
| 圧力 | ゲージ定数を合わせたRMSEを内外壁差圧で正規化 | 0.067% |
| 内筒トルク | 単位長さ当たり−16.75331 N·m/m、解析解 −16π/3 N·m/m | 0.011% |

周方向速度の解析解は、半径 r を m で表すと (4/r − r)/3 m/s です。

## 再現手順（OpenFOAM v2606）

[半径32分割・各4層](four_cases/couette32L/)

同梱の完成格子で `checkMesh`、`simpleFoam` を実行します。格子生成時には `meshDict.json` の円筒背景格子に、`layerDict.json` を使ってcutmeshの `add_layers` を適用しています。

[比較用の入力一覧](four_cases/)

詳細はNotionの検証記事にまとめています。[同心二重円筒間の層流（円筒クエット流れ）](https://app.notion.com/p/42101b8ccff1813aa2a4c3bf3a3f56fb)

## 出典

[OpenCFD「Rotating cylinders」](https://doc.openfoam.com/2606/examples/verification-validation/laminar/rotating-cylinders-2d/) ・ [OpenCFDの著作権表示](https://www.openfoam.com/copyright)
