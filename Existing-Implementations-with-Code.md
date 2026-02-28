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

* ### [A Deep Q-Network for robotic odor/gas source localization: Modeling, measurement and comparative study](https://www.researchgate.net/publication/352769139_A_Deep_Q-Network_for_Robotic_OdorGas_Source_Localization_Modeling_Measurement_and_Comparative_Study)

They provide the weights and local training code for the model in this [Github repository](https://github.com/cxxacxx/DQN_OSL) 

While they transfer the model in GADEN and achieve good results, code on Github is not GADEN compatible so it needs modifications or wrapper.

Also it is trained on 10x10 environments. So it is not suitable for environments.

---

* ### [An Exploration-Enhanced Search Algorithm for Robot Indoor Source Searching](https://ieeexplore.ieee.org/document/10665938)

They provide the source code and it is tested in GADEN. The source code can be found in this [Github repository](https://github.com/mwanggh/An-Exploration-Enhanced-Search-Algorithm-for-Robot-Indoor-Source-Searching?tab=readme-ov-file)

Weirdly, they provide their scenarios in Huggingface platform.
Only downside is they provide the code in ROS, not ROS2. So we need to create a wrapper on it.

## Ones We Cannot Run On GADEN

* ### [Deep Learning Based Topography Aware Gas Source Localization with Mobile Robot](https://ieeexplore.ieee.org/document/11128134)

There is no simulator? I guess they train it on real data with human-in-the-loop. They also do not specify the movement method.
[Github repository](https://github.com/CHTiansweet/Topography-aware-Gas-Source-Localization)

---

* ### [Towards Efficient Gas Leak Detection in Built Environments: Data-Driven Plume Modeling for Gas Sensing Robots](https://ieeexplore.ieee.org/document/10160816/)

They used modified WeBots as a simulator that they provide a github link. However it is private 😢.

[Github repository](https://github.com/WantingJIN/DDPM_STE_GSL)




