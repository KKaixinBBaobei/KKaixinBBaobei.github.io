---
layout: post
title: dgCat中的范畴构造
permalink: /Notes/dg-categories/categorical-constructions/
math: true
---

引入范畴记号:
- $$\mathsf{Cat}$$: 全体小范畴与函子的范畴.
- $$\Bbbk\text{-}\mathsf{Cat}$$: 全体小 $$\Bbbk$$-线性范畴与 $$\Bbbk$$-线性函子的范畴.
- $$\mathsf{grCat}_\Bbbk$$: 全体小分次 $$\Bbbk$$-范畴与分次函子的范畴 (通常省略下标 $$\Bbbk$$).
- $$\mathsf{dgCat}_\Bbbk$$: 全体小dg $$\Bbbk$$-范畴与dg函子的范畴 (通常省略下标 $$\Bbbk$$).

# 极限的刻画

- 记号约定: 对于一个指标范畴 $$\mathcal{I}$$ 和一个函子 $$F:\mathcal{I}\to\mathcal{C}$$, 我们记 $$F_i$$ 为 $$i\in\mathcal{I}$$ 的像对象, 记 $$F_\alpha:F_i\to F_j$$ 为态射 $$\alpha:i\to j$$ 对应的像态射.
- 小范畴的范畴 $$\mathsf{Cat}$$ 是完备的. 图表 $$\mathcal{C}:\mathcal{I}\to\mathsf{Cat}$$ 的极限 $$\lim_\mathcal{I}\mathcal{C}$$ 刻画如下:
  - 对象: $$\op{Obj}(\lim_\mathcal{I}\mathcal{C})$$ $$=$$ $$\lim_{i\in\mathcal{I}}\op{Obj}(\mathcal{C}_i)$$ $$=$$ $$\{(X_i)_{i\in\mathcal{I}}\mid X_i\in\op{Obj}(\mathcal{C}_i)$$, 且对 $$\mathcal{I}$$ 中任意态射 $$\alpha:i\to j$$ 有 $$\mathcal{C}_\alpha(X_i)=X_j\}$$.
  - 态射: $$\Hom_{\lim_\mathcal{I}\mathcal{C}}((X_i)_{i\in\mathcal{I}},(Y_i)_{i\in\mathcal{I}})$$ $$=$$ $$\lim_\mathcal{i\in I}\mathcal{C}_i(X_i,Y_i)$$ $$=$$ $$\{(f_i)_{i\in\mathcal{I}}\mid f_i\in\mathcal{C}_i(X_i,Y_i)$$, 且对 $$\mathcal{I}$$ 中任意态射 $$\alpha:i\to j$$ 有 $$\mathcal{C}_\alpha(f_i)=f_j\}$$. 这里态射集的极限是集合范畴 $$\mathsf{Set}$$ 中取的.
  - 复合: 逐分量复合.
- 小 $$\Bbbk$$-线性范畴 $$\Bbbk\text{-}\mathsf{Cat}$$ 是完备的. 图表 $$\mathcal{C}:\mathcal{I}\to\Bbbk\text{-}\mathsf{Cat}$$ 的极限 $$\lim_\mathcal{I}\mathcal{C}$$ 刻画同 $$\mathsf{Cat}$$ 的情形, 但此处态射集的极限是在 $$\Bbbk$$-模范畴中取的.
- 小分次范畴的范畴 $$\mathsf{grCat}$$ 是完备的. 图表 $$\mathcal{A}:\mathcal{I}\to\mathsf{grCat}$$ 的极限 $$\lim_\mathcal{I}\mathcal{A}$$ 刻画同 $$\mathsf{Cat}$$ 的情形, 但此处态射集的极限是在分次 $$\Bbbk$$-模范畴 $$\mathcal{G}_{\mathrm{gr}}(\Bbbk)$$ 中取的.
- 小dg范畴的范畴 $$\mathsf{dgCat}$$ 是完备的. 图表 $$\mathcal{A}:\mathcal{I}\to\mathsf{dgCat}$$ 的极限 $$\lim_\mathcal{I}\mathcal{A}$$ 刻画同 $$\mathsf{Cat}$$ 的情形, 但此处态射集的极限是在dg $$\Bbbk$$-模范畴 $$\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$ 中取的. 注: 遗忘函子 $$\mathsf{dgCat}\to\mathsf{grCat}$$ 保持极限.

# 箭图语言

## 箭图

- 一个 **[箭图]** 是一个四元组 $$Q=(Q_0,Q_1;s,t)$$, 其中:
  - $$Q_0,Q_1$$ 是两个集合, 分别称为 $$Q$$ 的 **[顶点集]** 和 **[箭向集]**;
  - $$s,t:Q_1\to Q_0$$ 是两个映射, 分别称为 $$Q$$ 的 **[起点映射]**, **[终点映射]**. 对于 $$\alpha\in Q_1$$, 我们将 $$s(\alpha),t(\alpha)$$ 分别称为 $$\alpha$$ 的 **[起点]**, **[终点]**. 我们记 $$Q_{i,j}$$ 为全体从 $$i$$ 到 $$j$$ 的箭向构成的子集.
- 给定箭图 $$Q$$.
  - $$Q$$ 上的一条 **[道路]**, 是一个由箭向构成的有限序列 $$p=\alpha_n\cdots\alpha_1$$ ($$n\geq0$$), 其中 $$t(\alpha_i)=s(\alpha_{i+1})$$ 恒成立. 此时我们定义 $$p$$ 的起点为 $$s(p)=s(\alpha_1)$$, 终点为 $$t(p)=t(\alpha_n)$$. 我们用 $$p:i\leadsto j$$ 表示 $$p$$ 是一条从 $$i$$ 到 $$j$$ 的道路.
  - 在上述定义中, 当 $$n=0$$ 时, 我们称 $$p$$ 是一条 **[常值道路]**. 所有的常值道路一一对应于 $$Q_0$$. 顶点 $$i$$ 给出的常值道路记为 $$e_i$$, 我们规定其起点和终点 $$s(e_i)=t(e_i)=i$$. 注意: 常值道路虽然是一个空序列, 但仍指定了起点和终点.
  - 两条道路 $$p=\alpha_m\cdots\alpha_1:i\leadsto j$$, $$q=\beta_n\cdots\beta_1:j'\leadsto k$$ 的 **[复合]**, 定义如下:
    - 若 $$j\ne j'$$, 则 $$p,q$$ 不可复合;
    - 若 $$j=j'$$, 则 $$p,q$$ 的复合定义为 $$qp=\beta_n\cdots\beta_1\alpha_m\cdots\alpha_1:i\leadsto k$$.
- 我们定义 **[箭图范畴]** $$\mathsf{Quiv}$$:
  - 对象: 全体箭图;
  - 态射: 箭图态射. 一个 **[箭图态射]** $$f:Q\to Q'$$ 由下列数据构成:
    - 一个映射 $$f_0:Q_0\to Q'_0$$;
    - 一个映射 $$f_1:Q_1\to Q'_1$$, 使得对任意 $$Q$$ 中的箭向 $$\alpha:i\to j$$, 它被映为箭向 $$f_1(\alpha):f_0(i)\to f_0(j)$$.
- 我们有一个伴随对 $$\op{Path}\dashv\op{Forget}:\mathsf{Quiv}\to\mathsf{Cat}$$, 其中:
  - $$\op{Path}:\mathsf{Quiv}\to\mathsf{Cat}$$ 称为 **[路范畴函子]**, 它将一个箭图 $$Q$$ 对应为它的 **[路范畴]** $$\op{Path}(Q)$$, 其构造如下:
    - 对象: $$Q$$ 的顶点;
    - 态射: $$\Hom_{\mathsf{Path}(Q)}(i,j)$$ 是全体从 $$i$$ 到 $$j$$ 的道路构成的集合;
    - 复合: 由道路的复合给出.
  - $$\op{Forget}:\mathsf{Cat}\to\mathsf{Quiv}$$ 是遗忘函子, 它将一个范畴 $$\mathcal{C}$$ 映为它给出的箭图, 其顶点就是 $$\mathcal{C}$$ 的对象, 箭向就是 $$\mathcal{C}$$ 的态射.
  - 这个伴随对给出了路范畴的如下泛性质: 给定箭图 $$Q$$ 和范畴 $$\mathcal{D}$$, 则对任意箭图态射 $$f:Q\to\op{Forget}(\mathcal{D})$$, 在自然同构意义下存在唯一的函子 $$F:\op{Path}(Q)\to\mathcal{D}$$, 使得 $$F\circ\eta_Q=f$$, 这里 $$\eta:Q\to\op{Forget}(\op{Path}(Q))$$ 为单位态射. 因此我们也称 $$\op{Path}(Q)$$ 为由 $$Q$$ 生成的 **[自由范畴]**.

## $\Bbbk$-线性路范畴

- 我们也有一个伴随对 $$\op{\Bbbk Path}\dashv\op{Forget}:\mathsf{Quiv}\to\Bbbk\text{-}\mathsf{Cat}$$, 其中:
  - $$\op{\Bbbk Path}:\mathsf{Quiv}\to\Bbbk\text{-}\mathsf{Cat}$$ 称为 **[$$\Bbbk$$-线性路范畴函子]**, 它将一个箭图 $$Q$$ 对应为它的 **[$$\Bbbk$$-线性路范畴]** $$\op{\Bbbk Path}(Q)$$, 其构造与 $$\mathsf{Path}(Q)$$ 类似, 但态射空间 $$\Hom_{\mathsf{\Bbbk Path}(Q)}(i,j)$$ 是以 $$\Hom_{\mathsf{Path}(Q)}(i,j)$$ 为基的自由 $$\Bbbk$$-模. $$\op{\Bbbk Path}(Q)$$ 称为由 $$Q$$ 生成的 **[自由 $$\Bbbk$$-范畴]**.
  - $$\op{Forget}:\Bbbk\text{-}\mathsf{Cat}\to\mathsf{Quiv}$$ 是显然的遗忘函子.
- $\Bbbk$-线性路范畴 $$\op{\Bbbk Path}(Q)$$ 态射空间的一个刻画: 对于 $i,j\in Q$, 我们有 $$\op{\Bbbk Path}(Q)(i,j)=\bigoplus_{m\geq1}\op{\Bbbk Path}(Q)^{(m)}(i,j)$$, 其中
  
  $$
  \op{\Bbbk Path}(Q)^{(m)}(i,j)
  =\begin{cases}
  \Bbbk Q_{i,j}, & m=1,\\
  \bigoplus_{k_2,\cdots,k_{m-1}\in Q_0}\Bbbk Q_{k_{m-1},j}\otimes\Bbbk Q_{k_{m-2},k_{m-1}}\otimes\cdots\otimes\Bbbk Q_{k_2,k_3}\otimes\Bbbk Q_{i,k_2}, & m\geq2.
  \end{cases}
  $$

## 分次箭图

- 一个 **[分次箭图]** 是一个箭图 $$Q=(Q_0,Q_1;s,t)$$ 连同一个 **[次数映射]** $$\vert -\vert :Q_1\to\mathbb{Z}$$.
  - 此时, $$Q$$ 上一条道路 $$p=(\alpha_n,\cdots,\alpha_1)$$ 的次数定义为 $$\vert p\vert =\sum_{i=1}^n\vert\alpha_i\vert $$.
  - 我们可以定义 **[分次箭图的范畴]** $$\mathsf{grQuiv}$$.
- 我们有一个伴随对 $$\op{grPath}\dashv\op{Forget}:\mathsf{grQuiv}\to\mathsf{grCat}$$, 其中:
  - $$\op{grPath}:\mathsf{grQuiv}\to\mathsf{grCat}$$ 称为 **[分次路范畴函子]**, 它将一个分次箭图 $$Q$$ 对应为它的 **[分次路范畴]** $$\op{grPath}(Q)$$, 其构造如下:
    - 对象: $$Q$$ 的顶点;
    - 态射: $$\Hom_{\mathsf{Path}(Q)}(i,j)$$ 是以全体从 $$i$$ 到 $$j$$ 的道路为基生成的分次自由 $$\Bbbk$$-模;
    - 复合: 由道路的复合给出.
  - $$\op{Forget}:\mathsf{grCat}\to\mathsf{grQuiv}$$ 是显然的遗忘函子.
  - 这个伴随对给出了路范畴的如下泛性质: 给定分次箭图 $$Q$$ 和分次范畴 $$\mathcal{D}$$, 则对任意分次箭图态射 $$f:Q\to\op{Forget}(\mathcal{D})$$, 存在唯一的分次函子 $$F:\op{grPath}(Q)\to\mathcal{D}$$, 使得 $$F\circ\eta_Q=f$$, 这里 $$\eta:Q\to\op{Forget}(\op{grPath}(Q))$$ 为单位态射. 因此 $$\op{grPath}(Q)$$ 称为由 $$Q$$ 生成的 **[自由分次范畴]**.

## dg箭图

- 一个 **[dg箭图]** 是一个分次箭图 $$Q$$ 连同分次路范畴 $$\op{grPath}(Q)$$ 的每个态射空间上的一个微分 $$d$$, 使得 $$(\op{grPath}(Q),d)$$ 成为一个dg范畴. 实际上, $$d$$ 完全由它在每个箭向上的取值确定, 因此我们也将 $$d$$ 视为一个定义在 $$Q_1$$ 上的映射. 我们规定由dg箭图 $$(Q,d)$$ 给出的dg范畴为 $$\op{dgPath}(Q,d)=(\op{grPath}(Q),d)$$.
  - 例: 考虑dg箭图 <span markdown="0">$Q=\Bigg(\begin{xy}(0,0)*+{1}="1",(20,0)*+{2}="2",(40,0)*+{3}="3",\ar"1";"2"_\alpha\ar"2";"3"_\beta\ar@/^1em/"1";"3"^\gamma\end{xy}\Bigg)$</span>, 其中 $\vert\alpha\vert =\vert\beta\vert =0$, $\vert\gamma\vert =-1$, $d(\alpha)=d(\beta)=0$, $d(\gamma)=\beta\alpha$.

# 余极限的刻画

- $$\mathsf{Cat}$$ 是余完备的. 图表 $$\mathcal{C}:\mathcal{I}\to\mathsf{Cat}$$ 的余极限 $$\colim_{\mathcal{I}}\mathcal{C}$$ 刻画如下:
  - 对象: $$\op{Obj}(\op{colim}_\mathcal{I}\mathcal{C})$$ $$=$$ $$\colim_{i\in\mathcal{I}}\op{Obj}(\mathcal{C}_i)$$ $$=$$ $$\coprod_{i\in\mathcal{I}}\op{Obj}(\mathcal{C}_i)\big/\!\sim$$, 这里 $$\sim$$ 是如下定义的等价关系: 首先, 对于任意对象 $$X_i\in\mathcal{C}_i$$ 和态射 $$\alpha:i\to j$$, 规定 $$X_i\sim C_\alpha(X_i)$$; 然后将 $$\sim$$ 扩展为等价关系, 仍记为 $$\sim$$. 我们用 $$[X_i]$$ 表示对象 $$X_i\in\mathcal{C}_i$$ 所在的等价类.
  - 态射: 考虑箭图 $$Q=(\op{Obj}(\op{colim}_\mathcal{I}\mathcal{C}), \coprod_{i\in\mathcal{I}}\op{Mor}(\mathcal{C}_i);s,t)$$, 其中 $$s,t$$ 分别将一个 $$\mathcal{C}_i$$ 中的态射 $$f_i:X_i\to Y_i$$ 映为 $$[X_i]$$ 和 $$[Y_i]$$. 作路范畴 $$\op{Path}(Q)$$ 的一个商范畴 $$\op{Path}(Q)/\!\sim$$, 其中 $$\sim$$ 是由如下关系生成的同余关系:
    - 对于 $$\mathcal{C}_i$$ 中的两个可复合的态射 $$f_i,g_i$$, 规定 $$g_i\circ f_i\sim g_if_i$$ (这里 $$g_i\circ f_i$$ 是一个长为 $$1$$ 的道路, $$g_if_i$$ 是一个长为 $$2$$ 的道路, 下同);
    - 对于任意对象 $$X_i\in\mathcal{C}_i$$, 规定 $$\id_{X_i}\sim e_{[X_i]}$$;
    - 对任意态射 $$f\in\op{Mor}(\mathcal{C}_i)$$ 和任意态射 $$\alpha:i\to j$$, 规定 $$f\sim \mathcal{C}_\alpha(f)$$.

    我们定义 $$\op{colim}_\mathcal{I}\mathcal{C}=\op{Path}(Q)/\!\sim$$.
  - 复合: 由路范畴的复合和商范畴的构造给出.
- $$\Bbbk\text{-}\mathsf{Cat}$$ 是余完备的. 图表 $$\mathcal{C}:\mathcal{I}\to\Bbbk\text{-}\mathsf{Cat}$$ 的余极限 $$\colim_\mathcal{I}\mathcal{C}$$ 刻画如下:
  - 对象: 与 $$\mathsf{Cat}$$ 的情形一样.
  - 态射: 考虑与 $$\mathsf{Cat}$$ 情形一样的箭图 $$Q=(\op{Obj}(\op{colim}_\mathcal{I}\mathcal{C}), \coprod_{i\in\mathcal{I}}\op{Mor}(\mathcal{C}_i);s,t)$$. 作 $$\Bbbk$$-线性路范畴 $$\op{\Bbbk Path}(Q)$$ 的一个商范畴 $$\op{\Bbbk Path}(Q)/\!\sim$$, 其中 $$\sim$$ 是由如下关系生成的 $$\Bbbk$$-线性理想:
    - $$\mathsf{Cat}$$ 情形的那三组关系;
    - 线性关系: 对于 $$\mathcal{C}_i$$ 中任意两个态射 $$f,g$$ 和任意 $$\lambda,\mu\in\Bbbk$$, 有 $$\lambda f+\mu g=\lambda f+\mu g$$ (左边是把 $$f,g$$ 看成 $$Q$$ 中的两个箭向再做线性组合, 右边是把态射 $$\lambda f+\mu g$$ 看成 $$Q$$ 中的一个箭向).
    - 零关系: $$0=0$$ (左边是一个零态射对应的箭向, 右边是 $$\Bbbk$$-线性路范畴 $$\op{\Bbbk Path}(Q)$$ 中的一个零态射, 这两个 $$0$$ 都有适当的定义域和陪域).
  
    我们定义 $$\op{colim}_\mathcal{I}\mathcal{C}=\op{\Bbbk Path}(Q)/\!\sim$$.
- $$\mathsf{grCat}$$ 是余完备的. 图表 $$\mathcal{A}:\mathcal{I}\to\mathsf{grCat}$$ 的余极限 $$\colim_\mathcal{I}\mathcal{A}$$ 的刻画与 $$\Bbbk\text{-}\mathsf{Cat}$$ 的情形类似, 但此处应改用分次路范畴 $$\op{grPath}(Q)$$ 以加上分次, 商掉同上的五组关系生成的分次理想.
- $$\mathsf{dgCat}$$ 是余完备的. 图表 $$\mathcal{A}:\mathcal{I}\to\mathsf{dgCat}$$ 的余极限 $$\colim_\mathcal{I}\mathcal{A}$$ 的刻画与 $$\mathsf{grCat}$$ 的情形类似, 但此处 $$\sim$$ 改为由如上五组关系生成的dg理想.
  - 注: 遗忘函子 $$\mathsf{dgCat}\to\mathsf{grCat}$$ 保持余极限.

------