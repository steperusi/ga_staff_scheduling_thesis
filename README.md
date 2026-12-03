# Seeding a Genetic Algorithm with Previous Schedules for Weekly Staff Scheduling

**Bachelor's thesis in Computer Science (Informatica)**, University of Verona
**Author:** Stefano Perusi · **Advisor:** Prof. Roberto Segala · **Academic year:** 2025/2026 (defense: March 2027)

📄 **[Read the thesis (PDF)](Perusi_Bachelor_Thesis.pdf)**

---

## In short

Shops, hospitals and warehouses build a staff schedule every week, and most weeks look a lot like the previous one. Genetic algorithms (GAs) are a common way to build these schedules, but they usually start from scratch. This thesis asks whether a GA does better if it starts from last week's schedule.

> **Research question:** *Does seeding the initial population of a GA with the schedules of previous weeks improve the weekly schedule it produces, compared with an initial population built by greedy heuristics alone?*

| | Question | Answer |
|---|---|---|
| **RQ1 – Quality** | Within the same number of iterations, do seeded runs reach better fitness and coverage? | **No.** Seeding neither improved nor worsened the final fitness and coverage in a significant way. |
| **RQ2 – Convergence** | Do they reach a given fitness in fewer iterations? | **Not in general.** When weeks change little, seeded runs are 4–14% ahead after 25–100 iterations, but unseeded runs catch up before the end. |
| **RQ3 – Stability** | Are their schedules closer to the previous week's? | **Yes.** When weeks change little, the share of employee-days identical to the previous week rises from **35% to 53–61%**. |

**Conclusion:** for this algorithm, how the initial population is built affects how *stable* the schedule is from week to week, not its *quality*. For the people being scheduled, stability still matters, because a schedule that changes less is easier to plan a life around. A start built with linear programming made no difference either.

---

## What I did

**1. Modeled the problem**
- Weekly staff scheduling with multiple departments, staff certifications (e.g. first aid or fire safety, where one holder must be on duty at all times), split shifts, fixed schedules, absences and locked shifts.
- Sixteen penalized rules (coverage, contract hours, rest times, minimum breaks, etc.).

**2. Designed and implemented the genetic algorithm (from scratch, in Python)**
- A representation and set of operators that keep every schedule structurally valid.
- Six greedy construction heuristics for the initial population.
- Seeding from previous weeks' schedules, plus an alternative start built from a linear-programming shift plan.
- Problem-specific mutation operators, crossover on days, and an exploration phase followed by a refinement phase.
- A fitness function with weighted penalties, tournament selection and elitism.
- The GA uses only the Python standard library. The optional linear-programming start uses NumPy and SciPy (HiGHS).
- Every run is fully reproducible from its random seed.

**3. Ran a controlled experiment**
- A generator of **100 synthetic scenarios**, each one an organization observed over four weeks. Scenarios have 4–40 employees, 1–5 departments, 15/30/60-minute time slots and three levels of week-to-week change.
- Five configurations on the test week: no seeding (`cold`); seeded with 1, 2 or 3 previous weeks (`p1`–`p3`); and a linear-programming start (`lp`).
- **2,800 runs** in total, with 5 seeds per configuration and a fixed budget of 500 iterations.
- Results compared with statistical tests on fitness, coverage, convergence speed and two stability measures: identical days, and hour overlap (Jaccard index).

---

## Thesis outline

1. **Introduction:** staff scheduling and the research question
2. **Background:** personnel scheduling, genetic algorithms, case injection
3. **Problem model:** input data, solution representation, constraints, NP-hardness proof
4. **Genetic algorithm:** initial population (greedy, seeding, linear programming), operators, fitness, selection
5. **Experimental setup:** synthetic instances, configurations, metrics, statistical protocol
6. **Results and discussion:** quality, convergence, stability, effect of how much the weeks change, limitations
7. **Conclusions and future work**

---

## Where this comes from: ScheduleFast

The thesis grew out of **ScheduleFast**, a desktop app I am building for weekly shift scheduling in retail. I started it after watching store managers build staff schedules by hand in Excel, which took them 1–2 hours per store every week.

- **Backend:** Python + FastAPI. It runs the same GA studied in the thesis.
- **Frontend:** an Electron desktop app where a manager enters staff, demand and absences and gets back a schedule with its gaps and violations.

The thesis focuses on the algorithm and the experiments, which are entirely my own work.

---

## Future work

- Treat stability as an objective rather than only measuring it, so managers can choose how much quality to trade for a more stable schedule.
- Test other seed mixes, longer runs and population-diversity measures.
- Extend the model with consecutive-day limits, employee preferences and fairness.
- **Validate on real schedules from real organizations.** All results so far are on synthetic data.

---

## Repository contents

```
Perusi_Bachelor_Thesis.pdf   the full thesis
README.md                    this page
```
