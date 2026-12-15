# Elera Selfie Studio — Cosmos 3 Nano test

A small Android-friendly test workflow for Elera's image-to-video generation using NVIDIA's **hosted Cosmos 3 Nano API**.

## Run the test

1. Open [the Cosmos 3 Nano notebook in Google Colab](https://colab.research.google.com/github/mrluvy1-stack/elera-selfie-studio/blob/cosmos3-nano-api-test/notebooks/cosmos3_nano_api_test.ipynb).
2. Run the cells in order.
3. Upload Elera's portrait when prompted.
4. Paste your NVIDIA API key into the hidden input prompt.
5. Wait for the video, preview it, and download it.

No model weights are downloaded and no GPU runtime is needed. The notebook sends the image and prompt to NVIDIA's hosted endpoint.

## What this test is — and is not

- Uses Cosmos 3 Nano in `image2video` mode.
- Tests silent visual motion: blinking, head movement, shoulders and a small hand gesture.
- Does **not** generate Elera's spoken voice or synchronise her lips to an audio file.
- Does not guarantee influencer-quality human animation; judge the actual output.

See [the test notes](docs/cosmos3-nano-test.md) for the endpoint, settings and limitations.

## Security and privacy

- Never commit API keys, Elera's portrait, voice recordings or generated videos.
- The API key is requested with hidden input at runtime and is not saved by the notebook.
- This repository is currently public. Keep all private assets and credentials out of it.
- Follow platform synthetic-media disclosure rules. If viewers directly ask whether Elera is AI, answer honestly.
