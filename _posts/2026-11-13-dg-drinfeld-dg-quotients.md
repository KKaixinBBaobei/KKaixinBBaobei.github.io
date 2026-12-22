---
layout: post
title: Drinfeld dg商范畴
permalink: /Notes/dg-categories/drinfeld-dg-quotients/
math: true
---

# 同伦平坦分解

## 同伦平坦模

- 右dg $$\mathcal{A}$$-模 $$X$$ 称为 **[同伦平坦模]**, 如果对任意零调左dg $$\mathcal{A}$$-模 $$N$$ 有 $$X\otimes_{\mathcal{A}}N$$ 是零调dg $$\Bbbk$$-模.
  - 全体同伦平坦模关于平移、映射锥、任意直和封闭, 因此构成同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的一个局部化子范畴 $$\mathbf{H}(\mathsf{hFlat}\text{-}\mathcal{A})$$.
  - 由于两个函子 $$\mathsf{Mod}\text{-}\mathcal{A}\xrightarrow{-\otimes_{\mathcal{A}}N}\mathcal{C}(\Bbbk)\xrightarrow{\mathrm{H}^\bullet(-)}\mathrm{Mod}\text{-}\Bbbk$$ 都与滤过余极限可交换, 所以全体同伦平坦模在 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 中关于滤过余极限封闭.
  - 例: 可表模 $$\widehat{A}$$ 是同伦平坦的, 因为 $$\widehat{A}\otimes_\mathcal{A}N\cong N(A)$$.
  - 例: 任何同伦投射模 $$P$$ 都是同伦平坦的. **[证明]** 我们不妨设 $$P$$ 是半自由的. 于是存在 $$P$$ 的由dg子模构成的穷竭滤过 $$0=F_{-1}P\subseteq F_0P\subseteq F_1P\subseteq F_2P\subseteq\cdots\subseteq P$$, 使得每个包含映射 $$F_{n-1}P\subseteq F_nP$$ 都是分次可裂单的, 且其余核同构于若干可表模的平移的直和. 由此归纳可证每个 $$F_nP$$ 都是同伦平坦的. 从而 $$P$$ 也是. **[证毕]**
  - 例: 若 $$_\mathcal{B}X_\mathcal{A}$$ 作为右dg $$\mathcal{A}$$-模是同伦平坦的, $$Y_\mathcal{B}$$ 也是同伦平坦的, 则 $$Y\otimes_\mathcal{B}X$$ 是同伦平坦 $$\mathcal{A}$$-模. **[证明]** 对任意零调左dg模 $$N$$, 对 $$Y\otimes_\mathcal{B}(X\otimes_\mathcal{A}N)$$ 先用 $$X_\mathcal{A}$$ 同伦平坦, 再用 $$Y_\mathcal{B}$$ 同伦平坦即可. **[证毕]**
  - 例: 当 $$\Bbbk$$ 是域时, 任何dg $$\Bbbk$$-模都是同伦平坦的, 因为此时任何零调dg $$\Bbbk$$-模都是可缩的.
  - 例: dg $$\Bbbk$$-模 $$S^n=\mathcal{S}^n(1,2)$$ ($$n\in\mathbb{Z}$$) 是同伦平坦的, 因为 $$S^n\otimes-$$ 自然同构于平移函子 $$[n]$$.
- 右dg $$\mathcal{A}$$-模 $$M$$ 的一个 **[同伦平坦分解]** 是一个拟同构 $$\mathbf{f}M\to M$$, 其中 $$\mathbf{f}M$$ 是一个同伦平坦模.
  - 例: 任意同伦投射分解 $$\mathbf{p}M\to M$$ 都是一个同伦平坦分解.
  - 常用事实: 若 $$X$$ 是同伦平坦的零调右dg $$\mathcal{A}$$-模, 则对任意左dg $$\mathcal{A}$$-模 $$M$$, 张量积 $$X\otimes_\mathcal{A}M$$ 是零调的. **[证明]** 取一个同伦平坦分解 $$M'\to M$$ 并作其映射锥 $$M''$$. 由 $$M''$$ 零调、$$X$$ 同伦平坦, 可知 $$X\otimes_\mathcal{A}M'\to X\otimes_\mathcal{A}M$$ 是拟同构. 再由 $$M'$$ 同伦平坦、$$X$$ 零调, 可知 $$X\otimes_\mathcal{A}M'$$ 是零调的, 从而 $$X\otimes_\mathcal{A}M$$ 是零调的. **[证毕]**

<a id="Drinfeld定理中要用的引理">**[引理]**</a> 在 $$\Bbbk$$-模复形的同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathrm{\Bbbk})$$ 中, 给定一个滤过归纳系统 $$\{C_i\}_{i\in\mathcal{I}}$$. 若 $$\colim_\mathcal{I} \mathrm{H}^nC_i=0$$, $$\forall n\in\mathbb{Z}$$, 则对任意同伦平坦复形 $$X$$ 有 $$\colim_\mathcal{I} \mathrm{H}^n(C_i\otimes X)=0$$, $$\forall n\in\mathbb{Z}$$.

**[证明]** **<u>第一步:</u>** 我们证明一个引理: 对任意 $$\Bbbk$$-模复形 $$Y$$, 存在一个拟同构 $$Y'\to Y$$, 使得 $$Y'$$ 是由有限生成自由 $$\Bbbk$$-模构成的一组有界链复形的正向极限. 这是可以做到的, 例如取 $$Y'$$ 为 $$Y$$ 的一个半自由分解即可.

**<u>第二步:</u>** 取一个满足第一步条件的拟同构 $$X'\to X$$. 利用 $$\mathrm{H}^n$$ 与正向极限可交换, 两个余极限之间可换序, 我们不难证明本引理对于 $$X'$$ 是成立的. 记 $$X''=\Cone(X'\to X)$$, 则由引理前那个常用事实可知 $$C_i\otimes X''$$ 是零调的, 从而 $$\mathrm{H}^n(C_i\otimes X')\cong\mathrm{H}^n(C_i\otimes X)$$. 取余极限就得到了本引理. **[证毕]**

## 同伦平坦dg范畴

- dg范畴 $$\mathcal{A}$$ 称为 **[同伦平坦的]**, 如果对任意 $$x,y\in\mathcal{A}$$, 态射复形 $$\mathcal{A}(x,y)$$ 都是同伦平坦dg $$\Bbbk$$-模.
  - 例: 因为同伦投射复形都是同伦平坦的, 所以任何局部余纤维dg范畴都是同伦平坦的. 特别地当 $$\Bbbk$$ 是域时, 任何dg范畴都是同伦平坦的.
  - 例: 任何半自由dg范畴都是局部余纤维的, 从而是同伦平坦的.
  - 例: 若 $$\mathcal{A}$$ 是同伦平坦的, 则 $$\mathcal{A}^{\mathrm{pretr}}$$ 也是. **[证明]** 同伦平坦 $$\Bbbk$$-复形关于平移、映射锥封闭. 因此本结论由dévissage得到.
- dg范畴 $$\mathcal{A}$$ 的一个 **[同伦平坦分解]** 是一个拟等价 $$\tilde{\mathcal{A}}\to\mathcal{A}$$, 其中 $$\tilde{\mathcal{A}}$$ 是一个同伦平坦dg范畴.
  - 例: 任何dg范畴 $$\mathcal{A}$$ 都有一个半自由分解, 它可以作为 $$\mathcal{A}$$ 的一个同伦平坦分解.

# dg商范畴

- 设 $$\mathcal{A},\mathcal{C}$$ 是dg范畴, $$F:\mathcal{A}\to\mathcal{C}$$ 是 $$\mathsf{Hqe}$$ 中的态射 ($$\mathsf{Hqe}$$ 的定义见[Dwyer–Kan模型结构]({{ '/Notes/dg-categories/dwyer-kan-model-structure/' | relative_url }})一节).
  - 一般来说, $$F$$ 在 $$\mathsf{dgCat}_\Bbbk$$ 中的代表元是一个之字形图表, 所以 $$\mathrm{H}^0F$$ 也只能给出 $$\mathsf{Cat}_\Bbbk$$ 中的一个之字形图表. 为了弥补这一点, 我们考虑范畴 $$\mathsf{Cat}^\cong_\Bbbk$$, 其对象与 $$\mathsf{Cat}_\Bbbk$$ 一样, 是全体小 $$\Bbbk$$-线性范畴, 但态射是 $$\Bbbk$$-线性函子的自然同构类. 则等价函子在该范畴中严格可逆, 拟逆是其逆的一个代表元. 根据Dwyer--Kan模型结构的定义, 我们知道 $$\mathrm{H}^0:\mathsf{dgCat}_\Bbbk\to\mathsf{Cat}_\Bbbk$$ 将拟等价映为等价函子, 所以它唯一诱导了函子 $$\mathrm{H}^0:\mathsf{Hqe}\to\mathsf{Cat}^\cong_\Bbbk$$. 从而 $$\mathrm{H}^0F:\mathrm{H}^0\mathcal{A}\to\mathrm{H}^0\mathcal{C}$$ 的一个代表元可以取为一个真实的 $$\Bbbk$$-线性函子, 且该代表元函子在自然同构意义下被唯一确定.
  - 特别地, 对任意 $$A\in\mathcal{A}$$, 像对象 $$(\mathrm{H}^0F)A$$ 在同构意义下也不依赖于上述选取.
- 设 $$\mathcal{A}$$ 是dg范畴, $$\mathcal{B}$$ 是 $$\mathcal{A}$$ 的一个dg全子范畴.
  - 我们称 $$\mathsf{Hqe}$$ 中的一个态射 $$F:\mathcal{A}\to\mathcal{C}$$ **[零化]** $$\mathcal{B}$$, 如果 $$\mathrm{H}^0F:\mathrm{H}^0\mathcal{A}\to\mathrm{H}^0\mathcal{C}$$ 将 $$\mathcal{B}$$ 中的对象映为零对象. 因为同构保持零对象, 所以由上面的讨论可知这个定义是良定义的.
  - 我们称 $$\mathsf{Hqe}$$ 中的一个态射 $$Q:\mathcal{A}\to\mathcal{A}/\mathcal{B}$$ 是一个 **[Drinfeld商函子]** 或 **[dg商函子]**, 如果 $$Q$$ 具有如下泛性质: $$Q$$ 零化 $$\mathcal{B}$$, 且若态射 $$F:\mathcal{A}\to\mathcal{C}$$ 也零化 $$\mathcal{B}$$, 则 $$F$$ 能唯一地关于 $$Q$$ 分解.
    
    $$
    \xymatrix{
    	\mathcal{A}\ar[d]_Q\ar[rd]^F\\
    	\mathcal{A}/\mathcal{B}\ar@{-->}[r]^{\tilde F} & \mathcal{C}.
    }
    $$

## $$\mathcal{A}$$ 同伦平坦的情形

### dg商范畴的构造

- 设 $$\mathcal{A}$$ 是一个同伦平坦dg范畴, $$\mathcal{B}$$ 是 $$\mathcal{A}$$ 的dg全子范畴. 我们按如下方式构造一个dg范畴 $$\mathcal{A}/\mathcal{B}$$:
  - 对象: 与 $$\mathcal{A}$$ 一样;
  - 态射: 对任意对象 $$U\in\mathcal{B}$$, 向 $$\mathcal{A}$$ 自由添加一个 $$(-1)$$-次态射 $$\varepsilon_U:U\to U$$, 使得 $$d(\varepsilon_U)=\id_U$$.
- $$\mathcal{A}/\mathcal{B}$$ 中态射复形的描述: 对任意 $$X,Y\in\mathcal{A}/\mathcal{B}$$, 我们有 $$(\mathcal{A}/\mathcal{B})(X,Y)=\bigoplus_{m\geq0}(\mathcal{A}/\mathcal{B})^{(m)}(X,Y)$$, 其中 $$(\mathcal{A}/\mathcal{B})^{(0)}(X,Y)=\mathcal{A}(X,Y)$$, 而当 $$m\geq1$$ 时
  
  $$
  (\mathcal{A}/\mathcal{B})^{(m)}(X,Y)
  =\bigoplus_{U_1,\cdots,U_m\in\mathcal{B}}
  \mathcal{A}(U_m,Y)\otimes\Bbbk\varepsilon_{U_m}\otimes
  \mathcal{A}(U_{m-1},U_m)\otimes\Bbbk\varepsilon_{U_{m-1}}\otimes
  \cdots\otimes\Bbbk\varepsilon_{U_1}\otimes
  \mathcal{A}(X,U_1).
  $$
  
  注意此处的 $$(\mathcal{A}/\mathcal{B})^{(m)}(X,Y)$$ 并不是 $$(\mathcal{A}/\mathcal{B})(X,Y)$$ 的子复形, 但不难验证 $$\{\bigoplus_{l\geq0}^m(\mathcal{A}/\mathcal{B})^{(l)}(X,Y)\}_{m\geq0}$$ 形成了 $$(\mathcal{A}/\mathcal{B})(X,Y)$$ 作为dg $$\Bbbk$$-模的穷竭滤过, 而且该滤过的第 $$m$$ ($$m\geq1$$) 次子商为dg $$\Bbbk$$-模
  
  $$
  \bigoplus_{U_1,\cdots,U_m\in\mathcal{B}}\mathcal{A}(U_m,Y)\otimes S^1\otimes\mathcal{A}(U_{m-1},U_m)\otimes S^1\otimes\cdots\otimes S^1\otimes\mathcal{A}(X,U_1),
  $$

  其中 $$S^1=\mathcal{S}^1(1,2)$$.
  
### Drinfeld定理 {#drinfeld-theorem}

- 记 $$\pi:\mathcal{A}\to\mathcal{A}/\mathcal{B}$$ 为典范的dg函子, 我们称之为 **[dg商函子]**. 它是忠实函子, 且在对象类上是恒等映射.
- 记 $$\pi^{\mathrm{tr}}:\mathcal{A}^{\mathrm{tr}}\to(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$ 为由 $$\pi$$ 诱导的三角函子. 显然 $\mathcal{B}$ 中对象都被映为零对象, 进而 $$\mathcal{B}^{\mathrm{tr}}$$ 中的对象也被映为零对象.

**[定理 ([Vladimir Drinfeld, 2004](https://www.sciencedirect.com/science/article/pii/S0021869303005829))]** 由 $$\pi^{\mathrm{tr}}$$ 诱导的函子 $$\Phi:\mathcal{A}^{\mathrm{tr}}/\mathcal{B}^{\mathrm{tr}}\to(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$ 是三角等价.

**[证明]** 我们需要验证 $$\Phi$$ 是全忠实且本质满的. 更多细节请看Drinfeld原文.

**<u>第一步:</u>** 证明若 $$\Phi$$ 是全函子则 $$\Phi$$ 本质满. 的确, 若 $$\Phi$$ 是全函子, 则其本质像 $$\op{Im}\Phi$$ 将是 $$(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$ 的三角全子范畴. 根据构造, $$\op{Im}\Phi$$ 包含着 $$\op{Obj}(\mathcal{A}/\mathcal{B})$$, 而 $$(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$ 的对象是由 $$\op{Obj}(\mathcal{A}/\mathcal{B})$$ 通过平移、映射锥生成的, 因此 $$\op{Im}\Phi=(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$, 即 $$\Phi$$ 本质满.

接下来, 我们只需证明 $$\Phi$$ 是全忠实的. 利用dévissage, 我们只需证明对任意 $$X,Y\in\mathcal{A}$$ 和任意 $$i\in\mathbb{Z}$$, 映射

$$
\Phi_{X,Y[i]}:(\mathcal{A}^{\mathrm{tr}}/\mathcal{B}^{\mathrm{tr}})(X,Y[i])\to(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}(X,Y[i])
$$

是双射.

**<u>第二步:</u>** 写出 $$\Phi_{X,Y[i]}$$ 的一个具体表达式.

- 对于左端, 定义一个指标范畴 $$Q_Y$$, 其中
  - 对象: $$\mathcal{A}^{\mathrm{tr}}$$ 中的态射 $$f:Y\to Z$$, 使得 $$\Cone(f)$$ 同构于 $$\mathcal{B}^{\mathrm{tr}}$$ 中某个对象;
  - 态射: $$u:Z\to Z'$$ 使得显然的三角形图表交换.
  
  则这是一个滤过范畴, 且由Verdier商范畴的构造和分式演算的性质可得

  $$
  \mathrm{LHS}\cong\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i\mathcal{A}^{\mathrm{pretr}}(X,Z).
  $$

- 对于右端, 我们注意到对任意 $$(f:Y\to Z)\in Q_Y$$ 有
  
  $$
  \begin{align*}
  &(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}(X,Y[i])\\
  =\:&\mathrm{H}^i(\mathcal{A}/\mathcal{B})^\textrm{pre-tr}(X,Y)\\
  \cong\:&\mathrm{H}^i(\mathcal{A}/\mathcal{B})(X,Y)
  \tag{\(\mathcal{A}/\mathcal{B}\to(\mathcal{A}/\mathcal{B})^\textrm{pre-tr}\) 是全忠实的}\\
  =\:&\mathrm{H}^i(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B})(X,Y)
  \tag{见dg商范畴的构造}\\
  \xrightarrow{\cong}&\mathrm{H}^i(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B})(X,Z)\tag{\(\Cone f\) 在 \(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B}\) 中是可缩的},
    \end{align*}
  $$

  因此

  $$
  \mathrm{RHS}\cong\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B})(X,Z).
  $$

- 由上述计算可见 $$\Phi_{X,Y[i]}=\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i(\alpha_Z)$$, 其中 $$\alpha_Z:\mathcal{A}^{\mathrm{pretr}}(X,Z)\to(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B})(X,Z)$$ 是由dg商函子 $$\mathcal{A}^{\mathrm{pretr}}\to\mathcal{A}^{\mathrm{pretr}}/\mathcal{B}$$ 诱导的态射 $$\Bbbk$$-复形之间的典范单射.

**<u>第三步:</u>** 证明 $$\Phi_{X,Y[i]}$$ 是双射. 我们有复形短正合列 $$0\to\mathcal{A}^{\mathrm{pretr}}(X,Z)\xrightarrow{\alpha_Z}(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B})(X,Z)\to\op{Coker}\alpha_Z\to0$$, 可见我们只需证明 $$\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i(\op{Coker}\alpha_Z)\cong0$$. 根据dg商范畴态射复形的描述, 可知 $$(\mathcal{A}^{\mathrm{pretr}}/\mathcal{B})(X,Z)$$ 有一个穷竭滤过, 使得其 $$0$$-次滤过为 $$\mathcal{A}^{\mathrm{pretr}}(X,Z)$$, 而第 $$m\geq1$$ 次子商为

$$
\bigoplus_{U_1,\cdots,U_m\in\mathcal{B}}\mathcal{A}^{\mathrm{pretr}}(U_m,Z)\otimes\underbrace{S^1\otimes\mathcal{A}^{\mathrm{pretr}}(U_{m-1},U_m)\otimes S^1\otimes\cdots\otimes S^1\otimes\mathcal{A}^{\mathrm{pretr}}(X,U_1)}_{F_{X,U_1,\cdots,U_m}}.
$$

上述滤过也诱导了 $$\op{Coker}\alpha_Z$$ 的一个穷竭滤过, 使得第 $$0$$-次滤过为 $$0$$, 第 $m\geq1$ 次子商如上. 所以, 借助五引理和正向极限的正合性, 我们只需证明: 当 $$m\geq1$$ 时, 对任意 $$i\in\mathbb{Z}$$ 有

$$
\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i\left(\bigoplus_{U_1,\cdots,U_m\in\mathcal{B}}\mathcal{A}^{\mathrm{pretr}}(U_m,Z)\otimes F_{X,U_1,\cdots,U_m}\right)\cong0.
$$

为此注意到 $$\mathcal{A}$$ 是同伦平坦的, 所以 $$\mathcal{A}^{\mathrm{pretr}}$$ 也是, 再由 $$S^1$$ 也是同伦平坦的可知 $$F_{X,U_1,\cdots,U_m}$$ 是同伦平坦的. 由 $$U_m\in\mathcal{B}$$ 可知

$$
\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i\mathcal{A}^{\mathrm{pretr}}(U_m,Z)
=\colim\limits_{(Y\to Z)\in Q_Y}\mathcal{A}^{\mathrm{tr}}(U_m,Z[i])
=(\mathcal{A}^{\mathrm{tr}}/\mathcal{B}^{\mathrm{tr}})(U_m,Y[i])=0,
$$

因此由[引理](#Drinfeld定理中要用的引理)可知 $$\colim\limits_{(Y\to Z)\in Q_Y}\mathrm{H}^i(\mathcal{A}^{\mathrm{pretr}}(U_m,Z)\otimes F_{X,U_1,\cdots,U_m})=0$$. **[证毕]**

## 一般情形

- 设 $$\mathcal{A}$$ 是一个一般的dg范畴 (从而不一定是同伦平坦的), $$\mathcal{B}$$ 是 $$\mathcal{A}$$ 的dg全子范畴. 我们按如下方式构造一个dg范畴 $$\mathcal{A}/\mathcal{B}$$:
  - 任取 $$\mathcal{A}$$ 的一个同伦平坦分解 $$p:\tilde{\mathcal{A}}\rightarrow\mathcal{A}$$, 则我们有三角等价 $$p^{\mathrm{tr}}:\tilde{\mathcal{A}}^{\mathrm{tr}}\rightarrow\mathcal{A}^{\mathrm{tr}}$$;
  - 记 $$\tilde{\mathcal{B}}$$ 为 $$\tilde{\mathcal{A}}$$ 的一个dg全子范畴, 其对象是 $$\{B\in\tilde{\mathcal{A}}\mid\exists B'\in\mathcal{B}$$ 使得在 $$\mathrm{H}^0\mathcal{A}$$ 中 $$p(B)\cong B'\}$$. 则我们有三角等价 $$\tilde{\mathcal{A}}^{\mathrm{tr}}/\tilde{\mathcal{B}}^{\mathrm{tr}}\xrightarrow{\sim}\mathcal{A}^{\mathrm{tr}}/\mathcal{B}^{\mathrm{tr}}$$;
  - 作同伦平坦情形的dg商范畴 $$\tilde{\mathcal{A}}/\tilde{\mathcal{B}}$$. 我们称之为 $$\mathcal{A}$$ 关于 $$\mathcal{B}$$ 的 **[dg商范畴]**, 仍记为 $$\mathcal{A}/\mathcal{B}$$. 我们称 $$\mathsf{Hqe}$$ 中的态射 $$Q:\mathcal{A}\xleftarrow{p}\tilde{\mathcal{A}}\xrightarrow{\pi}\tilde{\mathcal{A}}/\tilde{\mathcal{B}}$$ 为 **[dg商函子]**. 此时我们仍有三角等价 $$\mathcal{A}^{\mathrm{tr}}/\mathcal{B}^{\mathrm{tr}}\xleftarrow{\sim}\tilde{\mathcal{A}}^{\mathrm{tr}}/\tilde{\mathcal{B}}^{\mathrm{tr}}\xrightarrow{\sim}(\tilde{\mathcal{A}}/\tilde{\mathcal{B}})^{\mathrm{tr}}\xlongequal{\text{def}}(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$.

**[命题]** 按上述方式构造的dg商范畴 $$Q:\mathcal{A}\to\tilde{\mathcal{A}}/\tilde{\mathcal{B}}$$, 满足[定义](#dg商范畴)中的泛性质.

**[证明]** 我们考虑三个由特殊到一般的情形.

- 我们先假设 $$\mathcal{A}$$ 是余纤维的; 特别地, $$\mathcal{A}$$ 是同伦平坦的. 我们需要证明: 对 $$\mathsf{Hqe}$$ 中的任意态射 $$F:\mathcal{A}\to\mathcal{C}$$, 若 $$F$$ 零化 $$\mathcal{B}$$, 则存在唯一的态射 $$G:\mathcal{A}/\mathcal{B}\to\mathcal{C}$$ 使得 $$F=\bar F\circ Q$$. 证明分为两步.
  - **<u>第一步:</u>** $$\bar F$$ 的存在性. 注意到此时 $$\mathcal{A}$$ 是余纤维对象, $$\mathcal{C}$$ 是纤维对象, 所以我们不妨设 $$F$$ 是一个dg函子. 此时对任意 $$U\in\mathcal{B}$$, 像对象 $$FU$$ 在 $$\mathrm{H}^0\mathcal{C}$$ 中是零对象, 即存在 $$h_U\in\mathcal{C}(FU,FU)^{-1}$$ 使得 $$d(h_U)=\id_{FU}$$. 由 $$\mathcal{A}/\mathcal{B}$$ 的构造, 我们可以定义一个dg函子 $$G:\mathcal{A}/\mathcal{B}\to\mathcal{C}$$, 它在 $$\mathcal{A}$$ 的对象和态射上的定义方式与 $$F$$ 一样, 且将 $$\varepsilon_U$$ 映为 $$h_U$$. 函子 $$G$$ 是良定义的, 且显然满足 $$F=G\circ\pi$$.
  - **<u>第二步:</u>** $$\bar F$$ 的唯一性. 因为 $$\mathcal{A}/\mathcal{B}$$ 是向 $$\mathcal{A}$$ 自由添加态射得到的, 所以 $$\pi:\mathcal{A}\to\mathcal{A}/\mathcal{B}$$ 是余纤维化, 从而此时 $$\mathcal{A}/\mathcal{B}$$ 也是余纤维对象. 假设存在 $$\mathsf{Hqe}$$ 中的两个态射 $$G_1,G_2:\mathcal{A}/\mathcal{B}\to\mathcal{C}$$ 使得 $$F=G_1\circ Q=G_2\circ Q$$. 不妨设 $$G_1,G_2$$ 就是两个dg函子, 则我们的目标是证明 $$G_1$$ 同伦于 $$G_2$$. 我们已知在 $$\mathsf{dgCat}_\Bbbk$$ 中 $$G_1\circ Q$$ 同伦于 $$G_2\circ Q$$, 从而对于 $$\mathcal{C}$$ 的任意路对象 $$\mathcal{C}\xrightarrow[\sim]{s}P\mathcal{C}\xrightarrow{(q_1,q_2)}\mathcal{C}\times\mathcal{C}$$ 均存在一个右同伦 $$H:\mathcal{A}\to P\mathcal{C}$$ 使得 $$q_1\circ H=G_1\circ Q$$, $$q_2\circ H=G_2\circ Q$$. 考虑下图
    
    $$
    \xymatrix{
    	\mathcal{A}\ar[r]^H\ar[d]_\pi & P\mathcal{C}\ar[d]^{(q_1,q_2)}\\
    	\mathcal{A}/\mathcal{B}\ar[r]_{(G_1,G_2)}\ar@{-->}[ru]^{H'} & \mathcal{C}\times\mathcal{C}.
    }
    $$
    
    我们希望找到上图中的一个提升 $$H'$$, 这样就能得出 $$G_1\sim_rG_2$$. 但我们只知道 $$\pi$$ 是余纤维化, $$(q_1,q_2)$$ 是纤维化, 因此不能直接用提升公理 (CM4) 得到 $$H'$$. 我们将采用另一种方法.
    
    对任意 $$U\in\mathcal{B}$$, 态射 $$(q_1,q_2)$$ 诱导了一个dg代数同态
    
    $$
    q_U:\op{End}_{P\mathcal{C}}(H(U))\to\op{End}_{\mathcal C}(G_1(U))\times\op{End}_{\mathcal C}(G_2(U)).
    $$
    
    我们将证明 $$q_U$$ 是满的拟同构.
    
    - **<u>满:</u>** 这是因为Dwyer--Kan纤维化是全函子, 在态射复形上是满射.
    - **<u>拟同构:</u>** 由 $$U\in\mathcal{B}$$ 可知 $$G_1(U),G_2(U)$$ 都是可缩对象, 从而 $$\op{End}_{\mathcal C}(G_1(U))\times\op{End}_{\mathcal C}(G_2(U))$$ 是可缩的. 因为 $$q_1$$ 是拟等价, 所以我们有拟同构 $$q_1:\op{End}_{P\mathcal{C}}(H(U))\to\op{End}_{\mathcal C}(G_1(U))$$, 因此 $$\op{End}_{P\mathcal{C}}(H(U))$$ 也是可缩的. 因此 $$q_U$$ 是拟同构.
    
    由此可知, 存在一个收缩同伦 $$c_U\in\op{End}_{P\mathcal{C}}(H(U))$$ 使得 $$q_U(c_U)=(G_1(\varepsilon_U),G_2(\varepsilon_U))$$, 即 $$q_1(c_U)=G_1(\varepsilon_U)$$, $$q_2(c_U)=G_2(\varepsilon_U)$$. 于是我们可以定义函子 $$H':\mathcal{A}/\mathcal{B}\to P\mathcal{C}$$, 使得它在 $$\mathcal{A}$$ 的对象和态射上的定义与 $$H$$ 一致, 且对任意 $$U\in\mathcal{B}$$ 有 $$\varepsilon_U\mapsto c_U$$. 由构造不难验证 $$H'$$ 是一个满足要求的提升. 结论得证.
  
- 接下来我们考虑 $$\mathcal{A}$$ 是同伦平坦的情形. 取 $$\mathcal{A}$$ 的一个余纤维替换 $$q:\mathcal{A}'\to\mathcal{A}$$, 其中 $$q$$ 是一个平凡纤维化. 特别地, $$q$$ 是拟等价, 且在对象集上是满的. 我们令 $$\mathcal{B}'$$ 是由 $$q^{-1}(\mathcal{B})$$ 中的对象构成的 $$\mathcal{A}'$$ 的全子范畴, 不难验证 $$q\vert_{\mathcal{B}'}:\mathcal{B}'\to\mathcal{B}$$ 是一个拟等价. 由dg商的构造, 我们有dg函子的交换图表

  $$
  \xymatrix{
  	\mathcal{A}'\ar[r]^-{\pi'}\ar[d]_q & \mathcal{A}'/\mathcal{B}'\ar[d]^{\bar q}\\
  	\mathcal{A}\ar[r]^-\pi & \mathcal{A}/\mathcal{B},
  }
  $$
  
  其中 $$\bar q$$ 将 $$\varepsilon_U$$ ($$U\in\mathcal{B}$$) 映为 $$\varepsilon_{q(U)}$$. 
  
  **断言:** $$\bar q$$ 是拟等价. 实际上, 由上图, 我们得到三角函子的交换图表
  
  $$
  \xymatrix{
	(\mathcal{A}')^{\mathrm{tr}}\ar[r]^-{(\pi')^{\mathrm{tr}}}\ar[d]_{q^{\mathrm{tr}}} & (\mathcal{A}'/\mathcal{B}')^{\mathrm{tr}}\ar[d]^{\bar q^{\mathrm{tr}}}\\
	\mathcal{A}^{\mathrm{tr}}\ar[r]^-{\pi^{\mathrm{tr}}} & (\mathcal{A}/\mathcal{B})^{\mathrm{tr}},
  }
  $$
  
  其中, 由Drinfeld定理可知, 两个水平箭头上的函子都是三角等价. 因为 $$q$$ 是拟等价, 所以 $$q^{\mathrm{tr}}$$ 也是三角等价, 因此 $$\bar q^{\mathrm{tr}}$$ 也是三角等价, 由此我们推出了 $$\bar q$$ 是拟全忠实的. 很明显 $$\bar q$$ 在对象集上是满的, 所以 $$\bar q$$ 是拟等价.
  
  因此在 $$\mathsf{Hqe}$$ 中我们有 $$\pi=\bar q^{-1}\circ\pi'\circ q$$, 其中 $$\bar q$$ 和 $$q$$ 在这里都是可逆的. 于是 $$\pi'$$ 的泛性质通过两个同构传递给了 $$\pi$$.
- 最后, 我们考虑一般情形. 设 $$\mathcal{A}$$ 是一个任意的dg范畴. 考虑 $$\mathcal{A}$$ 的任意一个同伦平坦分解 $$p:\tilde{\mathcal{A}}\to\mathcal{A}$$, 并按照构造中的方式, 定义 $$\tilde{\mathcal{A}}$$ 的一个dg全子范畴 $$\tilde{\mathcal{B}}$$. 此时dg商函子为右分式 $$Q:\mathcal{A}\xleftarrow{p}\tilde{\mathcal{A}}\xrightarrow{\pi}\tilde{\mathcal{A}}/\tilde{\mathcal{B}}$$. 对任意dg范畴 $$\mathcal{C}$$ 和任意dg函子 $$F:\mathcal{A}\to\mathcal{C}$$, 假设 $$F$$ 零化 $$\mathcal{B}$$, 则 $$F\circ p$$ 零化 $$\tilde{\mathcal{B}}$$, 从而由上一种情形可知, 在 $$\mathsf{Hqe}$$ 中存在唯一的态射 $$\bar F:\tilde{\mathcal{A}}/\tilde{\mathcal{B}}\to\mathcal{C}$$ 使得 $$F\circ p=\bar F\circ\pi$$. 从而在 $$\mathsf{Hqe}$$ 中我们有 $$F=\bar F\circ\pi\circ p^{-1}=\bar F\circ Q$$. **[证毕]**

------