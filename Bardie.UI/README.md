# 📱 O app

App em Expo (React Native) com TypeScript. Um código só pra Android, iOS e web; na prática, usado como PWA no iPhone.

> 🔒 **Repositório demonstrativo.** Esta pasta mostra a estrutura e os nomes reais dos arquivos do Bardie. O código fica num repositório privado.

## Pastas

| Pasta | O que tem |
|---|---|
| [`src/app/`](src/app) | Liga tudo: providers, portão de entrada (idade, login, cadastro) e a navegação principal. |
| [`src/features/admin/`](src/features/admin) | Painel da conta oficial: denúncias, horários sugeridos, bares encerrados e erros registrados. |
| [`src/features/auth/`](src/features/auth) | Entrada por apelido, cadastro, verificação de idade (18+) e sessão. |
| [`src/features/bando/`](src/features/bando) | Bandos: grupos fixos de até 15 amigos, convites, pedidos e placar do bando. |
| [`src/features/bares/`](src/features/bares) | Busca de bares (OpenStreetMap), mapa, horário de cada bar, check-in e "Rolês perto de você". |
| [`src/features/chat/`](src/features/chat) | Conversas do rolê, da sala e do bando, em tempo real. |
| [`src/features/feed/`](src/features/feed) | Início, feed, stories, curtidas, comentários e álbum do rolê. |
| [`src/features/notificacoes/`](src/features/notificacoes) | Notificações push e a central de novidades. |
| [`src/features/partida/`](src/features/partida) | A partida da noite: placar ao vivo, ações, mesas, brincadeiras, fotos e votação do MVP. |
| [`src/features/perfil/`](src/features/perfil) | Perfil, amigos, rivalidades, configurações, privacidade e resumo do mês. |
| [`src/features/planos/`](src/features/planos) | Criar rolê, "Bora?", convites e votação de bar que fecha sozinha. |
| [`src/features/ranking/`](src/features/ranking) | Elo pessoal, rankings do bar e da cidade, divisões e títulos do mês. |
| [`src/features/saude/`](src/features/saude) | Travas de bebida, lembrete de água, contato de confiança e pedido de ajuda. |
| [`src/shared/`](src/shared) | O que não sabe nada do jogo: kit visual, hooks, serviços, tema e navegação. |
| [`assets/`](assets) | Ícones, logo e animação de abertura. |
| [`public/`](public) | Arquivos do site: página base do PWA, manifesto e service worker. |

## Arquivos da raiz

```
├── scripts/
│   ├── build-web.mjs
│   └── paginas-legais.mjs
├── tests/
│   ├── atalhos.mjs
│   └── contas.test.ts
├── app.json
├── eslint.config.js
├── index.ts
├── package.json
└── tsconfig.json
```
