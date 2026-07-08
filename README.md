# 💀 CeroTrace | Anti-Forensic Instant Messenger

> **STATUS:** 🛠️ IN ACTIVE DEVELOPMENT (Fase de Pruebas de Stress de Memoria)
> **ARCHITECTURE:** 100% Volatile RAM / Zero-Disk / Anti-Forensic Logic

CeroTrace es una herramienta de resistencia digital diseñada para escenarios de riesgo crítico (periodismo de investigación, operaciones tácticas y evasión de análisis forense local). Rompe el paradigma de la persistencia: si el nodo se apaga o se activa la coacción, la evidencia se evapora.

---

## ⚡ Características Arquitectónicas (En Desarrollo)

* **Kernel de Memoria Protegido:** Implementación de exclusión de Swap (`mlock`) para evitar que los vectores de texto o imágenes toquen el almacenamiento flash.
* **Sobrescritura Activa de Buffers:** Destrucción manual de datos inline (relleno con ceros `0x00`) antes de liberar la memoria, evadiendo ataques de tipo Cold Boot.
* **Invisibilidad Lógica:** Tráfico camuflado mediante túneles inversos temporales y automatizados. Sin IP pública, sin puertos abiertos, sin registros DNS fijos.
* **Blindaje contra Coacción Humana:** Temporizador de inactividad pasiva (Heartbeat Timeout) y contraseñas de coacción con entornos señuelo (*Honey Pots*).

---

## 🧩 Estado del Mapa de Ruta (Roadmap)

- [x] Arquitectura conceptual y modelado de amenazas.
- [x] Cascarón e interfaz de usuario minimalista (HTML5/Tailwind PWA).
- [ ] Implementación de Web Crypto API (Cifrado AES-GCM 256-bit en cliente).
- [ ] Backend core en Node.js (Estructuras volátiles en RAM).
- [ ] Script de despliegue automatizado `install.sh`.

---

## 🛡️ El Desafío

Este repositorio se abrirá al público general una vez concluida la fase beta de auditoría interna de memoria. Si eres analista forense, hacker o entusiasta de la seguridad ofensiva, el guante está lanzado: prepárate para demostrar que puedes extraer un solo byte del almacenamiento físico una vez que el backend sea liberado.
