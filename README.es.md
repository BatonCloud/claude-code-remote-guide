# Claude Code y Codex en remoto: 5 formas de mantenerlos en marcha y revisarlos desde el teléfono

[English](README.md) · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · **Español** · [Italiano](README.it.md)

Lanzaste una tarea larga en Claude Code (o en Codex) y ahora tienes que irte de tu escritorio. Esta guía compara las cinco formas prácticas de mantener el agente trabajando y revisar su avance desde el teléfono u otro equipo, con los comandos exactos para cada una.

Todo lo que aparece aquí sale de la documentación enlazada al final de cada sección y se comprobó en diciembre de 2026. Las funciones cambian; si algo está desactualizado, abre un issue.

> **Aviso de transparencia:** esta guía la mantiene [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=es), que es la opción 5 de más abajo. Las opciones 1 a 4 no tienen nada que ver con nosotros, y hemos intentado describir todas las opciones de forma equilibrada. Las correcciones son bienvenidas.

## Resumen

| | Sigue funcionando con el portátil cerrado | Funciona con Codex | Tu propia clave de API | Qué necesitas |
|---|---|---|---|---|
| 1. Remote Control | No (tu equipo tiene que seguir encendido) | No | No | Un plan de pago de Claude |
| 2. Sesiones en la nube (Claude Code on the web) | Sí | No | No | Un plan de pago de Claude |
| 3. Tu propio equipo + SSH + tmux | No (tu equipo tiene que seguir encendido) | Sí | Sí | Reenvío de puertos o una VPN para acceder desde fuera |
| 4. Un VPS + SSH + tmux | Sí | Sí | Sí | Un servidor que configuras y mantienes tú |
| 5. Un servidor de agentes alojado (p. ej., BatonCloud) | Sí | Sí | Sí | Un plan de pago mensual |

**Elección rápida:**
- Tienes un plan de Claude y tu equipo se queda encendido → **1. Remote Control**.
- Tienes un plan de Claude y quieres cerrar el portátil → **2. Sesiones en la nube**.
- Usas Codex, una clave de API u otras herramientas de terminal → **3**, **4** o **5**, según si tu equipo se queda encendido y si quieres administrar un servidor por tu cuenta.

---

## 1. Remote Control (integrado en Claude Code)

Remote Control conecta la app de Claude en tu teléfono (iOS / Android) o [claude.ai/code](https://claude.ai/code) en el navegador con una sesión de Claude Code **que se ejecuta en tu propio equipo**.

Puedes iniciarlo de cualquiera de estas formas:

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

o escribiendo `/remote-control` (alias `/rc`) dentro de una sesión en curso.

Conviene saber:
- Disponible en los planes Pro, Max, Ultra, Team y Enterprise. **No admite claves de API.** En Team y Enterprise, primero tiene que activarlo un Owner de la organización.
- Tu equipo tiene que seguir encendido y el proceso `claude` tiene que seguir en ejecución. Si el portátil entra en suspensión o se cae la red, Claude Code se vuelve a conectar automáticamente cuando la máquina recupera la conexión.

Fuente: [documentación de Remote Control](https://code.claude.com/docs/en/remote-control)

## 2. Sesiones en la nube (Claude Code on the web)

Una sesión en la nube es una sesión de Claude Code que se ejecuta en infraestructura en la nube (gestionada por Anthropic de forma predeterminada). Sigue funcionando después de cerrar el portátil, y puedes revisarla o darle indicaciones desde cualquier dispositivo.

Dónde abrirla:
- Navegador: [claude.ai/code](https://claude.ai/code)
- Teléfono: la pestaña **Code** de la app de Claude (iOS / Android)
- La app de escritorio de Claude
- Terminal:

```bash
claude --cloud
```

Conviene saber:
- Disponible en Pro, Max, Ultra y Team, y para los usuarios de Enterprise cuya licencia incluya Claude Code.
- El entorno lo gestiona Anthropic y es solo para Claude Code.

Fuentes: [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Descripción general](https://code.claude.com/docs/en/overview)

## 3. Tu propio equipo + SSH + tmux

Ejecuta el agente dentro de tmux en tu propio equipo; luego conéctate por SSH desde el teléfono (con cualquier app de SSH) y vuelve a engancharte a la sesión.

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

Conviene saber:
- Funciona con cualquier herramienta de terminal (Claude Code, Codex u otras) y con tu propia clave de API.
- Tu equipo tiene que seguir encendido. Para acceder desde fuera de la red de tu casa o tu oficina necesitas reenvío de puertos o una VPN, y mantener seguro el SSH es responsabilidad tuya.
- Sin tmux (o una herramienta similar), la sesión del agente termina cuando se corta la conexión SSH.

Fuente: [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. Un VPS + SSH + tmux

Igual que la opción 3, pero en un servidor Linux alquilado, así que tu propio equipo puede estar apagado.

Instala las herramientas en el servidor:

```bash
# Claude Code (native installer)
curl -fsSL https://claude.ai/install.sh | bash
claude --version
claude doctor

# Codex CLI
curl -fsSL https://chatgpt.com/codex/install.sh | sh
# or: npm install -g @openai/codex

# Codex with an API key
printenv OPENAI_API_KEY | codex login --with-api-key
```

Después, usa los comandos de tmux de la opción 3.

Conviene saber:
- Sigue funcionando con el portátil cerrado; funciona con Codex y con tus propias claves de API.
- Configuras y mantienes el servidor tú mismo: actualizaciones del sistema operativo y de seguridad, bastionado de SSH, firewall, copias de seguridad.

Fuentes: [Instalación de Claude Code](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [Iniciar sesión en Codex con una clave de API](https://developers.openai.com/codex/auth)

## 5. Un servidor de agentes alojado (p. ej., BatonCloud)

Un servicio alojado te da un servidor en la nube listo para usar con agentes de programación, así que te ahorras la configuración del servidor de la opción 4.

Lo que ofrece [BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=es), sin adornos:
- Tu propio servidor aislado (microVM) con Claude Code preinstalado; puedes instalar Codex y otras herramientas en el mismo servidor.
- Una terminal en el navegador (desde el plan Standard) que también funciona en el navegador del teléfono; las apps llegarán pronto.
- Puedes usar tu propia clave de API de Anthropic en cualquier plan.
- Los servidores de pago siguen funcionando después de cerrar la página.
- Planes desde $14.9/mes (Lite: chat, archivos y API, **sin terminal**). Para ejecutar Claude Code en la terminal necesitas Standard ($39/mes) o superior.

Es un servicio de pago gestionado por un tercero, no por Anthropic ni por OpenAI.

---

## Chuleta de tmux

| Acción | Comando |
|---|---|
| Nueva sesión con nombre | `tmux new -s <name>` |
| Desconectarse (y dejarla en marcha) | `Ctrl+b` y luego `d` |
| Volver a conectarse | `tmux attach -t <name>` |

## Preguntas frecuentes

**¿Puedo usar una clave de API de Anthropic con Remote Control o con las sesiones en la nube?**
No. Ambos necesitan un plan de pago de Claude. Las opciones 3 a 5 funcionan con tu propia clave de API.

**¿Qué opciones funcionan con Codex?**
Las opciones 3, 4 y 5. Codex CLI funciona en cualquier terminal; las opciones 1 y 2 son funciones de Claude Code.

**¿Puedo revisar las sesiones en la nube desde el navegador del teléfono?**
La documentación menciona los navegadores de escritorio y la app de Claude para iOS y Android. En el teléfono, usa la app de Claude.

## Cómo contribuir

¿Encontraste algo desactualizado o incorrecto? Abre un issue o un pull request, a ser posible con un enlace a la fuente original.

## Licencia

Texto: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude y Claude Code son marcas comerciales de Anthropic; Codex es una marca comercial de OpenAI. Esta guía no tiene ninguna relación con Anthropic ni con OpenAI.
