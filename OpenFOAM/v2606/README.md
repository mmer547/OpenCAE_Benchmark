# OpenFOAM v2606 / cutmesh

問題ごとに格子、初期条件、境界条件、物性、ソルバ辞書を収録しました。実行単位は `system/controlDict` のあるディレクトリです。問題名の下のディレクトリには、格子生成方式、解像度、時間刻みなどを変えた条件が入っています。Francis-99は形状検査用です。FDAポンプは[配布元から形状を準備](fda-centrifugal-pump/)してください。

```bash
# OpenFOAM v2606の環境を読み込んだシェルで実行
cd sod-shock-tube/F03_100
checkMesh
if test -f system/setFieldsDict; then setFields; fi
app=$(foamDictionary system/controlDict -entry application -value)
"$app"
```

大きな `constant/polyMesh` のファイルはOpenFOAMが直接読めるgzip形式です。格子と初期条件は各ケースのメッシュに対応します。同じ問題で複数の格子を使用しているため、ケース単位で扱ってください。並列実行ではケースに含まれる `decomposeParDict` の分割数を使用し、後続ケースの初期場に使う前に `reconstructPar -latestTime` で最終時刻を復元します。

## 実験形状を使った5題

[軸流ファン](eaa-fan-01/)と[横流れ水車](unh-rm2/)には格子と解析設定を収録しました。[ヒートシンク](itherm-heat-sink/)、[Bolund](dtu-bolund/)、[DrivAer](drivaer-case-2a/)には解析設定と形状・実験値の入手先を掲載しています。

## cutmesh v1.0.0で格子を直接生成した3題

| 問題 | 掲載条件 | 比較する量 |
| --- | ---: | --- |
| [定常円柱・DFG 2D-1](dfg-cylinder-re20/README.md) | 5 | 抗力・揚力・前後差圧 |
| [非定常円柱・DFG 2D-2](dfg-cylinder-re100/README.md) | 7 | ストローハル数・揚力全振幅 |
| [後向き段差・Driver–Seegmiller](backward-facing-step/README.md) | 4 | 再付着位置・壁面摩擦・速度分布 |

各記事から、計算条件ごとの入力、結果の図表、集計JSONを参照できます。全16条件に計算開始時の `0/` を同梱しています。非定常円柱の時間刻み比較には、同じ格子で27秒計算した終了場を初期場として収録しました。各ケースに移動し、上の例と同じ手順で `checkMesh` と `system/controlDict` のソルバを実行できます。詳細な格子検査には `checkMesh -allTopology -allGeometry` を使用します。

9種類の格子は、各ケースの `domain.stl` と `meshDict.json` を空の作業ディレクトリへコピーし、そこで公式cutmesh v1.0.0の `python -m cutmesh meshDict.json -case .` を実行して再生成しました。[独立再生成の照合記録](mesh-audit-v1.0.0.json) に使用wheelと格子5ファイルのSHA-256を記録しています。圧縮ファイルのハッシュは展開後のバイト列を対象とします。

## 先行計算から初期場を作るケース

`restart.json` があるケースは先行ケースの計算終了場を使います。`source` は対象ケースから見た先行ケースの相対パスです。先行ケースを計算してから、バージョンフォルダを起点に次のように初期場を生成し、対象ケースを実行します。

```bash
python3 prepare_restart.py fda-centrifugal-pump/native_bench/pump_ami_correctPhi
```

同じ格子での場の引き継ぎ、速度・圧力の倍率変更、セル中心の最近傍対応、または距離に応じた8点補間を元のケースに合わせて選びます。場の読み込みはASCII形式です。補間にはNumPy・SciPyとOpenFOAMの `postProcess` を使います。既定では先行ケースの最終時刻を読み、一部のケースでは指定時刻を使います。ダム崩壊の初期水体積分率は水柱形状から定めた入力です。

`francis-turbine-surface/` はcutmeshの形状入力検査に使ったSTLとメッシュ設定です。
