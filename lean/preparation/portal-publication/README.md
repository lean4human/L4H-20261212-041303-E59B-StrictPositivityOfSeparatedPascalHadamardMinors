# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Strict positivity of separated minors in Hadamard powers of the Pascal matrix

## Original statement

    Let $n\ge 0$ be an integer, and let $A=(\binom{i}{j})_{0\le i,j\le n}$ be the lower triangular Pascal matrix, with $\binom{i}{j}=0$ when $j>i$. For a positive real number $r$, form the entrywise power $A^{\circ r}=(\binom{i}{j}^{\,r})_{0\le i,j\le n}$.
    
    For every such $n$ and $r$, does every square minor of $A^{\circ r}$ whose column indices are all strictly smaller than its row indices have positive determinant? Equivalently, is
    
    $$\det\bigl[\binom{\alpha_i}{\beta_j}^{\,r}\bigr]_{i,j=1}^{k}>0$$
    
    for every positive integer $k$ and every pair of index lists satisfying the conditions below?

## Source or original work

    VSP, Total positivity of Hadamard powers of Binomial matrix, MathOverflow question 515594, original revision, 2026. Adapted under Creative Commons Attribution-ShareAlike 4.0 International.

## Definitions and assumptions

    The row indices $\alpha_1,\ldots,\alpha_k$ and column indices $\beta_1,\ldots,\beta_k$ are integers with
    
    $$0\le\beta_1<\cdots<\beta_k<\alpha_1<\cdots<\alpha_k\le n.$$
    
    The exponent $r$ is real and $r>0$. The Lean formulation also includes the empty minor, whose determinant is one.
