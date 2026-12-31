---
title: Desenvolvimento Defold para a plataforma Linux
brief: Este manual descreve como compilar e executar aplicações Defold no Linux
---

# Desenvolvimento para Linux

O Defold oferece suporte ao Ubuntu a partir da versão 24.04 LTS. O editor para Linux roda em x86-64. Você pode gerar pacotes de jogos tanto para x86-64 quanto para ARM64.

## Backends gráficos {#graphics-backends}

A partir do Defold 1.14.2, as builds para Linux incluem por padrão o Vulkan e uma alternativa OpenGL. A engine tenta primeiro o Vulkan. Se ele não estiver disponível ou a inicialização gráfica falhar, ela tenta OpenGL em x86-64 ou OpenGL ES em ARM64. Na versão 1.14.1, o padrão é OpenGL em x86-64 e OpenGL ES em ARM64.

Use **Graphics (Linux)** em um [manifesto da aplicação](/manuals/app-manifest/#graphics) para selecionar **OpenGL & Vulkan**, **Vulkan** ou **OpenGL**. Uma engine com um único backend só pode usar o backend que inclui. Um argumento explícito como `--graphics-adapter=vulkan` também desativa a seleção automática de alternativas.

Na versão 1.14.2, a engine carrega o runtime Vulkan dinamicamente. A ausência do carregador Vulkan, por si só, não impede a engine combinada de iniciar com OpenGL. Para executar com Vulkan, o sistema ainda precisa de um carregador Vulkan funcional e um driver compatível. Consulte o log da engine para ver qual backend foi selecionado e o motivo de uma eventual falha de inicialização.

Esses padrões se aplicam à engine do jogo. O editor tem requisitos gráficos próprios. Consulte as perguntas frequentes abaixo para solucionar problemas do editor.

## FAQ
:[Linux FAQ](../shared/linux-faq.md)
