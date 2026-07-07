# Biological Interpretation Style Guide

Use this file when translating mathematical results into biological insight.

## Core Rule

Interpret results biologically, but do not overclaim beyond the model assumptions, data, or mathematical result.

## Good Interpretation Pattern

Use this structure:

1. restate the mathematical result;
2. translate the result into biological language;
3. explain which assumptions are needed;
4. state the limitation;
5. suggest what evidence would be needed to test the conclusion.

Example:

```latex
Mathematically, Theorem~\ref{thm:threshold} shows that the disease-free equilibrium is locally asymptotically stable when \(R_0<1\). Biologically, this means that small introductions of infection are expected to die out when each infected individual generates fewer than one secondary infection on average. This conclusion depends on the homogeneous mixing assumption and on the parameter values used to define \(R_0\). In a heterogeneous population, a threshold based on the dominant eigenvalue of a next-generation matrix may be more appropriate.
```

## Avoid Overclaiming

Avoid:

```latex
This proves that the treatment will work.
```

Prefer:

```latex
Within the assumptions of the model, this result suggests that the treatment can reduce the infected population when ... . Experimental or clinical validation would be needed before drawing a stronger conclusion.
```

## Biological Plausibility Checks

Ask:

- Are all state variables biologically non-negative?
- Are parameter values within plausible ranges?
- Are units consistent?
- Are equilibria biologically feasible?
- Do limiting cases make sense?
- Does the model preserve mass, population, or probability when it should?
- Does the result depend on an unrealistic assumption?

## Connecting Back to Biology

After a mathematical result, include a paragraph beginning with one of:

```latex
The biological interpretation of this condition is ...
```

```latex
This threshold separates two qualitative regimes. When ..., the model predicts ... . When ..., the model predicts ... .
```

```latex
The key modelling implication is ... .
```
