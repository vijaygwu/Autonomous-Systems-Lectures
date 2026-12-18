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
2. **Read the notes, where there are any.** Every lecture has written notes that work through the reasoning and the equations behind the slides. Lectures 1, 2, 3 and 6 have them as PDFs. The notes for Lectures 4, 5, 7 and 8 are newer drafts, in Markdown, and have not yet been reviewed by the instructor. For every lecture, read the textbook chapter listed in the table: the slides are a summary, and the chapter fills in the reasoning and the evidence.
3. **Run the notebook.** Lectures 3 to 7 each have at least one [notebook](#-notebooks). Each one opens in Google Colab with one click and runs on the free CPU runtime, with no local setup. They generate their own data, and most end with "knobs" to turn and questions to answer.
4. **Check yourself.** Answer the [questions for that lecture](#-check-yourself) before moving on, then compare with the model answers. Most questions come from the concept checks and discussion slides in the decks.
5. **Read one paper.** Pick one from the key papers listed by lecture under [Textbooks & references](#-textbooks--references).

Plan on **4 to 5 hours per lecture**, about 35 to 40 hours for the course. The lecture table gives an estimate for each lecture. Spread a lecture over two sittings if you need to; the notebooks are easier with a fresh head.

> [!NOTE]
> **About the textbook.** *Robotic Systems and Autonomous Platforms* is a paid Elsevier book. Many university libraries give free access to it through ScienceDirect, so check yours first. Chapters can also be bought one at a time from the chapter links under [Textbooks & references](#-textbooks--references). If you can't get the book, the slides, the notes and the key papers for each lecture cover the core ideas. Search a paper's title to find a free copy posted by its authors.

### What's in this repository

```text
.
├── README.md          ← you are here
├── LICENSE.md         ← terms of use
├── requirements.txt   ← packages for running the notebooks locally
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
│   ├── 04-topology-optimization.md  (draft)
│   ├── 05-robotic-materials-additive-manufacturing.md  (draft)
│   ├── 06-synthetic-cells.pdf
│   ├── 07-energy-for-robotic-systems.md  (draft)
│   └── 08-robots-as-material-platforms.md  (draft)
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

| # | Lecture | What it covers | Textbook | Notes | Slides | Time |
|:-:|:--|:--|:--|:-:|:-:|:-:|
| 1 | **Foundations of Actuation & Nanomotor Physics** | Scaling laws, Reynolds number, scallop theorem, Brownian motion, electric and magnetic nanomotors | [Ch. 1](https://doi.org/10.1016/B978-0-08-102260-3.00001-9) | [PDF](notes/01-actuation-and-nanomotor-physics.pdf) | [PDF](slides/01-actuation-and-nanomotor-physics.pdf) | ~4 h |
| 2 | **High-Speed Nanomotor Systems & Applications** | Microswimmers, fabrication, bubble and phoretic propulsion, drag and power, the Péclet number, AI navigation | [Ch. 7](https://doi.org/10.1016/B978-0-08-102260-3.00007-X) | [PDF](notes/02-high-speed-nanomotors.pdf) | [PDF](slides/02-high-speed-nanomotors.pdf) | ~4 h |
| 3 | **Artificial Muscles & Dielectric Elastomer Systems** | Dielectric elastomer actuators, switches, oscillators and logic; rhythm generators; AI for soft systems | [Ch. 2](https://doi.org/10.1016/B978-0-08-102260-3.00002-0) | [PDF](notes/03-artificial-muscles.pdf) | [PDF](slides/03-artificial-muscles.pdf) | ~5 h |
| 4 | **Topology Optimization as AI-Driven Design** | The optimization loop, adjoints as backpropagation, compliant mechanisms, design-time vs. run-time AI | [Ch. 11](https://doi.org/10.1016/B978-0-08-102260-3.00011-1) | [Draft](notes/04-topology-optimization.md) | [PDF](slides/04-topology-optimization.pdf) | ~5 h |
| 5 | **Robotic Materials & Additive Manufacturing** | Extrusion, support-bath and photopolymer printing, rheology, multimaterial robots, closed-loop and learned printing | [Ch. 14](https://doi.org/10.1016/B978-0-08-102260-3.00014-7) | [Draft](notes/05-robotic-materials-additive-manufacturing.md) | [PDF](slides/05-robotic-materials-additive-manufacturing.pdf) | ~4 h |
| 6 | **Synthetic Cells as Robotic State Machines** | Colloidal state machines, 2D-material electronics, memristors, hybrid and event-triggered systems, swarms | [Ch. 15](https://doi.org/10.1016/B978-0-08-102260-3.00015-9) | [PDF](notes/06-synthetic-cells.pdf) | [PDF](slides/06-synthetic-cells.pdf) | ~5 h |
| 7 | **Energy for Next-Gen Robotic Systems** | Structural power, nanocrystalline metals, thermoelectrics, hydrogen from aluminum, AI energy management | [Ch. 18](https://doi.org/10.1016/B978-0-08-102260-3.00018-4) | [Draft](notes/07-energy-for-robotic-systems.md) | [PDF](slides/07-energy-for-robotic-systems.pdf) | ~4 h |
| 8 | **Novel Robotics as Material Platforms** | Microassembly and supermaterials, diamagnetic levitation robots, ambient armor, robotic shields, RL vs. MPC | [Ch. 19](https://doi.org/10.1016/B978-0-08-102260-3.00019-6)–[21](https://doi.org/10.1016/B978-0-08-102260-3.00021-4) | [Draft](notes/08-robots-as-material-platforms.md) | [PDF](slides/08-robots-as-material-platforms.pdf) | ~5 h |

Chapter numbers refer to Walsh & Strano, *Robotic Systems and Autonomous Platforms* (2019). Times are rough: about 1.5 h for a 56–68-slide deck, plus the notes, the chapter and any notebooks. The Lecture 8 deck labels its ambient-armor and robotic-shield parts "Chapter 20" and "Chapter 21"; in the book they are Chapters 19 and 20, and the microassembly part is Chapter 21.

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
- **Reynolds number** `Re = ρuL/µ`, with µ the fluid's viscosity (the deck also writes it η): humans swim at Re ~ 10⁶, bacteria at ~ 10⁻⁵; a worked example puts a gold-nanowire motor at Re ≈ 10⁻³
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

Each notebook opens in Google Colab from the badge at its top, runs on the free CPU runtime, and generates its own synthetic data, so nothing needs downloading. To run one locally instead, run `pip install -r requirements.txt` (Python 3.12 or later) and open it in Jupyter. Every notebook is re-run automatically on each change and once a month, to catch breakage from package updates.

[![Notebooks](https://github.com/vijaygwu/Autonomous-Systems-Lectures/actions/workflows/notebooks.yml/badge.svg)](https://github.com/vijaygwu/Autonomous-Systems-Lectures/actions/workflows/notebooks.yml)

| Lecture | Notebook | What you do | Run |
|:-:|:--|:--|:-:|
| 3 | [Learning a dielectric elastomer oscillator](notebooks/03-dielectric-elastomer-oscillator.ipynb) | Simulate a nonlinear, hysteretic soft actuator and learn its dynamics with a linear baseline, an MLP and an LSTM | [Colab](https://colab.research.google.com/github/vijaygwu/Autonomous-Systems-Lectures/blob/main/notebooks/03-dielectric-elastomer-oscillator.ipynb) |
| 4 | [Topology optimization as AI](notebooks/04-topology-optimization-as-ai.ipynb) | Work through the TO-as-RL and adjoint-as-backprop arguments with interactive demos of morphology and manufacturing constraints | [Colab](https://colab.research.google.com/github/vijaygwu/Autonomous-Systems-Lectures/blob/main/notebooks/04-topology-optimization-as-ai.ipynb) |
| 4 | [Topology optimization lab](notebooks/04-topology-optimization-lab.ipynb) | Optimize a cantilever, fix gray elements with Heaviside projection, compare SIMP and RAMP, then take a design challenge | [Colab](https://colab.research.google.com/github/vijaygwu/Autonomous-Systems-Lectures/blob/main/notebooks/04-topology-optimization-lab.ipynb) |
| 5 | [Fabrication to behavior](notebooks/05-fabrication-to-behavior.ipynb) | Predict a printed robot's behavior from its fabrication settings, run an inverse design search, add bootstrapped uncertainty | [Colab](https://colab.research.google.com/github/vijaygwu/Autonomous-Systems-Lectures/blob/main/notebooks/05-fabrication-to-behavior.ipynb) |
| 6 | [Synthetic cells as state machines](notebooks/06-synthetic-cells-state-machine.ipynb) | Simulate a memristor, the light-AND-chemical gate, an energy budget and a swarm that maps its environment | [Colab](https://colab.research.google.com/github/vijaygwu/Autonomous-Systems-Lectures/blob/main/notebooks/06-synthetic-cells-state-machine.ipynb) |
| 7 | [Energy optimization: RL vs. MPC vs. DP](notebooks/07-energy-optimization-rl-mpc-dp.ipynb) | Manage a battery and a consumable hydrogen source over a mission, and compare learned, optimal and receding-horizon control | [Colab](https://colab.research.google.com/github/vijaygwu/Autonomous-Systems-Lectures/blob/main/notebooks/07-energy-optimization-rl-mpc-dp.ipynb) |

---

## ✅ Check yourself

Try to answer these before moving to the next lecture, then open the model answers. Most questions come from the concept checks and discussion slides in the decks; the rest test one key idea from the lecture.

Questions marked 💬 are for discussion and have no single right answer. A good answer takes a position, names the physics or the trade-off that decides it, and says what evidence would change your mind. For these, the answer block lists the points a strong answer should cover.

<details>
<summary><b>Lecture 1</b></summary>

<br>

1. 💬 What fails first when you shrink a DC motor: torque, heating or control?
2. 💬 What does "good actuation" mean at the nanoscale? Is efficiency, controllability or durability most important?
3. 💬 What limits nanomotor performance first: materials, physics or control?
4. Each of these statements is wrong. Explain why:
   - (a) "A nanomotor will coast after the field turns off."
   - (b) "DC and AC fields both cause rotation."
   - (c) "Rotation speed matches the AC field frequency."
   - (d) "The magnetic bearings rotate the motor."

<details>
<summary><i>Model answers</i></summary>

<br>

1. **Points to cover:** torque comes from volume forces and scales roughly as L³, while friction, adhesion and drag scale as L² or L, so they win as the motor shrinks. Bearings fail early because surface roughness becomes comparable to the feature size and lubricants stop working. Heating and control matter, but the torque-to-friction ratio usually breaks first.
2. **Points to cover:** at low Re almost all input energy is lost to viscous drag, so efficiency is low in every design. Controllability (steering, starting and stopping on command) and durability (wear sets the lifetime) usually decide whether a device is useful. Your ranking should depend on the application you choose.
3. **Points to cover:** the physics (no inertia, Brownian noise, linear drag) sets hard limits. Materials set durability and speed: in the deck's record device, Ti bearings kept speed loss under 10% over 80 hours. Control becomes the bottleneck once a single device works and you need many devices or closed-loop operation.
4. (a) At Re ≪ 1 there is no inertia. Forces balance at every instant, so motion stops as soon as the drive is removed. <br>(b) A DC field causes translation (electrophoresis). An AC field aligns the nanowire (electro-orientation). Continuous rotation needs a rotating AC field (electrorotation). <br>(c) Rotation is asynchronous. Torque comes from the phase lag between the field and the dipole it induces, and the speed is set where that torque balances viscous drag (`τ = γω`). The field turns at tens of kHz, far faster than the motor. <br>(d) The bearings anchor the motor magnetically and reduce friction. The torque comes from the electric field.

</details>

</details>

<details>
<summary><b>Lecture 2</b></summary>

<br>

1. 💬 Which propulsion mechanism scales best?
2. 💬 Is speed or control the main bottleneck?
3. 💬 What defines autonomy at the microscale, and is it meaningful there at all?
4. 💬 Should future nanomotors prioritize speed or intelligence?
5. If a swimmer's speed doubles, what happens to the drag force and to the power it needs?
6. A swimmer moves at U, with diffusion coefficient D, over a length scale L. When is its motion directed rather than random?

<details>
<summary><i>Model answers</i></summary>

<br>

1. **Points to cover:** compare bubble recoil, self-diffusiophoresis, self-electrophoresis and externally driven magnetic propulsion. Weigh three things: how thrust scales with size, whether the device needs fuel (and whether the fuel is toxic, such as H₂O₂), and how long it runs. Fuel-free external fields usually win on lifetime and biocompatibility; chemical propulsion wins on autonomy.
2. **Points to cover:** speed costs power quadratically (see question 5) and shortens lifetime. Without control, a fast swimmer just diffuses faster. Most applications, such as drug delivery, need precise positioning more than speed.
3. **Points to cover:** at this scale autonomy is not onboard computation. It is behavior that adapts to the environment: chemotaxis, run-and-tumble, response to gradients. The deck's phrase is that *autonomy emerges from adaptation, not precision*.
4. **Points to cover:** connect this to questions 2 and 5. Name a target application and say what it needs.
5. Drag `F ~ µLU` is linear in U, so it **doubles**. Power `P ~ F·U ~ µLU²`, so it **quadruples**.
6. Compare the Péclet number `Pe = UL/D`. When Pe ≫ 1, self-propulsion dominates and motion is directed. When Pe ≪ 1, Brownian diffusion dominates (`⟨Δx²⟩ = 2Dt`). Smaller swimmers have larger D and smaller L, so they need a higher U to stay directed.

</details>

</details>

<details>
<summary><b>Lecture 3</b></summary>

<br>

1. 💬 Should control be embedded in the material or centralized?
2. 💬 Will AI replace analytical models of soft materials?
3. 💬 Where do dielectric elastomer actuators make the most sense, and where are motors still better?
4. Why does a ring oscillator need an *odd* number of inverters?
5. Maxwell stress scales as `p ∝ εE²` with `E = V/t`, where t is the film thickness. What happens to the actuation pressure if you halve the film thickness at the same voltage?

<details>
<summary><i>Model answers</i></summary>

<br>

1. **Points to cover:** embedded control (DE logic, oscillators) needs no microcontroller and is robust and distributed, but it is slow (seconds-scale) and hard to reprogram. Centralized control is flexible and fast to change, but it needs wiring, power and electronics. The deck's hybrid answer uses material logic for fast local loops and AI for slow adaptation.
2. **Points to cover:** learned models handle hysteresis, viscoelasticity and aging that equations capture poorly; the Lecture 3 notebook shows this. Analytical models still give interpretability, extrapolation and physical limits such as breakdown and pull-in. A physics-informed combination is the likely outcome.
3. **Points to cover:** DEAs suit compliant, quiet, lightweight jobs that need large strain at low force, such as grippers, crawlers and haptics. Motors are still better for high force, high precision, continuous rotation and long life. DEAs also need kilovolts and are limited by breakdown and fatigue.
4. Each inverter flips its input. With an even number, the signal comes back to its starting value after one trip around the ring, so the ring has a stable state and stays there. With an odd number, no assignment of states is consistent around the ring, so the signal keeps flipping. The ring oscillates, with a period set by the sum of the inverter delays.
5. E doubles, so the pressure goes up **four times**. The cost is that the breakdown limit and pull-in instability are reached at a lower voltage, so thinner films give more actuation per volt but less safety margin.

</details>

</details>

<details>
<summary><b>Lecture 4</b></summary>

<br>

1. If topology optimization is a kind of AI, what plays the role of the agent, the environment and the reward?
2. What goes wrong when the objective is poorly chosen or a constraint is missing?
3. 💬 Should humans always understand AI-designed geometry?
4. 💬 Can the most capable robots really "never think at runtime"? Where does the argument stop working?

<details>
<summary><i>Model answers</i></summary>

<br>

1. The **agent** is the optimizer (for example MMA), which updates the element densities. The **state** is the material distribution, and an **action** is a density update. The **environment** is the physics solver (finite elements), which returns the structure's response. The **reward** is the objective, such as negative compliance, subject to constraints such as volume. The analogy has limits: the gradients are exact, from the adjoint, and nothing explores the way an RL agent does. It works better as an analogy to gradient-based learning than to RL.
2. The optimizer exploits whatever the objective leaves unstated. It can produce gray, checkerboard or unprintable designs; designs that only work for the one load case they were given (overfitting); or designs that violate a requirement nobody encoded, such as buckling, stress limits or overhangs. *TO discovers solutions; it does not invent them.*
3. **Points to cover:** certification and safety arguments need people to understand the design, but optimized designs can still be verified by test and analysis without anyone knowing why they are that shape. Distinguish *explaining* a design from *verifying* it.
4. **Points to cover:** geometry handles conditions you anticipated. It cannot respond to new environments, changing goals or damage you did not plan for. The argument holds for the structure; runtime intelligence is still needed for decisions. Give an example where each is the right choice.

</details>

</details>

<details>
<summary><b>Lecture 5</b></summary>

<br>

1. 💬 Is intelligence best placed in software, or in structure and material?
2. 💬 Is learned fabrication too opaque? How would you certify a printer that keeps learning?
3. 💬 Should adaptability be constrained, and who is responsible for an emergent failure?
4. Why does the lecture call rheology a "hidden state variable" in extrusion printing?

<details>
<summary><i>Model answers</i></summary>

<br>

1. **Points to cover:** morphological computation moves work into the body: passive compliance, print paths that encode deformation, robotic materials. That saves power and computation, but it is fixed when the part is made. Software adapts but costs power and adds failure modes. Tie your answer to a specific robot.
2. **Points to cover:** certify the process envelope, not each weight update: freeze a model version per certified build, log the parameters for every part, and test output parts against print-fidelity metrics. Physics-informed models and digital twins make the model's behavior easier to check.
3. **Points to cover:** bound adaptation to an envelope that has been verified. Then assign responsibility across the designer, the operator and whoever approved the learning process. Say what has to be logged so a failure can be traced.
4. Ink viscosity and yield stress change with time, temperature and batch, and they decide whether a printed line holds its shape. They are rarely measured during a print, so the printer has to infer them from what it can see. That is the reason for closed-loop and learned printing.

</details>

</details>

<details>
<summary><b>Lecture 6</b></summary>

<br>

1. Map a synthetic cell onto `X(k+1) = f(X(k), U(k))`: what are its inputs, state, transition and output?
2. Why does an event-triggered system save energy compared with a clocked one?
3. What is still missing between today's synthetic cells and a fully autonomous colloidal robot?

<details>
<summary><i>Model answers</i></summary>

<br>

1. The **inputs U** are light (sensed by the photodiode) and chemical concentration (sensed by the chemiresistor). The **state X** is the memristor's resistance, which is a stored bit. The **transition f** works by voltage division: when both inputs are high, the voltage across the memristor passes its switching threshold and it switches to low resistance. Otherwise its state stays the same. The **output Y = g(X)** is the memristor state, read out later, for example electrically or by laser readout after collection.
2. A clocked system spends switching energy (about `½CV²` per transition) on every cycle, whether or not anything changed. An event-triggered system computes only when an input crosses a threshold. On a nW–µW budget, with storage that shrinks as L³, idle cycles are energy the particle cannot afford.
3. **Actuation**, so the particle cannot move toward what it senses. Also onboard energy beyond harvesting, richer computation than a few bits, and communication between particles. Today the cells sense and remember but cannot act.

</details>

</details>

<details>
<summary><b>Lecture 7</b></summary>

<br>

1. 💬 Design a drone powered by nanogalvanic aluminum: define its energy budget, the AI control policy, and its failure modes.
2. Given a robot's mass and compute load, estimate the hydrogen it needs, the conversion efficiency, and the runtime gained.
3. 💬 Should a robot be allowed to consume its own structure for fuel? How do you weigh the mission against survivability?

<details>
<summary><i>Model answers</i></summary>

<br>

1. **Points to cover:** the power for hover and for compute, mission length, and how much aluminum and water to carry. A hybrid split, with the battery for baseline and hydrogen for surges, as in the lecture. A policy that decides when to trigger the reaction: compare the RL, DP and MPC results in the Lecture 7 notebook. Failure modes: overpressure, leaks, reaction runaway or stall, and the mass of hydroxide by-product.
2. **A worked approach.** From `2Al + 6H₂O → 2Al(OH)₃ + 3H₂`, each mole of Al gives 1.5 mol H₂. One kg of Al is 37 mol, so it gives about 56 mol H₂, or about 0.11 kg. At about 120 MJ/kg (lower heating value) that is about 13 MJ, or 3.7 kWh, of chemical energy. A fuel cell at about 50% efficiency delivers about 1.9 kWh of electricity per kg of Al. Runtime gained = delivered energy ÷ average power (motion plus compute). Then repeat with your own robot's mass and power draw. Remember that the water also has to be carried or found, like the Arctic rover's ice.
3. **Points to cover:** what the robot can sacrifice without losing structural integrity or safety, and who sets that limit. Whether the decision should be made by the robot autonomously or approved by a person. How the answer changes if the robot is near people.

</details>

</details>

<details>
<summary><b>Lecture 8</b></summary>

<br>

1. Why does moving protection away from the body relax the constraints on the material?
2. 💬 When would you choose reinforcement learning over model-predictive control for a robotic shield, and when the reverse? Consider adaptability, stability, compute cost and interpretability.
3. Why does diamagnetic levitation give wear-free motion, and why does that suit massively parallel microfactories?
4. 💬 A simulation reports that robotic shields raise survivability by 36%. What would you check before trusting that number?

<details>
<summary><i>Model answers</i></summary>

<br>

1. Armor worn on the body has to be light, flexible and thin, and stop the projectile within millimeters. A shield placed away from the body (stand-off) has room to deform and more distance to slow and destabilize the projectile. It can also be heavier, carried by a robot instead of a person, and built to take several hits. Its weight and comfort no longer limit the material choice.
2. **Points to cover:** MPC needs a model, but it gives stability guarantees, handles constraints explicitly and can be explained, which matters for safety-critical positioning. RL handles environments that are hard to model and adapts to new situations, but it is hard to verify, needs a lot of training (usually in simulation) and can fail unpredictably when conditions differ from training. Hybrids are common: RL for high-level choices, MPC for low-level motion.
3. The robot (a magnet array) floats over a diamagnetic layer of pyrolytic graphite, so nothing touches. With no contact there is no friction or wear, and positioning can reach submicron precision. The robot is driven by currents in a printed circuit board underneath. Because each robot is simple and cheap and needs no bearings, many can run in parallel, and throughput grows with the number of robots.
4. **Points to cover:** the threat model and the scenarios simulated; how the baseline was defined; sensitivity to shield mass, speed and energy (the deck notes trade-offs in energy and shield mass); whether the result has been validated physically; and the variance across runs, not just the mean.

</details>

</details>

---

## ⚖️ Ethics & responsible deployment

Autonomy that lives in materials raises its own questions: such systems are hard to inspect, hard to retrieve and hard to switch off. These themes run through the lectures:

| Theme | What to look for | Lecture |
|:--|:--|:-:|
| **Bioaccumulation and unintended interactions** | Nanomotors in the body and the environment; regulatory hurdles | 2 |
| **Understanding AI-designed geometry** | Whether people must be able to explain an optimized design | 4 |
| **Verifying adaptive systems** | Proving that learned fabrication and emergent behavior are correct; materials that age | 5 |
| **Dispersal and retrieval** | Aerosolized electronics: persistence, toxicity, recovery | 6 |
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
| 7 · Energy | [Giri et al. (2021) *Aluminum Based Nanogalvanic Compositions Useful for Generating Hydrogen Gas and Low Temperature Processing Thereof* (US Patent 11,198,923 B2)](https://patents.google.com/patent/US11198923B2/en) · Book Ch. 18 (above) |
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
