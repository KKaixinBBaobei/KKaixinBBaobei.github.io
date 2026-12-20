---
layout: post
title: 预备
permalink: /Notes/dg-categories/preliminaries/
math: true
---

# 分次范畴

- 一个 **[分次范畴]** 是一个 $$\Bbbk$$-线性范畴 $$\mathcal{A}$$, 使得
  - 每个态射空间 $$\mathcal{A}(A,B)$$ 都是 $$\mathbb{Z}$$-分次 $$\Bbbk$$-模,
  - 复合 $$\circ:\mathcal{A}(B,C)\otimes\mathcal{A}(A,B)\to\mathcal{A}(A,C), g\otimes f\mapsto g\circ f$$ 是 $$\mathbb{Z}$$-分次 $$\Bbbk$$-线性的.
- 一个 **[分次函子]** $$F:\mathcal{A}\to\mathcal{B}$$ 是一个 $$\Bbbk$$-线性函子, 使得 $$F(A,B):\mathcal{A}(A,B)\to\mathcal{B}(FA,FB)$$ 都是 $$0$$-次线性映射, $$\forall A,B\in\mathcal{A}$$.
- 一个 **[$$p$$-次自然变换]** $$\gamma:F\to G$$ 是 $$\mathcal{B}$$ 中的一族 $$p$$-次态射 $$\gamma_A:FA\to GA$$, 使得对 $$\mathcal{A}$$ 中的任意态射 $$f:A\to B$$, 均有 $$G(f)\circ\gamma_A=(-1)^{\vert\gamma\vert\vert f\vert}\gamma_B\circ F(f)$$.
- 例: **[分次 $$\Bbbk$$-模的分次范畴]** $$\mathcal{G}_{\mathrm{gr}}(\Bbbk)$$ 是一个分次范畴, 其中
  - 对象: $$\mathbb{Z}$$-分次 $$\Bbbk$$-模;
  - 态射: 所有的分次 $$\Bbbk$$-模同态.
  - 复合: 通常意义下的的复合.
  
  令 $$\mathcal{G}(\Bbbk)$$ 为 $$\mathcal{G}_{\mathrm{gr}}(\Bbbk)$$ 的全体 $$0$$-次态射构成的范畴, 我们称之为 **[分次 $$\Bbbk$$-模范畴]**, 它是一个Abel范畴.
- 分次范畴 $$\mathcal{A}$$ 的 **[反范畴]** $$\mathcal{A}^{\mathrm{op}}$$ 是如下的分次范畴:
  - 对象: 和 $$\mathcal{A}$$ 一样;
  - 态射: $$\mathcal{A}^{\mathrm{op}}(A,B)=\mathcal{A}(B,A)$$;
  - 复合: $$\circ^{\mathrm{op}}:\mathcal{A}^{\mathrm{op}}(B,C)\otimes\mathcal{A}^{\mathrm{op}}(A,B)\to\mathcal{A}^{\mathrm{op}}(A,C)$$ 定义为 $$g\circ^{\mathrm{op}}f=(-1)^{\vert f\vert\vert g\vert}f\circ g$$.

  显然 $$(\mathcal{A}^{\mathrm{op}})^{\mathrm{op}}=\mathcal{A}$$.
- 两个分次范畴 $$\mathcal{A,B}$$ 的 **[张量积]** $$\mathcal{A\otimes B}$$ 是如下的分次范畴:
  - 对象: 二元组 $$(A,B)$$, 其中 $$A\in\mathcal{A}$$, $$B\in\mathcal{B}$$.
  - 态射: 由形如 $$f\otimes g:(A,B)\to(A',B')$$ 的元素线性组合构成, 其中 $$f:A\to A'$$, $$g:B\to B'$$. 约定 $$\vert f\otimes g\vert =\vert f\vert +\vert g\vert $$. 容易验证态射空间同构于分次空间的张量积 $$(\mathcal{A\otimes B})((A,B),(A',B'))\cong\mathcal{A}(A,A')\otimes\mathcal{B}(B,B')$$.
  - 复合: $$(f'\otimes g')\circ(f\otimes g)=(-1)^{\vert g'\vert\vert f\vert}(f'\circ f)\otimes(g'\circ g)$$.
- 例: 给定两个分次范畴 $$\mathcal{A},\mathcal{B}$$. 我们有 **[函子分次范畴]** $$\op{Fun}_{\mathrm{gr}}(\mathcal{A},\mathcal{B})$$, 其中
  - 对象: 分次函子 $$F:\mathcal{A}\to\mathcal{B}$$;
  - 态射: 全体分次自然变换;
  - 复合: 自然变换的通常复合.
- 记 $$\mathsf{grCat}_\Bbbk$$ 为全体小分次 $$\Bbbk$$-范畴和分次函子构成的范畴. 它是一个对称闭幺半范畴:
  - 张量积函子, 由分次范畴的张量积构造给出, 且不难验证有自然的范畴同构 $$\mathcal{A\otimes B}\cong\mathcal{B\otimes A}$$;
  - 单位对象为 $$\Bbbk$$, 它被视为只有一个对象, 且唯一的态射集是 $$\Bbbk$$ (聚集在 $$0$$-次) 的分次范畴.
  - 对于分次范畴 $$\mathcal{A}$$, 张量积函子 $$\mathcal{A}\otimes-$$ 和 $$-\otimes\mathcal{A}$$ 的右伴随是内部Hom函子 $$\op{Fun}_{\mathrm{gr}}(\mathcal{A},-)$$.

## 左分次模

- 分次范畴 $$\mathcal{A}$$ 上的一个 **[左分次模]** 是一个分次函子 $$M:\mathcal{A}\to\mathcal{G}_{\mathrm{gr}}(\Bbbk)$$, 或等价地:
  - 我们把范畴 $$\mathcal{A}$$ 等同于直和 $$\tilde{\mathcal{A}}=\bigoplus_{A,B\in\mathcal{A}}\mathcal{A}(A,B)$$, 这是一个[有足够多正交幂等元](https://en.wikipedia.org/wiki/Rng_(algebra)#Properties_weaker_than_having_an_identity)的分次代数;
  - 我们把函子 $$M$$ 等同于直和 $$\tilde M=\bigoplus_{A\in\mathcal{A}}M(A)$$, 这是一个分次 $$\Bbbk$$-模;
  - 对任意态射 $$a:A\to B$$ 和任意 $$m\in M(A)\subseteq\tilde M$$, 记 $$a\cdot m=M(a)(m)$$; 当 $$m\in M(A')$$ ($$A'\ne A$$) 时, 规定 $$a\cdot m=0$$. 通过线性延拓, 这给出了 $$\tilde{\mathcal{A}}$$ 在 $$\tilde M$$ 上的一个模作用, 且 $$\tilde M$$ 是 **[幺 $$\tilde{\mathcal{A}}$$-模]** (即 $$\tilde{\mathcal{A}}\tilde M=\tilde M$$).
  - 容易证明: 在同构意义下, 左分次 $$\mathcal{A}$$-模一一对应于左分次幺 $$\tilde{\mathcal{A}}$$-模. **[证明]:** 给定左分次 $$\mathcal{A}$$-模 $$M$$, 我们可以构造如上的 $$\tilde M$$. 反过来, 给定左分次幺 $$\tilde{\mathcal{A}}$$-模 $$\tilde M$$. 对任意 $$A\in\mathcal{A}$$, 记 $$e_A=\mathbf{1}_A\in\tilde{\mathcal{A}}$$ 为相应的幂等元, 则 $$\{e_A\}_{A\in\mathcal{A}}$$ 是两两正交幂等元的集合. 构造函子 $$M:\mathcal{A}\to\mathcal{G}_{\mathrm{gr}}(\Bbbk)$$, 使得 $$M(A)=e_A\tilde M$$, 对于态射 $$a:A\to B$$ 有 $$M(a):M(A)\to M(B)$$, $$m\mapsto am$$ (这是良定义的, 因为 $$a=e_Bae_A$$). 因为 $$\tilde M$$ 是幺模, 所以 $$\tilde M=\bigoplus_{A\in\mathcal{A}}M(A)$$, 可见上述两个构造是互逆的. (这实际上也是一个范畴等价.)
- 左分次 $$\mathcal{A}$$-模 $$M$$ 的 **[平移]**, 记为 $$M[1]$$, 定义如下:
  - $$(M[1])(A)=M(A)[1]$$ 对任意 $$A\in\mathcal{A}$$ 成立;
  - 对于 $$m\in M(A)$$, 我们将 $$M(A)[1]$$ 中与之对应的元素记为 $$m[1]$$;
  - $$a\cdot (m[1])=(-1)^{\vert a\vert}(a\cdot m)[1]$$ 对任意 $$a\in\mathcal{A}(A,B),m\in M(A)$$ 成立.

  类似地定义 $$M[-1]$$, 容易验证 $$M[1][-1]=M[-1][1]=M$$. 递归定义 $$M[p]$$, $$\forall p\in\mathbb{Z}$$.
- 左分次 $$\mathcal{A}$$-模的 **[$$p$$-次同态]** $$f:M\to N$$ 是一个 $$p$$-次自然变换, 或等价定义为分次模同态 $$M\to N[p]$$. 具体来讲:
  - 对任意态射 $$a:A\to B$$ 和任意 $$m\in M(A)$$, 有 $$f(a\cdot m)=(-1)^{\vert a\vert\vert f\vert}a\cdot f(m)$$;
  - 对任意 $$m\in M(A)$$, 有 $$\vert f(m)\vert =\vert m\vert +\vert f\vert $$.
- 定义 **[左分次 $$\mathcal{A}$$-模的分次范畴]** $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{gr}}=\op{Fun}_{\mathrm{gr}}(\mathcal{A},\mathcal{G}_{\mathrm{gr}}(\Bbbk))$$. 更具体地:
  - 对象: 全体左分次 $$\mathcal{A}$$-模;
  - 态射: 全体分次模同态, 态射集记为 $$\scHom_{\mathcal{A}}(M,N)$$ 的形式[^internalHom]. 我们有 $$\scHom_{\mathcal{A}}(M,N)=\bigoplus_{p\in\mathbb{Z}}\scHom_{\mathcal{A}}(M,N)^p$$. 此外 $$\scHom_{\mathcal{A}}(M,M)$$ 常记为 $$\scEnd_{\mathcal{A}}(M)$$;
  - 复合: 通常意义下的复合.
- 定义 **[左分次 $$\mathcal{A}$$-模的Abel范畴]** $$\mathcal{A}\text{-}\mathsf{Mod}$$ 为由 $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{gr}}$$ 的全体 $$0$$-次态射构成的子范畴:
  - 对象: 全体左分次 $$\mathcal{A}$$-模;
  - 态射: 全体 $$0$$-次模同态, 态射集记为 $$\Hom_{\mathcal{A}}(M,N)=\scHom_{\mathcal{A}}(M,N)^0$$;
  - 复合: 通常意义下的复合.

[^internalHom]: 这里用花体的 $$\scHom$$ 和 $$\scEnd$$ 是因为它将两个分次 $$\mathcal{A}$$-模映为一个分次 $$\Bbbk$$-模, 所以某种意义上它是一个内部Hom函子. 后面讨论dg模的Hom时, 也将用类似的记号.

## 右分次模

- 分次范畴 $$\mathcal{A}$$ 上的一个 **[右分次模]** 是一个分次函子 $$M:\mathcal{A}^{\mathrm{op}}\to\mathcal{G}_{\mathrm{gr}}(\Bbbk)$$.
  - 模作用记为 $$m\cdot a=(-1)^{\vert m\vert\vert a\vert}M(a)(m)$$, 其中 $$m\in M(A)$$, $$a\in\mathcal{A}(B,A)=\mathcal{A}^{\mathrm{op}}(A,B)$$.
- 右分次 $$\mathcal{A}$$-模 $$M$$ 的 **[平移]** $$M[1]$$ 定义为:
  - $$(M[1])(A)=M(A)[1]$$ 对任意 $$A\in\mathcal{A}$$ 成立;
  - 对于 $$m\in M(A)$$, 我们将 $$M(A)[1]$$ 中与之对应的元素记为 $$m[1]$$;
  - $$(m[1])\cdot a=(m\cdot a)[1]$$ 对任意 $$m\in M(A)$$, $$a\in\mathcal{A}(B,A)$$ 成立.
- 分次 $$\mathcal{A}$$-模的 **[$$p$$-次同态]** $$f:M\to N$$ 是一个 $$p$$-次自然变换, 或等价定义为一个分次模同态 $$M\to N[p]$$. 具体来讲:
  - 对任意态射 $$a:A\to B$$ 和任意 $$m\in M(B)$$, 有 $$f(m\cdot a)=f(m)\cdot a$$;
  - 对任意 $$m\in M(A)$$, 有 $$\vert f(m)\vert=\vert m\vert+\vert f\vert$$.
- 可以类似地定义 **[右分次 $$\mathcal{A}$$-模的分次范畴]** $$\mathsf{Mod}_{\mathrm{gr}}\text{-}\mathcal{A}$$ 和 **[右分次 $$\mathcal{A}$$-模的Abel范畴]** $$\mathsf{Mod}\text{-}\mathcal{A}$$.
- 右分次 $$\mathcal{A}$$-模与左分次 $$\mathcal{A}^{\mathrm{op}}$$-模的关系:
  - 给定右分次 $$\mathcal{A}$$-模 $$M$$, 则 $$M$$ 上有如下的左分次 $$\mathcal{A}^{\mathrm{op}}$$-模结构: $$a\cdot_{\mathrm{op}}m=(-1)^{\vert a\vert\vert m\vert}m\cdot a$$, 其中 $$a\in\mathcal{A}(B,A)$$, $$m\in M(A)$$. 我们将这个左分次 $$\mathcal{A}^{\mathrm{op}}$$-模记为 $$M^{\mathrm{op}}$$;
  - 此时 $$M^{\mathrm{op}}[p]=(M[p])^{\mathrm{op}}$$ (作为左分次 $$\mathcal{A}^{\mathrm{op}}$$-模相等);
- 对于分次范畴 $$\mathcal{A}$$ 和对象 $$A\in\mathcal{A}$$, 定义一个右分次模 $$\widehat{A}=\mathcal{A}(-,A)$$.
  - 更具体地: 对任意态射 $$f:B\to C$$ (视为 $$\mathcal{A}$$ 的元素) 和任意态射 $$g:C\to A$$ (视为 $$\widehat A$$ 的元素), 定义 $$g\cdot f=(-1)^{\vert f\vert\vert g\vert}\widehat{A}(f)(g)=(-1)^{\vert f\vert\vert g\vert}f\circ_{\mathrm{op}}g=g\circ f$$.
  - $$\widehat A$$ 具有如下性质: 对任意右分次 $$\mathcal{A}$$-模 $$M$$, 有自然的分次同构 $$\scHom_{\mathcal{A}}(\widehat A,M)\cong M(A)$$, $$f\mapsto f(A)(\mathbf1_A)$$. 由此可知 $$\Hom_{\mathcal{A}}(\widehat A,M)\cong M(A)^0$$.

## 双边分次模

- 一个分次 $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$M$$ 是一个左分次 $$\mathcal{A}\otimes\mathcal{B}^{\mathrm{op}}$$-模.
  - 更具体地讲, $$M$$ 同时是左分次 $$\mathcal{A}$$-模和右分次 $$\mathcal{B}$$-模, 且两个模结构在如下意义下相容: 对于 $$m\in M(A\otimes B)$$, $$a:A\to A'$$ 和 $$b:B'\to B$$, 我们有 $$(a\cdot m)\cdot b=a\cdot(m\cdot b)$$.
  - 一个分次 $$\mathcal{A}$$-$$\mathcal{B}$$-双模也可以定义成一个右分次 $$\mathcal{A}^{\mathrm{op}}\otimes\mathcal{B}$$-模.
  - 用 $${}_{\mathcal{A}}M_{\mathcal{B}}$$ 表示 $$M$$ 是一个分次 $$\mathcal{A}$$-$$\mathcal{B}$$-双模.
  - 用 $$\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{B}$$ 表示分次 $$\mathcal{A}$$-$$\mathcal{B}$$-双模和0次双模同态的Abel范畴.
  - 用 $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{gr}}\text{-}\mathcal{B}$$ 表示分次 $$\mathcal{A}$$-$$\mathcal{B}$$-双模和所有次数的双模同态构成的分次范畴.
  - 将基环 $$\Bbbk$$ 视为只有一个对象的分次范畴. 则
    - 一个分次左 $$\mathcal{A}$$-模可以视为一个分次 $$\mathcal{A}$$-$$\Bbbk$$-双模;
    - 一个分次右 $$\mathcal{A}$$-模可以视为一个分次 $$\Bbbk$$-$$\mathcal{A}$$-双模.
- 给定分次双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$ 和 $${}_{\mathcal{B}}N_{\mathcal{C}}$$. 我们定义一个分次 $$\mathcal{A}$$-$$\mathcal{C}$$-双模 $$M\otimes_\mathcal{B}N$$, 称为 $$M,N$$ 的 **[张量积]**:
  - 对于 $$A\in\mathcal{A}$$ 和 $$C\in\mathcal{C}$$, 令 $$(M\otimes_\mathcal{B}N)(A,C)$$ $$=$$ $$\mathop{\mathrm{Coker}}\left(\bigoplus\limits_{B,B'\in\mathcal{B}}M(A,B')\otimes\mathcal{B}(B,B')\otimes N(B,C)\to\bigoplus\limits_{B\in\mathcal{B}}M(A,B)\otimes N(B,C)\right)$$, 括号内部的映射定义为 $$\underbrace{m\otimes b\otimes n}_{\in M(A,B')\otimes\mathcal{B}(B,B')\otimes N(B,C)}\mapsto\underbrace{(m\cdot b)\otimes n}_{\in M(A,B)\otimes N(B,C)}-\underbrace{m\otimes(b\cdot n)}_{\in M(A,B')\otimes N(B',C)}$$.
  - 对于 $$\mathcal{A}$$ 中态射 $$a$$ 和 $$\mathcal{C}$$ 中态射 $$c$$, 态射 $$(M\otimes_\mathcal{B}N)(a\otimes c)$$ 的定义由上述 Coker 的泛性质给出. 容易验证这些数据给出了一个分次 $$\mathcal{A}$$-$$\mathcal{C}$$-双模.
- 给定分次双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$ 和 $${}_{\mathcal{A}}N_{\mathcal{C}}$$. 我们定义一个分次 $$\mathcal{B}$$-$$\mathcal{C}$$-双模 $$\scHom_{\mathcal{A}}(M,N)$$:
  - 对于 $$B\in\mathcal{B}$$ 和 $$C\in\mathcal{C}$$, 我们可以将 $$M(-,B)$$ 和 $$N(-,C)$$ 视为分次左 $$\mathcal{A}$$-模. 于是, 我们令 $$(\scHom_{\mathcal{A}}(M,N))(B,C)$$ $$=$$ $$\scHom_{\mathcal{A}}(M(-,B),N(-,C))$$.
  - 对于 $$\mathcal{B}$$ 中态射 $$b$$ 和 $$\mathcal{C}$$ 中态射 $$c$$, 态射 $$(\scHom_{\mathcal{A}}(M,N))(b\otimes c)$$ 由 $$M(-,b),N(-,c)$$ 给出. 容易验证这些数据给出了一个分次 $$\mathcal{B}$$-$$\mathcal{C}$$-双模.
- 类似地, 给定分次双模 $${}_{\mathcal{A}}M_{\mathcal{C}}$$ 和 $${}_{\mathcal{B}}N_{\mathcal{C}}$$, 我们可以定义一个分次 $$\mathcal{B}$$-$$\mathcal{A}$$-双模 $$\scHom_{\mathcal{C}}(M,N)$$.
- 伴随同构: 给定分次双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$, 我们有两个伴随对:
  - $$(M\otimes_\mathcal{B}-,\scHom_{\mathcal{A}}(M,-)):\mathcal{B}\text{-}\mathsf{Mod}_{\mathrm{gr}}\text{-}\mathcal{C}\to\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{gr}}\text{-}\mathcal{C}$$;
  - $$(-\otimes_\mathcal{A}M,\scHom_{\mathcal{B}}(M,-)):\mathcal{C}\text{-}\mathsf{Mod}_{\mathrm{gr}}\text{-}\mathcal{A}\to\mathcal{C}\text{-}\mathsf{Mod}_{\mathrm{gr}}\text{-}\mathcal{B}$$.

  取态射空间的 $$0$$-次分支, 我们得到两个伴随对:
  - $$(M\otimes_\mathcal{B}-,\scHom_{\mathcal{A}}(M,-)):\mathcal{B}\text{-}\mathsf{Mod}\text{-}\mathcal{C}\to\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{C}$$;
  - $$(-\otimes_\mathcal{A}M,\scHom_{\mathcal{B}}(M,-)):\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{A}\to\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{B}$$.

# dg范畴

- 一个 **[dg范畴]** 是一个 $$\Bbbk$$-线性范畴 $$\mathcal{A}$$, 使得
  - $$\mathcal{A}$$ 是分次范畴, 即 $$\mathcal{A}$$ 的每个态射空间都是 $$\mathbb{Z}$$-分次 $$\Bbbk$$-模, 且复合是分次双线性的;
  - 每个态射空间 $$\mathcal{A}(A,B)$$ 上都带有一个 **[微分]** $$d$$, 使得 $$\vert d\vert =1$$ 且 $$d^2=0$$, 即 $$\mathcal{A}(A,B)$$ 是复形;
  - $$d$$ 关于复合 $$\circ$$ 满足 **[Leibniz法则]**: $$d(g\circ f)=d(g)\circ f+(-1)^{\vert g\vert}g\circ d(f)$$, 其中 $$f:A\to B, g:B\to C$$.
- 从一个dg范畴 $$\mathcal{A}$$ 出发, 我们定义如下四个新的范畴:
  - 分次 $$\Bbbk$$-范畴 $$\mathrm{Z}^\bullet\mathcal{A}$$: 对象类和 $$\mathcal{A}$$ 一样, 态射是 $$(\mathrm{Z}^\bullet\mathcal{A})(A,B)=\mathrm{Z}^\bullet\mathcal{A}(A,B)$$.
  - $$\Bbbk$$-范畴 $$\mathrm{Z}^0\mathcal{A}$$, 称为 $$\mathcal{A}$$ 的 **[复形范畴]**: 对象类和 $$\mathcal{A}$$ 一样, 态射是 $$(\mathrm{Z}^0\mathcal{A})(A,B)=\mathrm{Z}^0\mathcal{A}(A,B)$$.
  - 分次 $$\Bbbk$$-范畴 $$\mathrm{H}^\bullet\mathcal{A}$$: 对象类和 $$\mathcal{A}$$ 一样, 态射是 $$(\mathrm{H}^\bullet\mathcal{A})(A,B)=\mathrm{H}^\bullet\mathcal{A}(A,B)$$.
  - $$\Bbbk$$-范畴 $$\mathrm{H}^0\mathcal{A}$$, 称为 $$\mathcal{A}$$ 的 **[同伦范畴]**: 对象类和 $$\mathcal{A}$$ 一样, 态射是 $$(\mathrm{H}^0\mathcal{A})(A,B)=\mathrm{H}^0\mathcal{A}(A,B)$$.
- 一个 **[dg函子]** $$F:\mathcal{A}\to\mathcal{B}$$ 是一个 $$\Bbbk$$-线性函子, 使得 $$F(A,B):\mathcal{A}(A,B)\to\mathcal{B}(FA,FB)$$ 都是链映射 $$\forall A,B\in\mathcal{A}$$. 任意dg函子 $$F:\mathcal{A}\to\mathcal{B}$$ 均诱导了下列函子: $$\mathrm{Z}^\bullet F,\mathrm{Z}^0F,\mathrm{H}^\bullet F,\mathrm{H}^0F$$.
  - $$F$$ 是 **[dg本质满的]**, 如果 $$\mathrm{Z}^0F:\mathrm{Z}^0\mathcal{A}\to \mathrm{Z}^0\mathcal{B}$$ 是本质满的.
  - $$F$$ 是 **[dg等价]**, 如果 $$F$$ 是全忠实且dg本质满的.
  - $$F$$ 是 **[拟全忠实的]**, 如果 $$\mathrm{H}^\bullet F:\mathrm{H}^\bullet\mathcal{A}\to \mathrm{H}^\bullet\mathcal{B}$$ 是全忠实的.
  - $$F$$ 是 **[拟等价]**, 如果 $$F$$ 是拟全忠实的, 且 $$\mathrm{H}^0F:\mathrm{H}^0\mathcal{A}\to \mathrm{H}^0\mathcal{B}$$ 是本质满的.
- 一个 **[dg自然变换]** $$\gamma:F\to G:\mathcal{A}\to\mathcal{B}$$ 是一族 $$0$$-次闭态射 $$\gamma_A\in\mathrm{Z}^0\mathcal{B}(FA,GA)$$, 满足对 $$\mathcal{A}$$ 中的任意态射 $$f:A\to B$$ 均有 $$G(f)\circ\gamma_A=\gamma_B\circ F(f)$$.
- 例: **[dg $$\Bbbk$$-模的dg范畴]** $$\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$ 是一个dg范畴, 其中
  - 对象: $$\Bbbk$$-模复形, 亦可称为dg $$\Bbbk$$-模;
  - 态射: 分次 $$\Bbbk$$-模同态;
  - 微分: 对于分次同态 $$f:A\to B$$, 规定 $$d(f)=d_B\circ f-(-1)^{\vert f\vert}f\circ d_A$$.
  - 复合: 通常意义下的的复合.
  
  令 $$\mathcal{C}(\Bbbk)=\mathrm{Z}^0\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$, 我们称之为 **[dg $$\Bbbk$$-模范畴]**, 它是一个Abel范畴.
- dg范畴 $$\mathcal{A}$$ 的 **[反范畴]** $$\mathcal{A}^{\mathrm{op}}$$ 是如下的dg范畴:
  - 对象、态射、复合: 与分次范畴情形的定义一样.
  - 微分: $$\mathcal{A}^{\mathrm{op}}(A,B)$$ 上的微分就是 $$\mathcal{A}(B,A)$$ 上的微分;

  显然 $$(\mathcal{A}^{\mathrm{op}})^{\mathrm{op}}=\mathcal{A}$$.
- 两个DG范畴 $$\mathcal{A,B}$$ 的 **[张量积]** $$\mathcal{A\otimes B}$$ 是如下的DG范畴:
  - 对象、态射、复合: 与分次范畴情形的定义一样.
  - 微分: $$d(f\otimes g)=d(f)\otimes g+(-1)^{\vert f\vert}f\otimes d(g)$$.
- 例: 给定两个dg范畴 $$\mathcal{A},\mathcal{B}$$. 我们有 **[dg函子的dg范畴]** $$\op{Fun}_{\mathrm{dg}}(\mathcal{A},\mathcal{B})$$, 其中
  - 对象: dg函子 $$F:\mathcal{A}\to\mathcal{B}$$;
  - 态射: 全体分次自然变换;
  - 微分: 对于 $$\gamma:F\to G$$, 规定 $$d(\gamma)_A=d_{\mathcal{B}}(\gamma_A)$$ (可见 $$\mathrm{Z}^0\op{Fun}_{\mathrm{dg}}(\mathcal{A},\mathcal{B})$$ 中的态射, 就是dg自然变换);
  - 复合: 自然变换的通常复合.
- 记 $$\mathsf{dgCat}_\Bbbk$$ 为全体小dg $$\Bbbk$$-范畴和dg函子构成的范畴. 它是一个对称闭幺半范畴:
  - 张量积函子, 由dg范畴的张量积构造给出, 且不难验证有自然的范畴同构 $$\mathcal{A\otimes B}\cong\mathcal{B\otimes A}$$;
  - 单位对象为 $$\Bbbk$$, 它被视为只有一个对象, 且唯一的态射集是 $$\Bbbk$$ (聚集在 $$0$$-次) 的dg范畴.
  - 对于dg范畴 $$\mathcal{A}$$, 张量积函子 $$\mathcal{A}\otimes-$$ 和  $$-\otimes\mathcal{A}$$ 的右伴随是内部Hom函子 $$\op{Fun}_{\mathrm{dg}}(\mathcal{A},-)$$.

## 左dg模

- dg范畴 $$\mathcal{A}$$ 上的一个 **[左dg模]** 是一个dg函子 $$M:\mathcal{A}\to\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$, 或等价地:
  - 我们把范畴 $$\mathcal{A}$$ 等同于直和 $$\tilde{\mathcal{A}}=\bigoplus_{A,B\in\mathcal{A}}\mathcal{A}(A,B)$$, 这是一个[有足够多正交幂等元](https://en.wikipedia.org/wiki/Rng_(algebra))的dg代数;
  - 我们把函子 $$M$$ 等同于直和 $$\tilde M=\bigoplus_{A\in\mathcal{A}}M(A)$$, 这是一个 $$\Bbbk$$-复形;
  - 对任意态射 $$a:A\to B$$ 和任意 $$m\in M(A)\subseteq\tilde M$$, 记 $$a\cdot m=M(a)(m)$$; 当 $$m\in M(A')$$ ($$A'\ne A$$) 时, 规定 $$a\cdot m=0$$. 通过线性延拓, 这给出了 $$\tilde{\mathcal{A}}$$ 在 $$\tilde M$$ 上的一个模作用, 且 $$\tilde M$$ 是 幺 $$\tilde{\mathcal{A}}$$-模, 即 $$\tilde{\mathcal{A}}\tilde M=\tilde M$$.
  - 容易证明: 在同构意义下, 左dg $$\mathcal{A}$$-模一一对应于左dg幺 $$\tilde{\mathcal{A}}$$-模. (这实际上也是一个范畴等价.)
- 左dg $$\mathcal{A}$$-模 $$M$$ 的 **[平移]**, 记为 $$M[1]$$, 定义如下:
  - $$(M[1])(A)=M(A)[1]$$ 对任意 $$A\in\mathcal{A}$$ 成立;
  - 对于 $$m\in M(A)$$, 我们将 $$M(A)[1]$$ 中与 $$m$$ 对应的那个元素记为 $$m[1]$$;
  - $$a\cdot (m[1])=(-1)^{\vert a\vert}(a\cdot m)[1]$$ 对任意  $$a\in\mathcal{A}(A,B),m\in M(A)$$ 成立;
  - $$d_{M[1]}(m[1])=-d_M(m)[1]$$.

  类似地定义 $$M[-1]$$, 容易验证 $$M[1][-1]=M[-1][1]=M$$. 递归定义 $$M[p]$$, $$\forall p\in\mathbb{Z}$$.
- 定义 **[左dg $$\mathcal{A}$$-模的dg范畴]** $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}}=\op{Fun}_{\mathrm{dg}}(\mathcal{A},\mathcal{C}_{\mathrm{dg}}(\Bbbk))$$. 更具体地:
  - 对象: 全体左dg $$\mathcal{A}$$-模;
  - 态射: 全体分次同态, 态射集记为 $$\scHom_{\mathcal{A}}(M,N)$$ 的形式. 我们有 $$\scHom_{\mathcal{A}}(M,N)=\bigoplus_{p\in\mathbb{Z}}\scHom_{\mathcal{A}}(M,N)^p$$, 这里右端第 $$p$$ 个直和项是所有 $$p$$-次分次同态的空间;
  - 微分: 对于分次模同态 $$f:M\to N$$, 规定 $$d(f)=d_N\circ f-(-1)^{\vert f\vert}f\circ d_M$$; 显然我们有 $$\mathrm{Z}^0\scHom_{\mathcal{A}}(M,N)=\Hom_{\mathcal{A}}(M,N)$$. 若 $$d(f)=0$$ 则称 $$f$$ 是 **[闭态射]**;
  - 复合: 通常意义下的复合.
- 定义 **[左dg $$\mathcal{A}$$-模的Abel范畴]** $$\mathcal{A}\text{-}\mathsf{Mod}$$ 为 $$\mathrm{Z}^0(\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}})$$. 更具体地:
  - 对象: 全体左dg $$\mathcal{A}$$-模;
  - 态射: 全体 $$0$$-次闭态射, 也称为 **[链映射]**. 态射集记为 $$\Hom_{\mathcal{A}}(M,N)$$ 的形式;
  - 复合: 通常意义下的复合.
- 链映射 $$f:M\to N$$ 的 **[映射锥]** $$\Cone(f)$$, 是如下定义的左dg模:
  - 作为分次模, $$\Cone(f)=M[1]\oplus N$$;
  - 微分 $$d_{\Cone(f)}=\begin{bmatrix}d_{M[1]}&0\\f&d_N\end{bmatrix}$$, 这里分量 $$f:M[1]\to N$$ 严格来说是复合映射 $$M[1]\xrightarrow{[-1]}M\xrightarrow{f}N$$.
  
  我们有链映射的分次可裂短正合列: $$0\to N\xrightarrow{\left[\begin{smallmatrix}0\\1\end{smallmatrix}\right]}\Cone(f)\xrightarrow{\left[\begin{smallmatrix}1&0\end{smallmatrix}\right]}M[1]\to0$$.

## 右dg模

- dg范畴 $$\mathcal{A}$$ 上的一个 **[右dg模]** 是一个dg函子 $$M:\mathcal{A}^{\mathrm{op}}\to\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$.
  - 模作用常记为 $$m\cdot a=(-1)^{\vert m\vert\vert a\vert}M(a)(m)$$, 其中 $$m\in M(A)$$, $$a\in\mathcal{A}(B,A)=\mathcal{A}^{\mathrm{op}}(A,B)$$.
  - Leibniz法则写为: $$d(m\cdot a)=d(m)\cdot a+(-1)^{\vert m\vert}m\cdot d(a)$$.
- 右dg $$\mathcal{A}$$-模 $$M$$ 的 **[平移]** $$M[1]$$ 定义为:
  - $$(M[1])(A)=M(A)[1]$$ 对任意 $$A\in\mathcal{A}$$ 成立;
  - 对于 $$m\in M(A)$$, 我们将 $$M(A)[1]$$ 中与 $$m$$ 对应的那个元素记为 $$m[1]$$;
  - $$(m[1])\cdot a=(m\cdot a)[1]$$ 对任意 $$m\in M(A)$$, $$a\in\mathcal{A}(B,A)$$ 成立;
  - $$d_{M[1]}(m[1])=-d_M(m)[1]$$.
- 右dg $$\mathcal{A}$$-模链映射 $$f:M\to N$$ 的 **[映射锥]** 的定义与左dg模情形是类似的.
- 可以类似地定义 **[右dg $$\mathcal{A}$$-模的dg范畴]** $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 和 **[右dg $$\mathcal{A}$$-模范畴]** $$\mathsf{Mod}\text{-}\mathcal{A}$$.
- 右dg $$\mathcal{A}$$-模与左dg $$\mathcal{A}^{\mathrm{op}}$$-模的关系:
  - 给定右dg $$\mathcal{A}$$-模 $$M$$, 则 $$M$$ 上有如下的左dg $$\mathcal{A}^{\mathrm{op}}$$-模结构: $$a\cdot_{\mathrm{op}}m=(-1)^{\vert a\vert\vert m\vert}m\cdot a$$, 其中 $$a\in\mathcal{A}(B,A)$$, $$m\in M(A)$$. 我们将这个左dg模记为 $$M^{\mathrm{op}}$$;
  - 此时 $$M^{\mathrm{op}}[p]=(M[p])^{\mathrm{op}}$$ (作为左dg $$\mathcal{A}^{\mathrm{op}}$$-模相等);
- 对于dg范畴 $$\mathcal{A}$$ 和对象 $$A\in\mathcal{A}$$, 定义一个右dg模 $$\widehat{A}=\mathcal{A}(-,A)$$. 更具体地:
  - 对任意态射 $$f:B\to C$$ (视为 $$\mathcal{A}$$ 的元素) 和任意态射 $$g:C\to A$$ (视为 $$\widehat A$$ 的元素), 定义 $$g\cdot f=(-1)^{\vert f\vert\vert g\vert}\widehat A(f)(g)=(-1)^{\vert f\vert\vert g\vert}f\circ_{\mathrm{op}}g=g\circ f$$.
  - 对任意态射 $$g:C\to A$$ (视为 $$\widehat A$$ 的元素), 定义 $$d(g)=d_{\mathcal{A}}(g)$$.
  
  $$\widehat A$$ 具有如下性质: 对任意dg $$\mathcal{A}$$-模 $$M$$, 有自然的 $$\Bbbk$$-复形同构 $$\scHom_{\mathcal{A}}(\widehat A,M)\cong M(A)$$, $$f\mapsto f(A)(\mathbf1_A)$$. 由此可知 $$\Hom_{\mathcal{A}}(\widehat A,M)\cong \mathrm{Z}^0M(A)$$.

## 双边dg模

- 一个dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$M$$ 是一个左dg $$\mathcal{A}\otimes\mathcal{B}^{\mathrm{op}}$$-模.
  - 更具体地讲, $$M$$ 同时是左dg $$\mathcal{A}$$-模和右dg $$\mathcal{B}$$-模, 且两个模结构在如下意义下相容: 对于 $$m\in M(A\otimes B)$$, $$a:A\to A'$$ 和 $$b:B'\to B$$, 我们有 $$(a\cdot m)\cdot b=a\cdot(m\cdot b)$$.
  - 一个dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模也可以定义成一个右dg $$\mathcal{A}^{\mathrm{op}}\otimes\mathcal{B}$$-模.
  - 用 $${}_{\mathcal{A}}M_{\mathcal{B}}$$ 表示 $$M$$ 是一个dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模.
  - 用 $$\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{B}$$ 表示dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模和0次双模同态的Abel范畴.
  - 用 $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$ 表示dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模和所有分次双模同态构成的dg范畴.
  - 将基环 $$\Bbbk$$ 视为只有一个对象的dg范畴. 则
    - 一个左dg $$\mathcal{A}$$-模可以视为一个dg $$\mathcal{A}$$-$$\Bbbk$$-双模;
    - 一个右dg $$\mathcal{A}$$-模可以视为一个dg $$\Bbbk$$-$$\mathcal{A}$$-双模.
- 给定dg双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$ 和 $${}_{\mathcal{B}}N_{\mathcal{C}}$$. 我们定义一个dg $$\mathcal{A}$$-$$\mathcal{C}$$-双模 $$M\otimes_\mathcal{B}N$$, 称为 $$M,N$$ 的 **[张量积]**:
  - 对于 $$A\in\mathcal{A}$$ 和 $$C\in\mathcal{C}$$, 令 $$(M\otimes_\mathcal{B}N)(A,C)$$ $$=$$ $$\mathop{\mathrm{Coker}}\left(\bigoplus\limits_{B,B'\in\mathcal{B}}M(A,B')\otimes\mathcal{B}(B,B')\otimes N(B,C)\to\bigoplus\limits_{B\in\mathcal{B}}M(A,B)\otimes N(B,C)\right)$$, 括号内部的映射定义为 $$m\otimes b\otimes n\mapsto(m\cdot b)\otimes n-m\otimes(b\cdot n)$$.
  - 对于 $$\mathcal{A}$$ 中态射 $$a$$ 和 $$\mathcal{C}$$ 中态射 $$c$$, 态射 $$(M\otimes_\mathcal{B}N)(a\otimes c)$$ 的定义由上述 Coker 的泛性质给出. 容易验证这些数据给出了一个dg $$\mathcal{A}$$-$$\mathcal{C}$$-双模.
- 给定dg双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$ 和 $${}_{\mathcal{A}}N_{\mathcal{C}}$$. 我们定义一个dg $$\mathcal{B}$$-$$\mathcal{C}$$-双模 $$\scHom_{\mathcal{A}}(M,N)$$:
  - 对于 $$B\in\mathcal{B}$$ 和 $$C\in\mathcal{C}$$, 我们可以将 $$M(-,B)$$ 和 $$N(-,C)$$ 视为左dg $$\mathcal{A}$$-模. 于是, 我们令 $$(\scHom_{\mathcal{A}}(M,N))(B,C)$$ $$=$$ $$\scHom_{\mathcal{A}}(M(-,B),N(-,C))$$.
  - 对于 $$\mathcal{B}$$ 中态射 $$b$$ 和 $$\mathcal{C}$$ 中态射 $$c$$, 态射 $$(\scHom_{\mathcal{A}}(M,N))(b\otimes c)$$ 由 $$M(-,b),N(-,c)$$ 给出. 容易验证这些数据给出了一个dg $$\mathcal{B}$$-$$\mathcal{C}$$-双模.
- 类似地, 给定dg双模 $${}_{\mathcal{A}}M_{\mathcal{C}}$$ 和 $${}_{\mathcal{B}}N_{\mathcal{C}}$$, 我们可以定义一个dg $$\mathcal{B}$$-$$\mathcal{A}$$-双模 $$\scHom_{\mathcal{C}}(M,N)$$.
- 伴随同构: 给定dg双模 $${}_{\mathcal{A}}M_{\mathcal{B}}$$, 我们有两个伴随对:
  - $$(M\otimes_\mathcal{B}-,\scHom_{\mathcal{A}}(M,-)):\mathcal{B}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{C}\to\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{C}$$;
  - $$(-\otimes_\mathcal{A}M,\scHom_{\mathcal{B}}(M,-)):\mathcal{C}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathcal{C}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$.

  取 $$\mathrm{Z}^0$$, 我们得到两个伴随对:
  - $$(M\otimes_\mathcal{B}-,\scHom_{\mathcal{A}}(M,-)):\mathcal{B}\text{-}\mathsf{Mod}\text{-}\mathcal{C}\to\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{C}$$;
  - $$(-\otimes_\mathcal{A}M,\scHom_{\mathcal{B}}(M,-)):\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{A}\to\mathcal{C}\text{-}\mathsf{Mod}\text{-}\mathcal{B}$$.

  证明提示: 转化到有足够多正交幂等元的dg代数上, 再证明伴随同构.
- 给定dg函子 $$F:\mathcal{A}\to\mathcal{B}$$, 我们有伴随三元组 $$F_!\dashv F^*\dashv F_*:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$, 其中
  - $$F^*:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 是由复合给出的: $$M\mapsto M\circ F^{\mathrm{op}}$$;
  - $$F_!:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$ 定义为 $$F_!=-\otimes_\mathcal{A}{}_\mathcal{A}\mathcal{B}_\mathcal{B}$$.
  - $$F_*:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$ 定义为 $$F_*=\scHom_\mathcal{A}({}_\mathcal{B}\mathcal{B}_\mathcal{A},-)$$;

  取 $$\mathrm{Z}^0$$, 我们得到伴随三元组 (仍记为) $$F_!\dashv F^*\dashv F_*:\mathsf{Mod}\text{-}\mathcal{A}\to\mathsf{Mod}\text{-}\mathcal{B}$$.
- <a id="取值-自由伴随">**[习题]**</a> 给定dg范畴 $$\mathcal{A},\mathcal{B}$$, 选定对象 $$A\in\mathcal{A}$$. 则我们有dg函子的伴随对 $$\op{Eval}\dashv\op{Free}:\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{B}\to\mathsf{Mod}\text{-}\mathcal{B}$$, 其中
  - $\op{Eval}:\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{B}\to\mathsf{Mod}\text{-}\mathcal{B}$ 定义如下. 给定dg $\mathcal{A}$-$\mathcal{B}$-双模 $X$, 令 $\op{Eval}(X)(B)=X(A,B)$;
  - $\op{Free}:\mathsf{Mod}\text{-}\mathcal{B}\to\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{B}$ 定义如下. 给定右dg $\mathcal{B}$-模 $M$, 有 $\op{Free}(M)(A',B)=\scHom_\Bbbk(\mathcal{A}(A',A),M(B))$.
- 两个常用同构: 对于 $$A\in\mathcal{A}$$  和左dg $$\mathcal{A}$$-模 $$M$$, 有
  - $$\widehat{A}\otimes_\mathcal{A}M\cong M(A)$$. **[证明]** 对任意 $$\Bbbk$$-复形 $$N$$, 我们有伴随同构 $$\scHom_{\Bbbk}(\widehat{A}\otimes_\mathcal{A}M,N)$$ $$\cong$$ $$\scHom_{\mathcal{A}}(\widehat{A},\scHom_\Bbbk(M,N))$$. 这里 $$\scHom_\Bbbk(M,N)$$ 是一个右dg $$\mathcal{A}$$-模, 因此Yoneda引理给出 $$\scHom_{\mathcal{A}}(\widehat{A},\scHom_\Bbbk(M,N))$$ $$\cong$$ $$\scHom_\Bbbk(M(A),N)$$. **[证毕]**
    - **[推论]** 给定dg函子 $$F:\mathcal{A}\to\mathcal{B}$$, 则 $$F_!(\widehat A)\cong\widehat{F(A)}$$.
  - $$\scHom_{\mathcal{A}}(\mathcal{A}(A,-),M)\cong M(A)$$. (这就是左模版本的dg Yoneda引理.)
