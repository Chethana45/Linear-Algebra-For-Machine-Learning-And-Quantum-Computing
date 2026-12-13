
# Qubits
# 1. What is a Qubit?
A qubit (quantum bit) is the basic unit of quantum information.

A classical bit has a value of either 0 or 1. The computational basis states of a qubit are:
\[
|0\rangle = \begin{bmatrix}1\\0\end{bmatrix},
\qquad
|1\rangle = \begin{bmatrix}0\\1\end{bmatrix}
\]
A general pure qubit state is:
\[
|\psi\rangle = \alpha|0\rangle+\beta|1\rangle
\]
where \(|\alpha|^2+|\beta|^2=1\).
2. Classical Bit vs Qubit
Classical Bit	Qubit
Either 0 or 1	Can be in a superposition of basis states
Described by a binary value	Described by probability amplitudes
Uses classical logic operations	Uses quantum gates
Reading returns its value	Measurement returns an outcome probabilistically


A measurement does not reveal both 0 and 1. In the computational basis, it returns one outcome.
3. Computational Basis
The basis states are orthonormal:
\[
\langle 0|0\rangle=1,\quad
\langle 1|1\rangle=1,\quad
\langle 0|1\rangle=0
\]
4. Bloch Sphere
A pure single-qubit state, ignoring global phase, can be written as:
\[
|\psi\rangle =
\cos\left(\frac{\theta}{2}\right)|0\rangle+
e^{i\phi}\sin\left(\frac{\theta}{2}\right)|1\rangle
\]
The angles \(\theta\) and \(\phi\) represent a point on the Bloch sphere, a geometric visualization of pure qubit states.
5. Measurement Example
For:
\[
|\psi\rangle = \frac{\sqrt{3}}{2}|0\rangle+
\frac{1}{2}|1\rangle
\]
the probabilities are:
\[
P(0)=\frac{3}{4}, \qquad P(1)=\frac{1}{4}
\]
6. Multiple Qubits
Two qubits have four computational basis states:
\[
|00\rangle,\ |01\rangle,\ |10\rangle,\ |11\rangle
\]
An n-qubit system has \(2^n\) computational basis states.
Key Takeaways
- A qubit is represented by a normalized vector in a two-dimensional complex vector space.
- Measurement produces a classical result according to probabilities.
- The Bloch sphere visualizes pure single-qubit states.
- The state space dimension grows as \(2^n\) for n qubits.
Learning Notes
Add lecture-specific examples and diagrams here.
