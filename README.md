<div align="center">

# Editor de Videos · Código MaestrIA

**Copia el estilo de edición de cualquier reel y edita tus videos con él. Corta los silencios, pone subtítulos palabra a palabra y monta gráficos animados con HyperFrames, desde Claude Code. Incluye el Estilo Maestria.**

![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-036BFB)
![HyperFrames](https://img.shields.io/badge/HyperFrames-0.8.114-036BFB)
![Whisper](https://img.shields.io/badge/Whisper-en%20local-036BFB)
![Español](https://img.shields.io/badge/idioma-español-036BFB)

</div>

---

## Qué hace

| Skill | Qué hace | Cómo se pide |
|---|---|---|
| 🔍 `crear-estilo-videos` | Pasas el link de un reel y saca una ficha (`estilo.md`) con valores medidos: cortes, ritmo, subtítulos, color, sonido y transcripción | «Copia el estilo de este reel: …» |
| 🎬 `editar-con-estilo` | Edita tu video a cámara con una ficha: corta silencios, subtítulos palabra a palabra, gráficos con HyperFrames, música y efectos | «Edita mi video con el estilo Maestria» |
| 🔁 `variaciones-video` | 5 versiones de un video con ganchos, encuadres e inicios distintos, más 5 descripciones | «Hazme 5 variaciones» |
| 📤 `adaptar-para-subir` | Deja imágenes y videos listos para subir: JPEG 1080, sin metadatos | «Adáptalos para subir» |
| 📸 `adaptar-fotos` | Fotos al tamaño original, en Display P3, con datos de cámara | «Adapta estas fotos» |

Transcribe en tu computadora (Whisper en local): no gasta créditos de ningún servicio.

## Cómo funciona

```mermaid
flowchart LR
    A["🔗 Link de un reel"] --> B["🔍 crear-estilo-videos<br/><i>mide y escribe la ficha</i>"]
    B --> C["📄 estilo.md"]
    D["🎥 Tu video a cámara"] --> E["🎬 editar-con-estilo"]
    C --> E
    E --> F["✂️ Silencios fuera<br/>🗣️ Tiempos por palabra"]
    F --> G["📋 Plan de escenas<br/><i>lo apruebas tú</i>"]
    G --> H["🎞️ Primeros 10 s<br/><i>lo apruebas tú</i>"]
    H --> I["🏁 Video completo"]
```

Lo tuyo vive fuera del plugin: tus videos y tus estilos en `~/crear-videos/` y tus ajustes en `~/.config/crear-videos/`. Al actualizar no se pierde nada.

## Lo que necesitas

| | |
|---|---|
| 🤖 **Claude Code** con un plan de pago | Pro, Max, Team o Enterprise |
| 💻 **Mac o Windows 10/11** | En Windows, Git for Windows |
| 💾 **~1 GB libre** | El plugin, HyperFrames y el modelo de Whisper (488 MB) |
| 🔑 **Clave de ScrapeCreators** (opcional) | Solo para bajar un reel cuando yt-dlp falla. Cada persona usa la suya |

**No trae música ni logos:** usa los tuyos. Los efectos de sonido básicos del Estilo Maestria sí vienen incluidos.

## Instalar

**Lo más fácil:** descarga el repo, abre Claude Code dentro de la carpeta y dile *«instálame esto»*. Sigue [INSTALAR.md](INSTALAR.md) y te dice lo que tienes que hacer tú.

| | 🍎 Mac | 🪟 Windows 10 / 11 |
|---|---|---|
| **Descargar** | `git clone https://github.com/jsegomeez-collab/editor-videos-maestria.git ~/editor-videos-maestria` | `git clone https://github.com/jsegomeez-collab/editor-videos-maestria.git "$env:USERPROFILE\editor-videos-maestria"` |
| **Instalar** | `bash mac/instalar.sh` | `windows\instalar.cmd` |
| **Actualizar** | `bash mac/actualizar.sh` | `windows\actualizar.cmd` |

Guía completa: [INSTALAR.md](INSTALAR.md).

Solo el plugin, dentro de Claude Code (2.1.275 o más): `/plugin install editor-videos-maestria --marketplace jsegomeez-collab/editor-videos-maestria`. Ojo: así no se instalan ffmpeg, Whisper ni HyperFrames, que el editor necesita; para eso está el instalador de arriba.

## Estructura

```
.claude-plugin/   el plugin y su marketplace
skills/           las 5 skills y _comun/ (código común y comprobar.py)
estilos/          Estilo Maestria/ (4 fichas, 2 motores y herramientas)
recursos/         la fuente Inter (licencia OFL)
mac/  windows/    instalar y actualizar
docs/             flujo.md
pruebas/          comprobación de enlaces
```

- [INSTALAR.md](INSTALAR.md): instalación paso a paso.
- [docs/flujo.md](docs/flujo.md): el flujo de trabajo completo.
- [CLAUDE.md](CLAUDE.md): el manual del repo para Claude.

## Lo que no hace

- No publica en Instagram ni en YouTube.
- No escucha el audio: lo mide. Lo que digas tú de la música y los sonidos manda.
- No sustituye tu ojo: apruebas el plan, los primeros 10 segundos y cada pasada.
- No va rápido en una computadora de 8 GB: los renders largos se hacen por trozos.

## Licencia

Regalo de **Código MaestrIA**. Puedes usarlo para ti, para tu negocio y con tus clientes; los videos que crees son tuyos. No se puede vender ni redistribuir. Detalle en [LICENSE](LICENSE) y componentes de terceros en [LICENSE-TERCEROS](LICENSE-TERCEROS).

<div align="center">

Hecho por **[Código MaestrIA](https://codigomaestria.com)**

</div>
