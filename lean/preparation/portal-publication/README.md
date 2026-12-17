# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Ziller’s conjecture on the two exceptions to even gap coverage up to twice the preceding prime

## Original statement

    Prove or disprove Mario Ziller’s conjecture that for every integer $k>1$,
    $$
    \bigl(\text{every positive even integer }t\le 2p_{k-1}\text{ belongs to }G_k\bigr)
    \quad\Longleftrightarrow\quad
    k\notin\{6,8\}.
    $$
    
    Ziller attributes to Alphonse de Polignac the conjecture that $2p_{k-1}\le N_{\min}(k)$ holds for every integer $k>1$. After identifying its failures at $k=6$ and $k=8$, Ziller writes, “Perhaps these are the only exceptions because the quotient $N_{\min}(k)/p_{k-1}$ appears to grow on average.”
    
    Table 1 gives $20\notin G_6$ with $2p_5=22$, and $32\notin G_8$ with $2p_7=34$. Its computed values of $N_{\min}(k)$ show coverage at all other indices in the range $2\le k\le 44$. The conjecture asks whether coverage also holds at every $k>44$.

## Source or original work

    Mario Ziller, On differences between consecutive numbers coprime to primorials, arXiv:2007.01808v1 (2020). Section 4, printed and PDF p. 13, the paragraph proposing the two exceptions.

## Definitions and assumptions

    Let $p_1=2<p_2<\cdots$ list the primes in increasing order. For each integer $j\ge 1$, let $P_j=\prod_{i=1}^{j}p_i$. List the integers in $[1,P_j-1]$ coprime to $P_j$ in increasing order as $a_{j,1},\ldots,a_{j,m_j}$. Define
    $$
    G_j=\{a_{j,i+1}-a_{j,i}:1\le i<m_j\}\cup\{2\}.
    $$
    The increasing sequence of positive integers coprime to $P_j$ consists of copies of this residue list shifted by $0,P_j,2P_j,\ldots$. The first and last residues are $1$ and $P_j-1$, so the gap between successive copies is $(P_j+1)-(P_j-1)=2$. Thus $G_j$ is the set of all differences between consecutive positive integers coprime to $P_j$. Each gap is positive and even because the coprime integers are strictly increasing and odd.
    
    Write $N_{\min}(j)$ for the greatest even integer $N\ge 2$ such that every positive even integer $t\le N$ belongs to $G_j$. For $k>1$, coverage up to twice the preceding prime is equivalent to $2p_{k-1}\le N_{\min}(k)$.
