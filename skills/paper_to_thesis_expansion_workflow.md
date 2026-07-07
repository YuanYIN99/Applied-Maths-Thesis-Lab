# Paper-to-Thesis Expansion Workflow

Use this file when the user provides a paper section, preprint excerpt, theorem, proof, model, algorithm, or compressed research note and asks to turn it into a thesis chapter or thesis section.

## Expansion Goals

A thesis version must explain more than the paper version. Restore the material that papers often omit because of space:

1. motivation and biological context;
2. definitions and notation;
3. modelling assumptions;
4. units and parameter meanings;
5. derivations and intermediate steps;
6. examples or limiting cases;
7. proof strategy;
8. numerical method details;
9. sensitivity, identifiability, and uncertainty discussion;
10. limitations, failed approaches, and negative results when useful.

## Diagnostic Questions

Before drafting, identify:

- What is the main mathematical or modelling contribution?
- What biological question motivates the result?
- What assumptions are hidden in the paper version?
- Which variables, parameters, units, domains, and boundary/initial conditions are undefined?
- Which proof or derivation steps are compressed?
- Which citations need precise theorem, model, or dataset references?
- Which computational details are needed for reproducibility?
- What figure, toy example, special case, or table would help an examiner?

## Expansion Pattern

Use this structure unless the user provides another one:

```latex
\section{Motivation and biological setting}
\section{Mathematical formulation}
\section{Model assumptions and parameter definitions}
\section{A guiding example or limiting case}
\section{Main analytical or computational results}
\section{Proofs, derivations, or numerical method}
\section{Biological interpretation}
\section{Limitations and extensions}
```

## Paper-to-Thesis Transformations

Paper style:

```latex
We use the standard logistic growth model.
```

Thesis style:

```latex
We begin with the logistic growth model because it is the simplest model that captures density-dependent regulation. If \(N(t)\) denotes the population size at time \(t\), the model is
\[
\frac{dN}{dt}=rN\left(1-\frac{N}{K}\right),
\]
where \(r>0\) is the intrinsic growth rate and \(K>0\) is the carrying capacity. The term \(1-N/K\) reduces the per-capita growth rate as the population approaches the environmental carrying capacity.
```

Paper style:

```latex
Parameters were fitted by least squares.
```

Thesis style:

```latex
The parameters were estimated by minimising the residual sum of squares between the observed data and the model output. If the observations are \((t_i,y_i)\) for \(i=1,\ldots,n\), and if \(x(t_i;\theta)\) denotes the model prediction at time \(t_i\) with parameter vector \(\theta\), the objective function is
\[
J(\theta)=\sum_{i=1}^{n}\left(y_i-x(t_i;\theta)\right)^2.
\]
This criterion is appropriate when the measurement errors are treated as independent with constant variance. If this assumption is not justified, a weighted or likelihood-based criterion should be considered.
```
