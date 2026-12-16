
## Hello 👋
**Neilan Ghosh · Hyderabad, India**   
I enjoy understanding systems from first principles—translating deep mathematics into practical code and hardware experiments.

 ## Work
| Project | Technical Implementation |
| :--- | :--- | 
| **[UOV Post-Quantum Signature Scheme](https://github.com/DocZeros/Cryptography/tree/main/Post-Quantum/UOV)** *(in progress)* | From-scratch C implementation of **Unbalanced Oil and Vinegar (UOV)** multivariate signatures, featuring manual finite-field arithmetic (`GF(q)`) and Gaussian elimination without external crypto libraries. |
| **[ESP32 Timing Side-Channel & Mitigation](https://github.com/DocZeros/Electronics/tree/main/Timing%20Channel)** | Statistically validated a Hamming-weight-driven timing leak in modular exponentiation (Welch's t-test), reverse-engineered the root cause to the ESP32 ROM's `__umoddi3` in **Ghidra**, and eliminated it via **Barrett reduction** and branchless selection — verified with a 0.0-cycle median shift (p = 0.80). |
| **[RSA PKCS#1 v1.5 Bleichenbacher Attack](https://github.com/DocZeros/Cryptography/tree/main/RSA)** | Implementation of classical RSA primitives alongside Bleichenbacher's 1998 adaptive chosen-ciphertext padding oracle attack, built from custom interval-narrowing algorithms. |
| **[Pure Mathematics & Proof Notes](https://github.com/DocZeros/Mathematics)** | Structured LaTeX notes and problem solutions covering **Linear Algebra** (*Axler*) and **Real Analysis** (*Tao & Bartle*) as foundations for cryptology and theoretical ML. |

## Interests
 - **Pure Mathematics -** Linear Algebra, Abstract Algebra, a little bit of Real Analysis. More inclined towards algebra than calculus.
 - **Cybersecurity -** Mostly cryptology (cryptography + cryptanalysis of ciphers), along with Digital forensics, Reverse Engineering 
 - **Theoretical Machine Learning -** The mathematics involved in making computers learn and pick up patterns. I like to understand the mathematics before reaching out for libraries such as PyTorch and Scikit-learn.
 - **Electronics -** Learning how digital circuits are organised and how they are vulnerable.
 - **Game Development -** Making games in engines like Unity, Unreal Engine 5 and maybe Godot. I also like studying game engine architecture.
