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

从一个dg范畴 $$\mathcal{A}$$ 和其中一个对象 $$x\in\mathcal{A}$$ 出发, 我们给出如下这个重要构造. 此构造是受到上述引理启发的, 它与 $$\sigma:\Bbbk\to\mathcal{K}$$ 的推出密切相关, 后续证明中将要用到.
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

$$F:\mathcal{A\to B}$$ 诱导了dg函子 $$F_!:\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$, 从而 $$F_!:\Cone(\widehat f)\mapsto\Cone(\widehat{f'})$$. 实际上 $$F_!$$ 诱导的dg代数同态 $$\scEnd_{\mathcal{A}}(\Cone(\widehat f))\to\scEnd_{\mathcal{B}}(\Cone(\widehat{f'}))$$ 是满的拟同构, 因为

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
  \begin{align*}
    \mathcal{A}_3^{(m)}(\widehat{x'},\widehat{y'})
    =&~\mathcal{A}_2(\Cone(\widehat f),\widehat{y'})\otimes\Bbbk c\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes\Bbbk c\otimes\cdots\\
    &~\otimes\Bbbk c\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes\Bbbk c\otimes\mathcal{A}_2(\widehat{x'},\Cone(\widehat f)).\tag{$m$ 个 $\Bbbk c$}
  \end{align*}
  $$

  此处 $$\mathcal{A}_3^{(m)}(\widehat{x'},\widehat{y'})$$ 并非dg $$\Bbbk$$-模, 因为 $$d(c)=\id_{\Cone(\widehat f)}$$ 而非 $$=0$$. 但不难验证 $$\{\bigoplus_{l\geq0}^m\mathcal{A}_3^{(l)}(\widehat{x'},\widehat{y'})\}_{m\geq0}$$ 形成了 $$\displaystyle\mathcal{A}_3(\widehat{x'},\widehat{y'})$$ 作为dg $$\Bbbk$$-模的过滤, 而且若记 $$S^1=\mathcal{S}^1(1,2)$$, 则该过滤的第 $$m$$ ($$m\geq1$$) 次子商为

  $$
  \begin{align*}
    &~\mathcal{A}_2(\Cone(\widehat f),\widehat{y'})\otimes S^1\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes S^1\otimes\cdots\\
    &~\otimes S^1\otimes\mathcal{A}_2(\Cone(\widehat f),\Cone(\widehat f))\otimes S^1\otimes\mathcal{A}_2(\widehat{x'},\Cone(\widehat f))
    \tag{$m$ 个 $S^1$}
  \end{align*}
  $$

  注意到最右边的张量分量 $$\mathcal{A}_2(\widehat{x'},\Cone(\widehat f))$$ 同构于 $$\Cone(\mathcal{A}_2(\widehat{x'},\widehat f))$$. 因为 $$y$$ 是向 $$\mathcal{A}$$ 新增的对象, $$f:x\to y$$ 是自由新增的态射, 所以 $$\mathcal{A}_1(x',f):\mathcal{A}_1(x',x)\to\mathcal{A}_1(x',y)$$ 实际上是同构. 从而 $$\mathcal{A}_2(\widehat{x'},\widehat f)$$ 是同构, $$\Cone(\mathcal{A}_2(\widehat{x'},\widehat f))$$ 是可缩的, 因此上述第 $$m$$ ($$m\geq1$$) 次子商也是可缩的. 因此我们有拟同构 $$\mathcal{A}(x',y')$$ $$\cong$$ $$\mathcal{A}_1(x',y')$$ $$\cong$$ $$\mathcal{A}_2(\widehat{x'},\widehat{y'})$$ $$\to$$ $$\mathcal{A}_3(\widehat{x'},\widehat{y'})$$ $$\cong$$ $$\mathcal{B}(Fx',Fy')$$. **[证毕]**

至此, [Dwyer–Kan模型结构定理](#dwyer-kan-theorem)证毕.

# 同伦范畴 $$\mathsf{Hqe}$$

- 我们记 $$\mathsf{Hqe}=\mathsf{dgCat}[\text{q.e.}^{-1}]$$ 为 $$\mathsf{dgCat}$$ 关于Dwyer–Kan模型结构的同伦范畴, 其中 $$\text{q.e.}$$ 是全体拟等价dg函子构成的态射类.
- $$\mathsf{Hqe}$$ 中态射的描述. 对任意dg范畴 $$\mathcal{A},\mathcal{B}$$:
  - 根据一般的Gabriel–Zisman局部化理论, $$\mathsf{Hqe}(\mathcal{A},\mathcal{B})$$ 中态射具有一个“之字形”代表元 $$\mathcal{A}\leftarrow\bullet\rightarrow\bullet\leftarrow\bullet\rightarrow\cdots\leftarrow\bullet\rightarrow\mathcal{B}$$, 其中所有的 $$\leftarrow$$ 都是拟等价.
  - 因为 $$\mathsf{dgCat}$$ 中任何对象都是纤维对象, 所以 $$\mathsf{Hqe}(\mathcal{A},\mathcal{B})$$ 中的态射具有一个“右屋顶”代表元 $$\mathcal{A}\leftarrow\bullet\rightarrow\mathcal{B}$$, 其中的 $$\leftarrow$$ 是拟等价 (但注意, $$\text{q.e.}$$ 并不容许左/右分式演算). 而且这里的 $$\mathcal{A}\leftarrow\bullet$$ 可以取成 $$\mathcal{A}$$ 的余纤维替换.

## 路对象

- $$\mathsf{dgCat}$$ 有一个函子性的路对象构造. 对于dg范畴 $$\mathcal{A}$$, 定义 $$P\mathcal{A}$$ 为如下dg范畴 (对比[dg态射范畴]({{ 'Notes/dg-categories/pretriangulated-dg-categories/#映射锥对象' | relative_url }}) $$\op{Mor}_{\mathrm{dg}}(\mathcal{A})$$ 的定义):
  - 对象: 全体三元组 $$(A,B,f)$$, 其中 $$A,B\in\mathcal{A}$$ 是两个对象, $$f:A\to B$$ 是一个 $$0$$-次闭态射, 且是同伦等价, 即 $$[f]$$ 是 $$\mathrm{H}^0\mathcal{A}$$ 中的同构.
  - 态射: $$\Hom_{P\mathcal{A}}((A,B,f),(A',B',f'))^p$$ $$=$$ $$\left\{\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}\mid\alpha\in\mathcal{A}(A,A')^p, \beta\in\mathcal{A}(B,B')^p, h\in\mathcal{A}(A,B')^{p-1}\right\}$$.
  - 微分: $$d\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}=\begin{pmatrix}d(\alpha)&0\\ -d(h)+f'\circ\alpha-\beta\circ f&d(\beta)\end{pmatrix}$$, 其中 $$p$$ 是次数.
  - 复合: 设 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix},\begin{pmatrix}\alpha'&0\\h'&\beta'\end{pmatrix}$$ 分别是 $$p,q$$ 次态射, 定义 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}\begin{pmatrix}\alpha'&0\\h'&\beta'\end{pmatrix}=\begin{pmatrix}\alpha\alpha'&0\\h\alpha'+(-1)^p\beta h'&\beta\beta'\end{pmatrix}$$.
- 我们定义三个典范dg函子.
  - 函子 $$s:\mathcal{A}\to P\mathcal{A}$$ 定义为:
    - 在对象上, $$A\mapsto(A,A,\id_A)$$;
    - 在态射上, 将 $$f:A\to B$$ 映为 $$\begin{pmatrix}f&0\\0&f\end{pmatrix}$$.
  - 函子 $$p_0:P\mathcal{A}\to\mathcal{A}$$ 定义为:
    - 在对象上, $$(A,B,f)\mapsto A$$;
    - 在态射上, 将 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}$$ 映为 $$\alpha$$.
  - 函子 $$p_1:P\mathcal{A}\to\mathcal{A}$$ 定义为:
    - 在对象上, $$(A,B,f)\mapsto B$$;
    - 在态射上, 将 $$\begin{pmatrix}\alpha&0\\h&\beta\end{pmatrix}$$ 映为 $$\beta$$.
- 容易验证$$\xymatrix{\mathcal{A}\ar[r]^-s_-{\sim} & P\mathcal{A}\ar[r]^-{(p_0,p_1)} & \mathcal{A}\times\mathcal{A}}$$给出了 $$\mathcal{A}$$ 的一个路对象.

**[引理]** 设 $$\alpha:F\Rightarrow G:\mathcal{A}\to\mathcal{B}$$ 是dg函子 $$F,G$$ 之间的一个 **[自然同伦等价]**, 即 $$\alpha$$ 是一个dg自然变换且态射 $$\alpha_A:FA\to GA$$ ($$A\in\mathcal{A}$$) 都是同伦等价. 则 $$F\sim_rG$$. 进一步, 若 $$\mathcal{A}$$ 是余纤维对象, 则 $$F\sim G$$.

**[证明]** $$\alpha$$ 给出了一个dg函子 $$H:\mathcal{A}\to P\mathcal{B}$$, 使得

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

# $$\mathsf{Hqe}$$ 是闭对称幺半范畴

## 对称幺半结构

- 记号与术语约定:
  - 记 $$Q$$ 为 $$\mathsf{dgCat}$$ 上关于Dwyer–Kan模型结构的余纤维替换函子. 则我们有有典范dg函子 $$q_{\mathcal{A}}:Q(\mathcal{A})\to\mathcal{A}$$, 它们组成了自然变换 $$q:Q\to\id_{\mathsf{dgCat}}$$.
  - dg范畴 $$\mathcal{A}$$ 称为 **[局部余纤维的]**, 如果 $$\mathcal{A}$$ 的每个态射复形都是同伦投射 $$\Bbbk$$-复形. 例如, $$\mathsf{dgCat}$$ 中的任何余纤维对象都是局部余纤维dg范畴. $$\mathsf{dgCat}$$ 中, 全体局部余纤维小dg范畴构成的全子范畴, 记为 $$\mathsf{dgCat}_{\mathrm{lc}}$$ (lc = locally cofibrant).
- 张量积函子 $$-\otimes-:\mathsf{dgCat}\times\mathsf{dgCat}\to\mathsf{dgCat}$$ 在如下意义下保持拟等价:
  - 若 $$\mathcal{A}$$ 是局部余纤维dg范畴, $$F:\mathcal{B}\to\mathcal{B}'$$ 是拟等价, 则 $$\mathcal{A}\otimes F:\mathcal{A}\otimes\mathcal{B}\to\mathcal{A}\otimes\mathcal{B}'$$ 是拟等价. **[证明]** 显然 $$\mathrm{H}^0(\mathcal{A}\otimes F)$$ 是本质满的. 要证明 $$\mathcal{A}\otimes F$$ 是拟全忠实的, 只需注意到如下两个事实: 同伦投射 $$\Bbbk$$-复形都是[同伦平坦](#同伦平坦dg范畴)的; 对任意同伦平坦复形 $$X$$ 和任意拟同构 $$Y\to Z$$, 张量积 $$X\otimes Y\to X\otimes Z$$ 仍是拟同构. **[证毕]**
  - 若 $$F:\mathcal{A}\to\mathcal{A}'$$ 是局部余纤维dg范畴之间的拟等价, $$\mathcal{B}$$ 是任意dg范畴, 则 $$F\otimes\mathcal{B}:\mathcal{A}\otimes\mathcal{B}\to\mathcal{A}'\otimes\mathcal{B}$$ 是拟等价. **[证明]** 显然 $$\mathrm{H}^0(F\otimes\mathcal{B})$$ 是本质满的. 要证明 $$F\otimes\mathcal{B}$$ 是拟全忠实的, 只需注意到如下事实: 对任意同伦平坦复形之间的拟同构 $$X\to Y$$ 和任意复形 $$Z$$, 张量积 $$X\otimes Z\to Y\otimes Z$$ 仍是拟同构. **[证毕]**
  - 但一般来说, $$-\otimes-$$ 不保持任意拟等价.
- 我们定义 **[导出张量积]** $$-\otimes^{\mathbf{L}}-:\mathsf{Hqe}\times\mathsf{Hqe}\to\mathsf{Hqe}$$ 如下. 
  - 我们先在 $$\mathsf{dgCat}$$ 层面定义 $$-\otimes^{\mathbf{L}}-:\mathsf{dgCat}\times\mathsf{dgCat}\to\mathsf{dgCat}$$, 使得 $$\mathcal{A}\otimes^{\mathbf{L}}\mathcal{B}=Q(\mathcal{A})\otimes Q(\mathcal{B})$$.
  - 断言: $$-\otimes^{\mathbf{L}}-$$ 保持拟等价. **[证明]** 通过分别讨论两个分量, 问题简化为证明: 给定dg范畴 $$\mathcal{A},\mathcal{A}',\mathcal{B}$$ 和拟等价 $$F:\mathcal{A}\to\mathcal{A}'$$, 则 $$Q(F)\otimes\id_{Q(\mathcal{B})}$$ 是拟等价. 为此, 只需注意到 $$Q(F):Q(\mathcal{A})\to Q(\mathcal{A}')$$ 是局部余纤维dg范畴之间的拟等价即可, 运用上面 $$-\otimes-$$ 的性质就得出了结论. **[证毕]**
  - 可见 $$-\otimes^{\mathbf{L}}-$$ 能分解通过同伦范畴, 得到导出张量积函子 $$-\otimes^{\mathbf{L}}-:\mathsf{Hqe}\times\mathsf{Hqe}\to\mathsf{Hqe}$$.
- $$(\mathsf{Hqe},\otimes^{\mathbf{L}},\Bbbk)$$ 是对称幺半范畴. 证明如下.
  - 首先, $$\mathsf{dgCat}_{\mathrm{lc}}$$ 关于张量积是封闭的, 因为同伦投射 $$\Bbbk$$-复形关于张量积封闭. 由此可见 $$(\mathsf{dgCat}_{\mathrm{lc}},\otimes,\Bbbk)$$ 是一个对称幺半范畴. 并且, 由张量积函子 $$-\otimes-$$ 对拟等价的保持性可知 $$-\otimes-$$ 保持其中的任意拟等价. 于是局部化给出了幺半范畴 $$(\mathsf{dgCat}_{\mathrm{lc}}[\text{q.e.}^{-1}],\otimes,\Bbbk)$$.
  - 注意到我们有典范函子 $$\op{inc}:\mathsf{dgCat}_{\mathrm{lc}}\to\mathsf{dgCat}$$, $$Q:\mathsf{dgCat}\to\mathsf{dgCat}_{\mathrm{lc}}$$ 和自然变换 $$q:Q\circ\op{inc}\to\id$$, $$q:\op{inc}\circ Q\to\id$$. 显然 $$\op{inc}$$ 和 $$Q$$ 都保持拟等价, 而且两个自然变换 $$q$$ 也都由拟等价构成. 因此局部化给出了一对互为拟逆的范畴等价 $$\op{inc}:\mathsf{dgCat}_{\mathrm{lc}}[\text{q.e.}^{-1}]\to\mathsf{Hqe}:Q$$.
  - 回顾如下一般事实: 设 $$(\mathcal{C},\otimes,\alpha,\mathbf{1},\lambda,\rho)$$ 是一个幺半范畴, $$\mathcal{D}$$ 是一个范畴, 函子 $$F:\mathcal{C}\to\mathcal{D}$$ 和 $$G:\mathcal{D}\to\mathcal{C}$$ 互为拟逆. 选定自然同构 $$\eta:\id_{\mathcal{C}}\to G\circ F$$ 和 $$\varepsilon:F\circ G\to\id_{\mathcal{D}}$$ 使得 $$(F,G,\eta,\varepsilon)$$ 构成伴随等价. 则 $$\mathcal{D}$$ 上存在一个幺半结构 $$(\mathcal{D},\otimes',\alpha',\mathbf{1}',\lambda',\rho')$$, 其中
    - $$X\otimes'Y=F(GX\otimes GY)$$, $$f\otimes'g=F(Gf\otimes Gg)$$;
    - $$\alpha'_{X,Y,Z}:X\otimes'(Y\otimes'Z)\to(X\otimes'Y)\otimes'Z$$ 定义为复合态射
      
      $$
      \xymatrix@C=3cm{
          F(GX\otimes GF(GY\otimes GZ))
          \ar[r]^-{F(GX\otimes\eta^{-1}_{GY\otimes GZ})}\ar[d]_{\alpha'_{X,Y,Z}} &
          F(GX\otimes(GY\otimes GZ))\ar[d]^{F\alpha_{GX,GY,GZ}}\\
          F(GF(GX\otimes GY)\otimes GZ) &
          F((GX\otimes GY)\otimes GZ) \ar[l]^-{F(\eta_{GX\otimes GY}\otimes GZ)}
      }
      $$
      
    - $$\mathbf{1}'=F(\mathbf{1})$$;
    - $$\lambda',\rho'$$ 的定义留作习题.
    
    且若 $$\mathcal{C}$$ 是对称幺半范畴, 则 $$\mathcal{D}$$ 也是对称的.
  - 于是我们将 $$\mathsf{dgCat}_{\mathrm{lc}}[\text{q.e.}^{-1}]$$ 的幺半结构通过等价 $$\op{inc},Q$$ 转移到 $$\mathsf{Hqe}$$ 上, 得到幺半结构 $$(\mathsf{Hqe},\otimes^{\mathbf{L}},\Bbbk)$$:
    - 张量积函子就是导出张量积 $$\mathcal{A}\otimes^{\mathbf{L}}\mathcal{B}=Q(\mathcal{A})\otimes Q(\mathcal{B})$$;
    - 单位对象仍是 $$\Bbbk$$.
- 注: [Toën](https://link.springer.com/article/10.1007/s00222-006-0025-y)将导出张量积定义为 $$\mathcal{A}\otimes^{\mathbf{L}}\mathcal{B}=Q(\mathcal{A})\otimes\mathcal{B}$$. 这样 $$(\mathsf{Hqe},\otimes^{\mathbf{L}},\Bbbk)$$ 也是一个对称幺半范畴. **[证明提示]** 利用 $$q_{\mathcal{B}}:Q(\mathcal{B})\to\mathcal{B}$$ 诱导的自然同构 $$Q(\mathcal{A})\otimes Q(\mathcal{B})\to Q(\mathcal{A})\otimes\mathcal{B}$$, 对结合律限制、对称子、单位限制进行修改即可.

## 拟函子

- 符号约定: 给定dg范畴 $$\mathcal{A}$$.
  - 记 $$\underline{\mathcal{A}}$$ 为 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中由全体可表模 $$\widehat A$$ ($$A\in\mathcal{A}$$) 构成的replete全子范畴.
  - 记 $$\mathbb{Z}\underline{\mathcal{A}}$$ 为 $$\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})$$ 中由全体可表模的平移 $$\widehat A[n]$$ ($$A\in\mathcal{A}$$, $$n\in\mathbb{Z}$$) 构成的replete全子范畴.
- 一个 $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$X$$ 称为一个 **[拟函子]**, 如果它满足下列等价条件之一:
  - $$-\otimes_{\mathcal{A}}^{\mathbf{L}}X:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 诱导了函子 $$\underline{\mathcal{A}}\to\underline{\mathcal{B}}$$.
  - 对任意 $$A\in\mathcal{A}$$, 右 $$\mathcal{B}$$-模 $$X(A,-)$$ 是 **[拟可表的]**, 即 $$X(A,-)$$ 拟同构于一个可表模 $$\widehat B$$ ($$B\in\mathcal{B}$$). (提示: $$X(A,-)\cong\widehat A\otimes_{\mathcal{A}}X$$.) 我们称这样的 $$X$$ 是 **[右拟可表的]**.
- 一个拟函子 $$_\mathcal{A}X_\mathcal{B}$$ 称为一个 **[拟等价]**, 如果它满足下列等价条件之一:
  - $$-\otimes_{\mathcal{A}}^{\mathbf{L}}X:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$ 是范畴等价, 且诱导了等价 $$\underline{\mathcal{A}}\to\underline{\mathcal{B}}$$.
  - $$-\otimes_{\mathcal{A}}^{\mathbf{L}}X$$ 诱导了范畴等价 $$\underline{\mathcal{A}}\to\underline{\mathcal{B}}$$ 和 $$\mathbb{Z}\underline{\mathcal{A}}\to\mathbb{Z}\underline{\mathcal{B}}$$.
- 例: 设 $$F:\mathcal{A}\to\mathcal{B}$$ 是一个dg函子.
  - 定义 $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$X={}_{F}\mathcal{B}$$, 即 $$X(A,B)=\mathcal{B}(B,FA)$$. 则 $$X(A,-)=\widehat{FA}=F_!(\widehat{A})$$, 可见 $$X$$ 是一个拟函子. 实际上, $$F_!$$ 的定义就是 $$F_!=-\otimes_{\mathcal{A}}{}_{F}\mathcal{B}$$, 因此我们有等式 $$\mathbf{L}F_!=-\otimes^{\mathbf{L}}_{\mathcal{A}}X:\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{A})\to\mathbf{D}(\mathsf{Mod}\text{-}\mathcal{B})$$.
  - $$F$$ 是拟等价, 当且仅当它对应的拟函子 $$X$$ 是上述意义上的拟等价.
- 记号约定: 给定dg范畴 $$\mathcal{A}$$ 和 $$\mathcal{B}$$.
  - 记 $$\mathsf{Mod}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$ 为 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$ 中由全体拟可表右dg模构成的dg全子范畴. Yoneda嵌入dg函子能够余限制为 $$\Upsilon:\mathcal{B}\to\mathsf{Mod}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$. 记 $$\mathsf{Mod}^{\mathrm{qr}}\text{-}\mathcal{B}=\mathrm{Z}^0(\mathsf{Mod}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B})$$. 需要指出, 一般来说 $$\Upsilon:\mathcal{B}\to\mathsf{Mod}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$ 不是拟等价.
  - 记 $$\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$ 为 $$\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$ 中由全体拟可表同伦投射右dg模构成的dg全子范畴. 记 $$\mathsf{hProj}^{\mathrm{qr}}\text{-}\mathcal{B}=\mathrm{Z}^0(\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B})$$. 我们有Yoneda嵌入函子 $$\Upsilon:\mathcal{B}\to\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$, 且容易验证它是一个拟等价.
  - 记 $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}}^{\mathrm{rqr}}\text{-}\mathcal{B}$$ 为 $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$ 中由全体右拟可表dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模构成的dg全子范畴, 即全体从 $$\mathcal{A}$$ 到 $$\mathcal{B}$$ 的拟函子构成的dg范畴. 容易看出它关于拟同构封闭, 即若 $$_{\mathcal{A}}X_{\mathcal{B}}$$ 是拟函子且 $$Y$$ 拟同构于 $$X$$, 则 $$Y$$ 也是拟函子.

## 闭模型结构

本小节的目标是, 证明 $$(\mathsf{Hqe},\otimes^{\mathbf{L}},\Bbbk)$$ 是一个闭幺半范畴. 记号约定: 
- 我们令 $$\mathcal{A}\otimes^{\mathbf{L}}\mathcal{B}=Q(\mathcal{A})\otimes\mathcal{B}$$, 并赋予 $$\mathsf{Hqe}$$ 以Töen意义上的对称幺半结构 $$(\mathsf{Hqe},\otimes^{\mathbf{L}},\Bbbk)$$.
- 记dg范畴 $$\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})=Q(\mathcal{A})\text{-}\mathsf{hProj}^{\mathrm{rqr}}_{\mathrm{dg}}\text{-}\mathcal{B}$$. 则 $$\mathrm{H}^0(\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 就是 $$\mathbf{H}(Q(\mathcal{A})\text{-}\mathsf{hProj}\text{-}\mathcal{B})$$ 中的全体拟函子构成的全子范畴.
- 记 $$\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 为 $$\mathbf{D}(Q(\mathcal{A})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$ 中由全体拟函子构成的全子范畴. 通过取同伦投射分解, 不难证明我们有范畴等价 $$\mathrm{H}^0(\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))\overset{\sim}{\to}\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$.

### 两个引理

**[引理1]** 设 $$\mathcal{A}$$ 是局部余纤维dg范畴, $$P$$ 是同伦投射dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模. 则对任意 $$A\in\mathcal{A}$$, 右dg $$\mathcal{B}$$-模 $$P(A,-)$$ 是同伦投射的.

**[证明]** 我们将利用[习题]({{ 'Notes/dg-categories/preliminaries/#习题' | relative_url }}). 任取一个零调dg模 $$N_{\mathcal{B}}$$. 因为 $$\mathcal{A}$$ 是局部余纤维的, 所以对任意 $$A'\in\mathcal{A}$$, $$B\in\mathcal{B}$$, 复形 $$\scHom_\Bbbk(\mathcal{A}(A',A),N(B))$$ 均为零调复形. 可见 $${}_{\mathcal{A}}\op{Free}(N)_{\mathcal{B}}$$ 也是零调dg模. 于是, 由伴随同构 $$\Hom_{\mathbf{H}(\mathsf{Mod}\text{-}\mathcal{B})}(P(A,-),N)$$ $$\cong$$ $$\Hom_{\mathbf{H}(\mathcal{A}\text{-}\mathsf{Mod}\text{-}\mathcal{B})}(P,\op{Free}(N))$$ 可知 $$P(A,-)_\mathcal{B}$$ 确为同伦投射的. **[证毕]**

**[引理2]** 设 $$F: \mathcal{A}\to\mathcal{B}$$ 是一个拟全忠实dg函子. 则对任意dg范畴 $$\mathcal{C}$$, 映射 $$\mathsf{Hqe}(\mathcal{C},F):\mathsf{Hqe}(\mathcal{C},\mathcal{A})\to\mathsf{Hqe}(\mathcal{C},\mathcal{B})$$ 是单射.

**[证明]** 先对问题做几步简化. 首先, 利用余纤维替换 $$q_{\mathcal{C}}: Q(\mathcal{C})\to\mathcal{C}$$ 和交换图表

$$
\xymatrix{
    \mathsf{Hqe}(Q(\mathcal{C}),\mathcal{A}) \ar@{<-}[r]^-{\mathsf{Hqe}(q_{\mathcal{C}},\mathcal{A})}_-{\sim} \ar[d]_{\mathsf{Hqe}(Q(\mathcal{C}),F)}
    & \mathsf{Hqe}(\mathcal{C},\mathcal{A}) \ar[d]^{\mathsf{Hqe}(\mathcal{C},F)} \\
    \mathsf{Hqe}(Q(\mathcal{C}),\mathcal{B}) \ar@{<-}[r]^-{\mathsf{Hqe}(q_{\mathcal{C}},\mathcal{B})}_-{\sim}
    & \mathsf{Hqe}(\mathcal{C},\mathcal{B})
}
$$

可知, 我们只需证明 $$\mathsf{Hqe}(Q(\mathcal{C}),F)$$ 是单射, 为此不妨直接假定 $$\mathcal{C}$$ 是余纤维对象.

其次, 设 $$\mathcal{B}'$$ 是 $$\mathcal{B}$$ 的一个dg全子范畴, 其对象由 $$\mathrm{H}^0F: \mathrm{H}^0\mathcal{A}\to\mathrm{H}^0\mathcal{B}$$ 的本质像构成; 我们称之为dg函子 $$F$$ 的 **[拟本质像]**. 则 $$F$$ 分解为 $$\mathcal{A}\xrightarrow{F'}\mathcal{B}'\xrightarrow{j}\mathcal{B}$$, 其中 $$F':\mathcal{A}\to\mathcal{B}'$$ 是 $$F$$ 的余限制, $$j$$ 是嵌入函子. 显然 $$F'$$ 是拟等价, 从而 $$\mathsf{Hqe}(\mathcal{C},F')$$ 是双射, 因此我们只需证明 $$\mathsf{Hqe}(\mathcal{C},j)$$ 是单射.

因为 $$\mathcal{C}$$ 是余纤维对象, $$\mathsf{dgCat}$$ 的所有对象都是纤维对象, 所以态射集 $$\mathsf{Hqe}(\mathcal{C},\mathcal{B}')$$, $$\mathsf{Hqe}(\mathcal{C},\mathcal{B})$$ 的元素都是真实dg函子的 (左/右) 同伦类. 考虑两个dg函子 $$G_1,G_2:\mathcal{C}\to\mathcal{B}'$$, 假设 $$j\circ G_1\sim j\circ G_2:\mathcal{C}\to\mathcal{B}$$, 我们需要证明 $$G_1\sim G_2$$. 为此, 取一个柱对象 $$\mathcal{C}\amalg\mathcal{C}\xrightarrow{i_1+i_2}I\mathcal{C}\xrightarrow{p}\mathcal{C}$$ 和一个左同伦 $$H:I\mathcal{C}\to\mathcal{B}$$ 使得 $$H\circ i_1=j\circ G_1$$, $$H\circ i_2=j\circ G_2$$. 我们只需证明 $$H$$ 能通过 $$j$$ 分解为 $$H':I\mathcal{C}\to\mathcal{B}'$$. 确实, 注意到 $$i_1$$ 是拟等价且 $$\mathcal{B}'$$ 是拟本质像, 所以实际上 $$H$$ 的拟本质像是包含于 $$\mathcal{B}'$$ 的. **[证毕]**

### Hqe态射集的刻画

给定dg范畴 $$\mathcal{A}$$ 和 $$\mathcal{B}$$. 我们有典范映射 $$\mathsf{dgCat}(\mathcal{A},\mathcal{B})\to\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$, 它将dg函子 $$F:\mathcal{A}\to\mathcal{B}$$ 映为复合函子 $$F\circ q_\mathcal{A}:Q(\mathcal{A})\to\mathcal{B}$$ 对应的拟函子.

**[定理]** 上述典范映射诱导了自然的双射 $$\mathsf{Hqe}(\mathcal{A},\mathcal{B})\xrightarrow{\sim}\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$, 这里 $$\op{Iso}$$ 是拟函子的拟同构类的集合.

- 在证明之前, 我们先介绍一个技巧. 我们知道一个dg $$\mathcal{A}$$-$$\mathcal{B}$$-双模 $$X$$ 就是一个dg函子 $$X:\mathcal{A}\otimes\mathcal{B}^{\mathrm{op}}\to\mathcal{C}_{\mathrm{dg}}(\Bbbk)$$. 由伴随, 这等价于一个dg函子 $$X^\urcorner:\mathcal{A}\to\op{Fun}_{\mathrm{dg}}(\mathcal{B}^{\mathrm{op}},\mathcal{C}_{\mathrm{dg}}(\Bbbk))=\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}$$. 所以我们有dg同构 $$\mathcal{A}\text{-}\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B}\overset{\sim}{\to}\op{Fun}_{\mathrm{dg}}(\mathcal{A},\mathsf{Mod}_{\mathrm{dg}}\text{-}\mathcal{B})$$, $$X\mapsto X^\urcorner$$. 特别地, 若 $$X$$ 是拟函子, 则 $$X^\urcorner$$ 可以视为一个dg函子 $$X^\urcorner:\mathcal{A}\to\mathsf{Mod}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$; 若 $$X$$ 还是同伦投射双模且 $$\mathcal{A}$$ 是余纤维dg范畴, 则由[引理1](#两个引理)可知 $$X^\urcorner$$ 可以视为一个dg函子 $$X^\urcorner:\mathcal{A}\to\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$. 以下证明中将反复用到这个技巧.

**[证明]** 为了方便, 我们记 $$\mathcal{Q}=Q(\mathcal{A})$$. 则我们有双射 $$\mathsf{Hqe}(q_{\mathcal{A}},\mathcal{B}):\mathsf{Hqe}(\mathcal{A},\mathcal{B})\to\mathsf{Hqe}(\mathcal{Q},\mathcal{B})$$, 且典范映射 $$\mathsf{dgCat}(\mathcal{Q},\mathcal{B})\to\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 将一个dg函子 $$F:\mathcal{Q}\to\mathcal{B}$$ 映为它对应的拟函子 $${}_F\mathcal{B}$$. 我们的目标是证明这个映射能诱导一个双射 $$\mathsf{Hqe}(\mathcal{Q},\mathcal{B})\to\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$, $$F\mapsto{}_F\mathcal{B}$$. 证明分为两步: 先证明满射, 后证明单射.

**<u>第一步:</u>** 证明复合映射 $$\mathsf{dgCat}(\mathcal{Q},\mathcal{B})\to\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})\to\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 是满射. 为此, 任取拟函子 $$X\in\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$. 因为我们只关心 $$\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 的拟同构类, 所以通过取同伦投射分解, 我们不妨设 $$X$$ 是一个同伦投射的 $$\mathcal{Q}$$-$$\mathcal{B}$$-双模. 此时, $$X$$ 通过伴随给出一个dg函子 $$X^\urcorner:\mathcal{Q}\to\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$. 我们得到下图:

$$
\xymatrix{
	&\mathcal{B}\ar[d]^{\Upsilon}\\
	\mathcal{Q} \ar@{-->}[ru]^-F \ar[r]_-{X^\urcorner} & \mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}.
}
$$

因为 $$\mathcal{Q}$$ 是余纤维对象, $$\mathcal{B}$$ 和 $$\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$ 是纤维对象, 且 $$\Upsilon:\mathcal{B}\to\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}$$ 是拟等价, 故由模型范畴一般理论可知存在dg函子 $$F:\mathcal{Q}\to\mathcal{B}$$ 使得上图在 $$\mathsf{dgCat}$$ 中同伦交换, 即 $$X^\urcorner$$ 同伦于 $$\Upsilon\circ F$$. 于是存在 $$\mathcal{Q}$$ 的一个余纤维柱对象 $$\mathcal{Q}'$$ 和分解 $$\mathcal{Q}\amalg\mathcal{Q}\xrightarrow{i_0+i_1}\mathcal{Q}'\xrightarrow[\sim]{p}\mathcal{Q}$$ 使得有 $$\mathsf{dgCat}$$ 中的如下交换图

$$
\xymatrix{
	\mathcal{Q} \ar[rd]_{i_0}\ar@/^/[rrd]^-{X^\urcorner}\\
	& \mathcal{Q}' \ar[r]^-{H} & \mathsf{Hproj}_{\mathrm{dg}}^{\mathrm{qr}}\text{-}\mathcal{B}.\\
	\mathcal{Q} \ar[ru]^{i_1}\ar@/_/[rru]_-{\Upsilon\circ F}
}
$$

因为 $$i_0,i_1,p$$ 都是拟等价, 且 $$\mathcal{Q},\mathcal{Q}'$$ 都是余纤维对象, 所以张量积给出了三个拟等价 

$$
\begin{aligned}
	i_0\otimes\mathcal{B}^{\mathrm{op}},i_1\otimes\mathcal{B}^{\mathrm{op}}&:\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}\to\mathcal{Q}'\otimes\mathcal{B}^{\mathrm{op}},\\
	p\otimes\mathcal{B}^{\mathrm{op}}&:\mathcal{Q}'\otimes\mathcal{B}^{\mathrm{op}}\to\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}.
\end{aligned}
$$

从而我们有三个导出等价函子

$$
\begin{aligned}
	(i_0\otimes\mathcal{B}^{\mathrm{op}})^*,(i_1\otimes\mathcal{B}^{\mathrm{op}})^*&:\mathbf{D}(\mathcal{Q}'\text{-}\mathsf{Mod}\text{-}\mathcal{B}))\to\mathbf{D}(\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}),\\
	(p\otimes\mathcal{B}^{\mathrm{op}})^*&:\mathbf{D}(\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}))\to\mathbf{D}(\mathcal{Q}'\text{-}\mathsf{Mod}\text{-}\mathcal{B}).
\end{aligned}
$$

并且由 $$pi_0=pi_1=\id_{\mathcal{Q}}$$ 可知 $$(i_0\otimes\mathcal{B}^{\mathrm{op}})^*,(i_1\otimes\mathcal{B}^{\mathrm{op}})^*$$ 都是 $$(p\otimes\mathcal{B}^{\mathrm{op}})^*$$ 的拟逆. 上图中的dg函子 $$H$$ 对应于一个拟函子 $$Z\in\mathbf{D}(\mathcal{Q}'\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$, 且不难验证 $$Z$$ 关于 $$(i_0\otimes\mathcal{B}^{\mathrm{op}})^*,(i_1\otimes\mathcal{B}^{\mathrm{op}})^*$$ 的像分别是 $$X,{}_F\mathcal{B}\in\mathbf{D}(\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$. 由拟逆函子的唯一性可知, $$X$$ 和 $${}_{F}\mathcal{B}$$ 在 $$\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 中是同构的. 因此映射 $$\mathsf{dgCat}(\mathcal{Q},\mathcal{B})\to\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 是满射. 结论得证.

由此步的证明还能看出, 若dg函子 $$F,G:\mathcal{Q}\to\mathcal{B}$$ 是同伦的, 则相应的拟函子 $$_F\mathcal{B},{}_G\mathcal{B}$$ 是拟同构的. 因此映射 $$\mathsf{dgCat}(\mathcal{Q},\mathcal{B})\to\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})\to\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 能关于同伦关系分解, 给出满射 $$\mathsf{Hqe}(\mathcal{Q},\mathcal{B})\to\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$.

**<u>第二步:</u>** 证明 $$\mathsf{Hqe}(\mathcal{Q},\mathcal{B})\to\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 是单射. 设dg函子 $$F,G:\mathcal{Q}\to\mathcal{B}$$ 给出的拟函子 $$_F\mathcal{B},{}_G\mathcal{B}$$ 是拟同构的, 我们希望证明 $$F,G$$ 是同伦的. 将Yoneda嵌入视为dg函子 $$\Upsilon:\mathcal{B}\to\mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{B}$$, 并考虑下图:

$$
\xymatrix@C=2.5cm{
	&\mathcal{B}\ar[d]^{\Upsilon}\\
	\mathcal{Q} \ar@{-->}[ru]^-{F,G} \ar[r]_-{\Upsilon\circ F,\Upsilon\circ G} & \mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{B}.
}
$$

由[引理2](#两个引理)可知 $$\Upsilon_*:\mathsf{Hqe}(\mathcal{Q},\mathcal{B})\to\mathsf{Hqe}(\mathcal{Q},\mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{B})$$ 是单射, 所以我们只需证明 $$\Upsilon\circ F,\Upsilon\circ G$$ 是同伦的. 问题转化为证明如下命题:
- 若dg $$\mathcal{Q}$$-$$\mathcal{B}$$-双模 $$X,Y$$ 是拟同构的, 且对任意 $$A\in\mathcal{Q}$$, 右 $$\mathcal{B}$$-模 $$X(A,-),Y(A,-)$$ 都是同伦投射的, 则dg函子 $$X^\urcorner,Y^\urcorner\in\mathsf{dgCat}(\mathcal{Q},\mathsf{hProj}_{\mathrm{dg}}\text{-}\mathcal{B})$$ 是同伦的.

因为 $$X,Y$$ 是拟同构的, 所以存在 $$\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}$$ 中的一个右屋顶 $$X\xleftarrow[\sim]{s}P\xrightarrow[\sim]{f}Y$$, 其中 $$P$$ 是同伦投射dg $$\mathcal{Q}$$-$$\mathcal{B}$$-双模. 由[引理1](#两个引理), 对任意 $$A\in\mathcal{Q}$$, 右 $$\mathcal{B}$$-模 $$P(A,-)$$ 是同伦投射的. 因此我们得到了dg函子的dg自然变换图 $$X^\urcorner\xleftarrow{s^\urcorner}P^\urcorner\xrightarrow{f^\urcorner}Y^\urcorner:\mathcal{Q}\to\mathsf{hProj}\text{-}\mathcal{B}$$. 因为 $$s,f$$ 是拟同构, 所以对任意 $$A\in\mathcal{Q}$$, $$s^\urcorner_A,f^\urcorner_A$$ 都是拟同构, 从而是同伦等价, 因此由关于自然同伦等价的[引理](#路对象)可知 $$s^\urcorner,f^\urcorner$$ 给出了dg函子的同伦 $$X^\urcorner\sim P^\urcorner\sim Y^\urcorner$$. 

**<u>自然性:</u>** 根据构造, 映射 $$\mathsf{Hqe}(\mathcal{Q},\mathcal{B})\xrightarrow{\sim}\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$, $$[F]\mapsto[{}_F\mathcal{B}]$$ 显然是自然的, 再由余纤维替换在 $$\mathsf{Hqe}$$ 中的自然性, 可知映射 $$\mathsf{Hqe}(\mathcal{A},\mathcal{B})\xrightarrow{\sim}\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$, $$[F]\mapsto[{}_{F\circ q_{\mathcal{A}}}\mathcal{B}]$$ 是自然的. **[证毕]**

### 内部Hom函子

**[定理]** 对任意dg范畴 $$\mathcal{A},\mathcal{B},\mathcal{C}$$, 存在关于 $$\mathcal{C}$$ 自然的双射 $$\mathsf{Hqe}(\mathcal{C}\otimes^{\mathbf{L}}\mathcal{A},\mathcal{B})\overset{\sim}{\to}\mathsf{Hqe}(\mathcal{C},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$. 

**[证明]** 设 $$\mathcal{P}=Q(\mathcal{C})$$, $$q_{\mathcal{C}}:\mathcal{P}\to\mathcal{C}$$ 是余纤维替换态射. 则 $$\mathsf{Hqe}(q_{\mathcal{C}},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 是双射, 从而我们只需构造双射 $$\mathsf{Hqe}(\mathcal{P}\otimes\mathcal{A},\mathcal{B})\overset{\sim}{\to}\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$. 为了方便, 我们记 $$\mathcal{Q}=Q(\mathcal{A})$$, 记 $$\mathscr{X}$$ 为 $$\mathbf{D}((\mathcal{P}\otimes\mathcal{Q})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$ 中全体拟函子构成的全子范畴, 记 $$\op{Iso}(\mathscr{X})$$ 为其同构类的集合. 我们将构造两个双射 $$\mathsf{Hqe}(\mathcal{P}\otimes\mathcal{A},\mathcal{B})\overset{\sim}{\to}\op{Iso}(\mathscr{X})\overset{\sim}{\leftarrow}\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$.

**<u>构造第一个双射</u>** $$\Phi:\mathsf{Hqe}(\mathcal{P}\otimes\mathcal{A},\mathcal{B})\overset{\sim}{\to}\op{Iso}(\mathscr{X})$$: 这较为容易. 根据[定理](#mathsfhqe-是闭对称幺半范畴), 我们有自然双射 $$\mathsf{Hqe}(\mathcal{P}\otimes\mathcal{A},\mathcal{B})\cong\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{P}\otimes\mathcal{A},\mathcal{B}))$$. 根据构造, $$\op{rep}^{\mathrm{qe}}(\mathcal{P}\otimes\mathcal{A},\mathcal{B})$$ 是 $$\mathbf{D}(Q(\mathcal{P}\otimes\mathcal{A})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$ 中全体拟函子构成的全子范畴. 我们有 $$\mathsf{Hqe}$$ 中的之字形同构 $$F:\mathcal{P}\otimes\mathcal{Q}\xleftarrow{q_{\mathcal{P}\otimes \mathcal{Q}}}Q(\mathcal{P}\otimes\mathcal{Q})\xrightarrow{Q(\mathcal{P}\otimes q_{\mathcal{A}})}Q(\mathcal{P}\otimes\mathcal{A})$$, 不难验证它诱导了导出等价 $$(F\otimes\mathcal{B}^{\mathrm{op}})^*:\mathbf{D}(Q(\mathcal{P}\otimes\mathcal{A})\text{-}\mathsf{Mod}\text{-}\mathcal{B})\overset{\sim}{\to}\mathbf{D}((\mathcal{P}\otimes\mathcal{Q})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$, 且该等价函子保持并反射拟可表对象. 因此我们有典范的一一对应 $$\op{Iso}(\op{rep}^{\mathrm{qe}}(\mathcal{P}\otimes\mathcal{A},\mathcal{B}))\cong\op{Iso}(\mathscr{X})$$, 从而得到了第一个双射.

**<u>构造第二个双射</u>** $$\Psi:\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))\overset{\sim}{\to}\op{Iso}(\mathscr{X})$$: 因为 $$\mathcal{P}$$ 是余纤维对象, $$\mathsf{dgCat}$$ 的任何对象都是纤维对象, 所以 $$\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))$$ 中的任何态射都能由一个dg函子 $$F:\mathcal{P}\to\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})=\mathcal{Q}\text{-}\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{rqr}}\text{-}\mathcal{B}$$ 作为代表元. 这样的 $$F$$ 给出了一个dg $$(\mathcal{P}\otimes\mathcal{Q})$$-$$\mathcal{B}$$-双模 $$X_F=X_F(-,-,-)$$, 使得对任意 $$P\in\mathcal{P}$$, $$Q\in\mathcal{Q}$$, 都有 $$X_F(P,-,-)$$ 是同伦投射的, $$X_F(P,Q,-)$$ 是拟可表的. 所以 $$X_F\in\mathscr{X}$$, 于是我们定义映射

$$
\begin{aligned}
	\Psi:\mathsf{dgCat}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))&\overset{\sim}{\to}\op{Iso}(\mathscr{X}),\\
	F&\mapsto[X_F],
\end{aligned}
$$

其中方括号代表 $$X_F$$ 的同构类. 我们将证明 $$\Psi$$ 给出了我们所需的双射. 证明分为3步, 大致与前一个[定理](#mathsfhqe-是闭对称幺半范畴)的证明类似.

**<u>第一步:</u>** 证明 $$\Psi$$ 保持同伦类. 设 $$F,G:\mathcal{P}\to\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 是两个同伦的dg函子. 我们取 $$\mathcal{P}$$ 的一个余纤维柱对象$$\mathcal{P}\amalg\mathcal{P}\xrightarrow{i_0+i_1}I\mathcal{P}\xrightarrow[\sim]{p}\mathcal{P}$$ 使得有 $$\mathsf{dgCat}$$ 中的如下交换图

$$
\xymatrix{
	\mathcal{P} \ar[rd]_{i_0}\ar@/^/[rrd]^-{F}\\
	& I\mathcal{P} \ar[r]^-{H} & \op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}).\\
	\mathcal{P} \ar[ru]^{i_1}\ar@/_/[rru]_-{G}
}
$$

因为 $$i_0,i_1,p$$ 都是拟等价, 且 $$\mathcal{P},I\mathcal{P}$$ 都是余纤维对象, 所以我们有三个拟等价

$$
\begin{aligned}
    i_0\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}},
    i_1\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}:
    \mathcal{P}\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}\to
    I\mathcal{P}\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}},\\
    p\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}:
    I\mathcal{P}\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}\to
    \mathcal{P}\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}}.
\end{aligned}
$$

它们诱导了导出等价

$$
\begin{aligned}
	(i_0\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*,(i_1\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*&:\mathbf{D}(I\mathcal{P}\otimes\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}))\to\mathbf{D}(\mathcal{P}\otimes\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}),\\
	(p\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*&:\mathbf{D}(\mathcal{P}\otimes\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}))\to\mathbf{D}(I\mathcal{P}\otimes\mathcal{Q}\text{-}\mathsf{Mod}\text{-}\mathcal{B}).
\end{aligned}
$$

并且由 $$pi_0=pi_1=\id_{\mathcal{P}}$$ 可知前两个都是第三个的拟逆. 上图中的dg函子 $$H$$ 对应于一个拟函子 $$Z\in\mathbf{D}((I\mathcal{P}\otimes\mathcal{Q})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$, 且不难验证 $$Z$$ 关于 $$(i_0\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*,(i_1\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*$$ 的像分别是 $$X_F,X_G$$. 由拟逆函子的唯一性可知在 $$\mathscr{X}$$ 中 $$X_F\cong X_G$$. 因此 $$\Psi$$ 保持同伦类, 从而良好地定义了映射 (仍记为 $$\Psi$$) $$\Psi:\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))\overset{\sim}{\to}\op{Iso}(\mathscr{X})$$.

**<u>第二步:</u>** 证明 $$\Psi:\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))\overset{\sim}{\to}\op{Iso}(\mathscr{X})$$ 是满射. 为此, 任取一个拟函子 $$X\in\mathscr{X}$$. 因为我们只关心 $$\mathscr{X}$$ 的拟同构类, 所以通过取同伦投射分解, 我们不妨设 $$X$$ 是一个同伦投射的 $$(\mathcal{P}\otimes{Q})$$-$$\mathcal{B}$$-双模. 容易验证 $$X$$ 满足如下性质: 对任意 $$P\in\mathcal{P}$$, $$Q\in\mathcal{Q}$$, 都有 $$X(P,-,-)$$ 是同伦投射的, $$X(P,Q,-)$$ 是拟可表的. 于是 $$X$$ 通过伴随给出了一个函子 $$F=X^\urcorner:\mathcal{P}\to\mathcal{Q}\text{-}\mathsf{hProj}_{\mathrm{dg}}^{\mathrm{rqr}}\text{-}\mathcal{B}$$. 显然 $$\Phi([F])=\Phi([X^\urcorner])=[X]$$. 因此 $$\Psi$$ 是满射.

**<u>第三步:</u>** 证明 $$\Psi:\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))\overset{\sim}{\to}\op{Iso}(\mathscr{X})$$ 是单射. 设dg函子 $$F,G:\mathcal{P}\to\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 给出的拟函子 $$X_F,X_G$$ 是拟同构的, 我们希望证明 $$F,G$$ 是同伦的. 为此, 我们取 $$\mathbf{D}((\mathcal{P}\otimes\mathcal{Q})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$ 中的一个右屋顶 $$X_F\xleftarrow[\sim]{s}K\xrightarrow[\sim]{f}X_G$$, 其中 $$K$$ 是同伦投射dg $$(\mathcal{P}\otimes\mathcal{Q})$$-$$\mathcal{B}$$-双模. 由[引理1](#两个引理), 对任意 $$P\in\mathcal{P}$$, 都有 $$K(P,-,-)$$ 是同伦投射 $$\mathcal{Q}$$-$$\mathcal{B}$$-双模. 因此我们得到了dg函子的dg自然变换图 $$X_F^\urcorner\xleftarrow{s^\urcorner}K^\urcorner\xrightarrow{f^\urcorner}X_G^\urcorner:\mathcal{P}\to\mathcal{Q}\text{-}\mathsf{hProj}\text{-}\mathcal{B}$$. 因为 $$s,f$$ 是拟同构, 所以对任意 $$P\in\mathcal{P}$$, $$s^\urcorner_P,f^\urcorner_P$$ 都是拟同构, 从而是同伦等价, 因此由关于自然同伦等价的[引理](#路对象)可知 $$s^\urcorner,f^\urcorner$$ 给出了dg函子的同伦 $$F=X_F^\urcorner\sim P^\urcorner\sim X_G^\urcorner=G$$. 结论得证.

**<u>验证关于 $\mathcal{C}$ 的自然性:</u>** 设 $$f:\mathcal{C}'\to\mathcal{C}$$ 是一个dg函子, 记 $$\mathcal{P}'=Q(\mathcal{C}')$$, 记 $$\mathscr{X}'$$ 为 $$\mathbf{D}((\mathcal{P}'\otimes\mathcal{Q})\text{-}\mathsf{Mod}\text{-}\mathcal{B})$$ 中全体拟函子构成的全子范畴. 我们有如下图表:

$$
\xymatrix@C=1.4em{
	\mathsf{Hqe}(\mathcal{C}\otimes^{\mathbf{L}}\mathcal{A},\mathcal{B}) =
	\mathsf{Hqe}(\mathcal{P}\otimes\mathcal{A},\mathcal{B}) \ar[r]^-{\Phi} \ar@<3.5em>[d]_{\mathsf{Hqe}(Q(f)\otimes\mathcal{A},\mathcal{B})}&
	\op{Iso}(\mathscr{X}) \ar@{<-}[r]^-{\Psi} \ar[d]_{(Q(f)\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*}&
	\mathsf{Hqe}(\mathcal{P},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})) \ar@{<-}[rr]^{\mathsf{Hqe}(q_{\mathcal{C}},\cdots)} \ar[d]_{\mathsf{Hqe}(Q(f),\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))}&&
	\mathsf{Hqe}(\mathcal{C},\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})) \ar[d]_{\mathsf{Hqe}(f,\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))}\\
	\mathsf{Hqe}(\mathcal{C}'\otimes^{\mathbf{L}}\mathcal{A},\mathcal{B}) =
	\mathsf{Hqe}(\mathcal{P}'\otimes\mathcal{A},\mathcal{B}) \ar[r]^-{\Phi'} &
	\op{Iso}(\mathscr{X}') \ar@{<-}[r]^-{\Psi'}&
	\mathsf{Hqe}(\mathcal{P}',\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})) \ar@{<-}[rr]^{\mathsf{Hqe}(q_{\mathcal{C}'},\cdots)}&&
	\mathsf{Hqe}(\mathcal{C}',\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B}))\\
}
$$

其中第一行正是我们之前为 $$\mathcal{C}$$ 构造的双射, 而 $$(Q(f)\otimes\mathcal{Q}\otimes\mathcal{B}^{\mathrm{op}})^*$$ 是限制函子, 它将一个 $$(\mathcal{P}\otimes\mathcal{Q})$$-$$\mathcal{B}$$-双模 $$M=M(-,-,-)$$ 映为一个 $$(\mathcal{P}'\otimes\mathcal{Q})$$-$$\mathcal{B}$$-双模 $$M(Q(f)(-),-,-)$$. 要证关于 $$\mathcal{C}$$ 的自然性, 只需证明上图交换.

- 第一个方块的交换性: 由[定理](#mathsfhqe-是闭对称幺半范畴)对 $$\mathsf{Hqe}$$ 态射集的刻画, 余纤维替换的自然性, 限制函子的自然性, 不难得出这里的交换性.
- 第二个方块的交换性: 这里更简单, 因为两个纵向箭头都是限制函子.
- 第三个方块的交换性: 这最简单, 因为余纤维替换在 $$\mathsf{Hqe}$$ 中是函子性的. **[证毕]**

**[推论]** 我们有一个函子 $$\op{\mathbf{R}Hom}:\mathsf{Hqe}^{\mathrm{op}}\times\mathsf{Hqe}\to\mathsf{Hqe}$$, $$(\mathcal{A},\mathcal{B})\mapsto\op{\mathbf{R}Hom}(\mathcal{A},\mathcal{B}):=\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$. 它是 $$\mathsf{Hqe}$$ 的内部Hom函子<!-- , 且是 $$\mathsf{dgCat}$$ 的Hom函子 $$\Hom:\mathsf{dgCat}^{\mathrm{op}}\times\mathsf{dgCat}\to\mathsf{dgCat}$$ 的导出函子 -->. 从而 $$(\mathsf{Hqe},\otimes^{\mathbf{L}},\Bbbk,\op{\mathbf{R}Hom})$$ 是一个闭对称幺半范畴.

**[证明]** 对于给定的dg范畴 $$\mathcal{A},\mathcal{B}$$, 上述定理表明函子 $$\mathsf{Hqe}(-\otimes^{\mathbf{L}}\mathcal{A},\mathcal{B})$$ 是可表的, 一个代表对象是 $$\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$. 由函子 $$\mathsf{Hqe}(-\otimes^{\mathbf{L}}\mathcal{A},\mathcal{B})$$ 关于 $$\mathcal{A},\mathcal{B}$$ 的自然性以及Yoneda引理, 可知 $$\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 关于 $$ \mathcal{A},\mathcal{B}$$ 也是自然的, 从而 $$\op{\mathbf{R}Hom}(\mathcal{A},\mathcal{B})=\op{rep}_{\mathrm{dg}}^{\mathrm{qe}}(\mathcal{A},\mathcal{B})$$ 是一个二元函子. 并且上述定理说明我们有伴随同构

$$
\mathsf{Hqe}(\mathcal{C}\otimes^{\mathbf{L}}\mathcal{A},\mathcal{B})\overset{\sim}{\to}\mathsf{Hqe}(\mathcal{C},\op{\mathbf{R}Hom}(\mathcal{A},\mathcal{B})).
$$

因此 $$\op{\mathbf{R}Hom}(-,-)$$ 是 $$\mathsf{Hqe}$$ 的内部Hom函子. **[证毕]**

------