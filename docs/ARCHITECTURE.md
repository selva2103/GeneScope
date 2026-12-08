# GeneScope Architecture

## Request flow
```mermaid
sequenceDiagram
  participant U as Researcher
  participant W as Web App (UI)
  participant S as Server API routes
  participant D as Public bio databases
  U->>W: Search a gene
  W->>S: Query request
  S->>D: Authenticated, rate-limited fetches
  D-->>S: Raw records
  S-->>W: Normalized, merged results
  W-->>U: Panels: domains, structure, drugs, diseases
```

## Key design decisions
- **Server-side data fetching.** API keys stay on the server and are never exposed to the browser.
- **Rate-limit-aware NCBI client.** A shared fetch helper adds API-key authentication and request pacing to stay within NCBI's usage limits.
- **ID mapping pipeline.** RefSeq protein IDs are mapped to UniProt accessions, which unlock InterPro domains and AlphaFold structures.
- **Modular panels.** Each module (domains, structure, drug targets, diseases) is an independent panel, so new data sources plug in without touching the others.
- **Interactive 3D.** Structures render with the Mol* viewer, using AlphaFold predictions and experimental PDB entries.

## Data sources
| Source | Used for |
|---|---|
| NCBI (Entrez) | Gene and sequence records |
| UniProt | Protein accessions and annotation |
| InterPro | Protein domain annotation |
| AlphaFold DB | Predicted 3D structures |
| RCSB PDB | Experimental 3D structures |
| Open Targets | Disease associations |
| Google Gemini | AI-generated summaries |
