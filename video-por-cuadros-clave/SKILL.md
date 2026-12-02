---
name: video-por-cuadros-clave
description: Genera videos con IA creando y aprobando primero la imagen del cuadro inicial y la del cuadro final, y solo después animando entre ellas. Úsala antes de generar cualquier toma donde algo cambia de estado (se abre, se llena, se rompe, se transforma).
---

# Video por cuadros clave: primero las imágenes, después el video

Creada por Paula Pinzón (IA para creativos). Licencia libre para uso personal y comercial; si la compartes, menciona la autoría.

## Para qué sirve

Cuando le pides a un modelo de video que algo cambie (una flor que se abre, una taza que se llena, un objeto que se rompe), el modelo improvisa el final porque no sabe a dónde tiene que llegar. Por eso el objeto se deforma a mitad de la toma o termina distinto.

Si le entregas el cuadro inicial y el cuadro final ya aprobados, el modelo solo tiene que animar el camino entre los dos. Acierta mucho más y gastas menos créditos: un video cuesta muchas veces más que una imagen, así que es más barato probar opciones de imagen que repetir videos.

Regla de oro: no se genera ningún video hasta que la persona haya elegido el cuadro final viendo imágenes.

## Cuándo usarla

- Tomas donde algo pasa de un estado a otro: se abre, se llena, se rompe, se moja, se quema, crece, se arma.
- Cuando un video ya generado tiene buen movimiento pero termina mal: se arma el final correcto como imagen y se vuelve a generar entre cuadros.
- No hace falta en tomas sin cambio (humo, nubes, cámara quieta sobre un objeto quieto).

## Pasos

1. **Cuadro inicial.** Crea o elige la imagen de arranque. Si la toma sale de un video existente, usa su primer cuadro.
2. **Cuadro final, 2 o 3 opciones.** Crea el final usando el cuadro inicial como referencia de composición: misma cámara, misma luz, mismo encuadre, mismo fondo. Describe solo lo que cambia.
3. **Compáralas.** Pon el cuadro inicial y las opciones lado a lado, rotuladas A, B y C. Explica en una tabla corta en qué se diferencian y qué no quedó fiel.
4. **Pregunta cuál.** Espera a que la persona elija. Si quiere mezclar partes de dos opciones, se compone la imagen, no se regenera.
5. **Ajusta el cuadro elegido.** Si el modelo cambió textos, logos o detalles que debían quedar iguales, corrígelos sobre la imagen antes de seguir.
6. **Genera el video entre cuadros.** Usa un modelo que acepte cuadro inicial y cuadro final (por ejemplo Kling, Runway, Luma o Veo, según la herramienta que tengas). Pon los dos cuadros al mismo tamaño y formato de salida (por ejemplo 1080 × 1920 para vertical) y deja la cámara fija.
7. **Revisa antes de entregar.** Mira el video cuadro por cuadro: que el cambio pase en el segundo pedido, que no aparezcan objetos de más y que el último cuadro coincida con el final aprobado.

## Cómo pedir el cuadro final

- Empieza con: "Edita la imagen de referencia. Mantén exactamente igual: ..." y lista lo que no cambia (objeto, fondo, luz, encuadre, textura).
- Sigue con: "Haz solo estos cambios:" y numéralos, con su ubicación exacta.
- Si hay textos en la imagen, escríbelos literales y cierra con "No cambies, muevas ni deformes ninguna letra".
- Describe la física real del resultado, no el efecto: un pétalo abierto se curva hacia afuera y deja ver el centro; un vaso lleno tiene la superficie quieta y un menisco.
- Si el cambio está en una zona pequeña, recórtala, edita solo el recorte y vuelve a pegarlo.

## Cómo escribir el prompt del video

Estructura: Toma / Tiempos y acción / Detalles / Cámara / Ambiente.

- **Tiempos explícitos.** "Durante los dos primeros segundos no pasa nada. En el segundo 2 empieza a abrirse..." Sin esto, el modelo mete toda la acción en el primer segundo.
- **Conteo cerrado.** "Una sola flor. No aparece ninguna otra".
- **Estado permanente.** "Una vez abiertos, los pétalos no se vuelven a cerrar".
- **Anclar al final.** Repite "exactamente como en el cuadro final" en cada elemento que debe coincidir.
- **Lo que no debe pasar va dentro del prompt.** Muchos modelos ignoran el prompt negativo.
- **Cámara fija**, salvo que el movimiento de cámara sea justo lo que quieres.

## Qué revisar en el resultado

- El cambio cae en los segundos pedidos.
- No aparecen objetos de más ni duplicados.
- El último cuadro coincide con el cuadro final aprobado.
- Si los dos cuadros no tienen el mismo encuadre, el modelo mete un movimiento de cámara: avísalo y corrige el cuadro final.

## Si el video casi sirve

Si falla la transición o el movimiento, no remiendes: corrige el cuadro final y vuelve a generar. Un final quieto pegado sobre un movimiento que no terminaba igual se nota como un salto.
