# ModelScope

A responsive AI model directory with live catalog data, provider/search filters, context and price sorting, category tags, and side-by-side comparison.

## Data source
The site fetches the public OpenRouter model catalog from https://openrouter.ai/api/v1/models and refreshes every 15 minutes.

## Methodology
- Model IDs, names, descriptions, context lengths, modalities, and token prices come from the API.
- Category tags are heuristic labels inferred from model names and metadata, not benchmark scores.
- This initial version intentionally does not fabricate capability rankings. Published, comparable benchmark sources can be integrated in a later iteration.

## Run locally
Open index.html in a browser or serve this directory with any static web server.

## Deploy
This is a static site and can be deployed on Vercel with no build command and the repository root as the output directory.
