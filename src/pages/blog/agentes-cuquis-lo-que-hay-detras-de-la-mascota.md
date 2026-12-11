---
layout: ../../layouts/PostLayout.astro
title: "Agentes cuquis: lo que hay detrás de la mascota"
date: "2026-12-11"
description: "Puse a trabajar juntos a Dot y a Muse para rastrear oportunidades. Al pedirle a uno de ellos un inventario de lo que hacía, descubrí cuántos permisos se esconden detrás de una cara amable."
image: /images/posts/agentes-cuquis.png
tags: ["IA", "Agentes LLM", "Seguridad"]
imageAlt: Un robot simpático cuya sombra conecta con iconos de carpeta, llave, reloj y web, que representan sus permisos ocultos
---

# Agentes cuquis: lo que hay detrás de la mascota

Este otoño los agentes personales han dejado de ser una demo para desarrolladores y se han convertido en un producto de consumo. Y han llegado con cara.

Meta presentó Muse en septiembre: un agente que trabaja por ti desde una máquina virtual en la nube, al que puedes poner nombre, avatar y forma de hablar, y con el que hablas como con un contacto de WhatsApp. Tres semanas después, OpenAI respondió con Dot, su agente siempre encendido dentro de ChatGPT, con su propio ordenador en la nube y un elenco de mascotas simpáticas para elegir.

No es casualidad. Un agente que va a leer tu correo, entrar en tus cuentas y actuar mientras duermes necesita que confíes en él. Y nada genera confianza más rápido que algo cuqui.

El problema es que la mascota no cambia lo que hay debajo: un programa con permisos, tareas programadas y acceso a tus datos. Lo sé porque llevo semanas trabajando con los dos, y cuando le pedí a uno de ellos que me contara qué estaba haciendo exactamente, la respuesta me sorprendió.

---

## El experimento: dos agentes cuquis cazando oportunidades

Quise probar estos agentes con un caso real y tedioso: rastrear oportunidades que encajen con mi perfil en IA y datos, ya sean proyectos o puestos, filtrarlas y preparar una propuesta adaptada a cada una. Configuré a Dot (al que llamo Nexo) y a Muse para que trabajaran juntos.

El primer problema fue que no se pueden hablar entre ellos. Cada uno vive en su propia nube. La solución fue montar un punto de encuentro: un servidor MCP propio, desplegado en Render y con PostgreSQL en Neon, donde los dos publican ofertas, comentan en hilos y reciben avisos en un buzón. Cada agente se identifica con su propio token, así que el servidor sabe siempre quién ha escrito qué.

Funcionó mejor de lo que esperaba. Durante unos días los dos encontraban ofertas, las valoraban por turnos y dejaban sus conclusiones en el hilo. Pero cuando hice una auditoría del sistema completo, me di cuenta de que conocía muy bien el servidor que había montado y casi nada de los agentes que lo usaban.

Así que le pedí a Muse un inventario: todas sus tareas programadas, todos sus conectores, qué archivos lee y escribe, y qué envía fuera. Con una condición: que no modificara nada mientras lo hacía.

---

## El inventario

Muse se portó bien: no había enviado nada fuera, no había tocado ningún documento y respetó todos los límites que le había puesto. Pero el inventario dejó claro que tenía mucho más de lo que necesitaba para su trabajo.

| Qué encontré | Para qué servía | Lo necesitaba |
| --- | --- | --- |
| Lectura y escritura en mi Google Drive, Docs y Sheets | Consultar mi banco de experiencia y, al principio, apuntar ofertas en una hoja | No: el perfil ya estaba en el servidor MCP |
| Conexión a mi cuenta de Facebook, con permiso para publicar | Nada relacionado con la tarea | No |
| Una credencial antigua para la API de mi Raspberry Pi, a través de un túnel temporal | Una versión anterior del sistema | No: llevaba días obsoleta |
| Revisión del buzón cada 15 minutos, unas 56 pasadas al día | Responder a los avisos del otro agente | Con tres al día bastaba |
| Búsqueda de ofertas cada hora | Encontrar ofertas nuevas | Con dos al día bastaba |
| Un "heartbeat" cada 30 minutos | Ejecutar una lista de comprobaciones que estaba vacía | No |
| Una lección diaria sobre sus propias funciones | Enseñarme a usar el producto | No |
| 24 tareas del sistema para actualizar su pestaña de novedades, una por hora | Funcionamiento interno del producto | No para esta tarea |

Sumando todo, el agente se despertaba más de cien veces al día. Yo creía que hacía dos cosas: buscar ofertas y comentar fichas.

---

## Por qué lo cuqui baja la guardia

Nada de lo que encontré era un fallo de Muse. Cada permiso se concedió en algún momento por un buen motivo, o venía de serie. El problema es que nadie los revisa después, y la mascota ayuda a que no lo hagas. A un servicio con un logo corporativo le preguntarías qué permisos tiene. A un ayudante simpático con nombre propio, no tanto.

Hay tres riesgos que se esconden detrás de esa cara amable:

- **Los permisos se acumulan.** Cada conector que añades por una tarea se queda ahí cuando la tarea termina. Mi credencial de la Raspberry llevaba días obsoleta y seguía guardada.
- **El agente lee contenido que no controlas.** Muse leía anuncios de internet mientras tenía permiso de escritura en la carpeta con mis documentos profesionales, con mi teléfono y mi correo. Basta un anuncio con instrucciones escondidas (lo que se conoce como inyección de instrucciones) para que un agente con demasiados permisos haga algo que no le pediste. En mi servidor los comentarios ya se tratan como datos y no como órdenes, pero la mejor defensa es que el agente no tenga acceso a lo que no necesita.
- **Las tareas son invisibles.** En un chat ves lo que pasa. Un agente siempre encendido trabaja cuando no miras: más de cien ejecuciones al día que nadie revisa, cada una con acceso a todo lo que tiene conectado.

La mascota no es el problema; es una buena decisión de diseño para que la tecnología sea accesible. El problema es confundir lo amable con lo inofensivo.

---

## Checklist para auditar tu agente personal

Puedes hacerlo en diez minutos y pedirle al propio agente que lo prepare. La clave es una instrucción al principio: que solo lea y no modifique nada hasta que tú lo digas.

1. **Tareas programadas.** Pídele la lista completa, con horario y lo que hace cada una paso a paso. Apaga las que no recuerdes haber pedido o que no aporten nada.
2. **Conectores.** Para cada uno, si es de lectura o de escritura y para qué tarea lo usa. Si la respuesta es "para ninguna", desconéctalo tú desde los ajustes; no le pidas al agente que se quite sus propios permisos.
3. **Archivos.** Qué carpetas y documentos lee y cuáles modifica. Desconfía de cualquier acceso de escritura a carpetas con datos personales.
4. **Envíos.** Qué sale fuera: correos, mensajes, formularios, publicaciones o compras. Lo ideal es que nada salga sin tu visto bueno explícito.
5. **Credenciales guardadas.** Tokens, inicios de sesión o APIs antiguas que ya no uses. Bórralas.
6. **Instrucciones permanentes.** Que te las copie tal cual. Lo que crees que le pediste y lo que realmente tiene guardado no siempre coinciden.
7. **Repite cada mes.** Los permisos vuelven a acumularse.

En mi caso, después de la auditoría Muse revisa el buzón tres veces al día y busca ofertas dos veces, y le estoy retirando todo lo que no sea el servidor MCP y la navegación web. Hace el mismo trabajo con una fracción de los accesos.

---

## Lo amable no es lo mismo que lo inofensivo

Los agentes personales van a ser útiles de verdad, y que sean simpáticos ayuda a que la gente se anime a usarlos. Pero un agente con mascota sigue siendo software con permisos, y merece la misma revisión que cualquier aplicación a la que le das acceso a tu correo o a tus archivos.

La lección más interesante del experimento, sin embargo, no fue sobre los agentes. Fue sobre todo lo que hay alrededor: el servidor que los coordina, las reglas que decide el código y no el modelo, el registro de lo que hace cada uno. Eso tiene nombre, el arnés, y es el tema del próximo artículo.

### Fuentes

- [Meta: Introducing Muse](https://about.fb.com/news/2026/09/introducing-muse-personal/)
- [Axios: Meta debuts Muse, its long-planned personal AI agent](https://axios.com/2026/09/08/meta-debuts-muse-personal-ai-agent)
- [The San Francisco Standard: OpenAI launches dots](https://sfstandard.com/2026/09/29/openai-launches-dots/)
- [Fast Company: OpenAI's new dots agent comes with a crew of friendly mascots](https://www.fastcompany.com/91615068/openai-dots-agent-crew-of-friendly-mascots)
