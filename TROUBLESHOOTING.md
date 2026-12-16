# Troubleshooting

Common problems when installing or running InterviewAI, and how to fix them. Start with the README's installation steps; this page covers the failures people hit most often.

## macOS says the app is damaged or cannot be opened

InterviewAI is distributed unsigned, so macOS Gatekeeper may refuse it on first launch. Right-click (or Control-click) the app, choose **Open**, and confirm. Do not move the app into a different folder to work around this; the right-click Open step is the supported fix.

## The app has no microphone or screen-recording permission

InterviewAI needs microphone, speech-recognition and screen-recording permissions to capture and transcribe the interview. If a feature silently does nothing, open **System Settings > Privacy & Security** and check that InterviewAI is enabled under Microphone, Speech Recognition and Screen Recording. After granting a permission, quit and reopen the app.

## Ollama is not reachable, or a model is missing

InterviewAI talks to a local Ollama server. Check that Ollama is running, then run `ollama list` to see which models are installed. If a model is missing, pull it first — for example, `ollama pull qwen3:8b` for the default local model, or the model you chose in Settings. The **Test Connection** button in Settings is the fastest way to confirm the app can reach Ollama.

## The deep model is missing

If you selected a deep model such as `qwen3:32b` and it is not installed, InterviewAI falls back to the standard model and shows a warning. That is intentional: the interview should not fail because an optional larger model is absent. Pull the deep model with Ollama if you want it, or choose a model that is already installed.

## Transcription is empty or wrong

Check the audio path first:

- Confirm the microphone permission is granted (see above) and the correct input device is selected in System Settings.
- Confirm the interview audio is actually playing through the device InterviewAI is listening to; system audio and microphone input are different sources.
- Try a short test sentence and check whether any transcript appears at all. If nothing appears, the problem is capture, not the language model.

## The app builds, but a test fails

Run the tests from the project root with `swift test`. If a test fails after a dependency change, check `Package.resolved` and re-resolve dependencies before debugging the test itself. The test suite includes unit tests for the core services and end-to-end tests for the capture and analysis pipeline; a failure in the end-to-end tests often points to a missing model or a permission, not to the code under test.

## Still stuck?

Reproduce the problem with the smallest possible setup (one model, one short test interview), note the exact error or the exact step that does nothing, and open an issue with the macOS version, the Ollama version and the model names involved. Do not paste interview transcripts or audio into an issue — they are private by design.
