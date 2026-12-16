# Guía Técnica Reproducible en 4 GB de VRAM (`RTX 3050 Laptop`)

Vídeo explicativo completo (7 min con pruebas cronometradas): https://youtu.be/vFBf-mFAkTU

## 1. Clonación de voz en castellano (`Qwen3-TTS-1.7B-Base` + `NovaSR 48 kHz`)
Para que quepa en `4096 MiB` sin errores `OOM` ni dependencias rotas en Windows:
- Precisión: `torch.bfloat16`
- Atención: `attn_implementation="sdpa"`
- Parámetros estables: `repetition_penalty=1.08`, `temperature=0.60–0.68`
- Post-procesado: `NovaSR` a `48 kHz` + normalización `ffmpeg` `loudnorm=I=-14:TP=-1.5:LRA=11`
- Medición real en RTX 3050: **`29.09 s` generados en `195.83 s` (~6.7×)**

## 2. Subtítulos palabra por palabra a `0 MiB VRAM` (`faster-whisper`)
Ejecutar `Whisper` en GPU junto al TTS desborda los 4 GB. Solución:
```python
from faster_whisper import WhisperModel
model = WhisperModel("small", device="cpu", compute_type="int8")
segments, info = model.transcribe("voice.wav", language="es", word_timestamps=True)
```
- Medición real (CPU 12 núcleos): **`104` palabras (`29.09 s`) en `15.58 s`** usando **`0 MiB` de VRAM**.

## 3. Gráficos 3D y matemáticos (`0 €`)
- **Blender 4.5 LTS Headless (`EEVEE Next` + `AgX`):** exportando PNG con alfa -> `WebM VP9` (`yuva420p`) en **`100 s` para 150 frames 1080p**.
- **Manim Community `v0.22.1`:** renders transparentes `1920×1080` en **`19–30 s`** en CPU.
- **Composición por código determinista:** HTML5 + GSAP + Three.js + ECharts sincronizado a `timestamps.json` (`0.0 %` silencio muerto).
