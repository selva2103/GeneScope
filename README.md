# 🧬 GeneScope

**Explore Genes, Proteins & Structures. Uncover Drug Targets & Disease Links.**

GeneScope is a bioinformatics research platform that brings everything about a gene into one place, from sequence records to protein domains, 3D structures, drug targets and disease associations, so researchers can stop juggling a dozen databases.

### 🔗 [Try the live app →](https://research-co-pilot-us3x.vercel.app)

> This is a public showcase repository. The source code is private.

---

## ✨ Features

| Module | What it does | Data sources |
|---|---|---|
| **Gene Lookup** | Search any gene and get core records and metadata | NCBI |
| **Protein Domains** | Maps RefSeq proteins to UniProt and shows annotated domains | RefSeq, UniProt, InterPro |
| **Protein Structure** | Predicted and experimental 3D structures in an interactive viewer | AlphaFold DB, RCSB PDB, Mol* |
| **Drug Target Explorer** | Drugs and compounds acting on the gene's products | Public drug–target databases |
| **Disease Associations** | Diseases linked to the gene, with evidence | Open Targets |
| **AI Insights** | AI-assisted summaries of results | Google Gemini |

## 🖼️ Screenshots

| screenshot 2026 12 09 011924 | screenshot 2026 12 09 020220 |
|---|---|
| ![screenshot 2026 12 09 011924](screenshots/screenshot-2026-12-09-011924.png) | ![screenshot 2026 12 09 020220](screenshots/screenshot-2026-12-09-020220.png) |
| **screenshot 2026 12 09 020348** | **screenshot 2026 12 09 020418** |
| ![screenshot 2026 12 09 020348](screenshots/screenshot-2026-12-09-020348.png) | ![screenshot 2026 12 09 020418](screenshots/screenshot-2026-12-09-020418.png) |

## 🏗️ Architecture

See **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** for the full overview.

```mermaid
flowchart LR
  U[Researcher] --> UI[GeneScope Web App]
  UI --> API[Server-side API layer]
  API --> NCBI[(NCBI)]
  API --> UNI[(UniProt / InterPro)]
  API --> STR[(AlphaFold / RCSB PDB)]
  API --> OT[(Open Targets)]
  API --> DRUG[(Drug–target data)]
  API --> AI[Gemini AI]
  STR --> MOL[Mol* 3D Viewer]
  MOL --> UI
```

## 🛠️ Tech Stack

- Next.js
- React
- Vite
- TypeScript
- Tailwind CSS
- Radix UI / shadcn/ui
- TanStack Query
- Express (API server)
- Drizzle ORM
- PostgreSQL
- Zod (validation)
- Mol* (3D structure viewer)
- Framer Motion
- Recharts
- Lucide icons
- pnpm workspaces (monorepo)
- Vercel (hosting)

## 👤 Author

Built by **[@selva2103](https://github.com/selva2103)**.

## 📄 License

Copyright © 2026 selva2103. All rights reserved. See [LICENSE](LICENSE).
