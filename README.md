# Open Source Voice AI

[![Open Source](https://img.shields.io/badge/open%20source-100%25-green?style=flat-square)]()
[![Tools](https://img.shields.io/badge/tools-60+-blue?style=flat-square)]()
[![Last Update](https://img.shields.io/github/last-commit/ANVEAI/open-source-voice-ai?style=flat-square&label=Last%20update)](https://github.com/ANVEAI/open-source-voice-ai/commits/main)

> A curated collection of open source voice AI tools, models, and libraries for building speech-enabled applications.

Open source voice AI has exploded with models like Whisper, Piper, and Coqui TTS. This list helps you build production voice applications without vendor lock-in or API costs.

---

## 🎙️ Featured: AnveVoice Open Source

> AnveVoice uses and contributes to open source voice AI.

**Our open source contributions:**
- 🔧 Voice AI SDK for web integration
- 📊 Analytics utilities for conversation data
- 🌐 Multilingual voice model benchmarks

**Explore:** [github.com/ANVEAI](https://github.com/ANVEAI)

---

## Contents

- [Speech Recognition (ASR)](#speech-recognition-asr)
- [Text-to-Speech (TTS)](#text-to-speech-tts)
- [Voice Cloning](#voice-cloning)
- [Wake Word Detection](#wake-word-detection)
- [Voice Activity Detection](#voice-activity-detection)
- [Speaker Recognition](#speaker-recognition)
- [Audio Processing](#audio-processing)
- [End-to-End Voice](#end-to-end-voice)
- [Voice Frameworks](#voice-frameworks)
- [Deployment Tools](#deployment-tools)

---

## Speech Recognition (ASR)

Open source speech-to-text models and tools.

### General Purpose ASR
| Model | Accuracy | Speed | License | Link |
|-------|----------|-------|---------|------|
| **Whisper (OpenAI)** | SOTA | Medium | MIT | [github.com/openai/whisper](https://github.com/openai/whisper) |
| **WhisperX** | SOTA | Fast | BSD | [github.com/m-bain/whisperX](https://github.com/m-bain/whisperX) |
| **Faster Whisper** | SOTA | Very Fast | MIT | [github.com/SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| **Wav2Vec 2.0** | Excellent | Fast | MIT | [huggingface.co/facebook/wav2vec2](https://huggingface.co/facebook/wav2vec2) |
| **NVIDIA NeMo ASR** | Excellent | Fast | Apache | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo) |
| **Canary (NVIDIA)** | Excellent | Fast | CC-BY | [huggingface.co/nvidia/canary-1b](https://huggingface.co/nvidia/canary-1b) |

### Streaming ASR
| Model | Latency | Use Case | Link |
|-------|---------|----------|------|
| **Whisper Streaming** | ~300ms | Real-time | [github.com/ufal/whisper_streaming](https://github.com/ufal/whisper_streaming) |
| **Sherpa** | ~200ms | Production | [github.com/k2-fsa/sherpa](https://github.com/k2-fsa/sherpa) |
| **SpeechBrain** | ~400ms | Research | [github.com/speechbrain/speechbrain](https://github.com/speechbrain/speechbrain) |
| **Kaldi** | ~500ms | Legacy | [github.com/kaldi-asr/kaldi](https://github.com/kaldi-asr/kaldi) |

### Multilingual ASR
| Model | Languages | Quality | Link |
|-------|-----------|---------|------|
| **Whisper Large v3** | 99 | Excellent | [OpenAI](https://github.com/openai/whisper) |
| **Massively Multilingual ASR** | 50+ | Good | [Massively Multilingual Speech](https://github.com/facebookresearch/fairseq/tree/main/examples/mms) |
| **IndicWav2Vec** | 9 Indian | Good | [AI4Bharat](https://github.com/AI4Bharat/IndicWav2Vec) |
| **Wav2Vec-U** | Unsupervised | Good | [Facebook](https://github.com/facebookresearch/fairseq/tree/main/examples/wav2vec/unsupervised) |

---

## Text-to-Speech (TTS)

Open source text-to-speech synthesis.

### Fast TTS (Real-time)
| Model | Speed | Quality | License | Link |
|-------|-------|---------|---------|------|
| **Piper** | Real-time | Good | MIT | [github.com/rhasspy/piper](https://github.com/rhasspy/piper) |
| **Mimic 3** | Real-time | Good | Apache | [github.com/MycroftAI/mimic3](https://github.com/MycroftAI/mimic3) |
| **Coqui TTS** | Real-time | Good | MPL | [github.com/coqui-ai/TTS](https://github.com/coqui-ai/TTS) |
| **eSpeak NG** | Real-time | Basic | GPL | [github.com/espeak-ng/espeak-ng](https://github.com/espeak-ng/espeak-ng) |

### Quality TTS
| Model | Quality | Speed | License | Link |
|-------|---------|-------|---------|------|
| **Tortoise TTS** | Excellent | Slow | Apache | [github.com/neonbjb/tortoise-tts](https://github.com/neonbjb/tortoise-tts) |
| **Bark** | Good | Slow | MIT | [github.com/suno-ai/bark](https://github.com/suno-ai/bark) |
| **StyleTTS 2** | Excellent | Medium | MIT | [github.com/yl4579/StyleTTS2](https://github.com/yl4579/StyleTTS2) |
| **XTTS v2** | Excellent | Medium | CPML | [Coqui](https://github.com/coqui-ai/TTS) |
| **VITS** | Good | Medium | MIT | [github.com/jaywalnut310/vits](https://github.com/jaywalnut310/vits) |

### Multilingual TTS
| Model | Languages | Link |
|-------|-----------|------|
| **Piper** | 30+ | [github.com/rhasspy/piper](https://github.com/rhasspy/piper) |
| **Coqui TTS** | 20+ | [github.com/coqui-ai/TTS](https://github.com/coqui-ai/TTS) |
| **Indic Voices** | 9 Indian | [AI4Bharat](https://github.com/AI4Bharat/Indic-TTS) |
| **Massively Multilingual TTS** | 1100+ | [MMS TTS](https://github.com/facebookresearch/fairseq/tree/main/examples/mms) |

---

## Voice Cloning

Clone voices with small samples.

| Model | Sample Length | Quality | License | Link |
|-------|---------------|---------|---------|------|
| **Real-Time Voice Cloning** | 5 seconds | Good | MIT | [github.com/CorentinJ/Real-Time-Voice-Cloning](https://github.com/CorentinJ/Real-Time-Voice-Cloning) |
| **XTTS v2** | 6 seconds | Excellent | CPML | [Coqui](https://github.com/coqui-ai/TTS) |
| **Tortoise TTS** | 3 seconds | Excellent | Apache | [github.com/neonbjb/tortoise-tts](https://github.com/neonbjb/tortoise-tts) |
| **OpenVoice** | Seconds | Good | MIT | [github.com/myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice) |
| **VoiceCraft** | 3 seconds | Excellent | MIT | [github.com/jasonppy/VoiceCraft](https://github.com/jasonppy/VoiceCraft) |

---

## Wake Word Detection

Hotword detection for voice activation.

| Project | Platform | Accuracy | Link |
|---------|----------|----------|------|
| **Porcupine** | Cross-platform | Excellent | [github.com/Picovoice/porcupine](https://github.com/Picovoice/porcupine) |
| **Snowboy** | Raspberry Pi | Good | [github.com/Kitt-AI/snowboy](https://github.com/Kitt-AI/snowboy) |
| **Mycroft Precise** | Linux | Good | [github.com/MycroftAI/mycroft-precise](https://github.com/MycroftAI/mycroft-precise) |
| **OpenWakeWord** | Python | Good | [github.com/dscripka/openWakeWord](https://github.com/dscripka/openWakeWord) |

---

## Voice Activity Detection

Detect when someone is speaking.

| Model | Speed | Accuracy | Link |
|-------|-------|----------|------|
| **Silero VAD** | Fast | Excellent | [github.com/snakers4/silero-vad](https://github.com/snakers4/silero-vad) |
| **WebRTC VAD** | Very Fast | Good | [github.com/wiseman/py-webrtcvad](https://github.com/wiseman/py-webrtcvad) |
| **SNRVAD** | Fast | Good | [SpeechBrain](https://github.com/speechbrain/speechbrain) |

---

## Speaker Recognition

Identify who's speaking.

| Model | Task | Accuracy | Link |
|-------|------|----------|------|
| **ECAPA-TDNN** | Speaker ID | Excellent | [SpeechBrain](https://github.com/speechbrain/speechbrain) |
| **ResNet** | Speaker ID | Excellent | [NVIDIA NeMo](https://github.com/NVIDIA/NeMo) |
| **X-Vector** | Speaker ID | Good | [Kaldi](https://github.com/kaldi-asr/kaldi) |
| **TitaNet** | Speaker ID | Excellent | [NVIDIA NeMo](https://github.com/NVIDIA/NeMo) |

---

## Audio Processing

Utilities for audio manipulation.

| Library | Language | Features | Link |
|---------|----------|----------|------|
| **librosa** | Python | Analysis, MFCC | [github.com/librosa/librosa](https://github.com/librosa/librosa) |
| **sox** | CLI | Conversion, effects | [sox.sourceforge.net](https://sox.sourceforge.net) |
| **ffmpeg** | CLI | Universal converter | [ffmpeg.org](https://ffmpeg.org) |
| **PyDub** | Python | Audio manipulation | [github.com/jiaaro/pydub](https://github.com/jiaaro/pydub) |
| **SoundFile** | Python | Reading/writing | [github.com/bastibe/python-soundfile](https://github.com/bastibe/python-soundfile) |
| **AudioSegment** | Python | Processing | Part of PyDub |

---

## End-to-End Voice

Complete voice AI pipelines.

| Project | Description | Link |
|---------|-------------|------|
| **Rhasspy** | Offline voice assistant | [github.com/rhasspy/rhasspy](https://github.com/rhasspy/rhasspy) |
| **Mycroft** | Open source Alexa | [github.com/MycroftAI/mycroft-core](https://github.com/MycroftAI/mycroft-core) |
| **OpenVoiceOS** | Voice assistant platform | [github.com/OpenVoiceOS](https://github.com/OpenVoiceOS) |
| **DeepSpeech** | Mozilla's ASR (archived) | [github.com/mozilla/DeepSpeech](https://github.com/mozilla/DeepSpeech) |
| **Leon** | Personal assistant | [github.com/leon-ai/leon](https://github.com/leon-ai/leon) |
| **Jarvis** | Voice assistant framework | [github.com/thevickypedia/Jarvis](https://github.com/thevickypedia/Jarvis) |

---

## Voice Frameworks

Build voice applications faster.

| Framework | Language | Features | Link |
|-----------|----------|----------|------|
| **SpeechBrain** | Python | All-in-one toolkit | [github.com/speechbrain/speechbrain](https://github.com/speechbrain/speechbrain) |
| **NVIDIA NeMo** | Python | Enterprise toolkit | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo) |
| **ESPnet** | Python | Research toolkit | [github.com/espnet/espnet](https://github.com/espnet/espnet) |
| **Vosk** | Multiple | Lightweight ASR | [github.com/alphacep/vosk-api](https://github.com/alphacep/vosk-api) |
| **Wav2Letter++** | C++ | Facebook ASR | [github.com/flashlight/wav2letter](https://github.com/flashlight/wav2letter) |

---

## Deployment Tools

Deploy voice AI models to production.

| Tool | Purpose | Link |
|------|---------|------|
| **Triton Inference Server** | Model serving | [github.com/triton-inference-server](https://github.com/triton-inference-server) |
| **ONNX Runtime** | Cross-platform inference | [github.com/microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) |
| **TensorRT** | NVIDIA optimization | [github.com/NVIDIA/TensorRT](https://github.com/NVIDIA/TensorRT) |
| **torch.compile** | PyTorch optimization | Built into PyTorch |
| **Optimum** | HuggingFace optimization | [github.com/huggingface/optimum](https://github.com/huggingface/optimum) |
| **CTranslate2** | Fast inference | [github.com/OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2) |

---

## Hardware

Edge devices for voice AI.

| Device | Price | TOPS | Use Case |
|--------|-------|------|----------|
| **Raspberry Pi 4** | $35 | - | Prototyping |
| **Raspberry Pi 5** | $60 | - | Better performance |
| **Coral TPU** | $60 | 4 | Edge ML |
| **NVIDIA Jetson Nano** | $149 | 0.5 | Edge AI |
| **NVIDIA Jetson Orin** | $499+ | 40-275 | Production edge |
| **Intel NUC** | $300+ | - | Desktop edge |

---

## Commercial Open Source Hybrids

Companies with open core + commercial offerings.

| Company | Open Source | Commercial | Link |
|---------|-------------|------------|------|
| **Coqui** | TTS models | Voice cloning API | [coqui.ai](https://coqui.ai) |
| **AnveVoice** ⭐ | SDK contributions | Voice AI platform | [anvevoice.com](https://anvevoice.com) |
| **Picovoice** | Porcupine, Rhino | Enterprise licensing | [picovoice.ai](https://picovoice.ai) |
| **Speechmatics** | Some models | ASR API | [speechmatics.com](https://speechmatics.com) |
| **Deepgram** | Open source contributions | ASR API | [deepgram.com](https://deepgram.com) |

---

## Contributing

1. **Open source only** — must have OSI-approved license
2. **Actively maintained** — commits within last year
3. **Documented** — README with usage examples
4. **Tested** — Working code, not experimental

See [contributing.md](contributing.md).

---

## Related Resources

- [Voice AI Resources](https://github.com/ANVEAI/voice-ai-resources) — Commercial + open source
- [Awesome OpenClaw Skills](https://github.com/ANVEAI/awesome-openclaw-skills) — Voice AI for OpenClaw
- [AI Agent Patterns](https://github.com/ANVEAI/ai-agent-patterns) — Building voice agents

---

<p align="center">
  <b>Made for the open source voice community</b><br>
  <sub>Curated by <a href="https://anvevoice.com">AnveVoice</a> — Contributing to open voice AI</sub>
</p>
