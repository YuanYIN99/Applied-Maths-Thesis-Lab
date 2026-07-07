# LaTeX Thesis Snippets

Use this file when the user needs LaTeX-ready structures for applied mathematics and mathematical biology thesis writing.

## Theorem with Context

```latex
Before stating the result, we recall the assumptions under which it holds. Let ... . Assume that ... . These hypotheses ensure that ... .

\begin{theorem}\label{thm:...}
...
\end{theorem}

The theorem shows that ... . The main point is ... .
```

## Proof Strategy

```latex
The proof has two main ingredients. The first is ... . The second is ... . We first establish these two ingredients in Lemmas~\ref{lem:...} and~\ref{lem:...}, and then combine them to prove the theorem.
```

## Model Assumption Box

```latex
\begin{table}[ht]
\centering
\begin{tabular}{p{0.08\textwidth}p{0.78\textwidth}}
\hline
A1 & ... \\
A2 & ... \\
A3 & ... \\
\hline
\end{tabular}
\caption{Model assumptions used in this chapter.}
\label{tab:model-assumptions}
\end{table}
```

## Algorithm Description

```latex
\begin{enumerate}
    \item Initialise the model with parameter vector \(\theta\) and initial condition \(x_0\).
    \item Integrate the governing equations over the interval \([0,T]\).
    \item Evaluate the model output at the observation times.
    \item Compute the objective function comparing model output with data.
    \item Repeat the procedure until the optimisation criterion is satisfied.
\end{enumerate}
```

## Chapter Summary

```latex
In this chapter we developed and analysed a model for ... . The model was designed to capture ... while remaining simple enough to permit ... . We showed that ... . The simulations suggest that ... . The main limitation is ... . In the next chapter, we use these results to ... .
```
