---
layout: ../../layouts/PostLayout.astro
title: "Agente = modelo + arnés"
date: "2026-12-15"
description: "El modelo decide y el arnés hace que ocurra. Qué es un arnés de agente, para qué se utiliza y los tres tipos que se esconden detrás de la misma palabra."
image: /images/posts/agente-modelo-arnes.png
tags: ["IA", "Agentes LLM"]
imageAlt: Un robot simpático con un arnés naranja, rodeado por tres anillos con un chip, una carpeta y una red, uno por cada tipo de arnés
---

# Agente = modelo + arnés

En el [último artículo](/blog/agentes-cuquis-lo-que-hay-detras-de-la-mascota) puse a trabajar juntos a dos agentes cuquis y terminé auditándolos. Lo más interesante no lo encontré en los agentes, sino a su alrededor: el servidor que los coordina, las reglas que decide el código y no el modelo, el registro de lo que hace cada uno.

Todo eso tiene nombre. Se llama **arnés** (*harness*), y es la parte de un agente que no sale en las demos.

El problema es que se usa la misma palabra para cosas bastante distintas. En este artículo cuento qué es un arnés, cuánto importa y los tres tipos que te vas a encontrar.

---

## Primero, qué es un agente

Lo conté con calma en [Qué son realmente los agentes LLM](/blog/que-son-realmente-los-agentes-llm), así que aquí va la versión corta. Un chatbot responde texto. Un agente decide, actúa y mira qué ha pasado antes de volver a decidir.

El detalle importante es que el modelo, por sí solo, no puede hacer nada de eso. No abre archivos ni ejecuta comandos: genera texto. Cuando un agente «lee un archivo», en realidad el modelo ha escrito algo parecido a «quiero leer `unidades.py`». Otro programa lo ha leído y le ha devuelto el contenido.

**Ese otro programa es el arnés.**

---

## El modelo decide, el arnés hace que ocurra

De ahí sale la fórmula del título. El modelo pone el criterio. El arnés pone todo lo demás:

- **El bucle:** preguntar al modelo, ejecutar lo que pide, devolverle el resultado y repetir.
- **Las herramientas:** qué puede pedir y qué recibe cuando algo falla.
- **Los permisos:** qué se ejecuta sin más, qué necesita tu visto bueno y qué no se ejecuta nunca.
- **El contexto:** qué ve el modelo en cada paso y qué se queda fuera.
- **La verificación:** qué tiene que comprobar antes de decir «ya está».
- **La observabilidad:** qué queda registrado para entender después qué pasó.

No es lo mismo que el prompt. Puedes escribir «no borres los tests» y confiar en que el modelo haga caso. O puedes hacer que borrar los tests sea imposible. Lo primero es una petición. Lo segundo es un arnés.

---

## Para qué se utiliza

- **Para que el agente pueda actuar:** leer archivos, consultar datos, ejecutar comandos.
- **Para que no haga lo que no debe:** tocar producción, gastar dinero, enviar algo en tu nombre.
- **Para que el resultado sea fiable:** que compruebe su trabajo y quede rastro de lo que hizo.

### ¿De verdad importa tanto?

En febrero, el equipo de LangChain [publicó un experimento](https://langchain.com/blog/improving-deep-agents-with-harness-engineering): mejorar su agente de código sin cambiar de modelo. Le hicieron verificar su trabajo antes de terminar, le avisaban cuando editaba el mismo archivo una y otra vez y ajustaron cuánto razonaba en cada fase. En Terminal Bench 2.0 pasó del 52,8 % al 66,5 %. **Son 13,7 puntos más con el mismo modelo.**

Es un solo agente y un solo benchmark, y lo cuenta una empresa que vende herramientas para agentes. No lo tomaría como una ley. Pero basta para tomarse el arnés en serio.

---

## Tres arneses con el mismo nombre

Cuando alguien dice «he montado un arnés», puede estar hablando de tres cosas. Cambia quién lo construye y qué decide.

| Tipo | Dónde está | Quién lo hace | Qué decide |
| --- | --- | --- | --- |
| **De fábrica** | Dentro del agente | El fabricante | Cómo trabaja el agente |
| **De proyecto** | En tu repositorio | Tú o tu equipo | Cómo se trabaja en tu proyecto |
| **De coordinación** | Entre varios agentes | Tú | Quién hace qué y quién da el visto bueno |

### El de fábrica

Claude Code, Codex, Muse o Dot ya traen el suyo: su bucle, sus herramientas y sus permisos. No lo construyes, lo eliges. Por eso dos productos con modelos parecidos pueden comportarse de forma tan distinta.

Tiene una particularidad: envejece. [Anthropic cuenta](https://claude.com/blog/harnessing-claudes-intelligence) que un arreglo pensado para un modelo se convirtió en un lastre con el siguiente. **Cada pieza de un arnés es una suposición sobre lo que el modelo no sabe hacer**, y las suposiciones caducan.

### El de proyecto

Es lo que pones en tu repositorio para que el agente no llegue a ciegas: las normas en un `AGENTS.md`, las decisiones escritas, los tests que debe pasar y los comandos que no puede ejecutar.

Un equipo de OpenAI [lo aprendió construyendo un producto entero con Codex](https://openai.com/index/harness-engineering/). Al principio avanzaban más despacio de lo esperado, y la culpa no era del modelo: al entorno le faltaban herramientas, estructura y definición.

Hay proyectos que te ayudan a montarlo, como [rsc-harness](https://github.com/ericrisco/rsc-harness), de Eric Risco, que equipa un repositorio para trabajar con Claude Code, Codex y otros asistentes. También puedes empezar a mano, con un archivo de normas y unos tests decentes.

### El de coordinación

Es el menos conocido y el que yo tuve que construir. Dot y Muse ya traían su arnés de fábrica, pero ninguno sabía que el otro existía. Les puse un servidor en medio con reglas muy simples: cada uno se identifica con su token, los comentarios son datos y no órdenes, y nada sale hacia fuera sin mi visto bueno.

Ninguna de esas reglas es inteligente, y esa es la gracia. La inteligencia la ponen los agentes. El arnés pone el orden, y **sigue siendo tuyo cuando cambias de agente**.

---

## ¿Cuál necesitas?

Menos del que crees:

- **Si usas un agente para tareas sueltas**, basta con el de fábrica. Elige bien y revisa sus permisos.
- **Si trabaja en un proyecto que dura**, añade el de proyecto. Empieza por las normas que ya le has repetido tres veces.
- **Si hay varios agentes, o acceso a algo delicado**, necesitas el de coordinación. Antes no: un solo agente bien atado da menos trabajo que dos hablando entre ellos.

---

## Tres preguntas para revisar el tuyo

1. **¿Qué tienes en el prompt que debería estar en el código?** Si incumplir una norma te costaría un disgusto, no la dejes en una petición.
2. **¿Cómo te enteras cuando se equivoca?** Si la respuesta es «lo veo yo», un día no mirarás.
3. **¿Qué regla pusiste por un modelo que ya no usas?** Quítala y comprueba si pasa algo.

El modelo se cambia en una línea de configuración. El arnés es lo que has aprendido sobre tu trabajo, escrito donde no se pueda ignorar.

### Fuentes

- [LangChain: Improving Deep Agents with harness engineering](https://langchain.com/blog/improving-deep-agents-with-harness-engineering)
- [Anthropic: Harnessing Claude's intelligence](https://claude.com/blog/harnessing-claudes-intelligence)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [Eric Risco: rsc-harness](https://github.com/ericrisco/rsc-harness)
