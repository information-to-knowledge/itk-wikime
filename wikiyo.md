# Wikiyo

Un patrón para convertir lo que cuentas cada día en una wiki sobre tu vida que te ayuda a mejorarla.

Es un archivo de idea: pégalo en tu agente (Claude Code, Codex o el que uses) y construid juntos tu versión. Parte de [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), de Andrej Karpathy, donde una IA mantiene una wiki a partir de tus fuentes. Aquí la fuente eres tú.

## La idea

Llevar un diario ayuda mientras lo escribes, pero casi nadie vuelve a leerlo. Dentro se quedan la amiga a la que ibas a escribir, la idea que era buena y la tarde que no querías olvidar.

Aquí hablas un par de minutos al día y el agente hace el resto. Ordena lo que cuentas en una wiki y lo lee con tus objetivos delante. Cada semana te devuelve una revisión con lo que has hecho bien, lo que ha notado y lo que puedes hacer ahora.

La wiki es la memoria. La revisión es para lo que sirve.

## El ciclo

1. **Brújula.** Dices qué quieres mejorar. Se hace una vez y se ajusta cuando cambias.
2. **Diario.** Hablas y añades fotos. Todos los días que puedas.
3. **Wiki.** El agente reparte y conecta.
4. **Revisión.** El agente te cuenta qué ve y te propone qué hacer.
5. **Acción.** Eliges tareas, las haces, lo cuentas, y vuelve a empezar.

## La brújula

El agente pregunta: «Imagina que ha pasado un año y te gusta cómo vives. ¿Qué es distinto?». De la respuesta salen de tres a seis objetivos, con tus palabras. Los hay de dos clases:

- **Se cuentan:** gimnasio tres veces por semana, una publicación semanal. El agente lleva la cuenta.
- **Se notan:** ser más atento, estar presente, agradecer lo pequeño. El agente recoge momentos, no pone nota.

## La estructura

```
brujula.md      qué quieres. Tuyo
diario/         una nota por día. Tuyo
fotos/          las que adjuntas a tus notas. Tuyo
wiki/           del agente
  ahora.md      lo más vivo, en una pantalla
  tareas.md     lo que dijiste y lo que has aceptado
  index.md      todas las páginas
  log.md        qué ha hecho el agente
  objetivos/ personas/ ideas/ libros/
  reflexiones/ aprendizajes/ preocupaciones/
revisiones/     semana, mes y año. Del agente
```

La estructura se crea entera el primer día, con una portada en cada carpeta que explica qué irá ahí y luego enumera sus páginas. Si cocinas, añade `recetas/`.

## Cada día: procesar

El agente lee las notas nuevas y busca personas, tareas, ideas, libros, preocupaciones y señales de tus objetivos. Actualiza cada página, la enlaza con el día en que lo dijiste y añade al final de la nota un **eco** corto con lo que ha guardado. Tus palabras no se tocan.

Antes de terminar mira hacia atrás: si hoy mencionas algo que conecta con lo de hace un mes, lo dice.

## Cada semana: revisar

Es la pieza central. Una nota que se lee en tres minutos, con las secciones que tengan algo que decir:

- **Momentos.** Tus fotos, con lo que contaste de cada una.
- **Lo que has hecho bien.** Concreto y con su día. Se empieza por aquí porque es lo que antes se olvida.
- **Lo que he notado.** Conexiones entre días que por separado no dicen nada.
- **Tu gente.** A quién escribir y por qué: una operación, una mudanza, un cumpleaños.
- **Una idea para recuperar.** Algo que dijiste, encaja con tus objetivos y no has vuelto a tocar.
- **Tus objetivos.** Cómo ha ido cada uno.
- **Tareas.** Las que dijiste que harías, y hasta tres propuestas. Marcas las que quieres y pasan a tu lista.
- **Una pregunta** para la semana.

Una buena propuesta es pequeña, cabe en la semana, dice a qué objetivo sirve y sale de algo que has contado. «Sé más atento» no vale. «A Carmen la operaron el miércoles, mándale un mensaje» sí.

## Cada mes y cada año

**El mes** mira la evolución: qué objetivos se mueven, qué propuestas te sirvieron y cuáles ignoraste, qué ideas siguen vivas, y el álbum del mes.

**El año** es un anuario: doce meses, las mejores fotos, la gente que estuvo, lo que aprendiste, lo que temías y no pasó, y cómo has cambiado respecto a la brújula de enero. Termina escribiendo la siguiente.

Cada nivel se construye con el anterior, y el agente vuelve al diario para comprobar lo que cita.

## Las fotos

Las adjuntas a la nota del día, con una frase si quieres. El agente las enseña en las revisiones con tus palabras al lado. Elige las que tienen una historia contada, de cuatro a seis por semana, y no las edita ni las renombra. No adivina quién sale: usa lo que has escrito.

## Reglas para que te puedas fiar

1. Todo lo que afirma enlaza al día en que lo dijiste. Si no lo sabe, lo dice.
2. Lo que deduce lo presenta como posibilidad, con los días que lo apoyan.
3. No haber contado algo no significa no haberlo hecho.
4. Propone poco. Si ignoras una propuesta dos veces, no la repite.
5. De los demás guarda detalles para cuidarlos, no juicios.
6. No escribe a nadie ni publica nada por ti.
7. No es terapia ni consejo médico. Si cuentas algo que indica peligro, para, te lo dice y te anima a buscar ayuda ya.
8. Si pides olvidar algo, lo borra de todas partes.

## Privacidad

Los archivos están en tu ordenador, pero lo que lee el agente, fotos incluidas, se envía al proveedor del modelo, salvo que uses uno local. No publiques nunca tu vault.

## Para el agente: cómo empezar

1. Si la carpeta ya tiene notas, no las toques. Propón una subcarpeta y espera respuesta.
2. Haz la pregunta de la brújula y deja hablar. Pregunta lo que falte, de una en una.
3. Propón los objetivos con sus palabras. Cuando diga que sí, escribe `brujula.md`.
4. Crea la estructura completa, con sus portadas, y un archivo de reglas corto. Configura la nota diaria de Obsidian en `diario/` y los adjuntos en `fotos/`.
5. Pídele que cuente su día ahora y procésalo en el momento.
6. Escribe ya una minirrevisión con eso: algo que ha hecho bien y una propuesta. Que vea para qué sirve en la primera sesión.
