# CTRL-02 — Controlador físico USB
**Asignatura:** Diseño de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Entrega:** Entrega 1 · Unidad 2: Interfaces Físicas  
**Estudiante:** Martín Donoso  
**Página del proyecto:** [Ver CTRL-02 desplegado](https://martindonoso2005-cell.github.io/Interfaz-Midi/)

---

## Objetivos
- Diseñar y fabricar un **controlador físico** propio, con carcasa impresa en 3D.
- Conectar el hardware al navegador por USB con **Web Serial**, sin instalar programas.
- Traducir cada control físico (botones, perilla y fader) a un parámetro claro del sonido, con retroalimentación visual en vivo.

## Público y contexto de uso
Músicos principiantes y estudiantes que quieren experimentar con síntesis de sonido usando controles físicos en vez del mouse. Se usa sobre el escritorio, conectado a un computador con Chrome o Edge, en clase o en una presentación.

---

## Descripción
CTRL-02 es un controlador físico con carcasa impresa en 3D que se conecta por USB al computador y maneja un sintetizador en el navegador. Toca, cambia el tipo de onda y modula el tono y el volumen en tiempo real, con un osciloscopio que muestra la onda mientras suena.

## Controles
| Control | Función | Pin |
|---|---|---|
| Botón A (blanco) | Play / mute | D3 |
| Botón B (azul) | Cambia el tipo de onda | D2 |
| Perilla | Tono (frecuencia) | A1 |
| Fader | Nivel (volumen) | A0 |

## Cómo funciona: hardware y tecnologías
- **Hardware:** Arduino con shield, 2 botones (resistencia pull-up interna) y 2 potenciómetros de 10 bits (0–1023), con 5 V y GND común.
- **Conexión:** USB serial a 9600 baud, leída desde la página con Web Serial.
- **Sonido:** Web Audio API, con osciloscopio en vivo.

## Cómo probarlo
1. Conecta el CTRL-02 por USB.
2. Abre la [página del proyecto](https://martindonoso2005-cell.github.io/Interfaz-Midi/) en **Chrome o Edge** en un computador.
3. Entra a **Probar producto** y toca **Conectar Arduino**.

## Proceso de fabricación y ensamble
| | |
|---|---|
| ![Ensamble 1](ENS_1.jpeg) | ![Ensamble 2](ENS_2.jpeg) |
| ![Ensamble 3](ENS_3.jpeg) | ![Ensamble 4](ENS_4.jpeg) |
| ![Ensamble 5](ENS_5.jpeg) | ![Ensamble 6](ENS_6.jpeg) |

**Diagrama esquemático de conexiones:**

![Cableado del CTRL-02](Cableado.png)

**Lámina de producto:**

![Lámina CTRL-02](lamina_CTRL-02.png)

---

## Contenido del repositorio
- `index.html`: dashboard del sintetizador y documentación.
- `lamina_CTRL-02.png`: lámina de producto.
- `Cableado.png`: diagrama esquemático.
- `ENS_1.jpeg` a `ENS_6.jpeg`: fotos del proceso de fabricación y ensamble.

**Video de funcionamiento:** [YouTube](https://youtube.com/shorts/uGYHcVdGSDg)
