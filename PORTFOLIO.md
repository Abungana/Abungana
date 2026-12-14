# Independent AI Engineering Portfolio — 2026

This roadmap describes planned standalone demonstrations. It does not claim that the implementations have been released or benchmarked.

| Project | Planned implementation | Evaluation |
| --- | --- | --- |
| EntityMesh | Python, RapidFuzz, Splink, DuckDB; normalization, blocking, pair scoring, review and clustering | Precision, recall, F1, blocking recall |
| Arabic OCR Studio | Local VLM inference, PDF rendering, Markdown and JSON export | CER, WER, latency |
| Air-Gapped Document AI | Docling, LangExtract, Ollama; source-grounded extraction and HTML review | Extraction F1, grounding accuracy |
| Metadata-Driven ETL | Python, Polars, DuckDB, configurable mappings and validation | Throughput, completeness, traceability |
| Graph Intelligence | Knowledge graphs, embeddings, hybrid retrieval | Recall@K, retrieval latency |
| GeoAI Lab | Public imagery, remote sensing indices and spatial validation | Spatial holdout F1, IoU |
| Temporal Face Matching | Consent-based or synthetic benchmark, embedding similarity and temporal metadata review | FAR, FRR, ROC-AUC |
| Video Intelligence | FFmpeg, OpenCV, keyframes and metadata | Processing FPS, extraction accuracy |
| Audio Intelligence | Timestamp clipping and acoustic classification | Event F1, timestamp accuracy |
| Digital Evidence Toolkit | File hashing, metadata manifests and provenance | Integrity and reproducibility tests |
| Multilingual Data Collection | Generic bilingual XLSForm templates | Validation and usability |
| Local Image Restoration | Baselines and restoration comparisons | PSNR, SSIM, qualitative review |
| LLM Quantization Lab | Research on quantization, self-distillation and mixed precision | Memory, throughput, task accuracy |

## Release checklist

- Independently written implementation and documented interfaces.
- Synthetic or appropriately licensed public examples.
- Dependency and model licence review.
- Installation guide, reproducible environment and tests.
- Measured evaluation results with methodology and limitations.
- Security review for secrets, metadata and sensitive identifiers.
- Publication rights verified before release.

Start with EntityMesh, Arabic OCR Studio, Document AI and metadata-driven ETL. Expand only after validating each implementation. Existing repositories remain separate and unchanged.
