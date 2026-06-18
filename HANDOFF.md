# HANDOFF — MSC-Catálogo

> Documento de transição. Se você é um novo Claude Code pegando este projeto,
> **leia isto primeiro por inteiro.** Ele resume o estado, a arquitetura, o que
> está pendente e as armadilhas já descobertas.

Última atualização: migração pra novo Supabase + novo GitHub concluída.

---

## 1. O que é o projeto

App web pra **Lojas MSC** (varejo, Brasil). A Amanda (marketing) cria campanhas
promocionais e gera **encartes de catálogo** ~10x mais rápido que o fluxo manual
(CorelDRAW + Canva). Dono do projeto: **David**.

Fluxo do usuário (todas as telas existem e navegam):
**Home → Briefing (IA) → Produtos (Terasoft) → Editor (gera arte) → Apresentação / Exportar**

---

## 2. Stack

- **Frontend:** Vite 8 SPA + React 19 + TypeScript + Tailwind 3 (HSL vars, NÃO oklch) +
  TanStack Query v5 + Zustand + React Router v7 + react-hook-form + zod. Em `msc-app/`.
  Package manager: **pnpm**.
- **Backend:** Supabase (Postgres 17, RLS, Auth, Storage, Edge Functions Deno).
- **IA do briefing:** Claude (`generate-briefing` Edge Function, modelo Sonnet).
- **Render do catálogo:** Python (Pillow + Playwright + gpt-image-2) rodando em
  **GitHub Actions** (disparado por Edge Function — não roda no Supabase porque
  Deno Deploy não bypassa TLS self-signed da Terasoft e o render é pesado).
- **Sync Terasoft:** GitHub Actions (Node + undici), cron diário + dispatch manual.

---

## 3. Infra ATUAL (pós-migração)

### Supabase — projeto NOVO
- **ref:** `ijpgndidpxrikvyffrzv`
- **URL:** `https://ijpgndidpxrikvyffrzv.supabase.co`
- Schema (17 tabelas, 9 enums, 2 funcs, RLS), dados (3626 produtos, 5 catálogos,
  45 peças, 8 frases), Storage (buckets `catalog-renders` + `briefing-inspirations`)
  e as 3 Edge Functions JÁ foram migrados.
- Edge Function secrets já setados: ANTHROPIC_API_KEY, OPENAI_API_KEY, GITHUB_PAT,
  GITHUB_OWNER (amandagazollap9), GITHUB_REPO (CATALOGO), GITHUB_REF (main),
  GITHUB_WORKFLOW_FILE, GITHUB_RENDER_WORKFLOW_FILE, TERASOFT_USER/PASS/URL.
- **Projeto ANTIGO** (`nupepicecrhmpgtljgin`) está intocado, de fallback. Desativar
  só depois de validar tudo no novo.

### GitHub — repo NOVO
- `https://github.com/amandagazollap9/CATALOGO` (branch `main`).
- O remote antigo (`fermenteiraia-cpu/msc-catalogo`) ficou salvo como `old-origin`.
- Workflows: `.github/workflows/render-catalog.yml` e `sync-terasoft.yml`.

### Acesso via Management API (sem MCP)
Tudo que mexe no Supabase nesta sessão foi feito por `curl` na Management API
(`https://api.supabase.com/v1/projects/<ref>/...`) com o PAT. Endpoints úteis:
`/database/query` (SQL), `/secrets`, `/functions/deploy?slug=<fn>`.
Storage usa `<url>/storage/v1/...` com a **service_role legacy JWT** no header
`apikey:` (ver armadilha #1).

---

## 4. Arquitetura do RENDER (a parte mais importante e mais iterada)

O render passou por 3 fases. A atual (que funciona) é **HTML → screenshot → IA**:

1. `scripts/render_catalog_html.py` lê catálogo+peças+produtos do Supabase.
2. Monta um **HTML do esboço** (rascunho leve, editável) com os dados reais.
3. **Playwright** tira screenshot full-page do HTML.
4. **gpt-image-2** (`client.images.edit`, image-to-image) recebe o screenshot
   como BASE e devolve a versão polida. Como ele vê o screenshot, **preserva
   todo o texto** (nome/preço) — diferente de gerar do zero, que embola.
5. Sobe 3 artefatos no Storage: `catalogo.html`, `esboco.png`, `page-0.png`
   (arte final). Atualiza `catalog_page_renders` + `render_runs`.

### Por que NÃO usar o renderer antigo (PIL puro)
`app/lib/renderer.py` (Python/Pillow) ainda existe como **rollback**, mas a
qualidade não chega na referência (encarte real). O `scripts/render_catalog.py`
(PIL) também ficou no repo. NÃO são o caminho atual.

### Controle de estilo (3 camadas)
- **Camada 1 — dados por peça:** `pieces.display_name`, `display_image_url`,
  `badge_label` (migration 0006). Editáveis no Editor (painel "Ajustes do esboço").
  O render usa o override se preenchido, senão o valor da Terasoft.
- **Camada 2 — HTML do esboço:** o usuário baixa `catalogo.html`, edita qualquer
  coisa (layout, elementos), e sobe como `catalogo.override.html` no Storage. O
  render detecta o override e usa ele em vez de gerar do zero. (Upload pelo app
  ainda é parcial — hoje sobe via painel do Storage; UI de upload é TODO.)
- **Camada 3 — estilo/prompt:** `docs/render/prompt_template.md` (prompt base
  com placeholders) + `docs/render/styles/*.yaml` (presets: festivo-maes,
  trabalhador, black-friday, natal, minimalista, dia-das-criancas). Auto-escolha
  pelo `theme_key` da campanha (mapa `THEME_TO_STYLE`), override via env `STYLE`.
  A "Sally" (UX designer) é quem ajusta esses YAML como diretora de arte.

### Referência de qualidade
`docs/reference/capa_referencia_mes_das_maes.png` — capa real impressa do encarte
MSC. É o alvo. O output atual bate ~85% (gaps conhecidos: grid de tamanhos mistos,
densidade de decoração). David ainda não está 100% satisfeito com a qualidade da IA.

---

## 5. Setup no PC NOVO

```bash
# 1. Clonar
git clone https://github.com/amandagazollap9/CATALOGO.git
cd CATALOGO

# 2. Frontend
cd msc-app
pnpm install
# criar msc-app/.env.local (ver seção 6) — é gitignored
pnpm dev          # ou: npx vite --host  → http://localhost:5173

# 3. Scripts Python (render, migração)
pip install pillow requests pyyaml openai playwright
python -m playwright install chromium
# criar .env na raiz (ver seção 6) — é gitignored
```

Node 22, Python 3.11+. No Windows o `python`/`py` pode estar em `C:\Python314\` —
ajuste o PATH se `py` não for encontrado.

---

## 6. Arquivos gitignored a recriar (têm segredos — NÃO estão no repo)

O David tem os valores. Pedir a ele pra colar:

**`.env`** (raiz) — Supabase URL/keys do projeto NOVO, Terasoft, OPENAI/ANTHROPIC.
**`msc-app/.env.local`** — `VITE_SUPABASE_URL` + `VITE_SUPABASE_PUBLISHABLE_KEY`
(do projeto novo).
**`.mcp.json`** (opcional) — só se quiser MCP do Supabase; a sessão anterior usou
Management API direto, não precisou.

Templates existem em `msc-app/.env.example`.

⚠️ As chaves OpenAI/Anthropic do projeto antigo **vazaram no chat da sessão anterior**
e o David ia rotacioná-las. Confirme com ele se já trocou antes de usar valores antigos.

---

## 7. PENDÊNCIAS (o que falta)

### Bloqueia o render no ambiente novo (David faz — não temos acesso ao GitHub)
No repo `amandagazollap9/CATALOGO` → Settings → Secrets → Actions, setar **6**:
`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (legacy JWT do destino), `OPENAI_API_KEY`
(nova), `TERASOFT_USER`, `TERASOFT_PASS`, `TERASOFT_URL`.
Sem isso o botão "Gerar arte final" dispara o workflow mas ele falha.

### Conta + tenant
`auth.users` do projeto novo está vazio (senhas não migram). David cria conta em
`/signup`; depois rodar SQL associando ao tenant:
```sql
insert into user_tenants (user_id, tenant_id, role)
values ('<uuid-do-novo-user>', '00000000-0000-0000-0000-000000000001', 'owner');
```
(pegar o uuid em `select id, email from auth.users;` via Management API).
Obs: a coluna `user_tenants` NÃO foi migrada (FK pra auth.users) — é a única.

### Rotação de chaves (segurança)
Rotacionar OpenAI, Anthropic e o GitHub PAT (vazaram no chat). Atualizar nos dois
lugares (Supabase Edge secrets + GitHub Actions secrets).

### Qualidade do render (trabalho de produto contínuo)
David quer a arte mais próxima da referência. Caminhos: ajustar os YAML de estilo
(Sally), melhorar o HTML do esboço (`build_html` em render_catalog_html.py),
fechar os gaps de grid misto e footer com "LOJAS MSC" repetido.

### TODOs menores já mapeados
- `generate-briefing`: às vezes devolve frases com `params` vazios → placeholders
  crus (`{parcelas}`). Há malha de segurança no display (`term-display.ts`), mas o
  certo é preencher na origem (Edge Function).
- Render só gera a **capa (página 1)** hoje. Catálogo >12 produtos: páginas internas
  ficam pra fazer.
- Upload do HTML customizado pelo app (camada 2) é parcial — falta UI de file input.

---

## 8. Armadilhas já descobertas (não repita)

1. **Storage com chave nova `sb_secret_`:** usar header `apikey:` (NÃO
   `Authorization: Bearer` — o gateway tenta parsear como JWT e dá "Invalid
   Compact JWS"). A service_role **legacy JWT** (`eyJ...`) funciona nos dois.
2. **Upload de Storage:** usar `PUT` (sobrescreve). `POST` dá 400 em conflito.
3. **gpt-image escreve texto longo embolado.** Por isso o pipeline é image-to-edit
   (preserva texto da screenshot), nunca generate-from-scratch.
4. **Deno Deploy não bypassa TLS self-signed** da Terasoft → sync e render rodam
   no GitHub Actions (Node/Python), não em Edge Function.
5. **Secrets com espaço/tab perdido:** `trigger-render` faz `.trim()` nos env do
   GitHub (`GITHUB_REF` tinha `\tmain` e dava 422).
6. **Tailwind 3, não 4.** Não rodar `shadcn init` (assume Tailwind 4 + oklch).
   Componentes UI são manuais em `msc-app/src/components/ui/`.
7. **Mockup é lei.** `_bmad-output/planning-artifacts/ux-design-directions.html` é
   o design aprovado. David exige fidelidade — não redesenhar, não cortar escopo.

---

## 9. Mapa de arquivos-chave

```
msc-app/                         # frontend Vite
  src/routes/                    # home, briefing, produtos, editor, apresentacao, exportar
  src/components/editor/         # EditorCover, EditorSketch, SketchProductCard, painéis
  src/lib/queries/               # TanStack hooks (pieces, products, catalogs, briefing)
  src/lib/schemas/campaign-spec.ts  # Zod — fonte da verdade do output da IA
  supabase/functions/            # generate-briefing, trigger-sync, trigger-render
  supabase/migrations/           # 0001..0006
scripts/
  render_catalog_html.py         # RENDER ATUAL (HTML→screenshot→gpt-image-2)
  render_catalog.py              # render PIL (rollback)
  migrate_supabase.py            # script de migração (GITIGNORED — tem chaves)
  sync-terasoft.mjs              # sync Terasoft (GitHub Actions)
docs/render/                     # prompt_template.md + styles/*.yaml
docs/reference/                  # capa de referência (alvo de qualidade)
app/lib/renderer.py              # renderer PIL antigo (legado/rollback)
_bmad-output/planning-artifacts/ # architecture.md, ux-design-directions.html (mockup)
```
