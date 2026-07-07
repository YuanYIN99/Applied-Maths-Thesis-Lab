# Proof and Derivation Checklist

Use this file when expanding proofs, deriving model equations, nondimensionalising, proving equilibria or stability, or explaining analytical calculations.

## General Rules

- Introduce all notation before using it.
- State the goal before starting a calculation.
- Keep equations embedded in complete sentences.
- Justify every non-obvious equality or inequality.
- Do not start a sentence with a mathematical symbol.
- Avoid bare logical symbols in prose.
- Give biological interpretation after mathematical results.

## Equilibrium Analysis Template

```latex
We first determine the equilibria of the model. At equilibrium, the time derivatives vanish, so the steady states satisfy
\[
...
\]
Solving the first equation gives ... . Substituting this expression into the second equation gives ... . Hence the equilibria are ... .
```

After finding equilibria, explain:

- whether each equilibrium is biologically feasible;
- which parameter regimes allow it;
- what it represents biologically.

## Stability Analysis Template

```latex
To study local stability, we linearise the system around the equilibrium. The Jacobian matrix is
\[
J(x,y)=...
\]
Evaluating this matrix at the equilibrium \((x^*,y^*)\) gives
\[
J(x^*,y^*)=...
\]
The eigenvalues therefore satisfy
\[
...
\]
It follows that the equilibrium is locally asymptotically stable when ... .
```

Then add interpretation:

```latex
Biologically, this condition means that ... .
```

## Nondimensionalisation Template

```latex
We nondimensionalise the system to reduce the number of independent parameters and to identify the dominant dimensionless groups. Let
\[
\tau = ..., \qquad u = ..., \qquad v = ... .
\]
Using the chain rule, we obtain
\[
\frac{dx}{dt}=... .
\]
Substituting the scaled variables into the original system gives ... . After simplifying, the nondimensional system is
\[
...
\]
The dimensionless parameter ... compares ... with ... .
```

## Avoiding Overclaiming

Analytical results should not be overstated biologically. If the theorem applies only to a simplified model, say so.

Use:

```latex
Within the assumptions of the model, this result suggests that ... .
```

Avoid:

```latex
This proves that the biological system always ... .
```
