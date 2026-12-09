---
name: atualizar-os
description: Traz para este OS as melhorias de uma versão nova do repositório-modelo (jvpradomac/OS) sem tocar no que é do usuário. Use quando sair uma edição nova do guia ou quando o usuário pedir /atualizar-os.
disable-model-invocation: true
argument-hint: "[endereço do repositório-modelo, se não for o padrão]"
---

# Atualizar o OS

Origem: $ARGUMENTS, ou https://github.com/jvpradomac/OS se vazio.

O OS do usuário nasceu de uma cópia desse repositório e cresceu com o trabalho dele. Atualizar é trazer o que melhorou na origem sem desfazer o que é dele.

1. Baixe a versão nova para uma pasta temporária fora deste OS (`git clone --depth 1 <origem> <pasta-temporária>`). Não adicione a origem como remoto deste repositório: o onboarding desligou esse vínculo de propósito.
2. Compare arquivo por arquivo e separe em três grupos:
   - **Novos na origem** (uma skill nova, um arquivo novo na raiz): proponha copiar.
   - **Da estrutura, mudados na origem** (`CLAUDE.md`, as skills que vieram do modelo, `.claude/rules/`, `.claude/agents/`, `.claude/settings.json`, `scripts/hooks/`, `.githooks/`, `.gitignore`, `guia/`): mostre a diferença. Se o usuário também mudou o arquivo, junte as duas versões em vez de sobrescrever. Isso é comum em `CLAUDE.md`, em `.claude/rules/sigilo.md` (o onboarding acrescenta as regras do compliance) e nas skills ajustadas por `/calibrar`.
   - **Do usuário** (`AGENTS.md`, `context/`, `decisoes/`, `conexoes.md`, `risco.md` e `ferramentas.md` já preenchidos, `confidencial/`, `saidas/`, `CLAUDE.local.md`): não substitua. Se a origem trouxe uma seção nova num desses arquivos, proponha acrescentar só a seção, adaptada ao que ele já escreveu.
3. Mostre o plano numa tabela (arquivo, o que muda, por quê) e aplique só o que ele aprovar, um grupo por vez.
4. Faça um commit local "Atualiza o OS para a versão de <data>" (a trava de sigilo roda sozinha) e apague a pasta temporária.
5. Se chegou um arquivo de modelo ainda com `{{...}}` (como `risco.md`), proponha o bloco do `/onboarding` que o preenche (para o `risco.md`, `/onboarding sigilo`). Se chegou ferramenta nova em `ferramentas.md`, ofereça `/ferramentas`.
6. Termine com o que entrou, o que ficou de fora e o que vale testar primeiro, como uma skill nova ou um bloqueio novo testado com uma chave falsa.
