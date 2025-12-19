# Quadratic Equation Solver in Fortran

## Purpose

The purpose of this application is to take three `real` values, and if the are determined to be valid return the root(s) for the equation:
$$ax^2 + bx + c =0$$

This is another program that came about to assist my son and myself with his mathematics homework.

## Execution

*Should be testing is `a` is 0 to prevent division by zero*

Testing for the discriminant to determine if if there is a real root first:
$$d = b^2 - 4  a  c$$

If it is zero then there is only one real root, negative then there is no real root ie: imaginary numbers.

Completing the routine with:
$$ x1 = -b + \frac{\sqrt{d}}{2a} $$
$$ x2 = -b - \frac{\sqrt{d}}{2a} $$

The program will then display the roots.  If it is successful, it will also generate plot point for gnuplot to a dat file.
