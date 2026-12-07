---
title: "Conecta el agente al sitio"
description: "Conecta Backer Concierge mediante un proxy local y prueba un widget de chat accesible."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
next: false
---

| [← Módulo anterior: Crea e implementa un agente][previous-lesson] |
|:--|

En este módulo conectarás al sitio Tailspin Toys el agente alojado que has creado en [Crea e implementa un agente][previous-lesson]. Copilot Chat en VS Code creará una integración local, no un punto de conexión público para producción.

## Objetivos

- Mantener las credenciales y los identificadores de conversación de Foundry detrás de un proxy local del lado del servidor.
- Añadir un widget de chat accesible que conserve la continuidad de las conversaciones.
- Verificar el backend y la experiencia completa antes de eliminar los recursos.

## Escenario

Quienes apoyan los proyectos deben poder pedir recomendaciones al asistente sin salir del catálogo. La conversación debe conservar el contexto, funcionar con el teclado y proteger los datos privados de conexión. Para que la experiencia sea fiable, las recomendaciones deben ser honestas y seguras, además de accesibles.

## Reanuda el espacio de trabajo

El agente alojado existente será el destino de la integración. Tailspin Toys es un sitio completamente prerenderizado; por eso, el código del navegador no puede almacenar de forma segura las credenciales del agente.

1. Abre en VS Code el mismo repositorio de Tailspin Toys en la rama `foundry-agent-vscode`. Confirma que el agente alojado del punto de control anterior sigue en estado **Running** en el proyecto `tailspin-toys` y que la sesión local de Azure utiliza su suscripción.
2. Abre Copilot Chat en el modo **Agent** habitual, no en **AIAgentExpert**. Adjunta la incidencia **Add a Backer Concierge assistant for catalog questions** seleccionando **+**, luego **GitHub Issues** y, después, la incidencia.

## Crea y verifica el proxy local

Un proxy local de Azure Functions en `/api` guarda los datos de conexión y reenvía las solicitudes mientras el sitio se ejecuta en local. Copilot puede utilizar **Azure skills** para prepararlo y validarlo.

> [!IMPORTANT]
> Este proxy del taller es solo para desarrollo local. No lo implementes como punto de conexión público anónimo. En producción hacen falta autenticación y controles contra el abuso específicos de la aplicación, como límites de frecuencia o cuotas, restricciones de CORS, supervisión y controles de costes.

1. Pide a Copilot que cree el proxy:

   ```text
   Add a local Azure Functions proxy in api for the static Astro site to call my deployed Backer Concierge securely during development. Use my existing local Azure sign-in to call the hosted agent, keep all credentials out of the browser, protect conversation state with opaque handles, validate requests, sanitize errors, add focused tests, and configure the Astro dev server so /api requests reach the local Function. Don't create public deployment infrastructure.
   ```

2. Antes de aceptar los cambios, revísalos. Confirma que las credenciales y los identificadores de conversación de Foundry no llegan al navegador, que la configuración local está excluida del control de versiones, que las solicitudes están acotadas y que pasan las pruebas específicas.
3. Comprueba el backend antes de crear la interfaz:

   ```text
   Start the local Functions host and test /api/concierge by asking "Which games are under $30?" Show me the sanitized response and confirm that no credentials or internal conversation identifiers are returned.
   ```

4. Revisa la respuesta del terminal. Debe ser JSON válido con una propiedad `response` que contenga la respuesta, no inventar precios y no mostrar credenciales ni identificadores internos de conversación. Si falla alguna comprobación, pide a Copilot que corrija el problema y vuelve a probar el backend.
5. **Keep** los cambios y usa **/clear** para iniciar una conversación nueva, en el mismo repositorio y rama, para crear el widget. Conserva la configuración del proxy local y la conexión al agente alojado.

## Crea y prueba el widget

El backend ya está verificado. Las pruebas de extremo a extremo comprobarán tanto la facilidad de uso como los límites de la información del catálogo.

1. Pide a Copilot que añada el widget:

   ```text
   Add an accessible Backer Concierge chat widget to the Astro site. Connect it to /api/concierge, preserve the conversation using the returned opaque handle, follow the existing design guidance, support keyboard use, and make it testable.
   ```

   ![Widget de Backer Concierge en funcionamiento](../../../../_images/tailspin-toys-backer-concierge-agent.png)

2. Mantén en ejecución la función y el sitio, y comprueba la experiencia completa:

   ```text
   Use Playwright MCP to test the Backer Concierge widget end to end. Verify the core chat flow, conversation continuity, keyboard and accessibility behavior, grounding boundaries, and safe use of the local proxy. Report the results and fix any failures.
   ```

3. Revisa los resultados de las pruebas y los cambios según los criterios de aceptación de la incidencia: respuestas fundamentadas, no inventar cifras de financiación, hacer una pregunta aclaratoria, interfaz accesible y cobertura de extremo a extremo. Confirma que se han corregido los fallos y vuelto a ejecutar las comprobaciones pertinentes.

## Punto de control

Has creado un proxy local que protege las credenciales, conectado un widget accesible y verificado de principio a fin el flujo de conversación con Backer Concierge alojado. El objetivo es tener una integración local probada que respete los límites del catálogo y mantenga fuera del navegador las credenciales y los identificadores internos de Foundry. No supone haber implementado el proxy o el sitio para producción.

Cuando termines, detén los servicios locales y [elimina los recursos de Azure][cleanup] para evitar costes adicionales. Después, vuelve a la [descripción general del taller de VS Code][vscode-overview].

[previous-lesson]: ../2-build-and-deploy/
[cleanup]: ../#elimina-los-recursos
[vscode-overview]: ../../
