# Model Formulation Template

Use this file when writing a model derivation, mathematical formulation, assumptions section, methods section, or code-to-model explanation.

## Required Elements

A model formulation section should include:

1. biological system and modelling aim;
2. state variables and their units;
3. parameters and their units;
4. assumptions;
5. governing equations;
6. initial and boundary conditions;
7. explanation of each term;
8. limiting cases or sanity checks;
9. biological interpretation;
10. known limitations.

## Model Formulation Structure

```latex
\section{Model formulation}

We model ... . The purpose of the model is to ... .

Let ... denote ... . The state variables are listed in Table~\ref{tab:variables}, and the parameters are listed in Table~\ref{tab:parameters}.

The model is based on the following assumptions.
\begin{enumerate}
    \item ...
    \item ...
    \item ...
\end{enumerate}

Under these assumptions, the governing equations are
\begin{align}
...
\end{align}

The first term in equation~\eqref{eq:...} represents ... . The second term represents ... .
```

## Variable Table Template

```latex
\begin{table}[ht]
\centering
\begin{tabular}{lll}
\hline
Symbol & Meaning & Units \\
\hline
\(x(t)\) & ... & ... \\
\(y(t)\) & ... & ... \\
\hline
\end{tabular}
\caption{State variables used in the model.}
\label{tab:variables}
\end{table}
```

## Parameter Table Template

```latex
\begin{table}[ht]
\centering
\begin{tabular}{llll}
\hline
Parameter & Meaning & Units & Source \\
\hline
\(r\) & ... & ... & estimated / literature / assumed \\
\(K\) & ... & ... & estimated / literature / assumed \\
\hline
\end{tabular}
\caption{Model parameters and their biological interpretation.}
\label{tab:parameters}
\end{table}
```

## Term-by-Term Explanation

After presenting equations, explain every term. Do not assume that the biological meaning is obvious.

Use:

```latex
The term ... represents ... . It is proportional to ... because ... . The parameter ... controls ... and has units ... .
```

## Assumption Language

Use precise assumption language:

```latex
We assume that the population is well mixed, so the contact rate does not depend on spatial location.
```

Avoid vague assumption language:

```latex
The model assumes standard conditions.
```
