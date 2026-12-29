<p align="center">
  <img src="assets/terminal_banner.svg" alt="jyotiraditya@csm — Cyber Shadow Matrix Research Terminal" width="100%" />
</p>

<p align="center">
  <em>Verifiable defense. Audited code. Practical security education for schools, colleges, and engineering labs.</em>
</p>

<p align="center">
  <a href="https://orcid.org/0009-0004-2679-378X">
    <img src="https://img.shields.io/badge/ORCID-0009--0004--2679--378X-0f766e?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" />
  </a>
  <a href="https://doi.org/10.5281/zenodo.25459198">
    <img src="https://img.shields.io/badge/Zenodo_Preprint-10.5281%2Fzenodo.25459198-0369a1?style=flat-square&logo=zenodo&logoColor=white" alt="Zenodo Preprint" />
  </a>
  <a href="mailto:cybershadowmatrix@gmail.com">
    <img src="https://img.shields.io/badge/Email-cybershadowmatrix%40gmail.com-0f172a?style=flat-square&logo=gmail&logoColor=22d3ee" alt="Email" />
  </a>
  <a href="https://instagram.com/cybr_detectives">
    <img src="https://img.shields.io/badge/Instagram-@cybr__detectives-1e293b?style=flat-square&logo=instagram&logoColor=e2e8f0" alt="Instagram" />
  </a>
</p>

---

### Research & Preprints

- **Golden-Hour Mule Reconstruction: A Hardened Leakage-Controlled Rolling Graph-Temporal Benchmark and Signed Smart-Freeze Framework for Instant-Payment Fraud** *(non-peer-reviewed preprint)*
  - Zenodo Concept DOI (always resolves to latest): [`https://doi.org/10.5281/zenodo.25459198`](https://doi.org/10.5281/zenodo.25459198)
  - Latest release (`v3.3.2`): [`10.5281/zenodo.25532989`](https://doi.org/10.5281/zenodo.25532989) | Code & reproducibility suite: [`golden-hour-mule-reconstruction`](https://github.com/jyotiradityagaykwad/golden-hour-mule-reconstruction)
  - Focus: strict `< t` temporal evaluation, 10-seed hardened synthetic benchmark, 3-role Smart-Freeze collateral audit, 1.5M-row PaySim & IBM AML slices, and Ed25519-signed RFC 6962 selective-disclosure DFIR exports.

---

### Released Open-Source Tools

| Repository | Version | Scope | Core Stack |
| :--- | :---: | :--- | :--- |
| [**`cipherxray`**](https://github.com/jyotiradityagaykwad/cipherxray) | `v1.0.0` | Local cryptanalysis & Boolean-predicate workbench: spectral/ANF/AI analysis, `u <= 4` subset affine-hull peeling solver, Feistel/S-box DDT/LAT checks & local dark-UI | Python, NumPy, JS |
| [**`ciphervault`**](https://github.com/jyotiradityagaykwad/ciphervault) | `v2.1.0` | Offline hybrid post-quantum file vault (`CVLT2`): `X25519 + ML-KEM-768` (FIPS 203), `Ed25519 + ML-DSA-65` (FIPS 204), `AES-256-GCM`, multi-recipient wrap & tamper-evident audit logs | Python, OpenSSL 3.5+ |
| [**`pq-cbom-scanner`**](https://github.com/jyotiradityagaykwad/pq-cbom-scanner) | `v1.0.0` | Kali-native PQC inventory CLI scanning source/configs, X.509 bundles, OpenSSH public keys & authorized TLS endpoints to CycloneDX 1.6 CBOM & SARIF 2.1.0 | Python, `cryptography` |
| [**`trace-p0`**](https://github.com/jyotiradityagaykwad/trace-p0) | `v1.0.1` | Kali-native Android DFIR CLI reconstructing probable local image lineage (`P0 -> P1 -> P2 -> P3`), evidence-driven roadmaps & Ed25519 RFC 6962 sealed reports | Python, Pillow, NumPy |
| [**`csm-2day-ethical-hacking`**](https://github.com/jyotiradityagaykwad/csm-2day-ethical-hacking) | `v1.0.0` | GitHub Template repo mapped to the 22-topic Cyber Shadow Matrix college workshop, with 3 offline Python labs (`binary_anding`, `subnet_calc`, `hash_checker`) & automated CI | Python, GitHub Actions |
| [**`golden-hour-mule-reconstruction`**](https://github.com/jyotiradityagaykwad/golden-hour-mule-reconstruction) | `v3.3.2` | Instant-payment (UPI-style) fraud benchmark, policy simulator, Streamlit replay dashboard & Merkle verifier | Python, scikit-learn |

```bash
# Quick install (Kali Linux / Linux)
pip install git+https://github.com/jyotiradityagaykwad/pq-cbom-scanner.git
pip install git+https://github.com/jyotiradityagaykwad/trace-p0.git
pip install git+https://github.com/jyotiradityagaykwad/ciphervault.git
```

---

### Selected Workshops & Guest Lectures

Delivered through **Cyber Shadow Matrix** (MSME Registered — `UDYAM-MH-14-0198649`):

- **Sinhgad Institute of Technology (SIT), Lonavala** — 2-Day Ethical Hacking Workshop (SIT S.C.P. Cyber Club)
- **Anand Agricultural University (AAU), Gujarat** — Online Guest Lecture
- **Krishi Vigyan Kendra (KVK), Pal, Jalgaon** — Cybercrime Awareness Lecture
- **SKN Campus, Kusgaon Budruk, Lonavala** — Campus Lecture & Certificate Session
- **J.T. Mahajan Semi English & English Medium Schools** — Cyber Awareness for Teachers & Students

---

### Engineering Standards & Current Focus

- **Engineering discipline:** Automated CI, explicit threat models and honest scope limits, synthetic lab fixtures (zero live victim or customer data), and defensive audit regression tests on every public release.
- **In progress:** Preparing public releases for unified CI security gate (`cryptogate`), 2FA/OTP auditor (`authaudit-2fa`), read-only recovery suite (`heimdall-recover`), main **Cyber Shadow Matrix** website (`csm-web`), and a SOC detection lab (Sigma rules, KQL/Splunk queries, and alert triage write-ups).
- **Technical stack:** Python, Kali Linux, Node.js, JavaScript, Cryptography (PQC / Web Crypto), GitHub Actions, Docker, LaTeX.

---

### Contact & Collaboration

- **Research & Workshops:** `cybershadowmatrix@gmail.com` | `jyotiradityagaykwad@gmail.com`
- **ORCID:** [`0009-0004-2679-378X`](https://orcid.org/0009-0004-2679-378X)
- **Instagram:** `@cybr_detectives` | `@hackacademia`

*All tools, labs, and training material are strictly for authorized security auditing, digital forensics, and lawful educational environments.*
