---
layout: post
title: 导出范畴
permalink: /Notes/dg-categories/derived-categories/
math: true
---

本节所有dg范畴都假定为小的.

# 导出范畴 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$

- 右dg模范畴 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 的 **[导出范畴]** $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 定义为Verdier商范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})[\text{q.is.}^{-1}]$$, 其中 $$\text{q.is.}$$ 是全体拟同构构成的态射类. 我们将典范商函子记为 $$\mathrm{can}:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$.
  - 根据Gabriel--Zisman局部化理论, $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中态射具有一个之字形的代表元. 但众所周知态射乘性系 $$\text{q.is.}$$ 容许左分式演算和右分式演算, 所以 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中态射有如下代表元:
    - 右屋顶: $$M\xleftarrow[\sim]{s}P\xrightarrow{f}N$$, 其中 $$P$$ 是同伦投射模;
    - 左屋顶: $$M\xrightarrow{f}I\xleftarrow[\sim]{s}N$$, 其中 $$I$$ 是同伦内射模.
- 我们有函子:
  - 同伦投射分解 $$\mathbf{p}:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$, 本质像为同伦投射模构成的全子范畴.
    - 实际上 $$\mathbf{p}$$ 诱导了三角等价 $$\mathbf{p}:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A})$$;
    - 有伴随对 $$\mathbf{p}\dashv\mathrm{can}:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$.
  - 同伦内射分解 $$\mathbf{i}:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$, 本质像为同伦内射模构成的全子范畴.
    - 实际上 $$\mathbf{i}$$ 诱导了三角等价 $$\mathbf{i}:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{hInj}\text{-}\mathcal{A})$$;
    - 有伴随对 $$\mathrm{can}\dashv\mathbf{i}:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$.
  - 零调分解 $$\mathbf{a}:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})$$;
  - 零调分解 $$\mathbf{a}':\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})$$.
    - 有伴随三元组 $$\mathbf{a}\dashv\mathrm{inc}\dashv\mathbf{a}':\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})$$, 其中 $$\mathrm{inc}:\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 是典范嵌入函子.
- 我们有粘合 (上面的函子是下面的左伴随):

  $$
  \begin{xy}
  (0,0)	*+{\mathbf{H}(\mathsf{Mod}_{\mathrm{ac}}\text{-}\mathcal{A})}="1",
  (60,0)	*+{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}="2",
  (120,0)	*+{\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A}).}="3",
  \ar@/_15pt/	_{\mathbf{a}}	"2";"1"
  \ar			|{\mathrm{inc}}	"1";"2"
  \ar@/^15pt/ ^{\mathbf{a}'}	"2";"1"
  \ar@/_15pt/ _{\mathbf{p}}	"3";"2"
  \ar			|{\mathrm{can}}	"2";"3"
  \ar@/^15pt/ ^{\mathbf{i}}	"3";"2"
  \end{xy}
  $$

# 完美导出范畴 {#perfect-derived-category}

- 回顾: 在三角范畴 $$\mathcal{T}$$ 中:
  - 一个三角子范畴 $$\mathcal{T}'$$ 称为
    - **[局部化子范畴]**, 如果它关于同构、平移、映射锥、任意直和均封闭;
    - **[厚子范畴]**, 如果它关于同构、平移、映射锥、直和项均封闭.
  - $$X\in\mathcal{T}$$ 称为 **[紧对象]**, 如果 $$\mathcal{T}(X,-)$$ 与任意直和可交换. 全体紧对象构成 $$\mathcal{T}$$ 的一个厚子范畴, 记为 $$\mathcal{T}^c$$.
  - 三角范畴 $$\mathcal{T}$$ 称为 **[紧生成的]**, 如果
    - $$\mathcal{T}$$ 有任意直和;
    - $$\mathcal{T}$$ 有一族由紧对象构成的集合 $$\mathcal{X}$$, 使得 $$Z=0$$ 当且仅当 $$\mathcal{T}(\mathcal{X}[k],Z)=0$$, $$\forall k\in\mathbb{Z}$$.
    
    此时我们称 $$\mathcal{X}$$ 是 $$\mathcal{T}$$ 的一族 **[紧生成子]**.
  - 回顾 **[Brown可表性定理]**: 设 $$\mathcal{T}$$ 是由 $$\mathcal{X}$$ 紧生成的三角范畴. 则:
    - $$\mathcal{T}$$ 是包含 $$\mathcal{X}$$ 的最小局部化子范畴;
    - $$\mathcal{T}^c$$ 是包含 $$\mathcal{X}$$ 的最小厚子范畴;
    - 若上同调函子 $$H:\mathcal{T}^{\mathrm{op}}\to\mathsf{Ab}$$ 将直和变为直积, 则 $$H$$ 是一个反变可表函子.
- 定义 $$\mathsf{Mod}\text{-}\mathcal{A}$$ 的 **[完美导出范畴]** 为 $$\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})=\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})^c$$, 即导出范畴 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中全体紧对象构成的厚子范畴.
  - $$\widehat{A}$$ ($$A\in\mathcal{A}$$) 都是 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中的紧对象, 这是因为 $$\Hom_{\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})}(\widehat{A},\bigoplus M_i)$$ $$\cong$$ $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(\widehat{A},\bigoplus M_i)$$ $$\cong$$ $$\mathrm{H}^0(\bigoplus M_i(A))$$ $$\cong$$ $$\bigoplus \mathrm{H}^0M_i(A)$$ $$\cong$$ $$\bigoplus\Hom_{\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})}(\widehat{A},M_i)$$.
  - 不难验证: 全体 $$\widehat{A}$$ ($$A\in\mathcal{A}$$) 构成 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的一族紧生成子.
  - 由Brown可表性定理, $$\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})$$ 是 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中包含 $$\widehat{A}$$ ($$A\in\mathcal{A}$$) 的最小厚子范畴.
- **[命题(Dévissage)]** 设 $$\mathcal{T}$$ 是有任意直和的三角范畴, $$F,F':\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathcal{T}$$ 是保持直和的三角函子, $$\gamma:F\to F'$$ 是三角函子的自然变换.
  1. $$F\vert\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})$$ 是全忠实函子, 当且仅当 $$F:\Hom_{\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})}(\widehat{A},\widehat{B}[k])\to\mathcal{T}(F\widehat{A},F\widehat{B}[k])$$ 均为同构, $$\forall A,B\in\mathcal{A}$$, $$\forall k\in\mathbb{Z}$$.
  2. $$F$$ 是全忠实函子的一个充分条件是, $$F\vert\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})$$ 是全忠实函子, 且 $$F\widehat A$$ ($$A\in\mathcal{A}$$) 均为小对象.
  3. $$F$$ 是等价函子, 当且仅当 $$F\vert\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})$$ 是全忠实函子, 且 $$F\widehat A$$ ($$A\in\mathcal{A}$$) 构成 $$\mathcal{T}$$ 的一族紧生成子.
  4. 自然变换 $$\gamma:F\to F'$$ 是可逆的, 当且仅当每个 $$\gamma_{\widehat{A}}$$ ($$A\in\mathcal{A}$$) 都是同构. **[证明略]**

# 导出函子

## 左导出函子

- 对于dg双模 $$_{\mathcal{A}}X_{\mathcal{B}}$$, 我们定义 $$-\otimes_{\mathcal{A}}X:\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B})$$ 的 **[导出张量积函子]** $$-\otimes_\mathcal{A}^\mathbf{L}X:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 为如下复合函子 (第二行箭头理解为 $$\mapsto$$):

  $$
  \begin{CD}
  \mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A}) @>\mathbf{p}>>
  \mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A}) @>-\otimes_{\mathcal{A}}X>>
  \mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B}) @>\mathrm{can}>>
  \mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})\\
  \\
  N @>>> \mathbf{p}N
  @>>>
  \mathbf{p}N\otimes_{\mathcal{A}}X @>>>
  \mathbf{p}N\otimes_{\mathcal{A}}X
  \end{CD}\notag
  $$

- 更一般地, 对任意dg函子 $$F:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$, 它的 **[左导出函子]** $$\mathbf{L}F:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 定义为复合函子 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A}) \xrightarrow{\mathbf{p}} \mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A}) \xrightarrow{F} \mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B}) \xrightarrow{\mathrm{can}} \mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$.
- 若有dg自然变换 $$\gamma:F\to G$$, 则有 **[左导出自然变换]** $$\mathbf{L}\gamma:\mathbf{L}F\to\mathbf{L}G$$, 定义为 $$\mathbf{L}\gamma=\mathrm{can}\circ\gamma\circ\mathbf{p}$$, 见上一条.
- 考虑dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$X$$, 使得 $$X(A,B)=F(\widehat A)(B)$$. 则对任意右dg $$\mathcal{A}$$-模 $$M$$ 有典范态射 $$M(A)$$ $$=$$ $$\scHom_{\mathcal{A}}(\widehat{A},M)\xrightarrow{F}\scHom_{\mathcal{B}}(F\widehat{A},FM)$$ $$=$$ $$\scHom_{\mathcal{B}}(X(A,-),FM)$$ $$=$$ $$\scHom_{\mathcal{B}}(X,FM)(A)$$, 从而有典范右dg $$\mathcal{A}$$-模同态 $$M\to\scHom_{\mathcal{B}}(X,FM)$$, 其伴随是右dg $$\mathcal{B}$$-模态射 $$M\otimes_\mathcal{A}X\to FM$$. 这给出了一个dg自然变换 $$\gamma:-\otimes_\mathcal{A}X\to F$$. 考虑左导出自然变换 $$\mathbf{L}\gamma:-\otimes^\mathbf{L}_\mathcal{A}X\to\mathbf{L}F$$. 对任意 $$A\in\mathcal{A}$$, $$\mathbf{L}\gamma_{\widehat A}$$ 由 $$\gamma_{\widehat A}:\widehat A\otimes_\mathcal{A}X\to F(\widehat A)$$ 给出, 根据构造, 这是同构.
  - 因此 $$\mathbf{L}\gamma$$ 限制在 $$\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})$$ 上是自然同构. 于是我们可以说: $$F$$ 与 $$-\otimes_\mathcal{A}X$$ 在完美导出范畴层面是一样的.
  - 当 $$\mathbf{L}F$$ 保持任意直和时, $$\mathbf{L}\gamma$$ 是自然同构. 结论: <u>若一个dg函子的导出函子保持直和, 它就是一个导出张量积函子.</u>
- 例: 给定dg函子 $$F:\mathcal{A\to B}$$, 我们考虑诱导-限制伴随 $$F_!\dashv F^*:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$. 显然 $$F^*$$ 保持拟同构, 所以它能分解通过Verdier局部化函子, 从而给出三角函子 (仍记为) $$F^*:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$, $$M\mapsto M\circ F^{\mathrm{op}}$$. 我们将 $$F_!$$ 的左导出函子记为 $$\mathbf{L}F_!:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$.
  - 断言: $$\mathbf{L}F_!\dashv F^*$$ 是伴随对. **[证明]** 对任意两个dg模 $$M_{\mathcal{A}},N_{\mathcal{B}}$$, 我们有典范同构 $$\Hom_{\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})}(\mathbf{L}F_!M,N)$$ $$\cong$$ $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B})}(F_!\mathbf{p}M,N)$$ (这里 $$F_!\mathbf{p}M=\mathbf{p}M\otimes_{\mathcal{A}}\mathcal{B}$$ 实际上是同伦投射 $$\mathcal{B}$$-模) $$\cong$$ $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})}(\mathbf{p}M,F^*N)$$ $$\cong$$ $$\Hom_{\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})}(M,F^*N)$$.
  - 断言: 若 $$F$$ 是拟等价, 则 $$\mathbf{L}F_!,F^*$$ 都是三角等价. **[证明]** 只需考察前者.
    - 我们先证明 $$\mathbf{L}F_!$$ 的限制 $$\mathbf{L}F_!:\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{B})$$ 为全忠实函子. 实际上, $$\mathbf{L}F_!$$ 在对象上满足 $$\widehat A\mapsto\widehat{FA}$$, 在态射上将 $$\widehat{f}:\widehat{A}\to\widehat{A'}$$ 映为 $$\widehat{Ff}$$. 于是, 由 $$F$$ 是拟等价可知结论成立.
    - 其次, 由 $$\mathrm{H}^0F$$ 是本质满的, 可知对任意对象 $$B\in\mathcal{B}$$, 都存在 $$A\in\mathcal{A}$$ 和同伦等价 $$f:FA\to B$$, 从而有同构 $$\mathbf{L}F_!(\widehat{f}):\widehat{A}\to\widehat{B}$$. 因此 $$\mathbf{L}F_!$$ 将 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的一族紧生成子 $$\{\widehat{A}\}_{A\in\mathcal{A}}$$ 映为 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 的一族紧生成子 $$\{\widehat{FA}\}_{A\in\mathcal{A}}$$.
    - 显然 $$\mathbf{L}F_!$$ 保持任意直和. 由dévissage可得 $$\mathbf{L}F_!$$ 是三角等价. **[证毕]**

## 右导出函子

- 对于dg双模 $$_{\mathcal{A}}X_{\mathcal{B}}$$, 我们定义 $$\scHom_{\mathcal{B}}(X,-):\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B})\to\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的 **[导出Hom函子]** $$\op{\mathbf{R}\!\mathscr{H}\!om}_{\mathcal{B}}(X,-):\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 为如下复合函子 (第二行箭头理解为 $$\mapsto$$):

  $$
  \begin{CD}
  \mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B}) @>\mathbf{i}>>
  \mathbf{H}(\mathsf{hInj}\text{-}\mathcal{B}) @>\scHom_{\mathcal{B}}(X,-)>>
  \mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A}) @>\mathrm{can}>>
  \mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\\
  \\
  N @>>> \mathbf{i}N @>>> \scHom_{\mathcal{B}}(X,\mathbf{i}N) @>>> \scHom_{\mathcal{B}}(X,\mathbf{i}N)
  \end{CD}\notag
  $$

- 更一般地, 对任意dg函子 $$F:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$, 它的 **[右导出函子]** $$\mathbf{R}F:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 定义为复合函子 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B}) \xrightarrow{\mathbf{i}} \mathbf{H}(\mathsf{hInj}\text{-}\mathcal{B}) \xrightarrow{F} \mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A}) \xrightarrow{\mathrm{can}} \mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$.
- 若有dg自然变换 $$\gamma:F\to G$$, 则有 **[右导出自然变换]** $$\mathbf{R}\gamma:\mathbf{R}F\to\mathbf{R}G$$, 定义为 $$\mathbf{R}\gamma=\mathrm{can}\circ\gamma\circ\mathbf{i}$$, 见上一条.
- 例: 给定dg函子 $$F:\mathcal{A\to B}$$, 我们考虑伴随 $$F^*\dashv F_*:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$. 我们将 $$F_*$$ 的右导出函子记为 $$\mathbf{R}F_*:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$. 类似于左导出函子的情形, 我们有如下结论:
  - 我们有伴随三元组 $$\mathbf{L}F_!\dashv F^*\dashv\mathbf{R}F_*$$.
  - 若 $$F$$ 是拟等价, 则 $$\mathbf{L}F_!,F^*,\mathbf{R}F_*$$ 都是三角等价.

------