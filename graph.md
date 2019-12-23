# `graph`

This subcommand loads a Turing machine from a file and outputs the definition for the same in [DOT](https://www.graphviz.org/doc/info/lang.html), a language that ships with [Graphviz](https://www.graphviz.org/)

```
usage: alan graph [-h] [-f FILENAME] definition

positional arguments:
  definition            path to definition file

optional arguments:
  -h, --help            show this help message and exit
  -f FILENAME, --filename FILENAME
                        path to save graph
```

## Example

Graph the machine:

```bash
alan graph examples/binary-palindrome.aln -f assets/readme/binary-palindrome.png
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/alan/master/assets/readme/binary-palindrome.png"></p>

