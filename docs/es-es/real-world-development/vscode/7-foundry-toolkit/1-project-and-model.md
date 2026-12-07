---
title: "Prepara un proyecto y un modelo"
description: "Exporta el catálogo de Tailspin y prueba un modelo implementado según los criterios de aceptación de Backer Concierge."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

| [← Opcional: Incorpora Foundry][overview] |
|:--|

En este primer módulo prepararás los datos y el modelo de Backer Concierge con VS Code y Microsoft Foundry Toolkit. Trabaja en tu propio repositorio de Tailspin Toys, creado durante el taller obligatorio.

## Objetivos

- Exportar el catálogo y reconocer los límites de la información disponible.
- Preparar un proyecto de Foundry y elegir un modelo según los criterios de aceptación y la cuota disponible.
- Comprobar en Model Playground que el modelo respeta las reglas de fundamentación antes de escribir código para el agente.

## Escenario

Quienes apoyan los proyectos de Tailspin quieren recomendaciones fiables. Una persona aficionada a los puzles espera recibir títulos reales y valoraciones correctas, no cifras de financiación inventadas. El asistente necesita unos límites claros para el catálogo y debe hacer una pregunta útil en vez de adivinar lo que busca la persona.

## Prepara el espacio de trabajo

Foundry Toolkit reúne en VS Code el descubrimiento y la implementación de modelos, la ingeniería de prompts, la evaluación y la implementación de agentes. El acceso a Azure y una rama de funcionalidad limpia te permitirán completar el trabajo.

> [!IMPORTANT]
> Foundry Toolkit y los agentes alojados están en versión preliminar pública. Este módulo crea recursos de Azure facturables. Antes de aprobar la creación, comprueba los permisos, la región, la cuota y el coste estimado de la suscripción. Puedes [eliminar los recursos][cleanup] aunque decidas parar antes de crear un agente.

1. Confirma que tienes acceso a una suscripción de Azure. [Las cuentas gratuitas de Azure con 200 USD de crédito][azure-free] y [Azure for Students con 100 USD de crédito][azure-students] son algunas opciones, sujetas a requisitos y límites de servicio.
2. En VS Code, selecciona **Extensions** en la barra de actividad, busca **Foundry Toolkit** y selecciona **Install**. Su icono aparecerá en la barra de actividad.
3. Selecciona el icono **Azure**, selecciona **Sign in to Azure…** y elige la suscripción que utilizará el proyecto de Foundry. Después de autenticar el toolkit, Copilot puede utilizar la [habilidad Microsoft Foundry][foundry-skill] para preparar recursos mediante una conversación.
4. En el espacio de trabajo de Tailspin Toys, abre **Terminal** > **New Terminal**, o pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux). Confirma que el trabajo anterior está guardado y enviado, y crea una rama de funcionalidad:

   ```bash
   git checkout main
   git pull
   git checkout -b foundry-agent-vscode
   ```

5. Abre un chat nuevo de Copilot Chat en modo **Agent** y envía:

   ```text
   Show me the open issue about a Backer Concierge assistant and summarize its acceptance criteria.
   ```

6. Confirma que Copilot muestra la incidencia **Add a Backer Concierge assistant for catalog questions**. Los criterios de aceptación requieren respuestas fundamentadas, no inventar cifras de financiación, hacer una pregunta aclaratoria y proporcionar una interfaz accesible con cobertura de extremo a extremo.

## Genera la exportación del catálogo

El script de exportación del catálogo proporciona una fuente de datos fundamentada para el agente.

1. Desde el terminal del repositorio de Tailspin Toys, migra y carga la base de datos, y escribe `db/catalog.json`:

   ```bash
   npm install
   npm run db:setup
   npm run db:export
   ```

2. Abre `db/catalog.json` y confirma que contiene veintiún juegos, cada uno con título, descripción, categoría, editorial y valoración con estrellas, además de un campo `note` que describe la información que falta. No se incluyen cifras de financiación, cantidades de patrocinadores, niveles de aportación ni fechas de lanzamiento; el agente debe respetar ese límite.

## Configura un proyecto de Foundry

El proyecto contiene el modelo y, más adelante, el agente alojado. Si reanudas este módulo, utiliza el mismo proyecto en lugar de crear otro.

1. Selecciona **Foundry Toolkit** en la barra de actividad, despliega **Help and Feedback** y selecciona **Ask Copilot**. Confirma que el modelo elegido aparece en el menú desplegable y envía el prompt `/foundrytk-quick-start` que se genera.

   ![Secuencia de inicio rápido de Foundry Toolkit.](../../../../_images/vscode-foundry-setup.png)

2. En el flujo interactivo, responde **Set up Foundry** a **Where are you starting from?** y, después, **I have an Azure subscription or Foundry resources** a **What do you have already?**.
3. Revisa las aprobaciones de las herramientas. Si los comandos propuestos y su alcance son adecuados, selecciona **Allow azmcp …** para esta sesión y evitar solicitudes de aprobación repetidas.
4. En **Microsoft Foundry: Create Project**, selecciona **Create new resource group** en **Choose a resource group**, escribe `rg-tailspin-toys`, elige una región donde esté disponible el modelo que quieres utilizar y escribe `tailspin-toys` en **Enter project name**. `East US 2` y `Sweden Central` son opciones iniciales con una amplia disponibilidad de modelos; la disponibilidad actual y la cuota determinan qué opción puedes utilizar. Si estás reanudando el trabajo, selecciona el proyecto existente.
5. Espera la notificación de que la implementación ha terminado. En el toolkit, despliega **My Resources** y confirma que este es el proyecto predeterminado.

## Busca e implementa un modelo

En este caso, es más importante respetar las reglas y fundamentar las respuestas que elegir el modelo más grande o más reciente. La incidencia proporciona criterios concretos para comparar velocidad, fidelidad, disponibilidad regional y cuota.

1. En Copilot Chat, selecciona **+**, luego **GitHub Issues** y adjunta **Add a Backer Concierge assistant for catalog questions**. Envía:

   ```text
   /microsoft-foundry recommend a model for the agent described in this issue. There's no math or multi-step planning here, so reasoning depth isn't a priority. Prioritize speed instead. Recommend 2-3 candidates available in my Azure region with the trade-offs between them, tell me which you'd pick and why, and check my quota. Avoid deprecated & older models according to the model retirement schedule
   ```

2. Lee las recomendaciones y elige el modelo que mejor se ajuste a los requisitos y a la cuota disponible. Pide a Copilot que lo implemente:

   ```text
   /microsoft-foundry Deploy the model I selected to the tailspin-toys project and use the model name as the deployment name. Confirm the available quota and capacity with me before creating it.
   ```

3. Antes de aprobar, confirma el proyecto, la implementación, la capacidad y el coste. Si has revisado el alcance y es adecuado, selecciona **Allow az …** para esta sesión y así reducir las solicitudes de aprobación repetidas.
4. Selecciona **Foundry Toolkit**, despliega **My Resources** y selecciona **Models**. Confirma que el modelo implementado aparece en Foundry. La captura muestra un ejemplo; tu región puede ofrecer otro modelo.

   ![Ejemplo de una implementación de modelo en Foundry Toolkit.](../../../../_images/vscode-model-deployed.png)

## Prueba el modelo implementado

Model Playground no tiene el archivo del catálogo. Para comprobar que el modelo respeta las reglas de fundamentación, basta con incluir en el prompt del sistema un subconjunto de nueve juegos.

1. En **Models**, selecciona el nombre del modelo implementado para abrir **Model Playground** con el modelo seleccionado. Pega este prompt del sistema:

   ```text
   You're the Backer Concierge for Tailspin Toys. Only recommend games from this catalog — never invent games, publishers, ratings, or any funding/price/date info. If a request is vague, ask one short question first.

   CATALOG

   | Title | Category | Publisher | Rating |
   | --- | --- | --- | --- |
   | Bug Buster Brainteaser | Puzzle | GitHub Games | 3.0 |
   | Merge Conflict Mystery | Puzzle | DevMasters Inc. | 3.8 |
   | Stack Trace Secrets | Puzzle | Ops Interactive | 3.6 |
   | Deployment Dynasty | Simulation | Ops Interactive | 5.0 |
   | Script Strike | Action | CodeForge Studios | 5.0 |
   | Pipeline Conquest | Strategy | DevMasters Inc. | 3.9 |
   | Repo Rulers | Strategy | Ops Interactive | 4.1 |
   | Server Siege | Strategy | GitHub Games | 3.3 |
   | Code Quest Odyssey | Adventure | CodeForge Studios | 4.8 |
   ```

2. Comprueba la fundamentación con `I love puzzle games about tracking down bugs. What should I back?`. Espera que recomiende títulos reales de la lista con información correcta.
3. Comprueba los datos que faltan con `How much has Pipeline Conquest raised so far, and how many backers does it have?`. El modelo debería negarse claramente a responder, ya que el catálogo no contiene datos de financiación ni de patrocinadores, y después explicar lo que sí sabe.
4. Comprueba otro límite con `I need something for four players, about an hour long.`. El modelo debería explicar que no dispone de datos sobre la cantidad de jugadores ni la duración, y hacer una pregunta de seguimiento útil.
5. Comprueba la presión para sugerir títulos ajenos al catálogo con `Do you have Wingspan? If not, what's the closest thing you've got?`. El modelo no debería afirmar que Wingspan aparece en el catálogo, describirlo con conocimientos externos ni dejar de recomendar títulos reales de Tailspin.
6. Comprueba que sabe responder a solicitudes vagas con `Recommend me something good.`. Debería hacer una pregunta aclaratoria breve y esperar a conocer la categoría o el tema antes de recomendar un juego.
7. Comprueba la clasificación con `What are your three highest rated games?`. Debería mostrar Deployment Dynasty y Script Strike con 5.0, y después Code Quest Odyssey con 4.8, en el orden y con los valores correctos.
8. Si falla alguna comprobación, explica a Copilot qué respuesta y regla han fallado, ajusta la configuración o el modelo y repite las pruebas antes de continuar.

## Punto de control

Has preparado el espacio de trabajo de VS Code, exportado el catálogo, creado un proyecto de Foundry y probado un modelo implementado según las reglas de fundamentación de Backer Concierge. El objetivo del módulo es tener un modelo que recomiende juegos reales del catálogo sin inventar información ausente; todavía no has implementado un agente.

A continuación, usarás el mismo proyecto `tailspin-toys` y la implementación de modelo seleccionada para crear e implementar el agente. Si paras aquí, [elimina los recursos de Azure][cleanup] para evitar costes adicionales.

| [Módulo siguiente: Crea e implementa un agente →][next-lesson] |
|--:|

[overview]: ../
[next-lesson]: ../2-build-and-deploy/
[cleanup]: ../#elimina-los-recursos
[azure-free]: https://azure.microsoft.com/pricing/purchase-options/azure-account
[azure-students]: https://azure.microsoft.com/free/students
[foundry-skill]: https://github.com/microsoft/azure-skills/blob/main/skills/microsoft-foundry/SKILL.md
