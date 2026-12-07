# Hekatan Web · Ejemplos

Ejemplos movidos del README anterior (texto original en inglés). Volver a la [portada](../README.md).

## Example: Direct Stiffness Method (Grid Frame)

A complete structural analysis following Paz & Leigh Chapter 5:

```
# Grid Frame Analysis - Example 5.1

> Direct stiffness method for a grid frame structure

## Material Properties

E = 29000          // ksi - Young's modulus
G = 11200          // ksi - Shear modulus
I_x = 100          // in^4 - Moment of inertia
J = 50             // in^4 - Torsional constant
L1 = 20*12         // in - Member 1 length (20 ft)
L2 = 15*12         // in - Member 2 length (15 ft)

## Element Stiffness Matrix

@{eq}
k = [12*EI/L^3,    6*EI/L^2,   0,          -12*EI/L^3,  6*EI/L^2,   0;
     6*EI/L^2,     4*EI/L,     0,          -6*EI/L^2,   2*EI/L,     0;
     0,            0,          GJ/L,       0,           0,          -GJ/L;
     -12*EI/L^3,   -6*EI/L^2,  0,          12*EI/L^3,   -6*EI/L^2,  0;
     6*EI/L^2,     2*EI/L,     0,          -6*EI/L^2,   4*EI/L,     0;
     0,            0,          -GJ/L,      0,           0,          GJ/L]     (5.7)
@{end eq}

## Assembly and Solution

k1 = stiffness_grid(E, I_x, G, J, L1)
k2 = stiffness_grid(E, I_x, G, J, L2)

// Global stiffness matrix (assembled)
K = zeros(9, 9)
// ... assembly code ...

// Apply boundary conditions and solve
F = [0; 0; 0; -20; 0; 0; 0; 0; 0]
u = lsolve(K_reduced, F_reduced)

// Reactions
R = K * u - F
```

---

## Example: Numerical Integration

```
# Gaussian Quadrature vs Riemann Sums

f(x) = sin(x) * exp(-x/10)

// Riemann sum (1000 intervals)
n = 1000
a = 0
b_val = 10*pi
dx = (b_val - a)/n
S_riemann = sum(range(0, n-1), i, f(a + i*dx) * dx)

// Built-in Gauss-Legendre quadrature
S_gauss = integral(f, a, b_val)

'Riemann sum:  S_riemann
'Gauss-Legendre: S_gauss
'Difference: abs(S_riemann - S_gauss)
```

---

## Example: Eigenvalue Analysis

```
# Modal Analysis of a 3-DOF System

> Natural frequencies and mode shapes

m1 = 2             // kg
m2 = 3             // kg
m3 = 1.5           // kg

k1 = 1000          // N/m
k2 = 1500          // N/m
k3 = 800           // N/m

M = diag([m1, m2, m3])
K_stiff = [[k1+k2, -k2, 0]; [-k2, k2+k3, -k3]; [0, -k3, k3]]

// Solve eigenvalue problem: K*phi = omega^2*M*phi
omega2 = eigenvalues(inv(M) * K_stiff)
omega = sqrt(abs(omega2))
f_nat = omega / (2*pi)

'Natural frequencies (Hz):
f_nat
```

---

## Example: Matrix Operations

```
# Linear Algebra

A = [[3, 1, -1]; [2, 4, 1]; [-1, 2, 5]]
b_vec = [4; 1; 1]

// Direct solution
x = lsolve(A, b_vec)
'Solution x:
x

// Verification
check = A * x
'A*x should equal b:
check

// Matrix properties
'Determinant: det(A)
'Trace: trace(A)
'Condition number: norm(A) * norm(inv(A))
```

---

## Example: Statistics & Regression

```
# Data Analysis

x_data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
y_data = [2.1, 3.9, 6.2, 7.8, 10.1, 12.3, 13.9, 16.2, 18.0, 20.1]

// Linear regression
coeffs = linreg(x_data, y_data)
'Slope: coeffs.(1)
'Intercept: coeffs.(2)

// Statistics
'Mean of y: mean(y_data)
'Std dev: std(y_data)
'Median: median(y_data)

// Interpolation
y_interp = interp(x_data, y_data, 5.5)
'Interpolated y at x=5.5: y_interp
```

---

