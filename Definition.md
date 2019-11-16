Alan constructs Turing machines based on the following formal definition:

*   ![machine](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/machine.gif)
    >   A Turing **Machine**.
*   ![states](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/states.gif)
    >   A *finite*, *non-empty* set of **states**.
*   ![start](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/start.gif)
    >   The starting state
*   ![endstates](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/endstates.gif)
    >   The set of **final** or **accepting** states.
    >
    >   The machine is said to *accept* an input tape if it halts in one of these states.
*   ![tape](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/tape.gif)
    >   A *finite* *non-empty* set of **tape symbols**.
*   ![blank](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/blank.gif)
    >   A *symbol* which occurs **infinitely often** at any step during computation.
*   ![symbols](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/symbols.gif)
    >   The set of **input symbols** which are allowed to appear in the *initial* tape contents.
*   ![transitions](https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/docs/definition/transitions.gif)
    >   A *partial function* describing the **transitions** in the Turing Machine.
    >
    >   Whenever the machine is in a *particular state* and encounters a *particular character* in the tape, it is associated with a **unique ordered triplet** of a *state*, *symbol* and *direction*.
