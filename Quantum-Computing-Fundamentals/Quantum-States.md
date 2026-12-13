
# Quantum States
# 1. Definition
A quantum state is a mathematical description of a quantum system. It allows us to calculate the probabilities of possible measurement outcomes.

A general pure state of one qubit is:
\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle
\]
Here, \(\alpha\) and \(\beta\) are complex probability amplitudes.
2. Basis Vectors
The computational basis states are:
\[
|0\rangle = \begin{bmatrix}1\\0\end{bmatrix},
\qquad
|1\rangle = \begin{bmatrix}0\\1\end{bmatrix}
\]
Therefore:
\[
|\psi\rangle = \begin{bmatrix}\alpha\\\beta\end{bmatrix}
\]
3. Normalization
A valid quantum state has total probability equal to one:
\[
|\alpha|^2 + |\beta|^2 = 1
\]
For example:
\[
|\psi\rangle = \frac{1}{\sqrt{3}}|0\rangle +
\sqrt{\frac{2}{3}}|1\rangle
\]
is normalized because \(1/3+2/3=1\).
4. Measurement
When measured in the computational basis:
\[
P(0)=|\alpha|^2, \qquad P(1)=|\beta|^2
\]
For the equal superposition state:
\[
|\psi\rangle = \frac{1}{\sqrt{2}}|0\rangle +
\frac{1}{\sqrt{2}}|1\rangle
\]
both outcomes have probability \(1/2\).

After measurement, the state is projected onto the observed basis state.
5. Global and Relative Phase
Multiplying a state by an overall phase factor \(e^{i\theta}\) does not change its physical pure state. This is called global phase.

A relative phase between amplitudes can affect interference and results measured in other bases.
6. Multi-Qubit States
A general two-qubit state is:
\[
|\psi\rangle = \alpha|00\rangle+\beta|01\rangle+
\gamma|10\rangle+\delta|11\rangle
\]
with:
\[
|\alpha|^2+|\beta|^2+|\gamma|^2+|\delta|^2=1
\]
Key Takeaways
- Quantum states are represented by vectors.
- Amplitudes can be complex numbers.
- Squared amplitude magnitudes give measurement probabilities in a chosen basis.
- States must be normalized.
- Relative phase can affect interference.
- Multi-qubit systems require larger vector spaces.
Learning Notes
Add NPTEL lecture examples and derivations here.
