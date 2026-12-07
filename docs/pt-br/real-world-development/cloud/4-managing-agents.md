---
title: "Exercício 4: Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente do Copilot na nuvem que assumisse três tarefas diferentes para melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente na nuvem trabalhe de forma assíncrona e autônoma, ainda é importante monitorar essas tarefas.

Há várias ferramentas para gerenciar tarefas atribuídas ao agente na nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nessa central de controle, você vê todas as tarefas do agente que têm pull requests (PRs) abertos. Você pode explorar as operações realizadas e até orientar uma sessão em andamento.

Neste exercício, você vai:

- explorar a página de agentes para monitorar tarefas do agente na nuvem.
- orientar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que seria uma boa oportunidade para adicionar também um modo claro. Como o trabalho já estava atualizando o estilo do site e adicionando controles, pareceu lógico incluir essa funcionalidade. Você orientará o agente para garantir que ele adicione o modo claro junto ao alto contraste.

## Revise as tarefas do agente na nuvem

Vamos verificar o status atual das tarefas atribuídas ao agente do Copilot na nuvem.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel à esquerda. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
   - Atualização da documentação da base de código.
   - Geração de APIs para modificar jogos.
   - Adição de um modo de alto contraste ao site.
3. Selecione uma tarefa em andamento. Revise as operações já realizadas pelo Copilot, que podem incluir:
   - Clonagem do código do repositório.
   - Criação do ambiente de trabalho do Copilot.
   - Configuração de servidores MCP.
   - Execução de várias etapas para concluir a tarefa.

> [!NOTE]
> As etapas listadas variam de acordo com o estado do trabalho e a abordagem adotada pelo Copilot.

4. Observe também o painel de pull request (PR), exibido à direita. Ele permite acompanhar o PR e os arquivos alterados.

## Oriente o agente na nuvem

Agora que você conhece as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão referente à adição do modo de alto contraste. O título exato varia de acordo com o nome escolhido pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade na central de controle](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até que o Copilot conclua a configuração e comece o trabalho. Você saberá que isso aconteceu quando aparecerem mensagens como as mostradas abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    Enquanto trabalhamos no modo de alto contraste, vamos adicionar também um modo claro. Deve haver um controle para esse modo, para que os usuários possam selecionar a opção de exibição desejada.
    ```

    ![Captura de tela da tarefa do agente na nuvem na página de agentes, com a caixa de diálogo de orientação da sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe que o Copilot confirma o recebimento do prompt e o inclui no fluxo de trabalho.

## Deixe o Copilot trabalhar

Como antes, o Copilot começará a trabalhar na tarefa atualizada. Ele incorporará o novo pedido ao fluxo depois de concluir a etapa em andamento quando você enviou a mensagem.

Isso levará alguns minutos; aproveite a pausa para refletir sobre o que aprendeu e explorou até agora.

## Resumo e próximas etapas

Neste exercício, você explorou a página de agentes do Copilot, o ponto central para monitorar e orientar tarefas do agente do GitHub Copilot na nuvem. Nessa central de controle, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho e redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientações.

Você explorou estes conceitos:

- como monitorar tarefas do agente na nuvem pela central de controle e pela página de agentes.
- como redirecionar uma sessão em andamento para solicitar funcionalidades adicionais.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, vamos [iterar sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
