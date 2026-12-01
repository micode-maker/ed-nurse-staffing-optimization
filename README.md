# ED Nurse Staffing Optimization Engine

## Overview
The goal of this project is to develop an optimization engine that can evaluate the 120 possible roster variations for nurses working in a large emergency department in Auckland. By identifying the Pareto frontier of efficient solutions, it lays the foundations for a decision agent to be developed to recommend the most optimal staffing levels.

## Business Problem
Health New Zealand | Te Whatu Ora have a target of 95% of ED patients to leave the ED within 6 hours. In the March 2026 quarter, only 74.4% did, while hospitals face a shortage of around 2,000 registered nurses. As adding more nurses to the team will increase patient flow but also cost more money, ED managers have to make a decision on how many core and floating nurses they want to roster per shift.

## Status
✅ Complete - Part 1: Optimization Engine (Unit 11)
✅ Complete - Part 2: Constraint-Aware Decision Agent (Unit 13)

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Part 1: Optimization Engine (Complete ✓)

### What It Does
This optimization engine takes 120 different scenarios of core (18-29) and float nurses (0-9) per shift, to find the Pareto frontier (efficient solutions) of weekly nurse budget remaining (NZD) vs % of patients leaving ED in 6 hours.

### Key Findings
- 33.3% of solutions are Pareto optimal (40 Pareto optimal scenarios out of 120)

- 80 dominated solutions were found which we should avoid (e.g. 20 core: 0 float is dominated by 18 core: 1 float on both objectives)

- Key strategic points were identified including: Budget Priority (18 core: 0 float, 55.1%), Weighted 60/40 (19 core: 3 float, 72.7%), Equity (20 core: 4 float, 78.7%), Balanced (26 core: 1 float, 81.3%) and 6-Hour Target Priority (29 core: 9 float, 91.9%, but $52,638 over budget)

- No scenarios were identified within the $380,000 weekly nurse budget limit to hit Health NZ’s 95% target. The best result was 88.9%.

### Setup
1. Clone the repository:
   `git clone https://github.com/micode-maker/ed-nurse-staffing-optimization.git`
2. Install dependencies:
   `pip install -r requirements.txt`
3. Launch Jupyter and open `optimization_engine.ipynb`:
   `jupyter notebook`
4. Run all cells in order (Kernel → Restart & Run All). Charts are saved to the `images/` folder.

### Data
- [`data/ed_staffing_data.csv`](data/ed_staffing_data.csv): 120 synthetic weekly rosters (core nurses, float nurses, budget remaining, 6-hour rate)
- [`data/data_generation_prompt.txt`](data/data_generation_prompt.txt): the exact LLM prompt used to generate the data

## Part 2: Constraint-Aware Decision Agent (Complete ✓)

### What It Does
The decision agent takes the Pareto frontier from Phase 1 and applies:
1. Business constraints to filter for feasible solutions
2. Heuristic decision logic based on current business context
3. Transparent explanations of recommendations

### Key Findings
- Applied 4 business constraints (budget, safe staffing, float availability, MECA hours)
- 21 of 40 Pareto optimal rosters were feasible
- Agent recommended a different roster in each of 4 scenarios (Winter Surge, Agency Overspend, Normal Operations, Deficit Recovery Hold)
- Final recommendation: roster 26 core and 1 float nurse per shift, this lifts the 6-hour rate to 81.3% (vs 74.4% nationally) while spending $277,369 of the $380,000 weekly budget. See [FINAL_RECOMMENDATION.txt](FINAL_RECOMMENDATION.txt)

### Agent Features
- **Input**: Business scenario (priority, urgency, budget pressure)
- **Output**: Specific roster recommendation with rationale
- **Explainability**: Plain-language executive brief and what-if analysis
- **Testability**: Demonstrated across multiple realistic scenarios

### Running the Agent
1. Complete Phase 1 first (optimization engine)
2. Run all Phase 2 cells in `optimization_engine.ipynb`
3. Customize scenarios in Part 2.4 to test different business conditions
4. Review final recommendation in Part 2.6

### Technologies Used
- Python (pandas, numpy, matplotlib)
- Jupyter Notebook
- Heuristic/rule-based AI
- Multi-objective optimization

### Project Structure
```
ed-nurse-staffing-optimization/
├── optimization_engine.ipynb
├── FINAL_RECOMMENDATION.txt
├── README.md
├── requirements.txt
├── data/
│   ├── ed_staffing_data.csv
│   └── data_generation_prompt.txt
└── images/
    ├── data_exploration.png
    ├── pareto_frontier_analysis.png
    ├── feasible_region.png
    ├── scenario_recommendations.png
    ├── agent_decision_process.png
    └── final_recommendation_summary.png
```

### Next Steps
- Record executive presentation video (Unit 14)
- Discuss limitations and improvements
- Present complete system as portfolio piece