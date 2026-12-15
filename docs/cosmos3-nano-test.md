# Cosmos 3 Nano image-to-video test

## Hosted API

- Model: NVIDIA Cosmos 3 Nano (16B)
- Mode: `image2video`
- Endpoint: `POST https://ai.api.nvidia.com/v1/cosmos/nvidia/cosmos3-nano`
- Authentication: NVIDIA API key in the `Authorization: Bearer` header
- Input: portrait image plus a text prompt
- Output: MP4 returned as base64 in `b64_video`

The notebook sends the image as a base64 data URI in `input_reference`. The key is collected with `getpass`; it is not stored in the repository.

## Initial test settings

- Resolution: `480_9_16`
- Frames: 49 (about 2 seconds at 24 fps)
- Inference steps: 35
- FPS: 24

This is deliberately a short first render to check face consistency and motion before spending more API usage on longer clips. NVIDIA documents 480p vertical output and a frame range that includes this test length.

## Prompt goal

Preserve Elera's identity and original appearance while generating natural blinking, gentle head turns, subtle shoulder motion and one small hand gesture in a continuous selfie-style shot.

## Limitations

Cosmos 3 Nano is a general physical-world foundation model, not a specialised human-avatar product. The test may produce identity drift, unnatural gestures, or background warping. NVIDIA's hosted model card documents image-to-video, but this notebook does not send voice audio and does not perform lip-sync.

NVIDIA states that generated videos carry SynthID watermarking. Hosted trial access, rate limits, latency and usage terms are controlled by NVIDIA and may change. Check the model's [official model card](https://build.nvidia.com/nvidia/cosmos3-nano/modelcard) before running.

## Do not commit private assets

Keep Elera's source portrait, audio, API key and generated MP4 files out of Git. They are ignored by `.gitignore`.
