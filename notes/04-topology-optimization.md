# Topology Optimization as AI-Driven Design

*Design-Time Intelligence for Autonomous Robotic Systems*

Dr. Vijay Raghavan

> [!WARNING]
> Draft notes written from the lecture slides. Not yet reviewed by the instructor.

These notes treat topology optimization (TO) as intelligence that runs once, at design time, and is then stored in the geometry of a part. We derive the standard method, test the lecture's claim that TO behaves like a learning agent, and then turn to robotics and manufacturing.

Two notebooks go with this lecture:

- [`04-topology-optimization-as-ai.ipynb`](../notebooks/04-topology-optimization-as-ai.ipynb) works through the TO-as-AI argument with interactive demos.
- [`04-topology-optimization-lab.ipynb`](../notebooks/04-topology-optimization-lab.ipynb) is a hands-on lab: a cantilever, Heaviside projection, SIMP vs. RAMP, and a design challenge.

## 1 Reframing Autonomy

Traditional robotics AI asks: *how should the robot act?* It answers with sensors, processors and control loops running all the time. Design-time AI asks: *what if the robot does not need to decide at all?* If the body is shaped so that the right behavior follows from physics, part of the control problem disappears.

The deck's example is passive stability: a shape can keep a robot upright with no feedback loop, no sensors and no power.

> [!NOTE]
> **Key idea**
>
> Run-time AI handles control and adaptation. Design-time AI handles morphology and physics. Some of a robot's intelligence can move from software into shape.

## 2 What Topology Optimization Does

TO answers the question: *given a design region, loads, supports and a material budget, where should material go?* Unlike sizing or shape optimization, it can create and remove holes, so it changes the *topology* (the connectivity) of the part.

The design region is divided into $N$ finite elements. Each element $e$ gets a density $\rho_e$ between 0 (void) and 1 (solid). The design is the vector $\boldsymbol{\rho} = (\rho_1, \dots, \rho_N)$, and $N$ can reach millions.

The deck calls the process the *TO learning loop*: **propose** a design, **simulate** the physics with a finite-element solve, **evaluate** the objective and constraints, and **update** the design using gradients. The loop repeats until the design stops changing.

## 3 The Minimum-Compliance Problem

The classic problem is to make a structure as stiff as possible with a fixed amount of material. Stiffness is measured by **compliance**, the work done by the applied loads. Low compliance means small displacements, which means a stiff structure.

After discretization, linear elasticity becomes $\mathbf{K}(\boldsymbol{\rho})\mathbf{U} = \mathbf{F}$, where $\mathbf{K}$ is the global stiffness matrix, $\mathbf{U}$ the nodal displacements and $\mathbf{F}$ the applied loads. The problem is:

$$
\min_{\boldsymbol{\rho}} \; c(\boldsymbol{\rho}) = \mathbf{F}^{T}\mathbf{U} = \mathbf{U}^{T}\mathbf{K}(\boldsymbol{\rho})\mathbf{U}
$$

subject to

$$
\mathbf{K}(\boldsymbol{\rho})\mathbf{U} = \mathbf{F}, \qquad \sum_{e=1}^{N} v_e \rho_e \le V^{*}, \qquad 0 \le \rho_e \le 1 .
$$

Here $v_e$ is the volume of element $e$ and $V^{*}$ is the material budget, often given as a volume fraction such as 50%. The two forms of $c$ are equal because $\mathbf{K}\mathbf{U} = \mathbf{F}$.

$\mathbf{K}$ is assembled from element matrices. If $\mathbf{k}_0$ is the stiffness matrix of an element with unit Young's modulus, element $e$ contributes $E(\rho_e)\,\mathbf{k}_0$, and the compliance is a sum over elements:

$$
c = \sum_{e} E(\rho_e)\, \mathbf{u}_e^{T}\mathbf{k}_0\mathbf{u}_e ,
$$

where $\mathbf{u}_e$ holds the displacements of element $e$'s nodes. The open question is how $E$ should depend on $\rho_e$.

Part 1 of the lab notebook sets up this problem for a cantilever with 50% material. Run it and watch the compliance fall as the design forms.

## 4 Penalization: SIMP and RAMP

### 4.1 The problem with gray material

The real problem is discrete: each element is solid or void. With millions of elements it cannot be solved by enumeration, so we relax it, letting $\rho_e$ vary in $[0,1]$ and using gradients. The relaxation has a cost. If stiffness were proportional to density, the optimizer would happily use "gray" elements of intermediate density, which cannot be built.

### 4.2 SIMP

The **Solid Isotropic Material with Penalization** (SIMP) model makes gray material a bad deal:

$$
E(\rho_e) = E_{\min} + \rho_e^{\,p}\,(E_0 - E_{\min}) .
$$

$E_0$ is the modulus of solid material. $E_{\min}$ is a small positive value, such as $10^{-9}E_0$, that keeps $\mathbf{K}$ from becoming singular where material is removed. The exponent $p$ is the **penalty**, usually 3. (The lab notebook calls the penalty $\eta$. These notes use $p$ and keep $\eta$ for the projection threshold.)

Why does $p > 1$ push the design to 0 and 1? The volume constraint charges each element in proportion to $\rho_e$, but the stiffness it buys grows as $\rho_e^{\,p}$. Intermediate densities cost a lot of material for little stiffness, so the optimizer learns to avoid them.

> [!NOTE]
> **Worked example: the price of gray**
>
> Take $p = 3$ and ignore $E_{\min}$. At $\rho = 0.5$, $E = 0.5^{3} E_0 = 0.125\,E_0$. The element uses half the material of a solid element but keeps only one eighth of its stiffness: stiffness per unit material is $0.25$ of the solid value. What does $\rho = 0.5$ give with $p = 1$? With $p = 2$? Why does $p = 1$ give no reason to avoid gray?

Bendsøe and Sigmund (2003) show that $p = 3$ is large enough for SIMP to match a physically realizable composite for common materials. Larger penalties make poor local optima more likely, so some codes start at $p = 1$ and raise it.

### 4.3 RAMP

The **Rational Approximation of Material Properties** (RAMP) scheme uses a different curve, with penalty $q \ge 0$:

$$
E(\rho_e) = E_{\min} + \frac{\rho_e}{1 + q\,(1 - \rho_e)}\,(E_0 - E_{\min}) .
$$

At $q = 0$ it is linear; as $q$ grows, intermediate densities lose stiffness. The key difference from SIMP is the slope at $\rho = 0$. For SIMP with $p > 1$ the slope there is zero, so the gradient says almost nothing about void elements. For RAMP it is $(E_0 - E_{\min})/(1+q)$, which is not zero. This helps when the gradient at void must stay informative, for example with self-weight loads that depend on density.

Part 3 of the lab notebook compares SIMP and RAMP. It writes RAMP as $\left[\rho_{\min} + \rho/(1 + \eta(1-\rho))\right]E_0$, with the penalty called $\eta$ and the floor added to the density rather than the modulus; the behavior is the same.

The deck calls penalization **regularization**: it discourages ambiguous designs and promotes discrete ones, much as an L1 penalty promotes sparse weights in machine learning.

> [!TIP]
> **Design rule**
>
> Penalization does not forbid gray material; it makes it inefficient. If the final design is still gray, the penalty is too weak, the filter is too wide, or the objective really does benefit from intermediate stiffness.

## 5 Density Filtering

Plain SIMP has two defects: **checkerboarding** (alternating solid and void elements that simple finite elements report as falsely stiff) and **mesh dependence** (finer meshes give ever finer members).

The standard fix is a **density filter** (Bruns and Tortorelli 2001; Bourdin 2001), as used in the 88-line code of Andreassen et al. (2011). Each element's physical density is a weighted average of the design variables within a radius $r_{\min}$:

$$
\tilde{\rho}_e = \frac{\sum_{i} H_{ei}\, v_i\, \rho_i}{\sum_{i} H_{ei}\, v_i}, \qquad H_{ei} = \max\left(0,\; r_{\min} - \Delta(e,i)\right),
$$

where $\Delta(e,i)$ is the distance between element centers. The filter sets a length scale: no feature can be much thinner than the filter diameter. Because stiffness is computed from $\tilde{\rho}$, the gradient passes back through the filter by the chain rule:

$$
\frac{\partial c}{\partial \rho_j} = \sum_{e} \frac{\partial c}{\partial \tilde{\rho}_e}\,\frac{H_{ej}\, v_j}{\sum_{i} H_{ei}\, v_i} .
$$

(Sigmund's 99-line code (2001) instead filters the sensitivities, a heuristic that works well in practice.) In the lab notebook, `prepare_filter` and `apply_filter` implement the density filter, with `rmin` in element widths.

## 6 Heaviside Projection

Filtering fixes checkerboards but blurs edges. Every boundary becomes a band of gray elements about one filter radius wide.

**Heaviside projection** (Guest et al. 2004) sharpens the design by passing the filtered density through a smooth step. A widely used form, the one in the lab notebook, is

$$
\bar{\rho}_e = \frac{\tanh(\beta\eta) + \tanh\left(\beta(\tilde{\rho}_e - \eta)\right)}{\tanh(\beta\eta) + \tanh\left(\beta(1 - \eta)\right)} ,
$$

where $\eta$ is the threshold (often 0.5) and $\beta$ sets the sharpness. (Guest et al. first used an exponential step; this $\tanh$ form came later.) Stiffness is now computed from $\bar{\rho}$, and the chain rule gains a factor $d\bar{\rho}_e/d\tilde{\rho}_e$. As $\beta \to 0$ the projection becomes the identity. As $\beta \to \infty$ it becomes a true step.

> [!NOTE]
> **Check your understanding**
>
> With $\eta = 0.5$, what is $\bar{\rho}$ at $\tilde{\rho} = 0.5$, for any $\beta$? What happens at $\tilde{\rho} = 0.6$ as $\beta$ grows? Why would a very large $\beta$ from the start make optimization hard? (Hint: look at $d\bar{\rho}/d\tilde{\rho}$ away from the threshold.)

With a large $\beta$ the gradient is nearly zero almost everywhere, so the optimizer stalls. The standard practice is **continuation**: start with small $\beta$, let the design settle, then raise $\beta$ (often by doubling) and continue. The deck calls this *curriculum-like*. As in curriculum learning, the easy (smooth) problem comes first. Part 2 of the lab notebook compares $\beta = 1$ with $\beta = 10$.

> [!TIP]
> **Design rule**
>
> Filter for length scale, project for crispness, and raise $\beta$ gradually. A filter alone leaves gray boundaries; a large $\beta$ from the start stalls the optimizer.

## 7 Gradients: The Adjoint Method

### 7.1 Why adjoints

The deck gives three reasons gradient methods win in TO: the design space is high-dimensional, each evaluation is an expensive finite-element solve, and adjoint methods scale.

A finite-difference gradient perturbs each of the $N$ variables and re-solves: $N$ extra solves per iteration. On a $100 \times 50$ mesh that is 5,000 solves for one gradient. The adjoint method gives the whole gradient for one extra linear solve, whatever $N$ is. Part 2 of the AI notebook plots this cost comparison.

### 7.2 Derivation

Let $f(\boldsymbol{\rho}, \mathbf{U})$ be any objective, with $\mathbf{K}(\boldsymbol{\rho})\mathbf{U} = \mathbf{F}$ and $\mathbf{F}$ independent of $\boldsymbol{\rho}$. Add the equilibrium equation times a multiplier vector $\boldsymbol{\lambda}$. This changes nothing, because the added term is zero:

$$
\hat{f} = f + \boldsymbol{\lambda}^{T}\left(\mathbf{K}\mathbf{U} - \mathbf{F}\right) .
$$

Differentiate with respect to $\rho_e$:

$$
\frac{d\hat{f}}{d\rho_e} = \frac{\partial f}{\partial \rho_e} + \boldsymbol{\lambda}^{T}\frac{\partial \mathbf{K}}{\partial \rho_e}\mathbf{U} + \left(\frac{\partial f}{\partial \mathbf{U}} + \boldsymbol{\lambda}^{T}\mathbf{K}\right)\frac{d\mathbf{U}}{d\rho_e} .
$$

The expensive term is $d\mathbf{U}/d\rho_e$, which needs one solve per variable. Choose $\boldsymbol{\lambda}$ so that its coefficient vanishes. Since $\mathbf{K}$ is symmetric, this is the **adjoint equation**

$$
\mathbf{K}\boldsymbol{\lambda} = -\left(\frac{\partial f}{\partial \mathbf{U}}\right)^{T} .
$$

One solve gives $\boldsymbol{\lambda}$. Every gradient component is then a cheap element-level product:

$$
\frac{df}{d\rho_e} = \frac{\partial f}{\partial \rho_e} + \boldsymbol{\lambda}^{T}\frac{\partial \mathbf{K}}{\partial \rho_e}\mathbf{U} .
$$

### 7.3 Compliance is self-adjoint

For compliance, $f = \mathbf{F}^{T}\mathbf{U}$, so the adjoint equation is $\mathbf{K}\boldsymbol{\lambda} = -\mathbf{F}$ and $\boldsymbol{\lambda} = -\mathbf{U}$. No extra solve is needed: the adjoint is the forward solution with its sign flipped. This is what **self-adjoint** means. Only element $e$'s block of $\mathbf{K}$ depends on $\rho_e$, so with SIMP

$$
\frac{\partial c}{\partial \rho_e} = -\mathbf{U}^{T}\frac{\partial \mathbf{K}}{\partial \rho_e}\mathbf{U} = -\,p\,\rho_e^{\,p-1}\left(E_0 - E_{\min}\right)\mathbf{u}_e^{T}\mathbf{k}_0\mathbf{u}_e .
$$

This is what `sensitivity_analysis` computes in the lab notebook.

> [!NOTE]
> **Check your understanding**
>
> $\mathbf{u}_e^{T}\mathbf{k}_0\mathbf{u}_e$ is twice the element's strain energy at unit modulus, so it is never negative. What sign does $\partial c/\partial \rho_e$ always have? What does that say about the volume constraint at the optimum? Where does the gradient say material is most useful?

Problems that are not self-adjoint need a real adjoint solve. A compliant mechanism (Section 10) that maximizes an output displacement $u_{\text{out}} = \mathbf{L}^{T}\mathbf{U}$ has the adjoint load $\mathbf{L}$, a unit load at the output port. That is still only two solves per iteration.

### 7.4 Adjoints as backpropagation

The deck says adjoint methods *are* backpropagation, and this is the strongest part of the AI analogy. Both are **reverse-mode differentiation**: run the computation forward, then carry the sensitivity of one scalar output backward to get its gradient with respect to all inputs, for about the cost of one more pass. In a network the backward pass runs through the layers. In TO it runs through the linear solve, then the projection, then the filter. The deck also compares the millions of design variables to network weights: both are large parameter vectors tuned by gradients against a scalar objective.

## 8 Updating the Design: OC and MMA

### 8.1 Optimality criteria

The **optimality-criteria** (OC) method starts from the optimality condition. At an optimum, each element not at a bound has marginal benefit equal to marginal cost:

$$
B_e = \frac{-\,\partial c / \partial \rho_e}{\lambda \,\partial V / \partial \rho_e} = 1 ,
$$

where $\lambda$ is the multiplier on the volume constraint. OC turns this into a fixed-point update, $\rho_e^{\text{new}} = \rho_e\, B_e^{\,1/2}$, clamped to $[0,1]$ and to a move limit (often 0.2) around the old value. Elements with $B_e > 1$ grow and those with $B_e < 1$ shrink. The exponent $1/2$ damps the update. $\lambda$ is found by bisection so that the new design meets the volume budget.

OC is used in Sigmund (2001), Andreassen et al. (2011) and the lab notebook's `OC_update`. It is simple and fast, but built for one volume constraint and an objective whose gradient has one sign.

### 8.2 The Method of Moving Asymptotes

The deck names MMA as the optimizer of choice: stable under constraints and the industry standard. The **Method of Moving Asymptotes** (Svanberg 1987) replaces the objective and every constraint at each iteration with a convex, separable approximation:

$$
\tilde{f}(\boldsymbol{\rho}) = r + \sum_{j} \left( \frac{a_j}{U_j - \rho_j} + \frac{b_j}{\rho_j - L_j} \right),
$$

with coefficients set from the current values and gradients. The asymptotes $L_j$ and $U_j$ bound each variable's step: they move in when a variable oscillates and out when it moves steadily. The convex, separable subproblem is solved quickly through its dual, even with many variables and constraints.

> [!TIP]
> **Design rule**
>
> Use OC for single-constraint compliance problems; it is the fastest way to learn and test. Switch to MMA when you add stress, displacement, frequency or manufacturing constraints.

## 9 Is Topology Optimization AI?

### 9.1 The deck's argument

The deck claims that *topology optimization is already AI*: it searches a high-dimensional space, evaluates performance through physics, and improves designs step by step. It maps TO onto a reinforcement-learning (RL) agent:

| RL concept | TO counterpart |
|---|---|
| State | Material distribution $\boldsymbol{\rho}$ |
| Action | Density update $\Delta\boldsymbol{\rho}$ |
| Reward | Improvement in the objective |
| Environment | The physics (the finite-element solver) |
| Agent | The optimizer (OC, MMA) |

Objectives play the role of rewards. Constraints play the role of **priors**: boundary conditions, volume limits and manufacturing rules encode what we know about acceptable designs before the search starts. The key claim is that *TO is reinforcement learning, and physics is the environment*. Part 1 of the AI notebook writes TO as an RL-style environment so you can see the mapping.

### 9.2 Where it holds and where it breaks

The analogy captures something real: TO is an automated loop that improves a design by interacting with a model of the world, and the adjoint-backpropagation link is exact. But the RL part breaks in important ways:

- **Gradients are exact.** An RL agent does not know how the environment responds and must estimate it from sampled rewards. TO gets the exact gradient from the adjoint.
- **No exploration.** RL agents try uncertain actions on purpose. TO follows the gradient from its starting point.
- **No sampling.** The finite-element model is deterministic. There are no episodes to average and no credit assignment across time.
- **No learned policy.** RL learns a reusable policy. OC and MMA are fixed, hand-written update rules, and nothing carries over to the next problem.

So TO is better described as **gradient-based optimization of a large parameter vector against a physics-defined loss**. It is closer to training a network by gradient descent than to RL. The Lecture 7 notebook shows what RL adds when such gradients are not available.

The deck's claim that TO "explores globally" also needs care. Gradient methods find local optima, and the result depends on the starting design, penalty, filter and continuation schedule. Still, TO searches a far larger space than a human would, without assuming a layout, which is why its designs are often non-intuitive.

> [!NOTE]
> **Check your understanding**
>
> Suppose an RL agent replaced the adjoint and saw only the compliance after each density update. What would it have to learn that the adjoint gives for free? Roughly how many evaluations would it need to gather as much information as one adjoint gradient on $N$ elements?

### 9.3 Failure modes

TO optimizes exactly what it is told, so it fails through bad specification:

- **Poor objective design.** Compliance under one load says nothing about buckling, stress or fatigue, and the optimizer will exploit the gap.
- **Missing constraints.** Without manufacturing constraints, it produces features that cannot be built.
- **Overfitting load cases.** A design tuned to one load can be weak under a slightly different one, like a model that overfits its training set. The remedy is similar: optimize over several load cases, or for robustness.

The deck stresses that **TO is not creative**: it has no aesthetics, only physics and mathematics. It presents this as a strength, because TO removes human bias and tradition from the layout. (The bias does not vanish; it moves into the choice of objective, constraints and design region.)

> [!NOTE]
> **Key idea**
>
> Topology optimization discovers solutions; it does not invent them. Every design it returns was implied by the objective, the constraints and the physics. The engineer's job is to state those correctly.

### 9.4 TO and machine learning together

TO is physics-driven; ML is data-driven. The deck argues they complement each other: **TO designs the body, ML controls the body**. ML also speeds up TO itself through **surrogate models** that approximate the finite-element solve. The deck's picture of the future is a hybrid of TO, ML and control.

## 10 Embodied Intelligence and Compliant Mechanisms

**Embodied intelligence** is the idea that the body shapes behavior, so some control can emerge from form. The deck's example is passive walking: machines that walk down a slope with no controller, their gait set by geometry and gravity.

TO designs such bodies directly. A **compliant mechanism** moves by elastic deformation of a single piece instead of through joints. It has no friction, backlash or assembly, and it works at small scales where bearings fail (Lecture 1). The standard formulation maximizes the displacement at an output port, with springs at input and output that model the actuator and the workpiece.

A **force inverter** is the classic example: push the input and the output moves the opposite way. The deck calls such devices **mechanical logic gates**, analog computation done by elasticity, much as Lecture 3's dielectric elastomer inverters worked electrically. Part 4 of the AI notebook demonstrates a force inverter, a motion amplifier and a displacement filter.

**Dynamic TO** works in the frequency domain, through the eigenvalue problem $(\mathbf{K} - \omega^{2}\mathbf{M})\boldsymbol{\phi} = \mathbf{0}$ with mass matrix $\mathbf{M}$ and natural frequency $\omega$. Natural frequencies can be pushed away from a driving frequency to avoid resonance, or toward it to exploit resonance. The deck sums up **structural intelligence** as predictable, robust and zero power.

> [!TIP]
> **Design rule**
>
> Before adding a sensor and a controller, ask whether a compliant mechanism could produce the behavior passively. Every function moved into geometry is one less component that can fail or draw power.

## 11 Multifunctional and Multimaterial Design

Robots are short of mass and volume, so structures should do more than carry load. **Multifunctional structures** combine structure with energy storage or heat management. The deck's example is the **structural capacitor**, a load-bearing element that also stores electrical energy. The two functions compete, and TO makes the trade-off explicit.

When objectives conflict there is no single best design, only a **Pareto front**: the set of designs where improving one objective worsens another. It can be traced, for example, by minimizing $w f_1 + (1-w) f_2$ over a range of weights $w$. The deck calls choosing a point on the front **design as policy selection**.

**Multimaterial TO** lets each element choose among several materials, using a SIMP-like interpolation between them. This gives soft–rigid hybrids and graded properties (the deck's *graded intelligence*), and links to the multimaterial printing of Lecture 5. **Auxetic structures** have a negative Poisson's ratio: stretched, they widen; compressed, they draw material in toward the load, which helps with impact protection. For **soft robotics**, the deck's point is that good geometry simplifies control and reduces sensing.

## 12 Design-Time vs. Run-Time AI

Run-time AI costs power, adds latency and can fail. Design-time AI avoids all three: *one-time computation, infinite runtime*, with no retraining and no drift. This matters most in **extreme environments** such as space, underwater and the battlefield.

The deck's **safety argument** is that geometry is predictable, verifiable and certifiable, whereas a learned controller is hard to verify. Its key claim is that *the safest AI is geometry*. Read this with its limits: a part still fails when loaded outside its design cases, and geometry cannot adapt to the unforeseen. That is why the deck ends with a hybrid of design-time and run-time AI.

> [!NOTE]
> **Key idea**
>
> Design-time AI trades adaptability for reliability. It pays its computational cost once, before deployment, and then delivers its behavior with zero power, zero latency and no drift.

## 13 Manufacturing Realities

**Additive manufacturing** (AM) made TO practical, because it can build complex internal geometry that machining and casting cannot. AM still has limits:

- **Overhangs.** Each layer must rest on the one below. Surfaces that lean too far from vertical sag or need supports. The allowed angle depends on the process.
- **Feature size.** Members thinner than the printer's resolution fail. The filter radius and projection set a minimum length scale that can be matched to the printer.

The deck frames manufacturing constraints as **rules**: geometry-enforced feasibility. An overhang rule can be built into the optimization, for example as a filter that lets an element be solid only if the layer beneath supports it. The build direction then becomes a design choice. **Process-aware optimization** goes further and models the build itself, such as thermal distortion, so that designs "know how they will be built" (the deck's *reality-aware AI*). Part 5 of the AI notebook compares constrained and unconstrained designs for different build directions.

> [!TIP]
> **Design rule**
>
> Put manufacturing constraints inside the optimization, not after it. Fixing an unconstrained design afterwards throws away the optimality you paid for.

## 14 Toward Autonomous Design

Together these pieces form an **autonomous design pipeline**: requirements in, geometry out. The deck's long-term goal is fully automated robot design covering structure, energy and actuation, with ML as surrogates and accelerators and run-time control for what the structure cannot handle.

The deck closes with an ethical question: *should humans always understand AI-designed geometry?* TO designs can be checked by analysis but may not be explainable the way a hand-drawn design is.

## 15 Summary

1. **Design-time AI** moves intelligence into the shape of a structure. Behavior enforced by geometry needs no sensors, computation or power at run time.
2. **Minimum compliance**: minimize $c = \mathbf{U}^{T}\mathbf{K}\mathbf{U}$ subject to $\mathbf{K}\mathbf{U} = \mathbf{F}$ and a volume limit, over densities $\rho_e \in [0,1]$.
3. **SIMP** ($E = E_{\min} + \rho^{p}(E_0 - E_{\min})$, $p \approx 3$) and **RAMP** make intermediate densities inefficient.
4. **Density filtering** removes checkerboards and sets a length scale. **Heaviside projection** with continuation sharpens the gray boundaries.
5. **The adjoint method** gives the full gradient for one extra solve. Compliance is self-adjoint: $\partial c/\partial \rho_e = -p\rho_e^{\,p-1}(E_0 - E_{\min})\,\mathbf{u}_e^{T}\mathbf{k}_0\mathbf{u}_e$. Adjoints and backpropagation are both reverse-mode differentiation.
6. **OC** is a fast update for one volume constraint; **MMA** handles many constraints.
7. **The RL analogy** is a useful frame, but TO has exact gradients and no exploration or sampling. It is closer to gradient-based learning than to RL.
8. **TO discovers, it does not invent.** It fails through poor objectives, missing constraints and overfitting to load cases.
9. **Embodied intelligence**: compliant mechanisms, mechanical logic and multifunctional structures let the body do a controller's work.
10. **Manufacturing constraints** belong inside the optimization.

### Closing perspective

The deck summarizes topology optimization as *AI executed once and embedded forever*: *the most powerful robots may never think at runtime*. A more cautious reading is that the best robots will think at run time only about what their bodies could not settle in advance.

## References

- Bendsøe, M. P., & Sigmund, O. (2003). *Topology Optimization: Theory, Methods and Applications*. Springer.
- Bourdin, B. (2001). Filters in topology optimization. *International Journal for Numerical Methods in Engineering*, 50, 2143–2158.
- Bruns, T. E., & Tortorelli, D. A. (2001). Topology optimization of non-linear elastic structures and compliant mechanisms. *Computer Methods in Applied Mechanics and Engineering*, 190, 3443–3459.
- Guest, J. K., Prévost, J. H., & Belytschko, T. (2004). Achieving minimum length scale in topology optimization using nodal design variables and projection functions. *International Journal for Numerical Methods in Engineering*, 61, 238–254.
- Andreassen, E., Clausen, A., Schevenels, M., Lazarov, B. S., & Sigmund, O. (2011). Efficient topology optimization in MATLAB using 88 lines of code. *Structural and Multidisciplinary Optimization*, 43, 1–16.
- Sigmund, O. (2001). A 99 line topology optimization code written in Matlab. *Structural and Multidisciplinary Optimization*, 21, 120–127.
- Svanberg, K. (1987). The method of moving asymptotes: a new method for structural optimization. *International Journal for Numerical Methods in Engineering*, 24, 359–373.
- Textbook chapter for this lecture: Wildman, R., & Gaynor, A. *Topology optimization for robotics applications*. Ch. 11 in Walsh, S. M., & Strano, M. S. (Eds.) (2019), *Robotic Systems and Autonomous Platforms: Advances in Materials and Manufacturing*. Woodhead Publishing.
