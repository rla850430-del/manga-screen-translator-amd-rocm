# 화면 번역기 — AMD ROCm판 / Live Screen Translator — AMD ROCm edition

[English ↓](#english)

AMD 그래픽카드에서 ROCm으로 일본어 만화 OCR, 만화 글자 감지, 배경 복원, GGUF 번역을 가속하는 배포판입니다.
이 저장소에는 **AMD ROCm판 릴리즈와 앱 업데이트 정보만** 있습니다. 소스 코드, 사용 설명서, 다른 배포판은 [원본 저장소](https://github.com/rla850430-del/manga-screen-translator)에 있습니다.

## 다운로드

- [최신 릴리즈](https://github.com/rla850430-del/manga-screen-translator-amd-rocm/releases/latest)
- **설치형 (권장):** `MangaScreenTranslator-AMD-ROCm-…-setup.exe`와 모든 `…-setup-N.bin` 파일을 같은 폴더에 내려받아 EXE를 실행하세요. 기본 설치 폴더(`%LOCALAPPDATA%\Programs\MST-AMD-ROCm`)를 그대로 쓰세요.
- **포터블:** `…-portable-partN.zip`을 모두 받아 **`C:\MST`처럼 짧은 경로**의 같은 폴더에 풀고 `MangaScreenTranslator.exe`를 실행하세요.
  - 프로그램 안쪽 파일 경로가 길어서, 깊은 폴더에 풀면 Windows 경로 길이 제한(260자)에 걸릴 수 있습니다.

## 필요 환경

- Windows x64, 호환 AMD 그래픽 드라이버
- RDNA 2(RX 6000), RDNA 3, RDNA 3.5, RDNA 4 GPU와 해당 APU. RX 5000과 Instinct MI 시리즈는 포함하지 않습니다. 실제 Windows ROCm 지원은 GPU와 드라이버에 따라 다릅니다.
- ROCm 실행이 실패하면 CPU로 대신 처리할 수 있습니다. 일반 OCR은 DirectML/CPU를 씁니다.

## 다른 배포판

| 배포판 | 권장 환경 | 저장소 |
| --- | --- | --- |
| Standard | 어느 PC나 (지원 GPU는 DirectML 가속) | [manga-screen-translator](https://github.com/rla850430-del/manga-screen-translator/releases/latest) |
| NVIDIA | NVIDIA 그래픽카드 | [manga-screen-translator-nvidia](https://github.com/rla850430-del/manga-screen-translator-nvidia/releases/latest) |
| AMD ROCm | AMD Radeon RX 6000 이후 | 이 저장소 |

## 업데이트

- 앱의 **업데이트 확인**은 이 저장소에서 AMD ROCm판만 확인합니다. 버전 표시에 마우스를 올리면 확인하는 저장소가 보입니다.
- 이전 테스트판(v0.8.6-amd-rocm-test)은 앱 업데이트가 꺼져 있었으므로, 이 저장소에서 새로 내려받아 주세요. 설정은 이전 테스트판과 같은 위치를 씁니다.

## 라이선스

GPL-3.0. 포함된 구성 요소의 라이선스는 프로그램 폴더의 `licenses`와 원본 저장소의 [THIRD_PARTY_NOTICES.md](https://github.com/rla850430-del/manga-screen-translator/blob/main/THIRD_PARTY_NOTICES.md)를 보세요.

---

## English

This edition uses ROCm on AMD GPUs to accelerate Japanese comic OCR, comic text detection, background restoration and GGUF translation.
This repository holds **only AMD ROCm edition releases and the app's update data**. Source code, the user guide and other editions are in the [main repository](https://github.com/rla850430-del/manga-screen-translator).

**Download:** [latest release](https://github.com/rla850430-del/manga-screen-translator-amd-rocm/releases/latest)
- **Installer (recommended):** put `MangaScreenTranslator-AMD-ROCm-…-setup.exe` and every `…-setup-N.bin` file in one folder, then run the EXE. Keep the default install folder (`%LOCALAPPDATA%\Programs\MST-AMD-ROCm`).
- **Portable:** extract every `…-portable-partN.zip` into one folder with a **short path such as `C:\MST`**. Some files sit deep inside the program folder, and Windows refuses paths over 260 characters.

**Requirements:** Windows x64 and a compatible AMD graphics driver. RDNA 2 (RX 6000), RDNA 3, RDNA 3.5 and RDNA 4 GPUs and matching APUs; RX 5000 and Instinct MI are not included. Actual Windows ROCm support depends on the GPU and driver. If ROCm fails, work can fall back to the CPU.

**Other editions:** [Standard](https://github.com/rla850430-del/manga-screen-translator/releases/latest) (any PC, DirectML on supported GPUs) · [NVIDIA](https://github.com/rla850430-del/manga-screen-translator-nvidia/releases/latest)

**Updates:** the in-app update check looks only at this repository. The earlier test build (v0.8.6-amd-rocm-test) had updates turned off, so download the new release here; it uses the same settings folder.

**License:** GPL-3.0. See the `licenses` folder in the program and [THIRD_PARTY_NOTICES.md](https://github.com/rla850430-del/manga-screen-translator/blob/main/THIRD_PARTY_NOTICES.md).
