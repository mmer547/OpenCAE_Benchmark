# EAA FAN-01 軸流ファン

## 精度の判定

**検証中。** 流量1.40324 m³/sにおける静圧上昇と、吸込・吐出側の速度分布を同時に再現する条件を検証中です。特に吐出側の軸方向速度が判定に残ります。

## 比較条件と照合結果

1,486 rpmの全周定常MRFモデルを使い、翼端すきまを細分化しています。チャンバー静圧を実測特性曲線と、周方向平均速度を各面26半径のLDA測定と比較します。流速のRMSEの分母は9.479 m/sです。

v1.0.0の657,028セルで静圧上昇126.25 Pa（実測126.46 Pa、−0.16%）、吐出側軸方向速度の正規化RMSE 24.73%。8,574反復で残差基準に達し、標準格子検査では高スキュー面12面を検出しました。

## 公開ファイルと再現手順

OpenFOAM v2606の定常MRFケース。cutmesh v1.0.0で生成した翼端細分化格子（657,028セル）、初期・境界条件、ソルバー設定を収録した。回転数1,486 rpm、流量1.40324 m³/s。検証計算の静圧上昇は126.25 Pa。

OpenFOAM v2606の環境でこのフォルダから実行する。計算済みの体積格子はOpenFOAMが直接読み取れる。表面から格子を作り直す場合は別の作業ディレクトリで `gzip -dc domain.stl.gz > domain.stl` として展開し、同じ場所に `meshDict.json` を置いて `python -m cutmesh meshDict.json -case .` を実行する。

```sh
checkMesh
topoSet
simpleFoam
```

形状はFlorian Krömer、Clemens Junger、Stefan Becker、Manfred Kaltenbacher、Felix Czwielong、Stefan Schoderによる *Benchmark-Dataset FAN-01: Low pressure Axial Fan in a short Duct* v2に基づく。配布CADからロータの面を抽出・補修し、流路と回転領域を構成してSTL化・格子化した。形状に由来するデータのライセンスはCC BY 4.0。[データセット v2](https://doi.org/10.5281/zenodo.10776931) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ・ [Zengerほかによる実験論文](https://doi.org/10.4271/2016-01-1805)

詳細はNotionの検証記事にまとめています。[軸流ファンの静圧上昇と速度分布（EAA FAN-01）](https://app.notion.com/p/42601b8ccff1812d95fad245762e1815)
