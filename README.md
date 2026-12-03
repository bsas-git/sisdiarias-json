# SisDiárias (v15.0) — Base em JSON (Sem Servidor / Sem Backend)

## Como funciona o carregamento automático ao abrir `index.html`

1. **Leitura automática imediata (inclusive via duplo clique `file://`):**
   - Em servidor HTTP/HTTPS, carrega automaticamente `data/seed-data.json`.
   - Ao abrir diretamente via `file://` (sem servidor), o navegador bloqueia `fetch()` em arquivos locais por política CORS; por isso o projeto inclui `data/seed-data.js` (espelho de `data/seed-data.json`), garantindo o carregamento automático imediato da base sem erro.
2. **Gravação automática no arquivo `data/seed-data.json` (Chrome / Edge):**
   - Por regra de segurança de todos os navegadores, nenhuma página web pode sobrescrever arquivos no disco sem uma autorização explícita do usuário (1 clique).
   - Clique em **Conectar JSON Local** e selecione `data/seed-data.json`. A partir daí, todas as alterações são gravadas automaticamente no arquivo e o vínculo fica salvo no `IndexedDB` para reconexão em 1 clique nas próximas sessões.

## Credenciais Iniciais de Teste (senha: `123456`)

- `admin` — Administrador
- `gestor` — Gestor
- `rosalvo` — Diretoria
- `bernardo` — Usuário Comum
