<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Ata Mohammadi - AI and Security Researcher, Web Developer, and SEO Expert" src="./assets/banner-dark.svg" width="1200" />
</picture>

<p>
  <a href="https://atamohammadi.ir"><img src="https://img.shields.io/badge/Website-atamohammadi.ir-0F766E?style=flat-square&labelColor=1E293B" alt="Website atamohammadi.ir" /></a>
  <a href="mailto:mohammadiata81@gmail.com"><img src="https://img.shields.io/badge/Email-mohammadiata81%40gmail.com-0F766E?style=flat-square&labelColor=1E293B" alt="Email mohammadiata81@gmail.com" /></a>
  <a href="https://rfe.ir"><img src="https://img.shields.io/badge/RFE%20Team-rfe.ir-0F766E?style=flat-square&labelColor=1E293B" alt="RFE Team rfe.ir" /></a>
</p>

I work across two parallel tracks: Computer Engineering research in federated learning and Cloud-IoT security at Islamic Azad University, Tabriz, and full-stack software engineering, WordPress/WooCommerce product development, and technical SEO with [RFE Team](https://rfe.ir). Whether designing Byzantine-resilient intrusion detection frameworks or shipping production web applications and commercial-grade plugins, I focus on clean architecture, strict correctness, and reproducible engineering.

| AI and Security Research | Full-Stack Engineering, Plugins & SEO |
| :--- | :--- |
| Researcher, Islamic Azad University, Tabriz | Full-Stack Web Developer & SEO Expert, [RFE Team](https://rfe.ir) |
| Adversarial-resilient federated intrusion detection for Cloud-IoT | Production web apps, CMS/ERP systems, and WooCommerce plugins |
| Byzantine defenses, digital twins, provenance RAG, and LLM priors | Strict APIs, RTL/bilingual UX, Core Web Vitals, and technical SEO |
| Python, PyTorch, Flower, Hyperledger Fabric, Go, Qdrant, LaTeX | TypeScript, React, Next.js, Laravel, PHP 8.2+, WordPress, PostgreSQL |

## AI and Security Research

Four public research codebases examining how federated intrusion detection systems stay accurate under label-flipping, feature-poisoning, and Byzantine client attacks across benchmarks such as CICIoT2023 and Edge-IIoTset.

| Project | Scope | Stack & Artifacts |
| :--- | :--- | :--- |
| **[TwinCred-FL](https://github.com/iam-ata/TwinCred-FL)** | Digital twin-guided credibility scoring with counterfactual probing and fail-closed aggregation guards (IEEE IoT Journal manuscript codebase) | Python, PyTorch, 1D-CNN |
| **[ProRAG-FL](https://github.com/iam-ata/ProRAG-FL)** | Hyperledger Fabric provenance verification paired with retrieval-augmented threat context and Byzantine-resilient aggregation | Python, PyTorch, Flower, Go, Qdrant, [DOI](https://doi.org/10.5281/zenodo.23089427) |
| **[SemCred-FL](https://github.com/iam-ata/SemCred-FL)** | LLM-guided dual-view credibility aggregation combining frozen offline semantic priors with client-update geometry | Python, Jupyter |
| **[SecureFL](https://github.com/iam-ata/SecureFL)** | Behavioral-consistency scoring, adaptive filtering, and trust-aware aggregation against data poisoning | Python, MIT |

## Full-Stack Platforms & Tools

Production web applications, local studio tools, and bilingual (Persian RTL / English LTR) systems — currently maintained in private repositories alongside client and team delivery at [RFE Team](https://rfe.ir).

| System | Scope | Stack & Status |
| :--- | :--- | :--- |
| **Beauty Land (`v1.0.0`)** | Full-stack e-commerce storefront & CMS with inventory locking, idempotent checkout, RBAC, accounting ledger, and SEO engine | React 18, TypeScript, Laravel 12, PostgreSQL *(Private)* |
| **Visual Engine (`v0.13.0`)** | Local technical-explainer video studio with JSON scene schemas, Remotion preview/render worker, audio ducking, and multi-platform canvas adaptation | Next.js, React 19, Remotion, Prisma, TypeScript *(Private)* |
| **Personal Portfolio & Publication Platform (`v1.1.0`)** | Bilingual editorial platform ([atamohammadi.ir](https://atamohammadi.ir)) with immutable revisions, signed draft previews, automatic 301 redirects, and Three.js motion | Laravel, Filament 5, Tailwind CSS, Three.js *(Private)* |
| **LexiLearn (`v1.0.0`)** | Bilingual English vocabulary platform with FSRS spaced repetition, CEFR diagnostic exams, OpenAI BudgetGuard, and offline PWA support | Laravel, Alpine.js, Tailwind CSS, OpenAI API *(Private)* |
| **ScholarFlow (`v2.0.3`)** | Collaborative bilingual academic-writing prompt workspace with versioned prompt library, autosave, and Word/Markdown/JSON exports | PHP 8, MySQL, Responsive RTL/LTR *(Private)* |
| **ServYar (`v1.1.0`)** | Multi-tenant home-appliance service ERP with WAC spare-parts inventory, invoicing, cheque lifecycle, technician commissions, and field app | Laravel, React 18, TypeScript, Capacitor Android *(Private)* |
| **Python Test Platform (`v0.3.0`)** | Staged local test orchestration platform with SQLite WAL persistence, immutable snapshots, and isolated worker process-tree containment | Python 3.13, React, Vite, TypeScript *(Private)* |
| **[RFE Team](https://rfe.ir) Delivery & Technical SEO** | Agency web architecture, internal project/knowledge-base platforms, crawlability, structured data, Core Web Vitals, and search growth | Laravel, React, PHP, Technical SEO, Schema |

## WordPress & WooCommerce Ecosystem

Lightweight, zero-storefront-overhead plugins engineered for Persian and bilingual WooCommerce stores (HPOS-compatible, strict PHP, automated tests — currently maintained in private repositories).

| Plugin | Scope | Release |
| :--- | :--- | :--- |
| **Hesabino** | Modular double-entry accounting (integer-Rial ledger), in-store POS, multi-warehouse WAC inventory, dual-currency pricing, and Sayad cheque lifecycle | `v2.10.2` *(Private)* |
| **ViraChin** | Bulk SEO & content editor for WooCommerce (Yoast & Rank Math) with staged single-use plans, HTML sanitization, rollback, and CSV schema validation | `v1.0.0-rc8.21` *(Private)* |
| **JetSync Product Attributes** | JetEngine product-repeater CSV sync paired with Publication (Jalali calendar), Category, and Attribute-Row bulk managers | `v2.6.2` *(Private)* |
| **Factorito** | Persian & English WooCommerce PDF invoice generator (mPDF) with 10 templates, custom template validation, and authorized revision downloads | `v1.4.0` *(Private)* |
| **PeykCode** | Lightweight Iranian SMS OTP login & phone enrollment (5 gateways, zero-DB secret storage, WCAG AA Form Template Studio, `< 20 KiB` assets) | `v1.2.0` *(Private)* |

## Technical Stack

| Track | Tools & Technologies |
| :--- | :--- |
| Research & Distributed ML | Python, PyTorch, Flower, Hyperledger Fabric, Go, Qdrant, MinIO, Jupyter, LaTeX, pytest, Ruff, Docker |
| Full-Stack Web & Desktop/Mobile | TypeScript, React, Next.js, Remotion, Vite, Tailwind CSS, Zustand, PHP 8.2+, Laravel 12, Filament, Prisma, PostgreSQL, MySQL, SQLite, Capacitor |
| WordPress, QA & SEO | WooCommerce (HPOS), WordPress REST API, PHPStan (Level 8), PHPUnit, Vitest, Playwright, Technical SEO, Structured Data, Core Web Vitals |

## Engineering Practices

- **Reproducible experiments by default:** Fixed random seeds, train-only preprocessing, leakage-free splits, and hash-verified evaluation manifests.
- **Fail-closed defensive design:** Explicit schema contracts, NaN/Inf rejection, adversarial attack suites, single-use server-verified plans, and transactional invariants.
- **Strict static & runtime guarantees:** TypeScript strict mode, PHPStan Level 8 with `declare(strict_types=1)`, zero-float integer accounting, and automated PHPUnit/Vitest/Playwright suites.
- **Search-first, low-overhead web delivery:** Semantic HTML, crawlable architecture, zero storefront asset bloat on admin plugins, and technical SEO built into the architecture from day one.

## Contact

I am open to full-stack web engineering, WordPress/WooCommerce systems, technical SEO consulting, and research collaborations on federated learning security and Cloud-IoT intrusion detection.

Reach me at [mohammadiata81@gmail.com](mailto:mohammadiata81@gmail.com) or via [atamohammadi.ir](https://atamohammadi.ir).
