# Milestone 1: Standardized Benchmarking Framework

**Deadline:** March 20, 2026


## 🎯 Executive Summary

The primary objective of this milestone is to establish a standardized benchmarking framework. By formalizing the GADEN simulation environments and baseline algorithms (Classical Infotaxis & RRT-Infotaxis), we provide researchers with a consistent "ground truth" to compare autonomous gas source localization (GSL) performance across different indoor topologies.

We are also going to search for scenarios where current methods fail and try to improve them or build new methods to tackle the scenarios.


## ✅ Deliverables & Acceptance Criteria

* [ ] **Deliverable 1: Standardized Map & Scenario Suite**
    * *Description:* Configuration of new environments within the GADEN simulator.
    * *Acceptance Criteria:* Successful generation of wind fields and gas filaments for all environments.
* [ ] **Deliverable 2: Baseline Algorithm Integration**
    * *Description:* Implementation of Classical Infotaxis and RRT-Infotaxis as ROS2 nodes.
    * *Acceptance Criteria:* Algorithms must successfully subscribe to `olfaction_msgs` and publish a `probability_map` or `estimated_source` marker in RViz2.


## 🚀 Next Steps
* [ ] **Scenario Complexity Analysis:** Evaluate the trade-offs between **Multi-Source Localization** vs. **Complex Wind Dynamics**. 
    * *Goal:* Define the primary research contribution for the next phase.
* [ ] **Swarm vs. Single-Agent Trade-off:** Conduct a feasibility study on extending the information-theoretic search to a **Robot Swarm**.
    * *Criteria:* Assess communication overhead and decentralized entropy-sharing vs. single-agent battery/time constraints.