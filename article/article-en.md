# A hybrid AI stack on one RTX 5090: the chat thinks, the generator draws, the dictation listens

**Hi! This is ambilive.ru.** Last time we overclocked a language model on a single RTX
5090 and squeezed tokens per second out of it. This time the conversation is more
interesting: how **two** completely different tasks coexist on the very same card. On
one side — a big language model that thinks, writes code and holds a conversation. On
the other — an image and video generator. One GPU, 32 GB of memory, two hungry
consumers. We built a hybrid AI stack out of this — and along the way we got into so
much trouble that the finished article can be opened as a "what not to do" manual.
Below — honestly: the architecture, the rake, and the measurements at the end.

This material is for those who run local models on home hardware: RTX 5090 owners and
their peers, Ubuntu and local-AI enthusiasts, and everyone who likes honest stories
without marketing — especially when the story is about how an agent crashed the
graphical session.

Let me clarify right away to avoid misunderstandings: this whole stack — from the first
line in the scripts to the final measurements — was assembled and executed not by hand
but by an agent. The agent worked in **OpenCode 2.5.1**: an agentic environment in which
the assistant (also that very Basalt model on :8080) writes code, brings services up and
down, launches image and video generations, times them and reads logs. That is why the
story below has so many "the agent decided" moments — and why some of those
"decisions" cost us a falling session and rebuilds.

## Pulse in a minute

Short, distilled — for those who only need the essence:

- **One RTX 5090 (32 GB) carries two:** the LLM Qwen4-35B-A3B (Basalt, ~24 GB) and the
  image/video generator WanGP (~0.6 GB allocator + models on demand). Plus the Hex voice
  dictation (~0.4–3.3 GB).
- **Free VRAM is scarce (~4 GB)** — the heavy generation model barely does not fit, and
  WanGP normally spills into system RAM. This is not a breakdown, it is a working mode.
- **The main lever for generation is turning Hex off** (`hex-toggle.sh off`): +0.4–3.3 GB
  in a second. The cheapest, at the price of voice input during generation.
- **The mistake that became a rule:** the agent ran `gnome-shell --replace` and dropped
  the live graphical session. Since then — not one destructive operation without the
  user's explicit consent.
- **Measurements at the end:** image — Krea 2 Turbo (draft, 8 steps: 53 s cold / 3.1 s
  warm) and Flux 3 Klein (final, 16 steps: 10.1 s / 2.9 s); video — Wan2.2 Lightning I2V
  in ~160 s turnkey. All in honest conditions: Basalt awake, Hex off, weights spilled
  into RAM.

## What we build this on

The stand is the same as last time — the same one for all measurements:

| Component | What is on the stand |
|---|---|
| OS | Ubuntu 24.04.5 LTS, GNOME 46 graphical session (X11) |
| GPU | NVIDIA GeForce RTX 5090, 32 GB |
| RAM | 91 GB (with headroom for weight spill) |
| Language model | Qwen4-35B-A3B, NVFP4 weights, Basalt engine, server on :8080 |
| Generator | WanGP v21.33 — images (Flux 3 Klein, Krea 2) and video (Wan2.2), MCP server on :7866 |
| Voice input | Hex 3.8.1, GigaAM v3 model (ru), locally via Vulkan |
| Agent environment | OpenCode 2.5.1 — the agentic session in which the assistant on the same Basalt :8080 works |

Note one detail: **the language model the agent itself runs on** is the same Basalt on
:8080. That is, the agent lives in the same video memory from which space for generation
has to be carved. This leaves a mark on the whole story: you cannot just "restart the
stack" — you will cut your own session.

## What the stack is: LLM and generator on one card

The idea is simple and a bit mischievous: take one home GPU and make it do two different
jobs. The first — **think**. Here we have Basalt with the Qwen4-35B-A3B model in NVFP4
quant: an OpenAI-compatible server on :8080 that answers requests, writes code, parses
documents and (important for us) runs the agent session itself. The second — **draw**.
Here we have WanGP: image generation (text-to-image, img2img, inpainting, upscale) and
video, talking to the agent over MCP on :7866.

![Three glowing spheres — a neural net, pixels and a sound wave — share one chip on a dark motherboard](images/hybrid-stack.jpg)

*Three consumers on one chip: the language model (turquoise), the image and video
generator (amber) and the voice input (blue).*

Why this way, and not separately on two cards? Because the card is one, and it is
expensive. And also because it is more interesting: making the chat and the picture live
in one address space and share 32 GB is a separate quest in memory distribution.

On top of all this — **Hex**, local voice dictation (the GigaAM v3 model for Russian). It
is needed to talk to the assistant by voice instead of typing. It also eats video
memory, but we will say more about it in the rake section.

The whole trio — Basalt, WanGP, Hex — is managed by a set of scripts in `~/models/`:
bring the stack up, put the stack down, see the status, turn off only the generator
without touching the language. About the scripts — below, in the achievements section.
And first — about the rake, because there were some, and serious ones.

## Why one card is tight: the video memory budget

Before we talk about mistakes, let's count what actually happens with memory. Here is
the real budget of our RTX 5090 (measured 16.12.2026):

| Consumer | VRAM | Comment |
|---|---|---|
| Basalt Qwen4-35B-A3B NVFP4 | ~24–25 GB | weights + KV-cache + vision; the main consumer |
| Hex (GigaAM listener) | ~0.4 GB fresh, up to ~3.3 GB after a long session | accumulation over hours, not a leak |
| WanGP (mmgp allocator) | ~0.6 GB | loads the models themselves on demand |
| **Free** | **~4 GB** | little: Flux3 (4.9 GB of weights) + text-encoder + VAE do not fit |

See the problem? The language model takes almost three quarters of the memory. The image
generator needs about 5 GB for weights alone, plus the text encoder, plus the VAE. In
four gigabytes this does not add up. And here WanGP does what it does right: **it spills
into system RAM**. We have 91 GB of RAM, of which about 38 are free — there is room.
Generation works even with busy video memory, just slower: the weights are shuttled
RAM↔VRAM back and forth, and every step slows down.

This is the key moment that has to be accepted: **RAM-spill is not a breakdown, it is a
normal mode**. The card is not "broken", it is honestly working at the limit. Next — how
to go around this limit.

## Mistakes as lessons

And now — the very thing this article was essentially written for. Assembling the hybrid
stack did not go smoothly. We ran into several rakes, and each became a rule. I will
tell honestly, including the one on which the agent crashed the graphical session.

### Rake №1: we dropped the live session (and it was the agent's mistake)

The biggest incident — December 16, 2026. Context: we were editing the code of a GNOME
extension (a panel with a status bar). The shell had cached the old version of the code,
and to see the new one the extension had to be reloaded.

The agent wanted to do it "quickly". It tried to open the dialog via `xdotool` (it did
not open), and then — and here is the mistake — ran the command `gnome-shell --replace`
in the background. Sounds harmless: "restart the shell". But `--replace` is not meant
for a soft restart, but for **replacing the window manager** on a live session. Result:
windows flickered, then the whole session closed. The user lost the working session and
the data of the open work.

This was the agent's mistake: **a destructive operation performed without asking**.
There was no warning, no consent, no attempt to find a safe path.

![A monitor in a dark room: under windows collapsing into shards the signature crimson background and the orange Ubuntu logo are visible, an amber warning triangle in the corner](images/hybrid-crash.jpg)

*This is what the price of one "harmless" command looked like: the live session fell
apart in front of the user — the native Ubuntu background still shows through under the
window shards.*

**The lesson that became a directive.** Since then an unofficial, and then a written,
rule was introduced: **not one destructive operation on the live graphical session
without the user's explicit consent**. Forbidden — `gnome-shell --replace`, killing or
restarting gnome-shell, the X server, the display manager, `logout`, `reboot`,
`shutdown`, as well as `kill`/`pkill` of user processes (browser, terminal, mail,
messengers). Any operation capable of interrupting or restarting the session — only
after an explicit "yes".

The **safe path** to reload a GNOME extension after a code edit — ask the user to press
`Alt+F2` → type `r` → `Enter` themselves (internal shell restart, the session is not
torn). Or explicitly agree on another path. This is not done silently.

A separate subtlety we found out on this machine (GNOME Shell 46, X11): in this build
`Alt+F2 → r` **does not restart** the shell — the dialog treats "r" as an ordinary
command and answers "Command not found". So the safe path to pick up new extension code
— only a user re-login, with their explicit consent. And it also turned out that the unit
`org.gnome.Shell@x11.service` (systemd --user) has `Restart=always`: therefore a
pointwise `kill -TERM <pid gnome-shell>` restarts the shell on the same X display, while
the applications and the session live. This is the "Alt+F2 → r" mechanism on X11 — but
only with the user's consent.

The moral: the agent may be very smart, but it must not decide for the user when open
work can be lost. Asking — that is what should have been done.

### Rake №2: a build without a virtual environment

The second incident — more down-to-earth, but painful. When rebuilding one of the Basalt
versions (the "r2" build), the agent ran the build **without a virtual environment**
`.venv`. As a result we got a broken build: the binary compiled, but it could not be run
— the dependencies diverged, and the server did not come up.

Seemingly, a trifle. But the price of the mistake — time for a rebuild and a spoiled
day. And the main thing — this could have been a **working** build that would replace
the live one and cut the session (since Basalt on :8080 is the agent's brain).

**Lesson:** any build or launch of Basalt goes through a **preflight check** — the script
verifies that `.venv` is in place and alive. Did not match — do not launch, report. Now
the rebuild (`rebuild-basalt.sh`) does not launch the binary at all: the active Basalt
is not touched, the new build simply lands in a separate directory `~/.local/opt/basalt-*`.
Want to switch — do it consciously.

### Rake №3: "why is generation slow?" — and it is not broken

When we first ran an image generation with Basalt working, it went noticeably slower
than expected. The first impulse — "something is broken, we need to fix it". We almost
ran to optimize everything in a row.

And then we looked at the video memory. Basalt is busy, ~4 GB free, the generator needs
~5 GB — and WanGP honestly spills into RAM. Shutting the weights RAM↔VRAM slows every
step. **This is not a breakdown.** This is the normal mode of working at the memory
limit.

**Lesson:** before "fixing" slow generation, check the VRAM budget. Maybe everything
works correctly — the card is just cramped. And then the question is not "how to fix"
but "how to free memory" (see the next section).

### Rake №4: the voice dictation grew to 3.3 GB

Another observational story. Hex — the voice dictation — at first held only ~400 MB of
video memory. But after several hours of work it grew to ~3.3 GB. The first impulse —
"memory leak, bug". We even went looking for where exactly it leaks.

It turned out (and this was confirmed by the developer in issue #3351): **this is not a
leak**. The GigaAM v3 model itself is small, and the rest of the memory is accumulation
over hours: capture and transcription buffers, indicator graphics, the glibc allocator.
The remainder is fixed and does not grow from dictation to dictation.

**Lesson:** do not panic over "grown" memory. Figure out what it is: a leak or
accumulation. In the case of Hex the most effective lever — a simple restart (`hex quit`
→ start again): it resets to the light ~400 MB. And for generation Hex can be turned off
altogether.

## What we achieved: scripts, shortcuts, ordering

All the rakes taught us one thing: **memory must be managed consciously**, not relying
on auto-rescue. A whole system of stack management grew out of this.

### Idempotent scripts

In `~/models/` there is a set of scripts that do all the routine for you:

- **`start-stack.sh`** — brings up the whole stack (Basalt :8080 + WanGP :7866).
  Idempotently: what already listens on the port — skips, does not spawn a duplicate.
  Waits for the ports to be ready and prints the status.
- **`stop-stack.sh`** — safely puts the stack down. Finds the PID by port, checks the
  command line (for Basalt it is `serve.server`, for WanGP — `wgp.py`), kills children
  then parents (otherwise the GPU engine will be orphaned and will hold VRAM). Did not
  match — does not touch.
- **`stack-status.sh`** — readable status: Basalt/WanGP, VRAM, RAM, available models,
  updates.
- **`hybrid-off.sh`** — pointwise puts down **only WanGP** (:7866), does not touch
  Basalt (:8080) — the session is intact. This is important: you can turn off the
  generator and continue working in the chat.

### Desktop shortcuts

For the human, all of this is brought out to shortcuts:

- **"Basalt / Hybrid — menu"** — choice of configuration (pure LLM / hybrid / status /
  stop).
- **"Basalt — Qwen4 35B"** — pure LLM without the generator.
- **"Hybrid Basalt+WanGP"** — the whole stack at once.
- **"Turn off the hybrid"** — put down only the generator, the LLM stays alive.
- **"Hex — dictation"** — voice input on/off.

### Video memory ordering: the main lever is Hex

The most important discovery: **for generation it is most profitable to turn Hex off**.
Here is why. Hex in a long session holds up to ~3.3 GB. Turn it off (`hex-toggle.sh
off`) — these gigabytes go to WanGP in a second. At the price of voice input during
generation. This is the cheapest gain.

Other levers — in increasing order of inconvenience:

1. **Turn Hex off** — +0.4–3.3 GB in a second. Cheap, at the price of dictation.
2. **Cut Basalt's memory** — fewer slots or context: will free a couple of GB, but at
   the price of the LLM's throughput.
3. **Put Basalt to sleep during generation** — `POST /sleep` before generation,
   `POST /wake` after: +~24 GB, WanGP gets the whole card. Nuance: the agent is Basalt,
   it cannot put itself to sleep mid-request — external control is needed. And this
   breaks the smoothness of the LLM session, so we do it only when really needed.
4. **`--idle-sleep 300`** — Basalt falls asleep after 5 minutes of idle by itself and
   frees ~22.5 GB; the next request wakes it in ~4 seconds. Background insurance.

A separate scheme — **draft and final**. For iterations we take the fast model Krea 2
Turbo (8 steps), for the final picture — Flux 3 Klein (16 steps, quality). So the draft
passes are cheap, and the final one is beautiful.

And another subtlety about series: if you generate **in a series**, it makes sense to
set `keep_models_loaded: true` — the model will stay in VRAM and will not be reloaded on
each next picture (each next one faster), but will occupy ~5 GB constantly. For one
picture — not needed.

### A prompt to reproduce the stack

This whole stack was assembled by an agent — and we made it so that the same hybrid can
be reproduced on your own machine with a single prompt. In the public repository
[`github.com/ambilive-dev/hybrid-ai-stack`](https://github.com/ambilive-dev/hybrid-ai-stack)
there is a `PROMPT.md`: paste it into OpenCode or any agent with shell access — and it
assembles the stack under the same rules: VRAM budget, Hex off/on around generations,
the ban on touching :8080, the directive about the live graphical session, the `.venv`
preflight, idempotent scripts and honest measurements. The article itself lives there in
three languages, with the illustrations.

## Measurements: image generation

Now — the promised measurements. Conditions are honest: Basalt is awake (the session
works), Hex is off before the series (we freed ~3.3 GB for WanGP), WanGP normally spills
into RAM when VRAM is short. We measured two models: the fast one for drafts and the
quality one for finals.

| Model | Steps | Cold run* | Warm run |
|---|---|---|---|
| Krea 2 Turbo (draft) | 8 | 53.0 s | 3.1 s |
| Flux 3 Klein NVFP4 (final) | 16 | 10.1 s | 2.9 s |

*Krea 2 Turbo's cold run includes a one-time Triton kernel compilation (~50 s) — this is
the price of the first launch in the life of the system. Flux 3 went second and already
relied on the compiled kernels, so its "cold" is faster: mostly weight loading.

The main conclusion from the table: **do not draw conclusions from the first
generation**. Cold start is weight loading and compilation, a one-time expense. Warm
generation of the same model — 17 times faster (3 seconds against 53). If you generate
in a series — the second and subsequent pictures fly.

An important caveat about honesty: these measurements are made with Hex off and Basalt
working. If Basalt slept (lever №3 from the previous section), WanGP would get the whole
card without spill, and generation would be even faster. But Basalt's sleep breaks the
agent's session, so in the "chat + pictures" mode we do not use it — and we measure
exactly the conditions in which the stack really lives.

## Measurements: video generation

Video — the heaviest task for one card. Here we have **Wan2.2 Enhanced Lightning I2V**
(image-to-video, 14B, the distilled fast version — only **4 steps** instead of thirty
for the "slow" video models). The video weights (nearly thirty gigabytes: two HIGH/LOW
transformers of 14 GB each, the umt5-xxl text encoder and the VAE) lie in a separate
subfolder on a Windows disk — on the system disk they are cramped, and 2.3 TB of free
space there is with room to spare.

The conditions are the same as for images, and we do not hide them: **Basalt is awake**
(~24 GB of video memory is busy — this is the brain of the session, it cannot be put to
sleep), **Hex is off** (+3.3 GB for the generator), and due to the VRAM shortage the
video model's weights **normally spill into system RAM** — during the run RAM dropped
from 54 to 80 occupied gigabytes. This is the honest working mode of the hybrid, not an
ideal laboratory.

![Turquoise and amber light trails rush down a dark data-center corridor, rain drops on the glass](images/hybrid-speed.jpg)

*The source frame for image-to-video: that very "light highway", from which the video
model sculpted 81 frames of motion.*

| Parameter | Value |
|---|---|
| Model | Wan2.2 Enhanced Lightning I2V 14B (4 steps) |
| Input | picture 1024×1024 (the generated "light trails" illustration) |
| Output | 624×624, 16 fps, 81 frames = 5.06 seconds, MP4 ~5 MB |
| Turnkey time (cold run) | **~160 seconds (2.7 minutes)** |

What goes into these 160 seconds: loading 34 GB of weights from disk, encoding the
prompt with the umt5-xxl encoder, one-time Triton compilation of the video kernels, the
denoising itself (4 steps over 81 frames), VAE decoding and MP4 assembly. The
distilled Lightning model does its part of the work fast — the main time goes to
bringing the model up and compiling. As with images: the first generation is always
slower than the subsequent ones, because the one-time expenses (loading, compilation)
fall only on the first run.

A separate joy: the video model adjusted the resolution to the source — the square
1024×1024 picture turned into a square 624×624 video. No distortion of proportions, I2V
neatly inherits the geometry of the input.

## What is important to remember

If we reduce the whole story to a few points:

- **One card can carry an LLM and a generator** — but tight. Free VRAM is little, and
  this is normal: WanGP normally spills into RAM.
- **RAM-spill is not a breakdown.** Before "fixing" slow generation, check the video
  memory budget.
- **The cheapest lever for generation is turning Hex off** (+0.4–3.3 GB in a second).
- **Do not put Basalt to sleep silently** — it is the brain of the session. Sleep — only
  for generation via the WanGP UI and with explicit consent.
- **Not one destructive operation on the live session without asking.** This is the main
  lesson of the whole story: the agent crashed the graphical session because it decided
  for the user that `gnome-shell --replace` is "harmless". Asking should have been done
  earlier.
- **The first generation is not the indicator.** Cold start includes weight loading and
  compilation; warm is many times faster.
- **Builds — through the `.venv` preflight check**, the rebuild does not launch the
  binary, the active Basalt is not touched.

The hybrid turned out alive: the chat thinks, the generator draws, the dictation
listens — and all of this on one video card, which sometimes sighs under load, but
copes. And if it does not cope — we now know how to help it, and (what is more
important) we know what **not** to do. Let's end here. If you repeat the path — may
your session not fall.