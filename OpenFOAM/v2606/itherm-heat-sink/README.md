# ASME K-16／IEEE EPS 空冷ヒートシンク

直線フィン、入口流速5 m/s、接触シートありの共役熱伝達ケース。空気・金属・ヒーターの3領域について、初期・境界条件、物性と解法を収録した。フィン表面に3層を設けた検証の熱抵抗は0.622 K/W（実測比−4.38%）。

競技用STEP・派生格子・実験表の再配布許諾を確認できなかったため、形状は主催者の2024年版から取得する。再計算には直線フィンの空気領域、金属、ヒーターにそれぞれ格子が必要となる。境界名を各領域の `0/` 内の条件に合わせ、領域間の温度境界を接続して `chtMultiRegionSimpleFoam` で解く。[2024年のCAD](https://github.com/sdu-multiphysics/heatsinkdesigncompetition/tree/main/2024) ・ [競技ガイドと実験条件](https://www.ieee-itherm.net/wp-content/uploads/2023-24-ASME-Heat-Sink-Competition-Guidelines.pdf)
