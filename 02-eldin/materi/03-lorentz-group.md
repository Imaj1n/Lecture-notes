# The Lorentz Group

The **Lorentz group** is the fundamental symmetry group of special relativity, consisting of all linear coordinate transformations of flat Minkowski spacetime that preserve the spacetime interval (and therefore the speed of light $c$ and the causal structure of spacetime).

------------------------------------------------------------------------

## 1. Definition and Metric Preservation

Consider 4-dimensional Minkowski spacetime $\mathbb{R}^{1,3}$ parameterized by contravariant coordinates $x^\mu = (ct, x, y, z)^T$, equipped with the metric tensor (using the $(+,-,-,-)$ signature convention):

$$\eta_{\mu\nu} = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & -1 & 0 & 0 \\ 0 & 0 & -1 & 0 \\ 0 & 0 & 0 & -1 \end{pmatrix}$$

The invariant squared spacetime interval between two events separated by $dx^\mu$ is:

$$ds^2 = \eta_{\mu\nu} dx^\mu dx^\nu = c^2 dt^2 - dx^2 - dy^2 - dz^2$$

A linear transformation $x'^\mu = \Lambda^\mu_{\ \nu} x^\nu$ leaves $ds^2$ invariant if and only if the $4 \times 4$ real matrix $\Lambda$ satisfies:

$$\eta_{\alpha\beta} \Lambda^\alpha_{\ \mu} \Lambda^\beta_{\ \nu} = \eta_{\mu\nu} \quad \Longleftrightarrow \quad \Lambda^T \eta \Lambda = \eta$$

The set of all real $4 \times 4$ matrices satisfying this condition forms the **full Lorentz group**, denoted $O(1,3)$. It is a 6-dimensional non-compact Lie group.

------------------------------------------------------------------------

## 2. Topological Structure: The Four Connected Components

Taking the determinant of $\Lambda^T \eta \Lambda = \eta$ yields $(\det \Lambda)^2 = 1$, so $\det \Lambda = \pm 1$. Examining the $(0,0)$ component of the defining relation gives:

$$(\Lambda^0_{\ 0})^2 - \sum_{i=1}^3 (\Lambda^i_{\ 0})^2 = 1 \implies (\Lambda^0_{\ 0})^2 \ge 1$$

Thus, either $\Lambda^0_{\ 0} \ge 1$ or $\Lambda^0_{\ 0} \le -1$. Because $\det \Lambda$ and the sign of $\Lambda^0_{\ 0}$ cannot change continuously, $O(1,3)$ splits into **four disconnected components**:

| Component | $\det \Lambda$ | $\Lambda^0_{\ 0}$ | Discrete Symmetries Included | Subgroup? |
|:--------------|:-------------:|:-------------:|:--------------|:--------------|
| $SO^+(1,3)$ (Proper Orthochronous) | $+1$ | $\ge +1$ | Identity $I$ (continuous rotations & boosts) | **Yes** (Normal subgroup) |
| $SO^-(1,3)$ (Improper Non-orthochronous) | $+1$ | $\le -1$ | Combined $PT$ ($x^\mu \to -x^\mu$) | No |
| $O^+(1,3) \setminus SO^+(1,3)$ (Improper Orthochronous) | $-1$ | $\ge +1$ | Parity $P$: $\text{diag}(1, -1, -1, -1)$ | No |
| $O^-(1,3) \setminus SO^+(1,3)$ (Proper Non-orthochronous) | $-1$ | $\le -1$ | Time reversal $T$: $\text{diag}(-1, 1, 1, 1)$ | No |

- The **restricted Lorentz group** $SO^+(1,3)$ is the connected component containing the identity. Every element of $O(1,3)$ can be obtained by multiplying an element of $SO^+(1,3)$ by $\{I, P, T, PT\}$.

------------------------------------------------------------------------

## 3. The Lorentz Lie Algebra $\mathfrak{so}(1,3)$

To study continuous transformations in $SO^+(1,3)$, consider an infinitesimal transformation near the identity:

$$\Lambda^\mu_{\ \nu} = \delta^\mu_{\ \nu} + \omega^\mu_{\ \nu} + \mathcal{O}(\omega^2)$$

Substituting this into $\eta_{\alpha\beta} \Lambda^\alpha_{\ \mu} \Lambda^\beta_{\ \nu} = \eta_{\mu\nu}$ to first order in $\omega$ requires the lowered tensor $\omega_{\mu\nu} = \eta_{\mu\alpha}\omega^\alpha_{\ \nu}$ to be antisymmetric:

$$\omega_{\mu\nu} = -\omega_{\nu\mu}$$

A $4 \times 4$ antisymmetric matrix has $\frac{4(4-1)}{2} = 6$ independent real parameters: \* **3 spatial rotation angles** $\vec{\theta} = (\theta_1, \theta_2, \theta_3)$, parameterized by $\omega_{ij} = -\epsilon_{ijk}\theta_k$. \* **3 boost rapidities** $\vec{\zeta} = (\zeta_1, \zeta_2, \zeta_3)$, parameterized by $\omega_{0i} = -\omega_{i0} = \zeta_i$, where the rapidity $\zeta$ is related to velocity $v$ via $\tanh\zeta = v/c$.

### Generators and Commutation Relations

In quantum mechanics, unitary representations of $SO^+(1,3)$ on a Hilbert space take the exponential form:

$$U(\Lambda) = \exp\left(-\frac{i}{2\hbar} \omega_{\mu\nu} M^{\mu\nu}\right) = \exp\left(-\frac{i}{\hbar}\left(\vec{\theta}\cdot\vec{J} + \vec{\zeta}\cdot\vec{K}\right)\right)$$

where the six Hermitian (for unitary representations) generators are split into: \* **Angular momentum (rotation) generators:** $J_i = \frac{1}{2}\epsilon_{ijk} M^{jk}$ \* **Boost generators:** $K_i = M^{0i}$

The covariant tensor generators $M^{\mu\nu} = -M^{\nu\mu}$ satisfy the **Lorentz Lie algebra**:

$$[M^{\mu\nu}, M^{\rho\sigma}] = i\hbar \left(\eta^{\nu\rho} M^{\mu\sigma} - \eta^{\mu\rho} M^{\nu\sigma} - \eta^{\nu\sigma} M^{\mu\rho} + \eta^{\mu\sigma} M^{\nu\rho}\right)$$

In terms of $\vec{J}$ and $\vec{K}$, this decomposes into three sets of commutation relations:

$$\begin{aligned}
[J_i, J_j] &= i\hbar \epsilon_{ijk} J_k \\
[J_i, K_j] &= i\hbar \epsilon_{ijk} K_k \\
[K_i, K_j] &= -i\hbar \epsilon_{ijk} J_k
\end{aligned}$$

Notice two crucial physical consequences of these brackets: 1. $[J_i, K_j] = i\hbar \epsilon_{ijk} K_k$ shows that $\vec{K}$ transforms as a 3-vector under spatial rotations. 2. $[K_i, K_j] = -i\hbar \epsilon_{ijk} J_k$ shows that boosts **do not** form a closed subgroup—composing two non-collinear boosts induces a spatial rotation (the origin of **Wigner rotation** and **Thomas precession**).

### Explicit $4 \times 4$ Vector Matrices

In the defining 4-vector representation acting on $x^\mu = (ct, x, y, z)^T$, a pure boost along the $x$-axis with velocity $v$ ($\beta = v/c$, $\gamma = (1 - v^2/c^2)^{-1/2}$, $\cosh\zeta = \gamma$, $\sinh\zeta = \gamma\beta$) is:

$$\Lambda_{\text{boost},x}(\zeta) = \begin{pmatrix} \cosh\zeta & -\sinh\zeta & 0 & 0 \\ -\sinh\zeta & \cosh\zeta & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} \gamma & -\gamma v/c & 0 & 0 \\ -\gamma v/c & \gamma & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix}$$

------------------------------------------------------------------------

## 4. Complexification and the $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ Decomposition

Because $SO^+(1,3)$ is non-compact, it has no non-trivial finite-dimensional unitary representations (physical fields transform under finite-dimensional non-unitary representations, whereas one-particle quantum states transform under infinite-dimensional unitary representations of the Poincaré group).

To classify all finite-dimensional irreducible representations of $\mathfrak{so}(1,3)$, define two complex linear combinations of the generators:

$$A_i = \frac{1}{2}(J_i + i K_i), \qquad B_i = \frac{1}{2}(J_i - i K_i)$$

Using the Lorentz commutation relations, one finds that $\vec{A}$ and $\vec{B}$ completely decouple into two independent $\mathfrak{su}(2)$ angular momentum algebras:

$$[A_i, A_j] = i\hbar \epsilon_{ijk} A_k, \qquad [B_i, B_j] = i\hbar \epsilon_{ijk} B_k, \qquad [A_i, B_j] = 0$$

Over the complex numbers, the Lorentz Lie algebra is isomorphic to the direct sum of two $\mathfrak{su}(2)$ algebras:

$$\mathfrak{so}(1,3)_{\mathbb{C}} \cong \mathfrak{su}(2)_{\mathbb{C}} \oplus \mathfrak{su}(2)_{\mathbb{C}}$$

Consequently, every finite-dimensional irreducible representation of the Lorentz group is uniquely labeled by a pair of half-integers $(j_A, j_B)$ with $j_A, j_B \in \{0, \frac{1}{2}, 1, \frac{3}{2}, \dots\}$, having complex dimension $(2j_A + 1)(2j_B + 1)$. Under a transformation with rotation $\vec{\theta}$ and rapidity $\vec{\zeta}$, a state in $(j_A, j_B)$ transforms as:

$$D^{(j_A, j_B)}(\vec{\theta}, \vec{\zeta}) = \exp\left(-\frac{i}{\hbar} \vec{J}^{(j_A)} \cdot (\vec{\theta} - i\vec{\zeta})\right) \otimes \exp\left(-\frac{i}{\hbar} \vec{J}^{(j_B)} \cdot (\vec{\theta} + i\vec{\zeta})\right)$$

Notice that under parity $P$ ($\vec{J} \to +\vec{J}$, $\vec{K} \to -\vec{K}$), $\vec{A} \leftrightarrow \vec{B}$, which swaps the representations: $(j_A, j_B) \leftrightarrow (j_B, j_A)$.

------------------------------------------------------------------------

## 5. Universal Cover $SL(2,\mathbb{C})$ and Physical Fields

Topologically, $SO^+(1,3) \cong \mathbb{R}^3 \times \mathbb{R}P^3$, which is doubly connected (a $2\pi$ rotation is not contractible to the identity, whereas a $4\pi$ rotation is). Its universal covering group is $SL(2,\mathbb{C})$—the group of $2\times 2$ complex matrices with unit determinant—via a $2$-to-$1$ group homomorphism:

$$SL(2,\mathbb{C}) / \{\pm I_2\} \cong SO^+(1,3)$$

Explicitly, any 4-vector $x^\mu = (ct, x, y, z)$ can be mapped to a $2\times 2$ Hermitian matrix $X = x^\mu \sigma_\mu$ (where $\sigma_\mu = (I_2, \vec{\sigma})$ with Pauli matrices $\vec{\sigma}$):

$$X = \begin{pmatrix} ct + z & x - iy \\ x + iy & ct - z \end{pmatrix}, \qquad \det X = c^2 t^2 - x^2 - y^2 - z^2 = x_\mu x^\mu$$

For any $M \in SL(2,\mathbb{C})$, the transformation $X' = M X M^\dagger$ preserves Hermiticity and $\det X' = \det X$, inducing a unique transformation $\Lambda(M) \in SO^+(1,3)$ with $\Lambda(-M) = \Lambda(M)$.

### Table of Key Physical Representations

| $(j_A, j_B)$ | Dim | Spin Content ($j_A \otimes j_B$) | Mathematical Object & Physical Field |
|:-----------------|:-----------------:|:-----------------:|:-----------------|
| $(0,0)$ | $1$ | $0$ | **Lorentz Scalar**: Higgs boson $\phi(x)$, Klein–Gordon field |
| $(\frac{1}{2}, 0)$ | $2$ | $\frac{1}{2}$ | **Left-handed Weyl spinor** $\psi_L$: transforms via $M \in SL(2,\mathbb{C})$ |
| $(0, \frac{1}{2})$ | $2$ | $\frac{1}{2}$ | **Right-handed Weyl spinor** $\psi_R$: transforms via $(M^\dagger)^{-1}$ |
| $(\frac{1}{2}, 0) \oplus (0, \frac{1}{2})$ | $4$ | $\frac{1}{2} \oplus \frac{1}{2}$ | **Dirac bispinor** $\Psi = \binom{\psi_L}{\psi_R}$: Parity-invariant spin-$\frac{1}{2}$ fermion (electron, quarks). Spin generators are $S^{\mu\nu} = \frac{i\hbar}{4}[\gamma^\mu, \gamma^\nu]$. |
| $(\frac{1}{2}, \frac{1}{2})$ | $4$ | $1 \oplus 0$ | **Four-vector** $V^\mu$: Coordinates $x^\mu$, four-momentum $P^\mu = (E/c, \vec{p})$, gauge potential $A^\mu$ |
| $(1, 0) \oplus (0, 1)$ | $6$ | $1 \oplus 1$ | **Antisymmetric rank-2 tensor** $F^{\mu\nu}$: Electromagnetic field strength tensor ($\vec{E}$ and $\vec{B}$) |
| $(1, 1)$ | $9$ | $2 \oplus 1 \oplus 0$ | **Symmetric traceless rank-2 tensor** $h_{\mu\nu}$: Linearized metric perturbation (graviton) |

------------------------------------------------------------------------

## 6. Connection to the Poincaré Group

In relativistic quantum mechanics and quantum field theory, the full symmetry group of Minkowski spacetime is the **Poincaré group** $ISO^+(1,3) = \mathbb{R}^{1,3} \rtimes SO^+(1,3)$, formed by taking the semi-direct product of spacetime translations (generated by the four-momentum operator $P^\mu$) with the Lorentz group.

Adding $P^\mu$ extends the Lorentz Lie algebra with:

$$[P^\mu, P^\nu] = 0, \qquad [M^{\mu\nu}, P^\rho] = i\hbar \left(\eta^{\nu\rho} P^\mu - \eta^{\mu\rho} P^\nu\right)$$

While $SO^+(1,3)$ alone has two Casimir invariants ($\vec{A}^2$ and $\vec{B}^2$), the Poincaré group has two physical Casimir invariants that classify all elementary particles (**Wigner's classification**): 1. **Mass invariant:** $C_1 = P_\mu P^\mu = m^2 c^2$ 2. **Spin / Helicity invariant:** $C_2 = W_\mu W^\mu = -m^2 c^2 \hbar^2 s(s+1)$ (for $m > 0$), where $W_\mu = -\frac{1}{2}\epsilon_{\mu\nu\rho\sigma} M^{\nu\rho} P^\sigma$ is the **Pauli–Lubanski pseudovector**.