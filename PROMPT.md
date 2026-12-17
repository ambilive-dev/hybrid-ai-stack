# PROMPT — reproduce the hybrid AI stack with an agent

A prompt you paste into an AI agent (OpenCode, Claude Code, or any agent with shell
access) to make it assemble the same hybrid stack on your own machine: one GPU serving
an LLM, an image/video generator and voice dictation.

The prompt is given in three languages: English, Русский, Español. Pick yours.

---

## English

You are an agent with shell access on a Linux machine (Ubuntu, GNOME on X11) with a
single NVIDIA RTX 5090 (32 GB VRAM) and plenty of system RAM (90+ GB). Your task:
assemble, verify and measure a hybrid AI stack in which ONE GPU serves three consumers.

Target architecture:

1. **The LLM thinks.** An OpenAI-compatible server with a large quantized model
   (target: Qwen4-35B-A3B in NVFP4, ~24–25 GB VRAM) on port 8080. This server is also
   the brain of your own agent session — treat it as sacred.
2. **The generator draws.** WanGP (MCP server on port 7866) with image models — Flux 3
   Klein NVFP4 (16 steps, finals) and Krea 2 Turbo (8 steps, drafts) — and video
   (Wan2.2 Enhanced Lightning I2V, 4 steps).
3. **Voice listens.** Hex local dictation (GigaAM v3), ~0.4 GB fresh, up to ~3.3 GB
   after hours of use.

Hard rules:

- **VRAM budget:** the LLM takes ~24–25 GB, the generator allocator ~0.6 GB, free ~4 GB.
  The heavy generation model does NOT fit; WanGP spills weights into system RAM. This is
  normal operation, NOT a bug. Never "fix" slow generation before checking the VRAM
  budget.
- **The cheapest lever for generation is turning Hex off** before a generation series
  and on after it (and on failure).
- **Never kill or restart the LLM server on :8080** without explicit user consent — it
  is your own session.
- **No destructive operation on the live graphical session without explicit consent:**
  no `gnome-shell --replace`, no killing user processes, no `logout`/`reboot`/`shutdown`.
  Ask first. (A previous agent ran `gnome-shell --replace` and dropped the user's live
  session; that is why this rule exists.)
- **Builds go through a preflight check** (`.venv` present and alive). A rebuild never
  launches the binary and never touches the active server.
- **Write idempotent management scripts:** `start-stack.sh` (skip what already listens),
  `stop-stack.sh` (match by cmdline, kill children before parents), `stack-status.sh`,
  `hybrid-off.sh` (generator only, LLM untouched), `hex-toggle.sh` (off/on).
- **Measure honestly** with the LLM awake and Hex off: image cold/warm for Krea 2 Turbo
  (8 steps) and Flux 3 Klein (16 steps); video I2V 81 frames. Report cold vs warm and
  explain that cold start includes weight loading and kernel compilation.

Deliverables: the running stack, the scripts, a VRAM budget table, the measurements,
and a list of lessons learned.

---

## Русский

Ты — агент с доступом к шеллу на Linux-машине (Ubuntu, GNOME на X11) с одной видеокартой
NVIDIA RTX 5090 (32 ГБ VRAM) и большим объёмом оперативной памяти (90+ ГБ). Твоя задача:
собрать, проверить и замерить гибридный ИИ-стек, в котором ОДНА видеокарта обслуживает
трёх потребителей.

Целевая архитектура:

1. **Языковая модель думает.** OpenAI-совместимый сервер с большой квантованной моделью
   (цель: Qwen4-35B-A3B в NVFP4, ~24–25 ГБ VRAM) на порту 8080. Этот сервер — также мозг
   твоей собственной агентской сессии; относись к нему как к священному.
2. **Генератор рисует.** WanGP (MCP-сервер на порту 7866) с моделями картинок — Flux 3
   Klein NVFP4 (16 шагов, чистовики) и Krea 2 Turbo (8 шагов, черновики) — и видео
   (Wan2.2 Enhanced Lightning I2V, 4 шага).
3. **Голос слушает.** Hex, локальная диктовка (GigaAM v3), ~0,4 ГБ свежий, до ~3,3 ГБ
   за часы работы.

Жёсткие правила:

- **Бюджет VRAM:** LLM забирает ~24–25 ГБ, аллокатор генератора ~0,6 ГБ, свободно ~4 ГБ.
  Тяжёлая модель генерации НЕ влезает; WanGP штатно переливает веса в оперативную память.
  Это нормальный режим, а НЕ поломка. Никогда не «чини» медленную генерацию, прежде чем
  проверишь бюджет VRAM.
- **Самый дешёвый рычаг под генерацию — выключить Hex** перед серией генераций и включить
  после (и при сбое).
- **Никогда не убивай и не перезапускай LLM-сервер на :8080** без явного согласия
  пользователя — это твоя собственная сессия.
- **Ни одной разрушающей операции с живой графической сессией без явного согласия:**
  никаких `gnome-shell --replace`, убийства процессов пользователя, `logout`/`reboot`/
  `shutdown`. Сначала спроси. (Прошлый агент запустил `gnome-shell --replace` и уронил
  живую сессию пользователя; поэтому это правило существует.)
- **Сборки — через preflight-проверку** (`.venv` на месте и живой). Пересборка не
  запускает бинарник и не трогает активный сервер.
- **Напиши идемпотентные скрипты управления:** `start-stack.sh` (пропускает то, что уже
  слушает), `stop-stack.sh` (сверка по командной строке, детей гасить раньше родителей),
  `stack-status.sh`, `hybrid-off.sh` (только генератор, LLM не трогает), `hex-toggle.sh`
  (off/on).
- **Мерь честно** при бодрствующем LLM и выключенном Hex: картинка холодный/тёплый для
  Krea 2 Turbo (8 шагов) и Flux 3 Klein (16 шагов); видео I2V 81 кадр. Сообщай холодный
  и тёплый и объясняй, что холодный старт включает загрузку весов и компиляцию ядер.

Результаты: работающий стек, скрипты, таблица бюджета VRAM, замеры и список уроков.

---

## Español

Eres un agente con acceso a shell en una máquina Linux (Ubuntu, GNOME en X11) con una
sola NVIDIA RTX 5090 (32 GB de VRAM) y mucha RAM del sistema (90+ GB). Tu tarea:
ensamblar, verificar y medir un stack de IA híbrido donde UNA GPU sirve a tres
consumidores.

Arquitectura objetivo:

1. **El LLM piensa.** Un servidor OpenAI-compatible con un modelo grande cuantizado
   (objetivo: Qwen4-35B-A3B en NVFP4, ~24–25 GB de VRAM) en el puerto 8080. Este servidor
   es también el cerebro de tu propia sesión de agente — trátalo como sagrado.
2. **El generador dibuja.** WanGP (servidor MCP en el puerto 7866) con modelos de imagen
   — Flux 3 Klein NVFP4 (16 pasos, finales) y Krea 2 Turbo (8 pasos, borradores) — y
   vídeo (Wan2.2 Enhanced Lightning I2V, 4 pasos).
3. **La voz escucha.** Dictado local Hex (GigaAM v3), ~0,4 GB fresco, hasta ~3,3 GB tras
   horas de uso.

Reglas duras:

- **Presupuesto de VRAM:** el LLM toma ~24–25 GB, el asignador del generador ~0,6 GB,
  libre ~4 GB. El modelo pesado de generación NO cabe; WanGP derrama pesos a la RAM del
  sistema. Esto es operación normal, NO un bug. Nunca «arregles» una generación lenta
  antes de revisar el presupuesto de VRAM.
- **La palanca más barata para generar es apagar Hex** antes de una serie de generación
  y encenderlo después (y en caso de fallo).
- **Nunca mates ni reinicies el servidor LLM en :8080** sin consentimiento explícito del
  usuario — es tu propia sesión.
- **Ninguna operación destructiva sobre la sesión gráfica viva sin consentimiento
  explícito:** nada de `gnome-shell --replace`, matar procesos del usuario,
  `logout`/`reboot`/`shutdown`. Pregunta primero. (Un agente anterior ejecutó
  `gnome-shell --replace` y tiró la sesión viva del usuario; por eso existe esta regla.)
- **Las compilaciones pasan por un preflight** (`.venv` presente y vivo). Un rebuild
  nunca lanza el binario ni toca el servidor activo.
- **Escribe scripts de gestión idempotentes:** `start-stack.sh` (omite lo que ya escucha),
  `stop-stack.sh` (casa por cmdline, mata hijos antes que padres), `stack-status.sh`,
  `hybrid-off.sh` (solo el generador, LLM intacto), `hex-toggle.sh` (off/on).
- **Mide con honestidad** con el LLM despierto y Hex apagado: imagen frío/caliente para
  Krea 2 Turbo (8 pasos) y Flux 3 Klein (16 pasos); vídeo I2V 81 frames. Reporta frío y
  caliente y explica que el arranque en frío incluye carga de pesos y compilación de
  kernels.

Entregables: el stack funcionando, los scripts, una tabla del presupuesto de VRAM, las
mediciones y una lista de lecciones aprendidas.