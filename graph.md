# `graph`

This subcommand loads a Turing machine from a file and outputs the definition for the same in [DOT](https://www.graphviz.org/doc/info/lang.html), a language that ships with [Graphviz](https://www.graphviz.org/)

```
Graph a Turing Machine

Usage:
  alan graph file [flags]

Flags:
  -h, --help   help for graph
```

## Example

*   ```bash
    alan graph _examples/binary-palindrome.aln
    ```

    ```
    digraph machine {
        rankdir=LR;
        size="8,5";

        node [shape = point]; 0;
        node [shape = doublecircle]; G;
        node [shape = circle];
        0 -> A;
        B -> B [ label = "'0', '0', 'R'" ];
        B -> B [ label = "'1', '1', 'R'" ];
        B -> C [ label = "' ', ' ', 'L'" ];
        B -> C [ label = "'X', 'X', 'L'" ];
        B -> C [ label = "'Y', 'Y', 'L'" ];
        F -> F [ label = "'0', '0', 'R'" ];
        F -> F [ label = "'1', '1', 'R'" ];
        F -> E [ label = "' ', ' ', 'L'" ];
        F -> E [ label = "'X', 'X', 'L'" ];
        F -> E [ label = "'Y', 'Y', 'L'" ];
        G -> G [ label = "'X', '0', 'R'" ];
        G -> G [ label = "'Y', '1', 'R'" ];
        C -> D [ label = "'0', 'X', 'L'" ];
        C -> D [ label = "'X', 'X', 'L'" ];
        E -> D [ label = "'1', 'Y', 'L'" ];
        E -> D [ label = "'Y', 'Y', 'L'" ];
        D -> D [ label = "'0', '0', 'L'" ];
        D -> D [ label = "'1', '1', 'L'" ];
        D -> A [ label = "' ', ' ', 'R'" ];
        D -> A [ label = "'X', 'X', 'R'" ];
        D -> A [ label = "'Y', 'Y', 'R'" ];
        A -> G [ label = "' ', ' ', 'R'" ];
        A -> A [ label = "'X', 'X', 'L'" ];
        A -> A [ label = "'Y', 'Y', 'L'" ];
        A -> B [ label = "'0', 'X', 'R'" ];
        A -> F [ label = "'1', 'Y', 'R'" ];
    }
    ```

*   With `dot` command and some *piping*, Alan can create a **visualization** of the Turing Machine defined in a file.

    ```bash
    alan graph _examples/binary-palindrome.aln | dot -Tpng -o _assets/binary-palindrome.png
    ```

    <p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/alan/master/_assets/readme/binary-palindrome.png"></p>

