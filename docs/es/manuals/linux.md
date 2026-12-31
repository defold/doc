---
title: Desarrollo de Defold para la plataforma Linux
brief: Este manual describe cómo crear y ejecutar aplicaciones Defold en Linux
---

# Desarrollo para Linux

Defold es compatible con Ubuntu 24.04 LTS y versiones posteriores. El editor para Linux se ejecuta en x86-64. Puedes empaquetar juegos tanto para x86-64 como para ARM64.

## Backends gráficos {#graphics-backends}

Desde Defold 1.14.2, las builds para Linux incluyen Vulkan y una alternativa OpenGL por defecto. El motor prueba primero Vulkan. Si no está disponible o falla la inicialización gráfica, prueba OpenGL en x86-64 u OpenGL ES en ARM64. En 1.14.1 se usa por defecto OpenGL en x86-64 y OpenGL ES en ARM64.

En un [manifiesto de la aplicación](/manuals/app-manifest/#graphics), usa **Graphics (Linux)** para elegir **OpenGL & Vulkan**, **Vulkan** u **OpenGL**. Si el motor solo incluye un backend, no dispone de otro al que recurrir. Pasar al motor un argumento explícito como `--graphics-adapter=vulkan` también desactiva la selección automática de alternativas.

En la versión 1.14.2, el entorno de ejecución de Vulkan se carga dinámicamente. Si falta el cargador de Vulkan, el motor combinado aún puede arrancar con OpenGL. Para ejecutar el juego con Vulkan, el sistema sigue necesitando un cargador Vulkan funcional y un controlador compatible. Consulta el registro del motor para ver qué backend se eligió y por qué falló un intento de inicialización.

Estos valores predeterminados corresponden al motor del juego. El editor tiene otros requisitos gráficos. Consulta las preguntas frecuentes de más abajo para solucionar problemas con el editor.

## FAQ
:[Linux FAQ](../shared/linux-faq.md)
