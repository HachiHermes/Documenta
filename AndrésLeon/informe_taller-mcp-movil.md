# 📋 Informe Exhaustivo: taller-mcp-movil

## 👤 Autor
**Andrés León** - noelserdna

## 🌐 URL del Proyecto
https://noelserdna.github.io/taller-mcp-movil/

## 📅 Fecha de Tallat
27 de noviembre de 2026 - Madrid Innovation Lab

## 🎯 Descripción General
Repositorio y guía completa sobre cómo conectar modelos de IA (específicamente Claude Code/Anthropic) con dispositivos móviles Android mediante el protocolo **MCP (Model Context Protocol)**. El taller demuestra cómo la IA puede tomar el control de un móvil Android para realizar tareas, probar aplicaciones y acceder a funcionalidades del hardware.

## 📊 Metricas del Repositorio

### Contenido del Sitio Web (18,302 caracteres totales)
- **64 apariciones** de "MCP" - protocolo Model Context Protocol es el eje central
- **20 apariciones** de "Claude Code" - cliente MCP principal utilizado
- **31 menciones** de funcionalidades móviles
- **27 referencias** a servidores y configuración
- **17 menciones** de integración con WordPress
- **6 secciones** de contenido sobre seguridad

### Estructura del Taller (9 Prácticas Principales)

1. **Introducción y Conceptos Base**
   - MCP como "enchufe universal" de la IA
   - Cliente (donde hablas con la IA) vs Servidor (ofrece herramientas)
   - Limitaciones de soluciones anteriores (scrcpy, Voice Assistant, Tasker)

2. **Casos de Uso Principales**
   - Apps sin API: la IA las usa como tú
   - Probar apps propias con una frase
   - Usar lo que solo tiene el móvil: cámara, notificaciones, ubicación

3. **Arquitectura y Componentes**
   - mobile-mcp: servidor en ordenador + adb (10,000+ estrellas GitHub)
   - Android Remote Control MCP: servidor dentro del móvil (código abierto, GPL-3.0)
   - Accesibilidad Android como tecnología habilitante

4. **Requisitos Previos**
   - Claude Code instalado
   - Móvil Android 13 o superior
   - Mismo red Wi-Fi o cable USB
   - Cable USB con datos
   - Usar teléfono secundario recomendado

5. **Parte A: móvil-mcp desde el ordenador**
   - Instalación con brew/winget/apt
   - Configuración adb y depuración USB
   - Mobile MCP desactivando telemetría
   - Método cableado vs inalámbrico

6. **Parte B: Servidor dentro del móvil**
   - Android Remote Control MCP app
   - Broadcast para configurar MCP en el móvil
   - Puerto 8080, binding 0.0.0.0
   - Token de seguridad aleatorio

7. **Prácticas Interactivas (8 prácticas numeradas)**
   - Práctica 1: Montar todo con un prompt a Claude Code
   - Práctica 2: Móvil desbloqueado, IA actúa
   - Práctica 3: Por cable, para no depender de Wi-Fi
   - Práctica 4: Lee el código (notificaciones, apps, datos)
   - Práctica 5-9: Varios escenarios

8. **Experimentos y Demos**
   - Juego del tres en raya MCP
   - Demo WordPress con MCP Adapter
   - Combinação móvil + web + WordPress

9. **Consideraciones de Seguridad**
   - Apagar servidor y depuración USB cuando termines
   - Tokens y contraseñas
   - Herramientas de shell desactivadas
   - Ubicación y micrófono sin conceder
   - Versiones fijadas de mobile-mcp

## 🛠️ Tecnologías y Herramientas

### MCP Protocol
- Estándar abierto para asistentes de IA llamar a herramientas externas
- Dos piezas: Cliente + Servidor
- Funciona como "enchufe universal" a cualquier herramienta

### Servidores MCP
1. **mobile-mcp** (mobile-next/mobile-mcp)
   - Servidor en ordenador, traduce peticiones a adb
   - Más de 10,000 estrellas en GitHub
   - Licencia Apache-2.0
   - Versión revisada: v1.0.20

2. **Android Remote Control MCP** (danielealbano/android-remote-control-mcp)
   - App de Android, servidor dentro del móvil
   - Código abierto, licencia GPL-3.0
   - Versión revisada: v1.13.0
   - Usa servicio de Accesibilidad de Android
   - Acceso por HTTP

### Cliente MCP
- **Claude Code** (Anthropic) - asistente de terminal
- **Claude Desktop** - versión de escritorio
- Compatibles con cualquier servidor MCP

### Hardware y Entorno
- **Móvil:** Android 13 o superior (probado en Redmi Note 10 Pro, MIUI 14)
- **Ordenador:** macOS y Windows 10 (ambos probados)
- **Conexión:** USB preferido sobre Wi-Fi para eventos
- **Herramientas:** adb (Android Debug Bridge), Docker

## 📋 Flujo de Trabajo Completo

### Montar el Taller Completo (Prompt único)
```bash
1. Clona https://github.com/noelserdna/taller-mcp-movil en carpeta vacía
2. Lee CLAUDE.md y README.md
3. Verifica git, adb y Docker instalados
4. Ejecuta bash 1-wordpress.sh (si hace falta, instala Docker Desktop)
5. Conecta móvil por USB, desbloquea, acepta depuración USB
6. Ejecuta prompt de Claude Code para montar todo
```

### Parte A: Desde el ordenador (mobile-mcp)
1. Activar opciones de desarrollador en móvil
2. Aceptar depuración USB
3. `claude mcp add mobile -e MOBILEMCP_DISABLE_TELEMETRY=1 -- npx -y @mobilenext/mobile-mcp@1.0.20`
4. Si es Windows: winget install Google.PlatformTools
5. Si es Mac: brew install --cask android-platform-tools
6. `adb devices` para verificar

### Parte B: Servidor dentro del móvil
1. Generar token: `TOKEN=$(openssl rand -hex 24)`
2. Broadcast configurar la app Android
3. `adb forward tcp:8080 tcp:8080`
4. Acceder por HTTP a localhost:8080

### Juego del Tres en Raya
- URL: https://tres-en-raya-mcp.andresleontest.workers.dev/
- Humano = X (toque manual)
- IA = O (decisiones MCP)
- Demuestra lectura de texto, no píxeles

### Demo WordPress
- MCP Adapter oficial de WordPress
- Combination móvil + web + WordPress
- Flujo: IA prepara borrador, humano publica

## 🔒 Consideraciones de Seguridad

### Lista de Verificación de Seguridad
- [ ] El servidor del móvil exige token
- [ ] Herramientas de shell desactivadas
- [ ] Escucha en 127.0.0.1 (no 0.0.0.0 a menos que sea necesario)
- [ ] Túnel apagado
- [ ] Ubicación y micrófono sin conceder
- [ ] mobile-mcp sin telemetría y con versión fijada

### Recomendaciones Clave
1. **Usar teléfono secundario** si es posible
2. **Cerrar banca, monederos y mensajería** en el móvil personal
3. **Apagar servidor y depuración USB** cuando termine el taller
4. **Quitar adb forward** al finalizar
5. **Quitar servidores MCP** de Claude Code al terminar
6. **Apagar depuración USB** en el teléfono

## 📁 Estructura del Repositorio GitHub

Basado en el contenido del taller, el repositorio likely contiene:
- `README.md` - Introducción y visión general
- `CLAUDE.md` - Prompts y configuración
- `1-wordpress.sh` - Script para WordPress con Docker
- `3-comprobar.sh` - Script de verificación
- Guías paso a paso para cada práctica
- Material de apoyo (glosario, consideraciones de seguridad)

## 🟟 Puntos Fuertes

1. **Documentación práctica** - Tutorials paso a paso funcionales
2. **Múltiples plataformas** - Compatible macOS y Windows
3. **Seguridad consciente** - Consideraciones explícitas de privacidad
4. **Código abierto** - Ambos servidores son open source
5. **Casos de uso reales** - No teórico, aplicaciones concretas
6. **9 prácticas progresivas** - De configuración a experimentación

## 📌 Notables

- **Fecha:** 27 de noviembre de 2026 (último taller en Madrid Innovation Lab)
- **Hardware probado:** Redmi Note 10 Pro (Android 13, MIUI 14)
- **Servidores:** mobile-mcp 1.0.20, Android Remote Control MCP 1.13.0
- **Entorno:** Mac y Windows 10 ambos probados exitosamente
- **Integración:** WordPress MCP Adapter oficial
- **Demostración interactiva:** Juego del tres en raya en tiempo real

## 💡 Conclusiones

El taller **taller-mcp-movil** demuestra que conectar IA con dispositivos móviles ya es una realidad práctica mediante el protocolo MCP. Las dos implementaciones (mobile-mcp y Android Remote Control MCP) ofrecen caminos complementarios:

1. **mobile-mcp** es ideal para configuraciones ordenador-móvil con adb
2. **Android Remote Control MCP** permite tener el servidor dentro del móvil mismo

El protocolo MCP resuelve tres problemas que anteriormente no tenían solución cómoda:
- Controlar apps sin API
- Probar aplicaciones con descripciones naturales
- Acceder a hardware del móvil (cámara, ubicación, notificaciones)

La documentación es exhaustiva, práctica y considera aspectos de seguridad críticos, lo que la hace adecuada tanto para desarrolladores como para usuarios avanzados que desean explorar las capacidades de la IA en dispositivos móviles.

---
*Informe generado basándose en la extracción completa del contenido en https://noelserdna.github.io/taller-mcp-movil/*