# Bom Par - Restaura-me

Plataforma web administrativa e clínica do **Consultório na Rua (CnR Brás) — Microárea 2**, integrada ao Google Apps Script e às planilhas do Google Drive (**Restaura-me - Controle Administrativo** + **Agenda de Consultas – Dr. Muniz**).

## Estrutura do Repositório

- [`index.html`](index.html): Portal GitHub Pages (`https://maikoldurand2-ops.github.io/Restaura-me/`) que incorpora o Web App do Google Apps Script em tela cheia.
- [`apps-script/Index.html`](apps-script/Index.html): Interface completa do Google Apps Script (**Bom Par - Restaura-me**), 100% em PT-BR, com os 13 contratos `google.script.run` preservados (Microárea 2, importação Excel/CSV/Sheets com pré-visualização, Arquivo Morto, histórico completo imprimível, exportação CSV, filtros avançados e identidade visual institucional BOMPAR).
- [`apps-script/.clasp.json`](apps-script/.clasp.json) e [`apps-script/appsscript.json`](apps-script/appsscript.json): Configuração `clasp` apontando para o projeto `1wHGt7Fx6ROa_qcIzh14hCVNCwl83TGRdaToZ2Ril9k1ahSGT_HIpIRfT`.
- [`assets/`](assets/): Imagens institucionais otimizadas (`.webp` e `.jpg`) + `logo-bompar.png`, servidas de forma estável via GitHub Pages para o Google Apps Script:
  - `assets/logo-bompar.png`
  - `assets/cnr-equipe-abordagem.webp`
  - `assets/cnr-enfermagem-campo.webp`
  - `assets/cnr-unidade-movel.webp`

## Como atualizar no Google Apps Script

### Opção 1 — Copiar e colar no editor do Apps Script (mais rápido)
1. Abra o projeto no Google Apps Script (`1wHGt7Fx6ROa_qcIzh14hCVNCwl83TGRdaToZ2Ril9k1ahSGT_HIpIRfT`).
2. Abra o arquivo `Index.html`, substitua o conteúdo pelo arquivo [`apps-script/Index.html`](apps-script/Index.html) e salve.
3. Clique em **Implantar → Gerenciar implantações → Editar (ícone de lápis) → Nova versão → Implantar** (mantém a mesma URL `/exec`).

### Opção 2 — Via `clasp` (terminal local)
```bash
cd apps-script
clasp login
clasp push
clasp version "Bom Par - Restaura-me: UI institucional + imagens CnR Brás"
clasp deploy -i AKfycbzHPBYmfwS-sDtEBIU2T6A48UHFbL0zMyIi25rpU9N5fqPes7STEOb1Qto9KYEG0TxfZA -d "Bom Par - Restaura-me"
```
