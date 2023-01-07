# Sequences

$\\{a_n\\}^\infty_{n=1}=\\{a_n\\}=a_1,a_2,a_3,...,a_n$

Sequences can be defined by:
  * Explicit formula, e.g. $a_n=2^n$
  * Recurrence relation, e.g. $a_n=2a_{n-1}$

**Arithmetic Sequence**: the difference between every pair of consecutive terms is the same.

$a_n=cn+b$

**Geometric Sequence**: the ratio of every pair of consecutive terms is the same.

$a_n=cr^n$

A sequence is **convergent** if the limit approaches a finite number. Otherwise it is **divergent**. Divergent sequences may diverge to $\pm\infty$, e.g. $\{1+3n\}$, or have periodic behavior, e.g. $\{(-1)^n\}$.

$\lim_{n \to \infty} a_n=L$

$\lim_{x \to \infty} f(x)=L \implies \lim_{n \to \infty} a_n=L$

## Algebraic Limit Laws
$$
\begin{gather}
\lim_{n \to \infty} c = c \\
\lim_{n \to \infty} ca_n = \lim_{n \to \infty} a_n = cA \\
\lim_{n \to \infty} (a_n \pm b_n) = \lim_{n \to \infty} a_n \pm \lim_{n \to \infty} b_n = A \pm B \\
\lim_{n \to \infty} (a_n \cdot b_n) = (\lim_{n \to \infty} a_n) \cdot (\lim_{n \to \infty} b_n) = A \cdot B \\
\lim_{n \to \infty} ({a_n \over b_n}) = \frac{\lim_{n \to \infty} a_n}{\lim_{n \to \infty} b_n} = {A \over B} (B \ne 0, b_n \ne 0)
\end{gather}
$$

## Squeeze Theorem

If there exists an integer $N$ such that
$a_n \leq b_n \leq c_n$ for all $n \geq N$

and

$\lim_{n \to \infty} a_n = L = \lim_{n \to \infty} c_n$

then $\{b_n\}$ converges and $\lim_{n \to \infty} b_n = L$

**Example**

$$
\begin{gather}
-1 \leq \cos{n} \leq 1 \\
-{1 \over n^2} \leq {\cos{n} \over n^2} \leq {1 \over n^2} \\
-{1 \over n^2} \to 0, {1 \over n^2}  \to 0, \therefore {\cos{n} \over n^2} \to 0
\end{gather}
$$

## Bounded Sequences

A sequence $\\{a_n\\}$ is **bounded above** if there exists a real number $M$ such that $a_n \leq M$ for all positive integers $n$.

A sequence $\\{a_n\\}$ is **increasing** for all $n \geq n_0$ if $a_n \leq a_{n+1}$ for all $n \geq n_0$.

**Monotone Convergence Theorem**: If $\\{a_n\\}$ is a bounded sequence and there exists a positive integer $n_0$ such that $\\{a_n\\}$ is monotone (increasing or decreasing) for all $n \geq n_0$, then $\\{a_n\\}$ converges.
