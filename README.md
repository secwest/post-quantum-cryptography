# Post-Quantum Cryptography — ML-KEM & HQC Reference

Overview and reference page for the NIST post-quantum cryptography standards ML-KEM (FIPS 203) and HQC, with links to interactive 3D visualizations of their cryptographic operation stacks.

**🔗 Live:** [https://secwest.github.io/post-quantum-cryptography/](https://secwest.github.io/post-quantum-cryptography/)

---

## NIST Post-Quantum Standards

### 🔐 ML-KEM (FIPS 203)
Module Lattice-Based Key Encapsulation Mechanism — the primary NIST post-quantum KEM standard, derived from CRYSTALS-Kyber. Based on the hardness of Module-LWE over polynomial rings.

→ [Interactive ML-KEM Stack Visualization](https://secwest.github.io/mlkem-stack/)

### 🔐 HQC
Hamming Quasi-Cyclic — NIST's alternate/backup post-quantum KEM, based on the hardness of decoding random quasi-cyclic codes. Provides algorithm diversity against potential lattice cryptanalysis breakthroughs.

→ [Interactive HQC Stack Visualization](https://secwest.github.io/hqc-stack/)

## Related Projects

| Project | Description | Link |
|---------|-------------|------|
| ML-KEM Stack | 3D visualization of ML-KEM cryptographic operations | [Live](https://secwest.github.io/mlkem-stack/) · [Repo](https://github.com/secwest/mlkem-stack) |
| HQC Stack | 3D visualization of HQC cryptographic operations | [Live](https://secwest.github.io/hqc-stack/) · [Repo](https://github.com/secwest/hqc-stack) |

## Tech

Single self-contained HTML file (~27 KB) with inline CSS/JS. No build step, no dependencies.

## Run Locally

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

Or open `index.html` directly in a browser.

## License

[MIT](LICENSE)
