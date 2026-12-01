---
title: Desenvolvimento Defold para a plataforma Windows
brief: Este manual descreve como compilar e executar aplicações Defold no Windows
---

# Desenvolvimento para Windows

Desenvolver aplicações Defold para a plataforma Windows é um processo simples, com muito poucas considerações a fazer.

## Backends gráficos {#graphics-backends}

A partir do Defold 1.14.2, as builds para Windows usam DirectX 12 (**DX12**) por padrão. Na versão 1.14.1, o padrão é OpenGL. Use **Graphics (Windows)** em um [manifesto da aplicação](/manuals/app-manifest/#graphics) para selecionar OpenGL, Vulkan ou DX12. Por padrão, apenas DX12 é incluído. Selecione uma combinação como **OpenGL & DX12** para incluir uma alternativa ou selecione **OpenGL** explicitamente para continuar usando-o após a atualização. A seleção automática pode tentar outro backend incluído se a inicialização gráfica falhar. Forçar um backend com `--graphics-adapter` desativa essa alternativa.

A engine DX12 padrão exige Windows 10 ou posterior e um dispositivo gráfico e driver compatíveis com DirectX 12. Para versões anteriores do Windows listadas na [matriz de compatibilidade da engine](/faq/#q-what-platforms-does-defold-run-on), selecione apenas **OpenGL** em **Graphics (Windows)** e empacote o jogo novamente. Esses sistemas não podem usar a engine padrão que inclui apenas DX12. Uma build combinada **OpenGL & DX12** é útil para alternar entre backends em dispositivos gráficos de sistemas com o runtime DX12. Para sistemas sem esse runtime, escolha somente OpenGL.

## Configurações do projeto

A configuração específica de aplicação Windows é feita na [seção Windows](/manuals/project-settings/#windows) do arquivo de configurações *game.project*.

## Ícone da aplicação

O ícone da aplicação usado para um jogo Windows deve estar no formato .ico. Você pode criar facilmente um arquivo .ico a partir de um arquivo .png usando uma ferramenta online como [ICOConvert](https://www.icoconverter.com/) ou [AConvert](https://www.aconvert.com/icon/png-to-ico/). Envie uma imagem e use pelo menos os seguintes tamanhos de ícone: 16x16, 24x24, 32x32, 48x48, 256x256.

Fonte: [Microsoft - Windows app icon construction](https://learn.microsoft.com/en-us/windows/apps/design/style/iconography/app-icon-construction#icon-sizes-win32)

### Criando arquivo .ico localmente usando a suíte ImageMagick.
[ImageMagick](https://www.imagemagick.org/) é uma suíte de software livre e de código aberto, usada para editar e manipular imagens digitais.

1. Instale o ImageMagick
  * Linux: instale usando `apt`
```
sudo apt install imagemagick
```
  * Windows: baixe de [https://imagemagick.org/script/download.php#windows](https://imagemagick.org/script/download.php#windows):
  * macOS: instale usando `brew`:
```
brew install imagemagick
```

2. Prepare seu ícone PNG.
3. Converta PNG para ICO usando a ferramenta [convert](https://www.imagemagick.org/script/convert.php):
```bash
magick icon_256x256px.png -compress None -define icon:auto-resize=256,128,96,64,48,32,24,16 favicon.ico
```



## FAQ
:[Windows FAQ](../shared/windows-faq.md)
