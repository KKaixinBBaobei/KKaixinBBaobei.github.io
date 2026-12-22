---
layout: post
title: 预三角dg范畴
permalink: /Notes/dg-categories/pretriangulated-dg-categories/
math: true
---

# 平移对象

## 正平移

- dg范畴 $$\mathcal{A}$$ 中对象 $$A$$ 的 **[正平移]**, 是指一个对象 $$A'$$, 使得下列等价条件之一成立:
  - $$A'$$ 是函子 $$\scHom_\mathcal{A}(-,A)[1]:\mathcal{A}^{\mathrm{op}}\to\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$ 的一个代表对象.
  - 有右dg $$\mathcal{A}$$-模同构 $$\widehat{A'}\cong\widehat{A}[1]$$.
  - 存在一个 $$(-1)$$-次闭同构 $$A\to A'$$.
- 若dg范畴 $$\mathcal{A}$$ 中任何对象 $$A$$ 都有正平移, 则称 $$\mathcal{A}$$ **[有正平移]**. 此时, 我们将构造一个 **[正平移函子]** $$[1]:\mathcal{A}\to\mathcal{A}$$:
  - 在对象上, 对任意对象 $$A$$, 选定它的一个正平移 $$A[1]$$ 和一个 $$(-1)$$-次闭同构 $$s_A:A\to A[1]$$. $$[1]$$ 将 $$A$$ 映为 $$A[1]$$;
  - 在态射上, $$[1]:\mathcal{A}(A,B)\to\mathcal{A}(A[1],B[1])$$, $$f\mapsto(-1)^{\vert f\vert}s_B\circ f\circ s_A^{-1}$$.
  - 不难验证 $$[1]:\mathcal{A}\to\mathcal{A}$$ 是一个全忠实的dg函子.
  - 对任意 $$n\geq1$$, 定义 $$[n]=[1]^{n}$$.
- 正平移与dg函子与的相容性: 给定dg函子 $$F:\mathcal{A\to B}$$.
  - 若 $$A\in\mathcal{A}$$ 有正平移 $$s_A:A\to A[1]$$ , 则 $$FA$$ 有正平移 $$Fs_A:FA\to F(A[1])$$. 且对 $$FA$$ 的任一正平移 $$s_{FA}:FA\to(FA)[1]$$ 我们有dg同构 $$\Phi_A=s_{FA}\circ(Fs_A)^{-1}:F(A[1])\to(FA)[1]$$.
  - 若 $$\mathcal{A}$$ 有正平移函子, 且 $$F$$ 是dg本质满的, 则 $$\mathcal{B}$$ 也有正平移函子.
  - 若 $$\mathcal{A,B}$$ 都有正平移函子, 则有dg自然变换 $$\Phi:F\circ[1]\to[1]\circ F$$, 其中 $$\Phi_A=s_{FA}\circ(Fs_A)^{-1}:F(A[1])\to(FA)[1]$$.

## 负平移

- dg范畴 $$\mathcal{A}$$ 中对象 $$A$$ 的 **[负平移]**, 是指一个对象 $$A'$$, 使得下列等价条件之一成立:
  - $$A'$$ 是函子 $$\scHom_\mathcal{A}(-,A)[-1]:\mathcal{A}^{\mathrm{op}}\to\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$ 的一个代表对象.
  - 有右dg $$\mathcal{A}$$-模同构 $$\widehat{A'}\cong\widehat{A}[-1]$$.
  - 存在一个 $$1$$-次闭同构 $$A\to A'$$.
- 若dg范畴 $$\mathcal{A}$$ 中任何对象 $$A$$ 都有负平移, 则称 $$\mathcal{A}$$ **[有负平移]**. 此时, 我们将构造一个 **[负平移函子]** $$[-1]:\mathcal{A}\to\mathcal{A}$$:
  - 在对象上, 对任意对象 $$A$$, 选定它的一个平移 $$A[-1]$$ 和一个 $$1$$-次闭同构 $$t_A:A\to A[-1]$$. $$[-1]$$ 将 $$A$$ 映为 $$A[-1]$$;
  - 在态射上, $$[-1]:\mathcal{A}(A,B)\to\mathcal{A}(A[-1],B[-1])$$, $$f\mapsto(-1)^{\vert f\vert}t_B\circ f\circ t_A^{-1}$$.
  - 不难验证 $$[-1]:\mathcal{A}\to\mathcal{A}$$ 是一个全忠实的dg函子.
  - 对任意 $$n\geq1$$, 定义 $$[-n]=[-1]^{n}$$.
- 负平移与dg函子与的相容性: 给定dg函子 $$F:\mathcal{A\to B}$$.
  - 若 $$A\in\mathcal{A}$$ 有负平移 $$t_A:A\to A[-1]$$ , 则 $$FA$$ 有负平移 $$Ft_A:FA\to F(A[-1])$$. 且对 $$FA$$ 的任一负平移 $$t_{FA}:FA\to(FA)[-1]$$ 我们有dg同构 $$\Psi_A=t_{FA}\circ(Ft_A)^{-1}:F(A[-1])\to(FA)[-1]$$.
  - 若 $$\mathcal{A}$$ 有负平移函子, 且 $$F$$ 是dg本质满的, 则 $$\mathcal{B}$$ 也有负平移函子.
  - 若 $$\mathcal{A,B}$$ 都有负平移函子, 则有dg自然变换 $$\Psi:F\circ[-1]\to[-1]\circ F$$, 其中 $$\Psi_A=t_{FA}\circ(Ft_A)^{-1}:F(A[-1])\to(FA)[-1]$$.

## 正平移与负平移相容性

- 若 $$A$$ 有正平移 $$s_A:A\to A[1]$$, 则 $$A[1]$$ 有负平移 $$s_A^{-1}:A[1]\to A$$, 从而 $$(A[1])[-1]\cong A$$.
- 若 $$A$$ 有负平移 $$t_A:A\to A[-1]$$, 则 $$A[-1]$$ 有正平移 $$t_A^{-1}:A[-1]\to A$$, 从而 $$(A[-1])[1]\cong A$$.
- 我们称dg范畴 $$\mathcal{A}$$ **[有平移]**, 且称 $$[1]$$ 为一个 **[平移函子]**, 如果下列等价命题之一成立:
  - $$\mathcal{A}$$ 既有正平移也有负平移;
  - $$\mathcal{A}$$ 有正平移, 且正平移函子 $$[1]$$ 是dg本质满的; 此时 $$[1]$$ 的一个dg拟逆是负平移函子;
  - $$\mathcal{A}$$ 有负平移, 且负平移函子 $$[-1]$$ 是dg本质满的; 此时 $$[-1]$$ 的一个dg拟逆是正平移函子.

# 映射锥对象

- dg范畴 $$\mathcal{A}$$ 中 $$0$$-次闭态射 $$f:A\to B$$ 的 **[映射锥]**, 是指一个对象 $$C_f$$, 使得下列等价条件之一成立:
  - $$C_f$$ 是函子 $$\Cone(\Hom_\mathcal{A}(-,f)):\mathcal{A}^{\mathrm{op}}\to\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$ 的一个代表对象.
  - 有右dg $$\mathcal{A}$$-模同构 $$\widehat{C_f}\cong\Cone(\widehat f:\widehat A\to\widehat B)$$.
  - 存在一个图表 <span markdown="0">$\begin{xy}(0,0)*+{B}="1",(25,0)*+{C_f}="2",(52,0)*+{A[1]}="3",\ar^{i_2} "1";"2"\ar@{..>}@/^/^{p_2} "2";"1"\ar^-{p_1} "2";"3"\ar@{..>}@/^/^-{i_1} "3";"2"\end{xy}$</span>, 其中:
    - $$i_1,i_2,p_1,p_2$$ 是 $$0$$-次态射;
    - $$p_2\circ i_2=\mathbf{1}_B$$, $$p_1\circ i_1=\mathbf{1}_{A[1]}$$, $$i_1\circ p_1+i_2\circ p_2=\mathbf{1}_{C_f}$$ (即: 若将 $$\mathcal{A}$$ 视为分次范畴, 则有同构 $$C_f\cong A[1]\oplus B$$).
    - $$d(i_2)=0$$, $$d(p_1)=0$$;
    - $$d(i_1)=i_2\circ f\circ s_X^{-1}$$, $$d(p_2)=-f\circ s_A^{-1}\circ p_1$$.
- 在引入映射锥函子之前, 我们先引入dg态射范畴. 对于dg范畴 $$\mathcal{A}$$, 定义 **[dg态射范畴]** $$\op{Mor}_{\mathrm{dg}}(\mathcal{A})$$:
  - 对象: 全体三元组 $$(A,B,f)$$, 其中 $$A,B\in\mathcal{A}$$ 是两个对象, $$f:A\to B$$ 是一个 $$0$$-次闭态射.
  - 态射: $$\Hom_{\op{Mor}_{\mathrm{dg}}(\mathcal{A})}((A,B,f),(A',B',f'))^p$$ $$=$$ $$\left\{\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}\mid\alpha\in\mathcal{A}(A,A')^p, \beta\in\mathcal{A}(B,B')^p, h\in\mathcal{A}(A,B')^{p-1}\right\}$$.
  - 微分: $$d\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}=\begin{pmatrix}-d(\alpha)&0\\d(h)+f'\circ\alpha-(-1)^p\beta\circ f&d(\beta)\end{pmatrix}$$, 其中 $$p$$ 是次数.
  - 复合: 由矩阵乘法给出.
- 若dg范畴 $$\mathcal{A}$$ 中任何 $$0$$-次闭态射都有映射锥, 则称 $$\mathcal{A}$$ **[有映射锥]**. 此时, 我们将构造一个 **[映射锥函子]** $$\Cone:\op{Mor}_{\mathrm{dg}}(\mathcal{A})\to\mathcal{A}$$:
  - 在对象上: 对任意 $0$-次闭态射 $f:A\to B$ 选定一个映射锥 $\Cone(f)$ 连同一个图表 <span markdown="0">$\begin{xy}(0,0)*+{B}="1",(30,0)*+{\Cone(f)}="2",(62,0)*+{A[1]}="3",\ar^-{i_2} "1";"2"\ar@{..>}@/^/^-{p_2} "2";"1"\ar^-{p_1} "2";"3"\ar@{..>}@/^/^-{i_1} "3";"2"\end{xy}$</span>. 函子 $\Cone$ 将 $(A,B,f)$ 映为 $\Cone(f)$.
  - 在态射上: 将 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}:(A,B,f)\to(A',B',f')$$ 映为态射 $$\begin{pmatrix}(-1)^{\vert\alpha\vert}\alpha[1]&0\\h\circ s_A^{-1}&\beta\end{pmatrix}:\Cone(f)\to\Cone(f')$$.
  - 不难验证 $$\Cone:\op{Mor}_{\mathrm{dg}}(\mathcal{A})\to\mathcal{A}$$ 是一个dg函子.
- 映射锥与平移的关系: 给定 $$f:A\to B$$, 则 $$\Cone(f[1])\cong\Cone(f)[1]$$.
- 映射锥与dg函子与的相容性: 给定dg函子 $$F:\mathcal{A\to B}$$.
  - 若 $0$-次闭态射 $f:A\to B$ 有**映射锥** $\Cone(f)$ , 则将 $F$ 作用于图表 <span markdown="0">$\begin{xy}(0,0)*+{B}="1",(30,0)*+{\Cone(f)}="2",(62,0)*+{A[1]}="3",\ar^-{i_2} "1";"2"\ar@{..>}@/^/^-{p_2} "2";"1"\ar^-{p_1} "2";"3"\ar@{..>}@/^/^-{i_1} "3";"2"\end{xy}$</span> 可知 $Ff$ 有映射锥 $F\Cone(f)$. 此外, 对于 $Ff$ 的任一映射锥 $\Cone(Ff)$ 连连同图表 <span markdown="0">$\begin{xy}(0,0)*+{FB}="1",(35,0)*+{\Cone(Ff)}="2",(72,0)*+{(FA)[1]}="3",\ar^-{i'_2} "1";"2"\ar@{..>}@/^/^-{p'_2} "2";"1"\ar^-{p'_1} "2";"3"\ar@{..>}@/^/^-{i'_1} "3";"2"\end{xy}$</span>, 我们有dg同构 $\Phi_f:F\Cone(f)\to\Cone(Ff)$, $\Phi_f=i_1'\circ s_{FA}\circ F(s_A^{-1})\circ F(p_1)+i'_2\circ F(p_2)$.
  - 若 $$\mathcal{A}$$ 有映射锥函子, 且 $$F$$ 是dg等价, 则 $$\mathcal{B}$$ 也有映射锥函子.
  - 若 $$\mathcal{A,B}$$ 都有映射锥函子, 则有dg自然变换 $$\Phi:F\circ\Cone\to\Cone\circ F:\op{Mor}_{\mathrm{dg}}(\mathcal{A})\to\mathcal{B}$$, 其中 $$\Phi_f$$ 的表达式如上.

# 零对象

- dg范畴 $$\mathcal{A}$$ 中的对象 $$A$$ 称为零对象, 如果 $$\id_A=0$$. 零对象通常记为.
  - 零对象的任意平移仍是零对象.
  - 对任意对象 $$A\in\mathcal{A}$$, 我们有 $$\Cone(0\to A)\cong A$$, $$\Cone(A\to0)\cong A[1]$$.

# 预三角dg范畴

- dg范畴 $$\mathcal{A}$$ 称为 **[预三角dg范畴]**, 如果 $$\mathcal{A}$$ 有零对象, 有平移, 也有映射锥.
  - 以下当我们谈到预三角dg范畴时, 总是假定它已经选定了零对象、平移函子、映射锥函子.
  - 有映射锥, 意味着 $$\mathcal{A}$$ 有任意有限直和. 因此 $$\mathcal{A}$$ 是一个加法范畴.
  - 例: 任意dg范畴 $$\mathcal{A}$$ 的右dg模范畴 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 都是预三角dg范畴. 注意到Yoneda嵌入给出了全忠实dg函子 $$\Upsilon:\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$, $$A\mapsto\widehat{A}$$.
- dg范畴 $$\mathcal{A}$$ 的一个 **[预三角包络]**, 是指一个预三角dg范畴 $$\mathcal{A}^{\mathrm{pretr}}$$ 和一个全忠实dg函子 $$\mathrm{I}:\mathcal{A}\to\mathcal{A}^{\mathrm{pretr}}$$ (从而可将 $$\mathcal{A}$$ 视为 $$\mathcal{A}^{\mathrm{pretr}}$$ 的dg全子范畴), 使得 $$\mathcal{A}^{\mathrm{pretr}}$$ 中包含 $$\mathcal{A}$$ 的最小预三角dg范畴就是 $$\mathcal{A}^{\mathrm{pretr}}$$ 本身.
  - 存在性: 考虑 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 中包含 $$\mathcal{A}$$, 关于同构、平移、映射锥封闭, 且含零对象的最小dg子范畴, 将它记为 $$\mathcal{A}^{\mathrm{pretr}}$$. 则 $$\Upsilon:\mathcal{A}\to\mathcal{A}^{\mathrm{pretr}}$$ 是 $$\mathcal{A}$$ 的一个预三角包络.
    - **[推论]** $$\mathcal{A}$$ 是预三角dg范畴, 当且仅当 $$\mathcal{A}^{\mathrm{pretr}}\subseteq\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 中的任何对象都是一个可表模.
  - 泛性质: 若 $$\mathcal{B}$$ 是另一个预三角dg范畴, 则对任意dg函子 $$F:\mathcal{A}\to\mathcal{B}$$, 存在唯一的函子 $$G:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{B}$$ 使得 $$G\circ\mathrm{I}=F$$. **[证明]** 递归定义 $$\mathcal{A}^{\mathrm{pretr}}$$ 的如下dg全子范畴:
    - $$\mathcal{A}^{\mathrm{pretr}}_0=\{X\mid X\cong0$$ 或 $$X\cong A[k],A\in\mathcal{A},k\in\mathbb{Z}\}$$, 这里 $$0$$ 是 $$\mathcal{A}^{\mathrm{pretr}}$$ 的零对象;
    - $$\mathcal{A}^{\mathrm{pretr}}_{n+1}=\{X\mid X\cong\Cone(f)$$, 其中 $$f$$ 是 $$\mathcal{A}^{\mathrm{pretr}}_n$$ 中的某个 $$0$$-次闭态射$$\}$$.

    容易看到 $$\mathcal{A}\subseteq\mathcal{A}^{\mathrm{pretr}}_0\subseteq\mathcal{A}^{\mathrm{pretr}}_1\subseteq\cdots\subseteq\mathcal{A}^{\mathrm{pretr}}_n\subseteq\mathcal{A}^{\mathrm{pretr}}_{n+1}\subseteq\cdots$$, 且 $$\mathcal{A}^{\mathrm{pretr}}=\bigcup_{n\geq0}\mathcal{A}^{\mathrm{pretr}}_n$$. 我们将递归地构造函子 $$G:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{B}$$.
    - 对于 $$X\in\mathcal{A}^{\mathrm{pretr}}_0$$, 设 $$X\cong A[k]$$ ($$A\in\mathcal{A},k\in\mathbb{Z}$$), 我们定义 $$GX=(FA)[k]$$.
    - 对于 $$X\in\mathcal{A}^{\mathrm{pretr}}_{n+1}$$, 设 $$X\cong\Cone(f)$$ ($$f\in \mathrm{Z}^0\mathcal{A}^{\mathrm{pretr}}_n$$), 我们定义 $$GX=\Cone(Ff)$$.

    不难验证以上方式良定义地给出了dg函子 $$G:\mathcal{A}^{\mathrm{pretr}}\to\mathcal{B}$$, 使得 $$G\circ\mathrm{I}=F$$.
  - 唯一性: 泛性质说明, $$\mathcal{A}$$ 的预三角包络在dg自然等价的意义下是唯一的.

## 扭曲复形

- 记号约定:
  - 本小节要考虑平移过的态射复形, 类似于 $$\mathcal{A}(A,B)[k]$$. 我们需要频繁利用双射 $$\mathcal{A}(A,B)\to\mathcal{A}(A,B)[k]$$, $$f\mapsto f[k]$$ 来建立未平移的和平移过的态射复形之间元素的联系. 为此引入如下辅助记号:
    - 对于 $$f\in\mathcal{A}(A,B)[k]$$, 记 $$f^\flat=f[-k]\in\mathcal{A}(A,B)$$ 为未平移的态射复形中的相应元素.
    - 反过来, 对于一串态射 $$f_1\in\mathcal{A}(A_0,A_1)[k_1]$$, $$\cdots$$, $$f_n\in\mathcal{A}(A_{n-1},A_n)[k_n]$$, 记 $$(f_n^\flat\circ\cdots\circ f_1^\flat)^\natural=(f_n^\flat\circ\cdots\circ f_1^\flat)[k_1+\cdots+k_n]\in\mathcal{A}(A_0,A_n)[k_1+\cdots+k_n]$$.
  - 对任意对象 $$A,B,C\in\mathcal{A}$$, 定义“扭曲复合” $$\op{\tilde\circ}:\mathcal{A}(B,C)[l]\otimes\mathcal{A}(A,B)[k]\to\mathcal{A}(A,C)[k+l]$$, $$g\otimes f\mapsto g\operatorname{\tilde\circ}f=(-1)^{\vert g\vert k}(g^\flat\circ f^\flat)^\natural$$. 对这个公式应当这样理解: 先把 $$f,g$$ 降到正常的态射复形里, 然后作正常的复合, 最后还原回平移过的态射复形里, 过程中产生Koszul符号 $$(-1)^{\vert g\vert k}$$. 这里 $$\vert g\vert$$ 是 $$g$$ 在复形 $$\mathcal{A}(B,C)[l]$$ 中的次数.
    - 习题: 证明 $$\tilde\circ$$ 满足结合律, 且关于微分满足Leibniz法则.
  - 熟练后, 一般省略 $$\tilde\circ,{}^\flat,{}^\natural$$ 等辅助记号.
- 对于dg范畴 $$\mathcal{A}$$, 我们定义其上 **[扭曲复形的dg范畴]** $$\Tw(\mathcal{A})$$:
  - 对象: $$\mathcal{A}$$ 上的扭曲复形. 所谓 **[扭曲复形]** 是一个二元组 $$(E,q)$$, 其中
    - $$E$$ 是由 $$\mathcal{A}$$ 中一些对象 $$E_1,\cdots,E_n$$ 和一些整数 $$r_1,\cdots,r_n$$ 构成的序列 ($$n=0$$ 时给出空序列), 常形式地记为 $$E=\bigoplus_{i=1}^nE_i[r_i]$$;
    - $$q=(q_{ij})_{n\times n}$$ 是一个严格下三角矩阵, 其中当 $$i>j$$ 时 $$q_{ij}\in\mathcal{A}(E_j,E_i)[r_i-r_j]^1$$;
    - $$q$$ 满足 **[Maurer–Cartan 方程]** $$d(q)+q^2=0$$, 其中 $$d(q)=(d_{\mathcal{A}(E_j,E_i)[r_i-r_j]}(q_{ij}))$$, $$q^2$$ 是矩阵乘法, 内部元素用 $$\op{\tilde\circ}$$ 相乘.
  - 态射: 扭曲复形的态射 $$f:(E,q)\to(E',q')$$ 定义如下:
    - $$f=(f_{ij})$$ 是由态射构成的矩阵, 其中 $$f_{ij}\in\mathcal{A}(E_j,E'_i)[r'_i-r_j]$$;
    - 当 $$(E,q)$$ 或 $$(E',q')$$ 之一为空序列时, $$f$$ 定义为空矩阵.
    - $$\vert f\vert =p$$ 如果 $$f_{ij}\in\mathcal{A}(E_j,E'_i)[r'_i-r_j]^p$$, $$\forall i,j$$.
  - 复合: 由矩阵乘法给出, 内部元素同样用 $$\op{\tilde\circ}$$ 相乘;
  - 微分: $$d_{\Tw(\mathcal{A})}(f)=d(f_{ij})+q'f-(-1)^{\vert f\vert}fq$$, 这里的矩阵乘法都由 $$\op{\tilde\circ}$$ 给出.

**[定理]** $$\Tw(\mathcal{A})$$ 是 $$\mathcal{A}$$ 的一个预三角包络.

**[证明]** 分为四步. **<u>第一步:</u>** $$\Tw(\mathcal{A})$$ 是一个dg范畴.

- 首先, $$\Tw(\mathcal{A})$$ 的对象、态射、复合都是良定义的. 对任意扭曲复形 $$(E,q)$$, 考虑单位矩阵 $$\id_{(E,q)}=\op{diag}(\id_{E_1},\cdots,\id_{E_n})$$, 其中 $$\id_{E_i}\in\mathcal{A}(E_i,E_i)[r_i-r_i]^0$$, 不难验证它给出了恒等态射. 态射集上有分次 $$\Bbbk$$-模结构 (空矩阵视为 $$0$$), 复合是双线性且保分次的, 因此 $$\Tw(\mathcal{A})$$ 是一个分次范畴.
- 我们必须验证 $$d_{\Tw(\mathcal{A})}$$ 是一个微分. 显然 $$d_{\Tw(\mathcal{A})}$$ 是 $$1$$-次同态. 对于态射 $$f:(E,q)\to(E',q')$$ 和 $$g:(E',q')\to(E'',q'')$$, 直接计算可得
  
  $$
  \begin{aligned}
  	d_{\Tw(\mathcal{A})}^2(f)
    &= d_{\Tw(\mathcal{A})}( d(f)+q'f-(-1)^{\vert f\vert}fq)\\
    &= d\big( d(f)+q'f-(-1)^{\vert f\vert}fq\big)+q'\big( d(f)+q'f-(-1)^{\vert f\vert}fq\big)-(-1)^{\vert f\vert +1}\big( d(f)+q'f-(-1)^{\vert f\vert}fq\big)q\\
    &= d(q'f)-(-1)^{\vert f\vert} d(fq)+q' d(f)+q'^2f-(-1)^{\vert f\vert}q'fq+(-1)^{\vert f\vert} d(f)q+(-1)^{\vert f\vert}q'fq-fq^2\\
    &= d(q')f-q' d(f)-(-1)^{\vert f\vert}( d(f)q+(-1)^{\vert f\vert}f d(q))+q' d(f)+q'^2f+(-1)^{\vert f\vert} d(f)q-fq^2\\
    &=-q'^2f-q' d(f)-(-1)^{\vert f\vert} d(f)q+fq^2+q' d(f)+q'^2f+(-1)^{\vert f\vert} d(f)q-fq^2\\
  	&=0,\\
  	 d_{\Tw(\mathcal{A})}(g\circ f)
    &=d(gf)+q''gf-(-1)^{\vert f\vert+\vert g\vert}gfq\\
    &=d(g)f+(-1)^{\vert g\vert}g d(f)+q''gf-(-1)^{\vert g\vert}gq'f+(-1)^{\vert g\vert}gq'f-(-1)^{\vert f\vert +\vert g\vert}gfq\\
    &=d(g)f+q''gf-(-1)^{\vert g\vert}gq'f+(-1)^{\vert g\vert}g d(f)+(-1)^{\vert g\vert}gq'f-(-1)^{\vert f\vert +\vert g\vert}gfq\\
    &=(d(g)+q''g-(-1)^{\vert g\vert}gq')f+(-1)^{\vert g\vert}g( d(f)+q'f-(-1)^{\vert f\vert}fq)\\
    &=d_{\Tw(\mathcal{A})}(g)\circ f+(-1)^{\vert g\vert}g\circ d_{\Tw(\mathcal{A})}(f).
  \end{aligned}
  $$

**<u>第二步:</u>** $$\Tw(\mathcal{A})$$ 有平移函子.

- 定义正平移对象: 扭曲复形 $$(E=\bigoplus_{i=1}^nE_i[r_i],q)$$ 的正平移对象定义为 $$(E,q)[1]=(E[1],q[1])$$, 其中 $$E[1]=\bigoplus_{i=1}^nE_i[r_i+1]$$, $$q[1]=q=(q_{ij})$$, 但此处我们将 $$q_{ij}$$ 视为属于 $$\mathcal{A}(E_j,E_i)[(r_i+1)-(r_j+1)]^1$$. 这样定义的 $$(E,q)[1]$$ 显然满足 Maurer–Cartan 方程, 因此 $$(E,q)[1]$$ 确实是一个扭曲复形.
- 验证它是正平移对象: 定义 $$(-1)$$-次态射 $$s_{(E,q)}:(E,q)\to(E,q)[1]$$ 为对角矩阵 $$s_{(E,q)}=\op{diag}((-1)^{r_i}\id_{E_i})$$, 其中 $$\id_{E_i}$$ 视为属于 $$\mathcal{A}(E_i,E_i)[(r_i+1)-r_i]^{-1}$$. 则 $$s_{(E,q)}$$ 显然是分次同构. 我们验证它是闭的 (下面的计算中, 矩阵乘法使用 $$\tilde\circ$$):
  
  $$
  \begin{aligned}
  	 d_{\Tw(\mathcal{A})}(s_{(E,q)})
    &= d(s_{(E,q)})+q[1]s_{(E,q)}-(-1)^{\vert s_{(E,q)}\vert}s_{(E,q)}q\\
  	&=q[1]s_{(E,q)}+s_{(E,q)}q\\
  	&=(-(-1)^{r_j}q_{ij})+((-1)^{r_i-r_j}(-1)^{r_i}q_{ij})\\
  	&=0.
  \end{aligned}
  $$

- 类似地, $$(E=\bigoplus_{i=1}^nE_i[r_i],q)$$ 的负平移对象定义为 $$(E,q)[-1]=(E[-1],q[-1])$$, 其中 $$E[-1]=\bigoplus_{i=1}^nE_i[r_i-1]$$, $$q[-1]=q=(q_{ij})$$, 但此处我们将 $$q_{ij}$$ 视为属于 $$\mathcal{A}(E_j,E_i)[(r_i-1)-(r_j-1)]^1$$. 同样容易验证 $$(E,q)[-1]$$ 是一个扭曲复形, 且显然 $$(E,q)[-1][1]=(E,q)[1][-1]=(E,q)$$. 因此 $$\Tw(\mathcal{A})$$ 有平移函子 $$[1]$$.
- 注: $$s_{(E,q)}^{-1}:(E,q)[1]\to(E,q)$$ 的表达式为 $$s_{(E,q)}^{-1}=\op{diag}((-1)^{r_i+1}\id_{E_i})$$, 其中 $$\id_{E_i}$$ 视为属于 $$\mathcal{A}(E_i,E_i)[r_i-(r_i+1)]^{1}$$. 此时可以验证 $$q[1]=-s_{(E,q)}qs^{-1}_{(E,q)}$$.

**<u>第三步:</u>** $$\Tw(\mathcal{A})$$ 有映射锥函子.

- 定义映射锥对象: 对于 $$0$$-次闭态射 $$f:(E,q)\to(E',q')$$, 我们定义映射锥 $$\Cone(f)$$ 为 $$(E[1]\oplus E',Q)$$, 其中 $$Q=\begin{pmatrix}q[1]&0\\f'&q'\end{pmatrix}$$, 这里的 $$q[1]=q$$ 如上, $$f'=fs_{(E,q)}^{-1}=(f'_{ij})$$, 其中 $$f'_{ij}=(-1)^{r_j+1}f_{ij}[-1]\in\mathcal{A}(E_j,E'_i)[r'_i-(r_j+1)]^1$$.
- 验证Maurer–Cartan方程:
  
  - 由 $$f\in\mathrm{Z}^0$$ 可知 $$d(f)+q'f-fq=0$$.
  - 于是 $$d(f)s_{(E,q)}^{-1}+q'fs_{(E,q)}^{-1}-fs_{(E,q)}^{-1}s_{(E,q)}qs_{(E,q)}^{-1}=0$$, 整理即得 $$d(f')+q'f'+f'q[1]=0$$.
  - 于是
  
  $$
  \begin{aligned}
  	 d(Q)+Q^2
  	&=\begin{pmatrix}d(q[1])&0\\d(f')& d(q')\end{pmatrix}+\begin{pmatrix}(q[1])^2&0\\q'f'+f'q[1]&q'^2\end{pmatrix}\\
  	&=\begin{pmatrix}d(q[1])+(q[1])^2&0\\d(f')+q'f'+f'q[1] & d(q')+q'^2\end{pmatrix}
  	=\begin{pmatrix}0&0\\0&0\end{pmatrix}.
  \end{aligned}
  $$
  
  因此 $$\Cone(f)$$ 是一个扭曲复形.
- 验证这是映射锥对象: 为了验证 $$\Cone(f)$$ 是 $$f$$ 的一个映射锥对象, 考虑图表 <span markdown="0">$$\begin{xy}(0,0)*+{(E',q')}="1",(30,0)*+{\Cone(f)}="2",(63,0)*+{(E,q)[1],}="3",\ar^-{i_2} "1";"2"\ar@{..>}@/^/^-{p_2} "2";"1"\ar^-{p_1} "2";"3"\ar@{..>}@/^/^-{i_1} "3";"2"\end{xy}$$</span>其中 $$i_2=\begin{pmatrix}0\\\id_{E'}\end{pmatrix}$$, $$p_2=\begin{pmatrix}0&\id_{E'}\end{pmatrix}$$, $$i_1=\begin{pmatrix}\id_{E[1]}\\0\end{pmatrix}$$, $$p_1=\begin{pmatrix}\id_{E[1]}&0\end{pmatrix}$$. 这四个态射都是 $$0$$-次态射, 且不难验证下列等式: $$p_2\circ i_2=\id_{E'}$$, $$p_1\circ i_1=\id_{E[1]}$$, $$i_1\circ p_1+i_2\circ p_2=\id_{\Cone(f)}$$, $$d(i_2)=0$$, $$d(p_1)=0$$, $$d(i_1)=i_2\circ f\circ s_{(E,q)}^{-1}$$, $$d(p_2)=-f\circ s_{(E,q)}^{-1}\circ p_1$$. 因此 $$\Cone(f)$$ 是 $$f$$ 的一个锥对象.

**<u>第四步:</u>** $$\Tw(\mathcal{A})$$ 是 $$\mathcal{A}$$ 的一个预三角包络.
- 我们构造一个全忠实的dg函子 $$\mathcal{A}\to\Tw(\mathcal{A})$$:
  - 在对象上, 将对象 $$A$$ 映为扭曲复形 $$(A[0],0)$$;
  - 在态射上, 将态射 $$f\in\mathcal{A}(A,B)$$ 映为 $$1$$ 阶矩阵 $$(f)\in\Hom_{\Tw(\mathcal{A})}((A[0],0),(B[0],0))$$.
- 为了说明dg函子 $$\mathcal{A}\to\Tw(\mathcal{A})$$ 的像对象类关于平移和映射锥的闭包等于 $$\Tw(\mathcal{A})$$, 我们给出如下构造: 任取扭曲复形 $$(E=\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij}))$$, 令 $$E'=(E_1[r_1-1],0)$$, $$E''=(\bigoplus_{i=2}^nE_i[r_i],(q_{ij})_{2\leq j<i\leq n})$$, 则有态射 $$f=(q'_{21},\cdots,q'_{n1})^\mathrm{T}:E'\to E''$$, 其中 $$q'_{i1}=(-1)^{r_1}q_{i1}[1]\in\mathcal{A}(E_1,E_i)[r_i-(r_1-1)]^0$$. 利用 $$d(q)+q^2=0$$ 以及分块矩阵乘法, 可见 $$f$$ 是一个 $$0$$-次闭态射, 且根据映射锥的构造可知 $$E=\Cone(f)$$. 据此, 归纳可知 $$E$$ 是从 $$E_1,\cdots,E_n$$ 出发, 作平移和映射锥得到的对象. **[证毕]**

## 扭曲复形的全复形

- 例: 给定dg范畴 $$\mathcal{A}$$, 我们将Yoneda嵌入函子 $$\Upsilon:\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 延拓为一个dg函子 $$\Upsilon:\Tw(\mathcal{A})\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$.
  - 在对象上, 它将扭曲复形 $$(E=\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij}))$$ 映为一个右dg模 $$\Upsilon(E,q)$$, 其中
    - 作为分次 $$\mathcal{A}$$-模, $$\Upsilon(E,q)=\bigoplus_{i=1}^n\widehat{E}_i[r_i]$$ (可表模 $\widehat E_i$ 的 $r_i$ 次平移);
    - 它的微分是矩阵 $$d_{\Upsilon(E,q)}=\begin{pmatrix}d_{\widehat E_1[r_1]}\\\tilde q_{21}&d_{\widehat E_2[r_2]}\\\tilde q_{31}&\tilde q_{32}&d_{\widehat E_3[r_3]}\\\vdots&\vdots&\vdots&\ddots\\\tilde q_{n1}&\tilde q_{n2}&\tilde q_{n3}&\cdots&d_{\widehat E_n[r_n]}\end{pmatrix}$$, 其中 $$\tilde q_{ij}\in\scHom_{\mathcal{A}}(\widehat E_j[r_j],\widehat E_i[r_i])^{1}$$ 是与 $$q_{ij}\in\scHom_{\mathcal{A}}(\widehat E_j,\widehat E_i)[r_i-r_j]^{1}$$ 对应的态射. 在元素层面上, $$\tilde q_{ij}=(-1)^{r_j}q_{ij}$$. Maurer–Cartan方程等价于 $$d_{\Upsilon(E,q)}^2=0$$.
  - 在态射上: 对于态射 $$f:(E,q)\to(E',q')$$, 我们定义 $$\Upsilon(f):\Upsilon(E,q)\to\Upsilon(E',q')$$ 为矩阵 $$(\tilde f_{ij})$$, 使得 $$\tilde f_{ij}=(-1)^{r_j\vert f\vert}f_{ij}$$. 不难验证 $$\Upsilon(f)$$ 的微分与先前定义的 $$d_{\Tw(\mathcal{A})}(f)$$ 相容, 因此 $$\Upsilon:\Tw(\mathcal{A})\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 是一个dg函子.
  - 实际上 $$\Upsilon:\Tw(\mathcal{A})\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 的本质像, 等于全体可表模在 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 中的预三角包络 $\mathcal{A}^{\mathrm{pretr}}$. 因此 $\Upsilon$ 给出了dg等价 $$\Upsilon:\Tw(\mathcal{A})\to\mathcal{A}^{\mathrm{pretr}}$$.

- 例: 考虑dg代数 $$R$$ 上右dg模的dg范畴 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}R$$. 我们将给出一个dg函子 $$\op{Tot}:\Tw(\mathsf{Mod}_{\mathrm{dg}}\text{-}R)\to\mathsf{Mod}_{\mathrm{dg}}\text{-}R$$.
  - 在对象上: 它将扭曲复形 $$(E=\bigoplus_{i=1}^nE_i[r_i],q=(q_{ij}))$$ 映为一个右dg模 $$\op{Tot}(E,q)$$, 其中
    - 作为分次模, $$\op{Tot}(E,q)=\bigoplus_{i=1}^nE_i[r_i]$$ (这里是真正的平移).
    - 它的微分是矩阵 $$d_{\op{Tot}(E,q)}=\begin{pmatrix}d_{E_1[r_1]}\\\tilde q_{21}&d_{E_2[r_2]}\\\tilde q_{31}&\tilde q_{32}&d_{E_3[r_3]}\\\vdots&\vdots&\vdots&\ddots\\\tilde q_{n1}&\tilde q_{n2}&\tilde q_{n3}&\cdots&d_{E_n[r_n]}\end{pmatrix}$$, 其中 $$\tilde q_{ij}\in\scHom_{R}(E_j[r_j],E_i[r_i])^{1}$$ 是与 $$q_{ij}\in\scHom_{R}(E_j,E_i)[r_i-r_j]^{1}$$ 对应的态射. 在元素层面上, $$\tilde q_{ij}=(-1)^{r_j}q_{ij}$$. Maurer–Cartan方程等价于 $$d_{\op{Tot}(E,q)}^2=0$$.
  - 在态射上: 对于态射 $$f:(E,q)\to(E',q')$$, 我们定义 $$\op{Tot}(f):\op{Tot}(E,q)\to\op{Tot}(E',q')$$ 为矩阵 $$(\tilde f_{ij})$$, 使得 $$\tilde f_{ij}=(-1)^{r_j\vert f\vert}f_{ij}$$. 不难验证 $$\op{Tot}(f)$$ 的微分与先前定义的 $$d_{\Tw(\mathcal{A})}(f)$$ 相容, 因此 $$\op{Tot}$$ 是一个dg函子.
  - 实际上 $$\op{Tot}$$ 是一个dg等价.

# 三角结构

**[定理]** 设 $$\mathcal{A}$$ 是一个预三角dg范畴. 则 $$\mathrm{Z}^0\mathcal{A}$$ 有一个典范的Frobenius范畴结构, 使得其稳定范畴就是 $$\mathrm{H}^0\mathcal{A}$$. 从而 $$\mathrm{H}^0\mathcal{A}$$ 是一个三角范畴.

- 例: 若 $$\mathcal{A}$$ 是一个dg范畴, 则 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 是一个预三角dg范畴, 而 $$\mathrm{H}^0(\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A})$$ 就是同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$.

**[证明概要]** 我们指出 $$\mathrm{Z}^0\mathcal{A}$$ 上的Frobenius结构的构造. $$\mathrm{Z}^0\mathcal{A}$$ 中的一个短正合列是conflation, 当且仅当它是分次可裂的. 此时, 投射内射对象恰是可缩对象, 而能经投射内射对象分解的态射恰是零伦态射. 所以稳定范畴是同伦范畴 $$\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{A})$$.

一个不用Frobenius范畴理论的证明, 参见《The Stacks Project》Section [09P5](https://stacks.math.columbia.edu/tag/09P5). **[证毕]**

- dg范畴 $$\mathcal{A}$$ 的 **[三角包络]** $$\mathcal{A}^{\mathrm{tr}}$$ 定义为三角范畴 $$\mathrm{H}^0(\mathcal{A}^{\mathrm{pretr}})$$.
  - [完美导出范畴]({{ '/Notes/dg-categories/derived-categories/' | relative_url }}#perfect-derived-category) $$\mathsf{perf}(\mathsf{Mod}\text{-}\mathcal{A})$$ 三角等价于 $$\mathrm{H}^0(\mathcal{A}^{\mathrm{pretr}})$$ 的[幂等完备化](https://www.sciencedirect.com/science/article/pii/S0021869300985296).

## dg强化

- $$\Bbbk$$-线性三角范畴 $$\mathcal{T}$$ 的一个 **[dg强化]** 是一个预三角dg $$\Bbbk$$-范畴 $$\mathcal{A}$$ 连同一个三角等价 $$\mathrm{H}^0\mathcal{A}\to\mathcal{T}$$.
  - 例: 设 $$\mathcal{A}$$ 是一个小dg范畴. 考虑其右dg模的dg范畴 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 中, 由全体同伦投射模构成的dg全子范畴 $$\mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{A}$$. 则我们有三角等价 $$\mathrm{H}^0(\mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{A})=\mathbf{H}(\mathsf{hProj}\text{-}\mathcal{A})\xrightarrow{\sim}\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$. 因此 $$\mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 给出了导出范畴 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 的一个dg强化. 类似地, $$\mathsf{hInj}_{\mathrm{dg}}\text{-}\mathcal{A}$$ 也能给出一个dg强化.

## 代数的三角范畴

- $$\Bbbk$$-线性三角范畴 $$\mathcal{T}$$ 称为一个 **[代数的三角范畴]**, 如果它是某个 $$\Bbbk$$-线性Frobenius范畴的稳定范畴.

**[定理]** 对于一个 $$\Bbbk$$-线性三角范畴 $$\mathcal{T}$$, 下列命题等价:

1. $$\mathcal{T}$$ 是一个代数的三角范畴;
2. $$\mathcal{T}$$ 容许一个 $$\Bbbk$$-dg强化.

**[证明]** 根据[定理](#三角结构), 1推2是显然的. 我们来证2推1. 假设存在一个 $$\Bbbk$$-线性Frobenius范畴 $$(\mathcal{B},\mathcal{S})$$, 其中 $$\mathcal{S}$$ 是 $$\mathcal{B}$$ 中的conflations的类, 使得 $$\mathcal{T}\cong\underline{\mathcal{B}}$$, 这里 $$\underline{\mathcal{B}}$$ 是稳定三角范畴. 我们将构造一个预三角dg范畴 $$\mathcal{A}$$ 使得存在三角等价 $$\mathrm{H}^0\mathcal{A}\to\mathcal{T}$$. 为此先回顾若干概念.

- $$\mathcal{B}$$ 本身是一个 $$\Bbbk$$-线性加法范畴, 因此在 $$\mathcal{B}$$ 上可以定义复形、链映射、Hom复形等经典概念, 也能给出同伦范畴 $$\mathbf{H}(\mathsf{Ch}(\mathcal{B}))$$, $$\mathbf{H}(\mathsf{Ch}(\mathsf{proj}\:\mathcal{B}))$$, $$\mathbf{H}(\mathsf{Ch}(\mathsf{inj}\:\mathcal{B}))$$ 等构造, 其中 $$\mathsf{Ch}$$ 是复形范畴, $$\mathsf{proj}\:\mathcal{B}$$ 和 $$\mathsf{inj}\:\mathcal{B}$$ 分别是 $$\mathcal{B}$$ 中的 $$\mathcal{S}$$-投射对象和 $$\mathcal{S}$$-内射对象构成的全子范畴.
- $$\mathcal{B}$$ 中的复形 $$\cdots\to X^{n-1}\xrightarrow{d^{n-1}}X^n\xrightarrow{d^n}X^{n+1}\to\cdots$$ 称为 **[零调的]**, 如果对任意 $$n\in\mathbb{Z}$$, 存在对象 $$Z^n$$ 和conflation $$Z^{n-1}\xrightarrow{i^n}X^n\xrightarrow{p^n}Z^n$$, 使得 $$d^n=i^{n+1}\circ p^n$$. 容易验证全体零调复形构成三角范畴 $$\mathbf{H}(\mathsf{Ch}(\mathcal{B}))$$ 的一个厚子范畴. 我们可以作Verdier商范畴, 得到导出范畴, 具体就不详细展开了.

我们令 $$\mathcal{A}=\mathsf{Ch}_{\mathrm{dg}}^{\mathrm{ac}}(\mathsf{proj}\:\mathcal{B})$$, 即由 $$\mathcal{B}$$ 中 $$\mathcal{S}$$-投射对象的零调复形的全体构成的dg范畴. 不难看出 $$\mathcal{A}$$ 有零对象、平移、映射锥, 从而是一个预三角dg范畴. 因此 $$\mathrm{Z}^0\mathcal{A}$$ 有一个典范的Frobenius范畴结构, 并且我们有典范的 $$\Bbbk$$-线性函子 $$F:\mathrm{Z}^0\mathcal{A}\to\mathcal{B}$$, $$X\mapsto\mathrm{Z}^0X$$. 断言: $$F$$ 诱导了三角等价 $$\underline{F}:\mathrm{H}^0\mathcal{A}\to\underline{\mathcal{B}}$$. 证明分为5步.

**<u>第一步:</u>** $$F:\mathrm{Z}^0\mathcal{A}\to\mathcal{B}$$ 保持正合结构. 的确, $$\mathrm{Z}^0\mathcal{A}$$ 中的conflation具有 $$Y\to\Cone(f)\to X[1]$$ 的形式. 取 $$\mathrm{Z}^0$$, 通过图标追踪, 不难验证所得序列是 $$\mathcal{B}$$ 中的conflation.

**<u>第二步:</u>** 设 $$f:X\to Y$$ 是链映射, 则 $$f$$ 是零伦的当且仅当 $$\mathrm{Z}^0f:\mathrm{Z}^0X\to\mathrm{Z}^0Y$$ 在 $$\underline{\mathcal{B}}$$ 中为零, 即能分解通过 $$\mathcal{B}$$ 中的一个 $$\mathcal{S}$$-投射内射对象. 留作习题.

**<u>第三步:</u>** $$F$$ 保持投射对象. 为此, 只需注意到 $$\mathrm{Z}^0\mathcal{A}$$ 中的投射对象恰是 $$\mathcal{B}$$ 中 $$\mathcal{S}$$-投射对象的零伦复形即可.

**第四步:** 前3步保证了 $$F$$ 诱导了稳定范畴之间的三角函子 $$\underline{F}:\mathrm{H}^0\mathcal{A}\to\underline{\mathcal{B}}$$. 只需证明这是一个等价函子. 为此, 注意到我们可以按如下方式构造 $$\underline F$$ 的拟逆. 对于任意对象 $$B\in\mathcal{B}$$, 我们可以构造它的 $$\mathcal{S}$$-投射分解和 $$\mathcal{S}$$-内射分解并拼接成一个双端无界复形 $$X_B$$. 对于态射 $$f:A\to B$$, 在up to同伦意义下, 可以诱导链映射 $$X_f:X_A\to X_B$$. 不难验证这给出了一个函子 $$\underline{\mathcal{B}}\to\mathrm{H}^0\mathcal{A}$$, 且它是 $$\underline{F}$$ 的拟逆. **[证毕]**

**[定理]** 若 $$\mathcal{T}$$ 是代数的三角范畴, 则它的三角子范畴也是代数的, 它关于一个三角子范畴的Verdier商范畴也是代数的.

- 注: 逆命题不成立. 存在三角范畴 $$\mathcal{T}$$ 及其三角子范畴 $$\mathcal{T}'$$, 使得 $$\mathcal{T}'$$ 和 $$\mathcal{T}/\mathcal{T}'$$ 都是代数的三角范畴, 但 $$\mathcal{T}$$ 不是.

**[证明]** 根据假定, 存在预三角dg范畴 $$\mathcal{A}$$ 和三角等价 $$\Phi:\mathrm{H}^0\mathcal{A}\cong\mathcal{T}$$.

- 设 $$\mathcal{T}'$$ 是 $$\mathcal{T}$$ 的一个三角子范畴. 构造 $$\mathcal{A}$$ 的dg全子范畴 $$\mathcal{B}=\{X\in\mathcal{A}\mid\Phi(X)\in\mathcal{T}'\}$$ (注意我们关于三角范畴的[约定]({{ '/Notes/dg-categories/' | relative_url }}#目前已写的内容)). 则由 $$\mathcal{T}'$$ 的对象在 $$\mathcal{T}$$ 中关于平移、映射锥封闭, 不难得出 $$\mathcal{B}$$ 是预三角dg范畴. 不难验证 $$\Phi$$ 限制为三角等价 $$\mathrm{H}^0\mathcal{B}\to\mathcal{T}'$$, 从而 $$\mathcal{T}'$$ 是代数的.
- 读者应当先学习Drinfeld商范畴再看本段证明. 在最初选择 $$\mathcal{T}$$ 的dg强化 $$\mathcal{A}$$ 时, 通过同伦平坦分解, 我们不妨把 $$\mathcal{A}$$ 取成同伦平坦的, 然后再按上一段的方式定义 $$\mathcal{B}$$. 于是, 由[Drifeld定理]({{ '/Notes/dg-categories/drinfeld-dg-quotients/' | relative_url }}#drinfeld-theorem)可知我们有三角等价 $$\mathcal{T}/\mathcal{T}'=\mathrm{H}^0\mathcal{A}/\mathrm{H}^0\mathcal{B}\cong(\mathcal{A}/\mathcal{B})^{\mathrm{tr}}$$, 其中 $$\mathcal{T}/\mathcal{T}'$$ 是Verdier商范畴, $$\mathcal{A}/\mathcal{B}$$ 是dg商范畴. 所以 $$\mathcal{T}/\mathcal{T}'$$ 是一个代数的三角范畴. **[证毕]**

------