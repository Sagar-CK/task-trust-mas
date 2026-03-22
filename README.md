# task-trust-mas

Human–agent teamwork for search and rescue in a 2D grid using [MATRX](https://matrx-software.com/). RescueBot (artificial agent) and a human player find victims, clear obstacles, and deliver targets to a drop zone while coordinating through messages.

![task-trust-mas](images/marketing.png)

## Disclaimer

This project builds on coursework materials from **Collaborative AI at Delft University of Technology (TU Delft)**—in particular the interdependence and trust assignments—and uses the MATRX framework. The original task design, environment structure, and baseline scaffolding are attributable to that course and its maintainers. This repository reflects **our team’s implementation and extensions** (especially in `agents1/OfficialAgent.py`); it is **not** an official TU Delft publication. For the canonical assignment context and documentation, see the course resources and linked wiki below.

## Task

The goal is to locate eight target victims across areas, rescue them according to injury severity rules, and bring them to the drop zone. Mild victims add three points; critical victims add six. The run ends when all targets are rescued; logs are written under the `logs` folder. Three human **conditions** change capabilities and interdependence: **normal**, **strong**, and **weak**.

### Common capabilities (all conditions)

- Critically injured victims require **joint** carry (human + RescueBot).
- RescueBot can carry mild victims alone; joint carry is faster.
- The large grey rock requires **joint** removal.
- RescueBot can remove the small brown stone alone; joint removal is faster.
- Only RescueBot can remove the tree.
- RescueBot carries at most one victim at a time.

### Strong human

- Higher obstacle perception range (10 cells).
- Can carry all mild victims at once.
- Can remove the small stone alone (joint is still faster).

### Weak human

- Cannot remove the small stone alone (needs RescueBot).
- Normal obstacle perception (1 cell).
- Cannot carry mild victims alone (needs joint carry).
- At most one victim at a time.

### Normal human

- Normal obstacle perception (1 cell).
- Can remove the small stone alone (joint is faster).
- Can rescue mild victims alone.
- At most one victim at a time.

## Implementation: RescueBot (`OfficialAgent.py`)

The official scenario uses **`BaselineAgent`** in [`agents1/OfficialAgent.py`](agents1/OfficialAgent.py), registered from [`worlds1/WorldBuilder.py`](worlds1/WorldBuilder.py) as RescueBot’s brain.

- **Phased controller** — A `Phase` state machine drives intro, room search, path planning, victim pickup/drop, waiting for the human, obstacle handling (`FIX_ORDER_*`, `REMOVE_OBSTACLE_IF_NEEDED`, `ENTER_ROOM`, etc.), and coordination for joint actions.
- **Messaging and memory** — `_process_messages` interprets human traffic (e.g. `Collect:` and `Remove:` patterns), updates searched rooms, found victims, and human last-known area; it coordinates help for obstacles and adjusts plans when the human requests removal help. Received-message handling includes fixes such as clearing buffered messages when committing to an obstacle-assist plan so stale instructions do not block progress.
- **Trust beliefs** — Each tick, `decide_on_actions` loads prior beliefs via `_loadBelief` from `beliefs/allTrustBeliefs.csv` (defaults when the human is new), then `_trustBelief` updates **competence** when incoming message text indicates victim collection (`Collect`), clipping values to the range -1 to 1. **Willingness** is stored alongside competence and written to `beliefs/currentTrustBelief.csv` for the session. When an **official** run finishes, [`main.py`](main.py) calls [`loggers/OutputLogger.py`](loggers/OutputLogger.py), which merges action statistics with the latest trust row and **appends** a row to `allTrustBeliefs.csv` for longitudinal logging.

Tutorial behavior remains in [`agents1/TutorialAgent.py`](agents1/TutorialAgent.py).

## Installation

Use **Python 3.8 or 3.9** and a virtual environment.

1. Install dependencies: `pip install -r requirements.txt`  
   If you hit install issues, see [this discussion](https://github.com/rsverhagen94/TUD-Collaborative-AI-2024/issues/3).
2. Run `main.py`.
3. Enter the **task type**:
   - `tutorial` — smaller world and guided flow (recommended first).
   - `official` — full task; then enter a **name/id** for the human and a condition: `normal`, `strong`, or `weak`.
4. Open `http://localhost:3000` and hard-refresh (`Ctrl+F5` / equivalent) to avoid stale cache.
5. Use the **God** view only for inspection; start the simulation from there with the toolbar play control. Play from the **human** view; open chat with the toolbar chat icon.

## Repository overview

For the trust track, the primary code to study or extend is under **`agents1`** (and optionally **`brains1`**, **`worlds1`**).

| Path | Role |
|------|------|
| `actions1/` | `CustomActions.py` — joint carry/drop, removal, etc. |
| `agents1/` | `OfficialAgent.py` (RescueBot), `TutorialAgent.py` |
| `beliefs/` | `currentTrustBelief.csv` (session), `allTrustBeliefs.csv` (history) |
| `brains1/` | `ArtificialBrain.py`, `HumanBrain.py` |
| `loggers/` | `ActionLogger.py`, `OutputLogger.py` (ticks, actions, trust append on completion) |
| `worlds1/` | `WorldBuilder.py` — world layout, agents, conditions |
| `SaR_gui/` | Custom visualizer integration |

Ticks run at **0.1 s** by default (~10 ticks per second). The output logger runs when the official task completes successfully or when the simulation is stopped from the God view.

## Contributors

- [Sagar Chethan Kumar](https://github.com/Sagar-CK)  
- [Manu Gautam](https://github.com/manugautam04)  
- [Olaf Herman](https://github.com/SnowpMakes)  
- [Karsten van der Deijl](https://github.com/karsten2004)

## More information

- [Assignment-related wiki (historical)](https://tracinsy.ewi.tudelft.nl/pubtrac/BW4T-Matrx-CollaborativeAI/wiki) — not all pages match the latest year, but many concepts still apply.  
- [MATRX docs](http://docs.matrx-software.com/en/master/), [MATRX tutorials](https://matrx-software.com/tutorials/), [MATRX on GitHub](https://github.com/matrx-software/matrx).
