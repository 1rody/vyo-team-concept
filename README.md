 
## O que é a VYO
 
A VYO é um **time de desenvolvedores fictício**. Na história do projeto, ela recebe ideias de clientes, monta um time, escreve o documento de requisitos e entrega o sistema.
 
A empresa não existe. **O projeto existe pra eu aprender** a construir um produto completo, de ponta a ponta, em vez de só telas soltas.
 
## Por que eu criei
 
Até aqui eu fazia landing pages, ou seja, só front. ou so exercicios/trabalhos da facudade. Gracas a um deles (AUTOFLOW) que em breve vou refatorar com o mesmo time de devs, decidi fazer algo similar mas ainda mais enxuto para aprender de ponta a ponta.
 
O VYO junta as **3 áreas do front-end** que eu quero dominar:
 
| Área | O que pratico aqui |
|---|---|
| **UI/UX** | Design completo no Figma: landing, login, verificação, registro e dois dashboards, em modo claro e escuro |
| **Código** | SvelteKit + TypeScript: componentes, estado, rotas e formulários |
| **Integração** | Supabase: autenticação, banco Postgres, regras de acesso (RLS) e CRUD |
 
## Funcionalidades
 
 
- **Landing page**: apresenta o time, como funciona o processo, os serviços e os membros.
- **Registro**: nome ou empresa, e-mail e senha, com aceite dos termos.
- **Login com verificação em duas etapas**: e-mail e senha, depois o código do app autenticador.
- **Dashboard do cliente**: saldo, bônus, sistemas contratados, histórico e suporte.
- **Dashboard do time (dev/admin)**: clientes, sistemas por cliente, lucro total e histórico de pagamentos.
- **Modo claro e escuro**.
 
## Stack
 
- **Front**: [SvelteKit](https://svelte.dev) (Svelte 5, runes) + TypeScript
- **Estilo**: Tailwind CSS
- **Back / banco / auth**: [Supabase](https://supabase.com) (Postgres, Auth, RLS)
- **Design**: Figma
- **Deploy**: Vercel *(planejado)*
 
## Estrutura do repositório
 
```
.
├── docs/                  # artefatos de engenharia de software
│   ├── design/            # telas exportadas do Figma + logo
│   ├── diagramas/         # modelo de dados (ER), fluxos de auth
│   └── arquitetura.md     # decisões técnicas e o porquê de cada uma
├── src/
│   ├── routes/
│   │   ├── (site)/        # landing pública
│   │   ├── (auth)/        # login, verificação, registro
│   │   └── (app)/         # dashboards (só logado)
│   ├── lib/
│   │   ├── components/
│   │   ├── server/        # cliente Supabase do lado do servidor
│   │   └── types.ts
│   └── hooks.server.ts    # lê a sessão em toda requisição
├── .env.example           # nomes das variáveis, sem valores
└── README.md
```
