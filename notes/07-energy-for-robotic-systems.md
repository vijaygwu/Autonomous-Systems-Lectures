# Energy for Next-Gen Robotic Systems

*Structural Power, Nanocrystalline Metals, and AI-Controlled Energy*

Dr. Vijay Raghavan

> [!WARNING]
> Draft notes written from the lecture slides. Not yet reviewed by the instructor.

This chapter treats energy as a design problem that runs from the atom to the mission plan. It explains why batteries limit small robots, how nanocrystalline metals can carry load and supply energy, how aluminum and water make hydrogen, and why an AI controller must decide when that energy is released.

Companion notebook: [`notebooks/07-energy-optimization-rl-mpc-dp.ipynb`](../notebooks/07-energy-optimization-rl-mpc-dp.ipynb).

## 1 The Core Problem: Endurance

Most robots do not stop because their software fails. They stop because they run out of energy. **Endurance**, the time a robot can operate before it must recharge or refuel, limits almost every mission. Battery weight dominates small platforms, energy density constrains mission duration, and on-board AI adds compute, which adds power demand.

### 1.1 Specific Energy and Why Mass Dominates

Two numbers describe an energy store. **Specific energy** is energy per unit mass (Wh/kg). **Energy density** is energy per unit volume (Wh/L). For a robot that carries its own energy, specific energy matters most. Runtime is roughly

$$
t_{\text{run}} \approx \frac{e \, m_{\text{batt}}}{P_{\text{avg}}}
$$

where $e$ is the battery's specific energy, $m_{\text{batt}}$ its mass and $P_{\text{avg}}$ the average power draw.

The trap is that battery mass also raises power demand. A heavier drone needs more thrust to hover, and a heavier rover needs more force to climb. So doubling the battery does not double the runtime. On small platforms the battery is often the heaviest single part, and the returns from adding more shrink quickly.

> [!NOTE]
> **Key idea**
>
> Endurance is set by energy per unit mass, not by energy alone. Every gram of energy storage must also be carried.

### 1.2 Why AI Makes This Urgent

Edge autonomy moves computation onto the robot. On-board inference needs continuous power, and there is no cloud to offload it to. Compute becomes a load in the power budget next to sensors, communications, actuation and propulsion. Compute and energy must therefore be designed together, and power management itself becomes a job for AI.

On the supply side, the lecture lists batteries (reversible, moderate specific energy), capacitors (high power, little energy), fuel cells (energy set by the fuel carried), hybrid systems, and environmental harvesting (usually low power and dependent on conditions).

> [!TIP]
> **Design rule**
>
> Match each supply to the load it suits. Batteries cover steady loads, high-power sources cover surges, and harvesting recovers energy that would otherwise be wasted.

## 2 From Discrete Components to Multifunctional Materials

In a conventional robot, structure, battery and actuators are separate parts, designed on their own and bolted together. The battery is **parasitic weight**: it adds mass but carries no load. The frame carries load but stores no energy. Mass and volume are used inefficiently.

A **multifunctional material** does more than one job at once. Here the main pairing is structure plus energy: **structural batteries** (load-bearing parts that store electrochemical energy), **energy-generating alloys** (structural metals that react to release energy on demand), and material-level intelligence (material state that the controller can sense and manage). The shift is from coupling components at the system level to combining functions inside the material, with AI managing how supply and demand interact.

> [!NOTE]
> **Key idea**
>
> If the structure can also store or release energy, the parasitic mass of a separate battery shrinks. The structure starts paying for its own weight.

## 3 Nanocrystalline Metals

### 3.1 What They Are

Most metals are made of many small crystals called **grains**. Where two grains meet, the atoms are misaligned. This thin region is a **grain boundary**. A **nanocrystalline** metal has an average grain size $d$ below about 100 nm, compared with tens of micrometers in ordinary engineering metals. The result is a high fraction of atoms in boundaries, much higher strength, higher reactivity, and altered physical properties.

### 3.2 Grain Boundary Physics

Grain boundaries are about 0.5 to 1 nm thick. A simple estimate of the volume fraction of material in boundaries is

$$
f_{\text{gb}} \approx \frac{3\delta}{d}
$$

where $\delta$ is the boundary thickness. The $1/d$ dependence comes from surface area per unit volume. Boundaries are negligible in coarse metals but dominate at the nanoscale, and when they dominate they control the properties. Atoms diffuse faster along boundaries than through the crystal, so transport and reactivity increase. This is the link to energy.

> [!NOTE]
> **Check your understanding**
>
> Take $\delta = 1$ nm. Estimate $f_{\text{gb}}$ for $d = 10\ \mu\text{m}$, 100 nm and 10 nm.
>
> *Answer:* about 0.03%, 3% and 30%. Only at 10 nm are boundaries a major part of the material. (The formula overestimates at very small $d$, but the trend holds.)

The deck's Figures 18.3 and 18.4 show a grain-boundary schematic and grain size against boundary volume fraction.

### 3.3 Hall–Petch Strengthening and Its Breakdown

Metals deform by the motion of **dislocations**, line defects in the crystal. Grain boundaries block them, so smaller grains need more stress to keep deformation going. The **Hall–Petch relation** is

$$
\sigma_y = \sigma_0 + k \, d^{-1/2}
$$

where $\sigma_y$ is the yield strength (the stress at which permanent deformation begins), $\sigma_0$ the lattice friction stress, and $k$ a material constant. Shrinking grains from 10 μm to 10 nm multiplies the grain-size term by $\sqrt{1000} \approx 32$. This is how nanocrystalline metals reach the order-of-magnitude rise in yield strength the lecture describes.

Below about 15 nm, the trend reverses. This is the **negative** (or inverse) **Hall–Petch** effect. Grains become too small to hold piles of dislocations, and deformation shifts to the boundaries themselves, through grain-boundary sliding and grain rotation. The lecture calls this grain-boundary mediated deformation.

> [!TIP]
> **Design rule**
>
> Smaller grains are stronger only down to a limit, about 15 nm here. Below that, boundaries carry the deformation and strength stops improving.

### 3.4 The Thermal Stability Challenge

Each unit area of boundary stores a **grain-boundary energy** $\gamma_{\text{gb}}$, because its atoms are out of place. A nanocrystalline metal has a huge boundary area, so it stores a lot of excess energy. Thermodynamics favors releasing it: if atoms can move, large grains grow at the expense of small ones. The driving pressure for this **grain growth** scales roughly as $\gamma_{\text{gb}}/d$, so the finest grains are the most unstable.

Nanocrystalline metals can therefore coarsen at moderate temperatures, far below melting. When they do, the strength and reactivity are lost. This is the main barrier to bulk structural use.

### 3.5 Stabilization Mechanisms

**Kinetic stabilization** slows boundary motion without removing the driving force. In **Zener pinning**, fine second-phase particles sit on boundaries, and a boundary must pull free of them to move. In **solute drag**, dissolved atoms gather at boundaries, and a moving boundary must drag these slow-diffusing atoms along.

**Thermodynamic stabilization** removes the driving force. Certain solutes prefer to sit at boundaries (they **segregate**), which lowers $\gamma_{\text{gb}}$. If it falls far enough, growth gains little or no energy, and the nanostructure can survive much higher temperatures. Choosing alloying elements to do this is grain-boundary engineering.

> [!NOTE]
> **Key idea**
>
> Kinetic stabilization puts obstacles in the way of grain growth. Thermodynamic stabilization removes the reason for it.

### 3.6 Mechanical Alloying (Ball Milling)

**Mechanical alloying** makes nanocrystalline powder by **ball milling**. Powder is sealed in a container with hard balls and shaken or rotated at high energy. Each collision traps particles between balls and deforms them severely. Particles **cold weld** together when pressed into contact, then **fracture** once they have work-hardened. Over many such cycles, dislocations rearrange into new boundaries and the grains are refined to the nanoscale. Elements are mixed at the atomic level, which can give alloys that are hard to make by melting.

The lecture lists its advantages: industrial-scale capability, flexible compositions, extreme grain refinement, and a powder product that can feed additive manufacturing.

## 4 Thermoelectrics

Fine grains also enhance charge transport and diffusion, and make surface effects dominant. Two energy uses follow: thermoelectric conversion and hydrogen generation.

A **thermoelectric** (TE) material turns a temperature difference into a voltage (the **Seebeck effect**). A robot can use it to convert waste heat into electricity. Its quality is the dimensionless **figure of merit**

$$
ZT = \frac{S^2 \sigma T}{\kappa}
$$

- $S$: Seebeck coefficient, the voltage per kelvin of temperature difference (V/K)
- $\sigma$: electrical conductivity; high $\sigma$ means low resistive loss
- $T$: absolute temperature (K)
- $\kappa$: thermal conductivity; low $\kappa$ keeps the temperature difference from leaking away

A good thermoelectric conducts electricity well but heat poorly. This is hard, because the electrons that carry charge also carry heat. But heat is also carried by lattice vibrations (**phonons**), and grain boundaries scatter phonons more strongly than electrons. Nanostructuring therefore cuts $\kappa$ while keeping much of $\sigma$, which raises $ZT$.

> [!NOTE]
> **Check your understanding**
>
> Nanostructuring cuts $\kappa$ by 30% and $\sigma$ by 10%, with $S$ unchanged. By what factor does $ZT$ change?
>
> *Answer:* $0.9/0.7 \approx 1.29$, a 29% gain. With no loss in $\sigma$ it would be $1/0.7 \approx 1.43$.

**Half-Heusler** (HH) alloys are ordered intermetallic compounds of the form XYZ. The lecture presents them as candidate structural thermoelectrics: mechanically strong, with moderate performance ($ZT \approx 1$) that depends on grain size. Whether $ZT > 2$ can be reached in a structural material is an open question.

## 5 Hydrogen from Aluminum and Water

### 5.1 Hydrogen as an Energy Vector

An **energy vector** carries stored energy from where it is made to where it is used. The deck quotes 142 MJ/kg for hydrogen. That is its **higher heating value** (HHV), which includes the heat recovered when the product water condenses. The **lower heating value** (LHV), about 120 MJ/kg, leaves that out and is the usual basis for fuel-cell estimates.

Hydrogen gas is hard to store: it is bulky, and compressing or liquefying it adds mass. The lecture's alternative is to carry the hydrogen locked in solid aluminum and release it by adding water.

### 5.2 The Aluminum–Water Reaction

$$
2\text{Al} + 6\text{H}_2\text{O} \rightarrow 2\text{Al(OH)}_3 + 3\text{H}_2
$$

The reaction is exothermic: it produces hydrogen and heat. Normally it does not proceed. In air or water, aluminum forms a thin, dense, stable oxide layer within moments. This **passivating oxide** keeps water away from the metal underneath, which is why aluminum boats do not dissolve. To make hydrogen, the oxide must be disrupted and kept from re-forming. A known route is alloying with gallium, which is expensive.

> [!NOTE]
> **Worked example: hydrogen from 1 kg of aluminum**
>
> 1. Al is about 27 g/mol, so 1 kg is about 37 mol.
> 2. Each mole of Al gives 1.5 mol H₂, so about 56 mol H₂, or about 0.11 kg.
> 3. At about 120 MJ/kg (LHV), that is about 13 MJ, or 3.7 kWh, of chemical energy.
> 4. A fuel cell at about 50% efficiency delivers about 1.9 kWh of electricity per kg of Al.
>
> Runtime gained = delivered energy ÷ average power. The water must be carried or found, and the Al(OH)₃ by-product stays on board unless ejected. The reaction heat is extra, not counted here (Section 7).

### 5.3 Nanogalvanic Alloys

A **galvanic cell** forms when two different metals touch in an electrolyte. The more reactive metal corrodes as the anode. Engineers normally avoid this. A **nanogalvanic alloy** exploits it: a second phase is spread through the aluminum at the nanoscale, so that each tiny contact acts as a galvanic cell. When water arrives, these cells drive rapid corrosion of the aluminum, breaking through the oxide and sustaining the reaction. Ball milling (Section 3.6) suits making such fine mixtures.

The deck states that nanogalvanic alloys generate hydrogen rapidly, at room temperature, with no gallium. It reports about 1000 mL of H₂ per gram of Al in about 1 minute, 100% of theoretical yield within minutes, and stable powder handling. Figure 18.8 shows the generation curves. It also states that the feedstock has higher gravimetric and volumetric energy density than batteries and is comparable to gasoline in some metrics. Any such comparison depends on what is counted: whether water is carried, whether reaction heat is used, and fuel-cell efficiency.

> [!NOTE]
> **Check your understanding**
>
> What is the theoretical maximum volume of H₂ from 1 g of Al at 25 °C and 1 atm?
>
> *Answer:* 1 g Al ≈ 0.037 mol, giving ≈ 0.056 mol H₂. At about 24.5 L/mol, that is about 1.36 L. So the deck's ~1000 mL in ~1 minute is most of the theoretical yield, released very fast.

## 6 Printed Reactive Structures

Ball-milled powder can feed **additive manufacturing** (AM). The lecture names selective laser melting, binder jetting, cold spray and friction stir AM. Cold spray and friction stir stay below the melting point, which matters because heat drives grain growth (Section 3.4).

The concept is to print a structural part with **reactive regions** embedded in it. Most of the part carries load. The reactive regions are emergency fuel, and AI decides when to use them. To prevent accidental reaction, the lecture lists passive coatings, selective coating of regions, controlled-release materials and AI monitoring of exposure. To start the reaction on purpose, it lists microfluidic water routing, controlled flow activation, hollow truss structures and AI-regulated reaction zones.

A **digital twin**, a simulation kept in step with the real system, can predict hydrogen yield and structural degradation as regions are consumed, and help choose which regions to sacrifice. **Topology optimization** (Lecture 4) gains a new goal: a structure that degrades gracefully and keeps its load paths after the reactive regions are gone.

> [!TIP]
> **Design rule**
>
> The parts you plan to burn must not be the parts that hold the robot together. Design the load paths for the structure that remains at the end of the mission.

Taken to its limit, this is the **self-cannibalizing robot**, which uses its own structure as last-resort fuel, with AI managing the rate of degradation. The lecture poses it as a debate: its ethics, mission priority against survivability, redundancy, and where the limits of autonomy lie. Should the robot decide alone, or should a person approve?

## 7 System Architectures

A **hydrogen-to-power** chain has five parts: a nanogalvanic reaction chamber, hydrogen routing with pressure regulation, a fuel cell, a battery buffer, and AI-controlled flow. The lecture's demonstrations are a hydrogen-inflated balloon (pointing to buoyant UAVs, inflatable limbs and on-demand lift) and a small vehicle with a reaction chamber, pressure regulator and micro fuel cell, with a battery driving the motor.

> [!NOTE]
> **Key idea**
>
> The battery buffer is essential. Reactions and fuel cells respond slowly. The battery handles fast load changes while hydrogen supplies the bulk of the energy.

The lecture's **hybrid architecture** gives each source a role: battery for baseline load, nanogalvanic hydrogen for surges, thermoelectrics for waste heat, and AI to arbitrate. Because the Al–water reaction is exothermic, its heat can drive a thermoelectric generator. This is **cascade energy conversion**: waste from one stage feeds the next, raising overall efficiency. Fuel can also come in swappable **micro-reactor cartridges**, with AI monitoring reaction kinetics to predict how far a mission can be extended.

Structural batteries and nanogalvanic alloys are complementary. A structural battery releases energy continuously and can be recharged. A nanogalvanic alloy releases energy on demand and is consumed. Weight tradeoffs and the mission decide which to use, which the lecture frames as an AI selection strategy.

## 8 AI for Energy Management

### 8.1 Energy as a Decision Variable

In **energy-aware autonomy**, energy is a decision variable, not a background limit. Mission plans include energy cost, and the state of the material (how much reactive aluminum is left, how degraded the structure is) shapes the policy. For a reactive source, the controller must predict mission duration, model demand, trigger hydrogen generation, and avoid overpressure. Its safety functions include overpressure prediction, leak detection, anomaly detection and autonomous shutdown. Other failure modes are a reaction that runs away or stalls, and the growing mass of hydroxide by-product.

### 8.2 Three Ways to Decide When to React

The lecture frames the trigger decision as reinforcement learning: the **state** is battery level and mission time, the **action** is whether to activate the reaction, and the **reward** is endurance, under constraints.

The companion notebook builds this in simulation. A robot has a 120 Wh battery and 60 g of nanogalvanic fuel feeding a fuel cell. It follows a 180-minute load trace made of a base load, movement and random AI compute bursts. After each activation a short **cooldown** blocks the next one, standing in for pressure and thermal limits. A `water_availability` parameter can make activations fail at random. Four controllers are compared:

- **Baseline heuristic**: activate when the battery is below 35% or the load is heavy.
- **Tabular Q-learning (RL)**: model-free. The robot learns a table of values $Q(s,a)$ over discretized states by trial and error across many simulated episodes. Reward is +1 per minute survived, minus penalties for fuel used and for reacting at low load, and a large penalty for running out of power.
- **Dynamic programming (DP)**: given the known load trace, it works backward from the end of the mission and finds the best action for every gridded state at every minute. It is optimal for that trace, up to grid resolution, but needs a perfect model and perfect foresight.
- **Model-predictive control (MPC)**: each minute, it searches action sequences 12 minutes ahead (by beam search), applies the first action, then replans.

The Q-learning update after each step is

$$
Q(s,a) \leftarrow Q(s,a) + \alpha \left[ r + \gamma \max_{a'} Q(s',a') - Q(s,a) \right]
$$

where $\alpha$ is the learning rate, $\gamma$ the discount factor, $r$ the reward and $s'$ the next state. The bracket is the error between the old estimate and the new one (reward plus discounted best future value).

In the notebook's saved run, runtimes were: baseline 100 min, RL 101 min, DP 109 min, MPC 73 min. Your numbers will change with the random seed and parameters. DP does best because it knows the whole future. RL roughly matches the hand-written rule without being given a model, and still falls well short of DP. MPC does worst in this run. A likely reason is its short horizon: battery depletion lies beyond the 12-minute window, so a planner that also pays for fuel used can save fuel until it is too late.

> [!NOTE]
> **Check your understanding**
>
> In the notebook, set `water_availability = 0.8` and rerun. Which controllers lose the most runtime? Then increase the MPC horizon `H`. Does MPC catch up with DP?
>
> The notebook sets `e_fuel_wh_per_g = 3.7`, the chemical energy carried by the hydrogen from 1 g of Al (Section 5.2). Aluminum's full oxidation energy is about 8.7 Wh/g. Where does the difference go, and how could a robot recover some of it? (Hint: Section 7.) Rerun with 8.7 to see how much the controllers' runtimes depend on this number.

> [!TIP]
> **Design rule**
>
> Use DP, with the future known, as the benchmark for the best possible result. Judge RL and MPC by how close they come to it when the future is uncertain.

### 8.3 Edge AI and Co-Design

The controller, and every other AI task, also draws power. The lecture lists inference scheduling, low-power sleep modes, model compression and energy-aware planning. More AI means more compute, so systems can scale compute dynamically, pick models by the energy available, and choose hardware (edge TPU or GPU) by efficiency as well as speed. The broader goal is to co-design materials and AI: joint multi-objective optimization, learning-enabled material selection, and physics-informed machine learning.

## 9 Designing the Solution Space

Every design is bounded by water availability, structural integrity, reaction controllability and the need for autonomous self-management. Promising settings are cold regions with ice, disaster zones, space missions that recycle water, and long-endurance military platforms.

The lecture scenario is an autonomous **Arctic rover** with little sunlight, so solar harvesting is weak, but with ice available as water. AI manages hydrogen generation. Ice must be melted before it reacts, and the reaction heat can help.

> [!NOTE]
> **Check your understanding**
>
> An Arctic rover draws 100 W on average. Using Section 5.2, how long does 1 kg of aluminum extend its mission?
>
> *Answer:* about 1.9 kWh ÷ 0.1 kW ≈ 19 hours, before accounting for the Al(OH)₃ mass, the energy to melt ice, or extra heat recovered by thermoelectrics.

Typical industry questions from the lecture: design a nanogalvanic-powered drone, with its energy budget, AI control policy and failure modes; and, given a robot's mass and compute load, estimate the hydrogen needed, the conversion efficiency and the runtime gained. Research frontiers include grain size optimization, stabilized half-Heusler systems, self-healing multifunctional metals, AI-designed alloys, and real-time control of structure and energy together.

## 10 Summary

1. Endurance is the core limit on robots. It is set by specific energy, and on-board AI adds to the load.
2. Multifunctional materials let the structure store or release energy, so less mass is parasitic.
3. Nanocrystalline metals (grains below 100 nm) gain strength by Hall–Petch, which reverses below about 15 nm, and reactivity because boundaries dominate. They must be stabilized against grain growth, kinetically or thermodynamically. Ball milling makes them as powders.
4. Nanostructuring raises thermoelectric $ZT$ by scattering phonons. Half-Heusler alloys are candidate structural thermoelectrics.
5. Aluminum and water make hydrogen and heat once the passivating oxide is broken. Nanogalvanic alloys do this at room temperature without gallium.
6. Additive manufacturing can embed reactive regions in structures, and topology optimization keeps the structure sound as they are consumed.
7. Hybrid architectures use a battery for baseline load, hydrogen for surges and thermoelectrics for waste heat.
8. AI is essential for safe, optimal operation. The notebook compares RL, DP and MPC for deciding when to react.

**Closing perspective.** Future robots will be designed at the material level. Energy becomes part of the robot's intelligence, and materials and AI evolve together to redefine the limits of endurance.
