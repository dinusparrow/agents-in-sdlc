---
slug: es-es/real-world-development/vscode/7-foundry-toolkit
title: "Opcional: Incorpora Foundry"
description: "Crea un Backer Concierge con respuestas fundamentadas con VS Code y Microsoft Foundry Toolkit en tres módulos."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

El itinerario obligatorio de VS Code termina al completar el ejercicio 6. Esta extensión opcional utiliza GitHub Copilot Chat y Microsoft Foundry Toolkit en VS Code para convertir el catálogo de Tailspin Toys en un Backer Concierge, implementarlo como agente alojado y conectarlo al sitio mediante un proxy local.

## Escenario

Quienes apoyan los proyectos pueden tener preguntas que no se resuelven con filtros: ¿qué juego encaja con alguien a quien le encantan los juegos de palabras con Git?, ¿qué hace que un juego de puzles sea más adecuado que otro? Tailspin Toys necesita un asistente que recomiende títulos reales del catálogo, haga una pregunta aclaratoria cuando sea necesario y genere confianza al admitir que no dispone de datos de financiación u otra información.

## Módulos

Cada módulo termina con un punto de control funcional. Los tres utilizan el mismo repositorio del alumno, la misma rama y el mismo proyecto de Foundry; no hay que volver a crear el proyecto entre módulos.

| Módulo | Punto de control |
|--------|------------------|
| [1. Prepara un proyecto y un modelo][module-1] | Catálogo exportado y modelo implementado probado con las reglas de fundamentación |
| [2. Crea e implementa un agente][module-2] | Agente local depurado y agente alojado probado |
| [3. Conecta el agente al sitio][module-3] | Proxy local y widget accesible probados de principio a fin |

> [!IMPORTANT]
> Microsoft Foundry Toolkit y los agentes alojados están en versión preliminar pública. Estos módulos crean recursos de Azure facturables, como una implementación de modelo y un agente alojado. Los permisos de la suscripción, la disponibilidad regional, la cuota y el coste pueden limitar la participación.

## Antes de empezar

La extensión utiliza tu repositorio de Tailspin Toys, no el repositorio de documentación del taller.

1. Antes de empezar la función opcional, confirma que el trabajo obligatorio del taller está guardado, confirmado y enviado.
2. Empieza por [Prepara un proyecto y un modelo][module-1]. Si reanudas el trabajo, abre tu repositorio de Tailspin Toys en la rama `foundry-agent-vscode` y confirma que el proyecto `tailspin-toys` y su implementación de modelo siguen disponibles en **Foundry Toolkit** > **My Resources**.
3. Si paras después de cualquier módulo, sigue las instrucciones de [eliminar los recursos][cleanup], salvo que vayas a conservarlos intencionadamente para el módulo siguiente y aceptes los costes que se sigan generando.

## Elimina los recursos

Cuando termines de probar en cualquier punto de control, elimina los recursos de Azure para evitar costes no deseados. La limpieza elimina recursos necesarios para los módulos posteriores; si quieres continuar, tendrás que volver a crearlos.

> [!WARNING]
> Elimina `rg-tailspin-toys` solo si está dedicado a este ejercicio y no contiene recursos que quieras conservar. Si eliminas un grupo de recursos compartido, también borrarás los recursos no relacionados.
>
> Si en el módulo 1 aprobaste otro nombre para el grupo de recursos, sustituye `rg-tailspin-toys` por ese nombre en todos los comandos siguientes.

1. Detén en su terminal cualquier sesión de depuración de Agent Inspector, host de Azure Functions o servidor de desarrollo de Astro que hayas iniciado.
2. Si implementaste el agente alojado en el módulo 2, abre un terminal en el directorio generado del agente que contiene `azure.yaml`, selecciona el mismo entorno `azd` y ejecuta:

   ```bash
   azd down --purge
   ```

3. Comprueba la suscripción seleccionada y si todavía existe el grupo de recursos del taller:

   ```bash
   az account show --output table
   az group exists --name rg-tailspin-toys
   ```

   Si el comando devuelve `false`, la limpieza ha terminado. Si devuelve `true`, inspecciona los recursos del grupo:

   ```bash
   az resource list --resource-group rg-tailspin-toys --output table
   ```

   Comprueba que todos los recursos restantes pertenecen a este ejercicio. Si te detuviste después del módulo 1, también tendrás que eliminar el proyecto de Foundry y el modelo, aunque no hayas implementado un servicio `azd`.

4. Si el grupo de recursos dedicado al taller sigue existiendo y solo contiene recursos que quieres eliminar, ejecuta:

   ```bash
   az group delete --name rg-tailspin-toys --yes --no-wait
   ```

5. Como `--no-wait` devuelve el control antes de que termine la eliminación, vuelve a ejecutar este comando hasta que devuelva `false`:

   ```bash
   az group exists --name rg-tailspin-toys
   ```

## Recursos

- [Foundry Toolkit para Visual Studio Code][foundry-toolkit]
- [Información general sobre la extensión de agente de Microsoft Foundry][foundry-extension]

| [Módulo siguiente: Prepara un proyecto y un modelo →][module-1] |
|--:|

[previous-lesson]: ../6-iterating/
[module-1]: 1-project-and-model/
[module-2]: 2-build-and-deploy/
[module-3]: 3-connect-to-site/
[cleanup]: #elimina-los-recursos
[foundry-toolkit]: https://code.visualstudio.com/docs/intelligentapps/overview
[foundry-extension]: https://learn.microsoft.com/azure/developer/azure-developer-cli/extensions/azure-ai-foundry-extension
