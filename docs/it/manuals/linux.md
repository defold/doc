---
title: Sviluppo con Defold per la piattaforma Linux
brief: Questo manuale descrive come creare build ed eseguire applicazioni Defold su Linux
---

# Sviluppo per Linux {#linux-development}

Defold supporta Ubuntu dalla versione 24.04 LTS in poi. L'editor per Linux funziona su x86-64. Puoi creare bundle dei giochi sia per x86-64 sia per ARM64.

## Backend grafici {#graphics-backends}

Da Defold 1.14.2, le build per Linux includono per impostazione predefinita Vulkan e un backend OpenGL di riserva. Il motore prova prima Vulkan. Se Vulkan non è disponibile o l'inizializzazione grafica fallisce, prova OpenGL su x86-64 oppure OpenGL ES su ARM64. Nella versione 1.14.1 il backend predefinito è OpenGL su x86-64 e OpenGL ES su ARM64.

Usa **Graphics (Linux)** in un [manifest dell'applicazione](/manuals/app-manifest/#graphics) per selezionare **OpenGL & Vulkan**, **Vulkan** o **OpenGL**. Un motore con un solo backend non può passare a un backend che non include. Anche un argomento esplicito del motore come `--graphics-adapter=vulkan` disabilita il passaggio automatico a un'alternativa.

Nella versione 1.14.2 il runtime Vulkan viene caricato dinamicamente. Anche in assenza del loader Vulkan, il motore che include entrambi i backend può avviarsi con OpenGL. Per usare Vulkan, il sistema deve comunque disporre di un loader Vulkan funzionante e di un driver compatibile. Controlla il log del motore per verificare quale backend è stato selezionato e il motivo di un eventuale errore di inizializzazione.

Queste impostazioni predefinite riguardano il motore di gioco. L'editor ha requisiti grafici propri. Per risolvere eventuali problemi con l'editor, consulta le FAQ qui sotto.

## FAQ
:[Linux FAQ](../shared/linux-faq.md)
