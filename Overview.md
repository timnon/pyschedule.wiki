This page lists the basic capabilities of pyschedule and the so-far supported solvers. In a nutshell, the main capabilities are:

- **precedence relations between tasks** (e.g. this one is before this one)
- **alternative resources of tasks** (e.g. this one can be done either by him or her)

pyschedule tries to gain the best of two worlds by supporting classical IP-models as well as Constraint Programming solvers:

- **solvers.pulp.solve :** classical bigM-type IP-formulation build on top of package pulp, works for small models. Use parameter "kind" to select the IP-solver (CBC (default), CPLEX, GLPK). CBC is part of pulp and hence works out of the box
- **solvers.pulp.solve_discrete :** time-indexed IP-formulation, requires a "horizon"-parameter which defines the maximum number of time periods. The specific IP-solver can also be selected via parameter "kind"
- **solvers.ortools.solve :** the open source CP-solver of Google, a little restricted but good to ensure feasibility of larger models. Also requires the "horizon"-parameter
- **solvers.cpoptimizer.solve :** IBM CP Optimizer, requires command "oplrun" to be executable. Runs fast on very large problems
- **solvers.cpoptimizer.solve_docloud** : IBM CP Optimizer hosted in the cloud, you need to provide an "api_key" which you can get at https://developer.ibm.com/docloud/ for a trial

A detailed list of possible constraints:

### Precedences
- Bounds (#BOUND), e.g. `T1 > 3` or `T1 < 5`
- Precedences (#PREC), e.g. `T1 < T2` with offset (#PREC+) e.g. `T1 + 3 < T2`
- Tight Precedences (#TIGHT), e.g. `T1 <= T2` with offset (#TIGHT+) e.g. `T1 + 3 <= T2`
- Conditional Precedences (#COND), e.g. `T1 + 3 << T2` (apply whenever any! resource is shared)

### Resource-Specific Precedences (planned)
- All precedences restricted to a single resource (slow)

### Resources
each task needs at least one resource
- Multiple resources (#MULT), e.g. `T1 += R1, R2`
- Alternative resources (#ALT), e.g. `T1 += R1 | R2`
- Cumulative resources (#CUM), e.g. `R1 = S.Resource('R1',size=3); T1 += 2*R1`
- Capacities (#CAP), e.g. `R1 = S.Resource('R1',capacity=(1,4)); T1 = S.Task('T1',capacity_req=2); T1 += R1` (only one capacity type, default is length)
- Last/First Task on resource (#LAST), e.g. `T1 > R1` or `T1 < R1`

### Task Groups (optional)
- High-Multiplicity type definition of similar tasks for speed (#GROUP)

### Scenario Options
- is_same_resource_precs_lax (default True): if `T1 < T2`, then if possible both are scheduled on the same resource
- is_same_resource_precs_tight (default True): if `T1 <= T2`, then if possible both are scheduled on the same resource


### Solvers
- solvers.pulp.solve: #BOUND, #PREC+, #TIGHT+, #COND, #MULT, #ALT
- solvers.pulp.solve_discrete: #BOUND, #PREC+, #TIGHT+, #COND, #MULT, #ALT, #CUM, #CAP, #GROUP
- solvers.ortools.solve: #BOUND, #PREC, #TIGHT, #COND, #MULT, #ALT, #CUM, #CAP
- solvers.cpoptimizer.solve: #BOUND, #PREC, #TIGHT, #MULT, #ALT
- solvers.cpoptimizer.solve_docloud: #BOUND, #PREC, #TIGHT, #MULT, #ALT


### Heuristics
- listsched.solve
- localsearch.solve





<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>pulp.solve</th>
      <th>pulp.solve_discrete</th>
      <th>ortools.solve</th>
      <th>cpoptimizer.solve</th>
    </tr>
    <tr>
      <th>scenario</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>ZERO</th>
      <td>  True</td>
      <td> True</td>
      <td>  True</td>
      <td> na</td>
    </tr>
    <tr>
      <th>BOUND</th>
      <td>  True</td>
      <td> True</td>
      <td>  True</td>
      <td> na</td>
    </tr>
    <tr>
      <th>PREC</th>
      <td>  True</td>
      <td> True</td>
      <td>  True</td>
      <td> na</td>
    </tr>
    <tr>
      <th>PRECPLUS</th>
      <td>  True</td>
      <td> True</td>
      <td> False</td>
      <td> na</td>
    </tr>
    <tr>
      <th>TIGHT</th>
      <td>  True</td>
      <td> True</td>
      <td>  True</td>
      <td> na</td>
    </tr>
    <tr>
      <th>TIGHTPLUS</th>
      <td>  True</td>
      <td> True</td>
      <td> False</td>
      <td> na</td>
    </tr>
    <tr>
      <th>COND</th>
      <td>  True</td>
      <td> True</td>
      <td> False</td>
      <td> na</td>
    </tr>
    <tr>
      <th>ALT</th>
      <td>  True</td>
      <td> True</td>
      <td>  True</td>
      <td> na</td>
    </tr>
    <tr>
      <th>MULT</th>
      <td>  True</td>
      <td> True</td>
      <td>  True</td>
      <td> na</td>
    </tr>
    <tr>
      <th>CUM</th>
      <td> False</td>
      <td> True</td>
      <td> False</td>
      <td> na</td>
    </tr>
  </tbody>
</table>


