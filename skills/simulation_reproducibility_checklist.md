# Simulation and Reproducibility Checklist

Use this file when writing numerical methods, simulations, computational experiments, Python-code explanations, reproducibility statements, or thesis sections based on code.

## Simulation Reporting Requirements

A reproducible simulation section should state:

1. model equations;
2. parameter values;
3. initial and boundary conditions;
4. solver or algorithm;
5. time interval and time step or tolerances;
6. software and package versions when available;
7. random seeds for stochastic simulations;
8. data preprocessing steps;
9. post-processing steps;
10. plotted quantities and figure-generation method.

## MIASE-Inspired Structure

Use three subsections:

```latex
\subsection{Model specification}
\subsection{Simulation procedure}
\subsection{Output and post-processing}
```

In the model specification, provide all equations, parameters, and initial conditions.

In the simulation procedure, describe the algorithm, solver, tolerances, and order of computational steps.

In the output and post-processing section, describe how raw numerical results were transformed into figures, summary statistics, or biological conclusions.

## Code-to-Thesis Conversion

When the user provides Python code, extract the underlying scientific workflow:

- What model is being solved?
- What data are loaded?
- What parameters are fixed or estimated?
- What solver is used?
- What outputs are produced?
- What assumptions are implicit in the code?
- What reproducibility details are missing?

Do not merely describe code line by line. Convert the code into thesis prose explaining the mathematical and computational method.

## Reproducibility Paragraph Template

```latex
All simulations in this section were performed using ... . The system was integrated over the time interval ... with initial condition ... . Unless otherwise stated, the parameter values were ... . The numerical solver used ... with relative tolerance ... and absolute tolerance ... . The code used to generate the simulations records the random seed, parameter values, and post-processing steps required to reproduce the figures.
```

## FAIR-Inspired Reproducibility Checks

For data, code, and models, check whether they are:

- findable: named clearly and linked or cited;
- accessible: available or described sufficiently;
- interoperable: stored in standard or clearly documented formats;
- reusable: documented with parameters, units, and assumptions.
