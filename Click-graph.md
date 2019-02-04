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

We use the click graph example to compare various WMI solvers and, therefore, we have translated the example to a WMI problem ([source](https://github.com/samuelkolb/wmi-experiments/blob/7a40876af0d7b223b7c7cbc11b7e3b8054019baf/src/benchmark.py#L88)).

**Variables**

    Real: sim_x (=similarityAll), w_b_x_i_j (=b(i, j)), i=0, ..., n, j=0, 1
    Bool: sim_i (=sim(i)), b_i_j, cl_i_j (=cl(i, j)), i=0, ..., n, j=0, 1

**Support**

    s = AND((cl_i_0 <=> c_i_0 & b_i_0)
            & (cl_i_1 <=> (sim_i & b_i_0) | (~sim_i & b_i_1))
            for i=0, ..., n)

**Weight function**

    w_sim_x = beta(sa) = [sim_x >= 0][sim_x <= 1]  # Beta / Uniform
    w(sim_i) = [sim_i] * sim_x + [~sim_i] * (1 - sim_x)  # Bernoulli
    w_b_x_i_j = beta(b_x_i_j) = [b_x_i_j >= 0][b_x_i_j <= 1]  # Beta / Uniform
    w(b_i_j) = [b_i_j] * b_x_i_j + [~b_i_j] * (1 - b_x_i_j)   # Bernoulli

    w = w_sim_x * PROD(w(sim_i) * PROD(w_b_x_i_j * w(b_i_j) for j=0, 1) for i=1, ..., n)

**References**

- [1] Zuidberg Dos Martires et al. AAAI 19