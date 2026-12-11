---
layout: post
title: Dwyer–Kan模型结构
permalink: /Notes/dg-categories/dwyer-kan-model-structure/
math: true
---

# 定理表述

## 余纤维生成类

- 我们将 $$\Bbbk$$ 视为只有一个对象 $$1$$ 的dg范畴.
- 我们将 $$\Bbbk\oplus\Bbbk$$ 视为只有两个对象 $$1,2$$ 的离散dg范畴.
- 我们定义 $\mathcal{S}^n$ 为由dg箭图 <span markdown="0">$\begin{xy}(0,0)*+{1}="1",(20,0)*+{2}="2"\ar"1";"2"^u\end{xy}$</span> 给出的dg范畴, 其中 $\vert u\vert =-n$.
- 我们定义 $\mathcal{D}^n$ 为由dg箭图 <span markdown="0">$\begin{xy}(0,0)*+{1}="1",(20,0)*+{2}="2"\ar@<2pt>"1";"2"^v\ar@<-2pt>"1";"2"_{dv}\end{xy}$</span> 给出的dg范畴, 其中 $\vert v\vert =-n$, $d(v)=dv$.
- 我们定义 $\mathcal{K}$ 为由dg箭图 <span markdown="0">$\begin{xy}(0,0)*+{1}="1",(30,0)*+{2}="2",\ar@<2.5pt> "1";"2" |\alpha\ar@<2.5pt> "2";"1" ^\beta\ar@(dl,ul) "1";"1" ^{h_1}\ar@(ur,dr) "2";"2" ^{h_2}\ar@/^1.5em/"1";"2" ^\gamma\end{xy}$</span> 给出的dg范畴, 其中:
  - $$\vert\alpha\vert =\vert\beta\vert =0$$, $$\vert h_1\vert =\vert h_2\vert =-1$$, $$\vert\gamma\vert =-2$$;
  - $$d(h_1)=\beta\circ\alpha-\id_1$$, $$d(h_2)=\id_2-\alpha\circ\beta$$, $$d(\gamma)=-h_2\circ\alpha-\alpha\circ h_1$$.
- 我们定义 $$\mathcal{I}_{\mathrm{DK}}$$ 是由下列dg函子构成的集合:
  - $$\varnothing\to\Bbbk$$, 其中 $$\varnothing$$ 是空范畴;
  - $$\iota_n:\mathcal{S}^n\to\mathcal{D}^{n+1}$$, 这里, $$\iota_n$$ 保持对象不变, 但将态射 $$u$$ 映为 $$dv$$.
- 我们定义 $$\mathcal{J}_{\mathrm{DK}}$$ 是由下列dg函子构成的集合:
  - $$\rho_n:\Bbbk\oplus\Bbbk\to\mathcal{D}^n$$, 它保持对象不变;
  - $$\sigma:\Bbbk\to\mathcal{K}$$, 它将 $$\Bbbk$$ 的对象 $$1$$ 映为 $$\mathcal{K}$$ 的对象 $$1$$. (一道很好的习题: 直接证明 $$\sigma$$ 是拟等价.)

## Dwyer–Kan模型结构定理 {#dwyer-kan-theorem}

**[定理 ([Gonçalo Tabuada, 2005](https://www.sciencedirect.com/science/article/pii/S1631073X04005333))]** 在小dg范畴的范畴 $$\mathsf{dgCat}$$ 上, 存在一个Quillen模型结构 $$(\mathsf{Cof}_{\mathrm{DK}},\mathsf{Weq}_{\mathrm{DK}},\mathsf{Fib}_{\mathrm{DK}})$$, 其中:

- $$\mathsf{Weq}_{\mathrm{DK}}$$ 是全体拟等价;
- $$\mathsf{Fib}_{\mathrm{DK}}$$ 的成员刻画如下: 一个dg函子 $$F:\mathcal{A\to B}$$ 是纤维化, 当且仅当
  - $$F$$ 是全函子;
  - $$F$$ 是heqfibration[^heqfibration]: 对 $$\mathcal{B}$$ 中任意同伦等价 $$f':FX\to Y'$$ ($$X\in\mathcal{A}$$), 存在 $$\mathcal{A}$$ 中同伦等价 $$f:X\to Y$$ 使得 $$F(f)=f'$$.
- $$\mathsf{Cof}_{\mathrm{DK}}={}^\perp(\mathsf{Fib}_{\mathrm{DK}}\cap\mathsf{Weq}_{\mathrm{DK}})$$.

并且这个Quillen模型结构是由 $$\mathcal{I}_{\mathrm{DK}},\mathcal{J}_{\mathrm{DK}}$$ 余纤维生成的.

[^heqfibration]: 这是我模仿isofibration的生造词. 函子 $$F:\mathcal{C\to D}$$ 称为isofibration, 如果对任意 $$X\in\mathcal{C}$$ 和 $$\mathcal{D}$$ 中任意同构 $$f':FX\to Y'$$, 都存在 $$Y\in\mathcal{C}$$ 和同构 $$f:X\to Y$$ 使得 $$Ff=f'$$. 把isofibration定义中的同构改成同伦等价, 就得到了heqfibration的定义, 这里前缀“heq”是homotopy equivalence的简写.

**[证明策略]** 我们将运用Mark Hovey《Model Categories》定理2.1.19. 具体地, 我们将证明:

- $$\mathsf{Weq}$$ 具有二推三性质, 且关于收缩封闭.
  - 其实这是显然的, 请读者自行证明.
- $$\mathcal{I}_{\mathrm{DK}},\mathcal{J}_{\mathrm{DK}}$$ 的定义域都是 $$\mathsf{dgCat}$$ 中的小对象.
  - 这也很简单, 因为这些定义域都是对象个数有限, 且态射空间都是有限生成自由模的dg范畴.
- $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{inj}=\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{DK}}$$.
- $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{cell}\subseteq\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{cof}\cap\mathsf{Weq}_{\mathrm{DK}}$$.

# Kontsevich的dg范畴 $$\mathcal{K}$$

## 同伦等价的刻画 {#characterization-of-homotopy-equivalences}

- 为了说明dg范畴 $$\mathcal{K}$$ 是一个很自然的对象, 我们给出如下

**[引理]** 在dg范畴 $$\mathcal{A}$$ 中, 设 $$f:X\to Y$$ 是同伦等价, $$g:Y\to X$$ 是其同伦逆. 则存在 $$h_X\in\mathcal{A}(X,X)^{-1}$$, $$h_Y\in\mathcal{A}(Y,Y)^{-1}$$ 和 $$\gamma\in\mathcal{A}(X,Y)^{-2}$$ 使得 $$d(h_X)=g\circ f-\id_X$$, $$d(h_Y)=f\circ g-\id_Y$$, $$d(\gamma)=h_Y\circ f-f\circ h_X$$. 从而存在函子 $$H:\mathcal{K}\to\mathcal{A}$$ 使得 $$H\alpha=f$$, $$H\beta=g$$.

**[证明]** 根据同伦等价的定义, 显然存在 $$h'_X\in\mathcal{A}(X,X)^{-1}$$ 和 $$h_Y\in\mathcal{A}(Y,Y)^{-1}$$ 使得 $$d(h'_X)=g\circ f-\id_X$$, $$d(h_Y)=f\circ g-\id_Y$$. 因为 $$f$$ 是同伦等价, 所以 $$f\circ-:\mathcal{A}(X,X)\to\mathcal{A}(X,Y)$$ 是一个链同伦等价, 从而是拟同构. 直接计算可验证 $$h_Y\circ f-f\circ h'_X\in\mathrm{Z}^{-1}\mathcal{A}(X,Y)$$, 所以存在 $$h''\in\mathrm{Z}^{-1}\mathcal{A}(X,X)^{-1}$$ 和 $$\gamma\in\mathcal{A}(X,Y)^{-2}$$ 使得 $$h_Y\circ f-f\circ h'_X=f\circ h''+d(\gamma)$$. 令 $$h_X=h'_X+h''$$ 则符合题意. **[证毕]**

## 万有同伦等价 {#universal-homotopy-equivalence}

- 下面这个引理给出了 $$\mathcal{K}$$ 的一个刻画. 我们说 $$\mathcal{K}$$ 记录了某种“万有同伦等价”.

**[Kontsevich引理]** 对任意小dg范畴 $$\mathcal{C}$$, 我们有双射 $$\mathsf{dgCat}(\mathcal{K},\mathcal{C})\xrightarrow{\sim}\left\{(f,c)\,\bigg\vert\,\begin{aligned}&f\text{ 是 }\mathcal{C}\text{ 中的一个 }0\text{-次闭态射},\\&c\text{ 是 }\Cone(\widehat{f})\text{ 的一个收缩同伦}\end{aligned}\right\}$$ (这里的 $$f$$ 必是同伦等价).

**[证明]** 设 $$F:\mathcal{K}\to\mathcal{C}$$ 为一个dg函子, 记 $$F(1)=x,F(2)=y$$. 因为 $$\alpha:1\to2$$  是闭态射, 所以 $$f=F\alpha:x\to y$$ 也是 $$0$$-次闭态射, 从而 $$\widehat f:\widehat x\to\widehat y$$ 也是 $$0$$-次闭态射. 映射锥 $$\Cone(\widehat f)=\left(\widehat{x}[1]\oplus\widehat{y},\begin{pmatrix}-d_{\widehat{x}}&0\\\widehat{f}&d_{\widehat{y}}\end{pmatrix}\right)$$ 的收缩同伦, 可以写成一个矩阵 $$c=\begin{pmatrix}\widehat{s_{11}}&\widehat{s_{12}}\\\widehat{s_{21}}&\widehat{s_{22}}\end{pmatrix}$$, 其中 $$s_{11}\in\mathcal{A}(x,x)^{-1}$$, $$s_{12}\in\mathcal{A}(y,x)^0$$, $$s_{21}\in\mathcal{A}(x,y)^{-2}$$, $$s_{22}\in\mathcal{A}(y,y)^{-1}$$, 使得

$$
\begin{pmatrix}-d_{x}&0\\f&d_{y}\end{pmatrix}\begin{pmatrix}{s_{11}}&{s_{12}}\\{s_{21}}&{s_{22}}\end{pmatrix}-(-1)^{-1}\begin{pmatrix}{s_{11}}&{s_{12}}\\{s_{21}}&{s_{22}}\end{pmatrix}\begin{pmatrix}-d_{x}&0\\f&d_{y}\end{pmatrix}=\begin{pmatrix}\id_{x}&0\\0&\id_{ y}\end{pmatrix}.
$$

稍作计算, 可得上式等价于 $$d(s_{12})=0$$, $$d(s_{11})=s_{12}\circ f-\id_x$$, $$d(s_{22})=\id_y-f\circ s_{12}$$, $$d(s_{21})=-s_{22}\circ f-f\circ s_{11}$$. 于是映射 $$F\mapsto\left(F\alpha,\begin{pmatrix}Fh_1&F\beta\\F\gamma&Fh_2\end{pmatrix}^{\wedge}\right)$$ 就是所求的双射. **[证毕]**

## 消灭映射锥 {#contracting-mapping-cones}

- 从一个dg范畴 $$\mathcal{A}$$ 和其中一个对象 $$x\in\mathcal{A}$$ 出发, 我们给出如下这个重要构造. 此构造是受到上述引理启发的, 它与 $$\sigma:\Bbbk\to\mathcal{K}$$ 的推出密切相关, 后续证明中将要用到.
  - 向 $$\mathcal{A}$$ 添加一个新的对象 $$y$$ 和一个态射 $$f:x\to y$$, 使得 $$\vert f\vert =0$$, $$d(f)=0$$. 所得的dg范畴记为 $$\mathcal{A}_1$$.
  - 在 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}_1$$ 中, 考虑全体可表模 $$\widehat{x'}$$ ($$x'\in\mathcal{A}_1$$) 连同映射锥 $$\Cone(\widehat f)$$ 构成的dg全子范畴 $$\mathcal{A}_2$$.
  - 向 $$\mathcal{A}_2$$ 自由地添加 $$\Cone(\widehat f)$$ 的一个收缩同伦 $$c$$ (即 $$\vert c\vert =-1$$, $$d(c)=\id_{\Cone(\widehat f)}$$), 得到dg范畴 $$\mathcal{A}_3$$.
  - 我们有典范的dg函子 $$\mathcal{A}_1\xrightarrow{\Upsilon}\mathcal{A}_2\to\mathcal{A}_3$$. 将这个复合函子的像对象构成的dg全子范畴记为 $$\mathcal{A}_4$$.

  总体来说, 就是新建一个映射锥并杀掉它.

**[引理]** 考虑推出图

$$
\begin{CD}\Bbbk @>{1\mapsto x}>> \mathcal{A}\\@V{\sigma}VV @VV{F}V\\\mathcal{K} @>G'>> \mathcal{B}.\end{CD}
$$

则 $$\mathcal{A}_4$$ 与 $$\mathcal{B}$$ 是dg同构的.

**[证明]** 参见Gonçalo Tabuada《Noncommutative Motives》Proposition 1.21的证明. 下面给出一个比较通俗但不失严谨性的解释.

根据dg范畴余极限的刻画, $$\mathcal{B}$$ 是按如下方式得到的:
- 先向 $$\mathcal{A}$$ 添加一个新对象 $$y$$;
- 再自由添加5个新态射 $$f\in\mathrm{Z}^0\mathcal{A}_1(x,y)$$, $$g\in\mathrm{Z}^0\mathcal{A}_1(y,x)$$, $$h_x\in\mathcal{A}_1(x,x)^{-1}$$, $$h_y\in\mathcal{A}_1(y,y)^{-1}$$, $$r\in\mathcal{A}_1(x,y)^{-2}$$;
- 最后规定微分 $$d(h_x)=g\circ f-\id_x$$, $$d(h_y)=\id_y-f\circ g$$, $$d(r)=-h_y\circ f-f\circ h_x$$.

另一方面, 我们来刻画 $$\mathcal{A}_4$$. 将 $$\Cone(\widehat{f})=(\widehat{x}[1]\oplus\widehat{y},d_{\Cone(\widehat{f})})$$ 的收缩同伦写成矩阵 $$c=\begin{pmatrix}h_x&g\\r&h_y\end{pmatrix}^\wedge$$, 其中 $$g\in\mathcal{A}_1(y,x)^{0}$$, $$h_x\in\mathcal{A}_1(x,x)^{-1}$$, $$h_y\in\mathcal{A}_1(y,y)^{-1}$$, $$r\in\mathcal{A}_1(x,y)^{-2}$$ (参见[Kontsevich引理](#universal-homotopy-equivalence)的证明). 作为分次范畴, $$\mathcal{A}_3$$ 是向 $$\mathcal{A}_2$$ 自由添加态射 $$c$$ 得到的, 所以作为分次范畴, $$\mathcal{A}_4$$ 是向 $$\mathcal{A}_1$$ 自由添加 $$c$$ 的矩阵分量 $$g,h_x,h_y,r$$ 得到的. 因此由分次范畴余极限的刻画, $$\mathcal{A}_4$$ 与 $$\mathcal{B}$$ 是分次同构的. 而直接计算表明, $$d(c)=\id_{\Cone(\widehat{f})}$$ 等价于 $$d(g)=0$$, $$d(h_x)=g\circ f-\id_x$$, $$d(h_y)=\id_y-f\circ g$$, $$d(r)=-h_y\circ f-f\circ h_x$$, 所以 $$\mathcal{A}_4$$ 与 $$\mathcal{B}$$ 具有相同的刻画, 从而二者是dg同构的.

# 证明

## $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}$$ 的刻画 {#dk-j-inj}

**[引理]** $$\mathsf{Fib}_{\mathrm{DK}}=\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}$$.

**[证明]** 回顾, $$F\in\mathsf{Fib}_{\mathrm{DK}}$$ 当且仅当 $$F$$ 是全函子, 且 $$F$$ 是heqfibration. 证明分三步.

**<u>第一步:</u>** $$F$$ 是全函子, 当且仅当 $$F$$ 关于全体 $$\rho_n:\Bbbk\oplus\Bbbk\to\mathcal{D}^n$$ 具有右提升性质. 确实, 在dg函子的交换图表

$$
\begin{CD}
	\Bbbk\oplus\Bbbk @>>> \mathcal{A}\\
	@V{\rho_n}VV @VV{F}V\\
	\mathcal{D}^{n} @>>> \mathcal{B}
\end{CD}
$$

中, 上面的水平箭头确定了两个对象 $$x,y\in\mathcal{A}$$, 下面的箭头确定了 $$\mathcal{B}$$ 中的一个 $$(-n)$$-次态射 $$g:Fx\to Fy$$. 则存在一个提升 $$\mathcal{D}^n\to\mathcal{A}$$, 当且仅当存在一个 $$(-n)$$-次态射 $$f:x\to y$$ 使得 $$Ff=g$$.

**<u>第二步:</u>** 若 $$F$$ 关于 $$\sigma:\Bbbk\to\mathcal{K}$$ 具有右提升性质, 则 $$F$$ 是heqfibration. 给定 $$\mathcal{B}$$ 中的一个同伦等价 $$f':FX\to Y'$$ ($$X\in\mathcal{A}$$), 根据[同伦等价的刻画](#characterization-of-homotopy-equivalences), 存在一个函子 $$H':\mathcal{K}\to\mathcal{B}$$ 使得 $$H'\alpha=f'$$. 定义函子 $$\Bbbk\to\mathcal{A}$$, 将对象 $$1$$ 映为 $$X$$. 则我们得到dg函子的交换图表

$$
\begin{CD}
	\Bbbk @>>> \mathcal{A}\\
	@V{\sigma}VV @VV{F}V\\
	\mathcal{K} @>>{H'}> \mathcal{B}
\end{CD}
$$

由假定, 存在一个提升 $$H:\mathcal{K}\to\mathcal{A}$$. 则 $$f=H\alpha:X\to Y$$ 是一个同伦等价, 且 $$Ff=f'$$ 符合题意.

**<u>第三步:</u>** 若 $$F$$ 是纤维化, 则 $$F$$ 关于 $$\sigma$$ 具有右提升性质. Kontsevich引理表明, 给定上面那个交换图表, 等价于给定一个对象 $$x\in\mathcal{A}$$, 一个 $$0$$-次闭态射 $$f':Fx\to Y'$$ 和 $$\Cone(\widehat{f'})$$ 的一个收缩 $$c'$$. 由于 $$F$$ 是heqfibration, 所以存在 $$0$$-次闭态射 $$f:x\to y$$ 使得 $$Ff=f'$$. 因为 $$f$$ 是同伦等价, 所以 $$\Cone(\widehat f)$$ 是可缩对象.

$$F:\mathcal{A\to B}$$ 诱导了dg函子 $$F_!:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$, 从而 $$F_!:\Cone(\widehat f)\mapsto\Cone(\widehat{f'})$$. 实际上 $$F_!$$ 诱导的dg代数同态 $$\op{End}_{\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}}(\Cone(\widehat f))\to\op{End}_{\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}}(\Cone(\widehat{f'}))$$ 是满的拟同构, 因为

- $$F$$ 是全函子, 而 $$\Cone(\widehat f),\Cone(\widehat{f'})$$ 的自同态可写成矩阵的形式 (见Kontsevich引理的证明), 这证明了上述同态是满的;
- $$\Cone(\widehat f),\Cone(\widehat{f'})$$ 都是可缩的, 因此自同态dg代数是零调的, 这证明了上述同态是拟同构.

因此, 我们可以将 $$c'$$ 提升为 $$\Cone(\widehat f)$$ 的一个收缩 $$c$$. 于是 $$(f,c)$$ 给出了一个dg函子 $$H:\mathcal{K\to A}$$, 它就是我们所求的一个提升. **[证毕]**

## 证明 $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{inj}$$ $$=$$ $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{DK}}$$ {#dk-i-inj}

- 设 $$\mathsf{Surj}$$ 为如下dg函子 $$F:\mathcal{A\to B}$$ 构成的类:
  - 在对象上, $$F:\op{Obj}(\mathcal{A})\to\op{Obj}(\mathcal{B})$$ 是满射;
  - 在态射上, $$\mathcal{A}(x,y)\to\mathcal{B}(Fx,Fy)$$ 是满的拟同构, $$\forall x,y\in\mathcal{A}$$.

**[引理]** $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{inj}=\mathsf{Surj}=\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{DK}}$$.

**[证明]** 分为两步.

**<u>第一步:</u>** $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{inj}=\mathsf{Surj}$$. 实际上, $$F$$ 在对象上是满的, 等价于 $$F$$ 关于 $$\varnothing\to\Bbbk$$ 具有右提升性质. 而根据基本的同调代数, $$F$$ 在态射上是满的拟同构, 等价于 $$F$$ 关于全体 $$\iota_n:\mathcal{S}^n\to\mathcal{D}^{n+1}$$ 均具有右提升性质.

**<u>第二步:</u>** $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{DK}}=\mathsf{Surj}$$. 考虑函子 $$F:\mathcal{A\to B}$$. 一方面, 若 $$F\in\mathsf{Surj}$$, 则显然 $$F$$ 是拟等价, 也是heqfibration. 另一方面, 若 $$F\in\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{DK}}$$, 则在态射上, 由 $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}=\mathsf{Fib}_{\mathrm{DK}}$$ 的刻画可知 $$F$$ 总是全的, 再由 $$\mathsf{Weq}_{\mathrm{DK}}$$ 的定义可知 $$F$$ 在态射复形上是满的拟同构. 而在对象上, 我们知道 $$F$$ 作为一个本质满的heqfibration, 一定诱导对象类的满射. **[证毕]**

## 证明 $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{cell}$$ $$\subseteq$$ $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{cof}\cap\mathsf{Weq}_{\mathrm{DK}}$$ {#dk-j-cell}

**[引理]** $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{cell}\subseteq\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{cof}$$.

**[证明]** 因为 $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{cof}$$ 关于推出和超限复合封闭, 所以只需证明 $$\mathcal{J}_{\mathrm{DK}}\subseteq\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{cof}$$, 为此只需证明 $$\mathcal{J}_{\mathrm{DK}}$$ 关于 $$\mathcal{I}_{\mathrm{DK}}\text{-}\mathrm{inj}=\mathsf{Surj}$$ 具有左提升性质. 但我们已经证明了 $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{inj}\cap\mathsf{Weq}_{\mathrm{DK}}=\mathsf{Surj}$$. **[证毕]**

**[引理]** $$\mathcal{J}_{\mathrm{DK}}\text{-}\mathrm{cell}\subseteq\mathsf{Weq}_{\mathrm{DK}}$$.

**[证明]** 首先注意到 $$\mathsf{Weq}_{\mathrm{DK}}$$ 关于超限复合封闭, 这是因为 $$\mathrm{H}^\bullet:\mathsf{dgCat}\to\mathsf{grCat}$$ 与超限复合可交换. 所以我们只需证明 $$\mathcal{J}_{\mathrm{DK}}$$ 中函子的推出仍是拟等价. 于是我们分别讨论下面两个推出图:

$$
\begin{CD}
	\Bbbk\oplus\Bbbk @>G>> \mathcal{A}	@.@.@.	\Bbbk @>G>> \mathcal{A}	\\
	@V{\rho_n}VV @VV{F}V				@.@.	@V{\sigma}VV @VV{F}V\\
	\mathcal{D}^{n} @>{G'}>> \mathcal{B}@.@.@.	\mathcal{K} @>{G'}>> \mathcal{B}
\end{CD}
$$

- 对于左图, 函子 $$G$$ 给出了两个对象 $$x,y\in\mathcal{A}$$. 根据 $$\mathsf{dgCat}$$ 中余极限的刻画, $$\mathcal{B}$$ 是对 $$\mathcal{A}$$ 自由添加两个态射 $$f:x\to y,df:x\to y$$ 得到的, 其中 $$\vert f\vert =-n$$, $$d(f)=df$$. 从而 $$\mathcal{B}$$ 的对象不变, 而态射有如下的描述. 记 $$D^n=\mathcal{D}^n(1,2)$$, 则对任意 $$x',y'\in\mathcal{B}$$, 我们有 $$\mathcal{B}(x',y')=\displaystyle\bigoplus_{m\geq0}\mathcal{B}^{(m)}(x',y')$$, 其中 $$\mathcal{B}^{(0)}(x',y')=\mathcal{A}(x',y')$$, 而当 $$m\geq1$$ 时

  $$
  \mathcal{B}^{(m)}(x',y')=\underbrace{\mathcal{A}(y,y')\otimes D^n\otimes\mathcal{A}(y,x)\otimes D^n\otimes\cdots\otimes D^n\otimes\mathcal{A}(y,x)\otimes D^n\otimes\mathcal{A}(x',x)}_{m\text{ 份 }D^n}.
  $$

  注意每个 $$\mathcal{B}^{(m)}(x',y')$$ 都是dg $$\Bbbk$$-模. 因为 $$D^n$$ 是可缩的, 所以 $$m\geq1$$ 对应的直和项都是可缩的, 因此 $$\mathcal{A}(x',y')\to\mathcal{B}(x',y')$$ 是拟同构. 从而 $$F$$ 是拟等价.

- 对于右图, 我们利用[之前的构造](#contracting-mapping-cones)得到 $$\mathcal{B}\cong\mathcal{A}_4$$. 容易看出 $$\mathcal{A}_4$$ 中新增的对象 $$y$$ 与 $$x=G(1)$$ 是同伦等价的, 因此 $$\mathrm{H}^0F$$ 是本质满的. 要证明 $$F$$ 是拟全忠实的, 我们任取 $$x',y'\in\mathcal{A}$$, 得到 $$\mathcal{B}(Fx',Fy')\cong\mathcal{A}_3(\widehat{x'},\widehat{y'})$$. 因为 $$\mathcal{A}_3$$ 是对 $$\mathcal{A}_2$$ 自由添加收缩同伦 $$c$$ 得到的, 因此 $$\mathcal{A}_3$$ 的态射集有如下描述: $$\displaystyle\mathcal{A}_3(\widehat{x'},\widehat{y'})=\bigoplus_{m\geq0}\mathcal{A}_3^{(m)}(\widehat{x'},\widehat{y'})$$, 其中 $$\mathcal{A}_3^{(0)}(\widehat{x'},\widehat{y'})=\mathcal{A}_2(\widehat{x'},\widehat{y'})$$, 而当 $$m\geq1$$ 时

  $$
  \mathcal{A}_3^{(m)}(\widehat{x'},\widehat{y'})=
  \underbrace{\mathcal{A}_2(\Cone(\widehat f),\widehat{y'})\otimes\Bbbk c\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes\Bbbk c\otimes\cdots\otimes\Bbbk c\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes\Bbbk c\otimes\mathcal{A}_2(\widehat{x'},\Cone(\widehat f))}_{m\text{ 份 }\Bbbk c}.
  $$

  此处 $$\mathcal{A}_3^{(m)}(\widehat{x'},\widehat{y'})$$ 并非dg $$\Bbbk$$-模, 因为 $$d(c)=\id_{\Cone(\widehat f)}$$ 而非 $$=0$$. 但不难验证 $$\{\bigoplus_{l\geq0}^m\mathcal{A}_3^{(l)}(\widehat{x'},\widehat{y'})\}_{m\geq0}$$ 形成了 $$\displaystyle\mathcal{A}_3(\widehat{x'},\widehat{y'})$$ 作为dg $$\Bbbk$$-模的过滤, 而且若记 $$S^1=\mathcal{S}^1(1,2)$$, 则该过滤的第 $$m$$ ($$m\geq1$$) 次子商为

  $$
  \underbrace{\mathcal{A}_2(\Cone(\widehat f),\widehat{y'})\otimes S^1\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes S^1\otimes\cdots\otimes S^1\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes S^1\otimes\mathcal{A}_2(\widehat{x'},\Cone(\widehat f))}_{m\text{ 份 }S^1}.
  $$

  注意到最右边的张量分量 $$\mathcal{A}_2(\widehat{x'},\Cone(\widehat f))$$ 同构于 $$\Cone(\mathcal{A}_2(\widehat{x'},\widehat f))$$. 因为 $$y$$ 是向 $$\mathcal{A}$$ 新增的对象, $$f:x\to y$$ 是自由新增的态射, 所以 $$\mathcal{A}_1(x',f):\mathcal{A}_1(x',x)\to\mathcal{A}_1(x',y)$$ 实际上是同构. 从而 $$\mathcal{A}_2(\widehat{x'},\widehat f)$$ 是同构, $$\Cone(\mathcal{A}_2(\widehat{x'},\widehat f))$$ 是可缩的, 因此上述第 $$m$$ ($$m\geq1$$) 次子商也是可缩的. 因此我们有拟同构 $$\mathcal{A}(x',y')$$ $$\cong$$ $$\mathcal{A}_1(x',y')$$ $$\cong$$ $$\mathcal{A}_2(\widehat{x'},\widehat{y'})$$ $$\to$$ $$\mathcal{A}_3(\widehat{x'},\widehat{y'})$$ $$\cong$$ $$\mathcal{B}(Fx',Fy')$$. **[证毕]**

至此, [Dwyer–Kan模型结构定理](#dwyer-kan-theorem)证毕.

# 同伦范畴 $$\mathsf{Hqe}$$

- 我们记 $$\mathsf{Hqe}=\mathsf{dgCat}[\text{q.e.}^{-1}]$$ 为 $$\mathsf{dgCat}$$ 关于Dwyer–Kan模型结构的同伦范畴, 其中 $$\text{q.e.}$$ 是全体拟等价dg函子构成的态射类.
- $$\mathsf{Hqe}$$ 中态射的描述. 对任意dg范畴 $$\mathcal{A},\mathcal{B}$$:
  - 根据一般的Gabriel–Zisman局部化理论, $$\mathsf{Hqe}(\mathcal{A},\mathcal{B})$$ 中态射具有一个“之字形”代表元 $$\mathcal{A}\leftarrow\bullet\rightarrow\bullet\leftarrow\bullet\rightarrow\cdots\leftarrow\bullet\rightarrow\mathcal{B}$$, 其中所有的 $$\leftarrow$$ 都是拟等价.
  - 因为 $$\mathsf{dgCat}$$ 中任何对象都是纤维对象, 所以 $$\mathsf{Hqe}(\mathcal{A},\mathcal{B})$$ 中的态射具有一个“右屋顶”代表元 $$\mathcal{A}\leftarrow\bullet\rightarrow\mathcal{B}$$, 其中的 $$\leftarrow$$ 是拟等价 (但注意, $$\text{q.e.}$$ 并不容许左/右分式演算). 而且这里的 $$\mathcal{A}\leftarrow\bullet$$ 可以取成 $$\mathcal{A}$$ 的余纤维替换.

## 路对象

- 对于dg范畴 $$\mathcal{A}$$, 定义 **[dg态射范畴]** $$\op{Mor}_{\mathrm{dg}}(\mathcal{A})$$:
  - 对象: 全体三元组 $$(A,B,f)$$, 其中 $$A,B\in\mathcal{A}$$ 是两个对象, $$f:A\to B$$ 是一个 $$0$$-次闭态射.
  - 态射: $$\Hom_{\op{Mor}_{\mathrm{dg}}(\mathcal{A})}((A,B,f),(A',B',f'))^p$$ $$=$$ $$\left\{\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}\mid\alpha\in\mathcal{A}(A,A')^p, \beta\in\mathcal{A}(B,B')^p, h\in\mathcal{A}(A,B')^{p-1}\right\}$$.
  - 微分: $$d\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}=\begin{pmatrix}-d(\alpha)&0\\d(h)+f'\circ\alpha-(-1)^p\beta\circ f&d(\beta)\end{pmatrix}$$, 其中 $$p$$ 是次数.
  - 复合: 由矩阵乘法给出.
- 我们定义三个典范dg函子.
  - 函子 $$s:\mathcal{A}\to\op{Mor}_{\mathrm{dg}}(\mathcal{A})$$ 定义为:
    - 在对象上, $$A\mapsto(A,A,\id_A)$$;
    - 在态射上, 将 $$f:A\to B$$ 映为 $$\begin{pmatrix}f&0\\0&f\end{pmatrix}$$.
  - 函子 $$p_0:\op{Mor}_{\mathrm{dg}}(\mathcal{A})\to\mathcal{A}$$ 定义为:
    - 在对象上, $$(A,B,f)\mapsto A$$;
    - 在态射上, 将 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}$$ 映为 $$\alpha$$.
  - 函子 $$p_1:\op{Mor}_{\mathrm{dg}}(\mathcal{A})\to\mathcal{A}$$ 定义为:
    - 在对象上, $$(A,B,f)\mapsto B$$;
    - 在态射上, 将 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}$$ 映为 $$\beta$$.
- 容易验证$$\xymatrix{\mathcal{A}\ar[r]^-s_-{\sim} & \op{Mor}_{\mathrm{dg}}(\mathcal{A})\ar[r]^-{(p_0,p_1)} & \mathcal{A}\times\mathcal{A}}$$给出了 $$\mathcal{A}$$ 的一个路对象.

**[引理]** 设 $$\alpha:F\Rightarrow G:\mathcal{A}\to\mathcal{B}$$ 是dg函子 $$F,G$$ 之间的一个 **[自然同伦等价]**, 即 $$\alpha$$ 是一个dg自然变换且态射 $$\alpha_A:FA\to GA$$ ($$A\in\mathcal{A}$$) 都是同伦等价. 则 $$F\sim_rG$$. 进一步, 若 $$\mathcal{A}$$ 是余纤维对象, 则 $$F\sim G$$.

**[证明]** $$\alpha$$ 给出了一个dg函子 $$H:\mathcal{A}\to\op{Mor}_{\mathrm{dg}}(\mathcal{B})$$, 使得

- 在对象上, 将对象 $$A$$ 映为 $$\alpha_A:FA\to GA$$;
- 在态射上, 将齐次态射 $$f:A\to B$$ 映为 $$\begin{pmatrix}Ff&0\\0&Gf\end{pmatrix}$$.

不难验证 $$p_0\circ H=F$$, $$p_1\circ H=G$$, 因此 $$H$$ 给出了一个右同伦 $$F\sim_rG$$. **[证毕]**

## 余纤维替换 {#cofibrant-replacement}

- 一个dg范畴 $$\mathcal{A}$$ 称为 **[半自由dg范畴]**, 如果:
  - 存在一个dg箭图 $$(Q,d)$$ 使得有dg同构 $$\mathcal{A}\cong\op{dgPath}(Q,d)$$.
  - 存在箭向集 $$Q_1$$ 的一个穷竭过滤 $$\varnothing=Q_1^{(0)}\subseteq Q_1^{(1)}\subseteq Q_1^{(2)}\subseteq\cdots$$, 使得对任意 $$\alpha\in Q_1^{(n)}$$, 微分 $$d(Q_1^{(n)})$$ 落在 $$\op{grPath}(Q_0,Q_1^{(n-1)})$$ 的态射集中.
  
  注: 半自由dg范畴关于dg等价不封闭.
- 如下几个命题几乎是显然的.
  - 一个dg范畴 $$\mathcal{A}$$ 是半自由dg范畴, 当且仅当 $$\varnothing\to\mathcal{A}$$ 属于 $$\mathcal{I}\text{-}\mathrm{cell}$$. **[证明提示]** 搞清楚关于 $$\varnothing\to\Bbbk$$ 和 $$\mathcal{S}^n\to\mathcal{D}^{n+1}$$ 做推出分别会有什么效果即可.
  - 一个dg范畴 $$\mathcal{A}$$ 是 $$\mathsf{dgCat}$$ 中的余纤维对象, 当且仅当 $$\mathcal{A}$$ 是某个半自由dg范畴的收缩. **[证明提示]** 这是模型范畴理论一般结论的推论.
  - 对任意dg范畴 $$\mathcal{A}$$, 存在一个半自由dg范畴 $$\mathcal{C}$$ 和一个拟等价 $$\mathcal{C}\to\mathcal{A}$$. 我们称之为 $$\mathcal{A}$$ 的 **[半自由分解]**. 它是 $$\mathcal{A}$$ 的一个余纤维替换.
- 常用事实: 设 $$\mathcal{A}$$ 是半自由dg范畴, 则 $$\mathcal{A}$$ 的每个态射复形 $$X=\mathcal{A}(x,y)$$ ($$x,y\in\mathcal{A}$$) 都是半自由dg $$\Bbbk$$-模. **[证明]** 根据半自由dg范畴的定义, 存在dg箭图 $$(Q,d)$$ 和箭向集 $$Q_1$$ 的穷竭过滤 $$\varnothing=Q_1^{(0)}\subseteq Q_1^{(1)}\subseteq Q_1^{(2)}\subseteq\cdots\subseteq Q_1$$, 使得 $$Q_1^{(n)}$$ 中箭向的微分总能写成 $$Q_1^{(n-1)}$$ 中道路的线性组合. 于是我们可以递归地在 $$Q$$ 的全体道路上定义一个“层级”函数 $$\ell:\{\text{全体道路}\}\to\mathbb{N}$$, 使得:
  - 对于一个道路 $$p=\alpha_n\cdots\alpha_1$$, 有 $$\ell(p)=\sum\ell(\alpha_i)$$; 约定常值道路的“层级”为 $$0$$. 
  - 对于箭向 $$\alpha\in Q_1^{(1)}$$, 规定 $$\ell(\alpha)=1$$;
  - 任意箭向 $$\alpha\in Q_1$$ 的微分 $$d(\alpha)$$ 都能写成比它层级低的道路的线性组合.

  据此不难验证: 任何道路 $$p$$ 的微分 $$d(p)$$ 都是比它层级更低的道路的线性组合. 回到态射复形 $$X$$, 它作为分次 $$\Bbbk$$-模是显然自由的, 一组基是 $$Q$$ 中全体道路 $$x\leadsto y$$. 我们用道路的层级给出 $$X$$ 的一个穷竭过滤 $$\{F_iX\}_{i\geq0}$$, 使得 $$F_iX$$ 是由那些层级不超过 $$i$$ 的道路所生成的dg子模. 由此立即可见 $$X$$ 是半自由复形. **[证毕]**


# $$\mathsf{Hqe}$$ 的内部Hom函子

## 拟函子

- 符号约定: 给定dg范畴 $$\mathcal{A}$$. 
  - 记 $$\underline{\mathcal{A}}$$ 为 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中由全体可表模 $$\widehat A$$ ($$A\in\mathcal{A}$$) 构成的全子范畴.
  - 记 $$\mathbb{Z}\underline{\mathcal{A}}$$ 为 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中由全体可表模的平移 $$\widehat A[n]$$ ($$A\in\mathcal{A}$$, $$n\in\mathbb{Z}$$) 构成的全子范畴.
- 一个 $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$X$$ 称为一个 **[拟函子]**, 如果它满足下列等价条件之一:
  - $$-\otimes_{\mathcal{A}}^{\mathbf{L}}X:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 诱导了函子 $$\underline{\mathcal{A}}\to\underline{\mathcal{B}}$$.
  - 对任意 $$A\in\mathcal{A}$$, 右 $$\mathcal{B}$$-模 $$X(A,-)$$ 是 **[拟可表的]**, 即 $$X(A,-)$$ 拟同构于一个可表模 $$\widehat B$$ ($$B\in\mathcal{B}$$). (提示: $$X(A,-)\cong\widehat A\otimes_{\mathcal{A}}X$$.) 我们称这样的 $$X$$ 是 **[右拟可表的]**.
- 例: 设 $$F:\mathcal{A}\to\mathcal{B}$$ 是一个dg函子. 定义 $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$X$$ 使得 $$X(A,B)=F_!(\widehat A)(B)=\mathcal{B}(B,FA)$$. 则 $$\widehat A\otimes_{\mathcal{A}}X\cong X(A,-)=\widehat{FA}$$, 可见 $$X$$ 是一个拟函子. 所以我们说: 拟函子是dg函子的推广.
- 一个拟函子 $$_\mathcal{A}X_\mathcal{B}$$ 称为一个 **[拟等价]**, 如果它满足下列等价条件之一:
  - $$-\otimes_{\mathcal{A}}^{\mathbf{L}}X:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 是范畴等价, 且诱导了等价 $$\underline{\mathcal{A}}\to\underline{\mathcal{B}}$$.
  - $$-\otimes_{\mathcal{A}}^{\mathbf{L}}X$$ 诱导了范畴等价 $$\underline{\mathcal{A}}\to\underline{\mathcal{B}}$$ 和 $$\mathbb{Z}\underline{\mathcal{A}}\to\mathbb{Z}\underline{\mathcal{B}}$$.
- 例: dg函子 $$F:\mathcal{A}\to\mathcal{B}$$ 是拟等价, 当且仅当它对应的拟函子 $$X$$ 是上述意义上的拟等价.

