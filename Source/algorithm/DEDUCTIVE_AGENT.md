# Deductive Logic Agent (requirement 4.4)

The agent accepts public state only. `classify` checks KB consistency and
both temporary verdict assumptions using DPLL. An UNSAT opposite assumption
proves a verdict; two SAT assumptions mean UNKNOWN. `classify_all` returns
all unresolved characters in row-major order. `next_move` returns the first
forced verdict, or SOLVED, STUCK, or INCONSISTENT. Each call rebuilds the KB
from the current revealed clues and known verdicts.

`GameController.auto_step()` asks for a move and submits it to GameEngine.
Only an accepted verdict reveals a new clue. The next step uses the updated
public snapshot. `controller.trace` contains step, active clue IDs, cell,
verdict, newly revealed clue, and actual SAT queries from move selection and
engine verification. Each query records assumptions, SAT/UNSAT and solver
statistics. Relevant clue IDs are all active premises, not a minimal core.

Offline validation is separate:

```python
from algorithm.validator import check_uniqueness, check_progressive_solvability

uniqueness = check_uniqueness(puzzle_dict)
report = check_progressive_solvability(puzzle_dict)
```

Uniqueness encodes all clues without solution units, then blocks the first
model on primary variables only. It returns UNIQUE, MULTIPLE or INCONSISTENT.
A unique model is checked against the independent semantic evaluator and
hidden solution; a mismatch raises ValueError. Progressive validation uses
GameEngine and only public snapshots, returning status, steps, trace and
final public state. Unique full clues do not guarantee progressive solvability.

Known data issue: `demo_4x4.json` is MULTIPLE under the complete clue set
alone. Its initial revealed verdict disambiguates gameplay, so Auto Solve
still succeeds. The other eight bundled puzzles have UNIQUE complete clues.

The encoder, DPLL solver, agent and validator are integrated in the current
source tree. Project setup and launch instructions are in `../README.md`.
Run the complete test suite from `Source/`:

```console
python -m unittest discover -s tests -v
```
