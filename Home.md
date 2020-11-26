
The problem concerns the ability of autonomous agents to synchronize their decisions.
 
We start with a complete bi-partite graph $G_w = (L \cup R, E_w)$ ,called "matching graph", in which the edge weights are randomly chosen from a uniform distribution $[1,100]$. $|L| = n$, $|R|=m$.  One should think of L as the set of agents, and R as the set of missions,
and each edge $e=(\ell,r)\in E_w$ represents the advantage gained by pairing a specific mission $r$ to a specific agent $\ell$. Our goal is to assign agents to missions, in a scenario where not all agents are aware of all possible (agent, mission) pairs.
  

There are $n$ such agents, and each agent
receives a random subset $E_i \subseteq E_w$
chosen uniformly from the family of all such subsets of size
$\alpha n$ for $\alpha>0$.
This then defines a bi-partite graph for the $i$-th agent as: $G_i = (L \cup R, E_i)$.
 
The agents are allowed to communicate via a "connectivity graph" $G_c = (V, E_c)$ where $|V| = n$.
 
The game is as follows:
1. The agents are asked to find a matching that is both "consistent" and "optimal" : i.e. the agents should agree as much as possible on a "global" matching, and that global matching should be as close to the optimum as possible.

2. The agents are allowed to compute locally whatever they want.  

3. Agents need to synchronize their decisions between them within the allowed message budget.  The size of each message is unlimited.

## Communication:
Agents may pass arbitrary messages between themselves according to the following rule: at each round each agent can send one message to each of its neighbors. Agent may not use any other mechanism for passing information.

#The goal: 
Once the message budget reaches 0, or the agents report they are done, the agents are each asked for their matchings, and the solution is rated according to two criteria:
 
1. The discrepancy between agent solutions: the discrepancy is defined as the average Hamming distance between all pairs of agents. The maximal allowed discprepancy is **$0.25  E_w$.**
 
2. The quality of the matching: namely the score of the worst-matching decided by any agent, relative to the optimal matching on the complete "matching graph". 
allowed maximum weight is **$0.9 \cdot optimum$.**
 
 
## Difficulty levels: 
 
**Easy:** message budget =  $n^2$ 
 
**Medium:** message budget = $2n$

**Hard**: TBD

