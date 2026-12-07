# menstrual_cycle_data_analysis
analysis of public menstrual cycle data 

**Data:** [Dataset for menstrual cycle phase prediction and hygiene guidance](https://ieee-dataport.org/documents/dataset-menstrual-cycle-phase-prediction-and-hygiene-guidance) (IEEE DataPort).

**Questions:**
1. How does BBT change across the menstrual cycle and between phases?
2. How do LH and estrogen line up with those temperature changes?
3. How long are cycles and phases, and how consistent are they?

**Pipeline:** load → filter participants → split each participant's record into cycles
(a cycle starts on the first day of a *Menstrual* run) → keep only complete cycles → summarise and plot.
