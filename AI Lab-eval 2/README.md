# Wumpus World Agent using Propositional Logic

**Artificial Intelligence – Batch 2**
**Notebook:** `Wumpus_World_Agent.ipynb`

---

## 1. Team and responsibilities

| Roll number | Part of the code | What they did |
|---|---|---|
| **BT24CSA006** | Part 1 – Environment<br>Part 2 – Propositional logic | Built the 4 × 4 cave, the layout check and the percepts (Stench, Breeze, Glitter). Wrote the propositional symbols, the operators NOT, AND, OR, IMPLIES, and the function that evaluates a sentence in a model. |
| **BT24CSA017** | Part 3 – Knowledge base<br>Part 6 – Simulation and results | Turned percepts into logical rules (TELL), plus the cave rules (only one Wumpus, and a pit and the Wumpus never share a cell). Wrote the main agent loop, the knowledge grid, the path plot and the tests with different positions. |
| **BT24CSA021** | Part 4 – Inference | Implemented model checking: finding all models consistent with the KB, entailment (ASK), labelling cells as safe / pit / Wumpus / unknown, and estimating danger. |
| **BT24CSA039** | Part 5 – Agent decision making | Wrote how the agent picks its next action: nearest safe cell, using the arrow, the least-risky fallback, and BFS route planning through safe cells. |

---

## 2. Problem statement

> Write a Python program to simulate an intelligent agent operating in a simplified Wumpus World environment using propositional logic.
> The agent must explore a grid-based cave containing a Wumpus, pits, and gold. It should use percepts such as Stench, Breeze, and Glitter to identify safe cells, avoid dangerous locations, and locate the gold.
>
> The program should:
> 1. Represent the environment using a grid and propositional symbols.
> 2. Implement logical rules using AND, OR, NOT, and implication.
> 3. Use the agent's percepts to infer the presence or absence of hazards in adjacent cells.
> 4. Decide the next safe action based on the available knowledge.
> 5. Collect the gold and display the agent's exploration path and final result.

### Our understanding of the problem

The agent is dropped into a dark cave at cell (1, 1). It doesn't know where the Wumpus, the pits or the gold are. Walking into a pit, or into the live Wumpus, kills it.

The only information it gets is **percepts**, sensed in the cell it is standing on:

| Percept | Meaning |
|---|---|
| **Stench** | The Wumpus is in a neighbouring cell (up, down, left or right) |
| **Breeze** | A pit is in a neighbouring cell |
| **Glitter** | The gold is in this cell |
| **Scream** | Heard when the arrow kills the Wumpus |

The agent has to **reason** with these clues to decide which cells are safe, find the gold and get back out alive.

---

## 3. How each requirement is met

| Requirement | Where it's done | How |
|---|---|---|
| 1. Grid and propositional symbols | Parts 1 and 2 | A 4 × 4 grid in `WORLD`. The symbols `Pxy`, `Wxy`, `Bxy`, `Sxy` mean "pit / Wumpus / breeze / stench at (x, y)". |
| 2. Rules with AND, OR, NOT, implication | Parts 2 and 3 | The operators build sentences such as `B21 ⇒ (P22 ∨ P11 ∨ P31)`, and `is_true()` evaluates them. |
| 3. Infer hazards from percepts | Parts 3 and 4 | Percepts are TELLed to the knowledge base. Model checking then proves whether each neighbouring cell is safe, a pit or the Wumpus. |
| 4. Decide the next safe action | Part 5 | The agent moves to the nearest **proved-safe** cell, and uses its arrow or a least-risk choice only when nothing can be proved safe. |
| 5. Collect gold, show path and result | Part 6 | The agent grabs the gold on Glitter, walks home and climbs out. The program prints every step, the knowledge grid, the path, the actions and the final result, and draws the path. |

---

## 4. The environment (Part 1)

The default cave is the classic textbook layout:

```
4 |  .   .   .   P
3 |  W   G   P   .
2 |  .   .   .   .
1 |  A   .   P   .
     1   2   3   4
```

`A` = agent start (1, 1), `W` = Wumpus (1, 3), `P` = pits (3, 1), (3, 3), (4, 4), `G` = gold (2, 3).

- Cells are written as `(x, y)`: x = column, y = row.
- The positions live in one dictionary, `WORLD`, so a different cave can be tried by editing just that.
- `check_world()` rejects invalid layouts: an object outside the grid, anything on the start cell, or two objects in the same cell.

---

## 5. Propositional logic (Part 2)

**Symbols:**

| Symbol | Meaning |
|---|---|
| `P12` | there is a pit in (1, 2) |
| `W12` | the Wumpus is in (1, 2) |
| `B12` | a breeze is felt in (1, 2) |
| `S12` | a stench is felt in (1, 2) |

**Operators:** `NOT(a)`, `AND(a, b, …)`, `OR(a, b, …)`, `IMPLIES(a, b)`.

- They build sentences stored as tuples, for example `("implies", "B21", ("or", "P22", "P31"))`.
- `is_true(sentence, model)` works out the truth value recursively.
- **Implication** follows the usual truth table: `A ⇒ B` is false only when A is true and B is false.

---

## 6. Knowledge base (Part 3)

When the agent reaches a **new** cell, it TELLs the knowledge base:

1. `¬P` for the cell: it is standing there alive, so there is no pit.
2. `¬W` for the cell, unless the dead Wumpus is known to lie there.
3. The percept facts: `B` or `¬B`, and `S` or `¬S`.
4. The **rules of the cave**, written as implications in both directions:
   - `Bxy ⇒ (pit in some neighbour)` and `(pit in some neighbour) ⇒ Bxy`
   - `Sxy ⇒ (Wumpus in some neighbour)` and `(Wumpus in some neighbour) ⇒ Sxy`

Both directions together give "if and only if". The second direction is what lets the agent conclude "no breeze ⇒ no pits around", which is how cells are proved safe.

**Cave rules:** `cave_rules()` adds two general facts about the cave:
- **Only one Wumpus:** `¬(Wa ∧ Wb)` for every pair of candidate cells. This lets the agent pinpoint the Wumpus when two different cells smell a stench.
- **A pit and the Wumpus never share a cell:** `¬(P ∧ W)` for each cell. So once the Wumpus is located, its cell is known to be pit-free.

---

## 7. Inference by model checking (Part 4)

To **ASK** the knowledge base a question, we use **model checking**, also called truth-table entailment:

1. Every symbol already fixed by a simple fact (such as `¬P11` or `B21`) keeps that value.
2. Every remaining unknown symbol is tried as both True and False (`itertools.product`).
3. A combination is kept only if **every** sentence in the KB is true in it. The kept combinations are the possible **models**.
4. The KB **entails** a query if the query is true in **all** the models.

Each frontier cell is then labelled:

| Label | Condition |
|---|---|
| safe | KB entails `¬P ∧ ¬W` (or `¬P` once the Wumpus is dead) |
| pit | KB entails `P` |
| wumpus | KB entails `W` |
| unknown | none of the above |

**Example from the main run:**
- At (1, 2) the agent smells a Stench but feels no Breeze. At (2, 1) it feels a Breeze but smells no Stench.
- In every model that fits these facts, `P22` and `W22` are false. So `P31` must be true (pit at (3, 1)), `W13` must be true (Wumpus at (1, 3)), and (2, 2) is safe.
- These are exactly the conclusions the program prints.

`danger_chance()` gives the share of models in which a cell would be deadly. It is only used when nothing can be proved safe.

---

## 8. Decision making (Part 5)

At each step the agent chooses its action in this order:

1. **Move to the nearest proved-safe cell.** This is the normal case. The agent never walks into an unproved cell while a proved-safe one is available.
2. **If no cell is proved safe, use the arrow.**
   - The agent has one arrow and shoots at the cell most likely to hold the Wumpus. Shooting never puts the agent in danger.
   - A **Scream** means the Wumpus is dead and its cell is now safe. No scream means that cell has no Wumpus.
   - Either way the agent learns something new and continues.
3. **If there is still nothing safe, take the least risky cell.** The agent picks the cell with the lowest chance of danger among the possible models. This is needed only in genuinely ambiguous caves.

**Route planning:** `find_route()` uses **Breadth-First Search**.
- Every move costs the same, so BFS gives the **shortest** route to the **nearest** goal.
- It is only allowed to pass through visited or proved-safe cells.
- The same function plans the walk back to (1, 1) after the gold is found.

---

## 9. Main run (Part 6)

| Step | Agent at | Percepts | What it proves | Action |
|---|---|---|---|---|
| 1 | (1, 1) | none | (1, 2) and (2, 1) safe | Move to (1, 2) |
| 2 | (1, 2) | Stench | (2, 1) safe; (1, 3) and (2, 2) uncertain | Move to (2, 1) via (1, 1) |
| 3 | (2, 1) | Breeze | Wumpus at (1, 3), pit at (3, 1), (2, 2) safe | Move to (2, 2) |
| 4 | (2, 2) | none | (2, 3) and (3, 2) safe | Move to (2, 3) |
| 5 | (2, 3) | Stench, Breeze, Glitter | – | Grab the gold |

The agent then walks home (2, 3) → (2, 2) → (2, 1) → (1, 1) and climbs out.

**Path:** (1,1) → (1,2) → (1,1) → (2,1) → (2,2) → (2,3) → (2,2) → (2,1) → (1,1)

**Final result:** gold collected **Yes**, agent alive **Yes**, total moves **8**.

---

## 10. Testing with different positions

The notebook also runs the agent on other layouts.

| Test | Result |
|---|---|
| **Arrow cave:** Wumpus moved to (1, 2), right next to the start | The agent smells it at once and nothing can be proved safe. It shoots, hears the Scream, then finds the gold and climbs out. |
| **Gold** moved to each of the 11 possible cells | Gold found **11 / 11** times |
| **Wumpus** moved to each of the 11 possible cells | Gold found **11 / 11** times |

We also tested 2,000 randomly generated caves (3 pits each):
- Every conclusion of the form "this cell is safe / a pit / the Wumpus" was **correct** for the real cave.
- Whenever the agent ended without the gold, it was for one of two reasons: the gold was completely walled off by pits, or it was behind the Wumpus and the single arrow had missed on a 50/50 shot.
- Every death happened on a forced guess, never on a cell the logic had called safe.
- We separately checked that our model-checking shortcut gives exactly the same answers as plain truth-table enumeration.

---

## 11. Limitation

Some caves give the agent **no way to know** which cell is safe.

**Example:** a pit right next to the start gives a Breeze at (1, 1). Cells (1, 2) and (2, 1) then look exactly the same, so no logic can tell which one holds the pit.

In such cases our agent uses its arrow if that helps. Otherwise it picks the cell with the lowest chance of danger, but that guess can still be unlucky. For example, if a pit is moved to (1, 2), the agent has to guess between (1, 2) and (2, 1), and may guess wrong. This is a known property of the Wumpus World, not an error in the reasoning. In our tests, every death happened on one of these forced guesses, never on a cell the logic had called safe.

---

## 12. How to run

1. Open `Wumpus_World_Agent.ipynb` in Jupyter Notebook, JupyterLab, VS Code or Google Colab.
2. Run all cells from top to bottom (**Kernel → Restart & Run All**).
3. To try another cave, edit `WORLD` in Part 1, for example:
   ```python
   WORLD = {"wumpus": (3, 2), "pits": [(1, 3), (4, 4)], "gold": (4, 3)}
   ```
   then run all cells again.

**Requirements:** Python 3 and Matplotlib (`pip install matplotlib`). Everything else (`itertools`, `collections`) comes with Python.

---

## 13. References

- S. Russell and P. Norvig, *Artificial Intelligence: A Modern Approach*: the Wumpus World, propositional logic and model checking (TT-Entails).
- Python documentation for `itertools` and `collections.deque`, and the Matplotlib documentation.
