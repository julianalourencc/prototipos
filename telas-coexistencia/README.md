# Telas Coexistência — Agentes Clinicorp IA

Implementação local das telas do projeto de design **"Telas coexistência"**
(arquivo `Novas telas - projeto atual.dc.html`), importado via Claude Design.

## O que é

Protótipo interativo das novas telas de conexão e monitoramento do WhatsApp
(Welcome, Home dos Agentes, Antes de começar, Wizard de ativação, Configurações,
Conexão e Monitoramento com abas Monitoramento / Formatos de conexão / Modelos).

Roda como app real no navegador (React + runtime `support.js`), com navegação
entre telas, abas, wizard, modais e toasts totalmente funcionais.

## Arquivos

- `index.html` — as telas (template + lógica do design canvas)
- `support.js` — runtime que compila o template e carrega o React (via CDN unpkg)
- `_ds2/colors_and_type.css` — tokens do Clinicorp Design System (cores/tipografia)
- `logo-laranja-mrj78c69.svg` — logotipo Clinicorp

## Como rodar

Precisa ser servido por HTTP (o runtime usa `fetch`/`DOMParser`; não abra via `file://`):

```bash
cd telas-coexistencia
python3 -m http.server 8777
```

Depois abra http://localhost:8777/index.html no navegador.
Requer conexão com a internet (React é carregado do CDN unpkg pelo `support.js`).
