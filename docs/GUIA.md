# FitPlanner · Guia técnico

[← Apresentação](../README.md)

## Estrutura

| Diretório | Responsabilidade |
| --- | --- |
| `apps/api` | Express, Prisma, MySQL e autenticação |
| `apps/web` | Interface web |
| `apps/mobile` | Aplicativo Expo |
| `packages/shared` | Tipos e validação compartilhada |

## Desenvolvimento local

Requisitos: Node.js 22, npm e Docker Compose. Use apenas dados fictícios. Copie `.env.example` para `.env` e `apps/api/.env.example` para `apps/api/.env`; ajuste valores e gere um segredo exclusivo. As senhas de exemplo são apenas para desenvolvimento. Não exponha o MySQL nem a API diretamente à internet.

```sh
npm ci
npm run docker:up
npm run prisma:generate
npm run prisma:migrate
npm run build:shared
```

Em terminais separados: `npm run dev:api`, `npm run dev:web`, `npm run dev:mobile`. Ajuste o endereço da API no cliente para sua rede de testes. Execute `npm test` e `npm run build` para validar o projeto. O CI executa `npm ci`, gera o cliente Prisma, roda a suíte de testes e compila os projetos. A validação em aparelho físico depende de um teste manual.

## Limites e evolução

Projeto de desenvolvimento. Não é orientação médica. Validar autenticação, isolamento entre usuários, persistência de treinos, acessibilidade e recuperação antes de produção. Licenciamento e direitos das dependências devem ser revisados antes de redistribuição; este guia não concede licença de distribuição.
