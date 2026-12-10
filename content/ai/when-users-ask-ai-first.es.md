---
title: "Cuando el usuario pregunta primero a la IA, ¿sigue siendo la app la puerta de entrada?"
description: "El asistente puede recibir la necesidad antes de que el usuario elija una aplicación. El producto debe aportar un servicio útil y mostrar la interfaz adecuada cuando haga falta decidir."
date: "2026-12-10T09:00:00+08:00"
slug: "when-users-ask-ai-first"
author: "Ray Sun"
categories: ["Productos y negocios con IA"]
tags: ["IA", "Agentes", "Diseño de producto", "Distribución", "Interfaces generativas"]
draft: false
---

Si busco un hotel en París con aparcamiento, antes abría Booking.com, introducía fechas y huéspedes y encontraba el filtro correspondiente. Ahora puedo empezar contando lo que necesito a ChatGPT y recibir los resultados de Booking.com en la conversación.

El [anuncio de aplicaciones de OpenAI](https://openai.com/index/introducing-apps-in-chatgpt/) muestra este tipo de integración. Hablo de incorporar la búsqueda a la conversación, no de haber probado personalmente todo el proceso de pago de una reserva.

<!-- more -->

## La necesidad puede llegar antes que la elección de la app

Hasta ahora elegíamos una aplicación y después expresábamos la necesidad mediante sus controles. Con un asistente puede invertirse la secuencia: primero explicamos lo que queremos y después elegimos el servicio.

Para Booking.com puede ser un canal de captación. Pero la siguiente búsqueda del cliente quizá vuelva a empezar en ChatGPT. Conseguir una reserva no garantiza ser el punto de partida la próxima vez.

Alibaba describió una dirección parecida en su [comunicación de enero de 2026](https://www.alibabagroup.com/en-US/document-1948497434959151104): Qwen integra servicios como Fliggy para planificar y reservar viajes. Una familia que busca un hotel junto al mar y con instalaciones infantiles en Sanya es un ejemplo de petición, no una comprobación mía de cada condición y paso de reserva.

Lo que cambia es quién entiende primero la intención y quién presenta las alternativas.

## El servicio especializado y la distribución son activos distintos

Podría crear una aplicación de presupuesto de viajes en unos días. Si el asistente ya calcula ese presupuesto en la conversación, el usuario quizá no llegue a buscar mi app.

Reservar un hotel requiere algo más: disponibilidad real, precios, gestión del pedido y atención posterior. Esas capacidades siguen siendo importantes. Aun así, quien escucha primero la petición puede influir en qué proveedor recibe la oportunidad.

Anything [anunció la retirada de sus servicios de construcción y alojamiento de apps](https://www.anything.com/docs/closure) en diciembre de 2026. Como no ha explicado públicamente los motivos, no podemos atribuir el cierre al cambio de distribución provocado por la IA. Sí me ayuda a separar dos problemas: poder construir y conseguir que te encuentren.

Desarrollo la cuestión comercial en [el artículo sobre Anything](/es/ai/anything-closure-building-is-not-a-business/). Aquí me interesa qué cambia en el diseño.

## Quitar pasos repetidos y conservar las decisiones

Cuando he criticado de manera provocadora la UI y la UX, me refería a las operaciones manuales repetitivas: aprender dónde está cada filtro, introducir las mismas condiciones y copiar datos entre pantallas.

Un agente puede invocar un servicio o manejar una web existente cuando hay soporte y autorización. El [anuncio de ChatGPT agent](https://openai.com/index/introducing-chatgpt-agent/) muestra ejemplos de esa interacción con el navegador. No garantiza que funcione en cualquier sitio o tarea.

Pero sigo queriendo ver el hotel antes de elegir. Para entender la ubicación necesito un mapa; para comparar, una tabla clara. Antes de pagar quiero ver el importe, las condiciones de cancelación y el destinatario, y poder confirmarlo.

Son requisitos de diseño que yo propondría, no funciones que haya verificado en el ejemplo de búsqueda de hoteles.

## Crear la interfaz alrededor de la decisión

El experimento [Dynamic View de Gemini](https://blog.google/products-and-platforms/products/gemini/gemini-3-gemini-app/) explora generar interfaces interactivas a partir de una petición. La interfaz puede aparecer alrededor de lo que toca decidir, en vez de imponer siempre una secuencia fija de páginas.

El diseño sigue teniendo que asegurar información suficiente, opciones comparables, consecuencias claras y una forma de corregir lo que el agente haya entendido mal.

Cuando pienso en un producto nuevo, parto de que el usuario ya ha contado a una IA lo que necesita. Entonces me hago dos preguntas: ¿por qué el agente encontraría y elegiría mi servicio? Y, cuando llegue la decisión humana, ¿qué debería mostrarle en pantalla?

Esas preguntas influyen en dónde sitúo el valor del producto y en qué momento aparece su interfaz.
