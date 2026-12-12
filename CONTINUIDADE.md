# Flow.pay | guia de continuidade

**12/12/2026: desenvolvimento pausado.** Guia baseado no código de 77fdc20470e5a033e89fc18bfa58c20ff52f3b7a. Não reative infraestrutura, altere banco ou publique sem direção de Lucas. Consulte [README](README.md), [validação](docs/VALIDACAO.md) e [identidade](docs/IDENTIDADE.md).

## Escopo e decisões
CRM de gestão comercial: acompanhar contato → oportunidade → proposta → próximo contato. O valor aprovado mede propostas, não dinheiro recebido. Modo demo inventa dados só para experimentar e fica separado do armazenamento real. React/TypeScript/Vite permitem distribuir pela web; Supabase atende autenticação e dados, Cloudflare Pages hospeda a interface. O projeto começou como piloto v0.2.0, não como sistema de pagamentos.

## O que foi feito
- Conta e empresa: cadastro, login, saída e recuperação via Supabase Auth, com tela e rota dedicadas; ainda não há cargos, equipes, convites ou exclusão permanente pelo app.
- Clientes: cadastro, alteração, pesquisa e CSV. Oportunidades: valor, etapa e funil. Propostas: validade, status, itens, quantidades, descontos, impressão e PDF pelo navegador. Follow-ups: agendar, concluir, reabrir. Relatórios usam dados da empresa ativa, sem confundir proposta aprovada com caixa.
- Identidade revisada: verde profundo, lima e tons de papel; painel destaca próximo movimento, funil e agenda. O registro anterior observou a demo e a nova marca no Pages no commit 3fe59bc. Isso não verifica o estado atual do backend nem o Auth publicado.
- Schema versionado com cinco tabelas: profiles, clients, opportunities, quotes e followups. Políticas separam linhas por usuário; relacionamentos compostos protegem vínculos entre contas. A base historicamente foi pausada; não foi reativada nesta documentação. O schema no GitHub não é backup de dados ou contas.
- Cinco testes de domínio reexecutados nesta revisão; verificações SQL anteriores em transação revertida foram documentadas no README. Teste de código não substitui aceite visual, deploy ou testes de e-mail reais.

## Mapa do código
| Caminho | Responsabilidade |
| --- | --- |
| index.html, src/main.tsx, src/App.tsx | Entrada HTML, montagem do React/roteador e escolha entre autenticação, recuperação e área interna. |
| src/layouts/AppLayout.tsx | Moldura da área autenticada, navegação e ações globais. |
| src/pages/Auth.tsx | Tela de login/cadastro e página de recuperação. |
| src/pages/Overview.tsx | Painel comercial: próxima ação, totais, funil, agenda e propostas. |
| src/pages/Workspace.tsx | Formulários e listas dos módulos, relatórios, configurações e visualização de propostas. |
| src/lib/store.tsx | Provider e useStore com carregamento/atualização de negócio, sessão e modo demo; não misturar dados demo com dados reais. |
| src/lib/supabase.ts, src/lib/types.ts | Inicialização do cliente de Auth/dados e tipos de registros. |
| src/lib/domain.mjs | Regras puras de etapas, status, moeda em centavos, datas, orçamento e CSV. quoteTotal calcula quantidades/desconto; o banco também valida totais. |
| src/data/demo.ts | Fixtures de demonstração; nunca usar dados reais como exemplo. |
| src/components/Logo.tsx, src/components/README.md | Apresentação da marca e documentação de componentes. |
| src/styles/brand.css, global.css, workspace.css | Identidade visual, base geral, responsividade e estilos dos fluxos internos e impressão. |
| public/ | Manifesto de instalação, símbolos/ícones e configuração estática de cabeçalhos. Manifesto não equivale a modo offline. |
| supabase/schema.sql | Estrutura, vínculos, cálculo no servidor, políticas e gatilhos do Postgres. Compare o schema com o ambiente antes de criar migração. |
| tests/domain.test.mjs | Testes de centavos, quantidades, desconto, data e CSV. |
| .github/workflows/validate.yml | Validação de dependências, regras e build. O caminho de push em main pode registrar auditoria/lockfile; não use main como rascunho. |
| package*.json, tsconfig*.json, vite.config.ts, src/vite-env.d.ts, .env.example | Dependências, build, tipos e modelo de configuração; não inclua .env preenchido, tokens ou dados de contas. |
| docs/IDENTIDADE.md, docs/VALIDACAO.md, docs/dependency-audit.json | Decisões visuais, critérios de aceite e resultado histórico de auditoria, não certificação contínua. |

## Trabalhar e entender sem publicar
1. Abra workspace privado na nuvem e crie uma branch. Node 22+, **npm ci**, **npm test**, **npm run build**, **npm run dev**. Não aponte para produção nem copie credenciais. Para layout, use a demonstração. Ao testar autenticação, use ambiente separado autorizado e dados inventados.
2. Rastreie uma proposta: Workspace.tsx → store.tsx → domain.mjs/cliente Supabase → schema. Siga tipos e testes antes de alterar regras. Para uma mudança visual inicial, comece por Overview.tsx e workspace.css.
3. A configuração do cliente web aceita só chave publicável. Chave privilegiada nunca no frontend. O GitHub preserva o código, não backups de Auth ou Postgres. Não executar SQL ou configurar redirects no ambiente real para testar documentação.

## Retomada, em ordem
1. Verificar situação do projeto na nuvem e opções de restauração em modo leitura. Não assumir prazos por e-mails históricos nem reativar automaticamente. Se houver dados, combinar estratégia de backup e restauração antes de mexer.
2. Aceitar mobile/desktop, impressão e Auth de ponta a ponta no ambiente de teste, com isolamento entre contas, e conferir comportamento do roteamento nas URLs diretas do Pages.
3. Confirmar necessidade de paginação, imutabilidade das propostas, equipe e ciclo de exclusão/privacidade. Pagamentos, caixa, estoque, cobranças recorrentes e modo offline não são entregas atuais.
4. Se outra IA assumir, leia este arquivo, os documentos relacionados e o diff da base. Declare hipótese, próximo lote, teste, resultado e limitações; registre decisões e estados no mesmo PR. Não reabra melhorias, merges ou publicação sem orientação de Lucas.

## Manual da aplicação

[Como usar a aplicação e quais são os limites atuais](docs/MANUAL-DE-USO.md).
