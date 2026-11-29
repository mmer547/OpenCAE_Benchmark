# NREL UAE Phase VI 停止翼

NREL報告書の翼寸法とRisø報告書の図14・15を使って、各自の作業環境で入力を再構成する。DTU Orbitの配布PDFには私的研究用の取得と再配布の制限が記載されている。派生STL、平面形・測点・参照荷重のデータファイルを公開版から外した。[NREL報告書](https://wdh.energy.gov/docs/projects/uae6/phase_vi_test_report.pdf) ・ [Risø報告書と利用条件](https://backend.orbit.dtu.dk/ws/portalfiles/portal/7711119/ris_r_1465.pdf)

1. 上記PDFをこのフォルダにそれぞれ `nrel.pdf`、`risoe.pdf` として保存する。
2. NumPy・pdfplumberを使用できる環境で `python prepare.py` を実行する。翼と測点は `rotor.stl`、`probes.csv`、`planform.csv`、`reference_cn.txt` に出力される。
3. OpenLB 1.9r0を準備し、`OLB_ROOT` を設定して `bash Allrun base` を実行する。[OpenLBの準備](../README.md)
