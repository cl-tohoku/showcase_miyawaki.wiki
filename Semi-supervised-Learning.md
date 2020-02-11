http://yamaguchiyuto.hatenablog.com/entry/machine-learning-advent-calendar-2014

# Classifier-based

1. Self-training
- <a href="http://dl.acm.org/citation.cfm?id=981684"> Unsupervised word sense disambiguation rivaling supervised methods, ACL 1995</a>
- （仮定）高い確信度の分類結果は正しい
- 分類器f を使ってラベル付データのみで学習，ラベルなしデータの分類をする．
- その後，高い確信度で分類したラベルなしデータのいくつかをラベル付データとして再学習


# Graph-based
（参考）
- <a href="https://satomacoto.blogspot.com/2012/07/python.html">Pythonでラベル伝搬法を試してみる</a>


- <a href="http://www.aaai.org/Library/ICML/2003/icml03-118.php">Semi-Supervised Learning Using Gaussian Fields and Harmonic Functions, ICML 2003</a>
- ラベル間の類似度に基づいてグラフを構築
- node はデータで edge はデータ間類似度
- 類似度計算には ガウシアンカーネル を用いることが多い
- グラフ上で**ラベルを伝搬**させて推定を行う
- （仮定）異なるラベルでは類似度が大きくならない

