# Coordenação dos agentes do ReservaLab

O chat principal coordena a demanda e usa a skill de planejamento. Três agentes locais executam implementação, revisão independente e QA. O coordenador mantém o registro da demanda e trata as decisões e aprovações com o usuário. Para cada demanda, `.spc/<demanda>/estado.md` é a referência operacional única para fase, decisão, versão, pendências e retomada; copie o [modelo](modelo-estado-demanda.md). [Plano geral](plano.md) · [Skills e resultados da etapa 2](etapa-2-plano-de-execucao.md).

## Papéis e repasses

| Papel | Recebe | Devolve |
| --- | --- | --- |
| Chat principal com `reservalab-planejar-demanda` | Pedido, regras do projeto e decisões já registradas. | Contrato funcional, TechSpec e tarefas. Consolida achados, solicita as decisões previstas no fluxo e mantém o `estado.md` atualizado. |
| [reservalab_revisao](../../.codex/agents/reservalab_revisao.toml) com `reservalab-revisar-plano` ou `reservalab-revisar-codigo` | Modo da revisão, pedido e critérios. No modo plano, contrato, TechSpec e tarefas. No modo código, plano, versão das mudanças e resultados de implementação. | Achados com localização, evidência e impacto. Distingue uma correção objetiva de uma decisão de produto. |
| [reservalab_implementacao](../../.codex/agents/reservalab_implementacao.toml) com `reservalab-implementar-demanda` | Tarefas, critérios, worktree ou raiz autorizada, ambiente e evidência da aprovação quando aplicável. | Mudanças, checagem do ambiente anterior a ações dependentes, resultados das verificações, desvios e bloqueios para o coordenador registrar. |
| [reservalab_qa](../../.codex/agents/reservalab_qa.toml) com `reservalab-verificar-entrega` | Critérios de aceitação, versão candidata, ambiente de teste e resultados anteriores. | Parecer por critério, evidências, limitações e resumo para o PR; confirma o destino de teste e a limpeza dos recursos descartáveis usados para validar o setup. |

As configurações locais ficam em `.codex/agents/`. Os papéis usam o modelo e as permissões definidos pela sessão e seus padrões efetivos. As instruções de cada papel delimitam sua atuação. O isolamento do checkout e dos serviços deve ser definido no ambiente da demanda. [Subagentes no Codex](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Worktrees do Codex](https://learn.chatgpt.com/docs/environments/git-worktrees).

## Sequência de uma demanda

1. O coordenador cria `.spc/<demanda>/estado.md` a partir do [modelo de estado](modelo-estado-demanda.md), planeja e registra os critérios e links para os artefatos em `.spc/<demanda>/`. Para cada campo de formulário relevante, registra apresentação/preenchimento, obrigatoriedade, validação, opções/origem e dependências/estados aplicáveis. Quando faltar uma decisão de produto, faz a pergunta no chat principal, registra a decisão pendente e continua o trabalho independente.
2. O coordenador envia o pedido e os artefatos a uma nova execução de revisão de plano. Para preservar a independência, passe os artefatos e o objetivo e evite encaminhar o parecer de quem elaborou o plano. Incorpore os achados antes de apresentar o resumo. Em funcionalidade nova ou mudança de comportamento, aguarde a aprovação explícita do resumo.
3. Depois do aval aplicável, encaminhe a implementação com as tarefas delegadas e o ambiente da demanda. A checagem no `estado.md` tem duas fases. **Fase A:** antes do setup, conferir worktree/base, script/configuração, ausência de fallback e isolamento previsto, migrações automáticas e recursos exclusivos. Só então permita um setup que inicia serviços ou migra. **Fase B:** depois do provisionamento e antes de iniciar app ou QA, conferir portas e IDs reais, banco da aplicação, banco de testes, origem/proxy e resultado de migrações. Identifique cada destino separadamente por host/porta/nome/projeto, sem URLs ou credenciais. Pendente ou bloqueado suspende a ação dependente; N/A requer motivo. Coordene tarefas que escrevam nos mesmos arquivos em sequência. Mudança de comportamento ou escopo volta ao chat principal e aguarda decisão.
4. Se for preciso validar o setup automático do Codex, o implementador o executa em worktree descartável com projeto Compose, volume, banco e portas próprios. Registra se observou o gatilho automático, se não foi acionado ou se executou o script manualmente, o resultado e os IDs dos recursos. QA confere a evidência e a limpeza somente dos recursos dessa prova. Execução manual não comprova o gatilho automático. Vincule prova reutilizável aos hashes do script e da configuração e invalide-a quando mudarem.
5. Envie a versão candidata com seu identificador (SHA de commit ou SHA-base e fingerprint/manifesto do diff local) para revisão de código independente e, após tratar bloqueios, encaminhe a versão revisada ao QA. A revisão de código começa com contexto próprio, distinto da execução que revisou o plano. Reencaminhe correções para nova revisão e revalidação dos critérios afetados. Em `estado.md`, registre cada resultado como passou, falhou ou não verificado, com identificador da versão, comando/fluxo e link para evidência; mantenha resultados de versões anteriores como histórico. O coordenador também anota marcos, esperas e retrabalho relevantes com causa e impacto.
6. O QA prepara o resumo do PR. Ao abrir o PR, o coordenador registra o link e a situação confirmada em `estado.md` antes de encaminhá-lo para revisão. O PR é a evidência durável do merge; não crie um commit extra somente para registrar esse evento. Ao retomar, confira o estado real do PR e o commit de merge, reconcilie o `estado.md` e só então delegue. Marque como concluída apenas depois de confirmar o merge. A aceitação manual de uma entrega com falha exige decisão explícita e mantém a ressalva.

Em cada repasse, informe o objetivo, o papel, os caminhos dos artefatos, o identificador da versão ou base de comparação, o ambiente, o que pode ser alterado e a saída esperada. Passe os critérios e decisões confirmadas que sejam necessários à etapa. Mantenha as credenciais no ambiente. O coordenador é responsável por fase, decisões, aprovações, pendências, próximo passo, PR, matriz de evidências e marcos no `estado.md`; os demais papéis devolvem o SHA/fingerprint examinado, resultados e links das evidências, além de causas e impactos de esperas ou retrabalho relevantes.

## Quando houver bloqueio

Se o agente personalizado estiver indisponível, use uma execução independente quando o ambiente permitir. Forneça a skill da função, os artefatos e os limites da tarefa. Registre qual mecanismo foi usado. Se nenhuma revisão independente puder ser feita, registre a lacuna e o impacto no fluxo. Para o piloto, confirme o Git e a worktree, o banco isolado e a disponibilidade do remoto no ponto em que cada recurso for necessário.

Para retomar uma demanda, leia primeiro `.spc/<demanda>/estado.md`, confirme a data da última confirmação e compare o registro com o checkout, o commit e o PR disponíveis. Se o PR tiver sido integrado depois da última atualização gravada, atualize a situação e o commit de merge; só então prossiga do primeiro trabalho liberado. Consulte os registros detalhados pelos links do estado. As perguntas ao usuário e as aprovações ficam no chat principal.

## Validação da etapa 3

Em 21/11/2026, os três arquivos TOML foram validados e os caminhos para as skills e o guia foram conferidos. Um ensaio efêmero no App Server do Codex a partir da raiz do projeto abriu quatro execuções. O papel de revisão foi usado em duas sessões independentes. Implementação e QA tiveram uma sessão cada.

- A revisão de plano identificou que o teste de formato não cobria o critério de duplicidade.
- A revisão de código apontou que retornar 204 sempre violava o critério de 404 para item inexistente.
- A implementação manteve a tarefa pendente porque a mensagem do usuário adiava a revisão do resumo.
- O QA manteve o critério sem verificação e a entrega pendente quando só havia banco de desenvolvimento e faltava uma decisão sobre a ressalva.

Os cenários foram simulados. A execução com uma funcionalidade real, worktree e PostgreSQL de testes fica para o piloto.
