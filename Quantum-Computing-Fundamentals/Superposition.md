
# Superposition
# 1. What is Superposition?
Superposition is the principle that a quantum system can be in a linear combination of basis states.

For one qubit:
\[
|\psi\rangle = \alpha|0\rangle+\beta|1\rangle
\]
where the amplitudes satisfy:
\[
|\alpha|^2+|\beta|^2=1
\]
A measurement in the computational basis returns either 0 or 1, not both at once.
2. Equal Superposition
An important example is:
\[
|+\rangle = \frac{1}{\sqrt{2}}|0\rangle+
\frac{1}{\sqrt{2}}|1\rangle
\]
The measurement probabilities are:
\[
P(0)=\frac{1}{2}, \qquad P(1)=\frac{1}{2}
\]
3. Vector Representation
Using the computational basis vectors:
\[
|+\rangle =
\frac{1}{\sqrt{2}}
\begin{bmatrix}1\\1\end{bmatrix}
\]
This is a direct example of vector addition and scalar multiplication.
4. Creating Superposition with the Hadamard Gate
The Hadamard gate is:
\[
H=\frac{1}{\sqrt{2}}
\begin{bmatrix}1&1\\1&-1\end{bmatrix}
\]
Applying it to \(|0\rangle\):
\[
H|0\rangle =
\frac{1}{\sqrt{2}}
\begin{bmatrix}1&1\\1&-1\end{bmatrix}
\begin{bmatrix}1\\0\end{bmatrix}
=
\frac{1}{\sqrt{2}}
\begin{bmatrix}1\\1\end{bmatrix}
=|+\rangle
\]
Thus, the Hadamard gate transforms \(|0\rangle\) into an equal superposition.
5. Relative Phase and Interference
Consider:
\[
|+\rangle=\frac{|0\rangle+|1\rangle}{\sqrt{2}},
\qquad
|-\rangle=\frac{|0\rangle-|1\rangle}{\sqrt{2}}
\]
Both states give 0 and 1 with equal probability when measured directly in the computational basis. However, they have different relative phases.

Applying the Hadamard gate gives:
\[
H|+\rangle=|0\rangle,
\qquad
H|-\rangle=|1\rangle
\]
This shows that relative phase can affect later measurement outcomes through interference.
Key Takeaways
- Superposition is a linear combination of basis states.
- The coefficients are probability amplitudes.
- Squared amplitude magnitudes determine measurement probabilities.
- Relative phase matters.
- Quantum gates can create and transform superposition states.
Learning Notes
Add NPTEL lecture derivations, examples, and diagrams here.
