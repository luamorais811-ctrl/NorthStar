<div align="center">
  <img src="./icons/icon-512.png" alt="NorthStar Official Logo" width="128" height="128" />
  <h1>
    <img src="./icons/icon-192.png" alt="NorthStar Icon" width="32" height="32" align="absmiddle" />
    NorthStar — Comfort Gold Edition v4.2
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

  <p>
    🇧🇷 <strong>Português</strong> · <a href="./README.en.md">🇺🇸 English</a>
  </p>
</div>

---

## Visão Executiva

O **NorthStar — Comfort Gold Edition** é uma aplicação web progressiva (**PWA**) desenhada para substituir planilhas soltas, quadros desconectados e aplicativos com mensalidade por um **único ambiente estratégico**, rápido e 100% privado.

Construído em arquitetura **Offline-First** e **Zero-Knowledge**, o NorthStar funciona no computador e no celular sem servidor remoto: **nenhum dado financeiro, meta ou nota sai do dispositivo do usuário**. Toda a persistência local é protegida por criptografia autenticada **AES-256-GCM** via Web Crypto API nativa do navegador.

## Os 6 Pilares do Sistema

| Módulo | Propósito | Principais Recursos (v4.2) |
| :--- | :--- | :--- |
| **⚡ QG Diário** | Central de foco e execução diária | Motor de **1.095 frases** (3 anos sem repetir), 3 fundos motivacionais (*Aurora*, *Amanhecer*, *Cosmos*), mantra pessoal, selo de **consistência (Streak)**, prioridades com filtro, timer Pomodoro (25/5m) e notas rápidas. |
| **🗂️ Projetos** | Gestão visual estilo **Scrumban** | Quadro Kanban com **Drag & Drop** (*Backlog → Em Andamento → Concluído*), **cronômetro ao vivo** por projeto, barra de horas previstas × registradas, cálculo de **Valor-Hora Real** e envio do orçamento em 1 clique para Finanças. |
| **🧭 Radar de Mercado** | Prospecção ativa e inteligência comercial | **30 nichos comerciais** (6 categorias) com **rotação automática diária ou semanal**, **240 melhorias práticas com programas sugeridos** (8 por nicho), busca livre no Google Maps, scripts de abordagem e pipeline de Leads. |
| **💎 Finanças** | Painel financeiro executivo | Status **Pago / Previsto** (*Saldo Real Hoje* vs. *Saldo Projetado*), **Gráfico de Rosca (Donut)** por categoria, **fluxo dos últimos 6 meses**, **Teto de Gastos por Categoria**, exportação CSV e moeda automática por país. |
| **🎯 Alvos** | Painel de conquista de metas | Metas **Financeiras, de Horas ou de Unidades** com **Anéis de Progresso circulares**, filtro por horizonte (*30d / Trimestre / Ano*), **Marcos Intermediários** clicáveis e **simulador de ritmo mensal** (prevê mês e ano da conquista). |
| **✨ Prompts Nível Ouro** | Aceleração com IA | **8 Master Prompts** estruturados (*Papel, Contexto, Tarefa e Restrições*), biblioteca de prompts personalizados e **Gerador Rápido por Nicho** conectado às 30 áreas nos 4 idiomas. |

## Produtividade & Experiência do Usuário

* **Tema Escuro & Tema Claro Diurno Suave:** alternância instantânea (`☀️ / 🌙`) na tela inicial, no menu lateral e no topo, preservando conforto visual e alto contraste.
* **Busca Global (`Ctrl+K` / `Cmd+K`):** localize em milissegundos qualquer tarefa, projeto, nicho do Radar, lead, lançamento financeiro, alvo ou prompt e salte direto para o item.
* **Resumo Executivo Mensal em PDF:** gera um relatório consolidado do mês (saldo real/projetado, horas trabalhadas, metas e streak) com layout limpo pronto para impressão ou salvamento em PDF.
* **4 Idiomas com Bandeiras e Moeda Automática:** suporte integral em **Português (`BRL / R$`)**, **Inglês (`USD / $`)**, **Espanhol (`EUR / €`)** e **Alemão (`EUR / €`)**, com troca manual de moeda sempre disponível.
* **Navegação Responsiva:** menu lateral com ícones coloridos no desktop e barra inferior otimizada para uso com uma mão no celular.

## Arquitetura de Segurança (Zero-Knowledge)

O NorthStar utiliza **criptografia de envelope** (Data Encryption Key protegida separadamente pela Senha Mestra e pela Chave de Recuperação):

```text
[ Senha Mestra ] ────────▶ PBKDF2 (SHA-256 · 150.000 iterações + Salt 128-bit) ──┐
                                                                                 ▼
[ Chave de Recuperação ] ▶ PBKDF2 (SHA-256 · 150.000 iterações + Salt 128-bit) ─▶ [ DEK AES-256-GCM ]
                                                                                 │
                                                                                 ▼
                      [ Estado JSON ] ──▶ AES-256-GCM + IV 96-bit ──▶ localStorage / Backup .json
```

### Camadas de Proteção

1. **Zero Servidor:** sem banco de dados remoto, sem API de terceiros e risco zero de vazamento em massa na nuvem.
2. **Chave de Recuperação Única (`NS-XXXX-...`):** gerada localmente na criação do cofre, permitindo redefinir a senha sem perder dados.
3. **Auto-trancamento por Inatividade:** configurável em *Segurança & Backup* (`Desativado`, `10 min`, `15 min` ou `30 min`).
4. **Modo Privacidade:** desfoca instantaneamente valores financeiros e metas para uso seguro em locais públicos.
5. **Higienização & Boas Práticas:** escape de conteúdo contra XSS, exportação CSV protegida contra injeção de fórmulas e `.gitignore` bloqueando o envio acidental de arquivos `*backup*.json` e `*vault*.json`.

> **Nota transparente de segurança:** nenhuma aplicação web consegue proteger dados se o dispositivo do usuário estiver infectado por malware/keylogger ou com extensões maliciosas ativas. Use uma senha mestra forte (12+ caracteres) e guarde sua Chave de Recuperação fora da internet.

## Estrutura do Projeto

```text
northstar/
├── index.html          # Aplicação completa (UI, Crypto Engine, 30 Nichos, i18n)
├── manifest.json       # Manifesto PWA (instalação mobile/desktop)
├── sw.js               # Service Worker Offline-First (cache v4.2.0)
├── README.md           # Documentação executiva (Português)
├── README.en.md        # Executive documentation (English)
├── .gitignore          # Bloqueia backups locais e arquivos temporários
├── .nojekyll           # Compatibilidade direta com GitHub Pages
└── icons/
    ├── apple-touch-icon.png
    ├── favicon-32.png
    ├── icon-192.png
    └── icon-512.png
```

## Como Executar Localmente

> **Importante:** execute sempre via servidor local (`http://localhost`) ou `HTTPS`. Abrir diretamente via `file://` pode restringir a Web Crypto API e o Service Worker.

* **VS Code (Live Server):** abra a pasta `northstar`, clique com o botão direito em `index.html` e selecione **Open with Live Server**.
* **Node.js:** rode `npx serve .` na pasta do projeto.
* **Python:** rode `python -m http.server 8000` e acesse `http://localhost:8000`.

## Instalar como App (PWA)


   * **iOS (Safari):** abra o link → **Compartilhar** → **Adicionar à Tela de Início**.
   * **Android (Chrome):** abra o link → menu `⋮` → **Instalar aplicativo**.
   * **Desktop (Chrome/Edge):** clique no ícone de instalação na barra de endereço.

---

<div align="center">
  <p>
    <strong>Desenvolvido por: <a href="https://www.linkedin.com/in/luana-morais-almeida/">Luana Morais de Almeida</a></strong>
  </p>
  <a href="https://www.linkedin.com/in/luana-morais-almeida/">
    <img src="https://img.shields.io/badge/LinkedIn-Luana%20Morais%20de%20Almeida-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</div>
