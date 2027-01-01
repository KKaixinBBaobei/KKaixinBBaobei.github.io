---
layout: post
title: 等锥模型结构
permalink: /Notes/dg-categories/equiconic-model-structure/
math: true
---

# 定理表述

## 余纤维生成类

- 在[Dwyer–Kan模型结构]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }})中, 我们用过五个dg范畴 $$\Bbbk,\Bbbk\oplus\Bbbk,\mathcal{S}^n,\mathcal{D}^n,\mathcal{K}$$. 我们将继续使用这些dg范畴, 并沿用当时的记号. 由于这些范畴的对象都被记为 $$1$$ 或 $$2$$, 有时我们加上下标以区分该对象属于哪个范畴, 例如我们可以记 $$2_{\mathcal{K}}\in\mathcal{K}$$.
- 给定 $$n\geq0$$ 个整数 $$r_1,\cdots,r_n$$, 我们来定义一族dg范畴 $$\mathcal{M}_n(r_1,\cdots,r_n)$$. 
  - 当 $$n\geq1$$ 时, $$\mathcal{M}_n(r_1,\cdots,r_n)$$ 是由如下dg箭图自由生成的dg范畴:
    - 顶点: $$n$$ 个顶点 $$1,\cdots,n$$;
    - 箭向: $$\tilde q_{ij}:j\to i$$ ($$1\leq j<i\leq n$$), 次数为 $$\vert\tilde q_{ij}\vert=r_i-r_j+1$$;
    - 微分: $$d(\tilde q_{ij})=-\sum_{k=1}^n(-1)^{r_i-r_k}\tilde q_{ik}\tilde q_{kj}$$, $$\forall i,j$$. 约定 $$d(\tilde q_{i+1,i})=0$$. **[习题]** 验证 $$d^2=0$$.
  - 当 $$n=0$$ 时, 约定 $$\mathcal{M}_0=\varnothing$$.
  - dg范畴 $$\mathcal{M}_n(r_1,\cdots,r_n)$$ 具有如下性质: 设 $$\mathcal{A}$$ 是dg范畴, 则全体dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 一一对应于 $$\mathcal{A}$$ 上全体形如 $$(\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij})_{1\leq j<i\leq n})$$ 的扭曲复形. 参见[习题1](#习题).
  - 注: 当 $$n=1$$ 时, 不论 $$r_1$$ 是多少, $$\mathcal{M}_1(r_1)$$ 都dg同构于 $$\Bbbk$$. 但上述习题中的双射确实依赖于参数 $$r_1$$.
- 对于 $$n\geq0$$, 令 $$\Cone_n(r_1,\cdots,r_n)$$ 为 $$\Tw(\mathcal{M}_n(r_1,\cdots,r_n))$$ 的一个dg全子范畴, 其对象如下:
  - 扭曲复形 $$(i,(0))$$ ($$1\leq i\leq n$$), 这里 $$i$$ 是 $$\mathcal{M}_n(r_1,\cdots,r_n)$$ 的对象, $$(0)$$ 是零矩阵. 为了方便, 我们将对象 $$(i,(0))$$ 就简单记为 $$i$$;
  - 由恒等dg函子 $$\id:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{M}_n(r_1,\cdots,r_n)$$ 给出的扭曲复形, 记为 $$X_n$$.
  - 注: 当 $$n=0$$ 时, $$\Cone_0$$ 是零dg范畴. 当 $$n=1$$ 时, $$X_1=1[r_1]$$, 进一步当 $$r_1=0$$ 时, $$\Cone_1(r_1)\cong\Bbbk$$.
- 作推出图

  $$
  \xymatrix{
  	\Bbbk \ar[r]^-{1_\Bbbk\mapsto X_n}\ar[d]_{1_\Bbbk\mapsto1_{\mathcal{K}}} & \Cone_n(r_1,\cdots,r_n)\ar[d]\\
  	\mathcal{K} \ar[r] & \Cone_n(r_1,\cdots,r_n)\amalg_\Bbbk\mathcal{K}.
  }
  $$

  我们记 $$\Cone^h_n(r_1,\cdots,r_n)$$ 为所得推出范畴的一个全子范畴, 其对象是扭曲复形 $$i\in\Cone_n(r_1,\cdots,r_n)$$, $$1\leq i\leq n$$, 以及 $$2_{\mathcal{K}}$$ 在推出中的像对象. 这些对象在 $$\Cone^h_n(r_1,\cdots,r_n)$$ 中的像仍记为 $$i$$ 和 $$2_{\mathcal{K}}$$.
  - 当 $$n=0$$ 时, $$\Cone^h_0$$ 同构于如下dg范畴: 只有一个对象 $$Z$$, 其自同态dg代数是由一个 $$(-1)$$-次态射 $$h_Z$$ 自由生成的, 且 $$d(h_Z)=\id_Z$$.
  - 我们有典范dg函子 $$I_n(r_1,\cdots,r_n):\mathcal{M}_n(r_1,\cdots,r_n)\to\Cone^h_n(r_1,\cdots,r_n)$$, $$i\mapsto i$$. 它是一个忠实函子, 但一般不是全函子.
  - dg函子 $$I_n(r_1,\cdots,r_n)$$ 具有如下性质: 给定dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$, 设它给出的扭曲复形为 $$E=(\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij})_{1\leq j<i\leq n})$$, 并指定对象 $$A\in\mathcal{A}$$. 则存在集合双射 $$\{F$$ 的延拓 $$\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 使得 $$2_{\mathcal{K}}\mapsto A\}\leftrightarrow\{$$dg函子 $$\mathcal{K}\to\mathcal{A}^{\mathrm{pretr}}$$ 使得 $$X_n\mapsto E$$, $$2_{\mathcal{K}}\mapsto A\}$$. 参见[习题2](#习题).
- 我们定义 $$\mathcal{I}_{\mathrm{ec}}$$ 是由下列dg函子构成的集合:
  - $$\varnothing\to\Bbbk$$, 其中 $$\varnothing$$ 是空范畴;
  - $$\iota_n:\mathcal{S}^n\to\mathcal{D}^{n+1}$$, 这里, $$\iota_n$$ 保持对象不变, 但将态射 $$u$$ 映为 $$dv$$.
- 我们定义 $$\mathcal{J}_{\mathrm{ec}}$$ 是由下列dg函子构成的集合:
  - $$\rho_n:\Bbbk\oplus\Bbbk\to\mathcal{D}^n$$, $$n\in\mathbb{Z}$$;
  - $$I_n(r_1,\cdots,r_n):\mathcal{M}_n(r_1,\cdots,r_n)\to\Cone^h_n(r_1,\cdots,r_n)$$, $$n\geq0$$, $$r_1,\cdots,r_n\in\mathbb{Z}$$.
    - 注: $$I_1(0):\mathcal{M}_1(0)\to\Cone_1^h(0)$$ 可以典范等同于我们熟悉的 $$\sigma:\Bbbk\to\mathcal{K}$$.

## 等锥模型结构定理

**[定理 ([Gonçalo Tabuada, 2005](https://academic.oup.com/imrn/article-abstract/2005/53/3309/690029?redirectedFrom=fulltext#no-access-message))]** 在小dg范畴的范畴 $$\mathsf{dgCat}$$ 上, 存在一个Quillen模型结构 $$(\mathsf{Cof}_{\mathrm{ec}},\mathsf{Weq}_{\mathrm{ec}},\mathsf{Fib}_{\mathrm{ec}})$$, 其中:

- $$\mathsf{Weq}_{\mathrm{ec}}$$ 的成员 $$F:\mathcal{A}\to\mathcal{B}$$ 是全体 **[预三角等价]** (即 $$F^{\mathrm{tr}}:\mathcal{A}^{\mathrm{tr}}\to\mathcal{B}^{\mathrm{tr}}$$ 是三角等价).
- $$\mathsf{Fib}_{\mathrm{ec}}$$ 的成员刻画如下: 一个dg函子 $$F:\mathcal{A\to B}$$ 是纤维化, 当且仅当
  - $$F$$ 是全函子;
  - $$F$$ 是hecfibration[^hecfibration]: 对任意扭曲复形 $$E\in\mathcal{A}^{\mathrm{pretr}}$$ (允许为空), 任意对象 $$Y'\in\mathcal{B}$$ 以及任意同伦等价 $$f':F(E)\to Y'$$, 存在对象 $$Y\in\mathcal{A}$$ 和同伦等价 $$f:E\to Y$$, 使得 $$F(f)=f'$$.
- $$\mathsf{Cof}_{\mathrm{ec}}={}^\perp(\mathsf{Fib}_{\mathrm{ec}}\cap\mathsf{Weq}_{\mathrm{ec}})$$.

并且这个Quillen模型结构是由 $$\mathcal{I}_{\mathrm{ec}},\mathcal{J}_{\mathrm{ec}}$$ 余纤维生成的[^2].

[^hecfibration]: 这同样是改编isofibration的生造词. 前缀“hec”是homotopy equiconic的简写 (中文可以译为“同伦等锥”), 意思是同伦等价于一个扭曲复形.

[^2]: $$\mathcal{J}_{\mathrm{ec}}$$ 中的成员 $$I_n(r_1,\cdots,r_n):\mathcal{M}_n(r_1,\cdots,r_n)\to\Cone^h_n(r_1,\cdots,r_n)$$ 与预三角dg结构的关系可以这样理解: $$I_0$$ 对应于可缩对象, $$I_1(r_1)$$ 对应于同伦意义下的平移, 而当 $$n\geq2$$ 时 $$I_n(r_1,\cdots,r_n)$$ 给出了同伦意义下的迭代映射锥.

**[证明策略]** 我们将运用Mark Hovey《Model Categories》定理2.1.19. 具体地, 我们将证明:

- $$\mathsf{Weq}$$ 具有二推三性质, 且关于收缩封闭.
- $$\mathcal{I}_{\mathrm{ec}},\mathcal{J}_{\mathrm{ec}}$$ 的定义域都是 $$\mathsf{dgCat}$$ 中的小对象.
- $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{inj}=\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{ec}}$$.
- $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{cell}\subseteq\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{cof}\cap\mathsf{Weq}_{\mathrm{ec}}$$.

# 证明

## $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}$$ $$=$$ $$\mathsf{Fib}_{\mathrm{ec}}$$ 的刻画

**[引理]** $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}=\mathsf{Fib}_{\mathrm{ec}}$$.

**[证明]** 回顾, $$F\in\mathsf{Fib}_{\mathrm{ec}}$$ 当且仅当 $$F$$ 是全函子, 且 $$F$$ 是hecfibration. 证明分三步, 大体上跟[Dwyer–Kan情形]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }}#dk-j-inj)是一样的.

**<u>第一步:</u>** $$F$$ 是全函子, 当且仅当 $$F$$ 关于全体 $$\rho_n:\Bbbk\oplus\Bbbk\to\mathcal{D}^n$$ 具有右提升性质. 这一步与Dwyer–Kan模型结构的情形是一样的. 实际上, 由dévissage不难证明 $$F^{\mathrm{pretr}}:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{B}^{\mathrm{pretr}}$$ 也是全函子.

**<u>第二步:</u>** 若 $$F$$ 关于所有的 $$I_n(r_1,\cdots,r_n):\mathcal{M}_n(r_1,\cdots,r_n)\to\Cone^h_n(r_1,\cdots,r_n)$$ 具有右提升性质, 则 $$F$$ 是hecfibration. 为此, 任取一个扭曲复形 $$E\in\mathcal{A}^{\mathrm{pretr}}$$, 一个对象 $$Y'\in\mathcal{B}$$ 和一个同伦等价 $$f':F(E)\to Y'$$. $$E$$ 是由一个dg函子 $$\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 给出的, 且由存在同伦等价 $$f':F(E)\to Y'$$ 可知该dg函子可以延拓为dg函子 $$\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{B}$$, 使得 $$2_{\mathcal{K}}\mapsto Y'$$, $$\alpha\mapsto f'$$. 于是我们有交换图表

$$
\begin{CD}
\mathcal{M}_n(r_1,\cdots,r_n) @>>> \mathcal{A}\\
@V{I_n(r_1,\cdots,r_n)}VV @VV{F}V\\
\Cone^h_n(r_1,\cdots,r_n) @>>{H'}> \mathcal{B}
\end{CD}
$$

则 $$H'$$ 的提升给出了对象 $$Y\in\mathcal{A}$$ 和一个同伦等价 $$f:E\to Y$$, 使得 $$Ff=f'$$.

**<u>第三步:</u>** 若 $$F$$ 是hecfibration, 则 $$F$$ 关于 $$I_n(r_1,\cdots,r_n)$$ 具有右提升性质. 实际上, 给定上面那个交换图表, 等价于给定一个扭曲复形 $$E\in\mathcal{A}^{\mathrm{pretr}}$$, 一个对象 $$Y'\in\mathcal{B}$$ 和一个dg函子 $$\mathcal{K}\to\mathcal{B}^{\mathrm{pretr}}$$ 使得 $$1_{\mathcal{K}}\mapsto F(E)$$, $$2_{\mathcal{K}}\mapsto Y'$$, $$\alpha\mapsto f'$$. 根据Kontsevich引理, 给出这个dg函子, 等价于给出 $$\Cone(f')$$ 的一个收缩同伦 $$c'$$. 由于 $$F$$ 是hecfibration, 所以存在同伦等价 $$f:E\to Y$$ 使得 $$Ff=f'$$. 而 $$F_!:\op{\mathscr{E}nd}_{\mathcal{A}}(\Cone(f))\to\op{\mathscr{E}nd}_{\mathcal{B}}(\Cone(f'))$$ 是满的拟同构, 所以 $$c'$$ 能提升为 $$\Cone(f')$$ 的一个收缩 $$c$$. 于是 $$c$$ 给出了一个dg函子 $$\mathcal{K}\to\mathcal{A}^{\mathrm{pretr}}$$ 使得 $$1_{\mathcal{K}}\mapsto E$$, $$2_{\mathcal{K}}\mapsto Y$$, $$\alpha\mapsto f$$. 这些数据又唯一确定了一个dg函子 $$H:\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{A}$$. 显然 $$H$$ 是 $$H'$$ 的一个提升. **[证毕]**

## 证明 $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{inj}$$ $$=$$ $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{ec}}$$

**[引理]** $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{inj}=\mathsf{Surj}=\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{ec}}$$, 这里 $$\mathsf{Surj}$$ 的定义和[Dwyer–Kan情形]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }}#dk-i-inj)一样.

**[证明]** 分为两步.

**<u>第一步:</u>** $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{inj}=\mathsf{Surj}$$. 因为 $$\mathcal{I}_{\mathrm{ec}}=\mathcal{I}_{\mathrm{DK}}$$, 所以论证也和[Dwyer–Kan情形]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }}#dk-i-inj)一样.

**<u>第二步:</u>** $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{ec}}=\mathsf{Surj}$$. 考虑函子 $$F:\mathcal{A}\to\mathcal{B}$$.

- 一方面, 假设 $$F\in\mathsf{Surj}$$. 则显然 $$F$$ 是拟等价, 从而是预三角等价, 即 $$F\in\mathsf{Weq}_{\mathrm{ec}}$$. 还需证明 $$F\in\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}$$, 即 $$F$$ 是纤维化. 为此, 任取 $$\mathcal{A}$$ 上的扭曲复形 $$E$$ 和一个同伦等价 $$f':F(E)\to Y'$$. 我们取一个对象 $$Y\in\mathcal{A}$$ 使得 $$F(Y)=Y'$$. 由dévissage, 不难验证 $$F^{\mathrm{pretr}}:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{B}^{\mathrm{pretr}}$$ 在态射复形上仍是满的拟同构. 所以我们可以取 $$f'\in\mathcal{B}^{\mathrm{pretr}}(F(E),Y')$$ 的一个 $$0$$-次闭原像 $$f\in\mathcal{A}^{\mathrm{pretr}}(E,Y)$$, 从而 $$f:E\to Y$$ 是同伦等价, 且 $$Ff=f'$$.
- 另一方面, 假设 $$F\in\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{ec}}$$. 则 $$F\in\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}$$, 从而 $$F$$ 是全函子. 再由 $$F\in\mathsf{Weq}_{\mathrm{ec}}$$ 可知 $$F$$ 在态射复形上是满的拟同构. 还需证明 $$F$$ 在对象上是满射. 对任意 $$Y'\in\mathcal{B}$$, 由 $$F^{\mathrm{pretr}}:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{B}^{\mathrm{pretr}}$$ 是拟等价可知存在 $$\mathcal{A}$$ 上的扭曲复形 $$E$$ 和同伦等价 $$f':F(E)\to Y'$$. 由 $$F\in\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}=\mathsf{Fib}_{\mathrm{ec}}$$ 可知存在 $$Y\in\mathcal{A}$$ 和同伦等价 $$f:E\to Y$$ 使得 $$Ff=f'$$, 特别地我们有 $$F(Y)=Y'$$. **[证毕]**

## 证明 $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{cell}$$ $$\subseteq$$ $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{cof}\cap\mathsf{Weq}_{\mathrm{ec}}$$

**[引理]** $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{cell}\subseteq\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{cof}$$.

**[证明]** 因为 $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{cof}$$ 关于推出和超限复合封闭, 所以只需证明 $$\mathcal{J}_{\mathrm{ec}}\subseteq\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{cof}$$, 为此只需证明 $$\mathcal{J}_{\mathrm{ec}}$$ 关于 $$\mathcal{I}_{\mathrm{ec}}\text{-}\mathrm{inj}=\mathsf{Surj}$$ 具有左提升性质. 但我们已经证明了 $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{ec}}=\mathsf{Surj}$$. **[证毕]**

**[引理]** $$\mathcal{J}_{\mathrm{ec}}\text{-}\mathrm{cell}\subseteq\mathsf{Weq}_{\mathrm{ec}}$$.

**[证明]** 首先注意到 $$\mathsf{Weq}_{\mathrm{ec}}$$ 关于超限复合封闭, 这是因为

- 取预三角包络与滤过余极限可交换. **[证明提示]** 滤过余极限的态射复形具有较为简单的刻画 (这个刻画有待在前文中补充). 而扭曲复形的定义只涉及有限个态射, 因此与滤过余极限是相容的!
- $$\mathrm{H}^\bullet:\mathsf{dgCat}\to\mathsf{grCat}$$ 与滤过余极限可交换.
- 从而取三角包络 $$(-)^{\mathrm{tr}}=\mathrm{H}^0((-)^{\mathrm{pretr}})$$ 也与滤过余极限可交换, 也就与超限复合交换.

所以我们只需证明 $$\mathcal{J}_{\mathrm{ec}}$$ 中dg函子的推出仍是预三角等价. 分为两步.

**<u>第一步:</u>** 对于 $$\rho_n:\Bbbk\oplus\Bbbk\to\mathcal{D}^n$$, 我们在[Dwyer–Kan情形]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }}#dk-j-cell)情形已经证明了 $$\rho_n$$ 的推出属于 $$\mathsf{Weq}_{\mathrm{DK}}$$. 

**<u>第二步:</u>** 对于 $$I_n(r_1,\cdots,r_n)$$, 考虑推出图表

$$
\begin{CD}
\mathcal{M}_n(r_1,\cdots,r_n) @>>> \mathcal{A}\\
@V{I_n(r_1,\cdots,r_n)}VV @VV{F}V\\
\Cone^h_n(r_1,\cdots,r_n) @>>> \mathcal{B}.
\end{CD}
$$

此图给出了一个扭曲复形 $$E\in\mathcal{A}^{\mathrm{pretr}}$$, 一个对象 $$Y'\in\mathcal{B}$$ 和一个同伦等价 $$f':F(E)\to Y'$$.

- 证明 $$F:\mathcal{A}\to\mathcal{B}$$ 是拟全忠实的. 考虑如下交换图表 (为了美观, 省略了参数 $$(r_1,\cdots,r_n)$$):

  $$
  \xymatrix{
    &&& \mathcal{M}_n\ar[rr]\ar[ld]\ar[dd] && \mathcal{A}\ar[dd]^{F}\ar[ld]\\
    \Bbbk\ar[rr]\ar[dd]_{\sigma} && \Cone_n\ar[rr]\ar[dd] && \mathcal{A}'\ar[dd]^(.3){F'}\\
    &&& \Cone^h_n\ar[rr]\ar[ld] && \mathcal{B}\ar[ld]\\
    \mathcal{K}\ar[rr] && \Cone_n\amalg_\Bbbk\mathcal{K}\ar[rr] && \mathcal{B}'
  }
  $$
  
  这里, 左边的正方形是推出, 右边正方体的上下前后四个面也是推出. 于是

  - $$\mathcal{A}'$$ 是 $$\mathcal{A}^{\mathrm{pretr}}$$ 中由 $$\mathcal{A}$$ 的对象和 $$E$$ 构成的dg全子范畴. 显然 $$\mathcal{A}\to\mathcal{A}'$$ 是全忠实的;
  - $$\mathcal{B}'$$ 是对 $$\mathcal{A}'$$ 添加一个新对象 $$Y'$$ 和一个同伦等价 $$f':F(E)\to Y'$$ 得到的;
  - $$\mathcal{B}$$ 是 $$\mathcal{B}'$$ 的一个dg全子范畴, 由 $$\mathcal{A}$$ 中对象和 $$Y'$$ 构成.
  - $$F$$ 是 $$F'$$ 的限制函子.

  于是我们只需证明 $$F'$$ 是拟全忠实的. 实际上, $$F'$$ 是 $$\sigma$$ 的推出, 所以只需用[Dwyer–Kan情形的结论]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }}#dk-j-cell)即可.

- 证明 $$F^{\mathrm{tr}}:\mathcal{A}^{\mathrm{tr}}\to\mathcal{B}^{\mathrm{tr}}$$ 是本质满的. 由 $$F$$ 拟全忠实, 可知 $$F^{\mathrm{tr}}$$ 全忠实, 所以 $$F^{\mathrm{tr}}$$ 的本质像是 $$\mathcal{B}^{\mathrm{tr}}$$ 的一个三角子范畴. 而 $$F^{\mathrm{tr}}$$ 是由 $$\mathcal{B}$$ 的对象三角生成的, 于是我们只需证明 $$\mathcal{B}$$ 的对象落在 $$F^{\mathrm{tr}}$$ 的本质像中. 这是显然的. **[证毕]**

# 同伦范畴 $$\mathsf{Hec}$$

- 我们记 $$\mathsf{Hec}=\mathsf{dgCat}[\text{ptr.e.}^{-1}]$$ 为 $$\mathsf{dgCat}$$ 关于等锥模型结构的同伦范畴, 其中 $$\text{ptr.e.}$$ 是全体预三角等价dg函子构成的态射类.
- 纤维替换:
  - dg范畴 $$\mathcal{A}$$ 的纤维替换, 是典范嵌入函子 $$\mathcal{A}\to\mathcal{A}^{\mathrm{pretr}}$$.
  - 一个dg范畴 $$\mathcal{A}$$ 是纤维对象, 当且仅当典范嵌入 $$\mathcal{A}\to\mathcal{A}^{\mathrm{pretr}}$$ 是拟等价.
- 余纤维替换:
  - dg范畴 $$\mathcal{A}$$ 的余纤维替换, 是[半自由分解]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }}#cofibrant-replacement).
  - 一个dg范畴 $$\mathcal{A}$$ 是余纤维对象, 当且仅当它dg同构于一个半自由dg范畴的收缩.

**[定理]** 记 $$\mathsf{dgCat}_{\mathrm{DK}}$$ 和 $$\mathsf{dgCat}_{\mathrm{ec}}$$ 分别是带 Dwyer--Kan 模型结构和等锥模型结构的 $$\mathsf{dgCat}$$. 则

1. 我们有Quillen伴随 $$\id\dashv\id:\mathsf{dgCat}_{\mathrm{DK}}\to\mathsf{dgCat}_{\mathrm{ec}}$$.
2. 它的导出伴随自然同构于 $$\op{can}\dashv(-)^{\mathrm{pretr}}:\mathsf{Hqe}\to\mathsf{Hec}$$, 其中 $$\op{can}$$ 是典范函子.
3. 右伴随 $$(-)^{\mathrm{pretr}}$$ 是全忠实的, 从而我们有反射局部化 $$\mathsf{Hqe}[\text{ptr.e.}^{-1}]\cong\mathsf{Hec}$$ 以及范畴等价 $$\mathsf{Hqe}_{\mathrm{pretr}}\cong\mathsf{Hec}$$, 其中 $$\mathsf{Hqe}_{\mathrm{pretr}}$$ 是全体预三角dg范畴构成的 $$\mathsf{Hqe}$$ 的全子范畴.

**[证明]**

1. 恒等函子当然构成伴随对. 且显然 $$\id:\mathsf{dgCat}_{\mathrm{DK}}\to\mathsf{dgCat}_{\mathrm{ec}}$$ 保持余纤维化 (因为 $$\mathcal{I}_{\mathrm{DK}}=\mathcal{I}_{\mathrm{ec}}$$) 和平凡余纤维化 (因为 $$\mathsf{Weq}_{\mathrm{DW}}\subseteq\mathsf{Weq}_{\mathrm{ec}}$$). 所以这是一个Quillen伴随.
2. 根据导出伴随对的定义, 左伴随 $$\id$$ 的左导出函子是先作余纤维替换, 再复合局部化函子. 但两个模型结构具有相同的余纤维化、平凡纤维化、余纤维替换, 所以在自然同构意义下, 左导出函子就是恒等函子复合局部化函子 $$\mathop{can}$$. 类似地, 右伴随是先取预三角包络再局部化. 这就是所声称的伴随对.
3. 只需注意到余单位态射 $$\varepsilon:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{A}$$ 是同构即可. 剩下的都是标准事实的推论, 参见[《Calculus of Fractions and Homotopy Theory》](https://link.springer.com/book/10.1007/978-3-642-85844-4)§1.1. **[证毕]**

# 习题

1. 设 $$\mathcal{A}$$ 是dg范畴. 则全体dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 一一对应于 $$\mathcal{A}$$ 上全体形如 $$(\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij})_{1\leq j<i\leq n})$$ 的扭曲复形.

   **[证明]** 当 $$n=0$$ 时, 唯一的dg函子 $$F:\varnothing\to\mathcal{A}$$ 对应于空扭曲复形. 下面假设 $$n\geq1$$.
   
   给定一个dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$, 我们定义一个扭曲复形 $$E$$, 使得 $$E_i=F(i)$$, $$q_{ij}=F(\tilde q_{ij})[r_i-r_j]\in\mathcal{A}(E_j,E_i)[r_i-r_j]^1$$. 我们来验证 $$F\mapsto E=(\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij}))$$ 是双射.
   - 良定义性: 首先证明 $$E$$ 是一个扭曲复形. 为此, 必须验证 $$q$$ 满足Maurer--Cartan方程 $$d(q)+q^2=0$$. 我们有
     
     $$
     \begin{gathered}
        (d(q))_{ij}
        =d(F(\tilde q_{ij})[r_i-r_j])
        =(-1)^{r_i-r_j}F(d\tilde q_{ij})[r_i-r_j],\\
        (q^2)_{ij}
        =\sum_{k=1}^nF(\tilde q_{ik})[r_i-r_k]\operatorname{\tilde\circ}F(\tilde q_{kj})[r_k-r_j]
        =\sum_{k=1}^n(-1)^{r_k-r_j}F(\tilde q_{ik}\tilde q_{kj})[r_i-r_j].
     \end{gathered}
     $$
     
     于是由 $$d\tilde q_{ij}$$ 的定义可知 $$d(q)+q^2=0$$. 得证.
   - 我们给出逆映射. 对于 $$\mathcal{A}$$ 上的扭曲复形 $$E=(\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij}))$$, 定义一个dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$, 使得 $$F(i)=E_i$$, $$F(\tilde q_{ij})=q_{ij}[r_j-r_i]\in\mathcal{A}(E_j,E_i)^{r_i-r_j+1}$$. 直接计算不难验证: Maurer--Cartan方程意味着 $$F$$ 与微分相同. 因此 $$E\mapsto F$$ 是良定义的. 显然这是映射 $$F\mapsto E$$ 的逆映射. **[证毕]**
2. 给定dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$, 设它给出的扭曲复形为 $$E=(\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij})_{1\leq j<i\leq n})$$, 并指定对象 $$A\in\mathcal{A}$$. 则存在集合双射 $$\{F$$ 的延拓 $$\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 使得 $$2_{\mathcal{K}}\mapsto A\}\leftrightarrow\{$$dg函子 $$\mathcal{K}\to\mathcal{A}^{\mathrm{pretr}}$$ 使得 $$X_n\mapsto E$$, $$2_{\mathcal{K}}\mapsto A\}$$.

   **[证明]** $$n=0$$ 的情形留给读者, 下面假设 $$n\geq1$$. 先做一些准备工作. 记 $$u_i=(0,\cdots,\id_{i}[r_i],0,\cdots,0)^{\mathrm{T}}:i\to X_n$$, $$v_i=(0,\cdots,(-1)^{r_i}\id_{i}[-r_i],0,\cdots,0)^{\mathrm{T}}:X_n\to i$$ 为 $$\Cone_n(r_1,\cdots,r_n)$$ 中的典范态射. 不难验证 $$\vert u_i\vert=-r_i$$, $$\vert v_i\vert=r_i$$, 且 $$v_iu_j=\delta_{ij}\id_i$$, $$\sum_{i=1}^nu_iv_i=\id_{X_n}$$, 这里的乘积采用扭曲复合; $$v_i$$ 定义中的符号正是为了抵消扭曲复合所产生的符号.
   - 给定 $$F$$ 的一个延拓, 即一个dg函子 $$\tilde F:\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 使得 $$\tilde F\circ I_n(r_1,\cdots,r_n)=F$$ 且 $$\tilde F(2_{\mathcal{K}})=A$$. 我们来构造一个dg函子 $$G:\mathcal{K}\to\mathcal{A}^{\mathrm{pretr}}$$:
     - 在对象上, $$G(1_{\mathcal{K}})=E$$, $$G(2_{\mathcal{K}})=A$$;
     - 在态射上, $$G(\alpha)=(\tilde F(\alpha\circ u_1)[-r_1],\cdots,\tilde F(\alpha\circ u_n)[-r_n])$$, $$G(\beta)=(\tilde F(v_1\circ\beta)[r_1],\cdots,\tilde F(v_n\circ\beta)[r_n])^{\mathrm{T}}$$, $$G(h_1)=((-1)^{r_j}\tilde F(v_i\circ h_1\circ u_j)[r_i-r_j])_{i,j}$$, $$G(h_2)=\tilde F(h_2)$$, $$G(\gamma)=(\tilde F(\gamma\circ u_1)[-r_1],\cdots,\tilde F(\gamma\circ u_n)[-r_n])$$.
   
     简单来说, 就是用 $$\tilde F:\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{A}$$ 的信息把 $$G$$ 重新组装起来. 不难验证 $$G$$ 是一个dg函子, 从而我们得到了一个良定义的映射 $$\tilde F\mapsto G$$.
   - 给定一个dg函子 $$G:\mathcal{K}\to\mathcal{A}^{\mathrm{pretr}}$$ 使得 $$X_n\mapsto E$$, $$2_{\mathcal{K}}\mapsto A$$. 则 $$E$$ 确定了一个dg函子 $$F:\mathcal{M}_n(r_1,\cdots,r_n)\to\mathcal{A}$$. 我们直接作 $$F$$ 与dg函子 $$\Bbbk\to\mathcal{K}$$, $$1\mapsto1_{\mathcal{K}}$$ 的推出 $$\Cone_n(r_1,\cdots,r_n)\amalg_\Bbbk\mathcal{K}\to\mathcal{A}$$, 再取限制 $$\tilde F:\Cone^h_n(r_1,\cdots,r_n)\to\mathcal{A}$$. 这样就定义了一个映射 $$G\mapsto\tilde F$$.
   - 经过一个繁琐的验证, 可知上述两个映射是互逆的. **[证毕]**
3. 当 $$n=1$$ 时, 我们有 $$\Cone^h_1(r_1)\cong\mathcal{K}_{-r_1}$$. 这里 $$\mathcal{K}_n$$ 为由dg箭图 <span markdown="0">$$\begin{xy}(0,0)*+{1}="1",(30,0)*+{2}="2",\ar@<2.5pt> "1";"2" |\alpha\ar@<2.5pt> "2";"1" ^\beta\ar@(dl,ul) "1";"1" ^{h_1}\ar@(ur,dr) "2";"2" ^{h_2}\ar@/^1.5em/"1";"2" ^\gamma\end{xy}$$</span> 生成的dg范畴, 其中:
   - $$\vert\alpha\vert=n$$, $$\vert\beta\vert=-n$$, $$\vert h_1\vert=\vert h_2\vert=-1$$, $$\vert\gamma\vert=n-2$$;
   - $$d(\alpha)=0$$, $$d(\beta)=0$$;
   - $$d(h_1)=\beta\circ\alpha-\id_1$$, $$(-1)^nd(h_2)=\id_2-\alpha\circ\beta$$, $$(-1)^nd(\gamma)=-h_2\circ\alpha-\alpha\circ h_1$$.
   
   **[证明]** 这题比较简单, 留给读者自己完成.


------