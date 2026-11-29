# AutoCFD5 DrivAerノッチバック Case 2a

静止床・静止車輪の定常解析。初期・境界条件、物性、抗力・揚力の評価設定と解法を収録した。cutmesh v1.0.0の553,625セルの検証では、初めの400反復に一次風上を使い、その後1,600反復まで計算した。末尾100反復の平均は抗力係数0.3069、全揚力係数0.1159だった。

車体形状・風洞測定値・派生格子の再配布許諾を確認できなかったため、元形状はAutoCFD5のBaselineから取得する。対応する境界名で格子を用意し、`system/fvSchemes.initial` を最初の400反復、`system/fvSchemes` をその後の再開計算に使う。風洞測定値の提供元はFord。[AutoCFD5 Case 2a](https://autocfd.org/case2/) ・ [TUMのCAD利用条件](https://www.epc.ed.tum.de/en/aer/research-groups/automotive/drivaer/download/)
