# FDAノズルの急拡大層流（Re = 500）

## 精度の判定

**検証中。** Re = 500の急拡大部で速度分布と壁圧を同時に再現する条件を検証中です。下流8 mmの速度だけでモデル全体の精度を判定できません。

## 比較条件と照合結果

実験コード243に合わせ、90°対称モデル、背景幅0.55 mm、局所幅0.275 mm、層なしを比較しました。速度分布のRMSEはスロート平均速度0.4143 m/s、壁圧のRMSEは実験差圧353.372 Paで正規化します。

90°モデルは1,180反復で収束。下流8 mmの速度分布は1.96%、中心軸速度は6.47%、壁圧17点は17.91%の正規化RMSEで、上下流差圧は300.93 Pa（−14.84%）でした。

## 比較用の計算ケース

[90°対称・円筒格子](native_bench/nozzle_review_quarter/)

同梱格子で `checkMesh`、`simpleFoam` を実行します。断面照合時は対称面で速度場を鏡映し、FDAの実験243の位置で比較します。

[比較用の入力一覧](native_bench/)

詳細はNotionの検証記事にまとめています。[FDAノズルの急拡大層流（Re = 500）](https://app.notion.com/p/42101b8ccff1812891c8e7530610848c)

## 出典

[FDAの問題定義と実験データ](https://www.fda.gov/medical-devices/regulatory-science-tools-catalog/benchmark-dataset-validating-computational-fluid-dynamic-cfd-simulation-blood-flow-through) ・ [FDAのRe = 500配布ファイル](https://github.com/OSEL-DAM/CFD-and-Blood-Damage-Benchmarks/tree/ca1b9d584404192814d31b36e52e32fd271e8ea5/Nozzle/Data) ・ [多施設実験の原論文](https://pubmed.ncbi.nlm.nih.gov/21428676/) ・ [FDAの利用方針](https://www.fda.gov/about-fda/about-website/website-policies)
