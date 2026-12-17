---
name: prompts-video-realista
description: "Escribe prompts de imagen y video fotorrealista (producto, escenas, personas) con estructura por capas y por tomas, ayuda a elegir modelo por costo y revisa el resultado antes de usarlo. Úsala antes de generar cualquier imagen o clip que deba parecer una foto o una grabación real."
---

# Prompts para imagen y video realista

Sirve para cualquier producción que necesite realismo fotográfico: promos de producto, escenas con personas, aperturas realistas de una serie o un anuncio. Los prompts se escriben en inglés, porque los modelos responden mejor así; todo lo que se le explica a la persona va en su idioma.

## Orden de trabajo (no saltarse pasos)

1. **Leer el contexto de la producción** (guion, referencias, estilo de la marca) antes de escribir nada. Si falta, preguntar qué se quiere mostrar, para qué red y con qué formato.
2. **Imagen fija primero.** Nunca se anima sin una imagen fija aprobada por la persona.
3. **Revisar el catálogo de modelos el mismo día** en la plataforma que use (Magnific, Kling, Krea, Firefly, Runway u otra). Los modelos cambian cada pocas semanas; no confiar en una lista de memoria.
4. **Mostrar el costo antes de gastar.** Si la plataforma permite simular o cotizar, hacerlo y decir cuántos créditos cuesta cada generación de video frente al saldo disponible.
5. **Prueba barata, final caro.** Probar el movimiento en la resolución más baja o en modo borrador; pasar a 1080p solo la toma aprobada.
6. **Mirar el resultado** (la imagen o los cuadros del video) antes de mostrarlo o construir sobre él.
7. La persona aprueba cada paso: prompt, imagen fija, prueba de movimiento y toma final.

## Estructura del prompt de IMAGEN realista

Un solo párrafo con estas capas, en este orden:

1. **Disparador de realismo** (2 o 3): ultra-realistic, real-world photography, true-to-life textures, natural imperfections.
2. **Sujeto y acción**, concreto y físico. Si hay un producto o un personaje que debe quedar igual, va como imagen de referencia y el prompt dice "exactly matching the reference".
3. **Cámara y lente**: full-frame camera; 35mm (natural), 50mm (ojo humano, producto), 85mm (rostros); apertura; shallow depth of field si aplica.
4. **Luz del mundo real**: soft window light, studio softbox, side light, overcast daylight, realistic shadows. Nada de luz mágica ni neón, salvo que se pida.
5. **Textura e imperfección**: poros, grano de tela o papel, polvo, rayones, desgaste. Es lo que quita el aspecto de plástico.
6. **Color contenido**: natural color grading, muted tones, realistic contrast. Sin sobresaturar.
7. **Grano y acabado**: subtle film grain, sharp focus, clean but not overly polished.
8. **Negativos**: no CGI, no 3D render, no illustration, no plastic skin, no text, no logo, no watermark.

Plantilla:

> Ultra-realistic [tipo de fotografía] of [sujeto y acción], [detalle físico 1], [detalle físico 2]. Shot on a full-frame camera, [lente], [apertura], [luz], realistic shadows, [fondo]. True-to-life [texturas], slight imperfections, natural color grading, subtle film grain. No CGI, no 3D render, no illustration, no extra text, no watermark.

Ejemplo:

> Ultra-realistic product photography of a ceramic coffee mug on a wooden kitchen table, steam rising softly, a few coffee drops on the rim. Shot on a full-frame camera, 50mm lens, f/2.8, soft window light from the left, realistic shadows, blurred kitchen background. True-to-life glaze and wood grain, slight imperfections, natural color grading, subtle film grain. No CGI, no 3D render, no illustration, no extra text, no watermark.

## Estructura del prompt de VIDEO (por tomas)

Cada toma se describe con cuatro campos:

- **Shot:** tipo de plano y encuadre.
- **Details:** 2 a 4 cosas físicas que pasan (material, partículas, respiración, humo, reflejos). Movimiento pequeño y creíble.
- **Camera:** lente y movimiento (static, slow push-in, handheld micro-movement).
- **Mood:** una línea.

Reglas:

- Partir siempre de la imagen fija aprobada como primer cuadro.
- Una sola acción por clip. Clips cortos: de 4 a 8 segundos.
- Cámara imperfecta: un micro-movimiento de cámara en mano da más realidad que una cámara perfecta.
- Si el clip es para un loop, pedir que el final se parezca al inicio o usar el mismo cuadro al inicio y al final.
- Si el modelo genera audio, describir el sonido en el prompt (crepitar, ambiente, golpes). La revisión final del audio la hace la persona, con sus oídos.
- Si hay texto legible dentro del video (empaques, letreros, portadas), revisarlo cuadro por cuadro: es lo que más se deforma.

## Revisión antes de mostrar

- Manos, dedos, anatomía y proporciones.
- Texto del producto idéntico a la referencia.
- Esquinas sin firmas, fechas ni marcas de agua inventadas.
- Que no se haya vuelto ilustración ni render.
- En video: que el estilo no cambie a mitad del clip.

## Límites

- Personas reales: no generar fotos realistas de personas reales identificables sin su permiso; avisar del riesgo antes.
- No reproducir personajes ni obras protegidas.
- Si se publica, indicar que el contenido está hecho con IA cuando la plataforma lo pida.
