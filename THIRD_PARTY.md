# 検証データの出典と再配布の範囲

2026年11月29日、GitHubの `main`の追跡ファイル2,229件をソルバー・問題・ファイル種別で棚卸しし、ローカルの入力生成記録と照合した。以下は同梱するファイルごとの出典・変更内容である。ソルバー本体や出版物に対する包括的な利用許諾を示すものではない。

| 対象 | 公開内容と根拠 |
| --- | --- |
| CalculiX・Code_Aster・Elmerの楕円膜LE1、楕円厚板LE10 | FEABeR contributors の入力に基づく。CalculiXは元入力および修正版、Code_Aster・Elmerは各形式への変換、追加細分化を含む。対象素材はCC BY 4.0。[元版とライセンス](https://github.com/FEABeRjp/FEABeR/blob/95e270c/LICENSE) ・ [LE1](https://github.com/FEABeRjp/FEABeR/tree/95e270c/doc/structure/elliptic_membrane) ・ [LE10](https://github.com/FEABeRjp/FEABeR/tree/95e270c/doc/structure/linear_elastic_solid) ・ [ライセンス本文](https://creativecommons.org/licenses/by/4.0/) |
| Elmerの円筒・直方体の音響固有モード | FEABeR contributors のCC BY 4.0公開入力とメッシュを照合した。円筒のSIFには配布ZIPとの差分がある。配布ZIPの範囲に含まれないCADおよびGUIプロジェクトは除外した。[円筒](https://github.com/FEABeRjp/FEABeR/tree/cc164b44c9ce1a67b2e29fe8df5c25d5951e9432/benchmarks_data/acoustic/cylindrical_cavity/Elmer) ・ [直方体](https://github.com/FEABeRjp/FEABeR/tree/e0852374cbc67054ee834c25f2748b283f8dd82b/benchmarks_data/acoustic/rectangular_cavity/Elmer) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| その他の有限要素入力 | Kirsch、Scordelis–Lo、FV52、伝熱T2・T3・T4は検証用に構成した要素・境界条件と細分化条件。加振ダクトは付属の `run.py` でメッシュを生成する。NAFEMS等の標準問題本文や出版物の図版を同梱していない。 |
| OpenFOAMの円柱2題・後向き段差・ダム崩壊 | 問題寸法から作成した形状・格子。円柱には参照時系列から求めた比較指標、段差には比較用に作図した図を含む。SPHERICの実験表およびFeatFlowの配布時系列は各配布元から取得する。[FeatFlow](https://wwwold.mathematik.tu-dortmund.de/~featflow/en/benchmarks/cfdbenchmarking/flow/dfg_benchmark2_re100.html) ・ [段差のデータ](https://github.com/TMBWG/turbmodels) ・ [SPHERIC Test 02](https://www.spheric-sph.org/tests/test-02) |
| OpenFOAMの衝撃波管・自然対流・同心円筒・三角形管・偏心二重円管・FDAノズル | 解析条件・寸法から作成した入力。FDAノズルの形状は断面寸法から生成した。FDAの実験原本は配布元で入手する。[FDA](https://github.com/OSEL-DAM/CFD-and-Blood-Damage-Benchmarks) |
| OpenFOAMの曲がり管・円柱群・市街地 | 曲がり管の入口条件の出典はTaylor・Whitelaw・YianneskisのNASA-CR-3367。円柱群の参照はBohlingほかの実験。市街地にはNonomura・Tominaga・Kikumoto・OkazeのAIJデータに基づく風向0°のモデル化・測点設定を含む。円柱群・市街地の原資料の表示はCC BY 4.0。[NASA](https://ntrs.nasa.gov/citations/19810007898) ・ [円柱群](https://arxiv.org/html/2609.00262v1) ・ [市街地](https://doi.org/10.5281/zenodo.15401792) ・ [市街地実験の指定文献](https://doi.org/10.14887/jaweam.2003.0.41.0) ・ [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Francis-99の形状検査 | Chirag TrivediのFrancis-99 Workshopデータ。DataverseNOのCC0 1.0表示を確認した。IGESを圧縮し、検査用STLに変換した。[Workshop 1](https://doi.org/10.18710/HKQ2RF) ・ [Workshop 2](https://doi.org/10.18710/WLBL7M) ・ [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| OpenFOAMのFDAポンプ | 公開リポジトリ・配布ZIPでCADの再配布許諾を特定できなかった。配布STEP、派生STL・体積格子、実測系列の測点リストを除外。運転条件とソルバー設定を収録。[取得・準備手順](OpenFOAM/v2606/fda-centrifugal-pump/) ・ [FDAの資料利用方針](https://www.fda.gov/about-fda/about-website/website-policies) |
| OpenLB 11題 | ソース入力・ビルド手順。公式1.9r0を各自で取得する。C++のSPDX表示とGPL v2本文を収録。停止翼の形状・表・圧力参照系列についてはソフトウェアとは別に扱い、NREL・Risø資料から利用者が作成する。[公式版](https://zenodo.org/records/17899765) ・ [同梱ライセンス](OpenLB/1.9/LICENSE) ・ [停止翼の準備手順](OpenLB/1.9/nrel-phase-vi-parked/) |
| OpenCourant 4題 | 独自の弾性棒入力を収録。Altair 2024の衝突・摩擦・純曲げ3題の配布ZIP中に再配布許諾を確認できず、元デッキと加工済みデッキを除外。公式ZIPを照合して手元で生成する。[準備手順](OpenCourant/20261011/) |
| FAN-01・UNH RM2 | CC BY 4.0。帰属表示・使用レコード・加工内容は各問題フォルダに記載した。[軸流ファン](OpenFOAM/v2606/eaa-fan-01/) ・ [横流れ水車](OpenFOAM/v2606/unh-rm2/) |
| ヒートシンク・Bolund・DrivAer | 解析辞書と原資料の入手先を収録。元CAD・地形・測定表や、形状を復元できる派生格子の再配布許諾を確認できず、公開物から除外した。[ヒートシンク](OpenFOAM/v2606/itherm-heat-sink/) ・ [Bolund](OpenFOAM/v2606/dtu-bolund/) ・ [DrivAer](OpenFOAM/v2606/drivaer-case-2a/) |
