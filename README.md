# Zara Compiler (CCS 3207, 2026, Group 16)

An educational compiler for the **Zara** language, built in Python for the CCS 3207 Compiler Construction project
(Option A: intermediate code, optimization and a documented target instruction set; generated code is not run on a processor).

Pipeline: lexer -> parser (recursive descent, or our own table-driven SLR(1) parser) -> semantic analysis ->
syntax-directed translation to three-address code (TAC) -> optimizer -> ZIS target listing.
