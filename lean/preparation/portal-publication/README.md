# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Staging test of finite characteristic sets of orientable matroids

## Original statement

    Every finite set $P$ of primes, including the empty set, occurs as the set of characteristics in which a finite orientable matroid is linearly representable. More precisely, for each finite list of primes with set of entries $P$, show that there is one finite orientable matroid $M$ such that, for every $q\in\mathbb{N}$, a field of characteristic $q$ represents $M$ if and only if $q\in P$. This excludes characteristic zero and every prime outside the list.

## Source or original work

    Santiago Morales. Orientable matroids representable only in characteristic p. arXiv 2612.14131v1 (2026). Section 5, Question 5.2, page 11. The general construction is a subsequent argument in the correction note at https://github.com/lean4human/problems-problems/issues/32#issuecomment-8286072203

## Definitions and assumptions

    Use a finite ground set $E$ of size $n$ and allow any rank $r$. A representation over a field $K$ assigns a vector in $K^n$ to each element. A subset is independent exactly when its indexed vectors are linearly independent. This dimension suffices since the vectors span a space of dimension at most $n$.
    
    Orientability means there is a nonzero alternating sign map $\chi:E^r\to\{-1,0,1\}$ supported exactly on orderings of bases. For $r\ge 2$, any tuple $X$ of length $r-2$ and any $a,b,c,d\in E$, write $[ab]=\chi(X,a,b)$ and likewise for the other pairs. The three values $[ab][cd]$, $-[ac][bd]$, $[ad][bc]$ must all vanish or include both signs. Rank zero allows the empty tuple. Membership in $P$ ignores order and repeated entries.
