---
title: "RAG sin embeddings: nuestro recorrido de Dify a SourceLens"
description: "Una respuesta de soporte necesita comprobar la versión, además del procedimiento. Así llegamos a la búsqueda bajo demanda, y un caso de VMware muestra exactamente qué hemos verificado."
date: "2026-12-07T09:00:00+08:00"
slug: "sourcelens-from-dify-to-on-demand-rag"
author: "Ray Sun"
categories: ["Agentes empresariales"]
tags: ["SourceLens", "RAG", "Dify", "Agentes", "Código abierto", "Gestión del conocimiento"]
draft: false
---

Imaginemos que un cliente pregunta en español, a las diez de su mañana, si su versión admite copias automáticas. Para nosotros puede ser medianoche. Cuando respondemos, quizá su jornada ya ha terminado.

Es un ejemplo para explicar el problema, no un registro público de un cliente. Queríamos dar soporte multilingüe a nuestros propios productos para que una persona pudiera averiguar el siguiente paso cuando lo necesitara.

<!-- more -->

## Montar el chat fue rápido; preparar la documentación, no

La primera versión la hicimos con Dify. Conectar un modelo y una base de conocimiento permitió empezar pronto. Lo que requirió más trabajo fue organizar las fuentes.

El procedimiento para activar una función puede estar en el manual, mientras que las versiones compatibles aparecen en otro documento. Si solo recuperamos las instrucciones, la IA puede indicar con seguridad que se pulse un botón que esa versión no tiene.

A principios de 2025 creamos [KB Builder](https://github.com/cloud2ai/kb_builder) para dividir Markdown por encabezados y conservar el título del documento en cada apartado. Su [primer commit es del 24 de enero](https://github.com/cloud2ai/kb_builder/commit/f8bc58422737058063776c7c5616c2680b1e0b22), y [otro cambio posterior](https://github.com/cloud2ai/kb_builder/commit/a03f98633b8ff0c373936094701e1352a02ae71f) recoge esa incorporación del título.

Buscábamos que una instrucción aislada no perdiera su contexto. Aun así, teníamos que ajustar la recuperación para reunir condiciones repartidas entre documentos. Otra colección de manuales exigía nuevos ajustes. Es nuestra experiencia, no una limitación inevitable de Dify ni de la búsqueda vectorial.

## Seguir las pistas a partir de la pregunta

Al usar Cursor, observé que un agente podía seguir una referencia de un archivo a otro. Un técnico de soporte trabaja de forma parecida: encuentra el procedimiento y comprueba sus condiciones contra la versión del cliente.

En mayo de 2026 empezamos a convertir esa idea en SourceLens. El [primer commit es del 28 de mayo](https://github.com/oneprolabs/sourcelens/commit/7360465d570e798925ca59f00a34595869d0bcd3). Llamamos Harness RAG a esta forma de trabajar.

El agente localiza archivos, lee los pasajes relevantes y vuelve a buscar cuando encuentra una condición de versión o una referencia. La pregunta determina qué consultar a continuación. Las respuestas conservan el vínculo con su evidencia. Las [herramientas de búsqueda y lectura por líneas](https://github.com/oneprolabs/sourcelens/blob/6adaaab801ceb817da6b3cac9b3fb8920c1dd1bf/lensnode/lensnode/agent_tools.py) concretan ese recorrido.

Aquí, «sin embeddings» significa que esta ruta no necesita fragmentos fijos previamente vectorizados. Sigue habiendo que analizar y sincronizar documentos, gestionar versiones y controlar permisos.

## Una pregunta sobre VMware necesita dos fuentes

¿Puede HyperBDR hacer copias incrementales sin agente de una máquina virtual VMware con hardware virtual de versión 4?

El [manual de configuración](https://github.com/HyperBDR/docs/blob/b5ac8035d82c3564dd1b5f813550935f20d7cb43/src/userguide/dr/configuration/_production-site/vmware.md#L50) explica el uso de VMware CBT. La [tabla de compatibilidad](https://github.com/HyperBDR/docs/blob/b5ac8035d82c3564dd1b5f813550935f20d7cb43/src/product-overview/limitations/vmware-agentless.md#L30) aporta la condición decisiva: la versión 4 solo admite sincronización completa. Se trata de la versión del hardware virtual, no de la versión de ESXi.

El registro del 7 de diciembre verifica esos textos y las funciones de búsqueda por palabras y lectura por líneas. Limitar la primera comparación a la página de configuración fue una decisión deliberada. La prueba completa del agente devolvió un error de autenticación 401 y quedó pendiente. Por tanto, no presentamos una demostración integral ni una comparativa que pruebe superioridad frente a Dify.

## La búsqueda no sustituye la gestión documental

Un asistente para clientes debe consultar manuales públicos y notas de versión. Uno interno quizá necesite también apuntes de diagnóstico. Los administradores definen el acceso y los responsables de la documentación mantienen las versiones adecuadas para cada entorno.

Quiero que el cliente pregunte en su idioma y reciba una respuesta útil con evidencia comprobable. Eso debe validarse con preguntas y documentos reales.

[SourceLens es de código abierto](https://github.com/oneprolabs/sourcelens). Para la configuración general, está el [artículo de septiembre sobre la base de conocimiento empresarial](/es/ai/sourcelens-enterprise-knowledge-base/). Aquí he querido explicar el problema de búsqueda que nos llevó a desarrollarlo.
