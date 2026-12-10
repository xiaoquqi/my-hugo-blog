---
title: "Dar el trabajo a la IA y reservar tiempo para pensar: cinco hábitos"
description: "Al trabajar con compañeros de marketing y recursos humanos, encontré cinco hábitos útiles: elegir un modo que ejecute, definir el resultado, aprender del historial, exigir evidencia y reutilizar el método."
date: "2026-12-09T08:00:00+08:00"
slug: "give-ai-the-work-keep-time-to-think"
author: "Ray Sun"
categories: ["IA en el trabajo"]
tags: ["IA", "Agentes", "Automatización de oficina", "Prompts", "Métodos de trabajo"]
draft: false
---

Hace poco impartí una formación de IA a compañeros de marketing, recursos humanos y otros puestos no técnicos. Trabajamos con sus tareas reales, sin empezar por memorizar plantillas de prompts.

De esa experiencia me quedo con cinco hábitos. Permiten delegar la ejecución repetitiva sin dejar de asumir la definición del trabajo, el criterio y la comprobación.

<!-- more -->

## 1. Elegir un entorno que pueda ejecutar la tarea

Recibir consejos en un chat y tener un agente que consulte fuentes, actualice un archivo y lo compruebe son formas de trabajar diferentes. Primero reviso si la herramienta puede acceder a la información necesaria y entregar algo que podamos inspeccionar.

Para compañeros en China, recomiendo probar WorkBuddy. En la interfaz que utilicé, Work está orientado a oficina y Code a desarrollo. DeepSeek V4.1 Flash es una opción inicial para mi forma de trabajar; sus [notas oficiales](https://api-docs.deepseek.com/updates/) mencionan mejoras para WorkBuddy y otros entornos.

Con Claude considero Cowork y [Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5). En las herramientas de OpenAI, ahora prefiero Codex con GPT-6.2 Sol, que también está disponible en [ChatGPT Work](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol). Importa más poder completar el trabajo que recordar una etiqueta o un botón. Los modelos y las interfaces seguirán cambiando.

## 2. Encargar un resultado con fuentes y criterios de aceptación

Lo planteo como cuando asigno trabajo a un compañero: qué necesito, dónde está la información y cómo comprobaremos la entrega. No hace falta describir cada clic.

Un ejemplo anonimizado de nóminas sería:

> Completa los campos de asistencia de la hoja de nóminas de este mes. Obtén los datos del módulo de confirmación de asistencia de Feishu HR para las tres entidades de la empresa. Deduce las convenciones de las hojas anteriores y respeta el formato actual. Contrasta los datos con los informes originales y el historial. Explica cómo has verificado el resultado y separa los datos ausentes o contradictorios.

Dejo que el agente organice la ejecución y corrijo su comprensión cuando hace falta. Un objetivo claro permite discutir los errores con referencias concretas.

## 3. Deducir las reglas a partir del trabajo anterior

Llamo a esto prompting inverso: mostrar entregas terminadas, pedir al agente que deduzca las reglas y hacer que las revise alguien que conoce el negocio.

En nuestro registro de pedidos, la entidad del cliente, el importe, la moneda y las fechas proceden de correos, órdenes de compra y facturas. Podemos pedir:

> Estudia el historial y propón el significado, las convenciones y la fuente de cada campo. Revisa los correos y adjuntos del último mes para detectar pedidos nuevos o modificados. Prepara un ejemplo con evidencia para cada dato. Señala las dudas y espera a que confirme las reglas antes de procesar el lote.

El historial también puede contener errores. Reproducir su formato no demuestra que las reglas sean correctas. Por eso revisamos primero un ejemplo y sus fuentes.

## 4. Buscar cómo podría fallar la conclusión

En calidad de software intentamos encontrar casos que rompan el sistema. La misma actitud sirve para revisar un trabajo de oficina.

Supongamos que un cliente debe 1.000 dólares y recibimos 800. ¿Los 200 restantes son necesariamente impuestos? Podrían intervenir comisiones, conversión de moneda, un pago parcial o un registro mal asociado. Es un ejemplo para comprobar hipótesis, no una regla contable.

Hay que pedir el registro original del pago y los justificantes, y contrastar las explicaciones. Si falta evidencia, el dato debe quedar pendiente en lugar de recibir una clasificación que solo hace parecer completa la tabla.

La experiencia nos ayuda a formular preguntas. La evidencia permite sostener las respuestas.

## 5. Invertir en un método reutilizable

Enseñar al agente puede llevar veinte minutos para una tarea que yo hago en dos. La comparación cambia si la repetimos muchas veces al año y varios compañeros hacen lo mismo.

Conviene conservar ejemplos, reglas, referencias y comprobaciones. Compartirlos dentro de la empresa convierte una prueba individual en experiencia del equipo.

Quiero un asistente que vaya quitándome trabajo repetitivo para reservar tiempo a entender y decidir. Es el mismo cambio que describo en [del control de cada paso a la responsabilidad por el resultado](/es/ai/from-process-to-outcomes/).
