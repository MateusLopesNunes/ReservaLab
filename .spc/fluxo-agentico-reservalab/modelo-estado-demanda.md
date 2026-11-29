# Modelo de estado da demanda

Crie uma cópia em `.spc/<demanda>/estado.md` no início de cada demanda. Este é o resumo operacional atual. Contrato, plano, tarefas, revisão, QA e entrega continuam nos arquivos detalhados e são vinculados abaixo.

## Estado atual

- **Demanda:** <nome>
- **Situação:** Planejamento | Aguardando decisão | Aguardando aprovação do resumo | Implementação | Revisão | QA | Aguardando PR | Aguardando merge | Concluída | Concluída por aprovação manual | Bloqueada
- **Fase:** <fase ativa ou encerrada>
- **Última confirmação do estado:** <data e hora com fuso; use apenas a data quando a hora não foi registrada>
- **Checkout:** <worktree/caminho, branch e HEAD; ou motivo para não usar worktree>
- **Versão revisada ou verificada:** <SHA do commit; ou SHA-base + fingerprint/manifesto do diff local; e link da evidência>
- **Última decisão/aprovação:** <decisão, responsável e data; ou nenhuma>
- **Pendências:** <itens e dependências; ou nenhuma>
- **Próximo passo liberado:** <ação e responsável; ou nenhum>
- **PR:** <link e situação confirmada; ou ainda não aberto>
- **Merge:** <commit confirmado; pendente; ou não aplicável>

### Links dos registros detalhados

- Contrato e decisões: <caminho>
- TechSpec e tarefas: <caminho>
- Revisão de plano/código: <caminho>
- Resultados e evidências de QA: <caminho>
- Entrega: <caminho>

O coordenador mantém os campos de estado, decisões, pendências, próximo passo e referências ao PR. Atualiza após decisões e aprovações, transições de fase e recebimento dos resultados de implementação, revisão e QA. Registra a versão correspondente a cada parecer. Se o PR for integrado depois da última atualização gravada na branch, o coordenador confere o estado real do PR e o commit de merge ao retomar e reconcilia este arquivo antes de delegar qualquer trabalho. A data acima é a última confirmação, não necessariamente a data da última alteração do arquivo.

Preserve contratos, pareceres e resultados anteriores como histórico. Não altere um resultado aprovado, falho ou não verificado; registre a nova rodada em vez de apagar a anterior. Nunca marque uma demanda como concluída antes de confirmar o merge do PR quando houver PR. A conclusão por aprovação manual exige a decisão explícita definida no fluxo e mantém as ressalvas.

## Verificações e evidências por critério

Registre uma linha por critério e por verificação relevante. A evidência deve identificar a versão exata examinada: prefira o SHA completo do commit; para trabalho ainda sem commit, registre o SHA-base e um fingerprint ou manifesto do diff completo, incluindo alterações staged, unstaged e arquivos novos relevantes. Aponte também o comando, fluxo manual ou artefato que comprova o resultado.

| Critério/verificação | Resultado: Passou/Falhou/Não verificado | Versão (commit SHA ou base + diff) | Comando ou fluxo | Evidência/link | Limitação ou motivo |
| --- | --- | --- | --- | --- | --- |
| <critério ou verificação> | Não verificado | <commit SHA ou base SHA + fingerprint/manifesto> | <comando/cenário> | <caminho para log, relatório ou registro> | <causa/impacto; ou nenhuma> |

Não transfira um resultado aprovado para uma versão posterior sem conferir que a evidência ainda se aplica. Após uma correção, registre o novo commit ou fingerprint e repita as verificações afetadas; preserve a linha anterior como histórico. Se a versão exata não foi capturada, diga isso explicitamente e não atribua a evidência a um commit por inferência. Mantenha falha e não verificado distintos de aprovação manual.

## Marcos, esperas e retrabalho

Registre somente eventos que ajudem a entender o andamento: início e retomada após espera, aprovação ou decisão, passagem de fase, achado de revisão/QA e retrabalho relevante. Datas e horas devem usar fuso explícito; use apenas data quando a hora não foi registrada. Descreva a causa por categoria e o impacto, sem copiar mensagens privadas, dados pessoais ou segredos.

| Marco/evento | Data e hora/fuso | Tipo ou causa | Impacto e resolução |
| --- | --- | --- | --- |
| <evento> | <timestamp ou data> | <decisão, aprovação, ambiente, dependência, revisão, QA ou retrabalho> | <fase bloqueada, correção ou consequência> |

Para uma espera, registre o início e a retomada com a mesma causa; isso permite estimar a duração sem atribuir precisão maior que os registros. No fechamento, resuma as causas observadas e os retrabalhos que mudaram o plano. Não registre cada mensagem nem use os marcos como medida de custo ou produtividade individual.

## Checagem do ambiente

Use `Validado`, `Bloqueado`, `Pendente` ou `N/A`. `N/A` requer motivo. Pendente ou bloqueado suspende a ação dependente; o restante do trabalho independente pode continuar. A checagem tem duas fases, pois portas e destinos efetivos podem só existir depois de provisionar os recursos.

### Fase A — antes do setup ou de iniciar serviços

Preencha estas linhas antes de executar a preparação. Se o setup executa migrações automaticamente, confirme aqui que a configuração gera um ambiente descartável exclusivo, não usa um `.env` existente nem recorre ao banco de desenvolvimento e restringe o bind a loopback antes de permitir essa execução.

| Item | Situação | Evidência segura e observações |
| --- | --- | --- |
| Worktree e base: checkout, branch, commit base e alterações preexistentes conferidos | Pendente | Caminho/branch/commit; não sobrescrever alterações locais |
| Configuração e método: script/configuração revisados; gatilho automático ou comando manual identificado | Pendente | Não afirmar execução automática se só houve execução manual |
| Isolamento previsto: nomes/IDs exclusivos, credenciais geradas fora do registro, bind loopback, destino explícito e ausência de fallback conferidos | Pendente | Referência à configuração/script e commit; parar se `.env` preexistente ou destino for incerto |
| Migrações e dados antes da execução: script não usará banco existente; impacto e migrações automáticas foram avaliados | Pendente | Sem dados pessoais; para banco não descartável, conferir destino e autorização aplicável |
| Docker, portas e concorrência: Docker disponível e preparação escolhe recursos próprios sem encerrar serviços de terceiros | Pendente | Método de escolha/isolamento; portas dinâmicas podem ser registradas na Fase B |

Só execute setup que inicia serviços ou migrações quando as linhas aplicáveis da Fase A estiverem validadas. Se a validação do gatilho automático estiver pendente, não presuma que ele foi executado; use um método manual previamente avaliado e isolado ou mantenha a preparação bloqueada.

### Fase B — após provisionar, antes de iniciar a aplicação ou QA

Depois da preparação, registre os destinos realmente criados. Antes de iniciar a aplicação ou rodar QA/testes que usem PostgreSQL, valide cada linha aplicável da Fase B. A Fase A deve ter protegido previamente qualquer migração executada automaticamente pelo setup.

| Item | Situação | Evidência segura, identificação e observações |
| --- | --- | --- |
| Serviços e portas: recursos próprios e endereços de bind conferidos | Pendente | Projeto Compose/IDs e portas; preferir loopback |
| Banco da aplicação: destino efetivo conferido para esta demanda | Pendente | Host, porta, nome do banco e projeto/ID; não registrar URL, senha ou credenciais |
| Banco de testes: destino efetivo identificado separadamente do banco da aplicação e de desenvolvimento | Pendente | Host, porta, nome do banco, projeto/ID e variável; não registrar URL, senha ou credenciais |
| Origem e proxy: origem exata do frontend e destino do proxy conferidos quando autenticação/navegador se aplicarem | Pendente | Protocolo, host, porta e destino sem segredos; ou motivo para N/A |
| Resultado da migração de setup: banco isolado recebeu apenas as migrações previstas | Pendente | Resultado e versão, sem credenciais; identificar como setup automático ou manual |
| Setup descartável: resultado do gatilho que se pretendia validar registrado | Pendente | Registrar sucesso/falha/não acionado e identificar o método; a limpeza é anotada no fechamento |

Para cada ação, confirme apenas os itens aplicáveis e justifique os demais como N/A. Antes de qualquer operação PostgreSQL depois do setup, confirme explicitamente o destino que o comando vai usar, sem imprimir credenciais nem recorrer ao `.env` de desenvolvimento por fallback. Quando houver dados anteriores, avalie compatibilidade antes da migração e registre o diagnóstico sem expor dados pessoais.

### Fechamento da prova descartável

Depois de capturar as evidências necessárias, confirme a remoção apenas dos recursos que a prova criou e registre os IDs removidos. A limpeza não é condição prévia para iniciar o app ou QA. Nunca remova recursos de outras tarefas ou projetos.

O setup automático deve ser provado em worktree descartável. O agente de implementação registra se o gatilho da interface do Codex foi observado, não foi acionado ou se executou o script manualmente. O QA confere o registro e a identidade dos recursos. Uma prova reutilizável fica em registro comum com o commit/hash do script e da configuração; invalide-a quando qualquer um mudar. Se essa validação estiver pendente, não trate a automação como comprovada; use apenas um método de preparação validado e isolado, se houver.
