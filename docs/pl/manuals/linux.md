---
title: Tworzenie aplikacji Defold na platformie Linux
brief: Ta instrukcja opisuje, jak budować i uruchamiać aplikacje Defold w systemie Linux
---

# Tworzenie dla platformy Linux

Defold obsługuje Ubuntu od wersji 24.04 LTS. Edytor dla Linuksa działa na architekturze x86-64. Gry można pakować zarówno dla x86-64, jak i dla ARM64.

## Backendy graficzne {#graphics-backends}

Od wersji 1.14.2 kompilacje na Linux domyślnie zawierają Vulkan oraz zapasowy backend OpenGL. Silnik próbuje najpierw użyć Vulkan. Jeśli Vulkan jest niedostępny lub uruchomienie grafiki się nie powiedzie, silnik próbuje użyć OpenGL na x86-64 albo OpenGL ES na ARM64. W wersji 1.14.1 domyślny backend to OpenGL na x86-64 i OpenGL ES na ARM64.

W polu **Graphics (Linux)** w [manifeście aplikacji](/manuals/app-manifest/#graphics) wybierz **OpenGL & Vulkan**, **Vulkan** lub **OpenGL**. Silnik z jednym backendem nie może przełączyć się na inny. Jawny argument silnika, np. `--graphics-adapter=vulkan`, również wyłącza automatyczne przełączanie.

W wersji 1.14.2 środowisko Vulkan jest ładowane dynamicznie. Brak programu ładującego Vulkan nie uniemożliwia uruchomienia silnika z oboma backendami przy użyciu zapasowego OpenGL. Do uruchomienia Vulkan nadal potrzebny jest działający program ładujący i zgodny sterownik. W dzienniku silnika sprawdzisz wybrany backend i przyczynę niepowodzenia inicjalizacji.

Te ustawienia domyślne dotyczą silnika gry. Sam edytor ma osobne wymagania graficzne. Wskazówki dotyczące problemów z edytorem znajdziesz w poniższej sekcji pytań i odpowiedzi.

## FAQ
:[FAQ dotyczące Linuksa](../shared/linux-faq.md)
