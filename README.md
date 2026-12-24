<div align="center">

<img src="silicon-banner.svg" width="100%" alt="Sain Saji - PS5 media, GPU, reverse engineering"/>

<br/>

![Followers](https://img.shields.io/github/followers/sainsaji?style=for-the-badge&color=1b6fd6&labelColor=06142e)
![EVO Player stars](https://img.shields.io/github/stars/sainsaji/EVO-PLAYER-PS5?style=for-the-badge&label=EVO%20Player%20stars&color=4fc3ff&labelColor=06142e)
![VI Vehicle Mods stars](https://img.shields.io/github/stars/sainsaji/VI-VehicleMods?style=for-the-badge&label=VI%20Vehicle%20Mods%20stars&color=ff7a1a&labelColor=06142e)
![Profile views](https://komarev.com/ghpvc/?username=sainsaji&style=for-the-badge&color=1b4f9a&label=VIEWS)

</div>

## 👋 About me

I build low-level media and graphics software for the PS5. I work close to the hardware: GPU command buffers, hardware video decoders, audio output and shaders. I also reverse engineer system libraries to find out how the console really does things, then write it up so others can use it.

## 🎬 EVO Player

[**EVO-PLAYER-PS5**](https://github.com/sainsaji/EVO-PLAYER-PS5) is a native media player for jailbroken PS5 (firmware 12.70), shipped as an app module. It is written in C++ against the PS5 Payload SDK.

| | |
|---|---|
| **Video** | Hardware decode through `sceVideodec2`, with an FFmpeg fallback. 4K HEVC Main10 and AV1 work. |
| **Audio** | Bitstream passthrough (AC-3) straight to your receiver. |
| **Picture** | GPU upscaling with FSR1 and Anime4K, in several quality levels. |
| **UI** | Its own screens, drawn on bare-metal `sceAgc` with RmlUi. No system UI toolkit. |
| **Sources** | Built-in IPTV, Xtream, Emby, Jellyfin, Stremio and Nuvio providers. |
| **Tooling** | Remote control over the network, a host-side UI renderer, and a Docker toolchain for repeatable builds. |

## 🚗 VI Vehicle Mods

[**VI-VehicleMods**](https://github.com/sainsaji/VI-VehicleMods) puts your own cars into GTA VI on a jailbroken PS5. A PC tool turns a 3D model into a small car patch (`.vmpatch`); players install it from a web page on their phone, and the console rebuilds the car from their own game files. Bring your own model: no game files and no other people's assets are shared.

▶️ [Install a car](https://youtu.be/ncw50j_F0qU) · ▶️ [Make a car patch](https://youtu.be/kJK4r1UxIlQ) · 📦 [Release v0.1.0](https://github.com/sainsaji/VI-VehicleMods/releases/tag/v0.1.0)

## 🎥 EVO Recorder AIO

[**EVO-Recorder-AIO**](https://github.com/sainsaji/EVO-Recorder-AIO) records a jailbroken PS5 (firmware 13.60) from its own Create menu, with no capture card: H.264 and AAC at your HDMI output resolution, 60 fps, saved to the console or a USB drive. All the console footage in my GTA VI videos was recorded with it.

## 🔬 Research

- [**PS5-Audio-Passthrough-Research**](https://github.com/sainsaji/PS5-Audio-Passthrough-Research): how to send raw Dolby and DTS audio from a PS5 app to a receiver.
- [**ps5-upscalar-research**](https://github.com/sainsaji/ps5-upscalar-research): notes and tools on upscaling on the PS5 GPU.

## 🧰 Other projects

- [**ColabBlenderRender**](https://github.com/sainsaji/ColabBlenderRender): render Blender scenes on Google Colab.
- [**ESP32_Simulator**](https://github.com/sainsaji/ESP32_Simulator): an ESP32 simulator in C++.

## 🛠️ Tech

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Focus areas:** video and audio decode, GPU rendering (sceAgc, shaders), reverse engineering, homebrew and embedded.

## 📫 Reach me

Open an issue on any repo above, or email [sain.sajix@gmail.com](mailto:sain.sajix@gmail.com).

<div align="center">

<sub>If my projects are useful to you, a star on the repo helps a lot.</sub>

<a href="https://ko-fi.com/sainsaji"><img src="https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support on Ko-fi"></a>
<a href="https://paypal.me/sainsaji99"><img src="https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal"></a>

</div>
