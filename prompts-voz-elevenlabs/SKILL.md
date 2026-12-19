---
name: "prompts-voz-elevenlabs"
description: "Crea prompts para diseñar y dirigir voces en ElevenLabs (Voice Design y texto a voz v4/v3): ficha de 7 campos, texto de muestra, guion con etiquetas, pausas y pronunciación."
---

# Prompts de voz para ElevenLabs

Skill para convertir una idea de voz (marca, podcast, narración, personaje) en prompts listos para pegar en ElevenLabs: la descripción para **Creación de voz (Voice Design)** y el **guion dirigido** para **De texto a voz**. Creada por Paula Andrea Pinzón (@pauandreapinzon_ia).

Responde siempre en español llano. Una descripción de voz es un casting escrito: cuantos más campos se rellenan, menos azar.

## 1. Recoger lo mínimo antes de escribir

Si falta algo de esto y no se puede deducir del mensaje, pregúntalo en un solo bloque corto (máximo 4 preguntas):

- **Para qué es la voz:** podcast, narración de producto, curso, anuncio, personaje.
- **Marca o proyecto** y **tres palabras** que la definan.
- **Público** que va a escuchar.
- **Dónde se va a generar:** app de ElevenLabs con **Eleven v4** (etiquetas en español posibles) o **Magnific → Audio → Voice Generator** (usa **Eleven v3**, etiquetas en inglés).
- Si ya hay **guion**, pedirlo para dirigirlo.

No inventes datos de la marca. Si falta algo menor, propone un valor razonable y márcalo como [AJUSTAR].

## 2. Ficha de voz: la fórmula de siete campos

Rellena siempre los siete:

1. **Quién:** género y edad aproximada.
2. **De dónde:** acento o variedad (ej.: español colombiano neutro, rioplatense suave, español neutro).
3. **Timbre:** grave, cálido, brillante, áspero, aterciopelado, claro, firme.
4. **Ritmo:** pausado, conversacional, medio, ágil.
5. **Energía:** tranquila, contenida, entusiasta, alta.
6. **Tono o rol:** radio nocturna, profesora cercana, documental, noticiero, amiga contando una anécdota.
7. **Para qué:** el uso real (podcast de bienestar, narrar datos de una empresa...).

Plantilla del prompt de Voice Design:

```
[Mujer/Hombre] de [edad], acento [origen], voz [timbre], ritmo [ritmo],
energía [energía], con tono de [rol]. Para [uso].
```

Ejemplos de referencia (vaga → con fórmula):

| Vaga (evitar) | Con la fórmula |
|---|---|
| Voz bonita para un podcast | Mujer de 40 años, acento colombiano neutro, voz cálida y algo grave, ritmo pausado, energía tranquila, tono de radio nocturna. Para un podcast de bienestar. |
| Voz profesional | Hombre de 45 años, español neutro, timbre claro y firme, ritmo medio, energía contenida, tono de noticiero. Para narrar datos de una empresa. |
| Voz joven y divertida | Mujer de 25 años, acento rioplatense suave, voz brillante, ritmo ágil, energía alta, tono de amiga contando una anécdota. Para un podcast de cultura pop. |

Entrega además una **versión en inglés** del mismo prompt, para comparar: en muchas herramientas el inglés controla mejor el estilo.

## 3. Texto de muestra para escuchar la voz

Escribe un texto de muestra de 2 a 4 frases (unos 100–250 caracteres) que:
- suene como el uso real (la intro del podcast, una línea del producto);
- tenga una frase larga y una corta, una pregunta y una cifra dicha con palabras;
- incluya el nombre de la marca escrito como debe sonar.

Indica que se generen **dos o tres variantes** de la misma descripción, se escuchen con auriculares y se elija la que mejor represente las tres palabras de la marca. La descripción ganadora se guarda.

## 4. Guion dirigido (si hay guion o se pide)

Con una voz sintética no hay director en el estudio: se dirige desde el texto con tres herramientas.

### Etiquetas entre corchetes
Van **antes** de la frase que afectan y el efecto dura hasta la siguiente etiqueta. Se pueden combinar: [tense, cautious].

| Familia | Ejemplos | Para qué |
|---|---|---|
| Emoción | [excited] [curious] [thoughtful] [peaceful] [tired] [anxious] | Estado de ánimo de la frase |
| Entrega y volumen | [softly] [whispers] [shouts] [quietly] | Cercanía, secreto, énfasis |
| Ritmo | [slowly] [rushed] [pause] [drawn out] | Acelerar, frenar, dar peso |
| Reacciones | [laughs] [sighs] [gasps] [clears throat] | Humanizar |
| Acento y personaje | [British accent] [pirate voice] | Personajes |
| Efectos | [footsteps] [door creaking] [clapping] | Sonidos dentro de la voz |
| A medida | [like a sports commentator, speeding up] | Describir la entrega con palabras propias |

- **Eleven v4 (app de ElevenLabs):** se pueden probar etiquetas en español como [pausa], [más despacio], [sonríe]; existe el botón «Etiquetar automáticamente».
- **Magnific (Eleven v3):** etiquetas en inglés, por ejemplo [pause 0.5s]. Para diálogo, usar Speaker 1 y Speaker 2.
- Recordar siempre: probar cada etiqueta con la voz elegida antes de fiarse.

### Puntuación
- `...` alarga y da peso.
- Raya o coma: corta o respira dentro de la frase.
- `¡!` sube la intensidad.
- MAYÚSCULAS en una palabra: énfasis (una o dos veces por guion).
- Párrafos completos mejor que frases sueltas: dan contexto a la voz.
- **Nunca usar `<break>`**: no funciona en v4 ni en v3. Pausas con [pause]/[pausa], puntos suspensivos o salto de párrafo.

### Pronunciación
- Marcas, siglas y palabras en inglés: escribirlas como suenan (ej.: «Spreaker» → «Espríquer»).
- Siglas: «I A» si debe leerse letra por letra; explicarla la primera vez.
- Cifras y fechas con palabras («cerca de quinientos mil»).
- Eleven v4 admite fonética entre barras (/ˈkɛlɪ/), solo si falla la escritura fonética.
- **Velocidad** en v4: de 0,7 a 1,2; para podcast, un poco por debajo de 1.

### Reglas al dirigir
- **Una emoción por frase.** Si cambia, nueva etiqueta antes de la cláusula.
- No poner etiquetas juguetonas a una voz seria: cambiar la etiqueta o la voz.
- La dirección nunca va en texto plano: si se pronuncia en voz alta, va entre corchetes.
- Dejar respirar el texto: alternar frases largas con una corta que corte en seco.

## 5. Protocolo de tres tomas

Incluye siempre al final:

1. Elegir un fragmento de 3 frases del guion.
2. Generar tres tomas: **A** sin etiquetas, **B** con una etiqueta de entrega, **C** con una emoción y puntuación.
3. Escuchar con auriculares y anotar en una palabra qué cambió.
4. Quedarse con la que más suena a la marca y repetir ese criterio en todo el guion.

Avisar de mirar los créditos junto al botón de generar: pruebas cortas primero, lo largo al final.

## 6. Formato de salida

Entrega en este orden, con bloques de código para lo que se copia:

1. **Ficha de voz** (los 7 campos en tabla corta).
2. **Prompt de Voice Design** en español + versión en inglés.
3. **Texto de muestra.**
4. **Guion dirigido** (si aplica), indicando si es para v4 o v3.
5. **Ajustes sugeridos:** velocidad y palabras a escribir fonéticamente.
6. **Protocolo de tres tomas.**

## 7. Opcional: generar con el conector de ElevenLabs

Si el conector de ElevenLabs está disponible, **pregunta antes** de generar (gasta créditos). Con permiso, usa el diseño de voz para crear las previsualizaciones con el prompt y el texto de muestra, y guarda solo la voz que la persona elija.

## Límites

- Clonar voz: solo la voz propia de quien lo pide, nunca la de otra persona.
- Si el guion trae datos duros (cifras, fechas, nombres, citas) que no se pueden comprobar, márcalos con [VERIFICAR]: un dato no comprobado no entra.
- Recordar la decisión de avisar al oyente de que la voz es sintética si el audio se va a publicar.