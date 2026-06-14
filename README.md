# wumpus_agent
A browser-based AI simulation of a Knowledge-Based Agent navigating the classic Wumpus World using Propositional Logic and Resolution Refutation.
# ⬡ Wumpus Logic Navigator

A premium, web-based simulator demonstrating a Knowledge-Based Agent navigating an unpredictable environment using **Propositional Logic** and **Resolution Refutation**. Built completely from scratch using standard modern web technologies.

---

## 🧠 Core AI Architecture

The application acts as a clean visualization tool for the classic AI *Wumpus World* problem, trading out typical graph searching frameworks for raw logical rule bases. The platform's cognitive runtime is divided into three distinct custom subsystems:

### 1. Propositional Knowledge Base (`PropositionalKB`)
Manages system axioms translated into **Conjunctive Normal Form (CNF)** clauses using `Sets` to keep elements completely unique.
* **Resolution Refutation Engine:** Proves if a goal literal is dynamically safe or hazardous by appending its logical negation into the working base and working systematically toward an empty set contradiction ($\bot$).
* **Resolution Rule Application:** $$\frac{\alpha \lor \beta, \quad \neg\beta \lor \gamma}{\alpha \lor \gamma}$$

### 2. Physical Chaos Mechanics (`GridWorld`)
Houses the actual "ground truth" of the simulated grid world. Pits (14% spawn probability) and Wumpuses (6% spawn probability) are randomly hidden across cells at initialization, with the starting tile $(0,0)$ guaranteed clear.
* **Percept Mapping:** Dynamically feeds localized warnings (Percepts) to the agent matching adjacent environment hazards:
  * $\text{Pit Adjacent} \implies \text{Breeze}$
  * $\text{Wumpus Adjacent} \implies \text{Stench}$

### 3. Deliberative Logic Loop (`LogicAgent`)
The agent maps environmental observations into formal logic clauses on every step:
