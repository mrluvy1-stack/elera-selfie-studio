# Elera Selfie Studio

Private project for short, close-up selfie comedy videos starring Elera Sophie.

## Creative target
- Vertical 9:16 clips, typically 8–18 seconds.
- Close-up face and shoulders; no full-body framing.
- Casual front-camera feel with subtle handheld movement.
- Natural speech, lip-sync, blinking, small head movements and playful expressions.
- Short jokes ending with a smile or little laugh.

The first joke and performance brief are in [docs/first-video.md](docs/first-video.md).

## Experimental generation engine
The first engine is the official [MeiGen-AI/InfiniteTalk](https://github.com/MeiGen-AI/InfiniteTalk). It supports image-plus-audio video generation and aims to align lips, head movement, posture and facial expressions.

This is a research model, not a phone app. It requires an NVIDIA GPU, large model checkpoints and substantial disk/RAM. Free Colab/Kaggle GPU access is not guaranteed; a free runtime may not have enough resources. The notebook is an experiment, not a promise of a successful free render.

## Run from Android
Open the [Google Colab notebook](https://colab.research.google.com/github/mrluvy1-stack/elera-selfie-studio/blob/main/notebooks/infinitetalk_colab.ipynb), select a compatible GPU runtime if available, and run cells in order. Upload Elera's portrait and WAV voice audio only into the temporary notebook session.

## Privacy
- Keep this repository **Private**.
- Never commit Elera's portrait, voice recordings, generated videos, API keys or personal account data.
- Follow platform synthetic-media disclosure rules. If viewers directly ask whether Elera is AI, answer honestly.

## Status
Initial scaffold. No video has been rendered yet. Next milestone: complete one short test render, then tune framing, audio and expression strength.
