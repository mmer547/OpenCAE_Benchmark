# EAA FAN-01 軸流ファン

OpenFOAM v2606の定常MRFケース。cutmesh v1.0.0で生成した翼端細分化格子（657,028セル）、初期・境界条件、ソルバー設定を収録した。回転数1,486 rpm、流量1.40324 m³/s。検証計算の静圧上昇は126.25 Pa。

OpenFOAM v2606の環境でこのフォルダから実行する。計算済みの体積格子はOpenFOAMが直接読み取れる。表面から格子を作り直す場合は別の作業ディレクトリで `gzip -dc domain.stl.gz > domain.stl` として展開し、同じ場所に `meshDict.json` を置いて `python -m cutmesh meshDict.json -case .` を実行する。

```sh
checkMesh
topoSet
simpleFoam
```

形状はFlorian Krömer、Clemens Junger、Stefan Becker、Manfred Kaltenbacher、Felix Czwielong、Stefan Schoderによる *Benchmark-Dataset FAN-01: Low pressure Axial Fan in a short Duct* v2に基づく。配布CADからロータの面を抽出・補修し、流路と回転領域を構成してSTL化・格子化した。形状に由来するデータのライセンスはCC BY 4.0。[データセット v2](https://doi.org/10.5281/zenodo.10776931) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ・ [Zengerほかによる実験論文](https://doi.org/10.4271/2016-01-1805)
