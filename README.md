# Running the puzzle encodings

Each `.txt` file uses TPTP Typed First-Order Form (TFF). The `type` declarations introduce the objects and predicates. The shared `axiom` formulas describe the puzzle rules, and each instance adds its clues. The `conjecture` is the answer you want to test.

1. Select the shared declarations and rules, one puzzle instance’s clues, and one conjecture.
2. Run the prover. It tries to refute the **negation** of your conjecture. A successful refutation (`Theorem`) means the clues imply your proposed answer.
3. If the prover reports `CounterSatisfiable`, change only the conjecture and try another answer. For example, try `isknight(i1)` and then `isknave(i1)`. If both have countermodels, the clues leave that islander’s type undetermined. A timeout leaves the question open.

To check the clues themselves, temporarily use `tff(check_clues, conjecture, $false).` If the prover reports `Theorem`, the clues are inconsistent and every proposed answer will appear provable.
