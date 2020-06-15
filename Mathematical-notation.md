**Note: Bear does not have full LaTeX support, it just has enough to display equations and other useful tools.**

**Adding mathematical notation to your page will also make the page heavier as it will import a font and some JS to display the equations.**

Bear has partial support for LaTeX, MathML and Ascii notation to allow for the display of equations.

An equation can be added inline by enclosing the equations with `$` signs:
```
In physics, the mass-energy equivalence is stated by the equation $E=mc^2$, discovered in 1905 by Albert Einstein.
```

An equation can be added on it's own line by using the following syntax:

```
\begin{equation}
E=mc^2
\end{equation}
```

## Example function
```
\begin{equation} \label{eq1}
A = \frac{\pi r^2}{2} \\
 = \frac{1}{2} \pi r^2
\end{equation}
```

or

```
Depending on the value of $x$ the equation $f(x) = \sum_{i=0}^{n} \frac{a_i}{1+x}$ may diverge or converge.
```
