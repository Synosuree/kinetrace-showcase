# Kinetrace

**Análisis biomecánico de la sentadilla desde un video de teléfono.** Detecta errores probables de técnica
repetición por repetición y entrega una corrección principal, con cada regla respaldada por literatura
biomecánica.

> Proyecto personal en desarrollo (desde octubre de 2026). El código es privado; este repositorio presenta
> el diseño, las decisiones técnicas y el estado actual. Acceso al código o demo en vivo a pedido.

<!-- DEMO: reemplazar por un GIF de video anotado grabado por el autor -->

## Qué hace

1. Recibe un video de sentadilla grabado de costado o de frente.
2. Estima la pose del cuerpo cuadro a cuadro.
3. Detecta la vista de cámara en cada repetición y descarta las que no se pueden medir bien.
4. Segmenta cada repetición en descenso, fondo y ascenso.
5. Evalúa reglas de técnica con dos niveles (alerta / error).
6. Puntúa cada repetición (correcta / mejorable / incorrecta) y elige la corrección más importante.
7. Genera un video anotado y un resumen en JSON y CSV.

```mermaid
flowchart LR
    V[Video] --> P[Pose<br/>MediaPipe]
    P --> C[Vista de cámara<br/>por repetición]
    C --> S[Señales<br/>ángulos y posiciones]
    S --> R[Segmentación<br/>de repeticiones]
    R --> E[Reglas de técnica<br/>alerta / error]
    E --> F[Puntaje y<br/>corrección principal]
    F --> O[Video anotado<br/>+ JSON / CSV]
```

## Reglas de técnica

| Vista | Reglas |
| --- | --- |
| Costado (9) | Profundidad, paralelismo tronco-tibia, talones, bisagra de cadera, "cadera primero", tempo, bloqueo, trayectoria, pies |
| Frente (4) | Valgo dinámico de rodilla, desplazamiento lateral de cadera, tempo, pies |

La inclinación del tronco se juzga según las proporciones de cada persona (fémur / torso), no contra una
ejecución "ideal" única. El sistema dice "error probable", nunca un veredicto.

## Decisiones de diseño

Cada decisión difícil de revertir queda registrada como ADR. Las principales:

- **Reglas explicables antes que un modelo de ML.** Sin un dataset etiquetado por expertos, un clasificador
  de punta a punta no es viable ni explica el porqué. Cada regla cita su fuente o declara su umbral como
  propuesta. El ML queda para cuando haya etiquetas suficientes.
- **Etiquetado por tramo de tiempo y a ciegas.** Las etiquetas humanas marcan tramos [inicio, fin], no
  números de repetición, para que sobrevivan a cambios en la segmentación. Los videos nuevos se etiquetan
  antes de correr el modelo sobre ellos: un 100 % de acuerdo con datos usados para ajustar no mide nada.
- **Vista de cámara decidida por repetición.** En diagonal, la perspectiva 2D convierte movimiento
  adelante-atrás en lateral. Cada repetición se clasifica y solo se evalúan las reglas cuya medición es
  válida en esa vista.
- **Tempo como velocidad y solo con carga.** Bajar rápido sin peso no es un error de técnica; la regla mide
  velocidad media de descenso y se aplica solo con carga.

## Evaluación

- Dataset propio de 25 videos con 126 etiquetas por tramo, separadas por origen (a ciegas, revisadas,
  provisionales) para saber cuáles miden generalización y cuáles solo sirven como regresión.
- Procesamiento de un dataset público de 1.313 repeticiones etiquetadas como buenas o malas.
- Comando de evaluación que reporta verdaderos y falsos positivos y negativos por regla, con cada
  discrepancia para revisión.
- Siguiente paso: ampliar las etiquetas a ciegas antes de reportar métricas de precisión.

## Cómo está construido

- **Stack:** Python, MediaPipe Pose Landmarker, OpenCV, NumPy, uv, pytest, ruff.
- **Calidad:** 51 tests automatizados; un hook bloquea el cierre de cada tarea si los tests o el linter fallan.
- **Flujo de trabajo:** desarrollo asistido por IA con Claude Code bajo un ciclo por tarea
  (rama → plan → implementación → verificación → pull request), con las decisiones registradas en ADRs y el
  estado del proyecto documentado en el repositorio.
- **Datos:** los videos de terceros no se redistribuyen; solo se versionan URLs, metadatos y etiquetas.

## Limitaciones conocidas

- MediaPipe no entrega puntos de pelvis ni columna, así que errores como el *butt wink* no son detectables.
- Los discos de la barra pueden tapar el torso en el fondo de la sentadilla vista de costado; esas
  repeticiones no se evalúan.
- Varias reglas todavía no tienen positivos reales con carga en el dataset.

## Hoja de ruta

1. Más etiquetas a ciegas y datasets académicos de técnica de sentadilla.
2. Métricas de precisión y sensibilidad por regla sobre datos no usados para ajustar.
3. Un modelo de ML entrenado sobre las señales, comparado contra las reglas.
4. Otros ejercicios (peso muerto, press).

## Autor

**Diego Robles** · Ingeniero Civil Informático ·
[LinkedIn](https://www.linkedin.com/in/diego-robles-52b458293/)
