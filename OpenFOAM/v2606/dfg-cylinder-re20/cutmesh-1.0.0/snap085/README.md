# DFG 円柱 Re = 20、スナップ設定 0.85

[bare/F01_20](bare/F01_20/) ・ [F01_10](F01_10/) ・ [F01_20](F01_20/) ・ [F01_40](F01_40/) ・ [F01_60](F01_60/)

各ディレクトリに格子、STL、meshDict、初期場、物性、ソルバー辞書を収録しました。OpenFOAM v2606 の環境で対象ケースに移動し、次を実行します。

```bash
checkMesh
app=$(foamDictionary system/controlDict -entry application -value)
"$app"
```

格子を再生成するには、空のディレクトリに対象ケースの `domain.stl` と `meshDict.json` をコピーし、公式 cutmesh v1.0.0 で `python -m cutmesh meshDict.json -case .` を実行します。格子ハッシュは展開後の5ファイルに対する SHA-256 です。

[結果・比較図・参照値](../../README.md) ・ [集計JSON](results.json)
