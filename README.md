# Quantum-Safe Firmware

From Shor's attack to post-quantum signed updates. A hands-on tutorial on why RSA breaks against a quantum computer, why lattice-based cryptography holds up, and what the replacement costs on embedded devices.

Built for the Quantum Learn-a-thon, Track 4: Post-Quantum Cryptography.

## What's in the project

| # | Part | What it shows | Link |
|---|------|---------------|------|
| 1 | Interactive RSA demo | How RSA works, and how small keys break by factoring | [Open](https://manual-user-input.netlify.app/) |
| 2 | Why RSA breaks (Kaggle notebook) | Shor's algorithm in Qiskit: factors 15, order r = 4 | [Open](https://www.kaggle.com/code/shubratchati/01-why-it-breaks) |
| 3 | Shor vs. Lattices (web app) | Shortest vector problem, good vs. bad basis, LWE and noise, quiz | [Open](https://qubitslayerspostquantumfirmwareshield.netlify.app) |
| 4 | Post-quantum in practice (Kaggle notebook) | ML-KEM and ML-DSA, size costs, signed-firmware demo | [Open](https://www.kaggle.com/code/shubratchati/03-signed-firmware-demo) |

## Key ideas

- RSA hides a repeating period. Shor's algorithm uses the quantum Fourier transform to find it.
- Lattice problems (LWE, SVP) have no known period to exploit, and no efficient quantum algorithm is known for them. This is not a proof that they are unbreakable.
- ML-KEM (FIPS 203) and ML-DSA (FIPS 204) are the NIST standards built on this idea. Their keys and signatures are much larger than classical ones, which matters on small embedded devices.

## Run it

**Notebooks (Kaggle):** turn Internet on in Settings, then run all cells. The first cell installs the dependencies.

**Web pages:** open `index.html` in a browser. There are no dependencies. Add `?test` to the lattice app URL to run its self-tests in the console.

**Local notebooks (optional):**
```bash
pip install qiskit qiskit-aer pylatexenc kyber-py dilithium-py cryptography matplotlib sympy
```

## Limitations

- Factoring 15 is a demonstration. Breaking RSA-2048 needs a far larger fault-tolerant quantum computer than exists today.
- The post-quantum libraries are pure Python, so we compare sizes, not speed.
- The firmware "device" is a Python function, not a real bootloader.
- Lattice visuals are 2D and 3D intuition aids. Real schemes use hundreds of dimensions.
- The web demos are teaching models, not cryptographic implementations.

## Team

- SHUBRAT SARAT CHETTY: Part 2 (Shor in Qiskit)
- HARIGOVIND B KELAMBETH: Part 3 (lattice app)
- SHUBRAT SARAT CHETTY: Part 4 (post-quantum notebook)
- DIVYAM PUROHIT: Part 1 (RSA demo)


