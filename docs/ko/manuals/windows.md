---
title: Windows 플랫폼용 Defold 개발
brief: 이 매뉴얼은 Windows에서 Defold 어플리케이션을 빌드하고 실행하는 방법을 설명합니다
---

# Windows 개발

Windows 플랫폼용 Defold 어플리케이션 개발은 고려할 사항이 매우 적은 간단한 과정입니다.

## 그래픽 백엔드 {#graphics-backends}

Defold 1.14.2부터 Windows 빌드의 기본 백엔드는 DirectX 12(**DX12**)입니다. 1.14.1은 OpenGL을 사용합니다. [어플리케이션 메니페스트](/manuals/app-manifest/#graphics)의 **Graphics (Windows)**에서 OpenGL, Vulkan 또는 DX12를 선택할 수 있습니다. 기본 엔진에는 DX12만 포함됩니다. 대체 백엔드가 필요하면 **OpenGL & DX12** 같은 조합을 선택하고, 업그레이드 후에도 OpenGL을 사용하려면 **OpenGL**을 직접 선택하세요. 자동 선택 시에는 그래픽 초기화에 실패하면 엔진에 포함된 다른 백엔드를 시도할 수 있지만, `--graphics-adapter`로 백엔드를 강제하면 자동 전환이 비활성화됩니다.

기본 DX12 엔진에는 Windows 10 이상과 DirectX 12를 지원하는 그래픽 디바이스 및 드라이버가 필요합니다. [엔진 런타임 지원 표](/faq/#q-what-platforms-does-defold-run-on)에 나오는 이전 Windows 버전에서는 **Graphics (Windows)**에서 **OpenGL**만 선택하고 게임을 다시 번들링하세요. 해당 시스템에서는 기본 DX12 전용 엔진을 사용할 수 없습니다. **OpenGL & DX12** 조합은 DX12 런타임이 있는 시스템에서 그래픽 디바이스에 따라 백엔드를 전환할 때 유용합니다. DX12 런타임이 없는 시스템에서는 OpenGL 전용 옵션을 사용하세요.

## 프로젝트 설정

Windows 전용 어플리케이션 구성은 *game.project* 설정 파일의 [Windows 섹션](/manuals/project-settings/#windows)에서 수행합니다.

## 어플리케이션 아이콘

Windows 게임에 사용되는 어플리케이션 아이콘은 .ico 포멧이어야 합니다. [ICOConvert](https://www.icoconverter.com/) 또는 [AConvert](https://www.aconvert.com/icon/png-to-ico/) 같은 온라인 도구를 사용하면 .png 파일에서 .ico 파일을 쉽게 만들 수 있습니다. 이미지를 업로드하고 최소한 다음 아이콘 크기를 사용하세요: 16x16, 24x24, 32x32, 48x48, 256x256.

출처: [Microsoft - Windows 앱 아이콘 구성](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### ImageMagick 소프트웨어 모음을 사용해 로컬에서 .ico 파일 생성하기.
[ImageMagick](https://www.imagemagick.org/)은 디지털 이미지를 편집하고 조작하는 데 사용하는 무료 오픈 소스 소프트웨어 모음입니다.

1. ImageMagick을 설치합니다
  * Linux: `apt`를 사용해 설치합니다
```
sudo apt install imagemagick
```
  * Windows: [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows)에서 다운로드합니다:
  * macOS: `brew`를 사용해 설치합니다:
```
brew install imagemagick
```

2. PNG 아이콘을 준비합니다.
3. [convert](https://www.imagemagick.org/script/convert.php) 도구를 사용해 PNG를 ICO로 변환합니다:
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## FAQ
:[Windows FAQ](../shared/windows-faq.md)
