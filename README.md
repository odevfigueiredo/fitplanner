# FitPlanner

Planejamento e acompanhamento de treinos. Monorepo com aplicativo mobile, interface web, API e tipos compartilhados.

[![Quality checks](https://github.com/odevfigueiredo/fitplanner/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/odevfigueiredo/fitplanner/actions/workflows/ci.yml)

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

Em terminais separados: `npm run dev:api`, `npm run dev:web`, `npm run dev:mobile`. Ajuste o endereço da API no cliente para sua rede de testes. Execute `npm test` e `npm run build` para validar o projeto. Os comandos foram extraídos do package.json; a instalação limpa e o comportamento nos dispositivos precisam ser confirmados pelo CI e testes manuais.

## Limites e evolução

Projeto de desenvolvimento. Não é orientação médica. Validar autenticação, isolamento entre usuários, persistência de treinos, acessibilidade e recuperação antes de produção. Licenciamento e direitos das dependências devem ser revisados antes de redistribuição; nenhuma licença é concedida por este README.
