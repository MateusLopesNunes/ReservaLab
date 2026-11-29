# Instruções do projeto

O ReservaLab possui um backend Node.js com Express em `backend/` e um frontend Vue 3 em `frontend/`. Ambos usam TypeScript e npm workspaces. Siga as regras aplicáveis antes de alterar o código:

- [Padrões de codificação](.agents/rules/code-standards.md).
- [Estrutura de pastas](.agents/rules/folder-structure.md).
- [JavaScript e TypeScript](.agents/rules/javascript-typescript.md).
- [Node.js](.agents/rules/node.md).
- [Banco de dados](.agents/rules/database.md): PostgreSQL, Drizzle e configuração de persistência.
- [Testes](.agents/rules/tests.md).
- [Frontend Vue e TypeScript](.agents/rules/vue-frontend.md): siga estas regras antes de alterar o frontend.

O projeto mantém `package.json` e `package-lock.json` na raiz, com workspaces para os aplicativos. Execute instalações na raiz e consulte os arquivos `package.json` para os comandos disponíveis.

- `npm run dev`: inicia backend e frontend.
- `npm run typecheck`: verifica os tipos dos dois aplicativos, incluindo testes.
- `npm run build`: compila o backend e gera o frontend.
- `npm test`: executa os testes dos dois aplicativos.
- `npm run test:coverage`: verifica a cobertura mínima de 80% em cada aplicativo.

Os testes usam Vitest; o backend usa Supertest e o frontend usa Vue Test Utils com jsdom. Lint e testes E2E ainda não estão configurados. A cobertura exclui arquivos de tipos e os pontos de entrada `backend/src/server.ts`, `backend/src/db/check.ts` e `frontend/src/main.ts`.

## Fluxo agêntico do ReservaLab

Ao conduzir uma demanda pelo fluxo agêntico, use o [guia de coordenação](.spc/fluxo-agentico-reservalab/etapa-3-coordenacao.md). Mantenha o planejamento, as decisões de produto e as aprovações no chat principal. Delegue a revisão do plano e a revisão de código a execuções independentes. Encaminhe implementação e QA conforme o escopo, a disponibilidade dos agentes e as permissões da sessão. Mantenha `.spc/<demanda>/estado.md` como registro operacional único de fase, decisões, pendências e retomada, usando o [modelo de estado](.spc/fluxo-agentico-reservalab/modelo-estado-demanda.md). Complete a Fase A antes do setup e a Fase B antes de iniciar a aplicação ou QA; não registre credenciais. Vincule cada resultado de verificação ao critério, ao SHA de commit ou à versão local identificada por base e fingerprint/manifesto, e à evidência. Registre marcos, esperas e retrabalho relevantes com causa e impacto. Para formulários, use a matriz por campo de apresentação, preenchimento, obrigatoriedade, validação, opções e estados aplicáveis. Consulte o [registro de validação do setup](.spc/fluxo-agentico-reservalab/validacao-setup.md) e invalide evidências se script ou configuração mudarem.
