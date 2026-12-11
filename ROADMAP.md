# ROADMAP

## Por fazer

### Atualizar a secção Projects

- [ ] Confirmar que os repos do ticktask e do pawtrait são públicos (se não forem, `github: null`)
- [x] Acrescentar um campo `status` aos projetos (`'done'` / `'in-progress'`)
- [x] No `ProjectCard`, mostrar um badge "In progress" só quando `status === 'in-progress'`
- [x] Adicionar o Ticktask (React, Django, PostgreSQL, Docker)
- [x] Adicionar o Pawtrait (React, Vite, Tailwind, Canvas API)
- [x] Tirar o card placeholder "Recipe App": o whisk-taker e o stitch-happens só entram quando tiverem algo para mostrar
- [x] Screenshots reais em `src/assets/` para substituir o placeholder (Ticktask, Sesame e Pawtrait, a 1280 × 720 pelas DevTools)
- [ ] Trocar o screenshot do Pawtrait (só mostra o ecrã de upload) por um com o desenho a encher o ecrã, de uma foto com um assunto claro (ex.: um animal)
- [ ] Trocar o screenshot do Sesame quando o login deixar de mostrar o link "sign up" (o registo é só por convite)
- [x] Adicionar o Sesame (`in-progress`, Django, OpenID Connect, PostgreSQL, Docker), com `github: null` enquanto o repo for privado e `demo: null` (é só por convite)
- [ ] Quando o repo do Sesame abrir (depois da migração das contas da Finance e da revisão com o gitleaks), pôr o link do GitHub
- [x] Testar com `npm run dev` e `npm run lint`

### Corrigir os erros antigos do lint

- [x] `vite.config.js`: `'process' is not defined` (falta o ambiente Node na config do ESLint para este ficheiro)
- [x] `ui/card.jsx`: import do `React` por usar
- [x] `ui/badge.jsx` e `ui/button.jsx`: aviso do `react-refresh/only-export-components` (regra desligada só em `src/components/ui/`: código gerado pelo shadcn)
- [x] Fazer numa branch e PR à parte e confirmar que `npm run lint` passa sem erros

### Deploy no Cloudflare Pages (sair da Raspberry)

Objetivo: cada push para `main` publica o site sozinho, sem entrar na Raspberry.

- [x] Confirmar que `npm run build` e `npm run preview` funcionam localmente (é o que o Pages vai correr)
- [x] Cloudflare dashboard → Workers & Pages → criar projeto Pages → ligar ao repo `hugo-hadden` do GitHub
- [x] Configuração do build: preset Vite (ou React (Vite)), build command `npm run build`, output `dist`, production branch `main`
- [x] Variável de ambiente `NODE_VERSION` com uma versão suportada pelo Vite 8 (ver os requisitos de Node na doc do Vite)
- [ ] Primeiro deploy: testar o site no URL `*.pages.dev` (secções, imagens, links, favicon, modo escuro)
- [ ] Abrir uma branch de teste e ver o URL de preview que o Pages cria para ela
- [x] Custom domain: adicionar `hugo-hadden.com` (e `www`, se o usares) ao projeto Pages
    - Se já existir um registo DNS para esse nome (ex: o CNAME do tunnel), o Pages pode pedir para o removeres primeiro. Fazer numa hora calma: o site pode ficar uns minutos em baixo
    - Não mexer nos registos de `finance.` e `financeapi.`, que continuam a apontar para a Raspberry
- [x] Confirmar que `https://hugo-hadden.com` serve a versão do Pages (HTTPS ok, sem avisos)
- [x] Tirar o `hugo-hadden.com` e o `www` do tunnel `rasp_pi_tunnel` (feito no dashboard; serviam `http://localhost:4173`, o `vite preview`)
- [ ] Parar/remover na Raspberry o que servia o portfolio na porta 4173 (pelo Komodo, se estiver lá)
- [ ] Atualizar o README com o link do site e uma linha sobre o deploy

Notas: a Cloudflare já chama ao Pages "legacy Pages workflow" e empurra para os Workers com static assets. Por agora o Pages funciona; mais tarde, avaliar a migração para Workers (precisa de um `wrangler.jsonc` no repo).

O Pages serve o site na raiz do domínio, por isso não é preciso mexer no `base` do Vite. Não há router, por isso também não é preciso regra de fallback para SPA.

### Botão de download do CV

- [ ] Rever o PDF antes de o publicar: tirar a morada completa e talvez o telefone (email + LinkedIn chegam)
- [ ] Pôr o PDF em `public/` com um nome simples, sem espaços nem acentos (URL fixo, ex.: `/cv.pdf`)
- [ ] Adicionar o botão no Hero, junto aos outros, com `<Button asChild><a href="…" download="…">`
- [ ] Ícone de download do `lucide-react`
- [ ] Acessibilidade: o texto do botão deve indicar que é um PDF
- [ ] Testar com `npm run dev` e com `npm run build && npm run preview`
- [ ] Se o deploy for num subpath (ex.: GitHub Pages), confirmar que o link continua a funcionar (ver `base` no Vite)

Notas: o atributo `download` só funciona com ficheiros do mesmo domínio. Ficheiros em `public/` não levam hash no nome; os importados de `src/assets/` levam.

### Avaliar migração para Astro (depois do deploy)

Não é prioritário: primeiro o site tem de estar online.

- [ ] Correr o Lighthouse no build (`npm run build && npm run preview` → DevTools → Lighthouse) e guardar os resultados
- [ ] Ler o tutorial oficial do Astro (sintaxe `.astro`, islands, integração com Tailwind e React)
- [ ] Migrar numa branch à parte, como projeto de aprendizagem
- [ ] Decidir o que fazer com os componentes shadcn: manter como islands React ou converter para `.astro`
- [ ] Comparar o Lighthouse antes e depois e decidir se a migração fica

Notas: o Astro gera HTML estático sem JS por defeito, o que é ideal para portfolios e sites de pequenos negócios (relevante para freelance). Vale mais a pena se o site ganhar um blog ou várias páginas.

## Feito

- [x] CLAUDE.md a importar as regras base do devHelper
