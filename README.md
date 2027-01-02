# Varun Burma

**Computer Science (M.S.) | Entry-level AI & Machine Learning Engineering**

Beaverton, Oregon · [LinkedIn](https://www.linkedin.com/in/varun-burma-051061337)

I am a recent computer science graduate interested in machine learning systems, information retrieval and reliable software. This portfolio brings together projects that explore classification, ranking, API development and reproducible evaluation. I am seeking entry-level opportunities where I can deepen these skills and contribute to practical solutions.

## Featured projects

### [Security knowledge retrieval and triage](https://github.com/varunburma01/security-ai-triage-system)

Classifies fictional security alerts, retrieves relevant runbook entries and routes uncertain cases to manual review. The pipeline combines TF-IDF, logistic regression, FAISS, LangChain and FastAPI.

- **96.875% classification accuracy** and **100% recall@3** on the 160-record synthetic holdout (accuracy reproduced in the latest CI).
- **35/35 full-backend tests** passed in the latest January 2027 CI run.
- [Implementation and limitations](https://github.com/varunburma01/security-ai-triage-system/blob/main/README.md) · [Verified CI evidence](https://github.com/varunburma01/security-ai-triage-system/actions/runs/53201780475)

### [Telemetry classification and model robustness](https://github.com/varunburma01/deep-learning-telemetry-classification)

A PyTorch 1D CNN compares clean signal classification with controlled noise and missing readings. A separate logistic regression benchmark evaluates real UCI office sensor observations.

- **95.33% clean holdout accuracy** (300 synthetic test windows); earlier controlled corruption experiment: 79.0%.
- Separate real-data benchmark: **97.71% and 98.51% accuracy** on two source-provided test sets, with 20,560 observations across all splits.
- [CNN experiment](https://github.com/varunburma01/deep-learning-telemetry-classification/blob/main/README.md) · [Real-data report](https://github.com/varunburma01/deep-learning-telemetry-classification/blob/main/EXTERNAL_BENCHMARK.md) · [Verified benchmark run](https://github.com/varunburma01/deep-learning-telemetry-classification/actions/runs/53168098657)

### [Context-aware job recommendation](https://github.com/varunburma01/job-search-recommendation-engine)

Validates and deduplicates fictional postings, retrieves candidates using TF-IDF and FAISS, and ranks them using job preferences and skill overlap.

- **NDCG@5: 0.960** versus **0.665** for the title-only baseline on 16 authored evaluation profiles.
- **23 automated tests** cover ingestion, ranking and constraints.
- [Ranking method and evidence](https://github.com/varunburma01/job-search-recommendation-engine/blob/main/README.md) · [CI runs](https://github.com/varunburma01/job-search-recommendation-engine/actions/runs/53201835701)

## Additional projects

| Project | What it demonstrates | Recorded evidence |
| --- | --- | --- |
| [Sleep quality prediction](https://github.com/varunburma01/sleep-quality-prediction) | Regression, grouped holdout, baseline evaluation | 7 fixture tests; historical 70.3% lower MAE than median baseline on a small exploratory holdout |
| [Sleep wellness assistant](https://github.com/varunburma01/ai-sleep-wellness-assistant) | Conversation state and provider error handling | 54 mocked software checks + 1 UI test passed |
| [Healthcare workflow simulator](https://github.com/varunburma01/healthcare-ai-workflows) | Confirmation-gated fictional scheduling and policy lookup | 19 software tests passed |
| [Hospital database](https://github.com/varunburma01/hospital-database-management) | Relational schema, constraints, SQL reporting | 7 tables; 15 checks passed |
| [Algorithm runtime analysis](https://github.com/varunburma01/algorithm-runtime-analysis) | C, operation counting, CPU-time benchmarking | 6 validation checks passed |
| [Multimedia portfolio website](https://github.com/varunburma01/multimedia-portfolio-website) | Responsive HTML/CSS and JavaScript interactions | 16 JavaScript tests passed |

## Engineering and reproducibility

Python · SQL · C · JavaScript · scikit-learn · PyTorch · FastAPI · LangChain · FAISS · GitHub Actions · Docker

The repositories include setup instructions, documented experiments, source and tests. All nine executable projects have recorded successful CI runs; eight include validated Docker builds. The January 2027 audit adds edge-case checks, project-specific guides and clearer separation between current and legacy implementations. The latest audit recorded **186 passing checks across nine executable projects**, including 35 new checks. See the [validation ledger](https://github.com/varunburma01/portfolio-project-roadmap/blob/main/VALIDATION.md) for commit-specific evidence and remaining gaps. Metrics are specific to their documented datasets and tests, not production performance. [Architecture overview](https://github.com/varunburma01/portfolio-project-roadmap/blob/main/ARCHITECTURE.md)

## Education

- **Rivier University** — M.S. Computer Science, December 2026
- **CMR College of Engineering & Technology** — B.Tech. Computer Science and Engineering, June 2024

## Project context

These are educational portfolio demonstrations and coursework-inspired reconstructions developed with AI assistance. The linked evidence records software behavior. See the [contribution record](https://github.com/varunburma01/portfolio-project-roadmap/blob/main/CONTRIBUTIONS.md) for my portfolio direction, coursework context, and project-specific reproduction and extension tasks. All eleven repositories are public. The roadmap distinguishes implemented demos from future proposals.
