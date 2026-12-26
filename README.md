# Instances_Robotic_ALB2

## 1. Robotic assembly line balancing problem to minimize the cycle time

This project contains the RALBP-II instances utilized in [1], stored in the `Instances` folder. Each file specifies the number of tasks and stations, available robot types, robot processing times, task precedence relations, and related instance data. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to paper [1].

## 2. U-shaped robotic assembly line balancing problem to minimize the cycle time

The U-shaped robotic assembly line balancing instances studied in [2] use the same base task and robot data from the `Instances` folder. The U-shaped layout changes the line configuration and assignment model, while the number of workstations remains fixed and the cycle time is minimized. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to paper [2].

## 3. Robotic assembly line balancing problem with sequence-dependent setup times

The low-setup and high-setup instances utilized in [3] are stored in the `Instances_with_Low_Setup` and `Instances_with_High_Setup` folders, respectively. The base `Instances` folder corresponds to the no-setup scenario. In these instances, the cycle-time calculation includes sequence-dependent robot setup times. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to paper [3].

## 4. Cost-oriented robotic assembly line balancing problem with setup times

The cost-oriented instances utilized in [4] are stored in the `Instances_Cost_RALBP_With_Setup` folder. These files include robot purchase-cost data and sequence-dependent setup-time matrices. The problem simultaneously minimizes the cycle time and the total robot purchasing cost. To gain a more in-depth and thorough understanding of this problem, interested authors are encouraged to refer to paper [4].

## References

[1] Zixiang Li, Mukund Nilakantan Janardhanan, Peter Nielsen, Qiuhua Tang. Mathematical models and simulated annealing algorithms for the robotic assembly line balancing problem. *Assembly Automation*, 2018, 38(4): 420–436.

[2] Zixiang Li, Mukund Nilakantan Janardhanan, Amira S. Ashour, Nilanjan Dey. Mathematical models and migrating birds optimization for robotic U-shaped assembly line balancing problem. *Neural Computing and Applications*, 2019, 31: 9095–9111.

[3] Mukund Nilakantan Janardhanan, Zixiang Li, Grzegorz Bocewicz, Zbigniew Banaszak, Peter Nielsen. Metaheuristic algorithms for balancing robotic assembly lines with sequence-dependent robot setup times. *Applied Mathematical Modelling*, 2019, 65: 256–270.

[4] Zixiang Li, Mukund Nilakantan Janardhanan, S. G. Ponnambalam. Cost-oriented robotic assembly line balancing problem with setup times: multi-objective algorithms. *Journal of Intelligent Manufacturing*, 2021, 32: 989–1007.

The other instances for the assembly/disassembly line balancing problem in papers by our team are now accessible on GitHub. Interested researchers can retrieve them from [https://github.com/zixiangliwust?tab=repositories](https://github.com/zixiangliwust?tab=repositories).

---

## Document Index

- [Descriptions of instance set (DOCX)](Descriptions%20of%20instance%20set.docx) — original instance-set description
- [CHANGELOG.md](CHANGELOG.md) — version history and changelog
- [VERSION](VERSION) — current version
- [LICENSE](LICENSE) — license

**Maintainer:** IISO Team ｜ **Version:** 1.2.1 ｜ **Last Updated:** 2026-12-26
