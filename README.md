<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ata Mohammadi - Federated Learning and Cloud-IoT Security Researcher and Full-Stack Engineer" src="./assets/banner-dark.svg" width="1200" />
</picture>

<p>
  <a href="mailto:mohammadiata81@gmail.com"><img src="https://img.shields.io/badge/Email-mohammadiata81%40gmail.com-0F766E?style=flat-square&labelColor=1E293B" alt="Email mohammadiata81@gmail.com" /></a>
  <a href="https://doi.org/10.5281/zenodo.23089427"><img src="https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.23089427-0F766E?style=flat-square&labelColor=1E293B" alt="Zenodo DOI 10.5281/zenodo.23089427" /></a>
</p>

I am a Computer Engineering researcher at Islamic Azad University, Tabriz, Iran, and a full-stack software engineer. My work covers Byzantine-resilient, credibility-aware federated intrusion detection for Cloud-IoT networks alongside strict-typed web applications in TypeScript, React, and Laravel. Across both tracks, I focus on reproducible pipelines, leakage-free evaluation, multi-seed experimental matrices, statistical validation, and strict static analysis.

## Federated Learning & Cloud-IoT Security Research

Four public research codebases examining how federated intrusion detection systems stay accurate under label-flipping, feature-poisoning, and Byzantine client attacks across benchmarks such as CICIoT2023 and Edge-IIoTset.

| Framework | Mechanism | Stack & Artifacts |
| :--- | :--- | :--- |
| **[TwinCred-FL](https://github.com/iam-ata/TwinCred-FL)** | Digital twin-guided credibility scoring with counterfactual probing and fail-closed aggregation guards (IEEE IoT Journal manuscript codebase) | Python, PyTorch, 1D-CNN |
| **[ProRAG-FL](https://github.com/iam-ata/ProRAG-FL)** | Hyperledger Fabric provenance verification paired with retrieval-augmented threat context and Byzantine-resilient aggregation | Python, PyTorch, Flower, Go, Qdrant, [DOI](https://doi.org/10.5281/zenodo.23089427) |
| **[SemCred-FL](https://github.com/iam-ata/SemCred-FL)** | LLM-guided dual-view credibility aggregation combining frozen offline semantic priors with client-update geometry | Python, Jupyter |
| **[SecureFL](https://github.com/iam-ata/SecureFL)** | Behavioral-consistency scoring, adaptive filtering, and trust-aware aggregation against data poisoning | Python, MIT |

## Web & Systems Engineering

**[Beauty Land (`beautyland`)](https://github.com/iam-ata/beautyland)** is a full-stack e-commerce and CMS monorepo pairing a React 18, strict TypeScript, Tailwind CSS, and Zustand frontend with a strict PHP 8.2+ and Laravel 12 REST API (PHPStan Level 8). It implements pessimistic inventory locking, idempotent checkout, OTP and RBAC authentication, payment gateway circuit breakers, and automated Vercel + Neon PostgreSQL deployment.

**[Edge Pomodoro Timer (`pomodoro-timer`)](https://github.com/iam-ata/pomodoro-timer)** is a minimalist dark-mode Pomodoro timer built with vanilla HTML5, CSS3, and ES6 JavaScript, using a Canvas progress ring for session tracking.

## Technical Stack

| Area | Tools & Technologies |
| :--- | :--- |
| ML & security research | Python, PyTorch, Flower, Jupyter, LaTeX, pytest, Ruff |
| Distributed systems & data | Hyperledger Fabric, Go, Qdrant, MinIO, PostgreSQL, Neon, SQLite, Docker |
| Full-stack web | TypeScript, React, Vite, Tailwind CSS, Zustand, JavaScript, PHP, Laravel, PHPStan, Vercel |

## Engineering Practices

- Reproducible experiments by default, with fixed random seeds, train-only preprocessing, leakage-free splits, and automated verification matrices.
- Fail-closed defensive design built around explicit schema contracts, NaN/Inf rejection, adversarial attack suites, and server-side transactional invariants.
- Strict static guarantees enforced through TypeScript strict mode on the frontend, PHPStan Level 8 with `declare(strict_types=1)` on PHP backends, and Ruff plus pytest across Python research code.

## Contact

I am open to research collaborations on federated learning security, Cloud-IoT intrusion detection, and reproducible ML benchmarks, as well as full-stack software engineering work.

Reach me directly at [mohammadiata81@gmail.com](mailto:mohammadiata81@gmail.com).
