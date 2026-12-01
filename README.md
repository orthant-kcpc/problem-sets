# problem-sets

All non-workshop KCPC problem-set materials contributed by KCPC members, consisting of problem statements and their corresponding solutions from programming contests, including UKIEPC, NWERC, and other competitive programming competitions.

## Repository Structure

Materials are organised by competition and year, with problem statements and solutions kept separately.

```text
problem-sets/
├── UKIEPC/
│   └── [Year]/
│       ├── problems/
│       │   ├── A.md
│       │   ├── B.md
│       │   └── ...
│       └── solutions/
│           ├── A.cpp
│           ├── B.cpp
│           └── ...
├── NWERC/
│   └── [Year]/
│       ├── problems/
│       └── solutions/
└── Other Contests/
    └── [Contest Name]/
        └── [Year]/
            ├── problems/
            └── solutions/
```

Each competition should have its own directory, with materials separated by contest year. Problem statements and their corresponding solutions should be grouped using consistent problem identifiers.

## Naming Conventions

Please follow these naming conventions when adding new materials:

- **Competition directories:** Use the official competition name (e.g. `UKIEPC`, `NWERC`).
- **Year directories:** Use the four-digit competition year (e.g. `2026`).
- **Problem statements:** Use the official problem identifier as the filename (e.g. `A.md`, `B.md`). Markdown is preferred, although PDF versions are also acceptable.
- **Solutions:** Use the corresponding problem identifier as the filename, followed by the appropriate programming-language extension (e.g. `A.cpp`, `B.py`, `C.java`).
- **Multiple solutions:** Where multiple solutions exist for the same problem in the same language, append a descriptive identifier or contributor name to distinguish them (e.g. `A_optimised.cpp`, `A_matthew.cpp`).

Please use consistent capitalisation and avoid spaces in filenames. Problem identifiers should match those used in the original competition wherever possible.

## Contribution

Whenever you contribute to this repository, please ensure that you do so using Pull Requests.

All contributions should follow the established repository structure and naming conventions. In particular:

- Place materials under the appropriate competition and year directories.
- Include the corresponding problem statements and solutions wherever available.
- Ensure that solutions are correctly associated with their original problem identifiers.
- Include any relevant source references for externally obtained problem statements.
- Avoid duplicating existing materials or overwriting another contributor's work.

Contributions from all KCPC members are welcome, including solutions written in different programming languages and alternative approaches to the same problem.

## License

See [CC BY-NC-SA 4.0](LICENSE.md).
