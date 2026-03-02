## 1. Anemometers

### 1.1 Gill Instruments WindSonic (2D)

Used in **MAPIRLab's** papers. It measures 2D Wind direction and speed.

Produced and probably shipped from **UK**.

<img width="1655" height="693" alt="resim" src="https://github.com/user-attachments/assets/433265a0-08a5-4ad2-bae7-882349939e42" />

### 1.2 RM Young 81000 (3D)

Used in **MAPIRLab's** another robot, Giraff. Costs around **~3000 dollars**. Probably ships from USA.

### 1.3 Chinese Options?

They are ranging from 30 dollars to 90 dollars

## 2. Gas Sensors

### 2.1 Metal Oxide Sensors (MOX)

#### Figaro TGS Series

The most cited family in academic GSL papers.

Model | Target Gas | Detection Range | Heater Voltage | Typical Price
-- | -- | -- | -- | --
TGS 2600 | Air contaminants (H₂, CO, CH₄, isobutane) | 1–30 ppm (H₂) | 5V | ~$5–10
TGS 2602 | VOCs, NH₃, H₂S, toluene, xylene | 1–30 ppm | 5V | ~$8–12
TGS 2610 | LP gas, butane, methane | 500–10,000 ppm | 5V | ~$5–10
TGS 2620 | Solvent vapors, alcohol | 50–5,000 ppm | 5V | ~$5–10

They are cheap. Only one enough. If gas type also need to be recognized, sensor array combining different types is used.

I guess there are some in Turkey? Maybe delivered in 1-2 weeks?

#### 2.2 MQ Series (Hanwei Electronics)

Model | Target | Range | Notes
-- | -- | -- | --
MQ-2 | LPG, propane, H₂, CO, smoke | 300–10,000 ppm | Very broad, poor selectivity
MQ-3 | Alcohol, ethanol | 25–500 ppm | Used in ethanol plume experiments
MQ-4 | Methane, CNG | 300–10,000 ppm | Natural gas leaks
MQ-135 | Air quality (NH₃, NOₓ, CO₂, benzene) | Broad | Common on Arduino setups
MQ-138 | VOCs (acetone, toluene, ethanol) | 5–500 ppm | Sometimes used in e-noses

Cheaper and widely available but lower quality than Figaro. Popular in low-cost DIY robot builds
and some recent learning-based GSL papers.

## 3. Typical Sensor Configurations in Papers

Platform | Anemometer | Gas Sensor | Paper
-- | -- | -- | --
Rhodon (PatrolBot) | Gill WindSonic | TGS-2600/2602/2611/2620 + MQx + MiCS-5135 array | Olfaction, Vision, and Semantics for Mobile Robots — IRO Project, PMC/Sensors 2019 (MAPIRLab)
Giraff robot | Gill WindSonic | TGS array / miniRAE Lite PID | Ojeda et al. — Information-Driven GSL, IEEE Sensors 2021 (MAPIRLab)
Giraff robot | R.M. Young 81000 | PID (unspecified model) | Ojeda et al. — Probabilistic Mapping + Dispersion Simulation, IEEE TRO 2024 (MAPIRLab)
Khepera IV | Custom wind board | SGX MiCS-5521 | Design & Performance Evaluation Algorithm for OSL, PMC Sensors 2019 (DISAL/EPFL)
Crazyflie 2.0 | None (bout detection) | Figaro TGS-8100 | Rahbar et al. — Smelling Nano Aerial Vehicle, PMC Sensors 2019 (DISAL/EPFL)
Crazyflie 2.1 | None (wind tunnel) | SGX MiCS-5524 | Ercolani, Jin, Martinoli — 3D Gas Sensing Multiple NAVs, PMC Sensors 2023 (DISAL/EPFL)
Khepera III | 3× EPCOS NTC thermal | Figaro TGS-2442 + eNostril MOX array (kheNose) | Turduev et al. — IROS 2010, SMC 2010; Cabrita et al. — IROS 2013; Turduev et al. — AAMAS 2014
miniQ (DFRobot) | None | SGX MiCS-5524 | Marques group experiments (Univ. Coimbra / ISR)
Quadruped (legged) | Gill WindSonic | MOX e-nose array | He, Cheng, Pan, Wang et al. — Dueling DQN, SAGE 2024
UAV / fixed wing | Lightweight custom | MOX or PID | Gas concentration mapping via RL, PMC 2024
AgileX Limo UGV | None (IGDM, no airflow assumed) | SEN15112 (CO₂) + Livox Mid360 LiDAR | Kim, Seo, Jang et al. — Dual-Mode GSL, IEEE RA-L 2025
Simulated agent (UAV) | Known/assumed (no sensor) | Gaussian + binary sensor model | An, Park, Oh — RRT-Infotaxis, Aerospace Sci. & Tech. 2022 (simulation only)
