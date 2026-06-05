# Guia de Migração do VIALOG

Este guia te ajuda a migrar a aplicação **VIALOG** para outra hospedagem (Vercel, Netlify, Cloudflare Pages, VPS própria, etc.) mantendo o mesmo backend (banco de dados, autenticação e storage).

---

## 1. Visão geral da stack

- **Frontend:** React 19 + TanStack Start + Vite 7 + TailwindCSS v4
- **Backend (BaaS):** Supabase (PostgreSQL + Auth + Storage)
- **Linguagem:** TypeScript
- **Gerenciador de pacotes:** Bun (também funciona com npm/pnpm)

A aplicação é uma **SPA com SSR** gerada pelo TanStack Start. O build produz arquivos estáticos + um servidor Node/Edge.

---

## 2. O que está incluído no pacote

```
vialog-migration/
├── src/                    # Todo o código-fonte React
├── public/                 # Imagens, favicons, manifest
├── supabase/
│   ├── config.toml         # Configuração do projeto Supabase
│   └── migrations/         # Todas as migrations SQL (ordem cronológica)
├── package.json            # Dependências
├── bun.lock                # Lockfile (use bun install)
├── vite.config.ts          # Configuração do Vite
├── tsconfig.json
├── components.json         # Configuração shadcn/ui
├── eslint.config.js
├── .env.example            # Modelo de variáveis de ambiente
└── MIGRATION_GUIDE.md      # Este arquivo
```

> Pastas `node_modules`, `.git` e `dist` **não** são incluídas — você as recria no destino.

---

## 3. Pré-requisitos no novo ambiente

- **Node.js 20+** ou **Bun 1.1+**
- Conta no **Supabase** (https://supabase.com) — plano gratuito serve
- (Opcional) Conta na hospedagem escolhida (Vercel, Netlify, etc.)

---

## 4. Passo a passo

### 4.1 Recriar o backend no Supabase

1. Crie um novo projeto em https://supabase.com/dashboard
2. Vá em **Settings → Database → Connection string** e copie a URL.
3. No diretório do projeto, instale o Supabase CLI:
   ```bash
   npm i -g supabase
   ```
4. Faça login e link com o novo projeto:
   ```bash
   supabase login
   supabase link --project-ref <SEU_NOVO_PROJECT_REF>
   ```
5. Aplique todas as migrations em ordem:
   ```bash
   supabase db push
   ```
6. (Opcional) Configure provedores de auth (Google, etc.) em **Authentication → Providers**.
7. (Opcional) Crie os buckets de Storage que sua aplicação usa (verifique no painel original).

### 4.2 Migrar dados existentes (opcional)

Se quiser levar os dados atuais junto:

1. No projeto antigo (Lovable Cloud), vá em **Cloud → Database → Tables** e exporte cada tabela como CSV.
2. No novo Supabase, vá em cada tabela e importe o CSV pelo **Table Editor**.

Alternativa via `pg_dump`:
```bash
pg_dump "postgresql://...projeto-antigo..." --data-only --schema=public > data.sql
psql "postgresql://...projeto-novo..." < data.sql
```

### 4.3 Configurar variáveis de ambiente

Crie um arquivo `.env` na raiz a partir do `.env.example`:

```env
VITE_SUPABASE_URL=https://<seu-projeto>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<sua-anon-key>
VITE_SUPABASE_PROJECT_ID=<seu-project-ref>

# Server-only (apenas no servidor / build, não exponha):
SUPABASE_URL=https://<seu-projeto>.supabase.co
SUPABASE_PUBLISHABLE_KEY=<sua-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<sua-service-role-key>
```

As chaves estão em **Supabase Dashboard → Settings → API**.

### 4.4 Rodar localmente

```bash
bun install        # ou: npm install
bun run dev        # sobe em http://localhost:5173
```

### 4.5 Build de produção

```bash
bun run build
```

O resultado fica em `.output/` (TanStack Start) — contém o servidor Node + assets estáticos.

---

## 5. Opções de hospedagem

### Vercel (recomendado — mais fácil)
1. Suba o projeto para o GitHub.
2. Importe no Vercel.
3. Adicione as variáveis de ambiente no painel.
4. Framework preset: **Other** (Vercel detecta o TanStack automaticamente).
5. Deploy.

### Netlify
1. Suba para o GitHub.
2. Conecte no Netlify.
3. Build command: `bun run build`
4. Publish directory: `.output/public`
5. Adicione variáveis de ambiente.

### Cloudflare Pages
1. Conecte ao GitHub.
2. Build command: `bun run build`
3. Output directory: `.output/public`
4. Adicione variáveis de ambiente.

### VPS própria (Docker / PM2)
```bash
bun run build
node .output/server/index.mjs
```
Use **PM2** ou **systemd** para mantê-lo rodando, e **Nginx** como proxy reverso com SSL (Let's Encrypt).

---

## 6. Domínio personalizado

Após o deploy:
- Aponte um registro **A** ou **CNAME** do seu domínio para o IP/host da nova hospedagem.
- Configure SSL (a maioria das plataformas faz isso automaticamente).

---

## 7. Checklist pós-migração

- [ ] Login com email/senha funciona
- [ ] Login com Google funciona (se aplicável)
- [ ] Tabelas aparecem corretamente
- [ ] Upload de arquivos funciona (Storage)
- [ ] Notificações/alertas funcionam
- [ ] RLS (políticas de segurança) estão ativas
- [ ] Domínio próprio com HTTPS ativo

---

## 8. Suporte

Qualquer dúvida durante a migração, consulte:
- Docs TanStack Start: https://tanstack.com/start
- Docs Supabase: https://supabase.com/docs
- Docs Vercel/Netlify/Cloudflare conforme a hospedagem escolhida

Boa migração!
