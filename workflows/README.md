# RunPod ComfyUI — Krea 2 workflows

Only store validated workflows for this repository's model family here.

1. Start from the upstream template/documentation linked in the repository README.
2. Open it in the same ComfyUI build as the worker image.
3. Confirm every custom node is installed and every model filename matches `config/models.json`.
4. Run a small test generation.
5. Export with **Workflow → Export (API)**.
6. Save the API-format JSON in this directory with a descriptive name.

Do not add UI-format workflow JSON as if it were directly executable by the RunPod Serverless worker.

## Civitai downloads

Civitai assets are downloaded to the Network Volume using `scripts/download_civitai.py`; do not embed API tokens or downloader nodes with literal credentials in workflow JSON. Keep the API token in the `CIVITAI_API_TOKEN` environment secret.
