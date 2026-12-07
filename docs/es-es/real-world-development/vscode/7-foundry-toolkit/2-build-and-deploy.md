---
title: "Crea e implementa un agente"
description: "Prepara y depura Backer Concierge en VS Code; después, impleméntalo y pruébalo como agente alojado de Foundry."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

| [← Módulo anterior: Prepara un proyecto y un modelo][previous-lesson] |
|:--|

Este módulo utiliza el catálogo y el modelo probado en [Prepara un proyecto y un modelo][previous-lesson]. Microsoft Foundry Toolkit y su agente personalizado **AIAgentExpert** te ayudarán a crear el agente local y, después, implementarlo como agente alojado desde VS Code.

## Objetivos

- Preparar un agente fundamentado en el catálogo en el espacio de trabajo existente de Tailspin Toys.
- Depurar el comportamiento local con Agent Inspector.
- Implementarlo en el proyecto existente de Foundry y verificar el agente alojado.

## Escenario

Una recomendación fiable debe seguir siéndolo más allá de una sola conversación. Tailspin Toys necesita que el asistente respete los límites del catálogo cuando quienes apoyan los proyectos hacen preguntas vagas o insisten en obtener datos de financiación que no están disponibles. El asistente alojado debe comportarse con la misma fiabilidad que la versión probada en privado.

## Reanuda el espacio de trabajo

El agente utiliza la implementación de modelo existente; no es necesario crear otro proyecto de Foundry.

1. Abre en VS Code el mismo repositorio de Tailspin Toys en la rama `foundry-agent-vscode`. Confirma que existe `db/catalog.json` y que el proyecto `tailspin-toys` y el modelo probado aparecen en **Foundry Toolkit** > **My Resources**.
2. Confirma que has completado el [punto de control anterior][previous-lesson]. Si eliminaste los recursos, vuelve a preparar el proyecto y el modelo antes de continuar.
3. Si todavía no tienes Azure Developer CLI (`azd`), instálalo. La implementación de agentes alojados lo requiere; elige el comando correspondiente a tu sistema operativo:

   ```bash
   # macOS / Linux
   curl -fsSL https://aka.ms/install-azd.sh | bash

   # Windows (PowerShell)
   winget install microsoft.azd
   ```

4. Inicia sesión en la suscripción que utilizaste para el proyecto existente:

   ```bash
   azd auth login
   ```

> [!IMPORTANT]
> Los agentes alojados y Foundry Toolkit están en versión preliminar pública. La implementación crea recursos de Azure facturables. Antes de aprobar los comandos, confirma la suscripción, los permisos, la región, la cuota y el coste estimado.

## Crea y depura el agente

El toolkit genera código en el repositorio actual y abre un chat de Copilot especializado. Agent Inspector permite ver solicitudes locales, eventos y llamadas a herramientas antes de implementar el agente.

1. Selecciona **Foundry Toolkit**, despliega **Developer Tools**, despliega **+ Build** y selecciona **+ Create Agent**. En **Create Agent**, selecciona **Code an agent with Copilot**.

   ![Página de creación de un agente.](../../../../_images/vscode-create-agent.png)

2. En el chat nuevo, confirma que se ha seleccionado **AIAgentExpert**. Sustituye el prompt generado por este prompt personalizado y envíalo:

   ```text
   /foundrytk-quick-start Create a backer concierge AI agent called 'Backer Concierge'. The agent should use the model I deployed to answer catalog questions and recommend games grounded strictly in db/catalog.json. Review the acceptance criteria in the issue titled 'Add a Backer Concierge assistant for catalog questions' and ensure the agent meets them. Generate the code into agent/backer-concierge in the current workspace and ask me if anything is unclear.
   ```

3. Revisa el código generado en `agent/backer-concierge`. Confirma que el catálogo se incluye en el agente que se va a implementar, que pasan las pruebas específicas y que no se van a confirmar credenciales ni archivos del entorno local.
4. Selecciona **Run and Debug** en la barra de actividad e inicia el depurador con <kbd>F5</kbd>. Confirma que Agent Inspector se abre y se conecta al servidor del agente.
5. Reutiliza los seis prompts de [Probar el modelo implementado][model-tests]. Comprueba las respuestas con todo el contenido de `db/catalog.json`; no des por hecho que la clasificación del subconjunto de nueve juegos representa la clasificación del catálogo completo.
6. Alterna entre **Input & Output**, **Events** y **Tools** para inspeccionar las cargas útiles, los eventos de la sesión y las llamadas a herramientas. Si el comportamiento no cumple los criterios de aceptación, pide a Copilot que lo corrija y vuelve a ejecutar las pruebas específicas y las comprobaciones en Inspector antes de implementarlo.

   ![Flujo de depuración local del agente.](../../../../_images/vscode-agent-debug.png)

## Implementa y prueba el agente alojado

La opción **Go production** prepara el agente existente para Foundry. No convierte el proxy que se añadirá en el módulo posterior en un servicio público listo para producción.

1. En Copilot Chat, donde has creado el agente, selecciona **Go production**, sustituye el prompt predeterminado por el siguiente y envíalo:

   ```text
   /foundrytk-quick-start Review this agent for deployment readiness, run its tests, then deploy it to my existing tailspin-toys Foundry project. Show me the deployment status and test the deployed agent.
   ```

   ![Opciones para transferir el trabajo desde el agente AIAgentExpert.](../../../../_images/vscode-go-production-handoff.png)

2. Revisa el chat y el terminal para comprobar los parámetros y las solicitudes de aprobación de comandos. Confirma que la implementación se dirige al proyecto `tailspin-toys` existente y revisa los recursos facturables antes de aprobarla.
3. Si Copilot ofrece un conjunto de evaluaciones, puedes aceptarlo y completarlo como comprobación adicional.
4. Selecciona **Foundry Toolkit**, despliega **My Resources** y selecciona **Agents**. En la pestaña **Agents**, cambia a **Hosted Agent**.

   ![Agente alojado implementado.](../../../../_images/vscode-agent-deployed.png)

5. Selecciona el nombre del agente y confirma que el estado de implementación es **Running**. Cambia a **Playground** y vuelve a probar la fundamentación, los datos ausentes, los juegos que no están en el catálogo, las preguntas vagas y la clasificación con el catálogo implementado.

   ![Respuesta de un agente alojado implementado.](../../../../_images/vscode-agent-response.png)

6. Si la implementación o las respuestas fallan, inspecciona el estado y los registros con Copilot, corrige el problema en el proyecto existente y repite las comprobaciones. No continúes con una implementación que no se haya verificado.

## Punto de control

Has preparado Backer Concierge, depurado la fundamentación en el catálogo con Agent Inspector, implementado el agente en Foundry mediante la opción **Go production** y vuelto a probarlo en Playground. El objetivo del módulo es tener un agente alojado en ejecución que respete los límites del catálogo y no invente información ausente.

A continuación, usarás el mismo proyecto `tailspin-toys`, la implementación del modelo y el agente alojado para conectarlo al sitio. Si paras aquí, [elimina los recursos de Azure][cleanup] para evitar costes adicionales.

| [Módulo siguiente: Conecta el agente al sitio →][next-lesson] |
|--:|

[previous-lesson]: ../1-project-and-model/
[model-tests]: ../1-project-and-model/#prueba-el-modelo-implementado
[next-lesson]: ../3-connect-to-site/
[cleanup]: ../#elimina-los-recursos
