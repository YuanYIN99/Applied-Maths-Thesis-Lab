# Parameter Estimation, Identifiability, and Sensitivity

Use this file when writing about fitted models, data, calibration, likelihoods, uncertainty, parameter identifiability, or sensitivity analysis.

## Parameter Estimation Section Structure

```latex
\section{Parameter estimation}

The model contains ... parameters. Of these, ... are fixed from the literature and ... are estimated from the data.

Let \(y_i\) denote the observed value at time \(t_i\), and let \(x(t_i;\theta)\) denote the corresponding model prediction. The parameter vector is
\[
\theta = (...).
\]
We estimate \(\theta\) by minimising ... .
```

## Required Details

State:

- data source;
- observation times;
- measured quantities;
- preprocessing steps;
- objective function or likelihood;
- optimisation method;
- parameter bounds or priors;
- initial guesses;
- uncertainty method;
- software and solver settings when relevant.

## Identifiability Discussion

Distinguish:

- structural identifiability: whether parameters can in principle be recovered from perfect data;
- practical identifiability: whether parameters can be estimated reliably from available noisy data.

Use careful language:

```latex
The parameter ... appears weakly identifiable from these data, as shown by ... . This means that several parameter values give similar model outputs over the observed time interval.
```

## Sensitivity Analysis

Explain the purpose:

```latex
Sensitivity analysis is used to determine which parameters have the greatest influence on the model output. This helps identify parameters that require accurate estimation and parameters whose uncertainty has little effect on the conclusions.
```

For local sensitivity, define:

```latex
S_i(t)=\frac{\partial x(t;\theta)}{\partial \theta_i}.
```

For normalised sensitivity, define:

```latex
\tilde S_i(t)=\frac{\theta_i}{x(t;\theta)}\frac{\partial x(t;\theta)}{\partial \theta_i}.
```

Then interpret in words.

## Uncertainty and Limitations

Always discuss uncertainty honestly:

- measurement noise;
- limited sample size;
- parameter correlations;
- model misspecification;
- extrapolation beyond observed data;
- biological variability not represented in the model.
