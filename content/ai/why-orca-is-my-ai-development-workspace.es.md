---
title: "Por qué Orca se ha convertido en mi entorno principal de desarrollo con IA"
description: "Combino Claude Code y Codex en sus interfaces nativas, mientras Orca reúne sesiones, cambios, entornos remotos y coordinación mediante bots."
date: "2026-12-06T08:00:00+08:00"
slug: "why-orca-is-my-ai-development-workspace"
author: "Ray Sun"
categories: ["Desarrollo con IA"]
tags: ["Orca", "Claude Code", "Codex", "Agentes", "Herramientas de desarrollo"]
draft: false
---

Últimamente he dejado de usar Cursor y VS Code como entornos principales. Después de probar varias combinaciones, la que mejor encaja conmigo es trabajar con Claude Code y Codex nativos y organizar las sesiones en Orca.

Es una descripción de mi práctica, no una clasificación de herramientas. Valoro tener cerca la ejecución, el trabajo remoto y la revisión de resultados.

<!-- more -->

## Mi atención ya no está centrada en editar código

Distingo tres etapas en mi experiencia. En 2023 y 2024 utilizaba sobre todo un IDE tradicional con IA: autocompletado, predicción en línea y un panel donde pedía cambios y los aprobaba. El centro seguía siendo el código.

En 2025 ganaron espacio los agentes nativos. [Claude Code apareció en febrero como versión de investigación](https://www.anthropic.com/news/claude-3-7-sonnet). Empecé a abrir el editor más para entender e inspeccionar los cambios que para hacerlos uno a uno.

Durante 2026 necesité ver varias tareas en marcha. Coordinar contexto, ramas y entornos de ejecución se convirtió en una parte importante del trabajo.

## Reunir lo que necesito para decidir

Al principio veía Orca como un entorno de múltiples terminales pensado para agentes. En el centro conserva la interacción nativa; a un lado muestra las sesiones y su estado; en las vistas de archivos y diferencias puedo revisar el resultado y conectarlo con GitHub.

Lo útil es reducir los saltos entre herramientas cuando quiero saber cómo va una tarea. La [documentación de Orca](https://orca.dev/docs) lo presenta como un IDE de escritorio para varios agentes, con worktrees de Git separados para aislar el trabajo.

El acceso remoto es fundamental para mí. Desarrollo el cliente en Mac y con frecuencia el servidor en Linux. Combino SSH, navegador, reenvío de puertos y un Remote Orca Server conectado mediante Tailscale para continuar desde distintos equipos. Chat UI también me facilita consultar avances desde el móvil o la tableta.

Esa es mi configuración concreta. Instalar la aplicación no proporciona por sí solo la máquina remota ni la red privada.

## Los bots permiten coordinar con flexibilidad

Los [bots](https://orca.dev/docs/bots) pueden organizar los agentes que ya utilizo. Por ejemplo, coordinar una tarea del cliente en Mac y otra del servidor en Linux, creando worktrees y recurriendo a las sesiones adecuadas.

Yo defino el objetivo, las dependencias y las condiciones de aceptación. Prefiero no dibujar de antemano cada llamada intermedia como parte de un flujo inamovible.

También puedo usar ese mecanismo como asistente personal: tareas programadas, comprobaciones y recordatorios. Reutilizo las suscripciones de agentes que ya tengo, dentro de sus permisos y límites, sin contratar necesariamente otro servicio de modelos para cada función.

## Definir el resultado y dar margen para ejecutarlo

He estudiado proyectos como Paperclip y he desarrollado herramientas parecidas. En mis pruebas, trasladar jerarquías humanas y flujos rígidos a los agentes no dio el resultado que esperaba.

Orca encaja conmigo porque organiza el entorno alrededor de cómo trabajan los agentes. Cuanto mejor ejecutan, más me interesa precisar objetivos, restricciones y evidencias de finalización, y menos prescribir todos los movimientos.

Sigo revisando cambios y verificando pruebas. Delegar la ejecución no elimina mi responsabilidad. Cambia dónde concentro la atención, como explico en [del control de cada paso a la responsabilidad por el resultado](/es/ai/from-process-to-outcomes/).
