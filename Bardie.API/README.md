# ⚙️ O back

API em Node (Hono + Zod) e o banco no Supabase: migrações, Edge Functions e testes.

> 🔒 **Repositório demonstrativo.** Esta pasta mostra a estrutura e os nomes reais dos arquivos do Bardie. O código fica num repositório privado.

## Pastas

| Pasta | O que tem |
|---|---|
| [`src/`](src) | Cada módulo tem rotas, validação com Zod e acesso ao banco. Login, limite de pedidos e limite de tamanho valem pra toda rota. |
| [`supabase/migrations/`](supabase/migrations) | O banco versionado: tabelas, RLS e as regras do jogo em funções SQL. Toda mudança é uma migração nova. |
| [`supabase/functions/`](supabase/functions) | Edge Functions: login por apelido, assinatura de fotos, busca de bares no mapa, push e limpeza de fotos. |
| [`supabase/tests/`](supabase/tests) | Mais de 550 checagens das regras do jogo, rodando num Postgres de verdade (PGlite). |
| [`tests/`](tests) | Testes da API, comparando cada rota com a função do banco. |
| [`scripts/`](scripts) | Testes do banco, importação de horários de bares e cópia de segurança. |

## Arquivos da raiz

```
├── supabase/
│   └── mock/
│       ├── dados_mock.sql
│       └── limpar_mock.sql
├── package.json
└── tsconfig.json
```
