# Estado da demanda: piloto de Reservas

**Registro retrospectivo criado em 22/11/2026** com base nos artefatos da demanda e nas referências Git locais; os detalhes abaixo não foram registrados em um estado único durante o piloto.

- **Situação:** Concluída
- **Fase:** Encerrada após merge
- **Última confirmação do estado:** 2026-11-22, com base no contexto de continuidade e na referência local `origin/main`
- **Checkout:** worktree registrada na demanda; base indicada como `d9e2d4c`. Checkout atual está na branch `piloto/reservas`, HEAD `1604575`.
- **Versão revisada ou verificada:** a entrega descreve a versão aprovada e testada, mas não anota o SHA exato executado no QA. PR #1 foi integrado no merge commit `215939a519c177fb22093288781f1b7441744df5`.
- **Última decisão/aprovação:** PR #1 aprovado pelo usuário e integrado, conforme o contexto de continuidade.
- **Pendências:** cenário de proxy HTTPS não foi implantado; a preparação automática da interface do Codex não foi comprovada no registro. São limitações/documentação para trabalho futuro, não bloqueios do PR integrado.
- **Próximo passo liberado:** nenhum para esta demanda concluída.
- **PR:** [#1](https://github.com/MateusLopesNunes/ReservaLab/pull/1), integrado (estado conforme registro local; não consultado ao vivo nesta revisão)
- **Merge:** `215939a519c177fb22093288781f1b7441744df5`

## Links dos registros detalhados

- Plano: [plano.md](plano.md)
- Contrato: [contrato-funcional.md](contrato-funcional.md)
- TechSpec e tarefas: [techspec.md](techspec.md), [tarefas.md](tarefas.md)
- Resultados: [entrega.md](entrega.md)

## Checagem do ambiente retrospectiva

O relatório confirma PostgreSQL 17 temporário, porta dinâmica e volume próprio no QA, além de fluxos de navegador com dados fictícios. Como o formato de checklist não existia durante o piloto, `Pendente` abaixo significa que a identidade ou configuração específica não foi registrada; não invalida os resultados descritos em `entrega.md`.

Os registros históricos não mantêm marcos com timestamps consistentes. Não é possível calcular duração de espera ou reconstruir a linha do tempo sem inferência.

| Item | Situação | Evidência segura, identificação e observações |
| --- | --- | --- |
| Worktree e base | Validado | Plano registra worktree e base `d9e2d4c`; QA executado na branch da demanda |
| Serviços e portas | Pendente | QA registra PostgreSQL 17, porta dinâmica e volume próprio, sem projeto/IDs ou portas anotados |
| Banco da aplicação | Pendente | Destino efetivo e identificação segura não constam da entrega |
| Banco de testes | Pendente | PostgreSQL temporário é confirmado, mas host/porta/nome/projeto não foram registrados no relatório |
| Origem e proxy | Pendente | Fluxos locais foram testados; a origem exata não consta. Proxy HTTPS de implantação não foi exercitado |
| Migrações e dados | Validado | Foram verificados banco novo e preservação do equipamento anterior; ver `entrega.md` e tarefas |
| Método de preparação | Pendente | O registro não distingue gatilho automático do Codex e execução manual |
| Setup automático descartável e limpeza | Pendente | Não há evidência de teste do gatilho da interface nem de limpeza desses recursos |
