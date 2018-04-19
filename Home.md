# Sudkou Solver

This is a program made in Python that can solve [Sudokus](https://de.wikipedia.org/wiki/Sudoku). 

I modeled it as a constraint sadisfaction problem as learnt in the "Artificial Intelligence" lecture at [TUM](https://www.tum.de/nc/en/homepage/) (but independent from it).

### Constraint Sadisfaction Problem

<br>
variables = { v_ij | 0 =< i < 9  and 0 =< j < 9 }
<br>
domains = {1,2,3,4,5,6,7,8,9}
<br>
constraints = {< (v_ij), for_all(y): ((0 =< y < 9) and (j != y)) => (v_ij != v_iy) >,
<br>
               < (v_ij), for_all(x): ((0 =< x < 9) and (j != x)) => (v_uj != v_xj) >,
<br>
               < (v_ij, for_all(v_xy): ((floor(x/3) = floor(i/3) and floor(y/3)=floor(j/3) and (x!=i or y!=j)) => v_ij!=v_xy >}