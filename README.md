# Hi, I'm Simon

I'm a master's student in Bioinformatics and Systems Biology at the VU and the
University of Amsterdam (2026–2028). Before that I did a BSc in Computer
Science at the University of Amsterdam.

I'm interested in machine learning, computational biology and AI for drug
discovery.

## Projects

**[freecad-gmsh-febio-pipeline](https://github.com/simonplas/freecad-gmsh-febio-pipeline)**:
my BSc thesis. A Python pipeline that connects FreeCAD, Gmsh and FEBio, so a
finite element simulation runs from geometry parameters to results without
manual steps. I checked the results against the theoretical stiffness of a
cylinder (within 0.13%) and tested it on an imported stent geometry.

**[Competitive-Green-Coding](https://github.com/JoelvanIngen/Competitive-Green-Coding)**:
a 12-person software engineering project, a platform where coding
submissions are graded on their energy usage. I mostly worked on the backend
(FastAPI, SQLModel, PostgreSQL): the endpoints for filtering and removing
problems, error handling, unit and integration tests, and the first Docker
image for compiling and timing submitted code.

**CiviC compiler** (private course repo, available on request):
a compiler for CiviC, a small C-like language, to bytecode for the CiviC
virtual machine, written in C with flex and bison for the Compiler
Construction course. It does context analysis, type checking, lowering of
booleans and arrays, and code generation for function calls and multi-module
programs, plus two optimisations (local optimisations and strength
reduction). On our benchmark the local optimisations reduced executed
instructions from 5415 to 3815.

**[dna-promoter-classification](https://github.com/simonplas/dna-promoter-classification)**
(in progress): classifying human non-TATA promoter sequences from DNA, going
from classical machine learning to CNNs and transformers. I am comparing the
models on the same data and checking how much of the task can be solved by
base composition alone, since the negative sequences come from gene bodies
and are not GC-matched to the promoters.

**Relevant coursework:** Parallel Programming (CUDA), Computer Vision,
Compiler Construction, Algorithms & Complexity.

## Contact

[LinkedIn](https://www.linkedin.com/in/simon-plas-8027b3292/)
