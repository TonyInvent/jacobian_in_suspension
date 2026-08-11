# From Robot Jacobian to Racing Suspension: Virtual Work, Instant Centers, and Anti-Squat Are All the Same Story

Suspension geometry is full of terms that can easily pull you in:

- Instant Center, IC;
- anti-squat;
- anti-dive;
- anti-rise;
- anti-lift;
- side-view swing arm;
- force line;
- wheel center;
- contact patch.

When you first encounter them, it's easy to think this is a special geometry developed by automotive engineers: draw a few lines, find a few intersection points, and then use some empirical formulas to judge whether the vehicle will squat or dive.

But if you've studied robotics — especially Jacobians, constrained mechanisms, generalized coordinates, and virtual work — and then come back to look at all this, you'll suddenly realize:

> **Suspension geometry did not invent a new mechanics.**
>
> It is simply using an extraordinarily elegant geometric language to handle the very same problem that robotics deals with every day:
>
> **Given a constrained mechanism, what motions are allowed? If a force is applied somewhere, how does that force get transmitted through the constraints into a force somewhere else?**

And the thread running through all of it is:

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

In two-dimensional suspension, it can be further compressed into:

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

Once this chain is firmly established, anti-squat is no longer a diagram to be memorized — it becomes an almost inevitable result.

---

# 1. Before talking about "force," ask a more fundamental question: how can it even move?

We are accustomed to starting from Newton's second law:

\[
\mathbf F=m\mathbf a.
\]

Apply a force to a body, and it produces acceleration.

For a free particle, this way of thinking is very natural.

But what makes mechanical systems truly interesting is precisely this:

> **Mechanical systems are usually not free.**

A piston can only move along a cylinder.

A door can only rotate about its hinge.

The position of a robot end-effector is constrained by the lengths of individual joints and links.

A suspension upright cannot just go wherever it wants in space either.

Its motion is constrained by:

- the upper wishbone;
- the lower wishbone;
- the pushrod;
- the tie rod;
- the joints;
- the rigid link lengths;

all working together.

So when facing a suspension, the first question you should really ask is not:

> "How big is this force?"

but rather:

> **"In the current configuration, which direction is it even allowed to move in the next instant?"**

This step is pure **kinematics**.

There is no force yet.

But what is remarkable is:

**Once you figure out "what motion is allowed," the way force is transmitted has already been largely determined.**

---

# 2. Virtual displacement: don't ask "how much did it actually move," ask "how is it allowed to move"

Suppose there is a point \(P\) in a plane.

If it is completely free, then an infinitesimal displacement can be:

\[
\delta\mathbf r=
\begin{bmatrix}
\delta x\\
\delta z
\end{bmatrix},
\]

where \(\delta x,\delta z\) can be chosen independently.

But now install it into an ideal horizontal slide:

```text
──────────────────────────────
            ● P
          ←     →
       allowed motion
```

Then:

\[
\delta z=0.
\]

Only:

\[
\delta x
\]

is allowed.

Here

\[
\delta\mathbf r
\]

is called a **virtual displacement**.

"Virtual" does not mean it is fake.

Its real meaning is:

> Freeze time. In the current mechanism configuration, consider an infinitesimal possible displacement that satisfies all geometric constraints.

It is not asking:

> How much did the system actually move one second later?

It is asking:

> **What kind of infinitesimal motion does the current geometry permit?**

This is crucial.

Virtual displacement is, first and foremost, a **geometric concept**.

---

# 3. Why can constraint forces "disappear"?

Now apply a force in an arbitrary direction to the slider:

\[
\mathbf F=
\begin{bmatrix}
F_x\\
F_z
\end{bmatrix}.
\]

The virtual work is:

\[
\delta W
=
\mathbf F^T\delta\mathbf r.
\]

Expanding:

\[
\delta W
=
F_x\delta x+F_z\delta z.
\]

But because of the slide constraint:

\[
\delta z=0,
\]

so:

\[
\delta W=F_x\delta x.
\]

Where did that vertical component \(F_z\) go?

It did not disappear.

The slide produces a constraint reaction force that cancels it.

It is simply because this constraint reaction force is along a direction the system is **not allowed to move in**, so for the allowed virtual displacement:

\[
\delta W_{\rm constraint}=0.
\]

This is the greatest beauty of the virtual work method.

You don't need to first solve for exactly how much constraint reaction force the slide provides.

Virtual work automatically filters it out of the problem.

Thus we arrive at a very deep insight:

\[
\boxed{
\text{Ideal constraint forces exist, but they do no work on allowed virtual displacements.}
}
\]

Therefore, we can bypass a large number of internal constraint forces and study only:

- which motions are allowed;
- which external forces can do work along those motions.

---

# 4. The principle of virtual work: from "how it is allowed to move" inferring "how forces balance"

For an ideally constrained system, under static equilibrium:

\[
\boxed{
\delta W
=
\sum_i \mathbf F_i^T\delta\mathbf r_i
=
0
}
\]

And this equation must hold for **any virtual displacement satisfying the constraints**.

This statement looks very abstract, but what it really says is:

> If the system is in equilibrium, then if you "probe" along any infinitesimal motion it is allowed to undergo, the positive work and negative work done by all external forces must exactly cancel.

The lever is the simplest example.

Suppose:

```text
F_1 ↓                          ↑ F_2
    ●--------------------------●
          a        O       b
                  pivot
```

Under a small rotation \(\delta\theta\):

\[
\delta y_1=a\delta\theta,
\]

\[
\delta y_2=b\delta\theta.
\]

Virtual work:

\[
F_1\delta y_1
-
F_2\delta y_2
=0.
\]

Therefore:

\[
F_1a=F_2b.
\]

That is the familiar law of the lever.

But note the logical order here:

\[
\boxed{
\text{First obtain the displacement relationship from geometry}
}
\]

and only then:

\[
\boxed{
\text{Obtain the force relationship from virtual work}
}
\]

This sentence already captures the core idea of suspension geometry design.

---

# 5. Robotics enters the scene: why can one degree of freedom determine two-dimensional motion?

Consider a mechanism with only one generalized coordinate:

\[
q.
\]

For example, one robot joint angle:

\[
q=\theta.
\]

The position of some spatial point \(P\) is written as:

\[
\mathbf r(q)=
\begin{bmatrix}
x(q)\\
z(q)
\end{bmatrix}.
\]

Notice:

Apparently \(P\) has two coordinates \(x,z\).

But:

\[
x=x(q),\qquad z=z(q).
\]

It actually has only one degree of freedom.

Because once \(q\) is determined, \(x,z\) are determined together.

If the mechanism undergoes an infinitesimal change:

\[
q\rightarrow q+\delta q,
\]

then:

\[
\delta\mathbf r
=
\frac{\partial\mathbf r}{\partial q}\delta q.
\]

Define:

\[
J(q)
=
\frac{\partial\mathbf r}{\partial q},
\]

so:

\[
\boxed{
\delta\mathbf r=J(q)\delta q.
}
\]

For a point in two dimensions:

\[
J=
\begin{bmatrix}
dx/dq\\
dz/dq
\end{bmatrix}.
\]

This is the most basic meaning of the Jacobian:

> **If the generalized coordinate moves a little, how does a point in space move?**

So the Jacobian is first and foremost a **kinematic mapping**.

---

# 6. The column of the Jacobian is essentially the "allowed motion direction"

If:

\[
J=
\begin{bmatrix}
a\\
b
\end{bmatrix},
\]

then:

\[
\delta x=a\delta q,
\]

\[
\delta z=b\delta q.
\]

Therefore:

\[
\frac{\delta z}{\delta x}
=
\frac{b}{a}.
\]

In other words, the Jacobian already tells us:

\[
\boxed{
\text{the instantaneous tangent direction of point P's trajectory}
}
\]

Note: it is the **tangent**.

Not the entire trajectory.

This is local differential information.

Just as knowing

\[
\frac{dy}{dx}
\]

does not directly tell you the entire function \(y(x)\) — but if you know the derivative field at every point, you can integrate to get the entire curve.

This is one of the most important prerequisite ideas for understanding the Instant Center.

---

# 7. Circular motion makes the Jacobian clearest

Consider a swing arm of length \(L\):

\[
\mathbf r(\theta)
=
\begin{bmatrix}
L\cos\theta\\
L\sin\theta
\end{bmatrix}.
\]

Jacobian:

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

And the direction of the link itself is:

\[
\mathbf r=
\begin{bmatrix}
L\cos\theta\\
L\sin\theta
\end{bmatrix}.
\]

Their dot product:

\[
\mathbf r^TJ=0.
\]

So:

\[
J\perp\mathbf r.
\]

This says nothing more than:

> The instantaneous velocity of the link tip is perpendicular to the link.

The tangent of circular motion is perpendicular to the radius.

But here a very interesting relationship appears for the first time:

\[
\boxed{
\text{"The line from the center of rotation to the moving point"}
\perp
\text{"the allowed motion direction"}
}
\]

We will soon discover:

This is precisely the source of all the magic in the suspension IC–WC line.

---

# 8. Why can the Jacobian suddenly be used to compute forces?

Now apply an external force at point \(P\):

\[
\mathbf F.
\]

It does work on a virtual displacement:

\[
\delta W
=
\mathbf F^T\delta\mathbf r.
\]

And:

\[
\delta\mathbf r
=
J\delta q.
\]

So:

\[
\delta W
=
\mathbf F^T J\delta q.
\]

On the other hand, we define a generalized force \(Q\) on the generalized coordinate \(q\) such that:

\[
\delta W
=
Q^T\delta q.
\]

Because both expressions describe **the same physical work**:

\[
Q^T\delta q
=
\mathbf F^T J\delta q.
\]

Thus:

\[
\boxed{
Q=J^T\mathbf F.
}
\]

This is that extremely famous formula from robotics:

\[
\boxed{
\tau=J^TF.
}
\]

Looking at it now, you should no longer see it as a robotics formula to be memorized.

What it really says is:

> **The same mechanical work, expressed in different coordinate frames, must remain invariant.**

Therefore:

\[
\boxed{
J:\quad \text{motion mapping}
}
\]

and:

\[
\boxed{
J^T:\quad \text{force mapping}
}
\]

This is a natural dual relationship.

---

# 9. Why does motion use \(J\) but force uses \(J^T\)?

Suppose a robot has one degree of freedom \(q\), but the end-effector point lives in two-dimensional space.

Then:

\[
J:
\mathbb R^1\rightarrow\mathbb R^2.
\]

It turns

\[
\delta q
\]

into

\[
\begin{bmatrix}
\delta x\\
\delta z
\end{bmatrix}.
\]

And force must go the other way:

\[
\begin{bmatrix}
F_x\\
F_z
\end{bmatrix}
\]

mapped into a generalized force:

\[
Q.
\]

Therefore:

\[
J^T:
\mathbb R^2\rightarrow\mathbb R^1.
\]

This is not a coincidence of linear algebra.

It is forced by the bilinear form:

\[
\delta W=F^T\delta r.
\]

It can be captured in a very beautiful sentence:

> **Motion goes forward through the Jacobian; force, traveling upstream against the same mechanism, goes through the Jacobian transpose.**

---

# 10. A suspension is really just a robot mechanism

Now we finally come back to the car.

Don't think about anti-squat first.

First, think of the rear suspension as a robot.

The upright is the "end-effector."

The chassis is the robot base.

The upper wishbone and lower wishbone are links.

The ball joints are joints.

The wheel center is a special point on the upright.

Then the suspension kinematics problem is:

> When the suspension compresses a little \(dq\), how much does the wheel center move forward/backward and upward/downward in side view?

Write:

\[
\mathbf r_{WC}(q)
=
\begin{bmatrix}
x_{WC}(q)\\
z_{WC}(q)
\end{bmatrix}.
\]

Then:

\[
J_{WC}
=
\begin{bmatrix}
dx_{WC}/dq\\
dz_{WC}/dq
\end{bmatrix}.
\]

Once this Jacobian is known:

\[
\boxed{
\text{wheel motion is known}
}
\]

And at the same time, from:

\[
Q=J^TF,
\]

the effect of tire longitudinal force on suspension travel is also known.

Therefore:

\[
\boxed{
\text{Suspension kinematics and suspension force transmission are simply two sides of the same Jacobian.}
}
\]

This is where robotics delivers its most devastating insight to suspension design.

---

# 11. Why do suspension engineers like to draw ICs, while roboticists like to write Jacobians?

Because for two-dimensional rigid-body motion, there is an extraordinarily convenient geometric fact:

> At any given instant, any planar rigid-body motion can be equivalently regarded as pure rotation about some single point.

That point is:

\[
\boxed{\text{Instant Center}}
\]

Suppose the upright's current IC is:

```text
                   ● IC
                  /
                 /
                /
               O WC
```

Then the upright can currently be regarded as:

> instantaneously rotating about IC.

Thus the wheel center velocity:

\[
\mathbf v_{WC}
=
\boldsymbol\omega
\times
(\mathbf r_{WC}-\mathbf r_{IC}).
\]

Hence:

\[
\boxed{
\mathbf v_{WC}
\perp
\overrightarrow{IC\,WC}.
}
\]

So:

\[
IC\rightarrow WC
\]

this line actually already tells you:

\[
\boxed{
\text{the currently allowed motion direction of the wheel center}
}
\]

It is completely equivalent information to the direction of the Jacobian.

Therefore we can say:

\[
\boxed{
\text{The IC is the geometric expression of the Jacobian of a 2D mechanism.}
}
\]

This sentence is worth chewing on repeatedly.

---

# 12. Why can a double wishbone find the IC through two swing arms?

Look at a double wishbone from side view.

The upper arm provides an instantaneous rotational constraint.

The lower arm also provides an instantaneous rotational constraint.

Extend the side-view axes of the upper arm and lower arm:

```text
 upper arm  ─────────╲
                      ╲
                       ╲
                        ● IC
                       ╱
                      ╱
 lower arm  ─────────╱
```

The intersection of the two lines is the side-view IC of the upright.

Why?

Because the upper arm constrains the instantaneous velocity of the corresponding point on the upright to be perpendicular to the upper arm.

The lower arm likewise requires the velocity of another point to be perpendicular to the lower arm.

The only planar rigid-body motion that can simultaneously satisfy both velocity constraints is that the upright rotates, at this instant, about the intersection of the two constraint lines.

So:

\[
\boxed{
\text{The IC is not "drawing-by-experience."}
}
\]

It is the geometric result after jointly solving multiple velocity constraints.

In the language of robotics, we are solving for the allowed velocity space of:

\[
J_c(q)\dot q=0.
\]

Automotive engineers did not write out the matrix.

They drew the result as a single point:

\[
IC.
\]

---

# 13. Does the IC determine the motion trajectory?

We need to be very precise here.

The answer is:

> **The IC determines the instantaneous tangent of the trajectory, but one IC alone cannot determine the complete finite-travel trajectory.**

If the IC were forever fixed, then

\[
WC
\]

would of course trace a circle around it.

But after a real double-wishbone suspension moves:

- the upper arm angle changes;
- the lower arm angle changes;
- the intersection of the two extended lines also changes.

So:

\[
IC=IC(q).
\]

Therefore the actual motion trajectory of the suspension should be understood as:

\[
q_0
\rightarrow IC(q_0)
\rightarrow \text{current tangent}
\]

Move a little:

\[
q_1
\rightarrow IC(q_1)
\rightarrow \text{new tangent}
\]

Move a little more:

\[
q_2
\rightarrow IC(q_2)
\rightarrow \text{new tangent}.
\]

Continuously integrating these local tangents eventually yields the complete wheel-center trajectory.

This is exactly the same idea as differential equations:

\[
\boxed{
\text{Local derivative}
\rightarrow
\text{Integration}
\rightarrow
\text{Global trajectory}
}
\]

So the IC is a **differential-geometric object**.

It is not a fixed "revolute hinge."

---

# 14. Finally arriving at Anti-Squat: why the WC–IC line?

Consider an independent rear suspension, with the differential fixed to the chassis and drive force transmitted to the wheel hub via half-shafts.

In side view:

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

For the anti-squat construction of the drive force, we care about the geometry from WC to IC.

Why?

Because:

\[
WC
\]

has its currently allowed motion direction perpendicular to:

\[
IC-WC.
\]

That is:

\[
\delta\mathbf r_{WC}
\perp
(IC-WC).
\]

Now imagine applying a horizontal longitudinal force \(F_x\) at WC.

Will this force "push on suspension travel"?

It depends on the projection of

\[
F_x
\]

onto the allowed motion direction.

That is:

\[
Q=J^TF.
\]

If the allowed motion direction of the wheel center has a longitudinal component:

\[
\frac{dx_{WC}}{dq}\neq0,
\]

then

\[
F_x
\]

will produce a generalized suspension force.

This is the essential geometric coupling behind anti-squat.

---

# 15. Why does the suspension reaction force line point to the IC?

This is one of the most beautiful steps in the entire theory.

We know:

\[
\mathbf v_{WC}
\perp
(IC-WC).
\]

For an ideal constraint reaction force \(\mathbf R\), because it cannot do work along the allowed motion direction:

\[
\mathbf R^T\mathbf v_{WC}=0.
\]

So:

\[
\mathbf R\perp\mathbf v_{WC}.
\]

And:

\[
IC-WC\perp\mathbf v_{WC}.
\]

Therefore:

\[
\boxed{
\mathbf R\parallel(IC-WC).
}
\]

This is why various suspension textbooks directly draw:

```text
             IC ●
               /
              /
             /
            O WC
       force line
```

and then say that the suspension reaction is along this line.

It is not an empirical rule.

It is a direct consequence of:

\[
\boxed{
\text{IC kinematics}
+
\text{virtual work}.
}
\]

---

# 16. Where does the vertical force for anti-squat come from?

Let:

\[
IC-WC
\]

make an angle \(\alpha\) with the horizontal.

Denote the reaction along the force line as \(R\).

Then:

\[
R_x=R\cos\alpha,
\]

\[
R_z=R\sin\alpha.
\]

If longitudinal force balance requires:

\[
R_x=F_x,
\]

then:

\[
R=\frac{F_x}{\cos\alpha}.
\]

Therefore:

\[
R_z
=
\frac{F_x}{\cos\alpha}\sin\alpha.
\]

Giving:

\[
\boxed{
R_z=F_x\tan\alpha.
}
\]

This is the vertical chassis reaction that suspension geometry "squeezes out" of the longitudinal tire force.

If this vertical reaction direction happens to resist rear compression:

\[
\boxed{\text{anti-squat}}
\]

If it instead increases rear compression:

\[
\boxed{\text{pro-squat}}
\]

So anti-squat does not mean the suspension generates a magical upward force out of nowhere.

What it really means is:

> **Longitudinal tire force, after passing through a constrained mechanism, is forced — because the force path is inclined — to simultaneously produce a vertical reaction component.**

It's just like a diagonal brace.

You push it horizontally, yet it produces a vertical reaction at the support.

---

# 17. Switch to the Jacobian and re-derive the same result

Suppose we choose suspension travel \(q\) as the generalized coordinate.

Wheel center:

\[
\mathbf r_{WC}(q)
=
\begin{bmatrix}
x(q)\\
z(q)
\end{bmatrix}.
\]

Then:

\[
J=
\begin{bmatrix}
dx/dq\\
dz/dq
\end{bmatrix}.
\]

The wheel center experiences:

\[
F=
\begin{bmatrix}
F_x\\
F_z
\end{bmatrix}.
\]

Generalized force:

\[
Q
=
J^TF.
\]

Expanding:

\[
\boxed{
Q=
\frac{dx}{dq}F_x
+
\frac{dz}{dq}F_z.
}
\]

Now suppose that in some state suspension travel is not excited, i.e., the corresponding generalized force is balanced:

\[
Q=0.
\]

Then:

\[
\frac{dx}{dq}F_x
+
\frac{dz}{dq}F_z
=0.
\]

Giving:

\[
F_z
=
-
F_x
\frac{dx/dq}{dz/dq}.
\]

That is:

\[
\boxed{
F_z
=
-
F_x
\frac{dx}{dz}.
}
\]

And the IC geometry exactly gives:

\[
\frac{dx}{dz}.
\]

So the suspension engineer's IC construction and the roboticist's:

\[
J^TF
\]

are in fact doing the exact same thing.

One is drawing lines.

The other is multiplying matrices.

---

# 18. Thus we can re-understand the "anti-squat line"

Now we no longer need to treat the anti-squat percentage as a mysterious formula.

When the vehicle accelerates, because the CG is above the ground, a pitch moment is generated.

For the vehicle:

\[
M_{\text{pitch}}
\sim
ma_xh.
\]

This pitch tendency will cause:

- front rise;
- rear squat.

If the rear suspension geometry can produce an upward geometric reaction from the longitudinal force \(F_x\):

\[
F_{\text{geo},z},
\]

it shoulders a portion of the pitch reaction that would otherwise need to be established by spring compression.

So:

\[
\boxed{
\text{anti-squat percentage}
}
\]

is essentially comparing:

\[
\text{geometry-generated anti moment}
\]

with:

\[
\text{vehicle acceleration pitch moment}.
\]

100% anti-squat means, under ideal quasi-static conditions:

> The geometry reaction is already sufficient to shoulder the entire portion corresponding to rear squat; rear spring compression is no longer needed to build up that reaction.

But again, emphasize:

\[
\boxed{
\text{100\% anti-squat}
\neq
\text{zero weight transfer}.
}
\]

The whole vehicle still satisfies:

\[
\Delta F_z
=
\frac{ma_xh}{L}.
\]

What changes is:

\[
\boxed{
\text{force path}
}
\]

not:

\[
\boxed{
\text{whole-car momentum balance}.
}
\]

---

# 19. A very interesting degree of freedom: the same anti-squat can have infinitely many ICs

This is a beautiful geometric degree of freedom in suspension design.

Anti-squat is mainly determined by the **slope** of:

\[
WC\rightarrow IC.
\]

If you specify:

\[
\tan\alpha=k,
\]

then all ICs satisfying:

\[
z_{IC}-z_{WC}
=
k(x_{IC}-x_{WC})
\]

have the same WC–IC direction.

So:

```text
                            ● IC_3
                         /
                      ● IC_2
                   /
                ● IC_1
             /
          O WC
```

\(IC_1,IC_2,IC_3\) can all have the same anti-squat.

Therefore:

\[
\boxed{
\text{One anti-squat target does not uniquely determine the IC.}
}
\]

It only fixes a direction.

The IC can still move forward and backward along this ray.

This is a very valuable residual design degree of freedom.

---

# 20. Why can this degree of freedom also be used to design another anti characteristic?

Because the braking construction and the driving construction don't necessarily start from the same point.

For what we discussed earlier:

- four-wheel independent suspension;
- chassis-mounted differential;
- outboard brake caliper mounted on upright;

the driving anti construction is often related to:

\[
WC.
\]

While the geometric construction for braking force involves:

\[
CP
\]

(contact patch).

Thus one IC:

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

simultaneously defines two different rays:

\[
WC\rightarrow IC
\]

and:

\[
CP\rightarrow IC.
\]

If we move the IC along the fixed anti-squat WC ray:

\[
IC_1\rightarrow IC_2\rightarrow IC_3,
\]

then:

\[
\angle(WC-IC)
\]

stays unchanged.

But:

\[
\angle(CP-IC)
\]

will change.

So:

\[
\boxed{
\text{While keeping one anti property unchanged, you can tune another anti property.}
}
\]

This is why the IC is a two-dimensional design variable, not just a simple "angle."

It simultaneously possesses:

- direction;
- distance.

And different force constructions exploit these two degrees of freedom.

This already has the flavor of optimization design.

---

# 21. From the robotics viewpoint, this is really "same Jacobian, different wrench"

There is an even more unified formulation in robotics.

The suspension geometry determines the current Jacobian:

\[
J(q).
\]

But the vehicle can be in different operating conditions:

### Acceleration

Apply:

\[
F_{\rm drive}.
\]

Then:

\[
Q_{\rm drive}
=
J^TF_{\rm drive}.
\]

### Braking

Apply:

\[
F_{\rm brake}.
\]

Then:

\[
Q_{\rm brake}
=
J^TF_{\rm brake}.
\]

Same mechanism.

Different external forces.

Different generalized reactions.

So the so-called:

- anti-squat;
- anti-rise;
- anti-dive;
- anti-lift;

can be fully understood as:

\[
\boxed{
\text{The mapping results of the same suspension Jacobian on different external wrenches.}
}
\]

This goes far deeper than memorizing four anti names.

---

# 22. Motion space and force space are actually mutually orthogonal

Now we can look one step deeper.

For a constrained mechanism, allowed velocities belong to some space:

\[
\mathcal V.
\]

Ideal constraint forces must satisfy:

\[
F^Tv=0
\qquad
\forall v\in\mathcal V.
\]

So constraint forces belong to:

\[
\mathcal V^\perp.
\]

That is:

\[
\boxed{
\text{Allowed velocity space}
\perp
\text{Ideal constraint force space}.
}
\]

In the two-dimensional IC diagram, this abstract linear-algebra fact actually becomes visible geometry:

\[
WC\rightarrow IC
\]

is along the force reaction;

while the wheel center velocity:

\[
v_{WC}
\]

is perpendicular to it.

```text
             IC ●
                │\
     reaction ↑ │ \
                │  \
                │   O WC
                    ↘
                    velocity
```

So that unassuming suspension IC diagram actually depicts:

\[
\boxed{
\text{The orthogonal duality of motion space and force space}
}
\]

This is no longer a "little automotive geometry trick."

This is one of the most central structures of analytical mechanics and robotics.

---

# 23. Why does suspension engineering often "first compute trajectories, then compute forces"?

The answer should now be very natural.

Because in a constrained system:

\[
\boxed{
\text{The motion relationship is the prerequisite for the force-transmission relationship.}
}
\]

You must first know:

\[
\delta r=J\delta q
\]

before you can know:

\[
Q=J^TF.
\]

So the typical workflow should be:

## Step 1: Establish geometric constraints

For example:

- arm lengths;
- chassis pickup points;
- upright pickup points.

Write as:

\[
g(q)=0.
\]

---

## Step 2: Solve kinematics

Find:

\[
r_{WC}(q)
\]

and:

\[
J(q)=\frac{\partial r}{\partial q}.
\]

In 2D it can also be expressed through:

\[
IC(q)
\]

to represent local motion.

---

## Step 3: Compute finite trajectories

Sweep along suspension travel:

\[
q_0,q_1,q_2,\dots
\]

obtaining:

\[
IC(q)
\]

and:

\[
WC(q).
\]

From this you can obtain:

- wheel center path;
- wheelbase change;
- camber gain;
- toe change;
- motion ratio;
- roll center migration.

---

## Step 4: Map forces back to generalized coordinates

For any tire force:

\[
F,
\]

compute:

\[
Q=J^TF.
\]

Obtain:

- jacking tendency;
- anti force;
- spring generalized load;
- damper load;
- link force.

---

## Step 5: Then enter true dynamics

If inertia is considered:

\[
M(q)\ddot q
+
C(q,\dot q)\dot q
+
g(q)
=
Q.
\]

If explicit constraints are also present:

\[
\Phi(q)=0,
\]

then we can write:

\[
M\ddot q+C\dot q+g
=
Q+J_c^T\lambda.
\]

Here:

\[
\lambda
\]

is precisely the constraint force.

So the anti-squat IC construction can be seen as an extraordinarily elegant reduced-order result of full multibody dynamics under quasi-static, small-motion, planar conditions.

---

# 24. This also explains why suspension geometry is not "only about motion" and not "only about forces"

People often divide suspension design into two parts:

> Kinematics is one thing, forces are another.

It's actually not that split.

The truly accurate relationship is:

\[
\boxed{
\text{Geometry}
\rightarrow
J
}
\]

And the same:

\[
J
\]

simultaneously determines:

### Kinematics

\[
\dot r=J\dot q
\]

### Statics

\[
Q=J^TF
\]

and even enters dynamics:

\[
M(q)\ddot q+\cdots=Q.
\]

So the essence of suspension geometry is not:

> "Designing where the wheel goes."

It is:

> **Designing a mechanical transmission.**

It transmits motion,

and it transmits force.

This is not fundamentally different from a robot manipulator.

---

# 25. Why does Motion Ratio enter Wheel Rate squared?

Here is another very beautiful piece of supporting evidence.

Suppose:

\[
q=z_w
\]

is wheel travel.

Spring compression:

\[
x_s=x_s(z_w).
\]

Define motion ratio:

\[
MR
=
\frac{dx_s}{dz_w}.
\]

Spring force:

\[
F_s=k_sx_s.
\]

Virtual work conservation:

\[
F_w\delta z_w
=
F_s\delta x_s.
\]

So:

\[
F_w
=
F_s
\frac{\delta x_s}{\delta z_w}.
\]

That is:

\[
F_w=MR\,F_s.
\]

And:

\[
F_s=k_sx_s.
\]

Also because:

\[
x_s\approx MR\,z_w,
\]

so:

\[
F_w
\approx
MR\cdot k_s\cdot MR\,z_w.
\]

Thus:

\[
\boxed{
k_w
=
k_s MR^2.
}
\]

Why does the motion ratio appear squared?

Because:

> The first MR comes from the motion Jacobian;
>
> The second MR comes from the force Jacobian transpose.

That is:

\[
\boxed{
J
\times
J^T.
}
\]

This formula is used every day in race car suspension setup, yet behind it is still the very same story.

---

# 26. The IC is "local dimensionality reduction"

Without the IC, a full double-wishbone analysis would involve writing a pile of constraint equations:

\[
g_1(q)=0,
\]

\[
g_2(q)=0,
\]

\[
g_3(q)=0.
\]

Then finding the Jacobian null space:

\[
J_c(q)\dot q=0.
\]

And then obtaining the twist of the upright.

But the IC does something particularly beautiful:

> It decompresses this local constraint solution into a single two-dimensional geometric point.

From then on:

\[
IC
\]

immediately tells you:

- the upright's current center of rotation;
- the wheel center velocity direction;
- the force reaction direction;
- the side-view virtual swing arm;
- the anti geometry.

So the IC is actually a very successful **engineering dimensionality-reduction variable**.

It condenses the local Jacobian information of an entire constraint system into a single point.

---

# 27. Upgrading from "designing arm angles" to "designing the Jacobian"

This also changes the way we view suspension optimization.

A beginner thinks:

> What angle should the upper arm be?
>
> What angle should the lower arm be?

A level higher:

> Where should I put the IC?

One level higher still:

> **What kind of local Jacobian do I want?**

For example, during acceleration I want:

\[
F_x
\]

to map to some specific:

\[
Q_{\rm suspension}.
\]

That is, I want:

\[
J^TF_x
\]

to meet a certain target.

At the same time, I also want:

\[
J
\]

to give suitable:

- wheel trajectory;
- camber;
- toe;
- motion ratio.

Thus suspension design can be written as:

\[
\min_{\text{geometry}}
J_{\rm cost}
\]

where the geometry determines:

\[
J(q).
\]

And from:

\[
J(q)
\]

we simultaneously compute kinematic objectives and force objectives.

This is already almost completely isomorphic to robot mechanism optimization.

---

# 28. Anti-Squat, in the end, is not a line — it is a local input–output mapping

Now ask again:

> What exactly is anti-squat?

Initially we would answer:

> Look at the line connecting IC and WC.

A bit deeper, we'd say:

> Look at the vertical force component formed by the slope of that line.

And using the language of robotics, the most concise statement is actually:

\[
\boxed{
\text{Anti-squat describes how longitudinal tire force couples into the suspension generalized coordinate through }J^T.
}
\]

That is:

\[
F_x
\rightarrow
J^T
\rightarrow
Q_{\rm suspension}.
\]

The so-called anti-squat percentage is merely a normalization of this geometric coupling against the vehicle's acceleration-induced pitch demand.

So anti-squat is not an independent magic parameter.

It is the combined result of:

\[
\boxed{
\text{constraint geometry}
+
\text{external force direction}
+
\text{vehicle reference geometry}.
}
\]

---

# 29. This thread leads all the way into the broader mechanical world

Looking back now, many pieces of knowledge that originally seemed scattered suddenly connect.

### Lever

\[
\delta W=0
\]

gives mechanical advantage.

### Gears

Angular velocity ratio determines torque ratio.

### Hydraulic mechanisms

Displacement ratio and force ratio are reciprocals.

### Robotics

\[
\dot x=J\dot q,
\]

\[
\tau=J^TF.
\]

### Suspension motion ratio

\[
k_w=k_sMR^2.
\]

### Anti-squat

Wheel-center kinematics determines the mapping from longitudinal force to vertical/generalized reaction.

### Instant Center

Turns the local Jacobian into geometry.

It turns out these are not seven or eight different domains of knowledge.

They all tell the same single story:

\[
\boxed{
\text{The mechanism dictates how it can move, and "how it can move" in turn dictates how force is transmitted.}
}
\]

---

# 30. The final "dragon's spine"

If only five steps could remain, I would keep these five.

## 1. Geometry creates constraints

\[
g(q)=0.
\]

The mechanical structure first stipulates which motions are impossible.

---

## 2. Constraints leave an allowed motion space

Differential constraints:

\[
J_c(q)\dot q=0.
\]

The remaining null space is the motion the mechanism truly allows.

---

## 3. Jacobian describes that motion

\[
\boxed{
\delta r=J\delta q
}
\]

It says:

> When the generalized coordinate moves a little, how do points in space move?

In 2D suspension:

\[
\boxed{
IC
}
\]

is the extraordinarily elegant geometric expression of this fact.

---

## 4. Virtual work turns motion into force transmission

\[
\delta W
=
F^T\delta r
=
F^TJ\delta q.
\]

So:

\[
\boxed{
Q=J^TF.
}
\]

This says:

> Through the mechanism, what equivalent force do spatial forces produce on the generalized coordinates?

---

## 5. Anti geometry is merely one manifestation

For an independent rear suspension:

\[
WC\rightarrow IC
\]

determines the current wheel-center motion constraint.

And therefore also determines how longitudinal force produces vertical/generalized reaction.

Thus:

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

# Epilogue: What's truly brilliant is not knowing how to draw the IC, but knowing why the IC can be used to compute forces

The first time you study suspension, you'll be drawn to all kinds of lines:

Draw the upper arm.

Draw the lower arm.

Extend them.

Find the IC.

Connect to WC.

Draw an anti-squat line.

Finally get a percentage.

But if you stop here, this set of methods still feels like a kind of secret craft.

Once you really break through, you discover that behind it all is something deeply unified:

\[
\boxed{
\text{The IC is first and foremost a kinematic object, not a force object.}
}
\]

It first answers:

> **At this instant, how does the upright move?**

Because:

\[
v_{WC}\perp IC-WC.
\]

Then the ideal constraint reaction force must satisfy:

\[
R^Tv_{WC}=0.
\]

So:

\[
R\parallel IC-WC.
\]

Thus the very same line that initially just described motion suddenly also becomes a line that describes force.

And the bridge connecting these two things is:

\[
\boxed{\text{Virtual Work}}
\]

Writing it in modern engineering mathematics:

\[
\boxed{
\delta r=J\delta q
}
\]

and:

\[
\boxed{
Q=J^TF.
}
\]

And here robotics and suspension geometry truly converge:

> **The Jacobian says how the mechanism is allowed to move; the Jacobian transpose says how force propagates backward through the mechanism.**
>
> **The IC, in turn, renders this abstract Jacobian, in the two-dimensional plane, as a geometric relationship visible to the naked eye.**

At this point, looking at anti-squat again, it is hard to still understand it as an isolated "racing empirical formula."

It is nothing more than a single projection, onto a racing suspension, of a much grander structure in mechanics.

And that structure can be compressed into one sentence:

\[
\boxed{
\text{First ask how it moves, then ask how force is transmitted.}
}
\]

That is probably the single sentence most worth taking away when trying to understand any constrained mechanical system.
