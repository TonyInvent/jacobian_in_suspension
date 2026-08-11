# 从机器人 Jacobian 到赛车悬架：虚功、瞬心与 Anti-Squat 背后其实是同一个故事

悬架几何里有一些很容易让人陷进去的词：

- Instant Center，瞬心，IC；
- anti-squat；
- anti-dive；
- anti-rise；
- anti-lift；
- side-view swing arm；
- force line；
- wheel center；
- contact patch。

第一次接触时，很容易觉得这是汽车工程师发展出来的一套特殊几何学：画几条线，求几个交点，再根据某些经验公式判断车辆会不会 squat、dive。

但如果你学过机器人学，尤其是学过 Jacobian、约束机构、广义坐标和虚功，再回来看这一套东西，会突然发现：

> **悬架几何并没有发明一套新的力学。**
>
> 它只是在用非常漂亮的几何语言，处理机器人学天天都在处理的那个问题：
>
> **一个受约束机构，允许怎样运动？如果在某处施加一个力，这个力会怎样通过约束转化为另一处的力？**

而贯穿这一切的暗线就是：

\[
\boxed{
\text{Geometry}
\rightarrow
\text{Allowed Motion}
\rightarrow
J
\rightarrow
J^T
\rightarrow
\text{Force Transmission}
}
\]

在二维悬架里，还可以进一步压缩成：

\[
\boxed{
\text{Suspension Geometry}
\rightarrow
IC
\rightarrow
\text{Instantaneous Motion}
\rightarrow
\text{Virtual Work}
\rightarrow
\text{Anti Geometry}
}
\]

一旦这条线真正建立起来，anti-squat 就不再是需要死记的一张图，而会变成一个几乎必然的结果。

---

# 一、在谈“力”以前，先问一个更根本的问题：它到底能怎么动？

我们习惯从牛顿第二定律开始想问题：

\[
\mathbf F=m\mathbf a.
\]

给一个物体一个力，它就产生加速度。

对于自由质点，这种思路非常自然。

但机械系统真正有意思的地方恰恰在于：

> **机械系统通常是不自由的。**

一个活塞只能沿气缸运动。

一个门只能绕铰链旋转。

机器人末端的位置被各个关节和连杆长度约束。

悬架 upright 也不能在空间中想往哪里跑就往哪里跑。

它的运动被：

- upper wishbone；
- lower wishbone；
- pushrod；
- tie rod；
- joint；
- rigid link length；

共同约束着。

所以面对一个悬架，真正应该问的第一个问题不是：

> “这个力有多大？”

而是：

> **“在当前这个姿态，它下一瞬间到底允许往哪个方向动？”**

这一步是纯粹的**运动学**。

还没有力。

但非常奇妙的是：

**只要你把“允许怎样运动”搞清楚，力的传递方式其实已经被决定了一大半。**

---

# 二、虚位移：不问“它真的动了多少”，只问“它允许怎么动”

假设平面里有一个点 \(P\)。

如果它完全自由，那么一个无穷小位移可以是：

\[
\delta\mathbf r=
\begin{bmatrix}
\delta x\\
\delta z
\end{bmatrix},
\]

其中 \(\delta x,\delta z\) 可以独立选择。

但现在把它装进一个理想的水平滑轨：

```text
──────────────────────────────
            ● P
          ←     →
       allowed motion
```

那么：

\[
\delta z=0.
\]

只有：

\[
\delta x
\]

是允许的。

这里的

\[
\delta\mathbf r
\]

叫做**虚位移 virtual displacement**。

“虚”不是说它是假的。

它的真正意思是：

> 把时间冻结，在当前机构姿态下，考虑一个满足所有几何约束的无穷小可能位移。

它不是在问：

> 系统一秒以后真的移动了多少？

而是在问：

> **当前几何允许哪一种微小运动？**

这一点很关键。

虚位移首先是**几何概念**。

---

# 三、约束力为什么可以“消失”？

现在给滑块施加一个任意方向的力：

\[
\mathbf F=
\begin{bmatrix}
F_x\\
F_z
\end{bmatrix}.
\]

虚功为：

\[
\delta W
=
\mathbf F^T\delta\mathbf r.
\]

展开：

\[
\delta W
=
F_x\delta x+F_z\delta z.
\]

但因为滑轨约束：

\[
\delta z=0,
\]

所以：

\[
\delta W=F_x\delta x.
\]

那个竖直分量 \(F_z\) 去哪里了？

它没有消失。

滑轨产生一个约束反力把它抵消了。

只是因为这个约束反力沿着系统**不允许运动的方向**，所以对允许的虚位移：

\[
\delta W_{\rm constraint}=0.
\]

这就是虚功方法最大的美妙之处。

你不需要先去求滑轨究竟提供了多少约束反力。

虚功自动把它从问题里筛掉了。

于是得到一个非常深的观点：

\[
\boxed{
\text{理想约束力存在，但它对允许虚位移不做功。}
}
\]

因此，我们可以绕开大量内部约束力，只研究：

- 哪些运动被允许；
- 哪些外力能沿这些运动做功。

---

# 四、虚功原理：从“允许怎样动”反推出“力怎样平衡”

对于理想约束系统，在静力平衡下：

\[
\boxed{
\delta W
=
\sum_i \mathbf F_i^T\delta\mathbf r_i
=
0
}
\]

而且这个式子必须对**任意满足约束的虚位移**成立。

这句话看起来很抽象，但它真正说的是：

> 如果系统已经平衡，那么你沿任何一个它允许发生的无穷小运动“试探一下”，所有外力做的正功和负功必须正好抵消。

杠杆就是最简单的例子。

假设：

```text
F_1 ↓                          ↑ F_2
    ●--------------------------●
          a        O       b
                  pivot
```

微小转动 \(\delta\theta\) 时：

\[
\delta y_1=a\delta\theta,
\]

\[
\delta y_2=b\delta\theta.
\]

虚功：

\[
F_1\delta y_1
-
F_2\delta y_2
=0.
\]

所以：

\[
F_1a=F_2b.
\]

也就是熟悉的杠杆定律。

但注意这里的逻辑顺序：

\[
\boxed{
\text{先由几何得到位移关系}
}
\]

然后才：

\[
\boxed{
\text{由虚功得到力关系}
}
\]

这句话已经把悬架几何设计最核心的思想说出来了。

---

# 五、机器人学进入现场：一个自由度，为什么能决定二维运动？

考虑一个机构只有一个广义坐标：

\[
q.
\]

比如机器人一个关节角：

\[
q=\theta.
\]

某个空间点 \(P\) 的位置写成：

\[
\mathbf r(q)=
\begin{bmatrix}
x(q)\\
z(q)
\end{bmatrix}.
\]

注意：

看起来 \(P\) 有两个坐标 \(x,z\)。

但是：

\[
x=x(q),\qquad z=z(q).
\]

它实际上只有一个自由度。

因为只要 \(q\) 确定，\(x,z\) 就一起被确定。

如果机构发生一个极小变化：

\[
q\rightarrow q+\delta q,
\]

那么：

\[
\delta\mathbf r
=
\frac{\partial\mathbf r}{\partial q}\delta q.
\]

定义：

\[
J(q)
=
\frac{\partial\mathbf r}{\partial q},
\]

于是：

\[
\boxed{
\delta\mathbf r=J(q)\delta q.
}
\]

对于二维一点：

\[
J=
\begin{bmatrix}
dx/dq\\
dz/dq
\end{bmatrix}.
\]

这就是 Jacobian 最朴素的含义：

> **广义坐标动一点，空间里的点会怎么动？**

所以 Jacobian 首先是一个**运动学映射**。

---

# 六、Jacobian 的列，本质上就是“允许运动方向”

如果：

\[
J=
\begin{bmatrix}
a\\
b
\end{bmatrix},
\]

那么：

\[
\delta x=a\delta q,
\]

\[
\delta z=b\delta q.
\]

因此：

\[
\frac{\delta z}{\delta x}
=
\frac{b}{a}.
\]

换句话说，Jacobian 已经告诉了我们：

\[
\boxed{
\text{点 P 当前轨迹的切线方向}
}
\]

注意，是**切线**。

不是整个轨迹。

这是一个局部微分信息。

就像知道：

\[
\frac{dy}{dx}
\]

并不等于直接知道整个函数 \(y(x)\)，但如果你知道每一点的导数场，就可以把整个曲线积分出来。

这是理解 Instant Center 最重要的前置思想之一。

---

# 七、一个圆周运动，把 Jacobian 看得最清楚

有一根长度为 \(L\) 的摆臂：

\[
\mathbf r(\theta)
=
\begin{bmatrix}
L\cos\theta\\
L\sin\theta
\end{bmatrix}.
\]

Jacobian：

\[
J
=
\frac{\partial\mathbf r}{\partial\theta}
=
\begin{bmatrix}
-L\sin\theta\\
L\cos\theta
\end{bmatrix}.
\]

而杆本身的方向是：

\[
\mathbf r=
\begin{bmatrix}
L\cos\theta\\
L\sin\theta
\end{bmatrix}.
\]

两者点积：

\[
\mathbf r^TJ=0.
\]

所以：

\[
J\perp\mathbf r.
\]

这说的不过是：

> 杆端的瞬时速度垂直于杆。

圆周运动的切线垂直于半径。

但这里第一次出现了一个非常有意思的关系：

\[
\boxed{
\text{“从转动中心指向运动点的线”}
\perp
\text{“允许运动方向”}
}
\]

稍后我们会发现：

这正是悬架 IC–WC 连线全部魔法的来源。

---

# 八、Jacobian 为什么突然可以用来算力？

现在点 \(P\) 上施加外力：

\[
\mathbf F.
\]

它对一个虚位移做功：

\[
\delta W
=
\mathbf F^T\delta\mathbf r.
\]

而：

\[
\delta\mathbf r
=
J\delta q.
\]

所以：

\[
\delta W
=
\mathbf F^T J\delta q.
\]

另一方面，我们在广义坐标 \(q\) 上定义一个广义力 \(Q\)，使：

\[
\delta W
=
Q^T\delta q.
\]

因为两种写法描述的是**同一份物理功**：

\[
Q^T\delta q
=
\mathbf F^T J\delta q.
\]

于是：

\[
\boxed{
Q=J^T\mathbf F.
}
\]

这就是机器人学里那条极其著名的公式：

\[
\boxed{
\tau=J^TF.
}
\]

现在再看它，就不应该把它当作一个需要记忆的机器人公式。

它真正说的是：

> **同一份机械功，在不同坐标系里表达，必须保持不变。**

因此：

\[
\boxed{
J:\quad \text{运动映射}
}
\]

而：

\[
\boxed{
J^T:\quad \text{力映射}
}
\]

这是一对天然的对偶关系。

---

# 九、为什么运动用 \(J\)，力却用 \(J^T\)？

假设机器人有一个自由度 \(q\)，但末端点位于二维空间。

那么：

\[
J:
\mathbb R^1\rightarrow\mathbb R^2.
\]

它把：

\[
\delta q
\]

变成：

\[
\begin{bmatrix}
\delta x\\
\delta z
\end{bmatrix}.
\]

而力必须反过来：

\[
\begin{bmatrix}
F_x\\
F_z
\end{bmatrix}
\]

映射成一个广义力：

\[
Q.
\]

因此：

\[
J^T:
\mathbb R^2\rightarrow\mathbb R^1.
\]

这不是线性代数上的巧合。

它是由：

\[
\delta W=F^T\delta r
\]

这个双线性形式强制出来的。

可以把它记成一句非常漂亮的话：

> **运动向前经过 Jacobian；力沿着同一机构逆流而上时经过 Jacobian transpose。**

---

# 十、悬架其实就是一个机器人机构

现在终于回到汽车。

不要先想 anti-squat。

先把后悬架看成一个机器人。

upright 是“末端执行器”。

车身是机器人 base。

upper wishbone、lower wishbone 是 links。

球铰是 joints。

wheel center 是 upright 上的一个特殊点。

那么悬架运动学问题就是：

> 当悬架压缩一点 \(dq\)，wheel center 在 side view 中向前/向后移动多少？向上/向下移动多少？

写成：

\[
\mathbf r_{WC}(q)
=
\begin{bmatrix}
x_{WC}(q)\\
z_{WC}(q)
\end{bmatrix}.
\]

于是：

\[
J_{WC}
=
\begin{bmatrix}
dx_{WC}/dq\\
dz_{WC}/dq
\end{bmatrix}.
\]

一旦这个 Jacobian 已知：

\[
\boxed{
\text{wheel motion 已知}
}
\]

同时，根据：

\[
Q=J^TF,
\]

轮胎纵向力对 suspension travel 的作用也知道了。

因此：

\[
\boxed{
\text{悬架 kinematics 和悬架 force transmission 本来就是同一个 Jacobian 的两面。}
}
\]

这里就是机器人学对悬架设计最有“降维打击”意味的地方。

---

# 十一、为什么悬架工程师喜欢画 IC，而机器人学家喜欢写 Jacobian？

因为对于二维刚体运动，有一个极其方便的几何事实：

> 在任何一个瞬间，任意平面刚体运动，都可以等价看成绕某一个点做纯转动。

这个点就是：

\[
\boxed{\text{Instant Center}}
\]

瞬时中心。

假设 upright 当前的 IC 是：

```text
                   ● IC
                  /
                 /
                /
               O WC
```

那么 upright 当前可以看成：

> 瞬间绕 IC 旋转。

因此 wheel center 的速度：

\[
\mathbf v_{WC}
=
\boldsymbol\omega
\times
(\mathbf r_{WC}-\mathbf r_{IC}).
\]

于是：

\[
\boxed{
\mathbf v_{WC}
\perp
\overrightarrow{IC\,WC}.
}
\]

所以：

\[
IC\rightarrow WC
\]

这根线，实际上已经告诉了你：

\[
\boxed{
\text{wheel center 当前允许运动方向}
}
\]

它和 Jacobian 的方向是完全等价的信息。

因此可以说：

\[
\boxed{
\text{IC 是二维机构 Jacobian 的几何化表达。}
}
\]

这句话值得反复咀嚼。

---

# 十二、双叉臂为什么能通过两根摆臂找到 IC？

从 side view 看一个 double wishbone。

上摆臂有一条瞬时转动约束。

下摆臂也有一条瞬时转动约束。

把 upper arm 和 lower arm 的 side-view 轴线延长：

```text
 upper arm  ─────────╲
                      ╲
                       ╲
                        ● IC
                       ╱
                      ╱
 lower arm  ─────────╱
```

两条线的交点就是 upright 的 side-view IC。

为什么？

因为 upper arm 约束 upright 上对应点的瞬时速度必须垂直于 upper arm。

lower arm 也要求另一个点的速度垂直于 lower arm。

唯一能够同时满足这两个速度约束的平面刚体运动，就是 upright 在此瞬间绕两条约束线交点转动。

所以：

\[
\boxed{
\text{IC 不是“画图经验”。}
}
\]

它是多条速度约束共同求解后的几何结果。

机器人学语言里，我们是在求：

\[
J_c(q)\dot q=0
\]

的允许速度空间。

汽车工程师没有把矩阵写出来。

他们把结果画成了一个点：

\[
IC.
\]

---

# 十三、IC 决定的是运动轨迹吗？

这里需要非常精确。

答案是：

> **IC 决定当前轨迹的切线，但一个 IC 本身并不能决定完整有限行程轨迹。**

如果 IC 永远固定，那么：

\[
WC
\]

当然会绕它画圆。

但真实双叉臂悬架运动以后：

- upper arm 转角变了；
- lower arm 转角变了；
- 两条延长线的交点也变了。

所以：

\[
IC=IC(q).
\]

因此悬架的实际运动轨迹应该理解成：

\[
q_0
\rightarrow IC(q_0)
\rightarrow \text{当前切线}
\]

移动一点：

\[
q_1
\rightarrow IC(q_1)
\rightarrow \text{新的切线}
\]

再移动一点：

\[
q_2
\rightarrow IC(q_2)
\rightarrow \text{新的切线}.
\]

连续积分这些局部切线，最终得到完整 wheel-center trajectory。

这和微分方程的思想完全一样：

\[
\boxed{
\text{局部导数}
\rightarrow
\text{积分}
\rightarrow
\text{全局轨迹}
}
\]

所以 IC 是一个**微分几何对象**。

不是一个固定的“旋转铰链”。

---

# 十四、终于来到 Anti-Squat：为什么是 WC–IC 这条线？

考虑独立后悬架，差速器固定在车身，驱动力通过半轴传给 wheel hub。

在 side view 中：

```text
                     ● IC
                    /
                   /
                  /
                 O WC
                 |
                 |
                 ● CP
──────────────────────── road
```

对于 drive force 的 anti-squat construction，我们关心 WC 到 IC 的几何。

为什么？

因为：

\[
WC
\]

当前允许运动方向垂直于：

\[
IC-WC.
\]

也就是说：

\[
\delta\mathbf r_{WC}
\perp
(IC-WC).
\]

现在想象在 WC 上施加一个水平纵向力 \(F_x\)。

这个力是否会“推动 suspension travel”？

取决于：

\[
F_x
\]

在允许运动方向上的投影。

也就是：

\[
Q=J^TF.
\]

如果 wheel center 的允许运动方向里有纵向分量：

\[
\frac{dx_{WC}}{dq}\neq0,
\]

那么：

\[
F_x
\]

会产生 generalized suspension force。

这就是 anti-squat 本质上的几何 coupling。

---

# 十五、为什么 suspension reaction 的 force line 会指向 IC？

这是整个理论里最漂亮的一步之一。

已知：

\[
\mathbf v_{WC}
\perp
(IC-WC).
\]

对于理想约束反力 \(\mathbf R\)，因为它不能沿允许运动方向做功：

\[
\mathbf R^T\mathbf v_{WC}=0.
\]

所以：

\[
\mathbf R\perp\mathbf v_{WC}.
\]

而：

\[
IC-WC\perp\mathbf v_{WC}.
\]

因此：

\[
\boxed{
\mathbf R\parallel(IC-WC).
}
\]

这就是为什么各种 suspension textbook 会直接画出：

```text
             IC ●
               /
              /
             /
            O WC
       force line
```

然后说 suspension reaction 沿这条线。

它不是经验规则。

它是：

\[
\boxed{
\text{IC kinematics}
+
\text{virtual work}
}
\]

的直接结果。

---

# 十六、Anti-Squat 的竖直力从哪里来？

设：

\[
IC-WC
\]

和水平面的夹角为 \(\alpha\)。

沿 force line 的反力记为 \(R\)。

于是：

\[
R_x=R\cos\alpha,
\]

\[
R_z=R\sin\alpha.
\]

如果 longitudinal force balance 要求：

\[
R_x=F_x,
\]

那么：

\[
R=\frac{F_x}{\cos\alpha}.
\]

因此：

\[
R_z
=
\frac{F_x}{\cos\alpha}\sin\alpha.
\]

得到：

\[
\boxed{
R_z=F_x\tan\alpha.
}
\]

这就是 suspension geometry 从纵向轮胎力中“榨出来”的竖向 chassis reaction。

如果这个竖向反力方向恰好抵抗 rear compression：

\[
\boxed{\text{anti-squat}}
\]

如果它反而增加 rear compression：

\[
\boxed{\text{pro-squat}}
\]

所以 anti-squat 根本不是说悬架产生了一股凭空出现的向上力。

它真正意味着：

> **纵向轮胎力经过一个受约束机构以后，由于 force path 倾斜，不得不同时产生一个竖向反力分量。**

这就像一根斜撑。

你水平推它，却会在支座上产生竖向反力。

---

# 十七、换成 Jacobian，再推一遍同一个结果

假设选 suspension travel \(q\) 为广义坐标。

wheel center：

\[
\mathbf r_{WC}(q)
=
\begin{bmatrix}
x(q)\\
z(q)
\end{bmatrix}.
\]

则：

\[
J=
\begin{bmatrix}
dx/dq\\
dz/dq
\end{bmatrix}.
\]

轮心受到：

\[
F=
\begin{bmatrix}
F_x\\
F_z
\end{bmatrix}.
\]

广义力：

\[
Q
=
J^TF.
\]

展开：

\[
\boxed{
Q=
\frac{dx}{dq}F_x
+
\frac{dz}{dq}F_z.
}
\]

现在假设某个状态下 suspension travel 不被激发，即对应 generalized force 平衡：

\[
Q=0.
\]

于是：

\[
\frac{dx}{dq}F_x
+
\frac{dz}{dq}F_z
=0.
\]

得到：

\[
F_z
=
-
F_x
\frac{dx/dq}{dz/dq}.
\]

也就是：

\[
\boxed{
F_z
=
-
F_x
\frac{dx}{dz}.
}
\]

而 IC 几何恰好给出了：

\[
\frac{dx}{dz}.
\]

所以 suspension engineer 的 IC construction 和 roboticist 的：

\[
J^TF
\]

其实在做一模一样的事。

一个在画线。

一个在乘矩阵。

---

# 十八、于是可以重新理解“anti-squat line”

现在我们可以不再把 anti-squat percentage 当成一个神秘公式。

整车加速时，由于 CG 高于地面，会产生 pitch moment。

对于车辆：

\[
M_{\text{pitch}}
\sim
ma_xh.
\]

这个 pitch tendency 会让：

- front rise；
- rear squat。

如果 rear suspension geometry 能从纵向力 \(F_x\) 中产生一个向上的几何 reaction：

\[
F_{\text{geo},z},
\]

它就承担了一部分本来需要弹簧压缩来承担的 pitch reaction。

所以：

\[
\boxed{
\text{anti-squat percentage}
}
\]

本质上是在比较：

\[
\text{geometry-generated anti moment}
\]

和：

\[
\text{vehicle acceleration pitch moment}.
\]

100% anti-squat 意味着理想准静态条件下：

> geometry reaction 已经足够承担全部与 rear squat 对应的部分，不再需要 rear spring compression 来建立那个反力。

但再次强调：

\[
\boxed{
\text{100\% anti-squat}
\neq
\text{zero weight transfer}.
}
\]

整车依然满足：

\[
\Delta F_z
=
\frac{ma_xh}{L}.
\]

改变的是：

\[
\boxed{
\text{force path}
}
\]

而不是：

\[
\boxed{
\text{whole-car momentum balance}.
}
\]

---

# 十九、一个非常有意思的自由度：相同 Anti-Squat，可以有无限多个 IC

这是 suspension design 里一个很漂亮的几何自由度。

Anti-squat 主要由：

\[
WC\rightarrow IC
\]

的**斜率**决定。

如果指定：

\[
\tan\alpha=k,
\]

那么所有满足：

\[
z_{IC}-z_{WC}
=
k(x_{IC}-x_{WC})
\]

的 IC 都有同样的 WC–IC 方向。

所以：

```text
                            ● IC_3
                         /
                      ● IC_2
                   /
                ● IC_1
             /
          O WC
```

\(IC_1,IC_2,IC_3\) 都可能有相同 anti-squat。

所以：

\[
\boxed{
\text{一个 anti-squat target 并不唯一确定 IC。}
}
\]

它只固定一个方向。

IC 还可以沿这条 ray 前后移动。

这就是一个非常有价值的剩余设计自由度。

---

# 二十、为什么这个自由度还能用来设计另一种 anti characteristic？

因为 braking construction 和 driving construction 不一定从同一个点出发。

对于我们前面讨论的：

- four-wheel independent suspension；
- chassis-mounted differential；
- outboard brake caliper mounted on upright；

驱动 anti construction 常与：

\[
WC
\]

有关。

而制动力的几何 construction 会涉及：

\[
CP
\]

contact patch。

于是一个 IC：

```text
                    ● IC
                   /|
                  / |
                 /  |
                /   |
              O WC  |
              |     |
              |     |
              ● CP──
```

同时定义两条不同的 ray：

\[
WC\rightarrow IC
\]

以及：

\[
CP\rightarrow IC.
\]

如果我们沿着固定 anti-squat 的 WC ray 移动 IC：

\[
IC_1\rightarrow IC_2\rightarrow IC_3,
\]

那么：

\[
\angle(WC-IC)
\]

保持不变。

但：

\[
\angle(CP-IC)
\]

会改变。

所以：

\[
\boxed{
\text{保持一个 anti property 不变的同时，可以调另一个 anti property。}
}
\]

这就是为什么 IC 是一个二维设计变量，而不是一个简单“角度”。

它同时拥有：

- direction；
- distance。

而不同 force construction 会利用这两个自由度。

这已经开始有优化设计的味道了。

---

# 二十一、从机器人观点看，这其实是“同一个 Jacobian，不同 wrench”

机器人学里还有一个更统一的说法。

悬架 geometry 决定当前 Jacobian：

\[
J(q).
\]

但车辆可能处在不同工况：

### Acceleration

施加：

\[
F_{\rm drive}.
\]

于是：

\[
Q_{\rm drive}
=
J^TF_{\rm drive}.
\]

### Braking

施加：

\[
F_{\rm brake}.
\]

于是：

\[
Q_{\rm brake}
=
J^TF_{\rm brake}.
\]

同一个机构。

不同外力。

不同 generalized reaction。

所以所谓：

- anti-squat；
- anti-rise；
- anti-dive；
- anti-lift；

完全可以理解成：

\[
\boxed{
\text{同一个 suspension Jacobian 对不同 external wrench 的映射结果。}
}
\]

这比背四个 anti 名字要深得多。

---

# 二十二、运动空间和力空间其实是互相正交的

现在可以再往深处看一步。

对于一个受约束机构，允许速度属于某个空间：

\[
\mathcal V.
\]

理想约束力必须满足：

\[
F^Tv=0
\qquad
\forall v\in\mathcal V.
\]

所以约束力属于：

\[
\mathcal V^\perp.
\]

也就是说：

\[
\boxed{
\text{允许速度空间}
\perp
\text{理想约束力空间}.
}
\]

在二维 IC 图里，这件抽象的线性代数事实居然变成了肉眼可见的几何：

\[
WC\rightarrow IC
\]

沿着 force reaction；

而 wheel center velocity：

\[
v_{WC}
\]

垂直它。

```text
             IC ●
                │\
     reaction ↑ │ \
                │  \
                │   O WC
                    ↘
                    velocity
```

所以那张不起眼的 suspension IC 图，实际上画的是：

\[
\boxed{
\text{运动空间与力空间的正交对偶}
}
\]

这已经不是“汽车几何小技巧”了。

这是分析力学和机器人学最核心的结构之一。

---

# 二十三、为什么悬架工程里经常“先算轨迹，再算力”？

现在答案应该非常自然了。

因为受约束系统里：

\[
\boxed{
\text{运动关系是力传递关系的前提。}
}
\]

你必须先知道：

\[
\delta r=J\delta q
\]

才知道：

\[
Q=J^TF.
\]

所以典型流程应该是：

## Step 1：建立几何约束

例如：

- arm lengths；
- chassis pickup points；
- upright pickup points。

写成：

\[
g(q)=0.
\]

---

## Step 2：求运动学

求：

\[
r_{WC}(q)
\]

以及：

\[
J(q)=\frac{\partial r}{\partial q}.
\]

二维里也可以通过：

\[
IC(q)
\]

来表达局部运动。

---

## Step 3：求有限轨迹

沿 suspension travel 扫描：

\[
q_0,q_1,q_2,\dots
\]

得到：

\[
IC(q)
\]

以及：

\[
WC(q).
\]

于是可以得到：

- wheel center path；
- wheelbase change；
- camber gain；
- toe change；
- motion ratio；
- roll center migration。

---

## Step 4：将力映射回广义坐标

对任意 tire force：

\[
F,
\]

计算：

\[
Q=J^TF.
\]

得到：

- jacking tendency；
- anti force；
- spring generalized load；
- damper load；
- link force。

---

## Step 5：再进入真正 dynamics

如果考虑 inertia：

\[
M(q)\ddot q
+
C(q,\dot q)\dot q
+
g(q)
=
Q.
\]

如果还有显式约束：

\[
\Phi(q)=0,
\]

则可以写：

\[
M\ddot q+C\dot q+g
=
Q+J_c^T\lambda.
\]

这里：

\[
\lambda
\]

正是 constraint force。

所以 anti-squat 的 IC construction，可以看成完整多体动力学在准静态、小运动、平面条件下的一种极其漂亮的降阶结果。

---

# 二十四、这也解释了为什么 suspension geometry 不是“只决定运动”，也不是“只决定力”

经常有人把悬架设计分成两部分：

> Kinematics 是一回事，forces 是另一回事。

其实没那么分裂。

真正准确的关系是：

\[
\boxed{
\text{Geometry}
\rightarrow
J
}
\]

而同一个：

\[
J
\]

同时决定：

### Kinematics

\[
\dot r=J\dot q
\]

### Statics

\[
Q=J^TF
\]

甚至进入 dynamics：

\[
M(q)\ddot q+\cdots=Q.
\]

所以 suspension geometry 的本质不是：

> “设计轮子怎么走。”

而是：

> **设计一个机械 transmission。**

它既 transmission motion，

也 transmission force。

这与机器人机械臂没有本质区别。

---

# 二十五、Motion Ratio 为什么会平方进入 Wheel Rate？

这里再看一个非常漂亮的旁证。

假设：

\[
q=z_w
\]

是 wheel travel。

弹簧压缩：

\[
x_s=x_s(z_w).
\]

定义 motion ratio：

\[
MR
=
\frac{dx_s}{dz_w}.
\]

弹簧力：

\[
F_s=k_sx_s.
\]

虚功守恒：

\[
F_w\delta z_w
=
F_s\delta x_s.
\]

所以：

\[
F_w
=
F_s
\frac{\delta x_s}{\delta z_w}.
\]

即：

\[
F_w=MRF_s.
\]

而：

\[
F_s=k_sx_s.
\]

又因为：

\[
x_s\approx MR\,z_w,
\]

所以：

\[
F_w
\approx
MR\cdot k_s\cdot MR\,z_w.
\]

于是：

\[
\boxed{
k_w
=
k_s MR^2.
}
\]

为什么 motion ratio 会平方？

因为：

> 第一个 MR 来自运动 Jacobian；
>
> 第二个 MR 来自 force Jacobian transpose。

也就是：

\[
\boxed{
J
\times
J^T.
}
\]

这条公式在赛车 suspension setup 里天天使用，但它背后竟然还是同一个故事。

---

# 二十六、IC 是“局部降维”

如果不用 IC，完整 double wishbone analysis 可以写一堆约束方程：

\[
g_1(q)=0,
\]

\[
g_2(q)=0,
\]

\[
g_3(q)=0.
\]

然后求 Jacobian null space：

\[
J_c(q)\dot q=0.
\]

再得到 upright 的 twist。

但 IC 做了一件特别漂亮的事情：

> 把这个局部约束解压缩成一个二维几何点。

从此：

\[
IC
\]

立刻告诉你：

- upright 当前转动中心；
- wheel center velocity direction；
- force reaction direction；
- side-view virtual swing arm；
- anti geometry。

所以 IC 其实是一个非常成功的**工程降维变量**。

它把一整个约束系统的局部 Jacobian 信息浓缩成一个点。

---

# 二十七、从“设计摆臂角度”升级成“设计 Jacobian”

这也改变了我们看 suspension optimization 的方式。

初学者会想：

> upper arm 应该多少度？
>
> lower arm 应该多少度？

更高一层的想法是：

> 我要把 IC 放在哪里？

再高一层，则是：

> **我想要什么样的 local Jacobian？**

例如我希望 acceleration 时：

\[
F_x
\]

映射出某个特定的：

\[
Q_{\rm suspension}.
\]

也就是希望：

\[
J^TF_x
\]

满足某个目标。

同时我还希望：

\[
J
\]

给出合适的：

- wheel trajectory；
- camber；
- toe；
- motion ratio。

于是 suspension design 可以写成：

\[
\min_{\text{geometry}}
J_{\rm cost}
\]

其中 geometry 决定：

\[
J(q).
\]

再由：

\[
J(q)
\]

同时计算 kinematic objectives 和 force objectives。

这已经和机器人 mechanism optimization 几乎完全同构了。

---

# 二十八、Anti-Squat 最终不是一根线，而是一个局部输入—输出映射

现在再问：

> Anti-squat 到底是什么？

最初我们会回答：

> 看 IC 和 WC 的连线。

再深入一点会说：

> 看这条线斜率形成的竖向 force component。

而用机器人语言，最凝练的说法其实是：

\[
\boxed{
\text{Anti-squat describes how longitudinal tire force couples into the suspension generalized coordinate through }J^T.
}
\]

也就是：

\[
F_x
\rightarrow
J^T
\rightarrow
Q_{\rm suspension}.
\]

所谓 anti-squat percentage，只是把这个几何 coupling 和整车 acceleration-induced pitch demand 做了归一化。

所以 anti-squat 不是一个独立的魔法参数。

它是：

\[
\boxed{
\text{constraint geometry}
+
\text{external force direction}
+
\text{vehicle reference geometry}
}
\]

共同形成的结果。

---

# 二十九、这条暗线其实一路通向更广的机械世界

现在回头，会发现很多原来看起来分散的知识突然接上了。

### 杠杆

\[
\delta W=0
\]

给出机械优势。

### 齿轮

角速度比决定扭矩比。

### 液压机构

位移比与力比互为倒数。

### 机器人

\[
\dot x=J\dot q,
\]

\[
\tau=J^TF.
\]

### 悬架 motion ratio

\[
k_w=k_sMR^2.
\]

### Anti-squat

wheel-center kinematics 决定 longitudinal force 到 vertical/generalized reaction 的映射。

### Instant Center

把局部 Jacobian 变成几何。

原来这些东西并不是七八门不同的知识。

它们讲的是同一句话：

\[
\boxed{
\text{机构规定怎样动，而“怎样动”反过来规定怎样传力。}
}
\]

---

# 三十、最终的那根“龙筋”

如果只留下五步，我会留下这五步。

## 1. Geometry creates constraints

\[
g(q)=0.
\]

机械结构先规定哪些运动不可能。

---

## 2. Constraints leave an allowed motion space

微分约束：

\[
J_c(q)\dot q=0.
\]

留下来的 null space 就是机构真正允许的运动。

---

## 3. Jacobian describes that motion

\[
\boxed{
\delta r=J\delta q
}
\]

它说：

> generalized coordinate 动一点，空间里的点怎么动？

二维悬架中：

\[
\boxed{
IC
}
\]

就是这件事极其优美的几何表达。

---

## 4. Virtual work turns motion into force transmission

\[
\delta W
=
F^T\delta r
=
F^TJ\delta q.
\]

所以：

\[
\boxed{
Q=J^TF.
}
\]

这说：

> 空间里的力通过机构，会在 generalized coordinates 上产生什么等效力？

---

## 5. Anti geometry is merely one manifestation

对于后独立悬架：

\[
WC\rightarrow IC
\]

决定当前 wheel-center 的运动约束。

因此也决定 longitudinal force 如何产生 vertical/generalized reaction。

于是：

\[
\boxed{
\text{IC}
\rightarrow
\text{wheel motion}
\rightarrow
\text{force line}
\rightarrow
\text{anti-squat}
}
\]

---

# 结语：真正高明的地方，不是会画 IC，而是知道为什么 IC 能算力

第一次学悬架，人会被各种线条吸引：

画 upper arm。

画 lower arm。

延长。

找到 IC。

连接 WC。

再画一条 anti-squat line。

最后得到一个百分比。

但如果停在这里，这套方法仍然像一种秘传手艺。

真正把它打通以后，会发现背后其实非常统一：

\[
\boxed{
\text{IC 首先是运动学对象，不是力学对象。}
}
\]

它首先回答：

> **这一瞬间，upright 怎样运动？**

因为：

\[
v_{WC}\perp IC-WC.
\]

然后理想约束反力又必须满足：

\[
R^Tv_{WC}=0.
\]

所以：

\[
R\parallel IC-WC.
\]

于是那根最初只是描述运动的线，突然又变成了描述力的线。

而连接这两件事的桥梁就是：

\[
\boxed{\text{虚功}}
\]

再把它写成现代工程数学：

\[
\boxed{
\delta r=J\delta q
}
\]

和：

\[
\boxed{
Q=J^TF.
}
\]

于是机器人学和悬架几何在这里真正汇合了：

> **Jacobian 说机构允许怎样动；Jacobian transpose 说力怎样沿机构逆向传播。**
>
> **IC 则把这个抽象的 Jacobian，在二维平面里画成了一根肉眼可见的几何关系。**

到这里再看 anti-squat，已经很难再把它理解成一条孤立的“赛车经验公式”。

它不过是一个更宏大的机械学结构，在赛车悬架上的一次投影。

而那个结构可以压缩成一句话：

\[
\boxed{
\text{先问怎么动，再问怎么传力。}
}
\]

这大概是理解一切受约束机械系统时，最值得带走的一句话。