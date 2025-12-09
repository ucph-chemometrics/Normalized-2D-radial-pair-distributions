# Routine for calculating normalized 2D radial pair distributions

The task of calculating the volume of a sphere, limited by two planes perpendicular to its radius, is a significant problem. Let x1 define the intersection point of the first limiting plane and let x2 define the intersection point of the second plane on the axis common to both atoms. Initially, an expression is derived for a sphere circumscribing atom B, which has its centre located at R. For atom A, the same solution applies for R=0.

Using the nomenclature above, and as depicted in Figure 2, the solution is as described in (1) subject to

$$
\left( x_1, x_2, r, R \in \mathbb{R} \mid x_1 < x_2 \wedge \{x_1, x_2\} \in \{R - r, R + r\} \right) 
$$

$$
\begin{align}
V\left(x_1, x_2, r, R\right) & = \pi\int_{x_1}^{x_2}y\left(x,r,R\right)^2dx \\
& = \pi\int_{x_1}^{x_2} r^2-\left(x-R\right)^2 dx \quad \mathbf{(1)} \\
& = \frac{\pi}{3}\left(x_1^3 - x_2^3\right) + \pi R\left(x_2^2 - x_1^2\right) + \pi\left(x_2 - x_1\right)\left(r^2 - R^2 \right)
\end{align}
$$


Given V, the problem simplifies to identify x1 and x2 since r is either rAi, rAo, rBi or rBo and R is zero (0) in the case of atom A. In the numerical simulation it holds that $r_A \ll r_{Ai}$, and a number of seven distinct cases have been identified. Not all are equally important, since some are special cases only rarely used. To simplify the following presentation, we denote by I(Ai,Bi) the position on the axis where the inner sphere of atom A intersects with atom B.


Case I $\left( R - r_{Bi} \le - r_{Ao} \right)$:

$$ V^I = 0 $$

Case II $\left( - r_{Ao} < R - r_{Bi} \le - r_{Ai} \right)$:

$$ V^{II} = V\left(- r_{Ai}, I\left(A_o, B_i\right),r_{Ao},0\right) - V\left(R - r_{Bi}, I\left(A_o, B_i\right), r_{Bi}, R\right) $$

Case III $\left( - r_{Ai} < R - r_{Bi} \le r_{Ai} \right)$:

$$
\begin{align}
V^{III} & = V\left(R - r_{Bo}, I\left(A_o,B_o\right),r_{Bo},R\right) + V\left( I\left(A_o,B_o\right), I\left(A_o,B_i\right), r_{Ao}, 0\right) \\
& \quad - V\left(- r_{Ai}, I\left(A_i, B_i\right), r_{Ai}, 0\right) - V\left( I\left(A_i, B_i\right), I\left(A_o, B_i\right), r_{Bi}, R\right)
\end{align}
$$

Case IV $\left( - r_{Ai} < R - r_{Bo} < R - r_{Bi} \le r_{Ai} \right)$:

$$
\begin{align}
V^{IV} & = V\left( I\left(A_i, B_o\right), I\left(A_o, B_o\right), r_{Bo}, R\right) + V\left( I\left(A_o, B_o\right), I\left(A_o, B_i\right), r_{Ao}, 0\right) \\
& \quad - V\left( I\left(A_i, B_o\right), I\left(A_i, B_i\right), r_{Ai}, 0\right) - V\left( I\left(A_i, B_i\right), I\left(A_o, B_i\right), r_{Bi}, R\right)
\end{align}
$$

Case V $\left( r_{Ai} < R - r_{Bi} < r_{Ao} \right)$:

$$
\begin{align}
V^{V} & = V\left( I\left(A_i, B_o\right), I\left(A_o, B_o\right), r_{Bo}, R\right) + V\left( I\left(A_o,B_o\right), I\left( A_o, B_i\right), r_{Ao}, 0\right) \\
& \quad - V\left( I\left(A_i, B_o\right), r_{Ai}, r_{Ai}, 0\right) - V\left( R - r_{Bi}, I\left(A_o, B_i\right), r_Bi, R\right)
\end{align}
$$

Case VI $\left( r_{Ai} \le R - r_{Bo} < r_{Ao} \right)$:

$$ V^{VI} = V( R - r_{Bo}, I(A_o, B_o), r_{Bo}, R) + V( I(A_o, B_o), r_{Ao},r_{Ao},0) $$

Case VII $\left( r_{Ao} \le R - r_{Bo} \right)$:

$$ V^{VII} = 0 $$

> **Associated paper**
>
>Andersson, C.; Engelsen, S.B. The mean hydration of carbohydrates as studied by normalized two-dimensional radial pair distributions. *Journal of Molecular Graphics and Modelling* 1999, *17* (2), 101-105. DOI: <https://doi.org/10.1016/S1093-3263(99)00022-4>
>
>Please cite our work if you use this tool.