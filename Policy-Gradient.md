強化学習における方策最適化アルゴリズムの一つ

<img src="https://cdn-ak.f.st-hatena.com/images/fotolife/b/bp-writer/20170808/20170808112943.jpg">
青（値），黄（関数的な）

## Value-based（価値反復）
- 状態価値関数 V(s) や行動価値関数 Q(s,a) に基づいて方策を記述
- V(s) や Q(s,a) の推定を行う

## Policy-based（方策勾配）
- 方策をパラメータ θ でモデル化，直接最適化する

参考：
- <a href="https://sykwer.hatenablog.jp/entry/2018/03/08/105711">深層強化学習アルゴリズムDDPGをしっかり理解する(1)</a>

# Stochastic Policy Gradient (SPG)
- 「現在の target policy（最適化の対象となる方策）に従って agent が行動し続けた時の期待報酬 J(θ)」を目的関数とする
- θ を更新続けた結果，J(θ) が最大になることを目指す

stochastic policy：`π(s|a;θ)`
- 状態 s に対して確率的に a が決定する方策を想定
- 期待報酬 J(θ) の勾配 ∇θ J(θ) を各イテレーションで求め，J(θ) をその方向に更新することで最大化
`J(θ) ← J(θ) + lr × ∇θ J(θ)`

Policy Gradient theorem

# Deterministic Policy Gradient (DPG)
# Deep Deterministic Policy Gradient (DDPG)