# Disease Diagnosis RAG System

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![OpenSearch](https://img.shields.io/badge/OpenSearch-k--NN%20%2B%20BM25-green.svg)](https://opensearch.org/)
[![Fork](https://img.shields.io/badge/fork-AIVIETNAM--AIO--Lucyna-lightgrey.svg)](https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System)

> **Fork of** [`AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System`](https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System) — maintained by **Nguyễn Văn Thương** (AIO Vietnam 2026, Module 1).
>
> **Disclaimer / Miễn trừ trách nhiệm:** Educational project for symptom prediction — **not a clinical diagnostic tool**. / Dự án học tập dự đoán triệu chứng — **không phải công cụ chẩn đoán lâm sàng**.

**Languages / Ngôn ngữ:** [English](#-english) · [Tiếng Việt](#-tiếng-việt)

---

## 🇬🇧 English

### Overview

An **educational Retrieval-Augmented Generation (RAG)** system for disease symptom prediction, built on the **DDXPlus** dataset (49 diseases, 223 evidences). It follows a *single-source-of-truth* and *zero-hallucination* design: answers are grounded in a curated medical knowledge base, not free-form generation.

### Presentation & technical report

[![Watch the presentation on YouTube](https://img.youtube.com/vi/KHQy3MPnzCc/hqdefault.jpg)](https://youtu.be/KHQy3MPnzCc)

- **Video presentation (Vietnamese):** [youtu.be/KHQy3MPnzCc](https://youtu.be/KHQy3MPnzCc)
- **Technical report (Vietnamese only):** [`report/main.pdf`](./report/main.pdf) in this repository, or view on [Google Drive](https://drive.google.com/file/d/1p0jAA0T1GlSxZ8MrS3sgtJWk9zcHF1jE/view?usp=sharing).

### About this fork

This is a **personal fork** of the team repository, kept for portfolio and continued study. The upstream repository remains the source of truth for team collaboration.

**My contributions (Phase 1) — Nguyễn Văn Thương:**

- Medical review of all **49 diseases**; **ICD-10** normalization and audit (`scripts/build_icd10_reference.py`, `data/kb/icd10_audit.*`).
- Designed and ran the **pure-Python offline evaluation harness** (EXP-01 / EXP-02, n = 132,448).
- **PR #6** (regenerate the knowledge base) and **PR #8** (evaluation harness).
- **Report Integrator** — consolidation and editing of the Phase 1 report.

> To keep provenance intact, this fork preserves the `forked from` link. Because GitHub does not compute the Contributors graph for forks, the full team is credited in [Team & contributions](#team--contributions-credit) below.

### Architecture & tech stack

| Layer | Choice |
|-------|--------|
| Retrieval | BM25, k-NN (dense), **hybrid + RRF** |
| Reranking | cross-encoder `bge-reranker-base` |
| Index / store | **OpenSearch** |
| Language / tooling | **Python 3.10+**, `uv` |
| Dataset | **DDXPlus** (49 diseases, 223 evidences) |

### Current status

Retrieval (BM25, k-NN, hybrid + RRF), cross-encoder reranking (`bge-reranker-base`), and batch ingestion are implemented with unit tests in `tests/rag/`. **LLM generation and the HTTP API are still TODO.** See the [roadmap](./docs/onboarding/roadmap-and-refactors.md) for full MVP status.

### Quick start

```bash
uv sync
cp .env.example .env   # configure OPENSEARCH_* credentials
uv run python -m src.migrations.init_db upgrade
uv run python -m src.migrations.migrate_ddxplus_index upgrade
```

See [Getting started](./docs/onboarding/getting-started.md) for detailed setup and verification. End-to-end demo: [`notebooks/walkthrough.ipynb`](./notebooks/walkthrough.ipynb) (ingest → retrieve → rerank).

### Testing (before commit)

```bash
uv sync --extra dev      # install dev deps (incl. pytest), once
uv run pytest            # full suite
uv run pytest tests/rag  # RAG service tests only
uv run pre-commit run --all-files   # lint, format, lockfile check
```

Tests use mocked OpenSearch and embedding services — no `.env` or live cluster required.

### Documentation

| # | Document | What you will learn |
|---|----------|---------------------|
| 1 | [Getting started](./docs/onboarding/getting-started.md) | Prerequisites, setup, first commands |
| 2 | [Project structure](./docs/onboarding/project-structure.md) | Folders, modules, layer responsibilities |
| 3 | [Development philosophy](./docs/onboarding/development-philosophy.md) | Conventions, patterns, code style |
| 4 | [Roadmap and refactors](./docs/onboarding/roadmap-and-refactors.md) | MVP status, planned work |

### Keeping this fork in sync

```bash
git remote add upstream https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System.git
git fetch upstream
git checkout dev
git merge upstream/dev      # or: git rebase upstream/dev
git push origin dev
```

### Report collaboration workflow (multi-author LaTeX)

The Phase 1 technical report is authored collaboratively with a **modular LaTeX** setup, so several people can write in parallel with minimal merge conflicts:

- **One section per file.** The report is split into `report/sections/secNN_*.tex` (e.g. `sec10_loihanche.tex`). `main.tex` assembles them via `\input{...}`; each author edits only their own section file.
- **Shared, decoupled resources.** References live in a single shared `references.bib` (loaded with `\addbibresource`, IEEE numeric style). The document class (`*.cls`) is fixed — **do not edit it**.
- **Automated build (CI).** A GitHub Actions workflow, [`.github/workflows/latex.yml`](./.github/workflows/latex.yml), compiles `main.tex` with **XeLaTeX** on every push / pull request and outputs `report/main.pdf` as a build artifact — no local LaTeX toolchain required.
- **Git conventions.** Conventional Commits; one branch per work stream; squash-and-merge into `dev`.

This mirrors how research groups manage multi-author papers: small, ownable units + automated, reproducible PDF builds.

### Team & contributions (CRediT)

Contributions recorded per the **CRediT** taxonomy, based on verifiable evidence (Git history PR #1–#14, Notion logs, meeting minutes). Scope: **Phase 1**.

| Member | Role | Key contributions |
|--------|------|-------------------|
| **Nguyễn Văn Thương** | AI Engineer (Model) / Team Manager | Medical review of 49 diseases; ICD-10 normalization & audit; offline eval harness (EXP-01/02, n=132,448); PR #6, #8; **Report Integrator** |
| **Nguyễn Minh Tú** | AI Engineer (Pipeline) | RAG pipeline; OpenSearch ingest & indexing (PR #9, #12); cross-encoder reranker (PR #10); full live OpenSearch eval (n=132,448) |
| **Nguyễn Thị Diễm Hương** | QA / Reviewer | QA metrics (Tier-1.5 ICD-10 Hit@1, MSR, NDCG@5, bootstrap CI); ablation; full-report QA & proofreading |
| **Vương Đình Minh Trí** | Tech Leader | Architecture & DevOps; OpenSearch ingest mapping; tech-lead PR reviews |
| **Hoàng Phước Nguyên** | AI Engineer (Data) | Knowledge base v1 (49 disease cards, ICD-10 IDs, severity 1–5); shared symptom-normalization function; eval-set de-duplication |

### Citation

If you use this software or refer to the Phase 1 study, please cite all five **Team Med_Pharm_Bio_Nexus** contributors (see [`CITATION.cff`](./CITATION.cff) and [`TEAM.md`](./TEAM.md)) and acknowledge the upstream repository [`AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System`](https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System):

```bibtex
@software{nguyen2026ddxrag,
  author  = {Nguyen, Van Thuong and Nguyen, Minh Tu and Nguyen, Thi Diem Huong and Vuong, Dinh Minh Tri and Hoang, Phuoc Nguyen},
  title   = {Disease Diagnosis RAG System: Evidence-Grounded Symptom Retrieval on DDXPlus},
  version = {0.1.0},
  year    = {2026},
  month   = jul,
  url     = {https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System},
  note    = {AIO Vietnam 2026, Team Med\_Pharm\_Bio\_Nexus (Phase 1); personal fork at https://github.com/AIVIETNAM-AIO-ThuongNguyen/Disease-Diagnosis-RAG-System}
}
```

---

## 🇻🇳 Tiếng Việt

### Tổng quan

Hệ thống **RAG (Retrieval-Augmented Generation) phục vụ học tập**, dự đoán bệnh từ triệu chứng, xây dựng trên bộ dữ liệu **DDXPlus** (49 bệnh, 223 bằng chứng triệu chứng). Thiết kế theo nguyên tắc *một nguồn sự thật duy nhất* và *không ảo giác*: câu trả lời bám vào kho tri thức y khoa đã được kiểm chứng, không sinh tự do.

### Video trình bày & Báo cáo kỹ thuật

[![Xem video trình bày trên YouTube](https://img.youtube.com/vi/KHQy3MPnzCc/hqdefault.jpg)](https://youtu.be/KHQy3MPnzCc)

- **Video trình bày (tiếng Việt):** [youtu.be/KHQy3MPnzCc](https://youtu.be/KHQy3MPnzCc)
- **Báo cáo kỹ thuật (chỉ có tiếng Việt):** [`report/main.pdf`](./report/main.pdf) trong repo, hoặc xem trên [Google Drive](https://drive.google.com/file/d/1p0jAA0T1GlSxZ8MrS3sgtJWk9zcHF1jE/view?usp=sharing).

### Về bản fork này

Đây là **bản fork cá nhân** từ repo của nhóm, dùng cho mục đích hồ sơ (portfolio) và tiếp tục học. Repo gốc (upstream) vẫn là nguồn sự thật cho cộng tác nhóm.

**Đóng góp của tôi (Phase 1) — Nguyễn Văn Thương:**

- Rà soát y khoa toàn bộ **49 bệnh**; chuẩn hoá và audit **ICD-10** (`scripts/build_icd10_reference.py`, `data/kb/icd10_audit.*`).
- Thiết kế và chạy **harness đánh giá offline bằng Python thuần** (EXP-01/EXP-02, n = 132.448).
- **PR #6** (dựng lại knowledge base) và **PR #8** (eval harness).
- **Report Integrator** — tổng hợp và biên tập báo cáo Phase 1.

> Để giữ nguồn gốc minh bạch, bản fork giữ liên kết `forked from`. Vì GitHub không tính biểu đồ Contributors cho fork, toàn bộ đội ngũ được ghi nhận ở mục [Đội ngũ & đóng góp](#đội-ngũ--đóng-góp-credit) bên dưới.

### Kiến trúc & công nghệ

| Tầng | Lựa chọn |
|------|----------|
| Truy hồi (Retrieval) | BM25, k-NN (dense), **hybrid + RRF** |
| Xếp hạng lại (Rerank) | cross-encoder `bge-reranker-base` |
| Index / lưu trữ | **OpenSearch** |
| Ngôn ngữ / công cụ | **Python 3.10+**, `uv` |
| Dữ liệu | **DDXPlus** (49 bệnh, 223 bằng chứng) |

### Trạng thái hiện tại

Đã hoàn thiện: truy hồi (BM25, k-NN, hybrid + RRF), rerank cross-encoder (`bge-reranker-base`), ingest theo lô — kèm unit test trong `tests/rag/`. **Sinh câu trả lời bằng LLM và HTTP API vẫn đang TODO.** Xem [roadmap](./docs/onboarding/roadmap-and-refactors.md) để biết trạng thái MVP đầy đủ.

### Bắt đầu nhanh

```bash
uv sync
cp .env.example .env   # cấu hình thông tin OPENSEARCH_*
uv run python -m src.migrations.init_db upgrade
uv run python -m src.migrations.migrate_ddxplus_index upgrade
```

Xem [Getting started](./docs/onboarding/getting-started.md) để cài đặt & kiểm tra chi tiết. Demo đầu-cuối: [`notebooks/walkthrough.ipynb`](./notebooks/walkthrough.ipynb) (ingest → retrieve → rerank).

### Kiểm thử (trước khi commit)

```bash
uv sync --extra dev      # cài dev deps (gồm pytest), chạy 1 lần
uv run pytest            # chạy toàn bộ test
uv run pytest tests/rag  # chỉ test RAG service
uv run pre-commit run --all-files   # lint, format, kiểm lockfile
```

Test dùng OpenSearch và embedding **giả lập (mock)** — không cần `.env` hay cluster thật.

### Tài liệu

| # | Tài liệu | Nội dung |
|---|----------|----------|
| 1 | [Getting started](./docs/onboarding/getting-started.md) | Yêu cầu, cài đặt, lệnh đầu tiên |
| 2 | [Project structure](./docs/onboarding/project-structure.md) | Thư mục, module, trách nhiệm từng tầng |
| 3 | [Development philosophy](./docs/onboarding/development-philosophy.md) | Quy ước, mẫu thiết kế, code style |
| 4 | [Roadmap and refactors](./docs/onboarding/roadmap-and-refactors.md) | Trạng thái MVP, việc kế hoạch |

### Đồng bộ bản fork với repo gốc

```bash
git remote add upstream https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System.git
git fetch upstream
git checkout dev
git merge upstream/dev      # hoặc: git rebase upstream/dev
git push origin dev
```

### Quy trình viết báo cáo theo nhóm (LaTeX đa tác giả)

Báo cáo kỹ thuật Phase 1 được viết chung theo mô hình **LaTeX module hoá**, để nhiều người cùng viết song song mà hạn chế xung đột merge:

- **Mỗi mục một file.** Báo cáo chia thành `report/sections/secNN_*.tex` (ví dụ `sec10_loihanche.tex`). File `main.tex` ghép lại bằng `\input{...}`; mỗi người chỉ sửa file mục của mình.
- **Tài nguyên dùng chung, tách rời.** Trích dẫn nằm trong một `references.bib` chung (nạp bằng `\addbibresource`, chuẩn IEEE numeric). File lớp tài liệu (`*.cls`) cố định — **không chỉnh sửa**.
- **Tự động build (CI).** Workflow GitHub Actions [`.github/workflows/latex.yml`](./.github/workflows/latex.yml) biên dịch `main.tex` bằng **XeLaTeX** mỗi lần push / pull request và xuất ra `report/main.pdf` — không cần cài LaTeX trên máy.
- **Quy ước Git.** Conventional Commits; mỗi luồng công việc một nhánh; squash-and-merge vào `dev`.

Cách làm này giống quy trình viết paper đa tác giả của các nhóm nghiên cứu: chia nhỏ đơn vị có chủ sở hữu + build PDF tự động, tái lập được.

### Đội ngũ & đóng góp (CRediT)

Ghi nhận đóng góp theo chuẩn **CRediT**, dựa trên bằng chứng kiểm chứng được (lịch sử Git PR #1–#14, nhật ký Notion, biên bản họp). Phạm vi: **Phase 1**.

| Thành viên | Vai trò | Đóng góp chính |
|-----------|---------|----------------|
| **Nguyễn Văn Thương** | AI Engineer (Model) / Quản lý nhóm | Rà soát y khoa 49 bệnh; chuẩn hoá & audit ICD-10; harness đánh giá offline (EXP-01/02, n=132.448); PR #6, #8; **Report Integrator** |
| **Nguyễn Minh Tú** | AI Engineer (Pipeline) | Pipeline RAG; ingest & index OpenSearch (PR #9, #12); reranker cross-encoder (PR #10); chạy eval live OpenSearch đầy đủ (n=132.448) |
| **Nguyễn Thị Diễm Hương** | QA / Reviewer | Chỉ số QA (Tier-1.5 ICD-10 Hit@1, MSR, NDCG@5, bootstrap CI); ablation; QA & hiệu đính toàn báo cáo |
| **Vương Đình Minh Trí** | Tech Leader | Kiến trúc & DevOps; mapping ingest OpenSearch; review PR ở vai trò tech-lead |
| **Hoàng Phước Nguyên** | AI Engineer (Data) | Knowledge base v1 (49 thẻ bệnh, ID theo ICD-10, severity 1–5); hàm chuẩn hoá triệu chứng dùng chung; khử trùng eval set |

### Trích dẫn

Nếu sử dụng mã nguồn hoặc tham khảo nghiên cứu Phase 1, vui lòng trích dẫn đầy đủ cả 5 thành viên **Nhóm Med_Pharm_Bio_Nexus** theo chuẩn CRediT tại [`CITATION.cff`](./CITATION.cff) (chi tiết đóng góp trong [`TEAM.md`](./TEAM.md)) và ghi nhận nguồn repo gốc [`AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System`](https://github.com/AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System). Mẫu BibTeX chuẩn đa tác giả nằm ở mục [Citation](#citation) phía trên hoặc có thể xuất trực tiếp từ [`CITATION.cff`](./CITATION.cff) qua nút **Cite this repository** trên GitHub.

---

<sub>Forked from AIVIETNAM-AIO-Lucyna/Disease-Diagnosis-RAG-System · AIO Vietnam 2026 · Module 1 · Nhóm Med_Pharm_Bio_Nexus</sub>
