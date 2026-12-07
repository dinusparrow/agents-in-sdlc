---
title: "Ejercicio 6 - Itera sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
| :-- |

## Revisa el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir filtros en el cliente y el servidor, Playwright MCP para probarlos manualmente en el navegador y, después, un agente personalizado para implementar funciones de accesibilidad: controles para los modos de alto contraste y claro. También has ampliado el trabajo de la sesión mientras estaba en curso. Ahora publicarás esos cambios locales y los revisarás como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Sigue siendo necesario revisar el trabajo que produce Copilot. Publicaremos los cambios de accesibilidad desde el Codespace, abriremos una solicitud de cambios y revisaremos el diff antes de involucrar al resto del equipo.

## Publica las funciones de accesibilidad

Los controles para los modos de alto contraste y claro que implementaste con el agente personalizado de accesibilidad en los [ejercicios 4][exercise-4] y [5][exercise-5] están confirmados en tu Codespace. Enviémoslos a una rama y abramos una solicitud de cambios para que el equipo pueda revisarlos.

1. Vuelve a tu Codespace.
2. Abre la vista **Source Control** de VS Code.
3. Confirma que tus cambios de accesibilidad están confirmados. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** o con el menú **...** → **Push**.
5. VS Code ofrecerá abrir la rama nueva en github.com. Acepta el aviso o ve al repositorio manualmente y selecciona **Compare & pull request** en el anuncio de la rama.
6. Escribe un título claro, como `Add high-contrast and light-mode toggles`, y una descripción breve de lo que se hizo y por qué.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona **Files changed** para revisar todos los cambios. Presta atención a:
   - los componentes de interfaz para cambiar de modo.
   - el uso del almacenamiento local para conservar las preferencias.
   - los cambios de CSS o estilo para los modos de alto contraste y claro.
   - los atributos de accesibilidad, como las etiquetas ARIA y la navegación con teclado.
   - el código JavaScript/TypeScript que gestiona los cambios de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos. Si todo va bien, verás que se han superado correctamente.

> [!TIP]
> ¿Quieres otra opinión sobre los cambios de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele algo como «revisa esta PR en busca de otros problemas de WCAG» o «sugiere mejoras para la navegación con teclado». Copilot iniciará una sesión para atender el comentario.

## Ejercicio opcional: sigue explorando en local

Trabajar de forma iterativa con un agente del IDE requiere práctica. Puedes repetir el proceso con sesiones nuevas en VS Code. Por ejemplo:

- añade un formulario para expresar interés en un juego en la página de detalles.
- implementa la paginación en la página de la lista de juegos.
- añade validación de entradas y gestión de errores a los métodos de acceso a datos de `src/lib/`.
- amplía el alcance del agente de accesibilidad; por ejemplo, pide que compruebe el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el itinerario de VS Code. En este laboratorio:

- **Has usado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor Playwright MCP y has dejado que Copilot controlara un navegador para comprobar el filtrado antes de abrir una solicitud de cambios.
- **Has dirigido el modo de agente para coordinar cambios en varias capas.** En una sesión has añadido una función de filtrado que afecta al cliente, al servidor y a las pruebas.
- **Has usado un agente personalizado.** Has seleccionado el agente de accesibilidad en el selector y lo has observado mientras implementaba el modo de alto contraste según las directrices del repositorio.
- **Has gestionado y orientado una sesión de agente.** Has revisado los cambios propuestos en línea, aceptado los que querías y ampliado la sesión con una solicitud para añadir el modo claro.
- **Has cerrado el ciclo con una solicitud de cambios.** Has publicado el trabajo local y lo has revisado de principio a fin, como haría tu equipo.

## Revisión y pasos siguientes

Has completado el itinerario obligatorio de VS Code. Puedes detenerte aquí y dar por terminado el taller.

Si quieres ampliar tu experiencia con los agentes de Copilot, los demás itinerarios cubren escenarios relacionados en otros entornos:

- 💻 **[Itinerario de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y traspasos con contexto.
- ☁️ **[Itinerario del agente en la nube](../../cloud/)**: asigna incidencias al agente en la nube, supervisa las sesiones desde la página de agentes e itera de forma asíncrona sobre las solicitudes de cambios.

También puedes seguir ampliando el trabajo de este taller. [awesome-copilot][awesome-copilot] es una buena fuente de archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como extensión opcional, [Incorporar Foundry][exercise-7] usa VS Code y Microsoft Foundry Toolkit para preparar un modelo, implementar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
