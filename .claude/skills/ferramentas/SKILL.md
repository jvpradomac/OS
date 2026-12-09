---
name: ferramentas
description: Confere quais ferramentas do kit do OS estão instaladas (Git, Python com as bibliotecas de Excel, Word, PowerPoint e PDF, Node.js, Firecrawl, Playwright, skills de documento, Skill Creator) e instala as que o usuário escolher. Use no primeiro dia, quando uma tarefa pedir uma ferramenta que falta, ou quando o usuário pedir /ferramentas.
disable-model-invocation: true
argument-hint: "[ferramenta opcional, ex.: firecrawl]"
---

# Ferramentas

Pedido: $ARGUMENTS (vazio = o kit inteiro).

Objetivo: deixar o Claude deste OS com as capacidades do setup de referência, sem instalar nada que o usuário ou o TI não aprovou. A lista, os comandos de Windows e Mac, os testes e os cuidados de sigilo estão em `ferramentas.md`.

1. Descubra o sistema operacional e rode o teste de cada ferramenta de `ferramentas.md`. Mostre uma tabela: ferramenta, versão instalada ou "falta", para que serve em uma linha.
2. Pergunte quais instalar. Em uma linha, lembre que máquina corporativa pode exigir o TI.
3. Instale uma por vez, mostrando o comando antes. Se um comando pedir administrador ou for bloqueado, pare naquele item e diga exatamente o que pedir ao TI. Login (Firecrawl, GitHub) é o usuário quem faz: mostre o comando e espere. Chave ou senha nunca passa pelo chat.
4. Os comandos `/plugin` só o usuário digita, dentro do Claude Code: mostre-os para ele colar, um por vez.
5. Rode o teste de novo e mostre o resultado. Atualize a tabela "Instaladas" de `ferramentas.md` com versão e data. As ferramentas que falam com serviço externo (Firecrawl, Claude in Chrome) vão também para `conexoes.md`, com o status de aprovação que o usuário informar.

Termine com uma linha por ferramenta nova dizendo o primeiro uso que faz sentido no trabalho dele.
