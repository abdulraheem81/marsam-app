<div align="center">

<img src="icon.svg" width="88" alt="Marsam icon">

# Marsam مرسم

**A free, offline AI studio for your Mac: image generation, chat, coding, speech, music and video.**

It runs with MLX on Apple silicon. Download a model once, then turn the internet off.

[![Release](https://img.shields.io/github/v/release/abdulraheem81/marsam-app?label=release&color=0b6b5d)](https://github.com/abdulraheem81/marsam-app/releases/latest)
![macOS 14 or newer](https://img.shields.io/badge/macOS-14%20or%20newer-0b6b5d)
![Apple silicon](https://img.shields.io/badge/Apple%20silicon-M1%20or%20newer-0b6b5d)

### [Download for Mac](https://github.com/abdulraheem81/marsam-app/releases/latest/download/Marsam.dmg)

[Web page](https://abdulraheem81.github.io/marsam-app/) | [Install](#install) | [Models](#models) | [Questions](#questions) | [العربية](#بالعربية)

![Marsam on a Mac: a prompt on the left, the generated picture in the middle and the history on the right](app.jpg)

</div>

## Made with Marsam

| <img src="studio.jpg" height="210" alt="AI generated photograph of a sunlit painter's studio with an arched window and easels"> | <img src="bird.jpg" height="210" alt="AI generated screen print poster of a hoopoe on a branch"> | <img src="coffee.jpg" height="210" alt="AI generated photograph of a brass pot pouring coffee into a patterned cup"> |
|:---:|:---:|:---:|
| A sunlit painter's studio | Screen print of a hoopoe | Coffee from a brass pot |

Straight from the app with FLUX.2 klein 4B in four steps, first try. Each took about a minute on an M1 test Mac with 7 GB of memory.

## Why Marsam

- **Private.** Your prompts, pictures, chats and files stay on your Mac.
- **Offline.** The internet is only needed to search for and download models.
- **Free.** No account, no subscription and no credits.
- **One app.** No Python, terminal or node graph to set up.
- **Good with Arabic.** Chat in Arabic, hear Arabic speech, and turn an Arabic idea into a full English prompt.

## What it does

| Part | What you can do |
|---|---|
| **Pictures** | Text to image, editing by description, inpainting, reference images, several LoRAs at once, live preview, zoom, before and after, 2x and 4x enlarging. Control over steps, guidance, seed and shift. |
| **Chat** | Local language models, including ones that see pictures. You can draw a picture inside the conversation. |
| **Code** | Choose a folder and say what to do. You see each change before it is made, every command needs your yes, and file changes can be undone. |
| **Sound** | Text to speech, music, sound effects, and turning recordings into text and subtitles. |
| **Video** | Short clips from words or a picture. Experimental: slow, and still rough. |

What you can do with pictures depends on the model you choose. Marsam shows only what that model can do.

## Install

1. [Download Marsam.dmg](https://github.com/abdulraheem81/marsam-app/releases/latest/download/Marsam.dmg), open it and drag Marsam to Applications.
2. Open Marsam. macOS says it could not verify the app, because it is not registered with Apple. Choose **Done**.
3. In **System Settings**, open **Privacy & Security**, scroll down and choose **Open Anyway**. You do this once.
4. In Marsam, choose **Models** and download one. FLUX.2 klein 4B is the best start.

You need a Mac with Apple silicon (M1 or newer) and macOS 14 or newer.

## Models

| Model | Download | Good for |
|---|---:|---|
| FLUX.2 klein 4B | 4.6 GB | The best start. Fast, edits images and combines references |
| Z-Image Turbo | 5.9 GB | Realistic photos in few steps |
| MOSS Image SFT | 7.5 GB | Pictures from a description only. Slower |
| Qwen3.5 4B | 3.1 GB | Chat in many languages, pictures and code |
| VoxCPM2 | 2.3 GB | Speech in 30 languages, Arabic included |
| Stable Audio 3 small | 3.5 GB | Music or sound effects, each its own download |
| Whisper large v3 turbo | 1.6 GB | Writing down speech in 99 languages |
| Wan 2.2 5B | 18 GB | Short videos. Needs 16 GB of memory or more |

Marsam also runs FLUX.1, FLUX 3 Image klein, Krea 2 and Qwen Image, and other MLX models for chat and sound from Hugging Face.
Each model has its own license, which you see before you download it. Some do not allow commercial use.

## GGUF models

**Coming in version 1.7.** The current download, 1.5.1, does not have this yet.

- **Chat and pictures.** GGUF chat models, and GGUF versions of FLUX.1, FLUX.2 klein, Z-Image, MOSS Image and Qwen Image. Marsam marks the version that suits your Mac.
- **Less memory.** Models are read straight from their file, so macOS can take that memory back. A picture model loads each part only while it works, and is gone from memory when the picture is done.
- **Files you already have.** Add a GGUF file without copying it. Models from LM Studio are listed by themselves.
- **Speed helpers.** DFlash, EAGLE-3 and MTP files can make a chat model answer faster. Marsam pairs each one with its model.

On an M1 MacBook Pro with 16 GB, FLUX.2 klein 4B as a GGUF file made a 512 × 512 picture in 45 seconds. Repainting a masked area still needs an MLX model. This part runs on [llama.cpp](https://github.com/ggml-org/llama.cpp) and [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp).

## Questions

**How much memory do I need?**
The pictures above were made with 7 GB. For larger models, 16 GB or more is better. Marsam tells you when a model is too large for your Mac.

**Why does macOS warn me about the app?**
It is not registered with Apple's paid developer program, so Apple has not checked it. To check that your download is the released file, compare its SHA-256 with the one GitHub shows beside it under [Releases](https://github.com/abdulraheem81/marsam-app/releases).

**Is it open source?**
No. The app is free to use, but its own code is not public. This repository holds the web page and the downloads. Marsam is built on open source projects, listed below.

**Does it work on Intel Macs or Windows?**
No. MLX, which runs the models, needs Apple silicon here.

**Can it copy a voice?**
Some speech models can. Copy only your own voice, or one whose owner agreed.

## بالعربية

<div dir="rtl">

**مرسم** استوديو مجاني للذكاء الاصطناعي يعمل على جهاز الماك نفسه وبدون إنترنت بعد تنزيل النموذج.

- **الصور:** اصنع صورة من وصف، أو عدّل صورة، أو كبّرها، مع معاينة حية أثناء الرسم.
- **المحادثة والبرمجة:** تحدث بالعربية أو الإنجليزية، ودع النموذج يعمل على مجلد تختاره بعد موافقتك على التعديلات.
- **الصوت:** حوّل النص العربي إلى كلام، والتسجيلات إلى نص، واصنع الموسيقى والمؤثرات.
- **الفيديو:** ميزة تجريبية، ما زالت بطيئة ونتائجها أولية.
- **قريبًا في الإصدار 1.7:** تشغيل نماذج GGUF للمحادثة والصور مع استهلاك أقل للذاكرة.

يحتاج إلى ماك بمعالج Apple silicon (M1 أو أحدث) ونظام macOS 14 أو أحدث.

عند الفتح أول مرة: **إعدادات النظام**، ثم **الخصوصية والأمن**، ثم **فتح على أي حال**.

**[تنزيل مرسم للماك](https://github.com/abdulraheem81/marsam-app/releases/latest/download/Marsam.dmg)**

</div>

## Help Marsam grow

If Marsam is useful to you, a star helps other Mac users find it. Found a problem or have an idea? [Open an issue](https://github.com/abdulraheem81/marsam-app/issues), in Arabic or English.

## Built with

[MLX](https://github.com/ml-explore/mlx), [mflux](https://github.com/mflux-community/mflux), [mlx-lm](https://github.com/ml-explore/mlx-lm), [mlx-vlm](https://github.com/Neywa-Labs/mlx-vlm), [mlx-audio](https://github.com/Blaizzy/mlx-audio), mlx-gen, PyTorch, FFmpeg, Python and other open source software, under their own licenses, which are included in the app. The font on the web page is Readex Pro (`fonts/OFL.txt`).

Copyright 2026 abdulraheem81. Free to download and use.
