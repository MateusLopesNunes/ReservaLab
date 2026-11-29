---
name: reservalab-implementar-demanda
description: Executa tarefas revisadas de uma demanda do ReservaLab, respeitando o resumo aprovado, o isolamento do ambiente e os pontos de decisão durante a implementação.
---

# Implementar demanda do ReservaLab

Receba a TechSpec, as tarefas, os critérios e o registro da aprovação quando aplicável. Confira o [fluxo acordado](../../../.spc/fluxo-agentico-reservalab/plano.md) e leia [AGENTS.md](../../../AGENTS.md) e as regras afetadas antes de editar.

1. Confirme o escopo e as dependências. Para funcionalidade nova ou mudança de comportamento, só implemente o que estiver coberto pela aprovação explícita do resumo. Uma correção pequena dentro do comportamento definido usa o resumo informativo. Se houver pendência, preserve o trabalho independente e registre qual parte aguarda.
2. Use uma worktree por demanda quando houver Git e suporte. Registre a limitação quando ela estiver indisponível e aponte o que depende dela. Para rodar serviços em paralelo, separe portas e recursos da demanda. A worktree separa o checkout, mas não necessariamente serviços, bancos ou arquivos `.env` ignorados.
3. Preencha a Fase A da checagem de `estado.md` antes do setup: checkout/base, configuração e método, isolamento previsto, fallback, migrações automáticas e segurança dos recursos. Só execute setup que inicia serviços ou migrações quando os itens aplicáveis forem validados. Se a Fase A bloquear, prossiga no trabalho independente.
4. Após provisionar, complete a Fase B antes de iniciar a aplicação ou QA: serviços/portas reais, banco da aplicação, banco de testes, origem/proxy e resultado das migrações. Identifique cada destino por host, porta, nome do banco e projeto/ID, sem registrar URLs ou credenciais. Marque itens não pertinentes como N/A com motivo. Pendente ou bloqueado suspende a ação dependente.
5. Se o setup automático do Codex precisar ser validado, faça isso somente em worktree descartável e com projeto Compose, volume, banco e portas próprios. Registre se o gatilho automático foi observado, não foi acionado ou se o script foi executado manualmente. Preserve credenciais e recursos de outras tarefas ou projetos. Não declare comprovada a execução pela interface com base apenas na execução manual do script.
6. Execute as tarefas na ordem das dependências. Registre ajustes técnicos reversíveis dentro do escopo. Se um ajuste mudar comportamento, regra de produto ou escopo, proponha a mudança com seu impacto e aguarde a decisão antes de alterar a parte afetada. Aplique a [regra Vue](../../../.agents/rules/vue-frontend.md) a componentes previstos e adicionais.
7. Rode as verificações pertinentes ao que mudou e reúna os resultados por critério. Em persistência, inclua migrações, restrições e concorrência quando relevantes. Corrija falhas da mudança e repita as verificações afetadas. Registre o que ficou pendente e por quê.

Entregue ao coordenador o identificador exato da versão implementada (SHA de commit ou SHA-base e fingerprint/manifesto do diff local), os critérios cobertos, a checagem do ambiente, os resultados de verificações com links, os desvios e os bloqueios. Avise quando houver espera ou retrabalho relevante e resuma causa e impacto sem copiar mensagens privadas. O coordenador atualiza `estado.md` e encaminha à [revisão de código](../reservalab-revisar-codigo/SKILL.md) e ao [QA](../reservalab-verificar-entrega/SKILL.md).
