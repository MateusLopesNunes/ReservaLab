# Continuação do fluxo agêntico do ReservaLab

Registro de continuidade de 22/11/2026. Complemente a leitura de [contexto.md](contexto.md) com este arquivo e confira o estado real do repositório. O documento original contém um diagnóstico histórico; quando houver divergência sobre conclusão ou caminhos, considere o estado abaixo e confirme os arquivos atuais.

## Objetivo e forma de trabalho

O projeto é um portfólio de desenvolvimento agêntico de uma aplicação de reservas, com o máximo de autonomia possível e participação humana nas decisões de produto, na aprovação do resumo técnico e na aprovação do PR. O fluxo começou no chat do Codex e foi experimentado em uma funcionalidade real antes da integração futura com Trello. O usuário quer explicações práticas e quer poder validar os PRs no GitHub.

O chat principal é o coordenador: conversa com o usuário, planeja usando a skill de planejamento, mantém as decisões e encaminha revisão, implementação e QA. O usuário não precisa chamar cada agente individualmente. Cada subagente executado tem contexto próprio e recebe os artefatos relevantes. Os agentes não se chamam automaticamente em sequência; o coordenador faz os repasses. A revisão do plano e a revisão do código devem ocorrer em execuções independentes, conforme [AGENTS.md](../../AGENTS.md) e o [guia de coordenação](../../.spc/fluxo-agentico-reservalab/etapa-3-coordenacao.md).

## Fluxo acordado

1. Analisar a demanda e registrar comportamento, escopo, critérios, falhas, premissas e decisões em `.spc/<demanda>/`. Investigar o contexto antes de perguntar. Se uma decisão de produto indispensável estiver em aberto, apresentar opções e recomendação; continuar o trabalho independente.
2. Preparar TechSpec e tarefas com dependências, critérios e verificações. Revisar o plano independentemente. Apresentar um resumo prático ao usuário e aguardar aprovação explícita antes de implementar funcionalidade nova ou mudar comportamento. Correções pequenas dentro de comportamento definido usam resumo informativo.
3. Implementar em worktree por demanda quando possível, com portas, serviços e banco de testes isolados. Decidir e registrar ajustes técnicos reversíveis dentro do escopo. Mudanças de produto, comportamento ou escopo aprovado dependem de decisão do usuário.
4. Fazer revisão independente de código e QA por critério, corrigir e revalidar achados, consolidar evidências e abrir PR quando autorizado. O usuário revisa e aprova o PR antes do merge. Uma entrega com falhas ou verificações pendentes pode ser aceita somente por aprovação manual explícita, preservando as ressalvas e sem descrever falhas como aprovadas.
5. Registrar decisões, bloqueios, evidências e ponto de retomada. O tempo decorrido não significa aprovação. Consulte os documentos do fluxo para os detalhes e as permissões efetivas da sessão para execução.

## O que foi concluído

- Etapa 1: diagnóstico e plano geral do fluxo em [.spc/fluxo-agentico-reservalab/plano.md](../../.spc/fluxo-agentico-reservalab/plano.md).
- Etapa 2: regra Vue e cinco skills de planejamento, revisão de plano, implementação, revisão de código e verificação de entrega em `.agents/skills/`.
- Etapa 3: coordenação e três configurações em `.codex/agents/`: `reservalab_implementacao`, `reservalab_revisao` e `reservalab_qa`. O chat principal faz o planejamento e a orquestração; não há agente de planejamento separado. Os papéis foram ensaiados em execuções independentes.
- Etapa 4: piloto de Reservas implementado, revisado e validado, com cadastro e login, JWT e refresh token, identificação do usuário e reservas de equipamentos. O PostgreSQL impede sobreposição para o mesmo equipamento e aceita períodos consecutivos. O usuário aprovou o [PR #1](https://github.com/MateusLopesNunes/ReservaLab/pull/1), que foi integrado à `main`. Os registros em `.spc/piloto-reservas/` ainda contêm menções históricas de que o PR aguardava publicação; essas menções ficaram desatualizadas.
- Cadastro de conta: nome, sobrenome, estado, cidade, data de nascimento e sexo são obrigatórios. Estado, cidade e sexo usam opções cadastradas; estado usa a sigla nacional como chave, com `GO`, cidades Ceres e Rialma, e opções de sexo Feminino, Masculino, Intersexo, Outro e Prefiro não informar. Migração e seed constam do PR #1. O plano está em `.spc/cadastro-opcoes/plano.md`.
- Ambiente de worktrees: foram adicionados setup e scripts para preparar um ambiente local isolado e gerar configuração quando aplicável. A preparação foi verificada manualmente em checkout temporário; não foi comprovada sua execução automática pela interface do Codex. Worktrees não compartilham automaticamente arquivos `.env` ignorados pelo Git. `AUTH_ALLOWED_ORIGIN` deve corresponder à origem do frontend que acessa o backend, incluindo porta.
- Lição do cadastro: mencionar campos não define sua apresentação. As skills de planejamento e revisão de plano foram ajustadas para explicitar apresentação, preenchimento, obrigatoriedade, validação, origem e valores de opções, dependências e estados aplicáveis. O usuário aprovou e o [PR #2](https://github.com/MateusLopesNunes/ReservaLab/pull/2) foi integrado à `main`.

As evidências históricas do piloto, incluindo testes, revisão e QA em banco isolado, estão em [entrega.md](../../.spc/piloto-reservas/entrega.md). As migrações e seeds de opções incluem `backend/drizzle/0003_cadastro_opcoes.sql` e `backend/drizzle/seeds/0001_profile_options.sql`. A migração atualizada 0003 não foi aplicada ao banco de desenvolvimento configurado pelo usuário nesta worktree. Antes de qualquer migração, confira o destino e a compatibilidade dos dados, sem expor credenciais; o projeto oferece `npm run db:profile:check`. Os estados retrospectivos estão em [piloto-reservas/estado.md](../../.spc/piloto-reservas/estado.md) e [cadastro-opcoes/estado.md](../../.spc/cadastro-opcoes/estado.md); detalhes não registrados foram marcados como pendentes, sem invalidar evidências existentes.

## Estado local e Git

O repositório remoto é `https://github.com/MateusLopesNunes/ReservaLab`. Em 22/11/2026, `origin/main` apontava para `b15fbbf` (merge do PR #2). A worktree desta conversa é `/Users/Mateus/.codex/worktrees/piloto-reservas/Projeto agentico`, branch `piloto/reservas`, no commit `1604575`, ancestral do merge do PR #2. A `main` local e o checkout principal podem não estar atualizados; confira antes de agir.

Há alterações locais **não commitadas nem enviadas** referentes à correção solicitada pelo usuário: os sete arquivos de regras foram movidos de `.agentes/rules/` para `.agents/rules/`, e referências no `AGENTS.md`, skills e registros foram atualizadas. Os movimentos estavam staged e as demais edições unstaged ao registrar este contexto. Preserve tudo; não sobrescreva nem descarte essas alterações. Este arquivo de continuidade também é uma alteração local. A existência das regras neste novo caminho no checkout principal depende de integrar a correção.

O usuário pediu essa correção de pasta, mas não solicitou commit, push ou merge dela nesta conversa. Confira `git status` antes de qualquer ação de Git. Os links e o conteúdo do contexto original foram atualizados localmente para o novo caminho, mas ele mantém trechos históricos que podem não refletir o estado atual da aplicação.

## Próximos passos

**Etapa 5 — melhorias 1 a 5 documentadas; melhoria 6 recusada.** O usuário autorizou implementar 3, 4 e 5 e recusou a proposta 6. A avaliação está em [etapa-5-avaliacao.md](../../.spc/fluxo-agentico-reservalab/etapa-5-avaliacao.md); o modelo operacional, a matriz de evidências, a checagem de campos e o registro de marcos ficam em [modelo-estado-demanda.md](../../.spc/fluxo-agentico-reservalab/modelo-estado-demanda.md). A tentativa controlada de criar worktree pelo Codex não acionou o setup automático; essa automação continua sem comprovação, conforme [validacao-setup.md](../../.spc/fluxo-agentico-reservalab/validacao-setup.md). A eficácia das novas instruções ainda deve ser observada numa demanda futura. Não há recursos de teste ativos.

A integração Trello, notificações, retomada automática e deploy são futuros e ainda não foram implementados. Visão discutida: um projeto do Codex como pasta para agrupar os chats do ReservaLab e um chat coordenador por demanda/cartão. Quando houver dúvida ou aprovação pendente, o cartão poderia indicar o estado e apontar para o chat; como criar/vincular chats, notificar, iniciar e retomar execuções precisa de desenho e validação técnica. As etapas de decisão humana permanecem. Múltiplas demandas podem avançar concorrentemente com isolamento adequado, tratando dependências e conflitos.

O Trello possui MCP oficial para consultar e atualizar dados e API com webhooks para eventos. Uma arquitetura híbrida foi discutida como possibilidade, sem decisão final ou implementação. Separar custos do Trello, do Codex e de eventual hospedagem quando a integração for planejada.
