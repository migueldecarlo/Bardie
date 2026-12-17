# 🚦 API

Cada módulo tem rotas, validação com Zod e acesso ao banco. Login, limite de pedidos e limite de tamanho valem pra toda rota.

> 🔒 **Repositório demonstrativo.** Esta pasta mostra a estrutura e os nomes reais dos arquivos do Bardie. O código fica num repositório privado.

## Arquivos (76)

```
src/
├── modules/
│   ├── admin/
│   │   ├── admin.repository.ts
│   │   ├── admin.routes.ts
│   │   └── admin.schema.ts
│   ├── amizades/
│   │   ├── amizades.repository.ts
│   │   ├── amizades.routes.ts
│   │   ├── amizades.schema.ts
│   │   └── amizades.service.ts
│   ├── avisos/
│   │   ├── avisos.repository.ts
│   │   ├── avisos.routes.ts
│   │   └── avisos.schema.ts
│   ├── bandos/
│   │   ├── bandos.repository.ts
│   │   ├── bandos.routes.ts
│   │   └── bandos.schema.ts
│   ├── bares/
│   │   ├── bares.repository.ts
│   │   ├── bares.routes.ts
│   │   └── bares.schema.ts
│   ├── cadastro/
│   │   ├── cadastro.repository.ts
│   │   ├── cadastro.routes.ts
│   │   └── cadastro.schema.ts
│   ├── chat/
│   │   ├── chat.repository.ts
│   │   ├── chat.routes.ts
│   │   └── chat.schema.ts
│   ├── config/
│   │   └── config.routes.ts
│   ├── convites/
│   │   ├── convites.routes.ts
│   │   └── convites.schema.ts
│   ├── denuncias/
│   │   ├── denuncias.routes.ts
│   │   └── denuncias.schema.ts
│   ├── erros/
│   │   ├── erros.repository.ts
│   │   └── erros.routes.ts
│   ├── feed/
│   │   ├── feed.repository.ts
│   │   ├── feed.routes.ts
│   │   ├── feed.schema.ts
│   │   └── feed.service.ts
│   ├── jogos/
│   │   ├── jogos.repository.ts
│   │   ├── jogos.routes.ts
│   │   └── jogos.schema.ts
│   ├── mesas/
│   │   ├── mesas.repository.ts
│   │   ├── mesas.routes.ts
│   │   └── mesas.schema.ts
│   ├── partidas/
│   │   ├── partidas.repository.ts
│   │   ├── partidas.routes.ts
│   │   ├── partidas.schema.ts
│   │   └── partidas.service.ts
│   ├── perfil/
│   │   ├── perfil.repository.ts
│   │   ├── perfil.routes.ts
│   │   └── perfil.schema.ts
│   ├── pessoas/
│   │   ├── pessoas.repository.ts
│   │   ├── pessoas.routes.ts
│   │   └── pessoas.schema.ts
│   ├── planos/
│   │   ├── planos.repository.ts
│   │   ├── planos.routes.ts
│   │   └── planos.schema.ts
│   ├── rankings/
│   │   ├── rankings.repository.ts
│   │   ├── rankings.routes.ts
│   │   ├── rankings.schema.ts
│   │   └── rankings.service.ts
│   ├── registros/
│   │   ├── registros.repository.ts
│   │   ├── registros.routes.ts
│   │   └── registros.schema.ts
│   ├── salas/
│   │   ├── salas.repository.ts
│   │   ├── salas.routes.ts
│   │   └── salas.schema.ts
│   └── saude/
│       ├── saude.repository.ts
│       ├── saude.routes.ts
│       └── saude.schema.ts
├── shared/
│   ├── banco.ts
│   ├── config.ts
│   ├── erros.ts
│   ├── formatos.ts
│   ├── limite.ts
│   ├── login.ts
│   ├── rotas.ts
│   ├── textos.ts
│   └── validar.ts
├── app.ts
└── dev.ts
```
