---
layout: post
title: $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 的模型结构
permalink: /Notes/A-infinity-algebras/model-structure-on-dgCoalgcn/
math: true
---

# $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 的模型结构

本文内容: 给出余幂零 (无余幺) dg余代数的范畴 $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 上的一个余纤维生成的模型结构.

关于模型范畴的知识, 参见M. Hovey的《[Model Categories](https://www.ams.org/bookstore-getitem/item=SURV-63-S)》.

# 定理表述

**[定理]** 在 $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 上存在一个模型结构 $$(\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$, 其中

- 一个态射 $$f:C\to D$$ 是弱等价, 当且仅当 $$\bar\Omega f$$ 是弱等价;
- 一个态射 $$f:C\to D$$ 是余纤维化, 当且仅当 $$f$$ 是单射;
- 一个态射 $$f:C\to D$$ 是纤维化, 当且仅当 $$f\in(\mathsf{Cof}\cap\mathsf{Weq})^{\perp}$$.

并且, 这个模型结构是由余纤维化生成类 $$\mathcal{I}$$ 和平凡余纤维化生成类 $$\mathcal{J}$$ 余纤维生成的, 其中

- $$\mathcal{I}=\{f:C\to D\mid C,D$$ 是有限维dg余代数, $$f$$ 是单的dg余代数同态$$\}$$;
- $$\mathcal{J}=\{f:C\to D\mid C,D$$ 是至多可数维dg余代数, $$f$$ 是单的dg余代数同态且 $$\bar\Omega f$$ 拟同构$$\}$$.

此外, 杠-余杠伴随 $$\bar\Omega\dashv\bar{\mathrm{B}}:\mathsf{dgCoalg}^{\mathrm{cn}}\to\mathsf{dgAlg}$$ 是一个Quillen伴随.

**[证明策略]** 这里我们省略几个很容易的断言的证明: $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 是完备、余完备的, 所有对象都是小的, 并且弱等价具有“二推三性质”. 接下来, 我们的证明将分为如下五个步骤.

1. 证明 $$\bar\Omega$$ 和 $$\bar{\mathrm{B}}$$ 均保持弱等价;
2. 证明 $$\mathsf{Cof}=\mathcal{I}\text{-}\mathrm{cof}$$, $$\mathsf{Cof}\cap\mathsf{Weq}=\mathcal{J}\text{-}\mathrm{cof}$$;
3. 证明 $$\bar\Omega$$ 和 $$\bar{\mathrm{B}}$$ 分别保持余纤维化和纤维化;
4. 构造函子性分解;
5. 证明提升性质.

## 回顾: $$\mathsf{dgAlg}$$ 的模型结构

本节内容待补充. 参见陈小伍的介绍性文章《[An introduction to model categories with examples](https://arxiv.org/abs/2209.09679)》.

需要介绍标准余纤维化.

# 第一步: 证明 $$\bar\Omega$$ 和 $$\bar{\mathrm{B}}$$ 均保持弱等价

本节的结论本身就很重要, 为此我们对滤过对象做详细的准备.

## 滤过dg代数与滤过dg余代数

我们先给出一系列定义.

- 一个 **[滤过复形]** 是指一个复形 $$X$$ 连带一个 **[滤过]** $$(F_pA)_{i\geq0}$$, 即一列递增的子复形

  $$
  F_0X\subseteq F_1X\subseteq F_2X\subseteq\cdots\subseteq F_pX\subseteq F_{p+1}X\subseteq\cdots,\quad p\in\mathbb{N}.
  $$

  - 若 $$X=\bigcup_{p\geq0}F_pX$$, 则称该滤过为 **[穷竭的]**;
  - 若它既是穷竭的又满足 $$F_0X=0$$, 则称其为 **[容许的]**.
- 一个 **[滤过链映射]** $$f:X\to Y$$ 是一个链映射, 且满足 $$f(F_pX)\subseteq F_pY$$, $$\forall p\in\mathbb{N}$$.
- 全体滤过复形和滤过链映射构成一个幺半范畴, 其中:
  - 两个滤过复形 $$X$$ 与 $$Y$$ 的 **[张量积]** 是复形 $$X\otimes Y$$, 其滤过定义为

    $$
    F_p(X\otimes Y)=\sum_{i+j=p}F_iX\otimes F_jY,\quad\forall p\in\mathbb{N}.
    $$

  - 单位对象是复形 $$\Bbbk$$, 带平凡滤过 $$F_0\Bbbk=\Bbbk$$, $$F_p\Bbbk=\Bbbk$$, $$\forall p\geq1$$.
- 滤过复形 $$X$$ 的 **[平移]** 是复形 $$\Sigma X$$, 其滤过为 $$F_p(\Sigma X)=\Sigma(F_pX)$$.
- 对一个滤过复形 $$X$$, 我们定义

  $$
  \mathrm{Gr}(X)=\bigoplus_{n\geq0}\mathrm{Gr}_n(X),\quad\text{其中}\quad
  \mathrm{Gr}_n(X)=\begin{cases}
    F_0X,&n=0,\\
    F_nX/F_{n-1}X,&n\geq1.
  \end{cases}
  $$

  我们称 $$\mathrm{Gr}(X)$$ 为 $$X$$ 的 **[相伴复形]**, 称 $$\mathrm{Gr}_n(X)$$ 为 $$X$$ 的 **[第 $$n$$ 个相伴复形]**.
  
  - 显然一个滤过链映射 $$f:X\to Y$$ 能诱导链映射 $$\mathrm{Gr}(f):\mathrm{Gr}(X)\to\mathrm{Gr}(Y)$$.
  - 我们有 $$\mathrm{Gr}_n(X\otimes Y)\cong\bigoplus_{i+j=n}\mathrm{Gr}_i(X)\otimes\mathrm{Gr}_j(Y)$$ 以及 $$\mathrm{Gr}(\Sigma X)\cong\Sigma\,\mathrm{Gr}(X)$$.
- 一个滤过链映射 $$f:X\to Y$$ 称为 **[滤过拟同构]**, 如果 $$\mathrm{Gr}(f)$$ 是拟同构.

**[引理]** 设 $$f:X\to Y$$ 是穷竭滤过复形之间的滤过上链映射. 若 $$f$$ 是滤过拟同构, 则 $$f$$ 是拟同构.

**[证明]** 由定义, $$F_0f:F_0X\to F_0Y$$ 是拟同构. 对行正合的交换图

$$
\begin{array}{ccccccccc}
0 & \longrightarrow & F_{n-1}X & \longrightarrow & F_nX & \longrightarrow & \mathrm{Gr}_n(X) & \longrightarrow & 0\\[4pt]
 & & {\scriptstyle F_{n-1}f}\,\big\downarrow & & {\scriptstyle F_nf}\,\big\downarrow & & {\scriptstyle \mathrm{Gr}_n(f)}\,\big\downarrow & & \\[4pt]
0 & \longrightarrow & F_{n-1}Y & \longrightarrow & F_nY & \longrightarrow & \mathrm{Gr}_n(Y) & \longrightarrow & 0
\end{array}
$$

用归纳法与五引理, 可见 $$F_nf:F_nX\to F_nY$$ 对一切 $$n$$ 都是拟同构. 由 $$X,Y$$ 的滤过的穷竭性, 以及正向极限的正合性, 可知 $$f:X\to Y$$ 是拟同构. **[证毕]**

- 一个 **[滤过dg代数]** 是一个dg代数 $$(A,d,\mu)$$ 连同复形 $$(A,d)$$ 的一个滤过 $$(F_pA)_{p\geq0}$$, 使得每个 $$F_pA$$ 都是 $$A$$ 的dg子代数. 特别地, 我们有 $$\mu(F_iA,F_jA)\subseteq F_{i+j}A$$.
  - 全体滤过dg代数的范畴, 记为 $$\mathsf{fdgAlg}$$.
- 一个 **[滤过dg余代数]** 是一个dg余代数 $$(C,d,\Delta)$$ 连同复形 $$(C,d)$$ 的一个滤过 $$(F_pC)_{p\geq0}$$, 使得每个 $$F_pC$$ 都是 $$C$$ 的dg子余代数. 特别地, 我们有 $$\Delta(F_nC)\subseteq\sum_{i+j=n}F_iC\otimes F_jC$$.
  - 全体滤过dg余代数的范畴, 记为 $$\mathsf{fdgCoalg}$$.
  - 若 $$C$$ 的滤过是容许的 (即 $$F_0C=0$$), 则 $$\Delta(F_pC)\subseteq F_{p-1}C\otimes F_{p-1}C$$, 从而 $$\Delta^{(n)}(F_nC)=0$$.
  - 一个余幂零dg余代数 $$C$$ 的 **[本原滤过]** 是 $$C_{[0]}\subseteq C_{[1]}\subseteq C_{[2]}\subseteq C_{[3]}\subseteq\cdots$$, 其中 $$C_{[n]}=\op{Ker}\Delta^{(n+1)}$$. 它是穷竭的容许滤过.
- 设 $$C$$ 是滤过dg余代数, 则 $$\Sigma^{-1}C$$ 上有平移滤过, 进而 $$(\Sigma^{-1}C)^{\otimes n}$$ 上有张量积滤过, 因此 $$\bar\Omega C$$ 有一个典范的滤过. 不难看出这个滤过是穷竭的, 容许的, 且 $$\bar\Omega C$$ 带这个滤过构成一个滤过dg代数. 同样不难验证, 对任意滤过dg余代数同态 $$f:C\to D$$, 诱导映射 $$\bar\Omega f:\bar\Omega C\to\bar\Omega D$$ 也是滤过dg代数同态. 因此我们有函子 $$\bar\Omega:\mathsf{fdgCoalg}\to\mathsf{fdgAlg}$$.
- 设 $$A$$ 是滤过dg代数, 则 $$\Sigma A$$ 上有平移滤过, 进而 $$(\Sigma A)^{\otimes n}$$ 上有张量积滤过, 因此 $$\bar{\mathrm{B}}A$$ 有一个典范的滤过. 不难看出这个滤过是穷竭的, 容许的, 且 $$\bar{\mathrm{B}}A$$ 带这个滤过构成一个滤过余幂零dg余代数. 同样不难验证, 对任意滤过dg代数同态 $$f:A\to B$$, 诱导映射 $$\bar{\mathrm{B}}f:\bar{\mathrm{B}}A\to\bar{\mathrm{B}}B$$ 也是滤过dg余代数同态. 因此我们有函子 $$\bar{\mathrm{B}}:\mathsf{fdgAlg}\to\mathsf{fdgCoalg}^{\mathrm{cn}}$$.

## $$\bar\Omega$$ 和 $$\bar{\mathrm{B}}$$ 对拟同构的保持

在本小节, 我们将反复运用上一小节的那个引理.

**[命题]** 下列命题成立 (对 $$\Omega,\mathrm{B}$$ 有类似的命题):

1. $$\bar{\mathrm{B}}:\mathsf{dgAlg}\to\mathsf{dgCoalg}^{\mathrm{cn}}$$ 保持拟同构;
2. $$\bar\Omega:\mathsf{fdgCoalg}\to\mathsf{fdgAlg}$$ 保持滤过拟同构;
3. 对于一个dg代数 $$A$$, 余单位态射 $$\bar\varepsilon_A:\bar\Omega\bar{\mathrm{B}}A\to A$$ 是拟同构;
4. 对于一个余幂零dg余代数 $$C$$, 单位态射 $$\bar\eta_C:C\to\bar{\mathrm{B}}\bar\Omega C$$ 是拟同构.

**[证明]** 

1. 设 $$f:A\to B$$ 是dg代数之间的拟同构. 给 $$A$$ 赋予平凡滤过 $$F_0A=0$$, $$F_nA=A$$, $$n\geq1$$; 赋予 $$B$$ 同样的滤过, 则 $$f$$ 成为一个滤过态射. 此时 $$F_n(\bar{\mathrm{B}}A)=\bigoplus_{i=1}^n(\Sigma A)^{\otimes i}$$, 且不难发现第 $$n$$ 个相伴态射 $$\mathrm{Gr}_n(\bar{\mathrm{B}}f):(\Sigma A)^{\otimes n}\to(\Sigma B)^{\otimes n}$$ 等于 $$(\Sigma f)^{\otimes n}$$. 由Künneth公式可知 $$\mathrm{Gr}_n(\bar{\mathrm{B}}f)$$ 是拟同构, 故 $$\bar{\mathrm{B}}f$$ 是拟同构.

2. 设 $$f:C\to D$$ 是滤过dg余代数之间的滤过拟同构. 我们必须证明 $$\mathrm{Gr}_n(\bar\Omega f):\mathrm{Gr}_n(\bar\Omega C)\to\mathrm{Gr}_n(\bar\Omega D)$$ 是拟同构. 注意到 $$F_n(\bar\Omega C)$$ 包含在 $$\bigoplus_{i=1}^n(\Sigma^{-1}C)^{\otimes i}$$ 中, 故 $$\mathrm{Gr}_n(\bar\Omega C)$$ 有一个如下定义的有限长的滤过:

   $$
   F_j\mathrm{Gr}_n(\bar\Omega C)=\mathrm{Gr}_n\left(\bigoplus_{i=n-j}^{\infty}(\Sigma^{-1}C)^{\otimes i}\right).
   $$

   其相伴复形 $$\mathrm{Gr}_j\mathrm{Gr}_n(\bar\Omega C)$$ 同构于 $$\mathrm{Gr}_n((\Sigma^{-1}C)^{\otimes(n-j)})$$, 且诱导态射 $$\mathrm{Gr}_j\mathrm{Gr}_n(\bar\Omega f)$$ 可等同于 $$\mathrm{Gr}_n((\Sigma^{-1}f)^{\otimes(n-j)})$$. 根据假设, $$\mathrm{Gr}(\Sigma^{-1}f)$$ 是拟同构, 故 $$\mathrm{Gr}_j\mathrm{Gr}_n(\bar\Omega f)$$ 也是拟同构, 从而 $$\mathrm{Gr}_n(\bar\Omega f)$$ 是拟同构, 从而 $$\bar\Omega f$$ 都是拟同构.

3. 给 $$A$$ 配以平凡滤过; 它诱导了 $$\bar{\mathrm{B}}A$$ 的本原滤过, 又进一步诱导 $$\bar\Omega\bar{\mathrm{B}}A$$ 上的一个容许穷竭滤过. 我们将证明 $$\bar\varepsilon_A:\bar\Omega\bar{\mathrm{B}}A\to A$$ 是滤过拟同构. 显然 $$\mathrm{Gr}_0(\bar\Omega\bar{\mathrm{B}}A)=0$$, $$\mathrm{Gr}_1(\bar\Omega\bar{\mathrm{B}}A)\cong A$$, 且 $$\mathrm{Gr}_1(\bar\varepsilon_A)$$ 可等同于 $$\mathbf{1}_A$$, 故只需证明当 $$n\geq2$$ 时 $$\mathrm{Gr}_n(\bar\Omega\bar{\mathrm{B}}A)$$ 可缩. 存在同构

   $$
   \mathrm{Gr}_n(\bar\Omega\bar{\mathrm{B}}A)\cong
\bigoplus_{i_1+\cdots+i_s=n}\underbrace{\Sigma^{-1}(\Sigma A)^{\otimes i_1}}_{\in\bar{\mathrm{B}}A}\underline{\otimes}\cdots\underline{\otimes}\underbrace{\Sigma^{-1}(\Sigma A)^{\otimes i_s}}_{\in\bar{\mathrm{B}}A}.
   $$

   右端的微分是两部分之和: 一部分由 $$\bar{\mathrm{B}}A$$ 中张量的拆分给出, 另一部分由 $$\Sigma A$$ 的微分给出.

   现在我们构造 $$\mathrm{Gr}_n(\bar\Omega\bar{\mathrm{B}}A)$$ 的一个 $$(-1)$$-次自同态 $$h$$, 它由如下分量给出:

   $$
   \Sigma^{-1}(\Sigma A)^{\otimes i_1}\underline{\otimes}\Sigma^{-1}(\Sigma A)^{\otimes i_2}\underline{\otimes}\cdots\underline{\otimes}\Sigma^{-1}(\Sigma A)^{\otimes i_s}
   \to
   \Sigma^{-1}(\Sigma A)^{\otimes(i_1+i_2)}\underline{\otimes}\cdots\underline{\otimes}\Sigma^{-1}(\Sigma A)^{\otimes i_s},
   $$

   当 $$i_1\neq1$$ 时上述分量为 $$0$$, 当 $$i_1=1$$ 时上述分量定义为

   $$
   a\underline{\otimes}\Sigma^{-1}(\Sigma a_1\otimes\cdots\otimes\Sigma a_{i_2})\underline{\otimes}\cdots
   \mapsto
   (-1)^{|a|}\Sigma^{-1}(\Sigma a\otimes\Sigma a_1\otimes\cdots\otimes\Sigma a_{i_2})\underline{\otimes}\cdots,
   $$
   
   不难验证 $$-\mathbf{1}_{\mathrm{Gr}_n(\bar\Omega\bar{\mathrm{B}}A)}=\mathrm{d}\circ h+h\circ\mathrm{d}$$.

4. 给 $$C$$ 配以本原滤过, 它先后诱导了 $$\bar\Omega C$$ 与 $$\bar{\mathrm{B}}\bar\Omega C$$ 上的容许穷竭滤过. 我必须证明 $$\bar\eta_C:C\to\bar{\mathrm{B}}\bar\Omega C$$ 是滤过拟同构, 即证 $$\mathrm{Gr}_n(\bar\eta_C):\mathrm{Gr}_n(C)\to\mathrm{Gr}_n(\bar{\mathrm{B}}\bar\Omega C)$$ 都是拟同构, $$n\geq0$$. 注意 $$F_n(\bar{\mathrm{B}}\bar\Omega C)$$ 包含在

   $$
   \bigoplus_{i_1+\cdots+i_s\leq n}\Sigma(\Sigma^{-1}C)^{\otimes i_1}\underline{\otimes}\cdots\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_s}
   $$
   
   中, 故 $$\mathrm{Gr}_n(\bar{\mathrm{B}}\bar\Omega C)$$ 有一个有限长的滤过, 由下式给出
   
   $$
   F_j\mathrm{Gr}_n(\bar{\mathrm{B}}\bar\Omega C)=\mathrm{Gr}_n\left(\bigoplus_{i_1+\cdots+i_s\geq n-j}\Sigma(\Sigma^{-1}C)^{\otimes i_1}\underline{\otimes}\cdots\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_s}\right).
   $$
   
   其相伴复形 $$\mathrm{Gr}_j\mathrm{Gr}_n(\bar{\mathrm{B}}\bar\Omega C)$$ 同构于
   
   $$
   \mathrm{Gr}_n\left(\bigoplus_{i_1+\cdots+i_s=n-j}\Sigma(\Sigma^{-1}C)^{\otimes i_1}\underline{\otimes}\cdots\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_s}\right).
   $$
   
   为证明 $$\mathrm{Gr}_n(\bar\eta_C)$$ 是拟同构, 只需证明当 $$n-j\geq2$$ 时上述复形可缩. 考虑滤过复形
   
   $$
   \bigoplus_{i_1+\cdots+i_s=n-j}\Sigma(\Sigma^{-1}C)^{\otimes i_1}\underline{\otimes}\cdots\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_s}.
   $$
   
   其微分是两部分之和: 一部分由 $$\bar\Omega C$$ 中张量的拼接给出, 另一部分由 $$\Sigma^{-1}C$$ 的微分给出. 定义其上的 $$(-1)$$-次自同态 $$h$$ 为如下态射
   
   $$
   \Sigma(\Sigma^{-1}C)^{\otimes(i_1+i_2)}\underline{\otimes}\cdots\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_s}
   \to
   \Sigma(\Sigma^{-1}C)^{\otimes i_1}\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_2}\underline{\otimes}\cdots\underline{\otimes}\Sigma(\Sigma^{-1}C)^{\otimes i_s},
   $$
   
   其中当 $$i_1\neq1$$ 时为 $$0$$, 而当 $$i_1=1$$ 时
   
   $$
   \Sigma(\Sigma^{-1}c\otimes\Sigma^{-1}c_1\otimes\cdots\otimes\Sigma^{-1}c_{i_2})\underline{\otimes}\cdots
   \mapsto
   (-1)^{|c|}c\underline{\otimes}\Sigma(\Sigma^{-1}c_1\otimes\cdots\otimes\Sigma^{-1}c_{i_2})\underline{\otimes}\cdots.
   $$
   
   容易验证 $$h$$ 保持滤过, 且 $$-\mathbf{1}=\mathrm{d}\circ h+h\circ\mathrm{d}$$, 于是 $$\mathrm{Gr}_n(h)$$ 即为所需的零伦, 结论成立. **[证毕]**
   

## $$\bar\Omega$$ 和 $$\bar{\mathrm{B}}$$ 保持弱等价

**[推论]** $$\bar\Omega$$ 和 $$\bar{\mathrm{B}}$$ 保持弱等价.

**[证明]** 根据 $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 中弱等价的定义, 我们直接得到 $$\bar\Omega$$ 保持弱等价.

设dg代数同态 $$f:A\to B$$ 是拟同构 (即 $$\mathsf{dgAlg}$$ 中的弱等价). 我们需要证明 $$\bar{\mathrm{B}}f:\bar{\mathrm{B}}A\to\bar{\mathrm{B}}B$$ 是弱等价, 即证 $$\bar\Omega\bar{\mathrm{B}}f$$ 是拟同构. 考虑下图:

$$
\begin{CD}
	A @>f>> B\\
	@A{\bar\varepsilon_A}AA @AA{\bar\varepsilon_B}A\\
	\bar\Omega\bar{\mathrm{B}}A @>>\bar\Omega\bar{\mathrm{B}}f> \bar\Omega\bar{\mathrm{B}}B.
\end{CD}
$$

刚才我们证明了 $$\bar\varepsilon_A,\bar\varepsilon_B$$ 都是拟同构. 所以 $$\bar\Omega\bar{\mathrm{B}}f$$ 是拟同构. **[证毕]**

# 第二步: 证明 $$\mathcal{I,J}$$ 是生成类

本节要证明全体余纤维化是由 $$\mathcal{I}$$ 生成的, 全体平凡余纤维化是由 $$\mathcal{J}$$ 生成的. 我们先给出如下几点观察:

- $$\mathsf{dgAlg}$$ 和 $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 中的滤过余极限, 与到复形范畴 $$\mathcal{C}(\Bbbk)$$ 的遗忘函子可交换.
- $$\mathsf{Cof}$$ 和 $$\mathsf{Cof}\cap\mathsf{Weq}$$ 均关于收缩、推出、超限复合封闭. 关于收缩封闭是显然的, 关于推出、超限复合封闭是因为上一条. 据此, 我们已经可以推出 $$\mathcal{I}\text{-}\mathrm{cof}\subseteq\mathsf{Cof}$$, $$\mathcal{J}\text{-}\mathrm{cof}=\mathsf{Cof}\cap\mathsf{Weq}$$.
- 余杠构造 $$\bar\Omega$$ 保持滤过余极限.

## 证明 $$\mathcal{I}$$ 是余纤维生成类



**[引理]** 设 $$C$$ 是一个dg余代数, 则任何有限子集 $$X\subseteq C$$ 都包含于 $$C$$ 的一个有限维dg子余代数 $$E$$.

**[证明]** 仿照余代数基本定理 (参见Moss E. Sweedler的《Hopf Algebras》定理2.2.1), 可以证明: 对任意 $$x\in C$$ 存在 $$C$$ 的一个有限维分次子余代数 $$E'_x$$ 使得 $$x\in E_x'$$. 令 $$E'=\sum_{x\in X}E'_x$$, 则 $$E'$$ 是 $$C$$ 的一个有限维分次子余代数, 使得 $$X\subseteq E'$$. 令 $$E=E'+d(E')$$, 则不难验证 $$E$$ 是 $$C$$ 的一个有限维dg子余代数, 且 $$X\subseteq E$$. **[证毕]**

**[命题]** $$\mathcal{I}\text{-}\mathrm{cof}=\mathsf{Cof}$$.

**[证明]** 只需再证明 $$\mathsf{Cof}\subseteq\mathcal{I}\text{-}\mathrm{cell}$$. 对任意dg余代数单同态 $$f:C\to D$$, 我们任取 $$D$$ 的一个有限维dg子余代数 $$E$$, 则我们有推出图

$$
\begin{CD}
	C\cap E @>>> C\\
	@VVV @VVV\\
	E @>>> C+E
\end{CD}
$$

可见 $$C\to C+E$$ 属于 $$\mathcal{I}\text{-}\mathrm{cell}$$. 通过遍历 $$D$$ 的所有有限维dg子余代数, 再利用超限归纳法, 我们发现 $$C\to D$$ 能写成上述推出的超限复合. **[证毕]**

## 证明 $$\mathcal{J}$$ 是平凡余纤维生成类

我们将证明 $$\mathcal{J}\text{-}\mathrm{cof}=\mathsf{Cof}\cap\mathsf{Weq}$$. 为此, 先准备一个引理.

**[引理]** 设 $$j:C\to D$$ 是一个平凡余纤维化. 对任意 $$x\in C$$, 存在 $$D$$ 的一个至多可数维的dg子余代数 $$E$$, 使得 $$x\in E$$ 且 $$C\cap E\to E$$ 也是平凡余纤维化.

**[证明]** 由条件可知 $$\bar\Omega j:\bar\Omega C\to\bar\Omega D$$ 是单的拟同构, 于是 $$Q:=\op{Coker}\bar\Omega j=\bar\Omega D/\bar\Omega C$$ 是一个零调复形.

我们将递归构造一族至多可数维dg子余代数升链 $$E_0\subseteq E_1\subseteq E_2\subseteq\cdots\subseteq D$$, 使得如下性质成立:

- 令 $$j_n:C\cap E_n\to E_n$$ 为限制映射, $$Q_n=\op{Coker}\bar\Omega j_n=\bar\Omega E_n/\bar\Omega(C\cap E_n)$$. 则自然映射 $$\mathrm{H}^\bullet Q_n\to\mathrm{H}^\bullet Q_{n+1}$$ 是零.

在构造之前, 我们先说明它的用处. 令 $$E=\bigcup E_n$$, 则 $$E$$ 是 $$D$$ 的一个至多可数维dg子余代数. 由滤过余极限与取同调和取 $$\bar\Omega$$ 可交换, 可知 $$\mathrm{H}^\bullet(\bar\Omega E/\bar\Omega(C\cap E))=\colim_n\mathrm{H}^\bullet Q_n$$; 该余极限是 $$0$$, 因为根据上面的性质所断言, 转移映射 $$\mathrm{H}^\bullet Q_n\to\mathrm{H}^\bullet Q_{n+1}$$ 都是零. 可见这个 $$E$$ 就是满足条件的dg子余代数.

我们开始构造. 首先, 令 $$E_0\subseteq D$$ 是任一包含 $$x$$ 的有限维dg子余代数.

假设 $$E_n$$ 已经构造出来了. 因为 $$E_n$$ 是至多可数维的, 所以 $$\bar\Omega E_n$$, $$Q_n$$ 和 $$\mathrm{H}^\bullet Q_n$$ 也都是至多可数维的. 取 $$\mathrm{H}^\bullet Q_n$$ 的一个齐次基, 设 $$z_\lambda\in\bar\Omega E_n$$ 是基元素的相应代表元. 则 $$d z_\lambda\in\bar\Omega(C\cap E_n)$$. 利用典范链映射 $$Q_n\to Q$$ 以及 $$Q$$ 是零调的, 可知存在 $$w_\lambda\in\bar\Omega D$$ 和 $$a_\lambda\in\bar\Omega C$$ 使得 $$z_\lambda=d w_\lambda+a_\lambda$$. 张量代数 $$\bar\Omega D$$ 的每个元素都能表达成 $$D$$ 中有限个元素的平移的张量. 对每个 $$w_\lambda$$, 我们取 $$D$$ 中有限个元素来表达它; 对每个 $$a_\lambda$$, 我们取 $$C$$ 中有限个元素来表达它. 因为我们只有至多可数个指标 $$\lambda$$, 所以存在一个至多可数维的dg子余代数 $$E_{n+1}$$ 包含 $$E_n$$ 连同上述取出的所有元素. 从这个构造, 不难看出 $$w_\lambda\in\bar\Omega E_{n+1}$$, $$a_\lambda\in\bar\Omega(C\cap E_{n+1})$$. 由 $$z_\lambda=d w_\lambda+a_\lambda$$ 可知典范映射 $$\mathrm{H}^\bullet Q_n\to\mathrm{H}^\bullet Q_{n+1}$$ 为零. 构造叙述完毕. **[证毕]**

**[命题]** $$\mathcal{J}\text{-}\mathrm{cof}=\mathsf{Cof}\cap\mathsf{Weq}$$.

**[证明]** 只需再证明 $$\mathsf{Cof}\cap\mathsf{Weq}\subseteq\mathcal{J}\text{-}\mathrm{cell}$$. 对任意平凡余纤维化 $$f:C\to D$$, 我们来递归构造一个超限复合序列 $$C=C_0\subseteq C_1\subseteq C_2\subseteq\cdots\subseteq D$$.

- 对于序数 $$\alpha$$, 假设 $$C_\alpha$$ 已构造且 $$C_\alpha\ne D$$. 由上述引理, 我们任取 $$D$$ 的一个至多可数维的dg子余代数 $$E$$ ($$E\nsubseteq C$$), 使得 $$C_\alpha\cap E\to E$$ 也是平凡余纤维化. 作推出图

  $$
  \begin{CD}
	C_\alpha\cap E @>>> C_\alpha\\
	@VVV @VVV\\
	E @>>> C_\alpha+E
  \end{CD}
  $$

  并令 $$C_{\alpha+1}=C_\alpha+E$$. 可见 $$C_\alpha\to C_{\alpha+1}$$ 属于 $$\mathcal{J}\text{-}\mathrm{cell}$$. 并且由“二推三性质”可知 $$C_{\alpha+1}\to D$$ 是一个弱等价, 从而仍是平凡余纤维化.
- 对于极限序数 $$\alpha$$, 假设 $$C_\beta$$ ($$\beta<\alpha$$) 均已构造. 令 $$C_\alpha=\bigcup_{\beta<\alpha}C_\beta$$, 则典范态射 $$C_\alpha\to D$$ 仍是平凡余纤维化.

由此可见 $$f\in\mathcal{J}\text{-}\mathrm{cell}$$. **[证毕]**

# 第三步: 证明 $$\bar\Omega$$ 保持余纤维化, $$\bar{\mathrm{B}}$$ 保持纤维化

**[引理]** 设 $$C$$ 是dg余代数, $$C'$$ 是其dg子余代数, $$i:C'\to C$$ 是包含映射. 若 $$\Delta(C)\subseteq C'\otimes C'$$, 则 $$\bar\Omega i:\bar\Omega C'\to\bar\Omega C$$ 是余纤维化.

**[证明]** 我们将证明 $$\bar\Omega i$$ 是 $$\mathrm{dgCat}$$ 中的一个标准余纤维化. 在分次空间范畴中取直和分解 $$C=C'\oplus E$$, 再令 $$E$$ 的微分 $$d_E$$ 为 $$d_C$$ 与投影 $$C\to E$$ 的复合. 于是有复形同构 $$E\cong C/C'$$. 另一方面, 我们有既约分次张量代数的同构 $$\bar T(\Sigma^{-1}C)\cong\bar T(\Sigma^{-1}C'\oplus\Sigma^{-1}E)\cong\bar T(\Sigma^{-1}C')\amalg\bar T(\Sigma^{-1}E)$$, 这里 $$\amalg$$ 是自由积 (分次代数范畴中的余积构造). 但一般来说我们没有dg代数的同构 $$\bar\Omega C\cong\bar\Omega C'\amalg\bar\Omega E$$, 这里 $$\amalg$$ 是dg代数的自由积. 我们来分析二者的差别在哪里.

$$\bar\Omega C$$ 的微分 $$d_{\bar\Omega C}=d_1+d_2$$ 是由两部分构成的, $$d_1$$ 是来自 $$C$$ 的微分, $$d_2$$ 是来自 $$C$$ 的余乘. 由 $$E$$ 的构造可知,

- $$d_C=\begin{bmatrix}d_{C'}&\delta\\0&d_{E}\end{bmatrix}:C'\oplus E\to C'\oplus E$$;
- $$\Delta=\begin{bmatrix}\Delta_{C'}&\Delta_E\end{bmatrix}:C'\oplus E\to C'\otimes C'$$.

定义 $$1$$-次闭态射 $$\alpha=\begin{bmatrix}\delta&\Delta_E\end{bmatrix}:\Sigma^{-1}E\to\Sigma^{-1}C'\oplus(\Sigma^{-1}C'\otimes\Sigma^{-1}C')\subseteq\bar\Omega C'$$. 则不难验证 $$\bar\Omega C\cong\bar\Omega C'\langle E,\alpha\rangle$$. **[证毕]**

**[命题]** 1. $$\bar\Omega$$ 保持余纤维化; 2. $$\bar{\mathrm{B}}$$ 保持纤维化.

**[证明]** 

1. 设dg余代数同态 $$f:C\to D$$ 是余纤维化, 不妨将 $$f$$ 视为包含映射. 我们利用 $$D$$ 的本原滤过 $$D_{[0]}\subseteq D_{[1]}\subseteq D_{[2]}\subseteq D_{[3]}\subseteq\cdots$$, 构造 $$D$$ 的一个滤过 $$F_0D\subseteq F_1D\subseteq F_2D\subseteq F_3D\subseteq\cdots\subseteq D$$, 其中 $$F_iD=C+D_{[i]}$$. 容易看出 $$F_0D=C$$, 而对任意 $$i\geq0$$ 均有 $$\Delta(F_{i+1}D)\subseteq F_iD\otimes F_iD$$. 因此由上述引理可知, 超限复合序列 $$\bar\Omega C=\bar\Omega(F_0D)\to\bar\Omega(F_1D)\to\bar\Omega(F_2D)\to\bar\Omega(F_3D)\to\cdots\to\bar\Omega(D)$$ 中的每个包含映射都是余纤维化. 从而 $$\bar\Omega f:\bar\Omega C\to\bar\Omega D$$ 是余纤维化.
2. 设dg代数同态 $$f:A\to B$$ 是一个纤维化. 要证明 $$\bar{\mathrm{B}}f$$ 是纤维化, 只需证明 $$\bar{\mathrm{B}}f$$ 关于任意dg余代数平凡余纤维化 $$g:C\to D$$ 具有右提升性质. 由伴随性, 只需证明 $$f$$ 关于 $$\bar\Omega g$$ 具有右提升性质. 刚才证明了 $$\bar\Omega$$ 保持余纤维化, 之前证明了 $$\bar\Omega$$ 保持弱等价, 所以 $$\bar\Omega g$$ 是平凡余纤维化. **[证毕]**

# 第四步: 构造函子性分解

**[命题]** 在 $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 中, 我们有如下的函子性分解:

1. 任何dg余代数同态 $$f:C\to D$$ 都能分解为 $$f=pi$$, 其中 $$i$$ 是余纤维化, $$p$$ 是平凡纤维化;
2. 任何dg余代数同态 $$f:C\to D$$ 都能分解为 $$f=qj$$, 其中 $$j$$ 是平凡余纤维化, $$q$$ 是纤维化.

**[证明]** 因为(平凡)余纤维化生成类 $$\mathcal{I},\mathcal{J}$$ 的定义域都是至多可数维的对象, 因此它们都是 $$\omega_1$$-小对象 (这里 $$\omega_1$$ 是第一个不可数序数). 所以我们可以使用小对象论证法, 得到两个函子性分解: 

1. 任何dg余代数同态 $$f:C\to D$$ 都能分解为 $$f=pi$$, 其中 $$i\in\mathcal{I}\text{-}\mathrm{cof}$$, $$p\in\mathcal{I}^{\perp}$$;
2. 任何dg余代数同态 $$f:C\to D$$ 都能分解为 $$f=qj$$, 其中 $$j\in\mathcal{J}\text{-}\mathrm{cof}$$, $$q\in\mathcal{J}^\perp$$.

我们之前证明了 $$\mathcal{I}\text{-}\mathrm{cof}=\mathsf{Cof}$$, $$\mathcal{J}\text{-}\mathrm{cof}=\mathsf{Cof\cap Weq}$$, 根据定义我们有 $$\mathcal{J}^\perp=\mathsf{Fib}$$. 但我们还需证明 $$\mathcal{I}^\perp\subseteq\mathsf{Fib\cap Weq}$$. 显然我们有 $$\mathcal{I}^\perp\subseteq\mathcal{J}^\perp=\mathsf{Fib}$$. 另一个包含关系 $$\mathcal{I}^\perp\subseteq\mathsf{Weq}$$ 将在下一小节的引理中进行证明. **[证毕]**

## 区间dg余代数

为了证明 $$\mathcal{I}^\perp\subseteq\mathsf{Weq}$$, 我们来定义并考察一个dg余代数.

**[构造]** 我们构造一个余幺dg余代数 $$I=(I,\Delta,\varepsilon)$$, 称为 **[区间余代数]**:

- 作为复形, $$I$$ 是集中在 $$-1$$ 次和 $$0$$ 次的. 我们有 $$I^{-1}=\Bbbk t$$, $$I^0=\Bbbk e_0\oplus\Bbbk e_1$$, 并且 $$d(t)=e_0-e_1$$.
- 余乘 $$\Delta$$ 定义为 $$e_0\mapsto e_0\otimes e_0$$, $$e_1\mapsto e_1\otimes e_1$$, $$t\mapsto e_0\otimes t+t\otimes e_1$$.
- 余幺元 $$\varepsilon$$ 定义为 $$e_0\mapsto1$$, $$e_1\mapsto1$$, $$t\mapsto0$$.

**[柱对象]** 对任意余幂零dg余代数 $$C$$, 张量积 $$C\otimes I$$ 仍是一个余幂零dg余代数 (没有余幺), 并且我们有如下图表:

$$
\xymatrix{
	C\oplus C\ar[r]^-{(\iota_0,\iota_1)} & C\otimes I \ar[r]^-\pi & C,
}
$$

其中 $$\iota_0,\iota_1,\pi$$ 分别定义为 $$\iota_0(c)=c\otimes e_0$$, $$\iota_1(c)=c\otimes e_1$$, $$\pi=\mathbf{1}_C\otimes\varepsilon$$. 容易验证这三个态射都是dg余代数同态, 并且 $$\pi\circ\iota_0=\pi\circ\iota_1=\mathbf{1}_C$$. 容易看出 $$\iota_0,\iota_1$$ 是单射, 从而它们是余纤维化.

**<u>断言:</u>** $$\pi$$ 是弱等价, 从而上图给出了 $$C$$ 的一个柱对象. 证明如下. 我们取 $$C$$ 的本原滤过 $$(C_{[i]})_{i\geq0}$$, 并赋予 $$C\otimes I$$ 一个容许穷竭滤过 $$F_i(C\otimes I)=C_{[i]}\otimes I$$. 容易看出 $$\mathrm{Gr}_p(\pi)=\mathbf{1}_{\mathrm{Gr}_p(C)}\otimes\varepsilon$$. 显然 $$\varepsilon:I\to\Bbbk$$ 是拟同构, 所以 $$\pi$$ 是滤过拟同构, 从而由[命题](#baromega-和-barmathrmb-对拟同构的保持)第2条可知 $$\bar\Omega\pi$$ 是滤过拟同构. 因此 $$\pi$$ 是弱等价.

现在我们回到函子性分解的证明.

**[引理]** $$\mathcal{I}^\perp\subseteq\mathsf{Weq}$$.

**[证明]** 设 $$f:C\to D$$ 属于 $$\mathcal{I}^\perp$$. 因为 $$0\to D$$ 是余纤维化, 所以运用提升性质可知, 在交换图表

$$
\xymatrix{
	0 \ar[r]\ar[d] & C \ar[d]^f\\
	D \ar[r]^{\mathbf{1}_D}\ar@{-->}[ru]^s & D
}
$$

中存在态射 $$s:D\to C$$ 使得 $$f\circ s=\mathbf{1}_D$$. 类似地, 在交换图表

$$
\xymatrix{
	C\oplus C \ar[r]^-{[sf,\mathbf{1}_C]}\ar[d]_{[\iota_0,\iota_1]} & C \ar[d]^f\\
	C\otimes I \ar[r]^-{f\pi}\ar@{-->}[ru]^-H & D
}
$$

中存在态射 $$H:C\otimes I\to C$$ 使得 $$H\circ\iota_0=sf$$, $$H\circ\iota_1=\mathbf{1}_C$$. 施加余杠构造, 我们得到 $$\bar\Omega H\circ\bar\Omega\iota_0=\bar\Omega s\circ\bar\Omega f$$, $$\bar\Omega H\circ\bar\Omega\iota_1=\mathbf{1}_{\bar\Omega C}$$. 再利用 $$\pi\circ\iota_0=\pi\circ\iota_1=\mathbf{1}_C$$ 以及 $$\bar\Omega\pi$$ 是拟同构, 我们就发现 $$\bar\Omega\iota_0,\bar\Omega\iota_1$$ 以及 $$\bar\Omega H$$ 都是拟同构. 所以 $$\bar\Omega s\circ\bar\Omega f$$ 是拟同构. 最后再由 $$f\circ s=\mathbf{1}_D$$ 可知 $$\bar\Omega f$$ 是拟同构. **[证毕]**.

# 第五步: 提升性质

**[命题]** $$\mathsf{dgCoalg}^{\mathrm{cn}}$$ 中的态射具有如下提升性质:

1. 余纤维化关于平凡纤维化具有左提升性质;
2. 平凡余纤维化关于纤维化具有左提升性质.

**[证明]** 根据定义, 第2条自动成立, 所以只需证明第1条. 这里需要注意, 在[第四步](#第四步-构造函子性分解)中, 我们只证明了 $$\mathcal{I}^\perp\subseteq\mathsf{Fib\cap Weq}$$, 尚未证明严格相等, 因此不能直接推出本命题第1条. 但其实这很简单, 下面这套论证是标准的.
[](#)
设 $$p:C\to D$$ 是一个平凡纤维化. 根据[第1个函子性分解](#第四步-构造函子性分解), 我们作分解 $$p=p'i$$, 其中 $$p'\in\mathcal{I}^\perp$$, $$j$$ 是平凡余纤维化. 则 $$p$$ 关于 $$j$$ 具有右提升性质, 从而由收缩论证法可知 $$p$$ 是 $$p'$$ 的收缩. 因此 $$p\in\mathcal{I}^\perp$$, 结论得证. **[证毕]**
