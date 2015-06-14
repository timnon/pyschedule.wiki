### Solvers:

- pulp.solve (big-M MIP)
- pulp.solve_discrete (time-discrete MIP)
- ortools.solve
- cpoptimizer.solve (very beta)

### Heuristics:

- listsched.solve
- localsearch.solve

### Precedence Constraints

- Bounds, e.g. T1 > 3 or T1 < 5
- Precedences, e.g. T1 < T2 with offset e.g. e.g. T1 + 3 < T2
- Tight Precedences, e.g. T1 <= T2 with offset e.g. T1 + 3 <= T2
- Conditional Precedences, e.g. T1 << T2 with offset T1 + 3 << T2

### Resource Constraints (each task needs at least one resource)

- Multiple resources, e.g. T1 += R1, R2
- Alternative resources, e.g. T1 += R1 | R2
- Cumulative resources, e.g. R1 = S.Resource('R1',size=3); T1 += 2*R1
- Capacities, e.g. R1 = S.Resource('R1',capacity=(1,4)); T1 = S.Task('T1',capacity_req=2); T1 += R1
- Last/First Task, e.g. T1 > R1 or T1 < R1



## Overview

<table style="width:100%">
  <tr>
    <td>solver</td>
    <td>pulp.solve</td>
    <td>pulp.solve_discrete</td>
    <td>cpoptimizer.solve</td>
    <td>ortools.solve</td>
  </tr>
  <tr>
    <td>precedences</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
  </tr>
  <tr>
  <td>precedences cond</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
    <td>no</td>
  </tr>
  <tr>
  <td>alternative resources</td>
    <td>yes</td>
    <td>yes</td>
    <td>no</td>
    <td>yes</td>
  </tr>
  <tr>
  <td>capacities</td>
    <td>yes</td>
    <td>yes</td>
    <td>no</td>
    <td>yes</td>
  </tr>
</table> 
