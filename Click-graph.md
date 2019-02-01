As an example of a probabilistic program, we consider the **click graph** [example](https://bitbucket.org/pedrozudo/hal_problog/src/52bd4baa2b83a5f2a63d802dc495eb8ba20bd809/examples/pint/clickgraph_4.pl?at=master&fileviewer=file-view-default) from a recent WMI paper [1]:

    clicks(M,0):-n_clicks(N), between(0,N,M).
    clicks(M,1):-n_clicks(N), between(0,N,M).
    
    beta(1,1)~similarityAll.
    S::sim(N):- similarityAll~=S.
    
    beta(1,1)~b(N,0).
    beta(1,1)~b(N,1).
    
    B::cl(N,0):-  clicks(N,0), b(N,0)~=B.
    B::cl(N,1):- clicks(N,1), sim(N), b(N,0)~=B.
    B::cl(N,1):- clicks(N,1), \+sim(N), b(N,1)~=B.
    
    
    evidence(cl(i_1,j_1), true).
    evidence(cl(i_1,j_1), true).
	...    
    

It models various pairs of clicks, where the similarity between the pair dictates whether they are modeled as independent random variables or if they depend on each other. We consider the following task:

    :-free(similarityAll).
    query(density(similarityAll)).

We use the click graph example to compare various WMI solvers and, therefore, we have translated the example to a WMI problem.

**Variables**

    Real: sa (=similarityAll), b_ij (=b(i, j)), i=0, ..., n
    Bool: sim_i (=sim(i)), cl_ij (=cl(i, j)), clicks_ij (=clicks(i, j)), i=0, ..., n

**Support**

    s = (cl_i0 <=> clicks_i0)
        & (cl_i1 <=> click_i1 & sim_i | clicks_i1 & ~sim_i)

**Weight function**

    w(sim_i) = beta(sa)
             = [sa >= 0][sa <= 1]

    w(cl_i0) = beta(b_i0)
              = [b_i0 >= 0][b_i0 <= 1]

    w(cl_i1) = ite(sim_i, beta(b_i0), beta(b_i1))
             = ite(sim_i, [b_i0 >= 0][b_i0 <= 1], [b_i1 >= 0][b_i1 <= 1])

    w = AND(w(sim_i) * w(cl_i0) * w(cl_i1) for i=0, ..., 1

**Task**

    WMI(s, w | sa, b_ij, cl_ij, clicks_ij)

**References**

- [1] Zuidberg Dos Martires et al. AAAI 19
