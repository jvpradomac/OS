# Ferramentas

<!-- O kit que deixa o Claude deste OS agir: ler e montar planilha, apresentação e PDF, buscar na web e usar um navegador. É o mesmo kit do OS de referência. O /ferramentas confere o que está instalado, instala o que você escolher e atualiza a tabela "Instaladas". Nunca registre chaves ou senhas aqui. -->

O Claude rende mais com poucas ferramentas gerais (a linha de comando, o Python) do que com muitas específicas, por isso o kit é curto. Em máquina do fundo, instalar pode exigir o TI: se um comando pedir administrador ou for bloqueado, peça ao TI aquele item.

Qual caminho usar primeiro está em `conexoes.md`.

## Instaladas

| Ferramenta | Versão | Desde |
|---|---|---|
| {{preenchido pelo /ferramentas}} | | |

## O kit

### 1. Git

- **Para quê:** guarda o histórico do seu OS e deixa desfazer qualquer mudança. No Windows, o Claude Code também usa o Git Bash.
- **Teste:** `git --version`
- **Windows:** `winget install --id Git.Git -e`
- **Mac:** `xcode-select --install`

### 2. Python e as bibliotecas de escritório

- **Para quê:** ler e montar Excel (`openpyxl`, `pandas`), PowerPoint (`python-pptx`), Word (`python-docx`), PDF (`pypdf`, `pymupdf`) e gráficos (`matplotlib`). É o que deixa o Claude abrir o modelo do time, preencher e conferir o arquivo gerado.
- **Teste:** `python --version` (no Mac, `python3 --version`)
- **Windows:** `winget install --id Python.Python.3.12 -e`
- **Mac:** o instalador de python.org, ou `brew install python@3.12` se você usa Homebrew
- **Bibliotecas:** `python -m pip install openpyxl pandas python-pptx python-docx pypdf pymupdf matplotlib` (no Mac, `python3 -m pip install ...`)

### 3. Node.js

- **Para quê:** roda ferramentas de linha de comando distribuídas pelo npm, como o Firecrawl.
- **Teste:** `node --version`
- **Windows:** `winget install --id OpenJS.NodeJS.LTS -e`
- **Mac:** o instalador de nodejs.org, ou `brew install node`

### 4. Skills de documento e Skill Creator

- **Para quê:** as skills da Anthropic para Excel, PowerPoint, Word e PDF, e o Skill Creator, que escreve e testa skills novas seguindo as boas práticas da Anthropic.
- **Como:** são comandos do Claude Code, que você digita dentro dele, um por vez:
  - `/plugin marketplace add anthropics/skills`
  - `/plugin install document-skills@anthropic-agent-skills`
  - `/plugin install skill-creator@claude-plugins-official` (se não achar, antes: `/plugin marketplace add anthropics/claude-plugins-official`)
- **Teste:** `/plugin` mostra o que está instalado.

### 5. Firecrawl

- **Para quê:** busca na web e leitura de páginas públicas inteiras, em texto limpo: site de empresa, notícia, documento público, muitas páginas de uma vez.
- **Instalar:** `npm install -g firecrawl-cli`, depois `firecrawl login --browser` (o login é seu, no navegador).
- **Teste:** `firecrawl --status` mostra o login e os créditos.
- **Uso:** `firecrawl search "consulta"` e `firecrawl scrape <url>`. O resto, o Claude descobre com `firecrawl --help`.
- **Sigilo:** é um serviço externo. O que você busca e as páginas que ele lê passam pelos servidores do Firecrawl, então use só com informação pública. O nome de um alvo de processo sigiloso também é informação. `firecrawl parse` envia um arquivo da sua máquina, por isso o `settings.json` deste OS o bloqueia; os outros comandos do Firecrawl pedem a sua confirmação antes de rodar, para você ver o que vai sair. Se precisar do `parse` para um arquivo público, tire o bloqueio conscientemente. O plano gratuito tem limite de créditos.

### 6. Playwright e Chromium

- **Para quê:** um navegador que o Claude controla por script, na sua máquina. Abre sites que só carregam com JavaScript, tira print, baixa relatório público, preenche formulário público e confere o visual de um PDF ou página que ele mesmo gerou.
- **Instalar:** `python -m pip install playwright`, depois `python -m playwright install chromium`
- **Teste:** `python -m playwright --version`
- **Sigilo:** roda na sua máquina; só o site visitado vê o acesso. Para site em que você precisa estar logado, use o Claude in Chrome.

### 7. Claude in Chrome (opcional)

- **Para quê:** o Claude usa o seu Chrome, com os seus logins, em sites que não têm conector.
- **Instalar:** a extensão Claude in Chrome, na Chrome Web Store. No terminal, abra o Claude Code com `claude --chrome`; dentro da sessão, `/chrome` mostra a conexão. Pede um plano direto da Anthropic (Pro, Max, Ultra, Team ou Enterprise).
- **Sigilo:** ele enxerga qualquer site em que você está logado. Aprove site a site e use só os liberados em `conexoes.md`.

### 8. GitHub CLI (opcional)

- **Para quê:** só se você mantiver um remoto privado do seu OS no GitHub.
- **Windows:** `winget install --id GitHub.cli -e`
- **Mac:** `brew install gh`
- **Depois:** `gh auth login` (o login é seu).
