# Existing Implementations with Code

Currently there is a lack of published code in the internet. Even if there is, implmentation of an method might not match the other ones.
We report here the ones we know that the code exists. We also evaluate if they can be run in GADEN or need modifications.

## Ones That Can be Run in Gaden
* ### [Robotic Gas Source Localization with Probabilistic Mapping and Online Dispersion Simulation (PMFS)](https://arxiv.org/html/2304.08879v3)
* ### [Information-Driven Gas Source Localization Exploiting Gas and Wind Local Measurements for Autonomous Mobile Robots](https://ieeexplore.ieee.org/document/9347683)
* ### [PSGSL: A Probabilistic Framework Integrating Semantic Scene Understanding and Gas Sensing for Gas Source Localization](https://arxiv.org/abs/2501.12812)


These papers are all made written by creators of GADEN, MAPIRlab (HUGE THANKS ❤️ ). While PSGSL extends PMFS, we can say that their state-of-the-art method is **PMFS**. 

Codes for these papers can be found in this [Github repository](https://github.com/MAPIRlab/GasSourceLocalization)

They also provide **Surge cast**, **Surge Spiral** algorithms for baselines.

We can run these algorithms on our scenarios by copying our scenarios in `pmfs_env` folder on the implementation. Then it is similar to running a GADEN scenario:

`ros2 launch main_simbot_launch pmfs_env scenario:=10x6_maze simulation:=sim1 method:=PMFS`

(Benchmarks will be added here.)

## Ones That Can be Run In Gaden with Small Modifications



### A Deep Q-Network for robotic odor/gas source localization: Modeling, measurement and comparative study 2021 - Measurement