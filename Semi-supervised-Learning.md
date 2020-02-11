http://yamaguchiyuto.hatenablog.com/entry/machine-learning-advent-calendar-2014

# Classifier-based

1. Self-training
- <a href="http://dl.acm.org/citation.cfm?id=981684"> Unsupervised word sense disambiguation rivaling supervised methods, ACL 1995</a>
- （仮定）高い確信度の分類結果は正しい
- 分類器f を使ってラベル付データのみで学習，ラベルなしデータの分類をする．
- その後，高い確信度で分類したラベルなしデータのいくつかをラベル付データとして再学習

# Graph-based

1. 半教師ありk近傍法グラフ
- ラベル付データから同心円内に存在するデータに対し同ラベル付与
- 分布によっては遠いデータを選択する可能性

2. 半教師あり混合ガウスモデル
- <a href="http://link.springer.com/article/10.1023/A:1007692713085">Text Classification from Labeled and Unlabeled Documents using EM, Machine Learning 2000</a>（混合多項分布を使ったテキスト分類）
- 複数の要素ごとに近さを確率で算出，それらを重ね合わせることで近さを導出し，ラベル伝搬を行う

3. 半教師ありSVM
- 

### 参考
- <a href="http://mlg.eng.cam.ac.uk/zoubin/talks/lect3ssl.pdf">Graph-based Semi-supervised Learning</a>

## Graph-based semi-supervised learning


## Active graph-based semi-supervised learning
## Some thoughts on Bayesian semi-supervised learning
