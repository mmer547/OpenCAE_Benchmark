# UNH RM2 横流れ水車

周速比3.1、主流1 m/s、回転角速度5.76744 rad/sにおけるOpenFOAM v2606の非定常AMIケース。cutmesh v1.0.0の格子は179,417セル。第5回転平均の出力係数は−1.2063、抗力係数は実測比+4.93%だった。

このディレクトリで `checkMesh`、`pimpleFoam` の順に実行する。第5回転の終了場を書き出した後、第6回転で後流を記録するには `cp system/controlDict.wake system/controlDict` として再度 `pimpleFoam` を実行する。上書き前の設定は作業用コピーに保存しておく。表面から格子を作り直す場合は別のフォルダで `gzip -dc domain.stl.gz > domain.stl` として展開し、付属の `meshDict.json` を置いて `python -m cutmesh meshDict.json -case .` を実行する。

形状と測点はPeter Bachant、Martin Wosnik、Budi Gunawan、Vincent Nearyによる *1:6 scale RM2 cross-flow turbine CAD package* および *UNH RM2 tow tank experiment: Reduced dataset and processing code* に基づく。簡略CADの15部品を表面化し、2 mm格子で結合・近似して回転領域を作成した。後流測点をシミュレーション座標に変換した。これらの派生データにはCC BY 4.0が適用される。[CAD](https://doi.org/10.6084/m9.figshare.1373870) ・ [測定データ](https://doi.org/10.6084/m9.figshare.1373899) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
