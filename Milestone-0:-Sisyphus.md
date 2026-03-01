# Milestone 0: Extensive Literature Search

**Deadline:** March 3, 2026

## 🎯 Executive Summary
The primary objective of this milestone is to establish a comprehensive foundational understanding of current state-of-the-art Gas Source Localization (GSL) methodologies. This phase will focus on identifying and documenting existing simulators, benchmark environments, and open-source codebases. Special emphasis will be placed on algorithms that utilize wind data and implementations designed to locate **multiple gas sources** using a **single robot**. The insights and repositories gathered here will directly inform our testing environments and baseline models for the subsequent phases of the project.

---

## ✅ Deliverables & Acceptance Criteria

* [ ] **Deliverable 1: Standardized Map & Scenario Suite**
    * *Description:* A curated collection of existing GSL simulators, benchmark datasets, and environmental scenarios. This research must prioritize environments that accurately model fluid dynamics and wind variability (e.g., GADEN or similar ROS-based simulators).
    * *Acceptance Criteria:* * A documented comparison of GSL simulators.
        * A compiled list of standard test scenarios, specifically noting which ones include dynamic wind conditions and multiple source plumes.
        * Links to the respective documentation and repositories for these environments.

* [ ] **Deliverable 2: Baseline Algorithm Integration**
    * *Description:* A comprehensive review of existing algorithms and their corresponding open-source implementations (codebases). The search will aggressively target single-robot systems capable of multi-source localization (e.g., surge-cast, infotaxis, or RL-based approaches) that actively utilize anemometer/wind data.
    * *Acceptance Criteria:* * A document for implementations that meet the single-robot/multi-source criteria.
        * A repository database containing links to existing, functional codebases (GitHub, GitLab, etc.) for these algorithms.
        * A brief feasibility assessment on how easily these existing codes can be integrated into our chosen simulator from Deliverable 1.

---

## 🚀 Next Steps

* [ ] ** Sceario genereation** * *Criteria:* Generating scenarios that fool the existing state-of-the-art