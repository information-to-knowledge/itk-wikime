# Wikiyo

**Tu vida, en una wiki que te ayuda a mejorarla.**

Le cuentas tu día a una nota de Obsidian. La IA lo ordena, lo conecta y cada domingo te devuelve una revisión: qué has hecho bien, a quién deberías escribir, qué idea tenías olvidada y qué puedes hacer la semana que viene.

### [⬇ Descargar el vault](https://github.com/information-to-knowledge/itk-wikime/releases/latest/download/wikiyo-vault.zip)

![Ejemplo de revisión semanal: fotos de la semana, logros, recordatorios de personas y tareas propuestas](img/revision.png)

*La revisión de una semana inventada, con dibujos en lugar de fotos. El aspecto es aproximado: en Obsidian va en una sola columna. [Léela entera](vault/ejemplo/revisiones/Semana%202027-W03%20%28Vega%29.md) o mira [las notas de las que sale](vault/ejemplo/diario/2027/).*

## Cómo funciona

**1. Dices qué quieres.** El primer día cuentas qué te gustaría mejorar: ir al gimnasio tres veces por semana, tener más detalles con tus amigos, construir una marca personal. Es tu brújula.

**2. Hablas cada día.** Abres la nota diaria, dictas un par de minutos y añades alguna foto. Sin orden y sin plantilla.

**3. La IA lo ordena.** Cada cosa va a su sitio: personas, tareas, ideas, libros, preocupaciones, objetivos. Todo queda enlazado.

![Una nota del sábado y las páginas de la wiki que actualiza](img/un-dia.png)

**4. Recibes tu revisión.** Cada semana, cada mes y cada año.

## Qué te devuelve

| | |
|---|---|
| **Lo que has hecho bien** | «Has vuelto al gimnasio después de dos semanas» |
| **Lo que ha notado** | «Puede que no escribas por vergüenza, no por falta de tiempo» |
| **Tu gente** | «A Carmen la operaron el miércoles. Mándale un mensaje» |
| **Ideas olvidadas** | «Esto se te ocurrió el día 8 y Julia te lo acaba de recordar» |
| **Tareas** | Las que dijiste que harías y las que te propone según tus objetivos |
| **Momentos** | Tus fotos de la semana, con lo que contaste de cada una |

La revisión **mensual** añade cómo evolucionas y el álbum del mes. La **anual** es tu anuario: las mejores fotos, la gente, lo que cambió y la brújula del año siguiente.

## Empezar

Necesitas [Obsidian](https://obsidian.md) y [Claude Code](https://code.claude.com/docs).

1. [Descarga el vault](https://github.com/information-to-knowledge/itk-wikime/releases/latest/download/wikiyo-vault.zip) y descomprímelo donde quieras.
2. En Obsidian: *Abrir carpeta como vault* y elige la carpeta.
3. Abre Claude Code en esa misma carpeta y escribe `/empezar`.

| Comando | Qué hace |
|---|---|
| `/empezar` | Te pregunta qué quieres y crea tu brújula |
| `/procesar` | Ordena las notas pendientes |
| `/revisar` | Tu revisión de la semana. También `/revisar mes` y `/revisar año` |
| `/cuidar` | Limpia la wiki, u olvida algo si se lo pides |

Para usarlo desde el móvil, abre el mismo vault en Obsidian con la sincronización que prefieras.

**¿Usas otro agente?** Copia [`wikiyo.md`](wikiyo.md) y pégaselo. Explica la idea completa para que te construya tu versión.

## Qué hay dentro

```
Inicio.md        la portada: empieza aquí
Brujula.md       la persona que quieres ser
diario/          tus notas, una por día
fotos/           tus fotos
wiki/            lo que ordena la IA
  Ahora · Tareas · Indice · Registro
  objetivos/  personas/  ideas/  libros/
  reflexiones/  aprendizajes/  preocupaciones/
revisiones/      tu semana, tu mes, tu año
ejemplo/         una semana inventada. Bórrala cuando quieras
plantillas/      los formatos de las revisiones
CLAUDE.md        las reglas que sigue la IA
```

Son las tres capas de Karpathy: `diario/` y `fotos/` son las fuentes, `wiki/` y `revisiones/` es lo que construye la IA, y `CLAUDE.md` son las reglas.

## Tu privacidad

- Tus notas y fotos están en tu ordenador. Lo que lee la IA se envía al proveedor del modelo; revisa sus condiciones.
- No guardes aquí lo que no quieras que lea.
- **No subas tu vault a un repositorio público.**

Wikiyo no es terapia ni consejo médico.

## Participa

¿Has creado un formato de revisión o un tipo de página que te funciona? Abre un *issue* o un *pull request*, siempre con ejemplos inventados.

Basado en [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), de Andrej Karpathy. Licencia [MIT](LICENSE).
