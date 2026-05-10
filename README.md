# 🚑 AIDRA — Adaptive Intelligent Disaster Response Agent

## 🧠 A Hybrid AI System for Smart Disaster Rescue Operations

### Artificial Intelligence Complex Computing Problem (CCP)

---

# 🌍 Overview

**AIDRA (Adaptive Intelligent Disaster Response Agent)** is a Hybrid Artificial Intelligence system designed to simulate intelligent disaster rescue operations in dynamic and uncertain environments.

The system combines multiple AI techniques to perform:

✅ Victim Prioritization  
✅ Intelligent Route Planning  
✅ Resource Allocation  
✅ Risk Analysis  
✅ Dynamic Replanning  
✅ Survival Prediction  

AIDRA operates in a changing disaster environment where roads may become blocked, hazards may spread, and rescue resources are limited.

**📁 Data Source:** The system loads real medical triage data from `triage_data.csv` (600+ patient records) to train Machine Learning models for survival prediction.

---

# 🎯 Project Objectives

The system solves two major conflicting objectives.

---

## ⚡ Objective 1 — Rescue Time vs Risk Exposure

- Fast routes are dangerous
- Safe routes are longer
- The agent must decide between:
  - Faster rescue
  - Safer rescue

### 📌 Decision Strategy

| Victim Severity | Decision Priority |
|-----------------|------------------|
| 🔴 Critical | Prioritize Speed |
| 🟠 Moderate | Balanced Decision |
| 🟢 Minor | Prioritize Safety |

---

## 👥 Objective 2 — Victim Priority vs Throughput

- Critical victims require immediate rescue
- Saving critical victims may delay others

The system balances:

✅ Saving maximum victims  
✅ Prioritizing severe injuries  
✅ Efficient resource usage  

---

# 🧩 AI Components Integrated

AIDRA integrates multiple AI modules into one intelligent system.

| AI Component | Purpose |
|-------------|---------|
| 🔍 Search Algorithms | Route Planning |
| 📦 CSP Solver | Resource Allocation |
| 🤖 Machine Learning | Survival Prediction |
| 🌫 Fuzzy Logic | Uncertainty Handling |
| 🔄 Dynamic Replanning | Real-Time Adaptation |
| 📁 CSV Data Loading | Training Data Source |

---

# 🔍 Search Algorithms Implemented

The system compares multiple search algorithms.

## ✅ Algorithms Included

- BFS (Breadth First Search)
- DFS (Depth First Search)
- Greedy Best First Search
- A* Search
- A*_Fast
- A*_Balanced
- A*_Safe
- Hill Climbing

---

## 🏆 Best Performing Algorithm

### ⭐ A* Search

A* performed best because it:

✅ Finds optimal paths  
✅ Balances speed and safety  
✅ Uses heuristic intelligence  
✅ Handles risk-aware planning  

### 📌 Formula Used

:contentReference[oaicite:0]{index=0}

Where:

- **g(n)** = actual path cost
- **h(n)** = estimated distance to goal

---

# 📦 Constraint Satisfaction Problem (CSP)

The CSP module allocates victims to rescue resources while satisfying hard constraints.

## 🚑 Available Resources

- 2 Ambulances
- 1 Rescue Team
- 10 Medical Kits

---

## ⚠ Constraints

- Maximum 2 victims per ambulance
- Rescue team handles only 1 victim
- Critical victims preferred for ambulances

---

## 🧠 CSP Heuristics Used

✅ MRV (Minimum Remaining Values)  
✅ Degree Heuristic  
✅ Forward Checking  
✅ Backtracking  

---

# 🤖 Machine Learning Module

Machine Learning predicts victim survival probability using data loaded from CSV file.

## 📁 Data Source

The system reads **`triage_data.csv`** containing 600+ real medical triage records with features:

- Age
- Heart Rate
- Breathing Rate
- Consciousness Level
- Injury Severity
- Arrival Mode (walk/ambulance/helicopter)
- Triage Label (Critical/Moderate/Minor)

---

## 📚 Models Used

| Model | Purpose | Accuracy (600 samples) |
|------|----------|------------------------|
| 🧮 Naive Bayes | Probability-based prediction | 70.0% |
| 👥 KNN | Similar victim analysis | 65.8% |

---

## 📊 ML Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

# 🌫 Fuzzy Logic & Uncertainty Handling

Disaster environments are uncertain.

Fuzzy logic helps evaluate:

🔥 Fire hazards  
🌍 Aftershock probability  
🚧 Blocked roads  
⚠ Risk exposure  

---

## 🚨 Risk Categories

| Score | Risk Level |
|------|-------------|
| 0–24 | 🟢 Low |
| 25–49 | 🟡 Medium |
| 50–74 | 🟠 High |
| 75+ | 🔴 Very High |

---

# 🔄 Dynamic Environment & Replanning

AIDRA supports real-time environmental changes.

## 🌍 Dynamic Events

✅ Roads become blocked  
✅ Hazards spread  
✅ Risk zones change  

When a blockage appears:

1. Agent detects obstacle
2. Route becomes invalid
3. A* replans automatically
4. Rescue continues safely

---

# 🗺 Environment Setup

## 📍 Grid Configuration

| Item | Position |
|------|----------|
| 🏥 Base | (0,0) |
| 🏨 Hospital 1 | (0,5) |
| 🏨 Hospital 2 | (4,0) |
| 🔥 Risk Zone | (2,2) |
| 🚧 Blocked Road | (1,1) |

---

# 👥 Victim Information

| Victim | Severity | Position |
|--------|-----------|----------|
| V1 | 🔴 Critical | (0,3) |
| V2 | 🟠 Moderate | (3,4) |
| V3 | 🟢 Minor | (5,5) |
| V4 | 🔴 Critical | (2,0) |
| V5 | 🟠 Moderate | (4,2) |

---

# 📊 Performance Metrics (KPIs)

The system evaluates performance using:

✅ Victims Saved  
✅ Average Rescue Time  
✅ Resource Utilization  
✅ Risk Exposure Score  
✅ Path Optimality Ratio  
✅ ML Accuracy (from CSV data)  
✅ CSP Backtracks  

---

# 🖥 GUI Features

The GUI provides a visual rescue simulation.

## ✨ GUI Includes

✅ Animated Ambulance Movement  
✅ Real-Time Route Display  
✅ Victim Visualization  
✅ Dynamic Blockage Updates  
✅ Rescue Path Animation  
✅ KPI Dashboard Graphs  

---

# 📈 Sample Console Output

```text
======================================================================
🎯 AIDRA - ARTIFICIAL INTELLIGENCE DISASTER RESPONSE AGENT
   Complex Computing Problem (CCP) - Semester Project
======================================================================

🔍 SEARCH ALGORITHM COMPARISON (Base to Hospital)
----------------------------------------------------------------------
BFS       Path Length: 5     Nodes: 10    Cost: 5
DFS       Path Length: 15    Nodes: 15    Cost: 15
Greedy    Path Length: 5     Nodes: 5     Cost: 5
A*_Fast   Path Length: 5     Nodes: 5     Cost: 4
A*_Safe   Path Length: 5     Nodes: 5     Cost: 4
HillClimb Path Length: 5     Nodes: 4     Cost: 5

✅ Best algorithm: A* (Cost: 4)

🤖 TRAINING ML MODELS...
   Loaded 600 samples from triage_data.csv
   Dataset: 600 samples (from CSV file)

📊 Naive Bayes Model: Accuracy 70.0% | F1 Score 75.3%
📊 KNN Model:         Accuracy 65.8% | F1 Score 71.3%

📊 CONFUSION MATRIX:

Naive Bayes Confusion Matrix:
--------------------------------------
Actual Survive    281         77
Actual Die         76        166
--------------------------------------

KNN Confusion Matrix:
--------------------------------------
Actual Survive    315         43
Actual Die         45        197
--------------------------------------

✓ Best Model Selected: Naive Bayes (Accuracy: 70.0%)

============================================================
🚑 RESCUE MISSION COMPLETE
============================================================

📊 PERFORMANCE METRICS (KPIs)

✅ Victims Saved: 5/5 (100%)
⏱️ Average Rescue Time: 13.6 steps
⚠️ Average Risk Exposure: 2.0 points
📊 Resource Utilization: 100%
📊 Path Optimality Ratio: 60.4%
📊 ML Model Used: Naive Bayes (70.0% accuracy)
============================================================
```

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Core Development |
| 🖼 Tkinter | GUI Interface |
| 📊 Matplotlib | KPI Graphs |
| 🤖 Scikit-Learn | Machine Learning |
| 🔢 NumPy | Numerical Processing |
| 📁 CSV | Data Loading |

---

# 📂 Project Structure

```text
AIDRA/
│
├── main.py              # Main entry point
├── environment.py       # Grid and disaster environment
├── search.py            # BFS, DFS, Greedy, A*, Hill Climbing
├── agent.py             # Main agent logic and decision making
├── csp.py               # CSP solver with MRV + Degree heuristics
├── ml_model.py          # Naive Bayes, KNN with CSV data loading
├── fuzzy.py             # Fuzzy logic risk evaluation
├── gui.py               # Tkinter GUI visualization
├── triage_data.csv      # Medical triage data (600+ records)
└── README.md            # Project documentation
```

---

# 🚀 How to Run

## 1️⃣ Install Dependencies

```bash
pip install matplotlib scikit-learn numpy
```

---

## 2️⃣ Ensure Data File Exists

Place `triage_data.csv` in the same directory as the Python files.

---

## 3️⃣ Run the Project

```bash
python main.py
```

---

# 📁 CSV Data Format

The system expects `triage_data.csv` with the following columns:

```csv
age,heart_rate,breathing_rate,consciousness,injury_severity,arrival_mode,triage
74,121,36,2,2,walk,Critical
19,68,12,0,4,ambulance,Minor
48,79,23,1,3,ambulance,Minor
```

Features are automatically extracted and used for ML training.

---

# 🎓 Academic Information

| Field | Details |
|------|----------|
| 📘 Course | Artificial Intelligence (AIC-201) |
| 👨‍🏫 Instructor | Dr. Arshad Farhad |
| 🎯 Project Type | Complex Computing Problem (CCP) |
| 🏫 Semester | 5th Semester |

---

# 👩‍💻 Authors

## ✨ Developed By

- Maryam Khan
- Khadeeja Hafeez

---

# 🏁 Conclusion

AIDRA successfully demonstrates how Hybrid Artificial Intelligence techniques can work together to solve complex disaster management problems.

The system intelligently handles:

✅ Route Planning (A* optimal paths)  
✅ Resource Allocation (CSP with heuristics)  
✅ Risk Analysis (Fuzzy logic)  
✅ Survival Prediction (ML from CSV data)  
✅ Dynamic Replanning (Real-time adaptation)  

By combining Search Algorithms, CSP, Machine Learning, Fuzzy Logic, Real-Time Adaptation, and CSV Data Loading, AIDRA provides a strong foundation for future intelligent emergency response systems.

---

# ⭐ Thank You

LinkedIn Post: https://www.linkedin.com/posts/khadija-hafeez-a09300310_buid-a-aidra-projectaidra-is-a-hybrid-ai-based-activity-7459101684078694400-cIHJ?utm_source=share&utm_medium=member_desktop&rcm=ACoAAE8RKakBrsLdFwuK0M93XY-w9lA__XTdNOA

Intelligent Systems for Smarter Rescue Operations 🚑