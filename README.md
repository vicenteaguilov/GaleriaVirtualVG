# Galería virtual de videojuegos chilenos

Vicente Aguiló Vidal · Realidades Extendidas y Experiencias Inmersivas · UGM · 2026

## 1 · Qué es

Una galería virtual que simula una feria de videojuegos, donde el jugador puede recorrer diversos y coloridos puestos donde se presentan videojuegos chilenos a través de videos, imágenes clave, descripciones curadas y enlaces de utilidad, aportando una llamativa experiencia de descubrimiento para aquellos interesados en la industria nacional.

- Palabra que busco transmitir: Curiosidad, sorpresa, diversión!

## 2 · Cómo se usa

- Enlace a la escena: https://vicenteaguilov.github.io/GaleriaVirtualVG/
- Dispositivo pensado: computador
- Al entrar: el jugador se encuentra en la entrada de la galería, desde donde se pueden ver la mayoría de los puestos con videojuegos moviendo la cámara con el mouse. Puede moverse libremente con las teclas WASD o clickeando con el mouse algún punto en el suelo. Clickear el espacio de un puesto permite posicionar al jugador en un puesto predefinido donde se aprecia bien el puesto completo, con un tráiler reproduciéndose e información a la mano, también clickeable para enfocar la cámara en ella.

## 3 · Cómo está hecha

- Herramienta: A-Frame, publicado en GitHub Pages.
- Archivos que usé:
  - **activos/colorbound.jpg**: imagen jpg. Origen: página de Steam de "Colorbound". Licencia: Copyright (Whitethorn Games & Panpipe Studio)
  - **activos/colorbound_audio.mp3**: audio mp3. Origen: extraído de tráiler oficial en YouTube. Licencia: Licencia estándar de YouTube
  - **activos/colorbound_video_720p.mp4**: video mp4. Origen: tráiler oficial en YouTube. Licencia: Licencia estándar de YouTube
  - **activos/crackpots.jpg**:  imagen jpg. Origen: página de Steam de "The Amazing Crackpots Club!". Licencia: Copyright (IguanaBee & Astrobard Games)
  - **activos/crackpots_audio.mp3**: audio mp3. Origen: extraído de tráiler oficial en YouTube. Licencia: Licencia estándar de YouTube
  - **activos/crackpots_video_720p.mp4**: video mp4. Origen: tráiler oficial en YouTube. Licencia: Licencia estándar de YouTube
  - **activos/doorway.glb**: modelo 3D. Origen: https://poly.pizza, hecho por Kenney. Licencia: CC0
  - **activos/paw.mp3**: audio mp3. Origen: https://www.myinstants.com/, extraído del juego "Jet Set Radio". Licencia: Copyright (Sega)
  - **activos/paw_3.mp3**: audio mp3. Origen: https://www.myinstants.com/, extraído del juego "Jet Set Radio". Licencia: Copyright (Sega)
  - **activos/paw_full.mp3**: audio mp3. Origen: https://www.myinstants.com/, extraído del juego "Jet Set Radio". Licencia: Copyright (Sega)
  - **activos/paw_fullfull.mp3**: audio mp3. Origen: https://www.myinstants.com/, extraído del juego "Jet Set Radio". Licencia: Copyright (Sega)
  - **activos/silla.glb**: modelo 3D. Origen: https://poly.pizza/, hecho por Kenney. Licencia: CC0
  - **activos/skate.glb**: modelo 3D. Origen: https://poly.pizza/, hecho por Kenney. Licencia: CC0
  - **activos/soda.glb**: modelo 3D. Origen: https://poly.pizza/, hecho por Kenney. Licencia: CC0
  - **activos/table.glb**: modelo 3D. Origen: https://poly.pizza/, hecho por Kenney. Licencia: CC0
  - **activos/tv.glb**:modelo 3D. Origen: https://poly.pizza/, hecho por Kenney. Licencia: CC0
  
**Nota**: los archivos "paw.mp3" y derivados son placeholders utilizados con fines cómicos en el desarrollo, y no formarán parte del producto final.

## 4 · Decisiones

A pesar de no estar aún completamente implementado, decidí que la galería se divida en puestos claramente seccionados. Cada uno cuenta con decoraciones y su monitor principal donde corre el tráiler del juego en loop, y se puede simplemente clickear el sector para moverse a él y tener una buena vista de la información del juego. El seccionado me permite también manejar el volumen espacial de forma más cómoda, considerando que los tráilers están siempre reproduciéndose y no debiesen interferir entre sí.
Decidí también separar el audio de los videos por motivos de optimización. Surge gracias a ello la dificultad de que estén siempre sincronizados, y algunos errores del audio en específico.

Respecto a la solemne 1, un cambio importante fue el de la calidad de videos e imágenes. Originalmente, considerando la potencia de computadores, su resolución y la poca cantidad de polígonos en escena, esperaba poder usar videos e imágenes de alta resolución, pero eso creo inmediatamente problemas de rendimiento incluso con sólo dos videos reproduciéndose al mismo tiempo. Además, nada estará nunca en pantalla completa, por lo que la resolución excesiva era innecesaria.
La decisión de los puestos seccionados y con decoraciones propias también fue un cambio, puesto que antes lo había limitado más en temas de alcance. Durante el desarrollo me di cuenta de que era posiblemente una limitación muy estricta, por lo que decidí darle más espacio al decorado.

## 5 · Testing

Video del recorrido: https://drive.google.com/file/d/1nEEPH3Q84MpSoNOTcsG_ndrmnqZ3hq00/view?usp=sharing

### Abrir el enlace en ventana privada
- Resultado: Funciona de la misma forma que en ventanas normales en el navegador.
- Ajuste que hice: Ninguno para esto en específico, al menos.

### Dispositivo elegido
- Resultado: Funcional y cómodo, pero de menor rendimiento del que esperaba (es bastante distinto correr una aplicación web que local). Requiere aún así hacer ajustes de valores para que el movimiento se sienta bien.
- Ajuste que hice: Valores en cuanto a tamaño de escenas, movimiento, velocidades, etc., cosa de ajustarse mejor al escenario y el tipo de experiencia.

### Interacciones, una por una
- Resultado: Moverse con WASD; arrastrar la cámara con click izquierdo; observar pantallas y videos; escuchar videos en las pantallas; hacer hover sobre pantallas para ver información en texto e imágenes
- Ajuste que hice: Funcionalidad para ver información en detalle al hacer hover sobre las pantallas, y ajustados algunos bugs al respecto.

### Sonido con audífonos
- Resultado: Funcional en cuanto al sonido espacial, pero requiere ajustes de volumen para una mejor experiencia.
- Ajuste que hice: Ajustes de valores para el sonido espacial, cosa de que no se intersecten entre sí.

### Fluidez del recorrido
- Resultado: Recorrido fluido, aunque con rendimiento un tanto peor al que esperaba. Faltan ajustes de velocidad (cámara y movimiento).
- Ajuste que hice: Ajustes de valores generales para hacer que el movimiento se sienta mejor.

### Entrar como si fuera la primera vez
- Resultado: Vista inmediata al contenido de la sala y un único pasillo por el cual moverse para entrar. No cuenta con indicaciones de controles.
- Ajuste que hice: Pasillo de entrada y posicionamiento de elementos para que todo sea visible desde el comienzo.

## 6 · Uso de IA

Utilicé Deepseek para obtener documentación más rápida con respecto a features que necesitaba, como implementación de videos como texturas y el uso de sonido espacial. No solicité código.

## 7 · Pendientes para el examen

- Implementación modular de puestos de videojuegos (un mismo set de componentes que sea replicable por código sólo cambiando valores, sin tener que copiar y pegar todo varias veces)
- Modelos 3D para decorar
- Interacción con puestos como secciones espaciales del lugar
- Enfoque ajustado de cámara hacia la información relevante de los videojuegos en sus puestos
- Ajustes de movimiento y fluidez
- Ajustes de optimización
- Al menos 5 juegos en total en la sala
