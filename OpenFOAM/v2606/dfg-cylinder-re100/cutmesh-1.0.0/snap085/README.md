# DFG 円柱 Re = 100、スナップ設定 0.85

[bare/DFG20](bare/DFG20/) ・ [bare/DFG20dt1](bare/DFG20dt1/) ・ [bare/DFG20dt025](bare/DFG20dt025/) ・ [DFG10](DFG10/) ・ [DFG20](DFG20/) ・ [DFG20dt1](DFG20dt1/) ・ [DFG20dt025](DFG20dt025/)

各ディレクトリに格子、STL、meshDict、初期場、物性、ソルバー辞書を収録しました。OpenFOAM v2606 の環境で対象ケースに移動し、次を実行します。

```bash
checkMesh
app=$(foamDictionary system/controlDict -entry application -value)
"$app"
```

格子を再生成するには、空のディレクトリに対象ケースの `domain.stl` と `meshDict.json` をコピーし、公式 cutmesh v1.0.0 で `python -m cutmesh meshDict.json -case .` を実行します。格子ハッシュは展開後の5ファイルに対する SHA-256 です。 1 ms と 0.25 ms のケースには、対応する27秒終了時の U・p・phi を初期場として同梱しました。

[結果・比較図・参照値](../../README.md) ・ [集計JSON](results.json)
