# FDA遠心ポンプ（Condition 1）

解析辞書、初期条件と格子生成設定を収録した。元STEP、そこから生成したSTL・体積格子、実測由来のディフューザー測点列は配布元の許諾を特定できなかったため、各自の作業環境で準備する。[FDAの公式ポンプ資料](https://github.com/OSEL-DAM/CFD-and-Blood-Damage-Benchmarks/tree/72446a2a259422380d9ea7913fc9f665174995d4/Blood%20Pump)

1. 公式CADパッケージから `pump_housing.stp` と `pump_rotor.stp` を取得する。ハウジングから羽根車を差し引き、CADの1単位を0.1 mmとして流体領域を表面化する。単位変換後の羽根車外径は52 mm。
2. 流体境界を `inlet`、`outlet`、`housing`、`blade` に分ける。出口フィレットの開いた継ぎ目を閉じ、各格子条件の `meshDict.json` と同じフォルダに `domain.stl` を用意する。
3. 各格子条件で `python -m cutmesh meshDict.json -case .` と `checkMesh` を実行する。AMIの後続条件は先行AMI条件の格子を使用する。初期場は `restart.json` と[再開手順](../README.md)に従って作成する。ディフューザー流速を照合する場合は公式データの測点からサンプリング位置を設定する。
