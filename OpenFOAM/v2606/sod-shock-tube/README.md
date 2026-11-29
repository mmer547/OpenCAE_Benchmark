# 一次元衝撃波管（Sod問題）

## 推奨条件

推奨は長さ1の衝撃波管を400等分し、時間刻みを0.00025として t = 0.2 まで解く条件です。密度・速度・圧力を同じ時刻の厳密解と比較できます。

## 設定と照合結果

初期の隔膜は x = 0.5、比熱比は1.4です。左の（密度、速度、圧力）は (1, 0, 1)、右は (0.125, 0, 0.1) とし、端面をゼロ勾配、横方向を `empty` とします。cutmeshの一様格子に、Kurganov流束、van Leer再構築、Euler時間積分を用います。

| t = 0.2、400セル | 密度 | 速度 | 圧力 |
| --- | ---: | ---: | ---: |
| 厳密解のセル平均に対する平均絶対誤差 | 0.001444 | 0.002461 | 0.001092 |

誤差は無次元のL1値です。100、200、400セルの順に3量とも減少しました。時間刻みも格子幅に比例して小さくしているため、空間と時間の両方の離散化が寄与します。

## 再現手順（OpenFOAM v2606）

[400セル](F03_400/)

`checkMesh`、`setFields`、`rhoCentralFoam` の順に実行します。`setFields` が隔膜の両側の初期状態を設定します。

詳細はNotionの検証記事にまとめています。[一次元衝撃波管（Sod問題）](https://app.notion.com/p/42101b8ccff18114a162fb6f50be147d)

## 出典

[Castro — Verification](https://amrex-astro.github.io/Castro/docs/Verification.html) ・ [Castroの初期値](https://raw.githubusercontent.com/AMReX-Astro/Castro/main/Exec/hydro_tests/Sod/inputs-sod-x)
