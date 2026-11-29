# UNH RM2 横流れ水車

## 精度の判定

**検証中。** 周速比3.1で出力・抗力・後流を同時に再現する条件を検証中です。出力係数の符号、抗力の実験不確かさ、第6回転の後流を判定に使います。

## 比較条件と照合結果

主流1 m/s、角速度5.76744 rad/s、時間刻み0.002 sの回転AMIモデルです。荷重は第5回転の平均、後流はその終了場から第6回転を進め、1 m下流の7高さ・301点で照合します。

v1.0.0で出力係数は−1.20627（実験+0.35460）。抗力係数0.88759は実験0.84587 ± 0.01204の範囲外で、後流速度の正規化RMSEは11.79%でした。

## 公開ファイルと再現手順

周速比3.1、主流1 m/s、回転角速度5.76744 rad/sにおけるOpenFOAM v2606の非定常AMIケース。cutmesh v1.0.0の格子は179,417セル。第5回転平均の出力係数は−1.2063、抗力係数は実測比+4.93%だった。

このディレクトリで `checkMesh`、`pimpleFoam` の順に実行する。第5回転の終了場を書き出した後、第6回転で後流を記録するには `cp system/controlDict.wake system/controlDict` として再度 `pimpleFoam` を実行する。上書き前の設定は作業用コピーに保存しておく。表面から格子を作り直す場合は別のフォルダで `gzip -dc domain.stl.gz > domain.stl` として展開し、付属の `meshDict.json` を置いて `python -m cutmesh meshDict.json -case .` を実行する。

形状と測点はPeter Bachant、Martin Wosnik、Budi Gunawan、Vincent Nearyによる *1:6 scale RM2 cross-flow turbine CAD package* および *UNH RM2 tow tank experiment: Reduced dataset and processing code* に基づく。簡略CADの15部品を表面化し、2 mm格子で結合・近似して回転領域を作成した。後流測点をシミュレーション座標に変換した。これらの派生データにはCC BY 4.0が適用される。[CAD](https://doi.org/10.6084/m9.figshare.1373870) ・ [測定データ](https://doi.org/10.6084/m9.figshare.1373899) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

詳細はNotionの検証記事にまとめています。[横流れ水車の出力・抗力・後流（UNH RM2）](https://app.notion.com/p/42601b8ccff1818a97c6ff83ac439205)
