<div align="center">

# 🎧 YT-Audio-download-2

**A minimal command-line YouTube audio downloader — URL in, MP3 out.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-downloader-FF0033?style=for-the-badge)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

</div>

A tiny Python script that asks for a YouTube URL and saves its audio as a **192 kbps MP3** in the current working directory. No arguments, no config, no extra features — just the core.

## ✨ Features

- Paste a URL, get an MP3 saved as `<video title>.mp3`
- Downloads the best available audio and converts it via FFmpeg
- Single videos only (`noplaylist: True`)
- About 30 lines of Python

## 📦 Requirements

- Python 3
- [FFmpeg](https://ffmpeg.org/) on your `PATH`
- [yt-dlp](https://github.com/yt-dlp/yt-dlp):

```sh
pip install yt-dlp
```

## 🚀 Usage

```sh
python main.py
```

Then paste the video URL at the prompt. The MP3 is written to the folder you run the script from.

Looking for a GUI with format selection and an output folder picker? Check out [YTAD](https://github.com/SimpleCarrot42/YTAD).

## 📝 Notes

- If conversion fails with an FFmpeg error, make sure `ffmpeg` is installed and on `PATH`.
- Only download content you have the right to download.

## 📄 License

MIT — see [LICENSE](LICENSE).
