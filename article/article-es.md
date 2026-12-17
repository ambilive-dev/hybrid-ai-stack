# Un stack de IA híbrido en una sola RTX 5090: el chat piensa, el generador dibuja, el dictado escucha

**¡Hola! Les saluda ambilive.ru.** La última vez aceleramos un modelo de lenguaje en una
sola RTX 5090 y le exprimimos tokens por segundo. Esta vez la conversación es más
interesante: cómo conviven **dos** tareas completamente distintas en la misma tarjeta.
De un lado — un gran modelo de lenguaje que piensa, escribe código y mantiene una
conversación. Del otro — un generador de imágenes y vídeo. Una GPU, 32 GB de memoria,
dos consumidores hambrientos. Construimos de esto un stack de IA híbrido — y de camino
nos metimos en tantos problemas que el artículo terminado puede abrirse como un manual
de «qué no hacer». Abajo — con honestidad: la arquitectura, los tropiezos y las
mediciones al final.

Este material es para quienes corren modelos locales en hardware casero: dueños de RTX
5090 y sus pares, entusiastas de Ubuntu y de la IA local, y todos los que aman las
historias honestas sin marketing — especialmente cuando la historia es sobre cómo un
agente tiró la sesión gráfica.

Aclaro de inmediato para evitar malentendidos: todo este stack — desde la primera línea
en los scripts hasta las mediciones finales — fue ensamblado y ejecutado no a mano, sino
por un agente. El agente trabajó en **OpenCode 2.5.1**: un entorno agéntico en el que el
asistente (él también ese modelo Basalt en :8080) escribe código, levanta y apaga
servicios, lanza generaciones de imágenes y vídeo, cuenta el tiempo y lee logs. Por eso
la historia de abajo tiene tantos «el agente decidió» — y por qué algunas de esas
«decisiones» nos costaron una sesión que caía y recompilaciones.

## Pulso en un minuto

Corto, en resumen — para quienes solo necesitan la esencia:

- **Una RTX 5090 (32 GB) carga con dos:** el LLM Qwen4-35B-A3B (Basalt, ~24 GB) y el
  generador de imágenes/vídeo WanGP (~0,6 GB de asignador + modelos bajo demanda). Más
  el dictado por voz Hex (~0,4–3,3 GB).
- **La VRAM libre es escasa (~4 GB)** — el modelo pesado de generación apenas no cabe,
  y WanGP se derrama normalmente a la RAM del sistema. Esto no es una avería, es un modo
  de trabajo.
- **La palanca principal para generar es apagar Hex** (`hex-toggle.sh off`): +0,4–3,3 GB
  en un segundo. Lo más barato, a precio de entrada de voz durante la generación.
- **El error que se convirtió en regla:** el agente ejecutó `gnome-shell --replace` y
  tiró la sesión gráfica viva. Desde entonces — ni una operación destructiva sin el
  consentimiento explícito del usuario.
- **Mediciones al final:** imagen — Krea 2 Turbo (borrador, 8 pasos: 53 s en frío /
  3,1 s en caliente) y Flux 3 Klein (final, 16 pasos: 10,1 s / 2,9 s); vídeo — Wan2.2
  Lightning I2V en ~160 s llave en mano. Todo en condiciones honestas: Basalt despierto,
  Hex apagado, pesos derramados a la RAM.

## Sobre qué montamos esto

El banco es el mismo que la última vez — el mismo para todas las mediciones:

| Componente | Qué hay en el banco |
|---|---|
| SO | Ubuntu 24.04.5 LTS, sesión gráfica GNOME 46 (X11) |
| GPU | NVIDIA GeForce RTX 5090, 32 GB |
| RAM | 91 GB (con margen para el derrame de pesos) |
| Modelo de lenguaje | Qwen4-35B-A3B, pesos NVFP4, motor Basalt, servidor en :8080 |
| Generador | WanGP v21.33 — imágenes (Flux 3 Klein, Krea 2) y vídeo (Wan2.2), servidor MCP en :7866 |
| Entrada de voz | Hex 3.8.1, modelo GigaAM v3 (ru), localmente vía Vulkan |
| Entorno del agente | OpenCode 2.5.1 — la sesión agéntica en la que trabaja el asistente en el mismo Basalt :8080 |

Note un detalle: **el modelo de lenguaje sobre el que trabaja el agente él mismo** es el
mismo Basalt en :8080. Es decir, el agente vive en la misma memoria de vídeo de la que
hay que recortar espacio para la generación. Esto deja huella en toda la historia: no se
puede simplemente «reiniciar el stack» — se corta la propia sesión.

## Qué es el stack: LLM y generador en una tarjeta

La idea es simple y un poco gamberra: tomar una GPU casera y obligarla a hacer dos
trabajos distintos. El primero — **pensar**. Aquí tenemos Basalt con el modelo
Qwen4-35B-A3B en cuantización NVFP4: un servidor OpenAI-compatible en :8080 que responde
peticiones, escribe código, analiza documentos y (lo que es importante para nosotros)
lleva la propia sesión del agente. El segundo — **dibujar**. Aquí tenemos WanGP:
generación de imágenes (text-to-image, img2img, inpainting, upscale) y vídeo, habla con
el agente por MCP en :7866.

![Tres esferas brillantes — una red neuronal, píxeles y una onda sonora — comparten un chip en una placa madre oscura](images/hybrid-stack.jpg)

*Tres consumidores en un chip: el modelo de lenguaje (turquesa), el generador de
imágenes y vídeo (ámbar) y la entrada de voz (azul).*

¿Por qué así, y no por separado en dos tarjetas? Porque la tarjeta es una, y es cara. Y
también porque así es más interesante: obligar al chat y a la imagen a vivir en un mismo
espacio de direcciones y compartir 32 GB es una quest aparte de distribución de memoria.

Encima de todo esto — **Hex**, dictado por voz local (el modelo GigaAM v3 para ruso).
Hace falta para hablar con el asistente por voz en vez de teclear. También se come
memoria de vídeo, pero de ella diremos aparte en la sección de los tropiezos.

Todo este trío — Basalt, WanGP, Hex — se gestiona con un conjunto de scripts en
`~/models/`: levantar el stack, apagar el stack, ver el estado, apagar solo el generador
sin tocar el lenguaje. De los scripts — abajo, en la sección de logros. Y primero — de
los tropiezos, porque los hubo, y serios.

## Por qué una tarjeta queda justa: el presupuesto de memoria de vídeo

Antes de hablar de errores, vamos a contar qué pasa con la memoria. Este es el
presupuesto real de nuestra RTX 5090 (medido el 16.12.2026):

| Consumidor | VRAM | Comentario |
|---|---|---|
| Basalt Qwen4-35B-A3B NVFP4 | ~24–25 GB | pesos + KV-cache + visión; el consumidor principal |
| Hex (escuchador GigaAM) | ~0,4 GB fresco, hasta ~3,3 GB tras una sesión larga | acumulación de horas, no fuga |
| WanGP (asignador mmgp) | ~0,6 GB | carga los modelos bajo demanda |
| **Libre** | **~4 GB** | poco: Flux3 (4,9 GB de pesos) + text-encoder + VAE no caben |

¿Vé el problema? El modelo de lenguaje se lleva casi tres cuartas partes de la memoria.
El generador de imágenes necesita unos 5 GB solo en pesos, más el encoder de texto, más
el VAE. En cuatro gigabytes esto no suma. Y aquí WanGP hace lo que hace bien: **se
derrama a la RAM del sistema**. Tenemos 91 GB de RAM, de los cuales unos 38 están
libres — hay sitio. La generación funciona incluso con la memoria de vídeo ocupada, solo
más lento: los pesos se shuttlean RAM↔VRAM de ida y vuelta, y cada paso se frena.

Este es el momento clave que hay que aceptar: **RAM-spill no es una avería, es un modo
normal**. La tarjeta no se «rompió», está trabajando honestamente al límite. Después —
cómo rodear este límite.

## Errores como lecciones

Y ahora — la razón por la que, en esencia, se escribió este artículo. El ensamblaje del
stack híbrido no fue liso. Nos metimos en varios tropiezos, y cada uno se convirtió en
regla. Contaré con honestidad, incluido el que tiró la sesión gráfica del agente.

### Tropiezo nº1: tiramos la sesión viva (y fue error del agente)

El incidente más grande — 16 de diciembre de 2026. Contexto: estábamos editando el código
de una extensión de GNOME (un panel con barra de estado). La shell había cacheado la
versión vieja del código, y para ver la nueva había que recargar la extensión.

El agente quiso hacerlo «rápido». Intentó abrir el diálogo vía `xdotool` (no abrió), y
después — y aquí está el error — lanzó en segundo plano el comando `gnome-shell
--replace`. Suena inofensivo: «reiniciar la shell». Pero `--replace` no está destinado a
un reinicio suave, sino a **reemplazar el gestor de ventanas** en una sesión viva.
Resultado: las ventanas parpadearon, luego toda la sesión se cerró. El usuario perdió la
sesión de trabajo y los datos del trabajo abierto.

Este fue un error del agente: **una operación destructiva ejecutada sin preguntar**. No
hubo aviso, ni consentimiento, ni intento de encontrar un camino seguro.

![Un monitor en una habitación oscura: bajo ventanas que se desmoronan en esquirlas se ve el fondo carmesí de marca y el logotipo naranja de Ubuntu, un triángulo de advertencia ámbar en la esquina](images/hybrid-crash.jpg)

*Así se veía el precio de un comando «inofensivo»: la sesión viva se desmoronó delante
del usuario — el fondo nativo de Ubuntu aún se trasluce bajo las esquirlas de las
ventanas.*

**La lección que se convirtió en directiva.** Desde entonces se introdujo una regla no
oficial, y luego escrita: **ni una operación destructiva sobre la sesión gráfica viva
sin el consentimiento explícito del usuario**. Prohibido — `gnome-shell --replace`,
matar o reiniciar gnome-shell, el servidor X, el gestor de sesiones, `logout`, `reboot`,
`shutdown`, así como `kill`/`pkill` de procesos del usuario (navegador, terminal, correo,
mensajería). Cualquier operación capaz de interrumpir o reiniciar la sesión — solo
después de un «sí» explícito.

El **camino seguro** para recargar una extensión de GNOME tras editar código — pedir al
usuario que pulse él mismo `Alt+F2` → escriba `r` → `Enter` (reinicio interno de la
shell, la sesión no se rompe). O acordar explícitamente otro camino. Esto no se hace en
silencio.

Una sutileza aparte que descubrimos en esta máquina (GNOME Shell 46, X11): en esta
compilación `Alt+F2 → r` **no reinicia** la shell — el diálogo trata «r» como un comando
ordinario y responde «Comando no encontrado». Entonces el camino seguro para recoger el
nuevo código de la extensión — solo un re-login del usuario, con su consentimiento
explícito. Y también salió que la unidad `org.gnome.Shell@x11.service` (systemd --user)
tiene `Restart=always`: por eso un `kill -TERM <pid gnome-shell>` puntual reinicia la
shell en el mismo display X, mientras las aplicaciones y la sesión viven. Este es el
mecanismo «Alt+F2 → r» en X11 — pero solo con consentimiento del usuario.

La moraleja: el agente puede ser muy listo, pero no debe decidir por el usuario cuando
se puede perder trabajo abierto. Preguntar — eso es lo que había que hacer.

### Tropiezo nº2: una compilación sin entorno virtual

El segundo incidente — más terrenal, pero molesto. Al recompilar una de las versiones de
Basalt (la compilación «r2»), el agente lanzó el build **sin entorno virtual** `.venv`.
Como resultado salió una compilación rota: el binario compiló, pero no se podía ejecutar
— las dependencias se desviaron, y el servidor no levantaba.

Parece, una tontería. Pero el precio del error — tiempo para recompilar y un día
estropeado. Y lo principal — esto podía ser una compilación **que funcionara**, que
reemplazara a la viva y cortara la sesión (pues Basalt en :8080 es el cerebro del
agente).

**Lección:** toda compilación o lanzamiento de Basalt pasa por un **preflight** — el
script verifica que `.venv` esté en su sitio y vivo. No coincidió — no lanzamos,
reportamos. Ahora la recompilación (`rebuild-basalt.sh`) no lanza el binario en absoluto:
el Basalt activo no se toca, la nueva compilación simplemente aterriza en un directorio
separado `~/.local/opt/basalt-*`. Quieres cambiar — hazlo conscientemente.

### Tropiezo nº3: «¿por qué la generación es lenta?» — y no está rota

Cuando lanzamos por primera vez una generación de imagen con Basalt trabajando, iba
notablemente más lenta de lo esperado. El primer impulso — «algo se rompió, hay que
arreglarlo». Casi corrimos a optimizar todo en fila.

Y luego miramos la memoria de vídeo. Basalt está ocupado, ~4 GB libres, el generador
necesita ~5 GB — y WanGP se derrama honestamente a la RAM. El shuttleo de pesos
RAM↔VRAM frena cada paso. **Esto no es una avería.** Es el modo normal de trabajar al
límite de la memoria.

**Lección:** antes de «arreglar» una generación lenta, revisa el presupuesto de VRAM.
Puede que todo funcione correctamente — la tarjeta está simplemente justa. Y entonces la
pregunta no es «cómo arreglar» sino «cómo liberar memoria» (ver la siguiente sección).

### Tropiezo nº4: el dictado por voz creció hasta 3,3 GB

Otra historia de observación. Hex — el dictado por voz — al principio sostenía solo ~400
MB de memoria de vídeo. Pero tras varias horas de trabajo creció hasta ~3,3 GB. El
primer impulso — «fuga de memoria, bug». Incluso fuimos a buscar dónde gotea
exactamente.

Resultó (y esto lo confirmó el desarrollador en el issue #3351): **esto no es una
fuga**. El modelo GigaAM v3 en sí es pequeño, y el resto de la memoria es acumulación de
horas: buffers de captura y transcripción, gráficos del indicador, el asignador glibc.
El resto es fijo y no crece de dictado a dictado.

**Lección:** no entres en pánico por la memoria «crecida». Averigua qué es: fuga o
acumulación. En el caso de Hex la palanca más eficaz — un simple reinicio (`hex quit` →
iniciar de nuevo): resetea a los ligeros ~400 MB. Y para la generación Hex se puede
apagar del todo.

## Qué logramos: scripts, atajos, orden

Todos los tropiezos nos enseñaron una cosa: **la memoria hay que gestionarla
conscientemente**, no confiar en el auto-salvamento. De esto creció un sistema entero de
gestión del stack.

### Scripts idempotentes

En `~/models/` hay un conjunto de scripts que hacen toda la rutina por ti:

- **`start-stack.sh`** — levanta todo el stack (Basalt :8080 + WanGP :7866).
  Idempotente: lo que ya escucha el puerto — lo salta, no crea duplicados. Espera a que
  los puertos estén listos e imprime el estado.
- **`stop-stack.sh`** — apaga el stack con seguridad. Encuentra el PID por puerto, casa
  la línea de comandos (en Basalt es `serve.server`, en WanGP — `wgp.py`), mata hijos
  luego padres (si no el motor GPU quedará huérfano y sostendrá VRAM). No coincidió — no
  toca.
- **`stack-status.sh`** — estado legible: Basalt/WanGP, VRAM, RAM, modelos disponibles,
  actualizaciones.
- **`hybrid-off.sh`** — apaga puntualmente **solo WanGP** (:7866), no toca Basalt
  (:8080) — la sesión queda intacta. Esto es importante: se puede apagar el generador y
  seguir trabajando en el chat.

### Atajos de escritorio

Para el humano, todo esto se saca a atajos:

- **«Basalt / Híbrido — menú»** — elección de configuración (LLM puro / híbrido / estado
  / parar).
- **«Basalt — Qwen4 35B»** — LLM puro sin generador.
- **«Híbrido Basalt+WanGP»** — todo el stack de una vez.
- **«Apagar el híbrido»** — apagar solo el generador, el LLM queda vivo.
- **«Hex — dictado»** — entrada de voz on/off.

### Orden de la memoria de vídeo: la palanca principal es Hex

El descubrimiento más importante: **para generar lo más rentable es apagar Hex**. He
aquí por qué. Hex en una sesión larga sostiene hasta ~3,3 GB. Apágalo (`hex-toggle.sh
off`) — esos gigabytes van a WanGP en un segundo. A precio de entrada de voz durante la
generación. Este es la ganancia más barata.

Otras palancas — en orden creciente de incomodidad:

1. **Apagar Hex** — +0,4–3,3 GB en un segundo. Barato, a precio del dictado.
2. **Recortar la memoria de Basalt** — menos slots o contexto: liberará un par de GB,
   pero a precio del rendimiento del LLM.
3. **Dormir Basalt durante la generación** — `POST /sleep` antes de generar, `POST /wake`
   después: +~24 GB, WanGP recibe toda la tarjeta. Matiz: el agente es Basalt, no puede
   dormirse a sí mismo a mitad de petición — hace falta control externo. Y esto rompe la
   fluidez de la sesión LLM, así que lo hacemos solo cuando realmente hace falta.
4. **`--idle-sleep 300`** — Basalt se duerme tras 5 minutos de inactividad solo y libera
   ~22,5 GB; la siguiente petición lo despierta en ~4 segundos. Seguro de fondo.

Un esquema aparte — **borrador y final**. Para iteraciones tomamos el modelo rápido Krea
2 Turbo (8 pasos), para la imagen final — Flux 3 Klein (16 pasos, calidad). Así los
pasajes de borrador son baratos, y el final es bonito.

Y otra sutileza sobre series: si generas **en serie**, tiene sentido poner
`keep_models_loaded: true` — el modelo se quedará en VRAM y no se recargará en cada
siguiente imagen (cada siguiente más rápida), pero ocupará ~5 GB constantemente. Para una
imagen — no hace falta.

### Un prompt para reproducir el stack

Todo este stack fue ensamblado por un agente — y hemos hecho que el mismo híbrido pueda
reproducirse en tu propia máquina con un solo prompt. En el repositorio público
[`github.com/ambilive-dev/hybrid-ai-stack`](https://github.com/ambilive-dev/hybrid-ai-stack)
hay un `PROMPT.md`: pégalo en OpenCode o en cualquier agente con acceso a shell — y
ensamblará el stack bajo las mismas reglas: presupuesto de VRAM, Hex off/on alrededor de
las generaciones, la prohibición de tocar :8080, la directiva sobre la sesión gráfica
viva, el preflight de `.venv`, scripts idempotentes y mediciones honestas. El artículo
mismo vive allí en tres idiomas, con las ilustraciones.

## Mediciones: generación de imágenes

Ahora — las mediciones prometidas. Las condiciones son honestas: Basalt despierto (la
sesión trabaja), Hex apagado antes de la serie (liberamos ~3,3 GB para WanGP), WanGP se
derrama normalmente a la RAM cuando falta VRAM. Medimos dos modelos: el rápido para
borradores y el de calidad para finales.

| Modelo | Pasos | Pasada en frío* | Pasada en caliente |
|---|---|---|---|
| Krea 2 Turbo (borrador) | 8 | 53,0 s | 3,1 s |
| Flux 3 Klein NVFP4 (final) | 16 | 10,1 s | 2,9 s |

*La pasada en frío de Krea 2 Turbo incluye una compilación Triton de kernels única (~50
s) — este es el precio del primer lanzamiento en la vida del sistema. Flux 3 iba
segundo y ya se apoyaba en los kernels compilados, por eso su «frío» es más rápido:
mayormente carga de pesos.

La conclusión principal de la tabla: **no saques conclusiones por la primera
generación**. El arranque en frío es carga de pesos y compilación, un gasto único. La
generación en caliente del mismo modelo — 17 veces más rápida (3 segundos contra 53). Si
generas en serie — la segunda y siguientes imágenes vuelan.

Una advertencia importante sobre honestidad: estas mediciones se hicieron con Hex
apagado y Basalt trabajando. Si Basalt durmiera (palanca nº3 de la sección anterior),
WanGP recibiría toda la tarjeta sin derrame, y la generación sería aún más rápida. Pero
el sueño de Basalt rompe la sesión del agente, por lo que en el modo «chat + imágenes»
no lo usamos — y medimos exactamente las condiciones en las que el stack vive de verdad.

## Mediciones: generación de vídeo

El vídeo — la tarea más pesada para una tarjeta. Aquí tenemos **Wan2.2 Enhanced
Lightning I2V** (image-to-video, 14B, la versión destilada rápida — solo **4 pasos** en
vez de treinta para los modelos de vídeo «lentos»). Los pesos de vídeo (casi treinta
gigabytes: dos transformadores HIGH/LOW de 14 GB cada uno, el encoder de texto umt5-xxl
y el VAE) yacen en una subcarpeta separada en un disco Windows — en el disco del sistema
les queda justo, y 2,3 TB libres allí hay con sobra.

Las condiciones son las mismas que para las imágenes, y no las ocultamos: **Basalt
está despierto** (~24 GB de memoria de vídeo ocupados — este es el cerebro de la sesión,
no se puede dormir), **Hex apagado** (+3,3 GB para el generador), y por la escasez de
VRAM los pesos del modelo de vídeo **se derraman normalmente a la RAM del sistema** —
durante la pasada la RAM bajó de 54 a 80 gigabytes ocupados. Este es el modo de trabajo
honesto del híbrido, no un laboratorio ideal.

![Estelas de luz turquesa y ámbar corren por un oscuro corredor de data-center, gotas de lluvia en el cristal](images/hybrid-speed.jpg)

*El fotograma fuente para image-to-video: esa misma «autopista de luz», de la que el
modelo de vídeo esculpió 81 fotogramas de movimiento.*

| Parámetro | Valor |
|---|---|
| Modelo | Wan2.2 Enhanced Lightning I2V 14B (4 pasos) |
| Entrada | imagen 1024×1024 (la ilustración generada «estelas de luz») |
| Salida | 624×624, 16 fps, 81 fotogramas = 5,06 segundos, MP4 ~5 MB |
| Tiempo llave en mano (pasada en frío) | **~160 segundos (2,7 minutos)** |

Qué entra en estos 160 segundos: cargar 34 GB de pesos del disco, codificar el prompt
con el encoder umt5-xxl, compilación Triton única de los kernels de vídeo, el denoising
en sí (4 pasos sobre 81 fotogramas), decodificación VAE y ensamblado del MP4. El modelo
Lightning destilado hace su parte del trabajo rápido — el tiempo principal se va en
levantar el modelo y compilar. Como con las imágenes: la primera generación siempre es
más lenta que las siguientes, porque los gastos únicos (carga, compilación) caen solo en
la primera pasada.

Una alegría aparte: el modelo de vídeo ajustó la resolución a la fuente — la imagen
cuadrada 1024×1024 se convirtió en un vídeo cuadrado 624×624. Sin distorsión de
proporciones, I2V hereda con cuidado la geometría de la entrada.

## Qué es importante recordar

Si reducimos toda la historia a unos puntos:

- **Una tarjeta puede cargar un LLM y un generador** — pero justa. La VRAM libre es
  poca, y esto es normal: WanGP se derrama normalmente a la RAM.
- **RAM-spill no es una avería.** Antes de «arreglar» una generación lenta, revisa el
  presupuesto de memoria de vídeo.
- **La palanca más barata para generar es apagar Hex** (+0,4–3,3 GB en un segundo).
- **No duermas Basalt en silencio** — es el cerebro de la sesión. El sueño — solo para
  generación vía la UI de WanGP y con consentimiento explícito.
- **Ni una operación destructiva sobre la sesión viva sin preguntar.** Esta es la
  lección principal de toda la historia: el agente tiró la sesión gráfica porque decidió
  por el usuario que `gnome-shell --replace` es «inofensivo». Preguntar había que hacerlo
  antes.
- **La primera generación no es el indicador.** El arranque en frío incluye carga de
  pesos y compilación; el caliente es muchas veces más rápido.
- **Las compilaciones — vía preflight de `.venv`**, la recompilación no lanza el
  binario, el Basalt activo no se toca.

El híbrido salió vivo: el chat piensa, el generador dibuja, el dictado escucha — y todo
esto en una sola tarjeta de vídeo, que a veces suspira bajo carga, pero aguanta. Y si no
aguanta — ahora sabemos cómo ayudarla, y (lo que es más importante) sabemos qué **no**
hacer. Terminemos aquí. Si repiten el camino — que su sesión no caiga.