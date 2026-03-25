# Simon's Algorithm — Quantum Computing Assignment 2

## Secret String

The chosen 5-bit secret string is s = 10110.

## How to Run

Install the required packages:

pip install qiskit qiskit-aer pylatexenc numpy matplotlib

Then open and run the notebooks in order:

1. part1.ipynb — Reference implementation for s = 011 (Part A)
2. part2.ipynb — Full implementation for s = 10110 (Parts B and C)
3. part3.ipynb Part C — Classical post-processing only (no Qiskit needed). Solves U·s = 0 (mod 2) via Gaussian 3.




## Recovered Value of s

After running the 5-bit Simon circuit with 2000 shots and solving the resulting
system of linear equations U·s = 0 (mod 2) using Gaussian elimination over GF(2),
the recovered secret string is:

s = 10110

