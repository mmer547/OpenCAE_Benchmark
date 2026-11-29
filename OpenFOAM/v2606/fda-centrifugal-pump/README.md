# FDA遠心ポンプ（Condition 1）

## 精度の判定

**検証中。** Condition 1の揚程とディフューザー噴流を同時に再現する条件を検証中です。定常MRFでは揚程が実測に近くても、測線の最大流速と分布には差が残ります。

## 比較条件と照合結果

流量2.5 L/min、2,500 rpm。ディフューザーを局所細分化し、揚程と測線上の共通63点の面内速度を比較します。形状・測点・体積格子はFDAの配布資料から準備する必要があります。

v1.0.0の定常MRFは揚程173.01 mmHg（実験170 mmHg、+1.77%）、最大流速2.322 m/s（+31.08%）、測線の正規化RMSE 36.05%でした。3,500反復の上限で終了し、標準格子検査では高スキュー面58面を検出しました。

[局所細分化MRFの格子生成・解析辞書](native_bench/pump_mrf_accuracy/) ・ [AMIを含む比較用の入力](native_bench/)

## 公開ファイルと再現手順

解析辞書、初期条件と格子生成設定を収録した。元STEP、そこから生成したSTL・体積格子、実測由来のディフューザー測点列は配布元の許諾を特定できなかったため、各自の作業環境で準備する。[FDAの公式ポンプ資料](https://github.com/OSEL-DAM/CFD-and-Blood-Damage-Benchmarks/tree/72446a2a259422380d9ea7913fc9f665174995d4/Blood%20Pump)

1. 公式CADパッケージから `pump_housing.stp` と `pump_rotor.stp` を取得する。ハウジングから羽根車を差し引き、CADの1単位を0.1 mmとして流体領域を表面化する。単位変換後の羽根車外径は52 mm。
2. 流体境界を `inlet`、`outlet`、`housing`、`blade` に分ける。出口フィレットの開いた継ぎ目を閉じ、各格子条件の `meshDict.json` と同じフォルダに `domain.stl` を用意する。
3. 各格子条件で `python -m cutmesh meshDict.json -case .` と `checkMesh` を実行する。AMIの後続条件は先行AMI条件の格子を使用する。初期場は `restart.json` と[再開手順](../README.md)に従って作成する。ディフューザー流速を照合する場合は公式データの測点からサンプリング位置を設定する。

詳細はNotionの検証記事にまとめています。[FDA遠心ポンプの揚程とディフューザー流速（Condition 1）](https://app.notion.com/p/42101b8ccff1819ebecdd5c26e462c4a)
