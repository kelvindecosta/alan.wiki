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

Graph the machine:

```bash
alan graph examples/binary-palindrome.aln -f assets/readme/binary-palindrome.png
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/alan/master/assets/readme/binary-palindrome.png"></p>

