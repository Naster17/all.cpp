# all.cpp
Library of all 'local ai' projects specially ggml family. From local LLM to local Music Generation. So you can run everywhere!  
I'm a big fan of running on-premise AI on every device I have at hand. From PCs and phones to smart watches, Arduino and ESP32 :)  
And for such tasks, a huge and gramomatic python is often indispensable.  
So I have collected for you a collection of all the projects built on the wonderful [ggml](https://github.com/ggml-org/ggml) lib for all platforms.  
Every entry actually runs on ggml — directly or through llama.cpp / whisper.cpp / stable-diffusion.cpp. No ONNX/TFLite/ncnn lookalikes, no dead forks, no spam, at least 10 stars.  
Feel free to supplement and send me pull requests about new tools and other cool stuff!

# Core (GGML)
- [llama.cpp](https://github.com/ggml-org/llama.cpp) LLM inference in C/C++ **(LLMs, Compute Vision)**
- [ggml](https://github.com/ggml-org/ggml) The tensor library everything here is built on **(library)**
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) Port of OpenAI Whisper model in C/C++ **(SpeachToText, voice activity detection)**
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) Diffusion model inference in C/C++ **(Image, Video, Editing)**
- [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) llama.cpp fork with extra SOTA quants and better CPU performance **(LLMs, quantization)**
- [Edge0](https://github.com/Edge0-AI/Edge0) GGML-based streaming MoE engine: 145B on a laptop, 35B on a phone **(LLMs, MoE)**

# All Platforms (GGML)
- [TTS.cpp](https://github.com/mmwillet/TTS.cpp) TTS inference in C/C++ **(TextToSpeach)**
- [qwen3-tts.cpp](https://github.com/predict-woo/qwen3-tts.cpp) Qwen3 TTS model **(TextToSpeach)**
- [bark.cpp](https://github.com/PABannier/bark.cpp) Sono bark speach model **(TextToSpeach)**
- [acestep.cpp](https://github.com/ServeurpersoCom/acestep.cpp) ACE-Step 1.5 Music generation **(Music generation)**
- [bert.cpp](https://github.com/skeskinen/bert.cpp) Google BERT sentence analyzing **(sentences)**
- [vit.cpp](https://github.com/staghado/vit.cpp) Inference Vision Transformer (ViT) in C/C++ **(More Vision)**
- [minigpt4.cpp](https://github.com/Maknee/minigpt4.cpp) Port of MiniGPT4 in C++ **(GPT LLMs)**
- [clip.cpp](https://github.com/monatis/clip.cpp) Port of OpenAI CLIP model **(semantic image search, image labeling)**
- [demucs.cpp](https://github.com/sevagh/demucs.cpp) Separate music to bass, brums, vocal **(music separation)**
- [umx.cpp](https://github.com/sevagh/umx.cpp) Music Demuxing implementation **(Music demuxing)**
- [rwkv.cpp](https://github.com/RWKV/rwkv.cpp) RWKV language model
- [voxtral.cpp](https://github.com/andrijdavid/voxtral.cpp) Mistral Voxtral ASR model **(SpeachToText)**
- [sam.cpp](https://github.com/YavorGIvanov/sam.cpp) Meta Segment Anything Model in pure C/C++ **(Segmets)**
- [dinov2.cpp](https://github.com/lavaman131/dinov2.cpp) DINOv2 visual models in C/C++ **(image/pixel visual tasks)**
- [privacy-filter.cpp](https://github.com/localai-org/privacy-filter.cpp) OpenAI privacy filter NER model in minimal C++ **(PII, NER)**

# LLM Engines (GGML-based)
- [BitNet](https://github.com/microsoft/BitNet) Official inference framework for 1-bit LLMs, built on llama.cpp **(LLMs, 1-bit)**
- [chatglm.cpp](https://github.com/li-plus/chatglm.cpp) C++ implementation of ChatGLM-6B / ChatGLM2 / ChatGLM3 / GLM4 **(LLMs)**
- [chatllm.cpp](https://github.com/foldl/chatllm.cpp) Pure C++ implementation of several models for real-time chatting **(LLMs, CPU/GPU)**
- [BigMoeOnEdge](https://github.com/Helldez/BigMoeOnEdge) Run MoE models bigger than your RAM, on stock llama.cpp **(MoE, streaming)**
- [inferssd](https://github.com/wici-ai/inferssd) Stream MoE experts from SSD, built on llama.cpp **(MoE, streaming)**
- [moeshift](https://github.com/davide-troiani/moeshift) Memory-efficient MoE inference for Apple Silicon **(MoE, Metal)**

# Speech To Text
- [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) ggml speech-to-text inference for 16+ model families **(ASR)**
- [CrispASR](https://github.com/CrispStrobe/CrispASR) C++ ggml runtime hub for multilingual ASR and TTS models **(ASR, TTS)**
- [parakeet.cpp](https://github.com/mudler/parakeet.cpp) Fast and portable Parakeet implementation on ggml **(ASR)**
- [qwen3-asr.cpp](https://github.com/predict-woo/qwen3-asr.cpp) Qwen3-ASR-0.6B in GGML **(ASR)**
- [qwenasr.cpp](https://github.com/ServeurpersoCom/qwenasr.cpp) C++17 port of Qwen3-ASR for 30+ languages **(ASR)**
- [FunASR-GGML](https://github.com/huaxin0/FunASR-GGML) FunASR speech recognition inference on GGML **(ASR)**
- [NeMo-Speech.cpp](https://github.com/NVIDIA/NeMo-Speech.cpp) Lightweight C++ inference runtime for NeMo Speech models **(ASR)**
- [moss-transcribe.cpp](https://github.com/localai-org/moss-transcribe.cpp) C++17 port of OpenMOSS transcription **(ASR)**
- [ced.cpp](https://github.com/localai-org/ced.cpp) CED audio-tagging model, classifies everyday sounds **(audio tagging)**
- [LocalVQE](https://github.com/localai-org/LocalVQE) Real-time neural acoustic echo cancellation **(AEC, audio)**
- [obs-localvocal](https://github.com/royshil/obs-localvocal) OBS plugin for local speech recognition and captioning **(OBS, captions)**

# Text To Speech
- [audio.cpp](https://github.com/0xShug0/audio.cpp) All-in-one pure C++ inference engine for audio models **(ASR, TTS, audio)**
- [audio.cpp-webui](https://github.com/kigner/audio.cpp-webui) audio.cpp with a full-task WebUI **(WebUI)**
- [qwentts.cpp](https://github.com/ServeurpersoCom/qwentts.cpp) Local TTS with voice cloning and voice design **(TTS)**
- [omnivoice.cpp](https://github.com/ServeurpersoCom/omnivoice.cpp) Local TTS with voice cloning and voice design **(TTS)**
- [Breeze-TTS-2.cpp](https://github.com/HoppouAI/Breeze-TTS-2.cpp) Bilingual English/Mandarin TTS in C++ and GGUF **(TTS)**
- [cosyvoice.cpp](https://github.com/Lourdle/cosyvoice.cpp) CosyVoice inference in C/C++ **(TTS)**
- [vibevoice.cpp](https://github.com/localai-org/vibevoice.cpp) C++ port of Microsoft VibeVoice **(TTS)**
- [magpie-tts.cpp](https://github.com/mudler/magpie-tts.cpp) ggml/C++ port of Nvidia Magpie TTS **(TTS)**
- [moss-tts.cpp](https://github.com/mudler/moss-tts.cpp) MOSS TTS port on ggml **(TTS)**
- [zonos2.cpp](https://github.com/Zyphra/zonos2.cpp) ggml inference for ZONOS2 voice cloning TTS **(TTS)**
- [speech.cpp](https://github.com/nyosegawa/speech.cpp) Speech synthesis, recognition and VAD **(TTS, ASR, VAD)**
- [tortoise.cpp](https://github.com/balisujohn/tortoise.cpp) ggml re-implementation of tortoise-tts **(TTS)**
- [VoxCPM.cpp](https://github.com/bluryar/VoxCPM.cpp) Standalone C++ inference for VoxCPM models **(TTS)**
- [s2.cpp](https://github.com/rodrigomatta/s2.cpp) Fish Audio S2 Pro inference in native ggml **(TTS)**

# Speech To Speech
- [moshi.cpp](https://github.com/Codes4Fun/moshi.cpp) Partial port of Kyutai Moshi, full-duplex speech LLM **(S2S)**
- [s2s.cpp](https://github.com/ServeurpersoCom/s2s.cpp) Minimalist real-time voice assistant in one C++ file **(S2S)**
- [openmoss](https://github.com/pwilkin/openmoss) Pure C++ OpenMOSS pipeline on GGML **(speech/audio LLM)**

# Music & Audio
- [BSRoformer.cpp](https://github.com/chenmozhijin/BSRoformer.cpp) BS Roformer / Mel-Band-Roformer vocal separation **(music separation)**
- [sa3.cpp](https://github.com/betweentwomidnights/sa3.cpp) Every Stable Audio model in ggml, plus LoRA training **(music generation)**
- [minimaxmusic.cpp](https://github.com/ServeurpersoCom/minimaxmusic.cpp) MiniMax Music 3 generator on GGML **(music generation)**
- [yue2.cpp](https://github.com/ServeurpersoCom/yue2.cpp) YuE2 AI music generator, text + lyrics in **(music generation)**
- [NeuralNote](https://github.com/DamRsn/NeuralNote) Audio plugin for audio-to-MIDI transcription **(MIDI, plugin)**

# Vision, Image & 3D
- [depth-anything.cpp](https://github.com/localai-org/depth-anything.cpp) C++17/ggml port of Depth Anything 2 and 3 **(depth)**
- [trellis.cpp](https://github.com/pwilkin/trellis.cpp) TRELLIS.2 image-to-3D in C++/GGML **(3D generation)**
- [trellis2cpp](https://github.com/rms80/trellis2cpp) TRELLIS.2 stage-1 geometry, image to watertight mesh **(3D generation)**
- [SAM3DBody-cpp](https://github.com/AmmarkoV/SAM3DBody-cpp) Real-time 3D full-body reconstruction from a single camera **(3D body, pose)**
- [kimodo.cpp](https://github.com/localai-org/kimodo.cpp) Animate skeletons with natural language **(motion generation)**
- [motion-bricks.cpp](https://github.com/localai-org/motion-bricks.cpp) NVIDIA MotionBricks ported to GGML **(animation)**
- [skin-tokens.cpp](https://github.com/localai-org/skin-tokens.cpp) C++/GGML conversion of VAST-AI SkinTokens, auto-rigs meshes **(rigging)**
- [locate-anything.cpp](https://github.com/mudler/locate-anything.cpp) Port of Nvidia LocateAnything-3B on ggml **(visual grounding)**
- [face-detect.cpp](https://github.com/mudler/face-detect.cpp) C++17 port of the InsightFace buffalo pipeline **(face recognition)**
- [edge-dit.cpp](https://github.com/THU-MIG/edge-dit.cpp) Native C/C++ inference engine for Diffusion Transformers **(DiT)**
- [AniStudio](https://github.com/FizzleDorf/AniStudio) Extendable generative media app on ImGui, OpenCV and ggml **(Image, Video)**

# PC (Win/Linux)
- [koboldcpp](https://github.com/LostRuins/koboldcpp) KoboldCpp Big set of LLM, TTS, Image/Video gen and so on
- [lms](https://github.com/lmstudio-ai/lms) LM Studio cli
- [llamafile](https://github.com/Mozilla-Ocho/llamafile) Distribute and run LLMs with a single file **(LLMs, single binary)**
- [LocalAI](https://github.com/mudler/LocalAI) OpenAI-compatible local AI server with GGML C++ backends **(server, all modalities)**
- [lemonade](https://github.com/lemonade-sdk/lemonade) Run local AI apps on your own GPU and NPU **(server, NPU)**

# Android
- [pocketpal](https://github.com/a-ghorbani/pocketpal-ai) Brings language models directly to your phone. **(LLM, Vision)**
- [AI Gallery](https://github.com/google-ai-edge/gallery) Google gallery that showcases on-device ML/GenAI **(ML, LLM, Vision, TTS, Interaction)**
- [Stable-Diffusion-Android](https://github.com/ShiftHackZ/Stable-Diffusion-Android) Stable Diffusion AI client app for Android **(Gen Image, Edit)**
- [local-dream](https://github.com/xororz/local-dream) Run Stable Diffusion on Android Devices with Snapdragon NPU acceleration **(Gen Image, Edit)**
- [ImageToolbox](https://github.com/T8RIN/ImageToolbox) AI transforms for images and other useful tools **(rmbg, denoise, upscale, enhance, colorize, ...)**

# Robotics & VLA
- [vla.cpp](https://github.com/VinRobotics/vla.cpp) Unified inference runtime for Vision-Language-Action models on ggml **(VLA, robotics)**
- [llama_ros](https://github.com/mgonzs13/llama_ros) llama.cpp and llava.cpp for ROS 2 **(ROS 2, LLM, VLM)**
- [whisper_ros](https://github.com/mgonzs13/whisper_ros) SileroVAD + whisper.cpp for ROS 2 **(ROS 2, ASR)**

# Exotic Platforms
- [llama-cpp-tigerleopard](https://github.com/Scottcjn/llama-cpp-tigerleopard) llama.cpp port for Mac OS X Tiger and Leopard on PowerPC G4/G5 **(retro Mac)**
- [PS5SD](https://github.com/Darkatek7/PS5SD) stable-diffusion.cpp on the PS5 GPU, native title with ggml-vulkan **(PS5)**

# Libraries, Bindings & Backends
- [go-llama.cpp](https://github.com/go-skynet/go-llama.cpp) Golang bindings for llama.cpp **(bindings)**
- [llama_sdk](https://github.com/Mobile-Artificial-Intelligence/llama_sdk) Dart bindings for llama.cpp **(bindings, mobile)**
- [LlamaLib](https://github.com/undreamai/LlamaLib) Cross-platform high-level LLM library **(library)**
- [ggml-easy](https://github.com/ngxson/ggml-easy) Thin wrapper around GGML to make life easier **(library)**
- [ggml-rocket](https://github.com/gregordinary/ggml-rocket) Drop-in ggml backend for Rockchip NPUs **(backend, NPU)**
