### Precedence Constraints

- Bounds (#BOUND), e.g. `T1 > 3` or `T1 < 5`
- Precedences (#PREC), e.g. `T1 < T2` with offset (#PREC+) e.g. `T1 + 3 < T2`
- Tight Precedences (#TIGHT), e.g. `T1 <= T2` with offset (#TIGHT+) e.g. `T1 + 3 <= T2`
- Conditional Precedences (#COND), e.g. `T1 + 3 << T2` (apply whenever any! resource is shared)

### Resource Constraints

each task needs at least one resource

- Multiple resources (#MULT), e.g. `T1 += R1, R2`
- Alternative resources (#ALT), e.g. `T1 += R1 | R2`
- Cumulative resources (#CUM), e.g. `R1 = S.Resource('R1',size=3); T1 += 2*R1`
- Capacities (#CAP), e.g. `R1 = S.Resource('R1',capacity=(1,4)); T1 = S.Task('T1',capacity_req=2); T1 += R1` (only one capacity type, default is length)
- Last/First Task on resource (#LAST), e.g. `T1 > R1` or `T1 < R1`

### Task Groups (optional)
- High-Multiplicity type definition of similar tasks for speed (#GROUP)

### Resource Combination (planned)
- Build a large resource out of smaller one, e.g. `R = R1 + R2` or `Weekend = Saturday + Sunday`

### Resource-Specific Precedences (planned)
- All precedences restricted to a single resource (slow)

### Scenario Options
- is_same_resource_precs_lax (default True): if `T1 < T2`, then if possible both are scheduled on the same resource
- is_same_resource_precs_tight (default True): if `T1 <= T2`, then if possible both are scheduled on the same resource


### Solvers

- pulp.solve (big-M MIP): #BOUND, #PREC+, #TIGHT+, #COND+, #MULT, #ALT
- pulp.solve_discrete (time-discrete MIP): #BOUND, #PREC+, #TIGHT+, #COND+, #MULT, #ALT, #CUM, #CAP, #GROUP
- ortools.solve: #BOUND, #PREC, #TIGHT, #COND+, #MULT, #ALT, #CUM, #CAP
- cpoptimizer.solve (very beta): #BOUND, #PREC, #TIGHT, #MULT, #ALT

### Heuristics

- listsched.solve
- localsearch.solve


