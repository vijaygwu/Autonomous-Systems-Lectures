<div align="center">

# Autonomous Systems & Robotics Lectures

**A self-study course on autonomy built from physics and materials up**

*Eight lectures, from the physics of motion at the nanoscale to robots whose structure, energy and logic live in the material itself,<br>and the role AI plays at every layer.*

![Lectures](https://img.shields.io/badge/Lectures-8-1f6feb?style=for-the-badge)
![Slides](https://img.shields.io/badge/Slides-475%2B-8250df?style=for-the-badge)
![Notebooks](https://img.shields.io/badge/Notebooks-6-e8590c?style=for-the-badge)
![Pace](https://img.shields.io/badge/Pace-Self--study-0a7f5a?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Graduate-f9ab00?style=for-the-badge)

**By Vijay Raghavan, PhD**

<sub>Developed for SEAS 6520 · Autonomous Systems & Robotics</sub>

</div>

---

## 📌 Contents

- [What you'll learn](#-what-youll-learn)
- [Getting started](#-getting-started)
- [The big picture](#-the-big-picture)
- [Lectures](#-lectures)
- [Lectures in depth](#-lectures-in-depth)
- [Notebooks](#-notebooks)
- [Check yourself](#-check-yourself)
- [Ethics & responsible deployment](#-ethics--responsible-deployment)
- [Textbooks & references](#-textbooks--references)
- [License](#-license)

---

## 🎯 What you'll learn

Most robotics courses start with algorithms. This one starts with physics, because at small scales and under tight power budgets, physics decides what any algorithm can do. By the end of these lectures you will be able to:

1. **Explain why classical motors fail when miniaturized**, using scaling laws, the Reynolds number and Purcell's scallop theorem.
2. **Compare the main ways of driving micro- and nanomotors** (electric, magnetic, chemical, acoustic, bubble and phoretic), and the trade-offs between speed, control and lifetime.
3. **Describe how soft materials can compute**: dielectric elastomer actuators, switches, oscillators and logic gates that make a robot move with no microcontroller.
4. **Treat design as intelligence**: topology optimization as "AI executed once and embedded forever", and additive manufacturing as a learning loop.
5. **Model a synthetic cell as a finite state machine**, with sensing, memory and logic built from 2D materials and memristors.
6. **Reason about energy as a design variable**: structural power, nanocrystalline metals, hydrogen from aluminum and water, and AI that manages energy over a mission.
7. **Decide where intelligence should live**: in software, in the body's shape, or in the material, and what each choice costs in power, predictability and safety.

---

## 🚀 Getting started

### What you should already know

The lectures assume you're comfortable with:

- **Undergraduate physics**: Newtonian mechanics, basic fluids, electric fields and capacitors
- **Calculus and differential equations**: rates of change, first-order ODEs, scaling arguments
- **Python with NumPy and Matplotlib**, for the notebooks
- **Machine learning basics**, for the AI sections: regression, a training loop, and what reinforcement learning optimizes

No background in materials science or nanotechnology is needed. Lecture 1 builds the physical intuition the rest of the course relies on.

### How to study

Work through the lectures in order: the course climbs from physics to complete systems, and later lectures use the vocabulary of earlier ones. For each lecture:

1. **Read the slides.** Open the deck from the [lecture table](#-lectures).
2. **Read the notes, where there are any.** Lectures 1, 2, 3 and 6 have written notes that work through the reasoning and the equations behind the slides. For every lecture, read the textbook chapter listed in the table: the slides are a summary, and the chapter fills in the reasoning and the evidence.
3. **Run the notebook.** Lectures 3 to 7 each have at least one [notebook](#-notebooks). Each one opens in Google Colab with one click and runs on the free CPU runtime, with no local setup. They generate their own data, and most end with "knobs" to turn and questions to answer.
4. **Check yourself.** Answer the [questions for that lecture](#-check-yourself) before moving on. Most come from the concept checks and discussion slides in the decks.
5. **Read one paper.** Pick one from the key papers listed by lecture under [Textbooks & references](#-textbooks--references).

### What's in this repository

```text
.
├── README.md          ← you are here
├── LICENSE.md         ← terms of use
├── slides/            ← one deck per lecture
│   ├── 01-actuation-and-nanomotor-physics.pdf
│   ├── 02-high-speed-nanomotors.pdf
│   ├── 03-artificial-muscles.pdf
│   ├── 04-topology-optimization.pdf
│   ├── 05-robotic-materials-additive-manufacturing.pdf
│   ├── 06-synthetic-cells.pdf
│   ├── 07-energy-for-robotic-systems.pdf
│   └── 08-robots-as-material-platforms.pdf
├── notes/             ← written lecture notes
│   ├── 01-actuation-and-nanomotor-physics.pdf
│   ├── 02-high-speed-nanomotors.pdf
│   ├── 03-artificial-muscles.pdf
│   └── 06-synthetic-cells.pdf
└── notebooks/         ← hands-on labs, runnable in Colab
    ├── 03-dielectric-elastomer-oscillator.ipynb
    ├── 04-topology-optimization-as-ai.ipynb
    ├── 04-topology-optimization-lab.ipynb
    ├── 05-fabrication-to-behavior.ipynb
    ├── 06-synthetic-cells-state-machine.ipynb
    └── 07-energy-optimization-rl-mpc-dp.ipynb
```

---

## 🧭 The big picture

A robot is a stack of layers: structure, actuation, energy and sensing, with control on top. Classical robotics keeps them separate and puts the intelligence in software. This course follows the opposite idea: **push function down into the physics and the material**, and use AI where the physics is too noisy, nonlinear or hard to model to control by hand.

```mermaid
graph LR
    P["Physics at small scales<br/><i>L1 · L2</i>"] --> A["Actuation materials<br/><i>L3 · artificial muscles</i>"]
    A --> D["Design-time intelligence<br/><i>L4 · topology optimization</i>"]
    D --> F["Fabrication<br/><i>L5 · additive manufacturing</i>"]
    P --> C["Computation in matter<br/><i>L6 · synthetic cells</i>"]
    F --> E["Energy in the structure<br/><i>L7 · structural power</i>"]
    D --> E
    C --> S["Integrated platforms<br/><i>L8 · materials + robots + AI</i>"]
    E --> S
    F --> S
    AI(["AI layer<br/><i>learned models · RL · MPC · surrogates</i>"]) -.-> A
    AI -.-> D
    AI -.-> F
    AI -.-> C
    AI -.-> E
    AI -.-> S

    classDef phys fill:#1f6feb,color:#fff,stroke:#1f6feb
    classDef mat fill:#eef4ff,stroke:#1f6feb,color:#0b2a5b
    classDef sys fill:#fff8e6,stroke:#f9ab00,color:#4a3300
    classDef ai fill:#f3ecff,stroke:#8250df,color:#3b1d73
    class P phys
    class A,D,F,C,E mat
    class S sys
    class AI ai
```

Three ideas run through every lecture:

- **Scale changes the physics.** At low Reynolds number there is no inertia and no coasting; drag is linear and Brownian motion is a noise floor. Shrinking a design preserves its geometry, not its behavior.
- **Intelligence can be embedded.** A ring of rubber inverters keeps time like a neural rhythm generator; an optimized geometry is stable with no sensors; a memristor stores state as a material property. *The material is the algorithm.*
- **AI sits on top of physical constraints.** It biases stochastic motion toward a goal, learns models of materials too nonlinear for equations, closes the loop on a 3D printer, and decides when to spend energy. It works within the physics, never around it.

---

## 🗓️ Lectures

| # | Lecture | What it covers | Textbook | Notes | Slides |
|:-:|:--|:--|:--|:-:|:-:|
| 1 | **Foundations of Actuation & Nanomotor Physics** | Scaling laws, Reynolds number, scallop theorem, Brownian motion, electric and magnetic nanomotors | Ch. 1 | [PDF](notes/01-actuation-and-nanomotor-physics.pdf) | [PDF](slides/01-actuation-and-nanomotor-physics.pdf) |
| 2 | **High-Speed Nanomotor Systems & Applications** | Microswimmers, fabrication, bubble and phoretic propulsion, drag and power, the Péclet number, AI navigation | Ch. 7 | [PDF](notes/02-high-speed-nanomotors.pdf) | [PDF](slides/02-high-speed-nanomotors.pdf) |
| 3 | **Artificial Muscles & Dielectric Elastomer Systems** | Dielectric elastomer actuators, switches, oscillators and logic; rhythm generators; AI for soft systems | Ch. 2 | [PDF](notes/03-artificial-muscles.pdf) | [PDF](slides/03-artificial-muscles.pdf) |
| 4 | **Topology Optimization as AI-Driven Design** | The optimization loop, adjoints as backpropagation, compliant mechanisms, design-time vs. run-time AI | Ch. 11 | — | [PDF](slides/04-topology-optimization.pdf) |
| 5 | **Robotic Materials & Additive Manufacturing** | Extrusion, support-bath and photopolymer printing, rheology, multimaterial robots, closed-loop and learned printing | Ch. 14 | — | [PDF](slides/05-robotic-materials-additive-manufacturing.pdf) |
| 6 | **Synthetic Cells as Robotic State Machines** | Colloidal state machines, 2D-material electronics, memristors, hybrid and event-triggered systems, swarms | Ch. 15 | [PDF](notes/06-synthetic-cells.pdf) | [PDF](slides/06-synthetic-cells.pdf) |
| 7 | **Energy for Next-Gen Robotic Systems** | Structural power, nanocrystalline metals, thermoelectrics, hydrogen from aluminum, AI energy management | Ch. 18 | — | [PDF](slides/07-energy-for-robotic-systems.pdf) |
| 8 | **Novel Robotics as Material Platforms** | Microassembly and supermaterials, diamagnetic levitation robots, ambient armor, robotic shields, RL vs. MPC | Ch. 19–21 | — | [PDF](slides/08-robots-as-material-platforms.pdf) |

Chapter numbers refer to Walsh & Strano, *Robotic Systems and Autonomous Platforms* (2019). The Lecture 8 deck labels its ambient-armor and robotic-shield parts "Chapter 20" and "Chapter 21"; in the book they are Chapters 19 and 20, and the microassembly part is Chapter 21.

> [!TIP]
> Lectures 1 and 2 are the foundation: low-Reynolds-number physics comes back in Lectures 3 and 6. Lectures 3 to 5 form a sequence on soft and designed bodies (actuation → design → fabrication), and Lecture 4's topology optimization returns in Lecture 7. Lecture 6 needs only Lecture 1. Lecture 8 draws on everything before it.

---

## 📖 Lectures in depth

<details open>
<summary><b>Lecture 1 · Foundations of Actuation & Nanomotor Physics</b></summary>

<br>

- **Actuation as the root of autonomy**: sensing and computation are useless without controlled motion, and at small scales actuation constrains everything else
- **Actuation across scales**: macro (inertia, coasting, lubrication), micro (stiction, failing bearings), nano (viscosity, surface forces, thermal noise)
- **Scaling laws**: volume forces ∝ L³, surface forces ∝ L²; as L shrinks, drag overwhelms torque. *Miniaturization preserves geometry, not physics*
- **Reynolds number** `Re = ρuL/η`: humans swim at Re ~ 10⁶, bacteria at ~ 10⁻⁵; a worked example puts a gold-nanowire motor at Re ≈ 10⁻³
- **Low-Re consequences**: no inertia, motion stops the instant force is removed, linear drag `τ = γω`; why quadratic drag intuition gives wrong models
- **Purcell's scallop theorem**: reciprocal motion produces no net displacement, so propulsion needs non-reciprocal motion
- **Brownian motion** as a fundamental noise floor that actuation has to beat
- **Actuation mechanisms**: electrophoresis (DC), electro-orientation (AC), electrorotation (rotating AC, torque ∝ E², asynchronous with the field); magnetic, chemical and acoustic actuation
- **Materials and systems**: multisegment nanowires, magnetic nanobearings, durability (80 hours, more than a million rotations); record speeds of 18,000 rpm
- **Applications and open problems**: drug delivery, microfluidic mixing and pumping, closed-loop control, energy autonomy, swarms

</details>

<details>
<summary><b>Lecture 2 · High-Speed Nanomotor Systems & Applications</b></summary>

<br>

- **Stokes flow** `−∇p + µ∇²u + f = 0`: each term's physical meaning, and why the equation is a constraint rather than an equation of motion
- **Kinematic reversibility** and the scallop theorem as design constraints
- **Classes of microswimmers**: mechanical (magnetic helices), biohybrid (bacteria, sperm) and chemical (the focus of the lecture)
- **Fabrication**: template electrodeposition, roll-up nanotechnology, Janus particles
- **Propulsion**: bubble recoil, self-diffusiophoresis, self-electrophoresis, self-thermophoresis
- **Speed limits**: drag `F ~ µLU` and power `P ~ µLU²`, so speed is expensive; the speed–lifetime trade-off
- **Directed vs. random motion**: diffusion `⟨Δx²⟩ = 2Dt` and the Péclet number `Pe = UL/D`
- **Applications**: drug delivery in vitro and in vivo, environmental remediation, motion-based sensing, nanomanufacturing; collective behavior and active matter
- **AI at the microscale**: reinforcement learning for run-and-tumble navigation, adaptive chemotaxis, multi-agent swarm coordination; *autonomy emerges from adaptation, not precision*

</details>

<details>
<summary><b>Lecture 3 · Artificial Muscles & Dielectric Elastomer Systems</b></summary>

<br>

- **Why artificial muscles**: compliance as a feature; biological muscle as a distributed system of actuation, sensing and energy storage
- **Central pattern generators**: rhythm without a clock or sensory input, as an engineering model for distributed control
- **Dielectric elastomer actuators (DEAs)**: a soft capacitor; Maxwell stress `p ∝ εE²`; prestrain; acrylic vs. silicone elastomers; electrodes
- **Performance and failure**: strain, stress and bandwidth; dielectric breakdown, pull-in instability, fatigue
- **Dielectric elastomer switches**: strain-dependent resistance that gates charge mechanically
- **Logic in rubber**: an inverter (DEA + switch); an odd ring of inverters makes a **dielectric elastomer oscillator**; NAND/NOR gates, SR latches and flip-flops
- **A crawling robot with no microcontroller**, driven by an embedded oscillator
- **Trade-offs**: speed vs. strain, voltage vs. thickness, force vs. compliance; seconds-scale response
- **AI for soft systems**: learned material models, surrogate models for design, learned control, fault detection and lifetime prediction; hybrid architectures (logic for fast local loops, AI for slow adaptation)
- **Notebook**: learn a model of an oscillator from data, comparing a linear baseline, an MLP and an LSTM

</details>

<details>
<summary><b>Lecture 4 · Topology Optimization as AI-Driven Design</b></summary>

<br>

- **Reframing autonomy**: instead of asking how a robot should act, ask whether it needs to decide at all
- **Topology optimization as an agent**: state = material distribution, action = density updates, reward = objective; physics is the environment
- **The machinery**: millions of design variables (like network weights), adjoint methods (like backpropagation), SIMP penalization (like regularization), Heaviside projection, the MMA optimizer
- **Failure modes**: poor objectives, missing constraints, overfitting to load cases. *TO discovers solutions; it does not invent them*
- **Embodied intelligence**: compliant mechanisms, mechanical logic gates, passive walking, dynamic (frequency-domain) design
- **Multifunctional structures**: structural capacitors, Pareto fronts, multimaterial and auxetic designs
- **Design-time vs. run-time AI**: zero runtime power, no drift, verifiable and certifiable; *the safest AI is geometry*
- **Manufacturing**: overhang and feature-size constraints, process-aware optimization, autonomous design pipelines
- **Notebooks**: the TO-as-AI argument with interactive demos, and a lab on the cantilever problem, Heaviside projection and SIMP vs. RAMP

</details>

<details>
<summary><b>Lecture 5 · Robotic Materials & Additive Manufacturing</b></summary>

<br>

- **Why soft robots are hard to build**: seams, defects and material variability; manufacturing as the bottleneck for autonomy
- **Extrusion printing**: thermosets, hydrogels and liquid metals; print paths that encode deformation; rheology as a hidden state variable
- **Support-bath printing**, photopolymerization (voxel-level stiffness), and FDM with thermoplastic elastomers
- **Multimaterial and multicomponent printing**: soft circuits, liquid-metal sensing, graded hard–soft interfaces, embedded power
- **Fabrication as a learning loop**: print-fidelity metrics, supervised learning of print quality, reinforcement learning for extrusion, closed-loop printers, digital twins, physics-informed learning
- **Robots as physical neural networks**: morphological computation, robotic materials, soft robots without explicit controllers
- **Verification and ethics**: who certifies a learning printer?
- **Notebook**: predict behavior from fabrication settings, then search for the settings that hit a target behavior, with uncertainty estimates

</details>

<details>
<summary><b>Lecture 6 · Synthetic Cells as Robotic State Machines</b></summary>

<br>

- **State machines**: `X(k+1) = f(X(k), U(k))`, `Y(k) = g(X(k))`, with inputs, state, transitions and outputs implemented in physics
- **Synthetic cells** (100 µm × 100 µm × 1 µm): a photodiode, a chemiresistor and a memristor on one particle; voltage division as logic; a *light AND chemical* gate
- **Energy at the colloidal scale**: storage ∝ L³; switching energy `½CV²`; nW–µW budgets; MoS₂/WSe₂ photodiodes for onboard power
- **Memristors**: resistance that depends on charge; ionic migration as plasticity; analog weights; crossbar multiply–accumulate `y = Wx`
- **Hybrid and event-triggered dynamics**: continuous voltages, discrete jumps at a threshold, computation only when needed
- **Deployment**: spray (aerosol) dispersal, ammonia sensing in pipelines, soot mapping, laser readout
- **Fabrication by autoperforation**: Griffith fracture `G > 2γ`, Janus graphene particles, 15-bit memory per particle
- **Swarms, chemical neural networks** (reaction–diffusion), and the gap to full autonomy: no actuation yet
- **Notebook**: simulate a memristor, the AND gate, a hardware threshold vs. a tiny classifier, an energy budget and a mapping swarm

</details>

<details>
<summary><b>Lecture 7 · Energy for Next-Gen Robotic Systems</b></summary>

<br>

- **Endurance as the core problem**: battery weight dominates small platforms, and more on-board AI means more power
- **Multifunctional materials**: structure and energy combined, instead of a battery as parasitic weight
- **Nanocrystalline metals**: grains under 100 nm, grain-boundary physics, thermal stability and stabilization, ball milling, Hall–Petch strengthening and its reversal below ~15 nm
- **Thermoelectrics**: `ZT = σS²T/κ`; half-Heusler alloys as candidate structural thermoelectrics
- **Hydrogen from aluminum and water**: `2Al + 6H₂O → 2Al(OH)₃ + 3H₂`; nanogalvanic alloys that react at room temperature
- **Systems**: printed structures with reactive regions, hydrogen-to-fuel-cell architectures, hybrid power (battery for baseline, hydrogen for surges, thermoelectric for waste heat)
- **AI for energy**: reinforcement learning for when to trigger a reaction, digital twins of reactive structures, energy-aware topology optimization, edge-AI power budgeting
- **The self-cannibalizing robot**: structure as last-resort fuel, and the ethics of it
- **Scenario**: an autonomous Arctic rover with ice for water and little sunlight
- **Notebook**: compare tabular Q-learning, dynamic programming and model-predictive control for a battery plus nanogalvanic fuel

</details>

<details>
<summary><b>Lecture 8 · Novel Robotics as Material Platforms</b></summary>

<br>

- **Why materials define autonomy**: mass limits mobility, energy limits endurance, strength limits survivability
- **A three-domain framework** (physical, informational, human), and technology push vs. user pull
- **Microautomation and supermaterials**: test-and-assemble strategies that keep the strength of defect-free microelements; overlap-joint scaling; mechanical interlocking
- **Diamagnetic levitation robots**: wear-free motion with submicron precision, driven by circuit boards; massively parallel microfactories
- **Ambient armor**: protection placed along a projectile's path instead of on the body; a three-stage model of impact, embedding and drag; graphene vs. textiles; two-body destabilization
- **Robotic shield platforms**: autonomous shields that position themselves, multi-robot teaming, a simulated 36% survivability gain
- **AI integration**: reinforcement learning vs. model-predictive control, digital twins, energy budgets, AI-enabled metamaterials

</details>

---

## 💻 Notebooks

Each notebook opens in Google Colab from the badge at its top, runs on the free CPU runtime, and generates its own synthetic data, so nothing needs downloading. To run one locally instead, install `numpy scipy matplotlib pandas scikit-learn torch ipywidgets plotly` and open it in Jupyter.

| Lecture | Notebook | What you do |
|:-:|:--|:--|
| 3 | [Learning a dielectric elastomer oscillator](notebooks/03-dielectric-elastomer-oscillator.ipynb) | Simulate a nonlinear, hysteretic soft actuator and learn its dynamics with a linear baseline, an MLP and an LSTM |
| 4 | [Topology optimization as AI](notebooks/04-topology-optimization-as-ai.ipynb) | Work through the TO-as-RL and adjoint-as-backprop arguments with interactive demos of morphology and manufacturing constraints |
| 4 | [Topology optimization lab](notebooks/04-topology-optimization-lab.ipynb) | Optimize a cantilever, fix gray elements with Heaviside projection, compare SIMP and RAMP, then take a design challenge |
| 5 | [Fabrication to behavior](notebooks/05-fabrication-to-behavior.ipynb) | Predict a printed robot's behavior from its fabrication settings, run an inverse design search, add bootstrapped uncertainty |
| 6 | [Synthetic cells as state machines](notebooks/06-synthetic-cells-state-machine.ipynb) | Simulate a memristor, the light-AND-chemical gate, an energy budget and a swarm that maps its environment |
| 7 | [Energy optimization: RL vs. MPC vs. DP](notebooks/07-energy-optimization-rl-mpc-dp.ipynb) | Manage a battery and a consumable hydrogen source over a mission, and compare learned, optimal and receding-horizon control |

---

## ✅ Check yourself

Try to answer these before moving to the next lecture. Most come from the concept checks and discussion slides in the decks; the rest test one key idea from the lecture. Many have no single right answer: a good answer names the physics or the trade-off that decides it.

<details>
<summary><b>Lecture 1</b></summary>

<br>

- What fails first when you shrink a DC motor: torque, heating or control?
- What does "good actuation" mean at the nanoscale? Is efficiency, controllability or durability most important?
- What limits nanomotor performance first: materials, physics or control?
- Each of these statements is wrong. Explain why:
  - "A nanomotor will coast after the field turns off."
  - "DC and AC fields both cause rotation."
  - "Rotation speed matches the AC field frequency."
  - "The magnetic bearings rotate the motor."

</details>

<details>
<summary><b>Lecture 2</b></summary>

<br>

- Which propulsion mechanism scales best?
- Is speed or control the main bottleneck?
- What defines autonomy at the microscale, and is it meaningful there at all?
- Should future nanomotors prioritize speed or intelligence?
- If a swimmer's speed doubles, what happens to the drag force and to the power it needs?

</details>

<details>
<summary><b>Lecture 3</b></summary>

<br>

- Should control be embedded in the material or centralized?
- Will AI replace analytical models of soft materials?
- Where do dielectric elastomer actuators make the most sense, and where are motors still better?
- Why does a ring oscillator need an *odd* number of inverters?

</details>

<details>
<summary><b>Lecture 4</b></summary>

<br>

- If topology optimization is a kind of AI, what plays the role of the agent, the environment and the reward?
- What goes wrong when the objective is poorly chosen or a constraint is missing?
- Should humans always understand AI-designed geometry?
- Can the most capable robots really "never think at runtime"? Where does the argument stop working?

</details>

<details>
<summary><b>Lecture 5</b></summary>

<br>

- Is intelligence best placed in software, or in structure and material?
- Is learned fabrication too opaque? How would you certify a printer that keeps learning?
- Should adaptability be constrained, and who is responsible for an emergent failure?

</details>

<details>
<summary><b>Lecture 6</b></summary>

<br>

- Map a synthetic cell onto `X(k+1) = f(X(k), U(k))`: what are its inputs, state, transition and output?
- Why does an event-triggered system save energy compared with a clocked one?
- What is still missing between today's synthetic cells and a fully autonomous colloidal robot?

</details>

<details>
<summary><b>Lecture 7</b></summary>

<br>

- Design a drone powered by nanogalvanic aluminum: define its energy budget, the AI control policy, and its failure modes.
- Given a robot's mass and compute load, estimate the hydrogen it needs, the conversion efficiency, and the runtime gained.
- Should a robot be allowed to consume its own structure for fuel? How do you weigh the mission against survivability?

</details>

<details>
<summary><b>Lecture 8</b></summary>

<br>

- Why does moving protection away from the body relax the constraints on the material?
- When would you choose reinforcement learning over model-predictive control for a robotic shield, and when the reverse? Consider adaptability, stability, compute cost and interpretability.

</details>

---

## ⚖️ Ethics & responsible deployment

Autonomy that lives in materials raises its own questions: such systems are hard to inspect, hard to retrieve and hard to switch off. These themes run through the lectures:

| Theme | What to look for | Lecture |
|:--|:--|:-:|
| **Bioaccumulation and unintended interactions** | Nanomotors in the body and the environment; regulatory hurdles | 2 |
| **Dispersal and retrieval** | Aerosolized electronics: persistence, toxicity, recovery | 6 |
| **Verifying adaptive systems** | Proving that learned fabrication and emergent behavior are correct; materials that age | 5 |
| **Understanding AI-designed geometry** | Whether people must be able to explain an optimized design | 4 |
| **Self-sacrifice in machines** | A robot that consumes its own structure: mission priority vs. survivability | 7 |
| **Safety of stored energy** | Predicting overpressure, detecting leaks, autonomous shutdown | 7 |
| **Autonomy in protective and defense systems** | Where the boundaries of autonomous decision-making should sit | 8 |

---

## 📚 Textbooks & references

**Main textbook**
- Walsh, S. M., & Strano, M. S. (Eds.) (2019). *Robotic Systems and Autonomous Platforms: Advances in Materials and Manufacturing*. Woodhead Publishing. ISBN 978-0-08-102260-3 · [DOI](https://doi.org/10.1016/C2016-0-01129-4) · [Publisher page](https://shop.elsevier.com/books/robotic-systems-and-autonomous-platforms/walsh/978-0-08-102260-3)

The decks follow these chapters:

| Lecture | Book chapter |
|:--|:--|
| 1 · Actuation & nanomotor physics | [Ch. 1](https://doi.org/10.1016/B978-0-08-102260-3.00001-9) Liang, Guo & Fan, *Manipulation, assembling, and actuation of nanomotors by electric tweezers* |
| 2 · High-speed nanomotors | [Ch. 7](https://doi.org/10.1016/B978-0-08-102260-3.00007-X) Moran, *Robotic colloids: Engineered self-propulsion at the microscale (and smaller)* |
| 3 · Artificial muscles | [Ch. 2](https://doi.org/10.1016/B978-0-08-102260-3.00002-0) Henke, Wilson, Slipher, Mrozek & Anderson, *Artificial muscle logic devices for autonomous local control* |
| 4 · Topology optimization | [Ch. 11](https://doi.org/10.1016/B978-0-08-102260-3.00011-1) Wildman & Gaynor, *Topology optimization for robotics applications* |
| 5 · Robotic materials & AM | [Ch. 14](https://doi.org/10.1016/B978-0-08-102260-3.00014-7) Walker, Yirmibeşoğlu, Daalkhaijav & Mengüç, *Additive manufacturing of soft robots* |
| 6 · Synthetic cells | [Ch. 15](https://doi.org/10.1016/B978-0-08-102260-3.00015-9) Yang, Liu, Koman, Liu & Strano, *Synthetic cells, or colloidal state machines, with two-dimensional materials* |
| 7 · Energy | [Ch. 18](https://doi.org/10.1016/B978-0-08-102260-3.00018-4) Giri, Darling & Walsh, *Structural power, energy, actuation, and mobility in intelligently directed systems enabled from nanocrystalline metals* |
| 8 · Material platforms | [Ch. 19](https://doi.org/10.1016/B978-0-08-102260-3.00019-6) Liu, Koman, Kozawa & Strano, *Materials design for robotic platforms enabling unique mechanisms of projectile protection* · [Ch. 20](https://doi.org/10.1016/B978-0-08-102260-3.00020-2) Walsh & Baechle, *The confluence of intelligent agents and materials to enable protection of humans in extreme and dangerous environments* · [Ch. 21](https://doi.org/10.1016/B978-0-08-102260-3.00021-4) Pelrine, *Super materials and robots making robots* |

Chapters the course does not cover, such as fluid-driven soft robots, algorithmic materials, soft timers and energy harvesting with carbon, are good further reading.

**Companion reading**
- Bendsøe, M. P., & Sigmund, O. (2003). *Topology Optimization: Theory, Methods and Applications*. Springer. · [DOI](https://doi.org/10.1007/978-3-662-05086-6)
- Pfeifer, R., & Bongard, J. (2006). *How the Body Shapes the Way We Think: A New View of Intelligence*. MIT Press. · [DOI](https://doi.org/10.7551/mitpress/3585.001.0001)

<details>
<summary><b>Key papers by lecture</b></summary>

<br>

| Lecture | Papers |
|:--|:--|
| 1 · Actuation & nanomotor physics | [Purcell (1977) *Life at Low Reynolds Number*](https://doi.org/10.1119/1.10903) · [Fan et al. (2011) *Electric Tweezers*](https://doi.org/10.1016/j.nantod.2011.05.003) · [Kim et al. (2014) *Ultrahigh-Speed Rotating Nanoelectromechanical System Devices*](https://doi.org/10.1038/ncomms4632) |
| 2 · High-speed nanomotors | [Paxton et al. (2004) *Catalytic Nanomotors: Autonomous Movement of Striped Nanorods*](https://doi.org/10.1021/ja047697z) · [Wang & Gao (2012) *Nano/Microscale Motors: Biomedical Opportunities and Challenges*](https://doi.org/10.1021/nn3028997) · [Sánchez et al. (2015) *Chemically Powered Micro- and Nanomotors*](https://doi.org/10.1002/anie.201406096) |
| 3 · Artificial muscles | [Pelrine et al. (2000) *High-Speed Electrically Actuated Elastomers with Strain Greater Than 100%*](https://doi.org/10.1126/science.287.5454.836) · [O'Brien & Anderson (2012) *An Artificial Muscle Ring Oscillator*](https://doi.org/10.1109/TMECH.2011.2165553) · [Henke et al. (2017) *Soft Dielectric Elastomer Oscillators Driving Bioinspired Robots*](https://doi.org/10.1089/soro.2017.0022) |
| 4 · Topology optimization | [Svanberg (1987) *The Method of Moving Asymptotes*](https://doi.org/10.1002/nme.1620240207) · [Sigmund (2001) *A 99 Line Topology Optimization Code Written in Matlab*](https://doi.org/10.1007/s001580050176) · [Guest et al. (2004) *Minimum Length Scale … Using Projection Functions*](https://doi.org/10.1002/nme.1064) · [Andreassen et al. (2011) *Efficient Topology Optimization in MATLAB Using 88 Lines of Code*](https://doi.org/10.1007/s00158-010-0594-7) |
| 5 · Robotic materials & AM | [Truby & Lewis (2016) *Printing Soft Matter in Three Dimensions*](https://doi.org/10.1038/nature21003) · [Wehner et al. (2016) *An Integrated Design and Fabrication Strategy for Entirely Soft, Autonomous Robots*](https://doi.org/10.1038/nature19100) |
| 6 · Synthetic cells | [Koman et al. (2018) *Colloidal Nanoelectronic State Machines Based on 2D Materials for Aerosolizable Electronics*](https://doi.org/10.1038/s41565-018-0194-z) · [Liu et al. (2018) *Autoperforation of 2D Materials for Generating Two-Terminal Memristive Janus Particles*](https://doi.org/10.1038/s41563-018-0197-z) |
| 7 · Energy | [Giri et al. *Aluminum-Based Nanogalvanic Compositions Useful for Generating Hydrogen Gas* (US Patent 11,198,923)](https://patents.google.com/patent/US20190024216A1/en) · Book Ch. 18 (above) |
| 8 · Material platforms | [Hauser et al. (2011) *Towards a Theoretical Foundation for Morphological Computation with Compliant Bodies*](https://doi.org/10.1007/s00422-012-0471-0) · Book Ch. 19–21 (above) |

</details>

---

## 📄 License

© 2026 Vijay Raghavan. All rights reserved. The slides, notes, notebooks and text in this repository may be viewed and used for personal study, but may not be copied, redistributed or adapted without written permission. Figures reproduced from textbooks and papers remain the property of their original copyright holders and are credited on the slides where they appear. See [LICENSE](LICENSE.md).

---

<div align="center">

**Autonomy begins with physics.**

<sub>Autonomous Systems & Robotics Lectures · Vijay Raghavan</sub>

</div>
