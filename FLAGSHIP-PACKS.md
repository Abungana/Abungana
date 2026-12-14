# Six flagship AI engineering projects

Independent portfolio starter designs. Baseline code packages have been prepared separately for review before publication. The repositories themselves are not yet published.

| Project | Starter implementation | Local unit tests |
| --- | --- | --- |
| EntityMesh | Arabic/English normalization, candidate blocking, RapidFuzz scoring, explainable review decisions | 3 passed |
| Arabic OCR Studio | PDF/image rendering, local Ollama vision-model adapter, Markdown/JSON export, Streamlit interface | 1 passed (mock inference) |
| Air-Gapped Document AI | Markdown baseline, exact-span validation, optional Docling and LangExtract adapters, HTML review | 3 passed |
| Metadata-Driven ETL | CSV and multi-sheet Excel ingestion, configurable mapping, validation and provenance | 2 passed |
| Graph Intelligence | Directed knowledge graph, lexical retrieval and one-hop relationship expansion | 2 passed |
| LLM Quantization Lab | Synthetic per-row INT4/INT8 quantization, numerical error and theoretical storage comparison | 3 passed |

## Development roadmap

1. Add calibrated probabilistic matching, including Splink, and labelled evaluation to EntityMesh.
2. Benchmark Arabic OCR on approved printed and handwritten samples.
3. Validate local document-model inference and offline model asset provisioning.
4. Expand ETL to multi-table discovery and DuckDB persistence.
5. Extend graph retrieval with embeddings and grounded generation.
6. Extend quantization experiments to approved model weights, real packed formats and QA-LoRA.

The 14 tests cover starter functionality only. Live model inference, production accuracy, air-gapped deployment and GitHub Actions have not been validated. No private data, credentials, model weights or proprietary source code are included in the starter designs.

All implementations should be reviewed for publication rights and dependency licensing before public release.
