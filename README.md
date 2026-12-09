# Seu Operating System no Claude Code

Uma pasta que faz cada nova sessão do Claude Code começar sabendo quem você é, como o fundo trabalha, onde ficam suas coisas e o que já foi decidido, com as ferramentas para agir: planilha, apresentação, PDF, busca na web e navegador. Você responde algumas perguntas uma vez; depois, o sistema melhora a cada uso.

Edição de dezembro de 2026. O que mudou está no guia, na página 3.

## Antes de começar (5 minutos)

1. **Privacidade da conta.** Nas configurações do Claude, em Privacidade, desligue a opção que permite usar suas conversas para treinar os modelos ("Help improve Claude"). E use o mínimo de dados sensíveis: o Claude trabalha bem com nomes trocados, números arredondados e trechos em vez de documentos inteiros.
2. **Claude Code atualizado.** Guia oficial: <https://code.claude.com/docs/en/setup>. Se já tem, rode `claude update`: a versão 2.1.283 ou mais nova traz o `/doctor prompt-audit` e começa no modo auto no terminal e no VS Code, a menos que a configuração da empresa diga outra coisa. No Windows, instale também o Git for Windows (o Claude Code usa o Git Bash).
3. **Uma pasta aprovada pelo TI** para guardar este repositório (de preferência fora de pastas sincronizadas com nuvem pessoal).

## Três passos

```bash
git clone https://github.com/jvpradomac/OS.git meu-os
cd meu-os
claude
```

Dentro do Claude Code, digite:

```
/onboarding
```

O Claude faz perguntas em blocos curtos (você, para que você mais quer usar o sistema, suas fontes, sigilo e um texto seu), preenche os arquivos, desliga o vínculo com este repositório de origem e termina com uma primeira tarefa real. Leva cerca de 20 minutos.

Depois, `/ferramentas` confere e instala o kit: Python com as bibliotecas de Excel, Word, PowerPoint e PDF, Node.js, Firecrawl (busca e leitura de páginas públicas), Playwright (navegador que o Claude controla na sua máquina), as skills de documento da Anthropic e o Skill Creator. A lista, com os cuidados de sigilo de cada um, está em [ferramentas.md](ferramentas.md).

## Já tem o OS da primeira versão?

Não precisa refazer o onboarding. Abra o Claude Code na pasta do seu OS e cole:

```
atualize meu os para a edição de dezembro de github.com/jvpradomac/OS.
- baixe a versão nova numa pasta temporária, sem adicionar remoto
- traga os arquivos novos e as mudanças em CLAUDE.md, .claude/,
  scripts/, .githooks/, .gitignore e guia/
- onde eu também mudei (sigilo.md, CLAUDE.md), junte as duas versões
- não substitua AGENTS.md, context/, decisoes/, conexoes.md,
  confidencial/ nem saidas/: proponha só as seções novas
- se risco.md chegar em branco, rode /onboarding sigilo
mostre cada diferença antes de aplicar.
```

Das próximas vezes, use `/atualizar-os`, que vem nesta versão.

## Depois do onboarding

| Quando | O que digitar | Para quê |
|---|---|---|
| Primeiro dia, ou faltou uma ferramenta | `/ferramentas` | Confere o kit e instala o que você escolher |
| Ele errou algo que não deveria repetir | `/calibrar` | Guarda a lição no lugar certo, para não corrigir duas vezes |
| Sexta-feira | `/revisao-semanal` | Fecha a semana, ajusta prioridades e sugere o que automatizar |
| Fez a mesma tarefa 3 vezes | `/criar-skill` | Transforma a tarefa em um comando seu |
| A cada três meses | `/doctor prompt-audit` | Aponta instrução velha, gritada ou contraditória nos seus arquivos |
| Saiu uma versão nova deste repositório | `/atualizar-os` | Traz as melhorias sem tocar no que é seu |

As skills do seu trabalho (briefings, análises, relatórios) nascem do que você contar no onboarding, sob medida, em vez de virem prontas.

O guia visual, com os conceitos, os níveis e um prompt para cada um, está em [guia/index.html](guia/index.html) (abra no navegador) e em PDF: [guia/guia-operating-system.pdf](guia/guia-operating-system.pdf).

## Onde as coisas ficam

```
CLAUDE.md            o que o Claude Code lê em toda sessão (curto, aponta para AGENTS.md)
AGENTS.md            quem você é e como trabalhar com você (preenchido no onboarding)
risco.md             quanto conferir antes de entregar, por tipo de trabalho
ferramentas.md       o kit de ferramentas: para que serve, como instalar, cuidados
context/             você, o fundo, prioridades, sua voz
decisoes/log.md      decisões que continuam valendo, com o motivo
conexoes.md          sistemas que o Claude alcança e por qual meio
confidencial/        material sensível que você trouxer, uma pasta por tema. Nunca entra no Git
saidas/              o que o Claude gerar para você. Fora do Git
.claude/             skills, regras, subagente revisor, bloqueios, permissões e hooks
scripts/hooks/       travas de sigilo que rodam automaticamente
guia/                o material explicativo
```

## Sigilo em uma frase

Tudo o que é sensível fica em `confidencial/` ou `saidas/`, que o Git ignora e que um hook bloqueia se alguém tentar commitar. Este repositório guarda a estrutura do seu sistema, não os dados do fundo. Detalhes em [.claude/rules/sigilo.md](.claude/rules/sigilo.md).
