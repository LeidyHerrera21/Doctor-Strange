# ✨ Visualización Mágica: Doctor Strange (p5.js Sketch)

## 📝 Descripción del Proyecto

Este es un proyecto de **Creative Coding** que simula los efectos visuales de la magia utilizados por el personaje de Marvel, **Doctor Strange** (específicamente la magia Eldritch o los portales del Anillo Sling).

La visualización está construida usando la librería **p5.js** y se centra en la dinámica de sistemas de partículas (`ParticleSystem`) que dibujan patrones circulares o espirales, controlados por vectores y fuerzas (como la gravedad y la aceleración angular).

---

## 💻 Tecnologías Utilizadas

* **HTML5:** Estructura base del proyecto.
* **CSS3:** Estilizado básico para el contenedor y el fondo oscuro.
* **p5.js (JavaScript Library):** El motor principal detrás de la simulación gráfica y las físicas (vectores, sistemas de partículas, movimiento angular).

## 🚀 Uso Local

Al ser un proyecto de *frontend* estático que solo utiliza p5.js mediante CDN, no se requiere ningún servidor complejo para ejecutarlo.

### 1. Descarga

* Simplemente descarga el archivo `index.html`.

### 2. Ejecutar

* Haz doble clic en el archivo `index.html`.
* El sketch se abrirá automáticamente en tu navegador web.

> 💡 **Interacción:** El código incluye una función `mousePressed()`, lo que sugiere que puedes interactuar con el sketch haciendo clic o presionando el ratón para crear ráfagas de partículas enfocadas. ¡Pruébalo!

---

## ⚙️ Estructura del Código (Highlights)

El código JavaScript define tres clases o módulos clave:

1.  **`Particle`**: Maneja la posición, velocidad, aceleración y ciclo de vida de cada punto individual.
2.  **`ParticleSystem` (ps)**: Gestiona colecciones de partículas, aplicando fuerzas y actualizando su estado.
3.  **`Mover`**: Controla el movimiento rotacional general del sistema de partículas, utilizando variables como `angle`, `angleVelocity` y `angleAcc` para simular la rotación de los efectos mágicos.

---

## 🤝 Créditos

* **Inspiración:** Doctor Strange (Marvel Comics / MCU).
* **Librería:** p5.js.
* **Desarrollador/a:** [leidyherrera21]

*¡Siéntete libre de experimentar con los parámetros de la física para crear tus propios efectos mágicos!*
