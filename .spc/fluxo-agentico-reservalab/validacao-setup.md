# Validação do setup de worktree

## Estado atual

**A execução automática pela interface do Codex não está comprovada.** Houve uma tentativa controlada em worktree descartável, mas a criação de worktree não acionou o script de setup. Esta evidência não indica falha do script em si.

## Tentativa automática em 22/11/2026

- **Gatilho exercitado:** criação de uma worktree descartável gerenciada pelo Codex, a partir do commit `1604575e164f465ef8342b0564858a00716ebde1`, que continha `.codex/environments/environment.toml`.
- **Configuração verificada:** `.codex/environments/environment.toml`, blob `0612bfef7958e88c3e91203e1e1380131c38cd81`.
- **Script configurado:** `scripts/setup-worktree.mjs`, blob `fc863d52ba8f10456a11b5625f21352ad777fffe`.
- **Resultado observado:** a worktree foi criada, mas não havia `.env` nem `node_modules`; portanto o script não foi executado. `docker compose ps` não conseguiu interpolar a configuração por falta das variáveis do `.env`. Nenhum banco ou serviço foi iniciado.
- **Limpeza:** o checkout descartável foi removido com `git worktree remove`; não havia alterações nem artefatos ignorados. Nenhum recurso Docker foi criado.
- **Conclusão:** o gatilho automático não foi observado por esse caminho. Não classificar a preparação automática como validada. A execução manual histórica mencionada em `.spec/fluxo-agentico-reservalab/contexto-continuacao.md` é evidência distinta e não prova o gatilho da interface.

## Revalidação

Uma nova prova deve usar uma worktree descartável e registrar o método exato de criação. Se o Codex não executar o setup, registrar “não acionado” e usar apenas o caminho manual depois de validar a Fase A do [modelo de estado](modelo-estado-demanda.md). Se o setup iniciar serviços, registrar na Fase B os IDs, portas de loopback, destinos de app e teste e resultado das migrações; confirmar e remover somente os recursos descartáveis identificados.

Vincule qualquer resultado positivo ao hash do script e ao hash da configuração. Repita a prova e invalide a anterior quando qualquer um desses hashes mudar. Até então, nenhuma demanda deve declarar que o gatilho automático foi comprovado.
