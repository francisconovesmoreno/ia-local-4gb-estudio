# Estudio Completo de IA y Vídeo 100% Gratis en 4 GB de VRAM (RTX 3050)

[![Ver Experimento Completo en YouTube](https://img.shields.io/badge/▶%20VER%20PRUEBA%20COMPLETA%20EN%20YOUTUBE-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/vFBf-mFAkTU)

> **¿Se puede sustituir un stack de ~150$/mes en herramientas de IA (ElevenLabs, Runway, HeyGen, CapCut Pro, Descript) usando únicamente un portátil real con 4 GB de VRAM?**  
> En este repositorio comparto los **benchmarks exactos cronometrados**, los **ajustes reales** para no reventar los `4096 MiB` y dónde está el **muro físico real** del hardware modesto.

🎥 **Vídeo completo de 7 minutos con pruebas en vivo:** https://youtu.be/vFBf-mFAkTU  
⚡ **Resumen vertical (29s):** https://youtube.com/shorts/2axV1r183Z0

---

## 📊 Benchmarks reales medidos (`NVIDIA GeForce RTX 3050 Laptop 4096 MiB` + CPU 12 núcleos)

| Pieza del Pipeline | Herramienta Open-Source | Alternativa Nube Sustituida | Ajuste clave para 4 GB VRAM | Resultado real medido | Coste |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Voz clonada (es-ES)** | `Qwen/Qwen3-TTS-12Hz-1.7B-Base` + `NovaSR` | ElevenLabs Creator ($22/mes) / Pro ($99) | `torch.bfloat16` + `attn_implementation="sdpa"` + `repetition_penalty=1.08` + escalado posterior a `48 kHz` | `29.09 s` de audio generados en `195.83 s` (`~6.7×` tiempo real) | **0 €** |
| **Subtítulos palabra/ms** | `faster-whisper` (`small`, CTranslate2) | Subtítulos / Descript ($24/mes) | Ejecución en **CPU `int8`** (**`0 MiB` VRAM** para evitar OOM con el TTS) | `29.09 s` (`104` palabras) transcritos en **`15.58 s`** (`0.0 %` silencio muerto) | **0 €** |
| **Escenas 3D con brillo** | `Blender 4.5 LTS` (`EEVEE Next` + `AgX`) | Runway / Renders cloud ($35–$95/mes) | Modo `--background` exportando secuencia / `WebM VP9` con canal alfa (`yuva420p`) | `150` fotogramas `1080p` en **`100 s`** (`~0.5 s/frame`) | **0 €** |
| **Diagramas matemáticos** | `Manim Community v0.22.1` | After Effects / Motion templates | Render en CPU con fondo transparente (`-t --format=webm`) | Animaciones `1920×1080` completas en **`19–30 s`** | **0 €** |
| **Composición y mezcla** | `HTML/Three.js/ECharts` + `FFmpeg` | CapCut Pro ($20/mes) | Normalización `loudnorm` (`-14 / -16 LUFS`) + ducking automático por voz | Render Short `29.2 s` en **`90–97 s`** (`1080p 30fps`) | **0 €** |

---

## 🛠️ Los 3 ajustes que salvan los 4 GB de VRAM (`4096 MiB`)

1. **Nunca cargues voz y transcripción a la vez en GPU:** si dejas `Whisper` en CUDA junto a un modelo TTS de `1.7B`, Windows pagina por el bus PCIe hacia RAM compartida o lanza *Out of Memory*. Mueve `faster-whisper` a CPU `int8` (`0 MiB VRAM`): corre a casi `2×` más rápido que el tiempo real.
2. **Usa `bfloat16` + `sdpa` nativo en PyTorch:** evita compilar dependencias pesadas como `flash-attn` en Windows y mantiene el pico de `Qwen3-TTS-1.7B` dentro del margen operativo de una portátil de 4 GB.
3. **Sustituye vídeo difusivo pesado (`>8–14B`) por código + Blender EEVEE Next + Manim:** el límite físico real de `4 GB` está en modelos de difusión fotorrealista pesados. Para vídeos técnicos, explicativos o de ciencia, combinar WebGL/HTML determinista + Blender headless con alfa supera en control, nitidez y coste cero.

---

## 💬 Pon a prueba tu tarjeta gráfica

¿Tienes `4 GB`, `6 GB`, `8 GB`, `12 GB` o gráfica integrada?  
Deja tu modelo exacto de GPU en los comentarios de [este vídeo](https://youtu.be/vFBf-mFAkTU): la configuración más votada será el próximo equipo que pongamos al límite en el canal [**@francisconoves**](https://www.youtube.com/@francisconoves).
