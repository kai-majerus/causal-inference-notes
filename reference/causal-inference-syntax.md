# Causal Inference Syntax Reference (Markdown + LaTeX)

A copy-friendly reference for common notation used in causal inference notes.

## DAGs

### Mermaid DAG (Markdown)
```mermaid
graph LR
  U[Unobserved confounder U] --> T[Treatment T]
  U --> Y[Outcome Y]
  X[Observed covariate X] --> T
  X --> Y
  T --> Y
```

### LaTeX with TikZ
```latex
\begin{tikzpicture}[->, node distance=2.3cm]
  \node (U) {\(U\)};
  \node (T) [right of=U] {\(T\)};
  \node (Y) [right of=T] {\(Y\)};
  \node (X) [below of=T] {\(X\)};

  \draw (U) -- (T);
  \draw (U) to[bend left=20] (Y);
  \draw (X) -- (T);
  \draw (X) -- (Y);
  \draw (T) -- (Y);
\end{tikzpicture}
```

## Potential outcomes and treatment effects

```latex
Y_i(1),\; Y_i(0)
```

```latex
\tau_i = Y_i(1) - Y_i(0)
```

```latex
\text{ATE} = \mathbb{E}[Y(1) - Y(0)]
```

```latex
\text{ATT} = \mathbb{E}[Y(1)-Y(0)\mid T=1]
```

```latex
\text{ATC} = \mathbb{E}[Y(1)-Y(0)\mid T=0]
```

## Conditional independence

```latex
Y(0),Y(1) \perp\!\!\!\perp T \mid X
```

```latex
A \perp\!\!\!\perp B \mid C
```

## Ignorability / exchangeability

```latex
(Y(0),Y(1)) \perp\!\!\!\perp T \mid X
```

## Consistency and positivity

```latex
Y = Y(1)T + Y(0)(1-T)
```

```latex
0 < P(T=1\mid X) < 1
```

## Difference-in-differences

```latex
\delta_{DiD} = (\bar{Y}_{T,post} - \bar{Y}_{T,pre}) - (\bar{Y}_{C,post} - \bar{Y}_{C,pre})
```

```latex
Y_{it} = \alpha + \beta \cdot Treat_i + \gamma \cdot Post_t + \delta \cdot (Treat_i\times Post_t) + \varepsilon_{it}
```

## Instrumental variables

```latex
Y = \beta_0 + \beta_1 T + \varepsilon
```

```latex
T = \pi_0 + \pi_1 Z + \nu
```

```latex
\text{LATE} = \frac{\mathbb{E}[Y\mid Z=1]-\mathbb{E}[Y\mid Z=0]}{\mathbb{E}[T\mid Z=1]-\mathbb{E}[T\mid Z=0]}
```

## Regression discontinuity

```latex
Y_i = \alpha + \tau D_i + f(R_i-c) + \varepsilon_i
```

## Common symbols (copy/paste)

- \(\mathbb{E}[\cdot]\) expectation
- \(\Pr(\cdot)\) probability
- \(\mid\) conditional on
- \(\forall\), \(\exists\)
- \(\in\), \(\notin\)
- \(\Rightarrow\), \(\Leftrightarrow\)
- \(\approx\), \(\neq\), \(\leq\), \(\geq\)
- \(\sum\), \(\prod\), \(\int\)
- \(\hat{\tau}\), \(\tilde{\tau}\), \(\bar{Y}\)
