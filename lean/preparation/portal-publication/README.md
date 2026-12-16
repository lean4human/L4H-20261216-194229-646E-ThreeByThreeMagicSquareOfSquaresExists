# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The three-by-three magic square of squares problem

## Original statement

    Does there exist a $3\times 3$ array $A=(a_{ij})$ of nine pairwise distinct positive integer squares with a common sum $s$ on all three rows, all three columns, and both diagonals?
    
    $$
    \begin{aligned}
    \sum_{j=0}^{2} a_{ij} &= s && (i=0,1,2),\\
    \sum_{i=0}^{2} a_{ij} &= s && (j=0,1,2),\\
    a_{00}+a_{11}+a_{22} &= s,\\
    a_{02}+a_{11}+a_{20} &= s.
    \end{aligned}
    $$

## Source or original work

    Martin Gardner restates Martin LaBar’s question and offers a prize for a construction in Quantum, January–February 1996, page 25. Andrew Bremner records the nine-distinct-entry question in On squares of squares, Acta Arithmetica, 1999, page 289, Section 0.

## Definitions and assumptions

    The row and column indices lie in $\{0,1,2\}$. For every $i,j$, there is a positive integer $n_{ij}$ with $a_{ij}=n_{ij}^{2}$. If $(i,j)\ne(k,\ell)$, then $a_{ij}\ne a_{k\ell}$. The common sum $s$ is an integer.
