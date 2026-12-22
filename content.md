Initial value problems are a particular class of Ordinary Differential Equation (ODE) problem where the rate of change of one or more variables is specified along with the initial values of those variables at a given point in time.

# Example

In this simple example, we consider a single variable $x$ which we expect to change over time $t$. We can describe the rate of change of $x$ with respect to $t$ using an ODE:

$$
\frac{\text{d}x}{\text{d}t} = x
$$

Without going into details of the solution process, it can be shown that the solution to this ODE is:

$$
x(t) = x(0) e^{t}
$$

where $x(0)$ is the initial value of $x$ at time $t = 0$. This means if we know the initial value of $x$, we can determine its value at any later time $t$.

![A graph showing the analytical solution and tangent lines. The tangent lines have associated right-angled triangles that illustrate the relationship between the slope of the tangent and the changes in the variables. The left triangle corresponds to the tangent at $(t,x)=(0,1)$ and has a gradient of 1 and the right triangle corresponds to the tangent at $(t,x)=(\ln(2),2)$ and has a gradient of 2.](resources/ode-tangent-demo.png)

The figure above plots the solution and visually shows the tangent lines at specific points along the curve. The right-angled triangles illustrate the gradient of the tangent lines, which corresponds to the rate of change of the variable at those points. The left triangle corresponds to the tangent at $(t,x)=(0,1)$ and has a gradient of 1, while the right triangle corresponds to the tangent at $(t,x)=(\ln(2),2)$ and has a gradient of 2.