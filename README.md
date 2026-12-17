# hybrid-ai-stack

A hybrid AI stack that lives on **one NVIDIA RTX 5090 (32 GB)**: an LLM that *thinks*
(Basalt, Qwen4-35B-A3B NVFP4, OpenAI-compatible server on :8080), an image/video
generator that *draws* (WanGP: Flux 3 Klein, Krea 2, Wan2.2, MCP server on :7866) and a
local voice dictation that *listens* (Hex, GigaAM v3).

This repository is the public companion of the article on ambilive.ru: an honest story
about building the hybrid — including the mistakes (the agent crashed the live graphical
session), the VRAM budget, the management scripts and the final measurements.

![Animated cover: RTX 5090 in a dark case — a turquoise neural brain of the language model and an
amber pixel brush of the generator live on one card, with falling snow and a drifting 2027](article/images/hybrid-cover.gif)

## What is inside

- `PROMPT.md` — a prompt for an AI agent to reproduce the hybrid stack on your own
  machine (English / Русский / Español);
- `article/` — the published article in three languages (`article-ru.md`,
  `article-en.md`, `article-es.md`) plus the illustrations;
- measurements and lessons — in the article.

## Architecture in one table

| Consumer | Role | VRAM |
|---|---|---|
| Basalt Qwen4-35B-A3B NVFP4 (:8080) | thinks: chat, code, the agent session itself | ~24–25 GB |
| WanGP (:7866) | draws: images (Flux 3 Klein, Krea 2) and video (Wan2.2) | ~0.6 GB allocator + models on demand |
| Hex (GigaAM v3) | listens: local voice dictation | ~0.4 GB fresh, up to ~3.3 GB after hours |
| **Free** | — | **~4 GB** — the heavy generation model spills into RAM (normal mode) |

## Lessons (the short version)

- **RAM-spill is not a bug.** Check the VRAM budget before "fixing" slow generation.
- **The cheapest lever for generation is turning Hex off** (+0.4–3.3 GB in a second).
- **Never kill the LLM server silently** — it is the brain of the agent session.
- **No destructive operation on a live graphical session without explicit consent.**
  The agent once ran `gnome-shell --replace` and dropped the user's session; since then
  it is a written directive.
- **The first generation is not the indicator.** Cold start loads weights and compiles
  kernels; warm runs are many times faster.

## Measurements (honest conditions: Basalt awake, Hex off, weights spill into RAM)

| Task | Model | Steps | Cold | Warm |
|---|---|---|---|---|
| Image (draft) | Krea 2 Turbo | 8 | 53.0 s | 3.1 s |
| Image (final) | Flux 3 Klein NVFP4 | 16 | 10.1 s | 2.9 s |
| Video I2V | Wan2.2 Enhanced Lightning | 4 | ~160 s (81 frames, 624×624) | — |

## License

MIT.

---

# hybrid-ai-stack (русский)

Гибридный ИИ-стек, живущий на **одной NVIDIA RTX 5090 (32 ГБ)**: языковая модель,
которая *думает* (Basalt, Qwen4-35B-A3B NVFP4, OpenAI-сервер на :8080), генератор
картинок и видео, который *рисует* (WanGP: Flux 3 Klein, Krea 2, Wan2.2, MCP на :7866),
и локальная голосовая диктовка, которая *слушает* (Hex, GigaAM v3).

Этот репозиторий — публичное приложение к статье на ambilive.ru: честная история
сборки гибрида, включая ошибки (агент уронил живую графическую сессию), бюджет
видеопамяти, скрипты управления и замеры в конце.

## Что внутри

- `PROMPT.md` — промпт для ИИ-агента, который воспроизведёт гибрид на вашей машине
  (English / Русский / Español);
- `article/` — опубликованная статья на трёх языках (`article-ru.md`, `article-en.md`,
  `article-es.md`) и иллюстрации;
- замеры и уроки — в статье.

## Архитектура одной таблицей

| Потребитель | Роль | VRAM |
|---|---|---|
| Basalt Qwen4-35B-A3B NVFP4 (:8080) | думает: чат, код, сессия агента | ~24–25 ГБ |
| WanGP (:7866) | рисует: картинки (Flux 3 Klein, Krea 2) и видео (Wan2.2) | ~0,6 ГБ аллокатор + модели по запросу |
| Hex (GigaAM v3) | слушает: локальная диктовка | ~0,4 ГБ свежий, до ~3,3 ГБ за часы |
| **Свободно** | — | **~4 ГБ** — тяжёлая модель генерации переливается в RAM (штатный режим) |

## Уроки (коротко)

- **RAM-spill — не поломка.** Прежде чем «чинить» медленную генерацию, проверь бюджет VRAM.
- **Самый дешёвый рычаг под генерацию — выключить Hex** (+0,4–3,3 ГБ за секунду).
- **Никогда не усыпляй LLM-сервер молча** — это мозг сессии агента.
- **Ни одной разрушающей операции с живой сессией без явного согласия.** Агент однажды
  запустил `gnome-shell --replace` и уронил сессию пользователя; с тех пор это
  записанная директива.
- **Первая генерация — не показатель.** Холодный старт грузит веса и компилирует ядра;
  тёплый в разы быстрее.

## Замеры (честные условия: Basalt бодрствует, Hex выключен, веса лились в RAM)

| Задача | Модель | Шаги | Холодный | Тёплый |
|---|---|---|---|---|
| Картинка (черновик) | Krea 2 Turbo | 8 | 53,0 с | 3,1 с |
| Картинка (чистовой) | Flux 3 Klein NVFP4 | 16 | 10,1 с | 2,9 с |
| Видео I2V | Wan2.2 Enhanced Lightning | 4 | ~160 с (81 кадр, 624×624) | — |

## Лицензия

MIT.

---

# hybrid-ai-stack (español)

Un stack de IA híbrido que vive en **una sola NVIDIA RTX 5090 (32 GB)**: un LLM que
*piensa* (Basalt, Qwen4-35B-A3B NVFP4, servidor OpenAI-compatible en :8080), un
generador de imágenes/vídeo que *dibuja* (WanGP: Flux 3 Klein, Krea 2, Wan2.2, servidor
MCP en :7866) y un dictado por voz local que *escucha* (Hex, GigaAM v3).

Este repositorio es el acompañamiento público del artículo en ambilive.ru: una historia
honesta sobre la construcción del híbrido — incluidos los errores (el agente tiró la
sesión gráfica viva), el presupuesto de VRAM, los scripts de gestión y las mediciones
finales.

## Qué hay dentro

- `PROMPT.md` — un prompt para un agente de IA que reproduzca el stack híbrido en tu
  propia máquina (English / Русский / Español);
- `article/` — el artículo publicado en tres idiomas (`article-ru.md`, `article-en.md`,
  `article-es.md`) más las ilustraciones;
- mediciones y lecciones — en el artículo.

## Arquitectura en una tabla

| Consumidor | Rol | VRAM |
|---|---|---|
| Basalt Qwen4-35B-A3B NVFP4 (:8080) | piensa: chat, código, la sesión del agente | ~24–25 GB |
| WanGP (:7866) | dibuja: imágenes (Flux 3 Klein, Krea 2) y vídeo (Wan2.2) | ~0,6 GB asignador + modelos bajo demanda |
| Hex (GigaAM v3) | escucha: dictado por voz local | ~0,4 GB fresco, hasta ~3,3 GB tras horas |
| **Libre** | — | **~4 GB** — el modelo pesado de generación se derrama a RAM (modo normal) |

## Lecciones (en corto)

- **RAM-spill no es un bug.** Antes de «arreglar» una generación lenta, revisa el
  presupuesto de VRAM.
- **La palanca más barata para generar es apagar Hex** (+0,4–3,3 GB en un segundo).
- **Nunca duermas el servidor LLM en silencio** — es el cerebro de la sesión del agente.
- **Ninguna operación destructiva sobre una sesión gráfica viva sin consentimiento
  explícito.** El agente ejecutó una vez `gnome-shell --replace` y tiró la sesión del
  usuario; desde entonces es una directiva escrita.
- **La primera generación no es el indicador.** El arranque en frío carga pesos y
  compila kernels; los cálidos son muchos más rápidos.

## Mediciones (condiciones honestas: Basalt despierto, Hex apagado, pesos derramados a RAM)

| Tarea | Modelo | Pasos | Frío | Caliente |
|---|---|---|---|---|
| Imagen (borrador) | Krea 2 Turbo | 8 | 53,0 s | 3,1 s |
| Imagen (final) | Flux 3 Klein NVFP4 | 16 | 10,1 s | 2,9 s |
| Vídeo I2V | Wan2.2 Enhanced Lightning | 4 | ~160 s (81 frames, 624×624) | — |

## Licencia

MIT.