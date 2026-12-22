---
layout: post
title: 同伦范畴
permalink: /Notes/dg-categories/homotopy-categories/
math: true
---

本节所有dg范畴都假定为小的. 我们只考虑右dg模. 左模情形是完全对偶的.

# 同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$

## 同伦

- 设 $$\mathcal{A}$$ 是一个dg范畴, $$M,N$$ 是右dg $$\mathcal{A}$$-模.
  - 两个链映射 $$f,g:M\to N$$ 称为 **[同伦的]**, 如果存在 $$(-1)$$-次分次同态 $$h:M\to N$$, 使得 $$f-g=d(h)=d_N\circ h+h\circ d_M$$, 这里的 $$d$$ 是态射复形 $$\Hom_{\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}}(M,N)=\scHom_{\mathcal{A}}(M,N)$$ 的微分.
  - 等价地, $$f,g$$ 是同伦的, 如果在 $$\scHom_{\mathcal{A}}(M,N)$$ 中, $$f,g$$ 给出同一个 $$0$$-上同调类.
  - 容易验证同伦关系是 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 的全体态射上的一个同余关系, 即:
    - 同伦是一个等价关系 (自反性、对称性、传递性);
    - 复合保持同伦: 若 $$f\sim f'$$, $$g\sim g'$$, 则 $$g\circ f\sim g'\circ g'$$, 这里我们假定复合都是有意义的.

## 同伦范畴

- 右dg模范畴 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 的 **[同伦范畴]** $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 定义为 $$\mathrm{H}^0(\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A})$$, 更具体地:
  - 对象: 和 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 一样, 是所有的右dg $$\mathcal{A}$$-模;
  - 态射: $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(M,N)=\Hom_{\mathcal{A}}(M,N)/\sim$$, 其中 $$\sim$$ 是同伦关系.
  - 复合: 同伦类的复合 ($$\sim$$ 是同余关系保证了复合是良定义的).
- $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 是三角范畴.
  - $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中的好三角刻画如下: 对于dg模的分次可裂短正合列 $$0\to L\xrightarrow{u}M\xrightarrow{v}N\to0$$, 存在一个好三角 $$L\xrightarrow{u}M\xrightarrow{v}N\xrightarrow{w}L[1]$$, 其中 $$w=\pi\circ d_M\circ s$$, 其中 $$s$$ 是 $$v$$ 的一个分次截面, $$\pi$$ 是 $$u$$ 的一个分次收缩, 且 $$\pi\circ s=0$$ (相当于选择了分次范畴中的一个直和分解 $$M=L\oplus N$$). 在同伦范畴里 $$w$$ 不依赖于 $$\pi,s$$ 的选取. 任何好三角都同构于一个这样给出的三角.
  - 有多种证法:
    - 对于dg代数的的dg模范畴, 章璞《三角范畴与导出范畴》第二章1-5节基本上可以照搬过来; 而对于dg范畴 $$\mathcal{A}$$, 也可以转化到 $$\tilde{\mathcal{A}}$$ 的dg幺模范畴中进行证明.
    - Keller《Deriving DG categories》第2.2小节, 在 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 上配备全体分次可裂短正合列构成的Quillen正合结构, 使之成为一个Frobenius范畴, 从而将 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 实现为其稳定三角范畴.
- **[关键公式]**: $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(M[m],N[n])\cong \mathrm{H}^{n-m}\scHom_{\mathcal{A}}(M,N)$$. 见章璞《三角范畴与导出范畴》第2.7节.
- 给定dg双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$.
  - 函子 $$M\otimes_\mathcal{B}-:\mathcal{B}\text{-}\mathsf{Mod}\text{-}\mathcal{C}\to\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{C}$$ 保持同伦关系、平移、映射锥, 因此给出了同伦范畴之间的三角函子 $$M\otimes_\mathcal{B}-:\mathbf{H}(\mathcal{B}\text{-}\mathsf{Mod}\text{-}\mathcal{C})\to\mathbf{H}(\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{C})$$;
  - 出于类似的原因, 我们有三角函子 $$\scHom_{\mathcal{A}}(M,-):\mathbf{H}(\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{C})\to\mathbf{H}(\mathcal{B}\text{-}\mathsf{Mod}\text{-}\mathcal{C})$$;
  - 我们仍有伴随对 $$M\otimes_\mathcal{B}-\dashv\scHom_{\mathcal{A}}(M,-):\mathbf{H}(\mathcal{B}\text{-}\mathsf{Mod}\text{-}\mathcal{C})\to\mathbf{H}(\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{C})$$.
- 给定dg双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$.
  - 我们有三角函子 $$-\otimes_\mathcal{A}M:\mathbf{H}(\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$.
  - 我们有三角函子 $$\scHom_{\mathcal{B}}(M,-):\mathbf{H}(\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{B})\to\mathbf{H}(\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{A})$$.
  - 我们有伴随对 $$-\otimes_\mathcal{A}M\dashv\scHom_{\mathcal{B}}(M,-):\mathbf{H}(\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$.
- 给定dg函子 $$F:\mathcal{A\to B}$$. 我们有伴随三元组 (仍记为) $$F_!\dashv F^*\dashv F_*:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B})$$.

# dg模的分解

## 同伦投射模

- dg $$\mathcal{A}$$-模 $$P$$ 称为 **[同伦投射模]**, 如果对任意零调dg模 $$N$$ 有 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(P,N)=0$$, 或等价地, 如果对任意零调dg模 $$N$$, 态射复形 $$\scHom_{\mathcal{A}}(P,N)$$ 是零调的.
  - 全体同伦投射模关于同伦等价、平移、映射锥、任意直和封闭, 因此构成同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的一个局部化子范畴 $$\mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A})$$.
  - 设 $$P_{\mathcal{A}}$$ 是同伦投射 $$\mathcal{A}$$-模, 双模 $${}_\mathcal{A}Q_\mathcal{B}$$ 是同伦投射 $$\mathcal{B}$$-模. 则 $$P\otimes_{\mathcal{A}}Q$$ 是同伦投射 $$\mathcal{B}$$-模. **[证明]** 利用伴随同构 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B})}(P\otimes_{\mathcal{A}}Q,N)$$ $$\cong$$ $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(P,\scHom_{\mathcal{B}}(Q,N))$$ 即可.
  - 例: 若 $$\mathcal{A}$$ 是普通代数 (无分次, 无微分), 则一个上有界投射 $$\mathcal{A}$$-模复形是一个同伦投射复形.
  - 例: 对任意对象 $$A\in\mathcal{A}$$ 和整数 $$k$$, 模 $$\widehat{A}[k]$$ 是同伦投射模, 因为 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(\widehat{A}[k],N)\cong \mathrm{H}^{-k}\scHom_{\mathcal{A}}(\widehat{A},N)\cong \mathrm{H}^{-k}N(A)=0$$.
  - 常用事实: 一个零调的同伦投射模 $$P$$ 是可缩的. 实际上, $$P$$ 的双重特性保证了 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(P,P)=0$$, 从而 $$\mathbf{1}_P$$ 是零伦的, 即 $$P$$ 是可缩的.
- dg $$\mathcal{A}$$-模 $$M$$ 的一个 **[同伦投射分解]** 是一个拟同构的链映射 $$\mathbf{p}M\to M$$, 其中 $\mathbf{p}M$ 是同伦投射的.

### 半自由dg模
- dg $$\mathcal{A}$$-模 $$P$$ 称为 **[半自由的]**, 如果存在 $$P$$ 的dg子模的过滤

  $$
  0=F_{-1}P\subset F_0P\subset F_1P\subset\cdots F_pP\subset F_{p+1}P\subset\cdots\subset P\notag
  $$

  使得
  - (1) 该过滤是穷竭的, 即 $$P=\bigcup F_pP$$;
  - (2) 每个包含映射 $$F_{p-1}P\to F_pP$$ ($$p\geq0$$) 都是分次可裂单的;
  - (3) 每个商 $$F_{p}P/F_{p-1}P$$ ($$p\geq0$$) 都同构于若干个可表模的平移 $$\widehat{A}[i]$$ 的直和.
- dg $$\mathcal{A}$$-模 $$M$$ 的一个 **[半自由分解]** 是一个拟同构的链映射 $$P\to M$$, 使得 $$P$$ 是半自由的.

**[引理]** 任何半自由模 $$P$$ 都是同伦投射的.

**[证明]** 考察 $$P$$ 的满足定义中条件的一个过滤 $$\{F_pP\}$$. 引入符号: 对于 $$p<q$$, 记 $$\iota_{pq}:F_pP\to F_qP$$ 为包含映射, 取 $$\iota_{p,p+1}$$ 的一个收缩 $$s_{p+1,p}$$, 令 $$s_{qp}=s_{p+1,p}\circ\cdots\circ s_{q,q-1}$$. 由归纳极限的定义和 (1), 我们有dg模链映射的短正合列 $$0\to\bigoplus F_pP\xrightarrow{\Phi}\bigoplus F_pP\to P\to0$$, 其中 $$\Phi=(\Phi_{pq})$$ 定义为 $$\Phi_{pp}=-\iota_{pp}$$, $$\Phi_{p+1,p}=\iota_{p,p+1}$$, 其他分量都为零, 第二个态射由包含映射 $$F_pP\to P$$ 组成. 实际上 $$\Phi$$ 还是分次可裂单的, 它的一个分次左逆为 $$\Psi=(\Psi_{pq})$$, 其中 $$\Psi_{pq}=s_{qp}$$ ($$p<q$$), 其他分量都为零. 因此我们有 $$\mathbf{H}(\mathsf{Mod}\text{-}\tilde{\mathcal{A}})$$ 中的好三角 $$\bigoplus F_pP\xrightarrow{\Phi}\bigoplus F_pP\to P\to\bigoplus F_pP[1]$$. 要证 $$P$$ 是同伦投射的, 利用同伦投射模构成 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的局部化子范畴, 我们只需证明每个 $$F_pP$$ 都是同伦投射的. 为此, 利用任意可表模的平移 $$\widehat{A}[i]$$ 都是同伦投射的, 以及 (2)(3), 不难归纳证明 $$F_pP$$ 都是同伦投射的. **[证毕]**

### 同伦投射分解

**[定理]** 对任意dg模 $$M$$, 存在一个好三角 $$\mathbf{p}M\to M\to\mathbf{a}M\to\mathbf{p}M[1]$$, 其中 $$\mathbf{p}M$$ 是一个同伦投射模, $$\mathbf{a}M$$ 是一个零调模.

**[证明]** 因为 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 等价于 $$\mathsf{Mod}\text{-}\tilde{\mathcal{A}}$$, 我们可以在后者中完成证明. 假设 $$\tilde{\mathcal{A}}$$ 是一个有足够多正交幂等元 $$\{e_i\}_{i\in I}$$ 的dg代数, 记 $$P(i)=e_i\tilde{\mathcal{A}}$$, 它是由形如 $$\widehat A$$ 的 dg $$\mathcal{A}$$-模给出的, 因此是同伦投射模. 以下证明模仿了《On the construction of triangle equivalences》by Bernhard Keller; 另见《The Stacks Project》[引理09KP](https://stacks.math.columbia.edu/tag/09KP).

**<u>第一步</u>**: 断言: 对任意dg模 $$M$$, 存在链映射 $$P\to M$$, 使得
- $$P\to M$$ 是满射;
- $$Z(P)\to Z(M)$$ 也是满射;
- 存在分次可裂短正合列 $$0\to P'\to P\to P''\to0$$, 使得 $$P',P''$$ 都同构于若干个 $$P_i$$ 的平移的直和.

为此, 对任意 $$m\in M$$ ($$\vert m\vert=k$$), 由幺性不妨设存在 $$i\in I$$ 使得 $$m\in Me_i$$, 我们构造一个dg模 $$P_m$$ 如下. 作为分次模, $$P_m=P(i)[-k]\oplus P(i)[-k-1]$$, 记生成元 $$x=e_i[-k],y=e_i[-k-1]$$, 我们规定微分为 $$d(x)=y$$, $$d(y)=0$$. 则存在唯一的dg模同态 $$P_m\to M$$ 使得 $$x\mapsto m$$, $$y\mapsto d(m)$$. 对所有齐次元 $$m$$ 都构造这样的 $$P_m\to M$$, 则显然 $$\bigoplus_{m\in M}P_m\to M$$ 是满射. 另一方面, 对任意 $$m\in\mathrm{Z}(M)$$ ($$\vert m\vert=k$$), 构造一个dg模 $$Q_m$$ 如下. 作为分次模, $$Q_m=P(i)[-k]$$, 记生成元 $$x=e_i[-k]$$, 规定微分为 $$d(x)=0$$. 则存在唯一的dg模同态 $$Q_m\to M$$ 使得 $$x\mapsto m$$. 对所有齐次闭元 $$m\in\mathrm{Z}(M)$$ 构造这样的 $$Q_m\to M$$, 则 $$\bigoplus_{m\in\mathrm{Z}(M)}Q_m\to\mathrm{Z}(M)$$ 是满射. 令 $$P=\bigoplus_{m\in M}P_m\oplus\bigoplus_{m\in\mathrm{Z}(M)}Q_m$$, 容易看出 $$P\to M$$ 符合要求.

**<u>第二步</u>**: 对任意dg模 $$M$$, 我们记 $$M_0=M$$ 并递归构造短正合列 $$0\to M_{i+1}\to P_i\to M_i\to0$$, 其中 $$P_i\to M_i$$ 符合第一步的条件. 我们就得到了dg模的复形 $$A^{\bullet\bullet}=(\cdots\to P_2\xrightarrow{f_2}P_1\xrightarrow{f_1}P_0\to M\to0)$$. 容易看出这是一个正合列, 且 $$\cdots\to Z(P_2)\xrightarrow{f_2}Z(P_1)\xrightarrow{f_1}Z(P_0)\to Z(M)\to0$$ 也是正合列.

我们把 $$P^{\bullet\bullet}=(\cdots\to P_2\xrightarrow{f_2}P_1\xrightarrow{f_1}P_0\to0)$$ 和 $$M^{\bullet\bullet}=(\cdots\to0\to M\to0)$$ 都视为 $$\Bbbk$$-模双复形 ($$P^{\bullet\bullet}$$ 的列是诸 $$P_i$$, 微分向上, 而行是每个 $$P_i$$ 的同次项构成的复形; $$M^{\bullet\bullet}$$ 只有一列), 则上述dg模复形给出了双复形的链映射 $$P^{\bullet\bullet}\to M^{\bullet\bullet}$$ 以及dg模复形的好三角 $$P^{\bullet\bullet}\to M^{\bullet\bullet}\to A^{\bullet\bullet}\to P^{\bullet\bullet}[1]$$. 取全复形 $$P=\mathop{\mathrm{Tot}}(P^{\bullet\bullet})$$ ($$P^n=\bigoplus_{p\geq0}P_p^{n+p}$$) 就得到了链映射 $$P\to M$$ 以及dg模的好三角 $$P\to M\to\mathop{\mathrm{Tot}}(A^{\bullet\bullet})\to P[1]$$. 我们来证明 $$P\to M$$ 就是 $$M$$ 的一个同伦投射分解.

先证 $$P$$ 是同伦投射模. 根据第一步, 我们来构造 $$P$$ 的一个过滤 $$(F_pP)_{p\geq0}$$. 我们定义 $$F_{2p+1}P=\mathop{\mathrm{Tot}}(P^{\bullet\bullet}_{\leq p})$$, 其中  $$P^{\bullet\bullet}_{\leq p}=(\cdots\to0\to P_p\to\cdots\to P_2\xrightarrow{f_2}P_1\xrightarrow{f_1}P_0\to0)$$ 是左截断. 利用第一步中的正合列 $$0\to P'_p\to P_p\to P''_p\to0$$, 我们定义 $$F_{2p}P=\mathop{\mathrm{Tot}}(\cdots\to0\to P'_p\to P_{p-1}\to\cdots\to P_2\xrightarrow{f_2}P_1\xrightarrow{f_1}P_0\to0)$$; 特别地 $$F_0P=\mathop{\mathrm{Tot}}(\cdots\to0\to P'_0\to0)$$. 不难发现, 这些 $$F_pP$$ ($$p\geq0$$) 都是 $$P$$ 的dg子模, 且由第一步的构造可知 $$(F_pP)_{p\geq0}$$ 满足条件 (2)(3). 因此, $$P$$ 是半自由模, 从而是同伦投射模.

然后我们证明 $$P\to M$$ 是拟同构. 为此只需证明 $$\mathop{\mathrm{Tot}}(A^{\bullet\bullet})$$ 是零调的. 对任意复形 $$L$$ 和整数 $$n\in\mathbb{Z}$$, 定义截断复形 $$\tau_{\leq n}L=(\cdots\to L^{n-2}\to L^{n-1}\to \mathrm{Z}^n(L)\to0)$$. 我们定义截断双复形 $$\tau_{\leq n}A^{\bullet\bullet}=(\cdots\to\tau_{\leq n}P_2\xrightarrow{\tau_{\leq n}f_2}\tau_{\leq n}P_1\xrightarrow{\tau_{\leq n}f_1}\tau_{\leq n}P_0\to\tau_{\leq n}M\to0)$$. 显然 $$\mathop{\mathrm{Tot}}(A^{\bullet\bullet})=\colim_n\mathop{\mathrm{Tot}}(\tau_{\leq n}A^{\bullet\bullet})$$. 因为 $$\tau_{\leq n}A^{\bullet\bullet}$$ 是第三象限双复形, 且由构造可知它是行正合的, 由谱序列可知 $$\mathop{\mathrm{Tot}}(\tau_{\leq n}A^{\bullet\bullet})$$ 是零调的. 因为正向极限与同调可交换, 所以 $$\mathop{\mathrm{Tot}}(A^{\bullet\bullet})$$ 是零调的.

我们取 $$\mathbf{p}M=P,\mathbf{a}M=\mathop{\mathrm{Tot}}(A^{\bullet\bullet})$$ 即可. **[证毕]**

**[定理]** 一个dg模 $$P$$ 是同伦投射的, 当且仅当 $$P$$ 同伦等价于一个半自由dg模.

**[证明]** 充分性: 我们已经知道一个半自由dg模是同伦投射的. 必要性: 设 $$P$$ 是同伦投射的, 根据上述定理的证明, 存在一个拟同构 $$\mathbf{p}P\to P$$, 其中 $$\mathbf{p}P$$ 是半自由的. 其映射锥是一个零调的同伦投射模, 从而是可缩的, 因此 $$\mathbf{p}P\to P$$ 实际上是一个同伦等价. **[证毕]**

## 同伦内射模

- dg $$\mathcal{A}$$-模 $$I$$ 称为 **[同伦内射模]**, 如果对任意零调dg模 $$N$$ 有 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(N,I)=0$$, 或等价地, 如果对任意零调dg模 $$N$$, 态射复形 $$\scHom_{\mathcal{A}}(N,I)$$ 是零调的.
  - 全体同伦内射模关于同伦等价、平移、映射锥、任意直积封闭, 因此构成同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的一个余局部化子范畴 $$\mathbf{H}(\mathsf{hInj}\text{-}\mathcal{A})$$.
  - 例: 若 $$\mathcal{A}$$ 是普通代数 (无分次, 无微分), 则一个下有界内射 $$\mathcal{A}$$-模复形是一个同伦内射复形.
  - 例: 取 $$\Bbbk$$-模范畴的一个内射余生成子 $$E$$. 对任意对象 $$A\in\mathcal{A}$$, 定义右dg $$\mathcal{A}$$-模 $$\check A=\scHom_{\Bbbk}(\mathcal{A}(A,-),E)$$. 则对任意整数 $$k$$, 模 $$\check{A}[k]$$ 是同伦内射模. **[证明]** 实际上, $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(N,\check{A}[k])$$ $$\cong$$ $$\mathrm{H}^k\scHom_{\mathcal{A}}(N,\check{A})$$, 其中 $$\scHom_{\mathcal{A}}(N,\check{A})$$ $$\cong$$ $$\scHom_{\Bbbk}(N\otimes_{\mathcal{A}}\mathcal{A}(A,-),E)$$ $$\cong$$ $$\scHom_{\mathcal{A}}(\mathcal{A}(A,-),\scHom_{\Bbbk}(N,E))$$ $$\cong$$ $$\scHom_\Bbbk(N(A),E)$$, 最后一步同构是Yoneda引理. 因为 $$N$$ 是零调模, 且 $$E$$ 是内射 $$\Bbbk$$-模, 所以 $$\scHom_\Bbbk(N(A),E)$$ 是正合 $$\Bbbk$$-复形, 同调群为零. **[证毕]**
  - 常用事实: 一个零调的同伦内射模 $$I$$ 是可缩的. 实际上, $$I$$ 的双重特性保证了 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(I,I)=0$$, 从而 $$\mathbf{1}_I$$ 是零伦的, 即 $$I$$ 是可缩的.
- dg $$\mathcal{A}$$-模 $$M$$ 的一个 **[同伦内射分解]** 是一个拟同构的链映射 $$M\to\mathbf{i}M$$, 其中 $$\mathbf{i}M$$ 是同伦内射的.

以下两个定理的证明, 与同伦投射分解的情形类似, 我们只给出陈述, 不再证明.

**[定理]** 对任意dg模 $$M$$, 存在一个好三角 $$\mathbf{a}'M\to M\to\mathbf{i}M\to\mathbf{a}'M[1]$$, 其中 $$\mathbf{i}M$$ 是一个同伦内射模, $$\mathbf{a}'M$$ 是一个零调模. **[证明略]**

**[定理]** 一个dg模 $$I$$ 是同伦内射的, 当且仅当 $$I$$ 同伦等价于一个具有性质 (I) 的dg模. 这里我们说dg模 $$I$$ 具有 **[性质 (I)]**, 如果存在满足如下三条性质的dg子模的下降过滤

$$
I=F_0P\supset F_1P\supset\cdots F_pP\supset F_{p+1}P\supset\cdots\supset0
\notag
$$

- (1) $$I=\lim I/F_pI$$;
- (2) 每个商同态 $$I/F_{p+1}I\to I/F_pI$$ ($$p\geq0$$) 都是分次可裂满的;
- (3) 商 $$F_pI/F_{p+1}I$$ ($$p\geq0$$) 同构于若干个 $$\check{A}$$ ($$A\in\mathcal{A}$$) 的平移的直积的直和项. **[证明略]**

## 分解函子

- 通过选定同伦投射分解, 可得函子 $$\mathbf{p}:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A})$$, 这里 $$\mathsf{hProj}\text{-}\mathcal{A}$$ 是全体同伦投射右dg模的加法范畴.
  - 实际上, $$\mathbf{p}$$ 还是三角函子.
  - 实际上, $$\mathbf{p}$$ 还将拟同构映为同伦等价. 因为, 若 $$f:M\to N$$ 是右dg模的拟同构, 则
    
    $$
    \begin{CD}
    \mathbf{p}M @>>> M @>>> \mathbf{a}M @>>> \mathbf{p}M[1]\\
    @V\mathbf{p}fVV @VfVV @V\mathbf{a}fVV @V\mathbf{p}f[1]VV\\
    \mathbf{p}N @>>> N @>>> \mathbf{a}N @>>> \mathbf{p}N[1]\\
    \end{CD}\notag
    $$
    
    这里 $$f,\mathbf{a}f$$ 都是拟同构, 因此由五引理可知 $$\mathbf{p}f$$ 也是拟同构. 而 $$\Cone(\mathbf{p}f)$$ 是零调的同伦投射模, 从而是可缩的, 因此 $$\mathbf{p}f$$ 是同伦等价.
  - 我们有伴随对 $$\mathrm{inc}\dashv\mathbf{p}:\mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$.
- 同理, $$\mathbf{a}$$ 可以做成一个函子 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})$$, 且有伴随对 $$\mathbf{a}\dashv\mathrm{inc}:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})$$.
- 同理, $$\mathbf{i}$$ 可以做成一个函子 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{hInj}\text{-}\mathcal{A})$$, 且有伴随对 $$\mathbf{i}\dashv\mathrm{inc}:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{hInj}\text{-}\mathcal{A})$$.
- 同理, $$\mathbf{a}'$$ 可以做成一个函子 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})$$, 且有伴随对 $$\mathrm{inc}\dashv\mathbf{a}':\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$.

# $$\mathsf{Mod}\text{-}\mathcal{A}$$ 的模型结构

关于模型范畴的主要参考文献:
- <a id="hovey">[Ho]</a> M. Hovey, [*Model categories*](https://pubs.ams.org/view?ProductCode=SURV/63)
- <a id="hirschhorn">[Hi]</a> Philip S. Hirschhorn, [*Model Categories and Their Localizations*](https://pubs.ams.org/view?ProductCode=SURV/99)

## 模型范畴理论简要回顾

以下只是一份简略的总结, 不可能涵盖所有结果. 本笔记后续若要用模型范畴的结论, 将尽可能引用上面两篇文献.
- 一个 **[模型范畴]** 是一个局部小范畴 $$\mathcal{C}$$ 连同三个态射类 $$\mathsf{Cof},\mathsf{Weq},\mathsf{Fib}$$, 其中
  - $$\mathsf{Weq}$$ 的成员称为 **[弱等价]**, 记为 $$\overset{\sim}{\to}$$;
  - $$\mathsf{Cof}$$ 的成员称为 **[余纤维化]**, 记为 $$\hookrightarrow$$;
  - $$\mathsf{Fib}$$ 的成员称为 **[纤维化]**, 记为 $$\twoheadrightarrow$$;
  - $$\mathsf{Cof}\cap\mathsf{Weq}$$ 的成员称为 **[平凡余纤维化]**, 记为 $$\overset{\sim}{\hookrightarrow}$$;
  - $$\mathsf{Fib}\cap\mathsf{Weq}$$ 的成员称为 **[平凡纤维化]**, 记为 $$\overset{\sim}{\twoheadrightarrow}$$.

  并且满足下列5条公理:
  1. $$\mathcal{C}$$ 是完备、余完备的, 即 $$\mathcal{C}$$ 有任意小极限和任意小余极限.
  2. $$\mathsf{Weq}$$ 满足 **[二推三性质]**, 即对 $$\mathcal{C}$$ 中两个可复合的态射 $$f,g$$, 若 $$f,g,g\circ f$$ 中任意两个是弱等价, 则第三个也是.
  3. $$\mathsf{Cof},\mathsf{Weq},\mathsf{Fib}$$ 均关于收缩封闭.
  4. 提升性质:
     - 余纤维化关于平凡纤维化具有左提升性质;
     - 平凡余纤维化关于纤维化具有左提升性质.
  5. 分解性质: 对 $$\mathcal{C}$$ 中任意态射 $$f$$,
     - 存在函子性分解 $$f=p\circ i$$, 其中 $$i$$ 是余纤维化, $$p$$ 是平凡纤维化;
     - 存在函子性分解 $$f=q\circ j$$, 其中 $$j$$ 是平凡余纤维化, $$q$$ 是纤维化.
- 给定模型范畴 $$(\mathcal{C},\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$.
  - 我们将 $$\mathcal{C}$$ 的始对象和终对象分别记为 $$\emptyset$$ 和 $$*$$.
  - 一个对象 $$X$$ 称为 **[余纤维对象]**, 如果 $$\emptyset\to X$$ 是余纤维化. 记 $$\mathcal{C}_c$$ 为由 $$\mathcal{C}$$ 中全体余纤维对象构成的全子范畴.
  - 一个对象 $$X$$ 称为 **[纤维对象]**, 如果 $$X\to*$$ 是纤维化. 记 $$\mathcal{C}_f$$ 为由 $$\mathcal{C}$$ 中全体余纤维对象构成的全子范畴.
  - 一个对象 $$X$$ 称为 **[余纤维-纤维对象]**, 如果 $$X$$ 既是纤维对象又是余纤维对象. 记 $$\mathcal{C}_{cf}$$ 为由 $$\mathcal{C}$$ 中纤维-全体余纤维对象构成的全子范畴.
  - 一个对象 $$X$$ 的 **[余纤维替换]**, 是一个态射 $$q_X:QX\to X$$, 其中 $$QX$$ 是一个余纤维对象, $$q_X$$ 是弱等价. 对 $$0\to X$$ 使用函子性分解, 我们能得到一个余纤维替换函子 $$Q:\mathcal{C}\to\mathcal{C}$$ 和一个自然变换 $$q:Q\to\id_\mathcal{C}$$.
  - 一个对象 $$X$$ 的 **[纤维替换]**, 是一个态射 $$r_X:X\to RX$$, 其中 $$RX$$ 是一个余纤维对象, $$r_X$$ 是弱等价. 对 $$X\to*$$ 使用函子性分解, 我们能得到一个余纤维替换函子 $$R:\mathcal{C}\to\mathcal{C}$$ 和一个自然变换 $$r:\id_\mathcal{C}\to R$$.
- 给定模型范畴 $$(\mathcal{C},\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$ 和一个对象 $$X\in\mathcal{C}$$.
  - $$X$$ 的一个 **[柱对象]** 是一个对象 $$IX\in\mathcal{C}$$ 连同典范折叠态射 $$X\amalg X\xrightarrow{\id_X+\id_X}X$$ 的一个分解 $$X\amalg X\xrightarrow{i_0+i_1}IX\overset{\sim}{\to}X$$.
  - $$X$$ 的一个 **[路对象]** 是一个对象 $$PX\in\mathcal{C}$$ 连同典范对角态射 $$X\xrightarrow{(\id_X,\id_X)}X\times X$$ 的一个分解 $$X\overset{\sim}{\to}PX\xrightarrow{(p_0,p_1)}X\times X$$.
- 给定模型范畴 $$(\mathcal{C},\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$ 和两个态射 $$f,g:X\to Y$$.
  - 我们称 $$f,g$$ 是 **[左同伦的]**, 记为 $$f\sim_lg$$, 如果存在柱对象 $$IX$$ 和态射 $$H:IX\to Y$$ 使得 $$H\circ i_0=f$$, $$H\circ i_1=g$$.
  - 我们称 $$f,g$$ 是 **[右同伦的]**, 记为 $$f\sim_rg$$, 如果存在路对象 $$PY$$ 和态射 $$K:X\to PY$$ 使得 $$p_0\circ K=f$$, $$p_1\circ K=g$$.
  - 我们称 $$f,g$$ 是 **[同伦的]**, 记为 $$f\sim g$$, 如果 $$f,g$$ 既是左同伦的, 也是右同伦的.
  - 我们称 $$f$$ 是一个 **[同伦等价]**, 如果存在态射 $$h:Y\to X$$ 使得 $$h\circ f\sim \id_X$$, $$f\circ h\sim\id_Y$$.

<table>
    <caption>左同伦、右同伦、同伦的性质</caption>
  <tr>
    <td></td>
    <td>当 $X$ 是余纤维对象时</td>
    <td>当 $Y$ 是纤维对象时</td>
    <td>同时成立时</td>
  </tr>
  <tr>
    <td>左同伦</td>
    <td>是等价关系;<br>蕴含右同伦</td>
    <td>可由任意柱对象 $IX$ 给出;<br>被右复合保持</td>
    <td rowspan="2">左同伦 $=$ 右同伦;<br>同伦是等价关系;<br>左右复合保持同伦</td>
  </tr>
  <tr>
    <td>右同伦</td>
    <td>可由任意路对象 $PY$ 给出;<br>被左复合保持</td>
    <td>是等价关系;<br>蕴含左同伦</td>
  </tr>
</table>

- 上表总结了关于 $$\Hom_{\mathcal{C}}(X,Y)$$ 中左同伦、右同伦、同伦的主要性质. 我们简要解释一下:
  - 左同伦被右复合保持, 是指若 $f\sim_lg:X\to Y$, 则对任意 $h:X'\to X$ 都有 $$f\circ h\sim_l g\circ h$$.
  - 右同伦被左复合保持, 是指若 $f\sim_rg:X\to Y$, 则对任意 $h:Y\to Y'$ 都有 $$h\circ f\sim_r h\circ g$$.
- 给定模型范畴 $$(\mathcal{C},\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$.
  - 我们称Gabriel--Zisman局部化 $$\op{Ho}\mathcal{C}=\mathcal{C}[\mathsf{Weq}^{-1}]$$ 为 $$\mathcal{C}$$ 的 **[同伦范畴]**.
  - **[Whitehead定理]** 设 $$X,Y$$ 是余纤维-纤维对象. 则 $$f:X\to Y$$ 是弱等价, 当且仅当 $$f$$ 是同伦等价.
  - **[模型范畴基本定理]** 典范函子 $$\mathcal{C}_{cf}/{\sim}\to\op{Ho}\mathcal{C}$$ 是范畴等价, 从而 $$\op{Ho}\mathcal{C}$$ 是局部小范畴. 并且:
    - 对任意 $$X,Y\in\mathcal{C}$$ 我们有自然同构 $$\mathcal{C}(QX,RY)/{\sim}\xrightarrow{\cong}\op{Ho}\mathcal{C}(X,Y)$$.
    - 对任意 $$X\in\mathcal{C}_c$$, $$Y\in\mathcal{C}$$ 我们有自然同构 $$\mathcal{C}(X,RY)/{\sim}\xrightarrow{\cong}\op{Ho}\mathcal{C}(X,Y)$$.
    - 对任意 $$X\in\mathcal{C}$$, $$Y\in\mathcal{C}_f$$ 我们有自然同构 $$\mathcal{C}(QX,Y)/{\sim}\xrightarrow{\cong}\op{Ho}\mathcal{C}(X,Y)$$.
    - 对任意 $$X\in\mathcal{C}_f$$, $$Y\in\mathcal{C}_f$$ 我们有自然同构 $$\mathcal{C}(X,Y)/{\sim}\xrightarrow{\cong}\op{Ho}\mathcal{C}(X,Y)$$.
- 设 $$\mathcal{C},\mathcal{D}$$ 是两个模型范畴, $$F\dashv G:\mathcal{C}\to\mathcal{D}$$ 是一个伴随对.
  - $$F$$ 称为 **[左Quillen函子]**, 如果 $$F$$ 保持余纤维化和平凡余纤维化.
  - $$F$$ 的 **[左导出函子]** $$\mathbf{L}F:\op{Ho}\mathcal{C}\to\op{Ho}\mathcal{D}$$ 定义为复合函子 $$\op{Ho}\mathcal{C}\xrightarrow{\op{Ho}Q}\op{Ho}\mathcal{C}\xrightarrow{\op{Ho}F}\op{Ho}\mathcal{D}$$. 
  - $$G$$ 称为 **[右Quillen函子]**, 如果 $$G$$ 保持纤维化和平凡纤维化.
  - $$G$$ 的 **[右导出函子]** $$\mathbf{R}G:\op{Ho}\mathcal{D}\to\op{Ho}\mathcal{C}$$ 定义为复合函子 $$\op{Ho}\mathcal{D}\xrightarrow{\op{Ho}R}\op{Ho}\mathcal{D}\xrightarrow{\op{Ho}G}\op{Ho}\mathcal{C}$$.
  - 事实:
    - $$F$$ 是左Quillen函子, 当且仅当 $$G$$ 是右Quillen函子.
    - 我们有导出伴随对 $$\mathbf{L}F\dashv\mathbf{R}G:\op{Ho}\mathcal{C}\to\op{Ho}\mathcal{D}$$.
  - Quillen伴随对 $$F\dashv G$$ 称为 **[Quillen等价]**, 如果上述导出伴随对是一对等价函子.
- 一个模型范畴 $$(\mathcal{C},\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$ 称为 **[余纤维生成的]**, 如果存在 $$\mathcal{C}$$ 中的两个态射集 $$\mathcal{I},\mathcal{J}$$, 使得下列条件成立:
  - $$\mathcal{I},\mathcal{J}$$ 中成员的定义域都具有适当的“小”性 (见 [[Ho]](#hovey) §2.1原文).
  - $$\mathsf{Cof}=\mathcal{I}\text{-}\mathrm{cof}$$ (因此 $$\mathcal{I}$$ 称为 **[余纤维化生成类]**);
  - $$\mathsf{Cof}\cap\mathsf{Weq}=\mathcal{J}\text{-}\mathrm{cof}$$ (因此 $$\mathcal{J}$$ 称为 **[平凡余纤维化生成类]**).
  
**[定理 ([[Ho]](#hovey) Theorem 2.1.19)]** 给定一个范畴 $$\mathcal{C}$$, 它的一个[宽子范畴](https://ncatlab.org/nlab/show/wide+subcategory) $$\mathsf{Weq}$$ 和两个态射集 $$\mathcal{I},\mathcal{J}$$. 则 $$\mathcal{C}$$ 上容许一个由 $$\mathcal{I},\mathcal{J}$$ 余纤维生成的模型结构, 当且仅当下列条件成立:
- $$\mathcal{C}$$ 是完备、余完备的;
- $$\mathsf{Weq}$$ 具有二推三性质, 且关于收缩封闭;
- $$\mathcal{I},\mathcal{J}$$ 中成员的定义域都具有适当的“小”性;
- $$\mathcal{J}\text{-}\mathrm{cof}\subseteq\mathcal{I}\text{-}\mathrm{cof}\cap\mathsf{Weq}$$;
- $$\mathcal{I}\text{-}\mathrm{inj}\subseteq\mathcal{J}\text{-}\mathrm{inj}\cap\mathsf{Weq}$$;
- 上述两个包含关系, 至少有一个取等.

**[实践指示]** 在本文中, 上述定理的使用方法通常如下.
- 一般来说, 我们的范畴 $$\mathcal{C}$$ 都是完备、余完备的.
- 先指定弱等价类 $$\mathsf{Weq}$$. 通常, 其二推三性质以及关于收缩的封闭性, 都是非常显然的.
- 然后构造态射集 $$\mathcal{I}$$ 和 $$\mathcal{J}$$. 一般来说 $$\mathcal{I},\mathcal{J}$$ 中成员定义域的“小”性都是显然的. 所以上述定理中的前3条基本上都能从具体构造中直接看出来, 但定理后3条是不平凡的.
- 大多数情况下, 我们先证明 $$\mathcal{J}\text{-}\mathrm{inj}=\mathsf{Fib}$$ 和 $$\mathcal{I}\text{-}\mathrm{inj}=\mathcal{J}\text{-}\mathrm{inj}\cap\mathsf{Weq}$$.
- 然后证明 $$\mathcal{J}\text{-}\mathrm{cof}\subseteq\mathcal{I}\text{-}\mathrm{cof}\cap\mathsf{Weq}$$. 实际上, 由上一步可知 $$\mathcal{I}\text{-}\mathrm{inj}\subseteq\mathcal{J}\text{-}\mathrm{inj}$$, 这立刻推出 $$\mathcal{J}\text{-}\mathrm{cof}\subseteq\mathcal{I}\text{-}\mathrm{cof}$$. 所以我们只需证明 $$\mathcal{J}\text{-}\mathrm{cell}\subseteq\mathsf{Weq}$$, 但这一步往往是最难的.

## 投射模型结构

- 我们给出 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 上的两个态射集 $$\mathcal{I},\mathcal{J}$$.
  - 对任意 $$A\in\mathcal{A}$$, 定义 $$S^n(A)=\widehat A[n]$$;
  - 对任意 $$A\in\mathcal{A}$$, 定义 $$D^n(A)=\Cone(\id:S^{n-1}(A)\to S^{n-1}(A))$$;
  - 我们令 $$\mathcal{I}$$ 是由全体 $$S^n(A)\to D^{n+1}(A)$$ ($$A\in\mathcal{A}$$, $$n\in\mathbb{Z}$$) 构成的态射集;
  - 我们令 $$\mathcal{J}$$ 是由全体 $$0\to D^n(A)$$ ($$A\in\mathcal{A}$$, $$n\in\mathbb{Z}$$) 构成的态射集.

**[定理]** 在右dg $$\mathcal{A}$$-模范畴 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 上, 存在一个Quillen模型结构 $$(\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$, 其中:

- $$\mathsf{Weq}$$ 是全体拟同构;
- $$\mathsf{Fib}$$ 是全体满同态;
- $$\mathsf{Cof}={}^\perp(\mathsf{Fib}\cap\mathsf{Weq})$$.

并且这个Quillen模型结构是由 $$\mathcal{I},\mathcal{J}$$ 余纤维生成的. 我们称之为 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 上的 **[投射模型结构]**.

**[证明]** 容易看出范畴 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 是完备、余完备的, $$\mathsf{Weq}$$ 具有二推三性质且关于收缩封闭, 并且 $$\mathcal{I},\mathcal{J}$$ 中成员的定义域是小对象. 接下来的证明分为5步.

**<u>第一步:</u>** 证明 $$\mathcal{J}\text{-}\mathrm{inj}=\mathsf{Fib}$$. 任取dg模同态 $$f:M\to N$$. 考虑图表

$$
\begin{CD}
	0 @>>> M\\
	@VVV @VVfV\\
	D^{-n}(A) @>g>> N
\end{CD}
$$

则给定同态 $$g:D^{-n}(A)\to N$$, 等价于选定一个元素 $$y\in N(A)^n$$. 所以 $$g$$ 能关于 $$f$$ 提升, 当且仅当存在 $$x\in M(A)^n$$ 使得 $$f(x)=y$$, 即 $$f$$ 是满射.

**<u>第二步:</u>** 证明 $$\mathcal{I}\text{-}\mathrm{inj}=\mathsf{Fib}\cap\mathsf{Weq}$$. 任取dg模同态 $$f:M\to N$$. 考虑图表

$$
\begin{CD}
	S^{-n-1}(A) @>g>> M\\
	@VVV @VVfV\\
	D^{-n}(A) @>h>> N
\end{CD}
$$

这个图表的意思是选定了 $$x\in\mathrm{Z}^{n+1}M(A)$$ 和 $$y\in N(A)^n$$ 使得 $$f(x)=d(y)$$. 则该图存在提升, 当且仅当存在 $$x'\in M(A)^n$$ 使得 $$d(x')=x$$ 且 $$f(x')=y$$. 利用这个刻画, 原问题转化为如下的同调代数问题: 给定复形 $$X,Y$$ 和链映射 $$f:X\to Y$$, 求证: $$f$$ 是满的拟同构, 当且仅当对任意 $$x\in\mathrm{Z}^{n+1}X$$ 和 $$y\in Y^n$$ 使得 $$f(x)=d(y)$$, 存在 $$x'\in X^n$$ 使得 $$d(x')=x$$ 且 $$f(x')=y$$. (留作习题, 点击查看[提示](https://arxiv.org/pdf/2209.09679#page=17).)

**<u>第三步:</u>** 证明 $$\mathcal{J}\text{-}\mathrm{cof}\subseteq\mathcal{I}\text{-}\mathrm{cof}$$. 实际上, 由前两步可知 $$\mathcal{I}\text{-}\mathrm{inj}\subseteq\mathsf{Fib}=\mathcal{J}\text{-}\mathrm{inj}$$. 取左垂类, 立刻得出本步结论.

**<u>第四步:</u>** 证明 $$\mathcal{J}\text{-}\mathrm{cell}\subseteq\mathsf{Weq}$$. 注意到 $$\mathcal{J}\text{-}\mathrm{cell}$$ 是 $$\mathcal{J}$$ 关于推出和超限复合的闭包, 而拟同构关于超限复合封闭, 所以我们只需证明 $$\mathcal{J}$$ 中成员的推出仍是拟同构. 实际上, 一个推出图

$$
\begin{CD}
	0 @>>> M\\
	@VVV @VVV\\
	D^{-n}(A) @>>> N
\end{CD}
$$

实际上该图给出了嵌入映射 $$M\to N\cong M\oplus D^{-n}(A)$$. 因为 $$D^{-n}(A)$$ 显然是零调的, 所以 $$M\to N$$ 也是拟同构. **[证毕]**

- 关于投射模型结构, 我们有如下进一步的事实:
  - 余纤维化的刻画: dg模同态 $$f:M\to N$$ 是余纤维化, 当且仅当 $$f$$ 是分次可裂单的, 且余核是同伦投射模.
  - 模 $$P\in\mathsf{Mod}\text{-}\mathcal{A}$$ 是余纤维对象, 当且仅当 $$P$$ 是一个同伦投射模. 所以有人将同伦投射模称为cofibrant dg module.

## 内射模型结构

我们只叙述定理, 不再证明.

**[定理 ([[Ho]](#hovey) Theorem 2.3.13)]** 在右dg $$\mathcal{A}$$-模范畴 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 上, 存在一个Quillen模型结构 $$(\mathsf{Cof},\mathsf{Weq},\mathsf{Fib})$$, 其中:

- $$\mathsf{Weq}$$ 是全体拟同构;
- $$\mathsf{Cof}$$ 是全体单同态.
- $$\mathsf{Fib}=(\mathsf{Cof}\cap\mathsf{Weq})^\perp$$;

这个模型结构称为 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 上的 **[内射模型结构]**.

------