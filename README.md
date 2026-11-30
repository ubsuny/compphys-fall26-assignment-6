---
geometry:
- margin=1.25in
mainfont: Palatino
header-includes: 
- \usepackage[document]{ragged2e}
---

# Assignment 6

### Instructions
- PHY410: Do problems 1a–d.
- PHY505: Do all parts, including the PHY505-only part 1e.

Accept the assignment from github classroom: <https://classroom50.org/ubsuny/compphys-fall26/assignments/assignment-6/accept>. This will create a new repository for you on github, titled something like `compphys-assignment6-username`.
You should submit your code through github classroom, and your writeup through UBLearns. If you prefer, you can do your writeup "in-line" in your notebooks (using Markdown cells), convert the notebook to HTML/PDF/etc., and upload the converted notebooks.


\newpage

## Problem 1: dipole in a box
*50 points (+10 points PHY505)*

**PHY410: do 1a-1d; skip 1e**

**PHY505: do full problem**

Do your work in `Problem1/Problem1.ipynb`. This problem builds on the in-class notebooks `CompPhys/PDEs/poisson.ipynb` and `CompPhys/PDEs/poisson_vectorized.ipynb`; the code you need from them has been copied into the starter notebook.

We solve Poisson's equation in two dimensions,

$$
\nabla^2 V = -\rho ,
$$

in units where $\epsilon_0 = 1$, inside a grounded square metal box of side 1 ($V = 0$ on all four walls). As in class, the grid has $L$ interior points per side, arrays have shape $(L+2, L+2)$, the spacing is $h = 1/(L+1)$, and `V[i, j]` is $V(x_i, y_j)$ with $x_i = ih$, $y_j = jh$. A point charge $q$ on grid point $(i, j)$ is represented by a charge density $\rho_{ij} = q/h^2$ on that one cell.

The source is an electric dipole at the center of the box, parallel to the $x$ axis: a charge $+q$ at $(0.75, 0.5)$ and a charge $-q$ at $(0.25, 0.5)$, with $q = 10$ (so the dipole length is $d = 0.5$). Unless stated otherwise, use $L = 63$, for which both charges sit exactly on grid points.

### Problem 1a
*15 points*

**Write a function that returns the charge density $\rho$ for the dipole.** Then **compute the potential with the vectorized Jacobi method**, using the provided `relax()` function (which takes care of the stopping criterion; see the starter notebook), and **plot $V(x, y)$** (e.g. with `imshow` and `contour`).

### Problem 1b
*15 points*

Compare with the potential of the same two charges in free space, i.e., the simple analytical formula for a 2D dipole with no box imposing boundary conditions. Since our world here is two-dimensional, we use 2D electrostatics. Gauss's law in 2D (with $\epsilon_0 = 1$) says the flux of $\vec{E}$ through a circle of radius $r$ around a point charge equals the charge, $2\pi r\,E = q$, so

$$
E(r) = \frac{q}{2\pi r}, \qquad V(r) = -\frac{q}{2\pi}\ln r + \text{const.}
$$

For the dipole, the constants cancel, and the free-space potential is

$$
V_{\rm free}(x, y) = \frac{q}{2\pi} \ln \frac{r_-}{r_+},
$$

where $r_\pm$ is the distance from $(x, y)$ to the charge $\pm q$. Only evaluate the free-space solution inside the same box, even though it extends to infinity. **Compute $V_{\rm free}$ on the grid** (again, no PDE solver necessary here; just use the formula directly).

**Plot the free-space potential, and the difference (or ratio, if that's clearer) between the box and free-space solutions. Explain where the two agree, where they differ, and why.**

### Problem 1c
*5 points*

**Solve the same problem with successive over-relaxation (SOR)**, using the provided `relax()` function with `method="SOR"`. The optimal over-relaxation parameter, $\omega = 2/\left(1+\sin\frac{\pi}{L+1}\right)$, is already set inside `relax()`.

**Compare with your Jacobi result from (a): report the number of iterations and the time for each method, and the maximum difference between the two solutions.** 

**Briefly explain why SOR needs fewer iterations.**


### Problem 1d
*15 points*

Using your solution from (a), **compute the electric field $\vec{E} = -\nabla V$ with `np.gradient`**. (Watch the axis order: with our `V[i, j]` convention, axis 0 is $x$ and axis 1 is $y$.) **Plot the field with `plt.quiver`, on top of the potential from (a).** Use only every few grid points for the arrows, so the plot is readable. The field is very large near the charges; one option is to plot the direction of $\vec{E}$ with arrows of equal length, and show the magnitude with color.

**Describe the field. What direction does $\vec{E}$ point at the walls of the box, and why?**

### Problem 1e (PHY505 only)
*10 points*

Verify Gauss's law numerically. In two dimensions, the flux of $\vec{E}$ out through a closed curve equals the enclosed charge (with $\epsilon_0 = 1$):

$$
\oint \vec{E} \cdot \hat{n}\, d\ell = q_{\rm enclosed} .
$$

**Write a function that computes the outward flux through a square contour** along grid lines, using your field from (d) and `np.trapezoid` along each of the four sides. **Compute the flux through:**

1. squares of several different sizes centered on the $+q$ charge,
2. a rectangle enclosing both charges,
3. a square that encloses neither charge.

**Compare with the expected enclosed charge in each case. Comment on how accurately Gauss's law holds, and whether it depends on the size of the contour.**
