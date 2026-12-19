<div align="center">
  <img src="./icons/icon-512.png" alt="NorthStar Official Logo" width="128" height="128" />
  <h1>
    <img src="./icons/icon-192.png" alt="NorthStar Icon" width="32" height="32" align="absmiddle" />
    NorthStar — Comfort Gold Edition
  </h1>
  <p>
    <strong>Sistema Operacional Pessoal Offline-First com Cofre Criptografado AES-256-GCM</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Architecture-Offline--First%20PWA-0F172A?style=for-the-badge&logo=pwa&logoColor=D4AF37" alt="PWA" />
    <img src="https://img.shields.io/badge/Security-AES--256--GCM-1E3A8A?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="AES-256-GCM" />
    <img src="https://img.shields.io/badge/i18n-PT%20%7C%20EN%20%7C%20ES%20%7C%20DE-D4AF37?style=for-the-badge&labelColor=0F172A" alt="4 Languages" />
    <img src="https://img.shields.io/badge/Zero%20Backend-100%25%20Client--Side-10B981?style=for-the-badge&labelColor=0F172A" alt="Zero Backend" />
  </p>
</div>

---

## Visão Executiva

O **NorthStar — Comfort Gold Edition** é uma aplicação web progressiva (PWA) projetada para centralizar a rotina estratégica de profissionais e desenvolvedores em uma interface minimalista de alto contraste, com privacidade absoluta: **nenhum dado sai do dispositivo do usuário**.

Toda a persistência ocorre localmente no navegador, protegida por criptografia autenticada **AES-256-GCM** com derivação de chave **PBKDF2 (SHA-256 · 120.000 iterações)** via Web Crypto API nativa.

---

## Os 6 Pilares do Sistema

| Módulo | Função Principal | Diferencial |
| :--- | :--- | :--- |
| **⚡ QG Diário** | Prioridades do dia, checklist e notas rápidas de execução | Painel executivo instantâneo com contadores ao vivo |
| **🗂️ Projetos** | Quadro Kanban (*Backlog*, *Em Andamento*, *Concluído*) | Movimentação rápida entre estágios sem fricção |
| **🧭 Radar de Mercado** | 16 nichos comerciais curados + pesquisa por região | Integração direta em 1 clique com o Google Maps |
| **💎 Finanças** | Controle de entradas, saídas, saldo líquido e taxa de poupança | Formatação automática por moeda (BRL, USD, EUR) + Modo Privacidade |
| **🎯 Alvos Privados** | Metas financeiras e estratégicas com barras de progresso | Ocultação instantânea (*blur*) para uso em locais públicos |
| **✨ 8 Prompts Nível Ouro** | Biblioteca curada para CRO, vendas, código e entrevistas | Cópia direta para a área de transferência em 1 clique |

---

## Arquitetura de Segurança

```text
[ Senha Mestra ] ──▶ PBKDF2 (SHA-256 · 120k iterações + Salt 128-bit)
                            │
                            ▼
                 [ Chave AES-256-GCM ]
                            │
                            ▼
[ Estado JSON ] ──▶ Criptografia Local + IV 96-bit ──▶ localStorage / Backup .json
```

* **Zero Servidor:** Sem banco de dados remoto, sem API externa e sem risco de vazamento em massa.
* **Modo Privacidade:** Um clique desfoca imediatamente todos os valores financeiros e metas na tela.
* **Proteção no Repositório:** O arquivo `.gitignore` bloqueia automaticamente o envio acidental de arquivos `*backup*.json` e `*vault*.json`.

---

## Como Publicar no GitHub Pages

1. Crie um repositório público no GitHub (ex.: `northstar`).
2. Extraia todos os arquivos deste pacote e envie para a raiz do repositório (`index.html`, `manifest.json`, `sw.js`, `README.md`, `.gitignore`, `.nojekyll` e a pasta `icons/`).
3. Acesse **Settings → Pages**, selecione a branch **`main`** e a pasta **`/ (root)`** e clique em **Save**.

### Instalação no Celular (PWA)

* **iOS (Safari):** Abra o link publicado → toque em **Compartilhar** → **Adicionar à Tela de Início**.
* **Android (Chrome):** Abra o link publicado → menu `⋮` → **Instalar aplicativo**.

---

<div align="center">
  <p>
    <strong>Desenvolvido por: <a href="https://www.linkedin.com/in/luana-morais-almeida/">Luana Morais de Almeida</a></strong>
  </p>
  <a href="https://www.linkedin.com/in/luana-morais-almeida/">
    <img src="https://img.shields.io/badge/LinkedIn-Luana%20Morais%20de%20Almeida-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</div>
