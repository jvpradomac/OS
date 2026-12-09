---
name: criar-skill
description: Transforma uma tarefa que o usuário repete em uma skill nova deste OS, de preferência a partir de uma vez em que a tarefa foi feita nesta conversa. Use quando o usuário pedir uma skill nova, disser "transforme isso numa skill", ou quando uma tarefa já foi feita 3 vezes.
argument-hint: "[tarefa que se repete, ou vazio para usar o que fizemos nesta conversa]"
---

# Criar skill

Tarefa: $ARGUMENTS

Uma skill é uma pasta em `.claude/skills/<nome>/` com um `SKILL.md` (nome e descrição no topo, o jeito de fazer embaixo) e, se ajudar, exemplos, templates ou scripts ao lado. No começo de cada sessão o Claude vê só o nome e a descrição; o resto entra quando a tarefa pede.

## 1. Comece pelo que já foi feito

Se esta conversa já tem a tarefa feita, extraia daqui: a entrada, a saída, a ordem que funcionou, as ferramentas usadas e, principalmente, cada correção do usuário. As correções são o que ninguém lembraria de escrever. Se a tarefa ainda não foi feita, proponha fazê-la uma vez agora, junto, e criar a skill no fim. Pergunte só o que faltar (no máximo 3 perguntas), como um exemplo real de resultado bom para guardar como referência.

## 2. Use o Skill Creator, se estiver instalado

Se o plugin `skill-creator` estiver disponível, use-o: ele segue as boas práticas atuais da Anthropic e testa a skill. Passe junto as restrições deste OS (passo 4). Se não estiver, siga abaixo e sugira `/ferramentas` para instalá-lo.

## 3. Escolha o tipo

- **Procedimento:** passos fixos, quando a ordem importa (ex.: triagem de teaser).
- **Base de dados ou referência:** aponta onde estão as informações e para que serve cada fonte (ex.: onde fica a ficha de cada empresa acompanhada, os comparáveis do setor, os melhores e-mails). A skill fica curta e aponta para `referencias/`.
- **Artefato:** documento com cara padronizada (ex.: one-pager), gerado sempre do mesmo template em `referencias/`.
- **Definição:** o que o usuário quer dizer com uma palavra (ex.: "pronto para o comitê"). Poucas linhas.
- **Uma linha:** uma instrução que ele repetiria toda vez (ex.: "me entreviste sobre o plano, uma pergunta por vez").

## 4. Escreva

```markdown
---
name: <nome-curto>
description: <o que faz e quando usar, em 1 ou 2 frases, com as palavras que o usuário usaria. É o que o Claude lê para decidir usar a skill.>
disable-model-invocation: true   # só se for chamada apenas pelo usuário
argument-hint: "[o que passar]"
---

# <Título>

Entrada: $ARGUMENTS

<o objetivo, o porquê e como é o pronto; passos só onde a ordem importa>
```

- Dê o objetivo, o motivo e o critério de pronto. Prescreva passos só quando a ordem ou a completude importam; no resto, deixe o Claude decidir.
- `SKILL.md` com menos de 500 linhas (idealmente bem menos). Detalhe longo vai para arquivos ao lado, cada um linkado direto do `SKILL.md`.
- Sem ênfase gritada (IMPORTANTE, NUNCA em maiúsculas): diga o porquê.
- Sigilo: nada de números, nomes de empresas ou de processos dentro da skill. Exemplo real com dado sensível fica em `confidencial/` e a skill aponta para lá.
- Tarefa simples e de passos fixos pode usar `model: haiku` ou `model: sonnet` no topo para gastar menos.

## 5. Teste e mostre

Mostre a skill antes de salvar. Depois, rode uma vez com um caso real e compare com a mesma tarefa feita sem a skill: se sem ela sai igual, a skill está sobrando. Ajuste e acrescente o comando na tabela do `README.md` do OS.
