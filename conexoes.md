# Conexões

<!-- O que o Claude alcança e por qual meio. Preenchido no /onboarding e revisado quando um conector novo entra. Nunca registre senhas ou chaves aqui. Ao usar um conector pela primeira vez, anote a data e o que funcionou. -->

Regra de escolha: comece pelo caminho mais leve que resolve.

1. Arquivo exportado na pasta.
2. Linha de comando ou script na sua máquina (Python, Playwright). O kit está em `ferramentas.md`.
3. Conector oficial do Claude aprovado pelo TI (Microsoft 365, Google Workspace).
4. Busca na web: a do Claude, ou o Firecrawl para página inteira ou muitas páginas. Só informação pública.
5. Navegador com os seus logins (Claude in Chrome), só nos sites liberados abaixo.
6. API e, por último, MCP: cada um é mais um serviço com acesso aos seus dados e soma instruções ao contexto. Mantenha poucos.

## Aprovadas

| Sistema | Meio | Aprovado por | Uso registrado |
|---|---|---|---|
| {{ex.: Outlook / e-mail}} | {{conector do Claude aprovado pelo TI}} | {{TI / compliance}} | {{data e o que funcionou}} |
| {{ex.: busca em fontes públicas}} | {{Firecrawl, com login próprio}} | {{TI / compliance}} | {{data e o que funcionou}} |

## Sem conexão (eu trago o arquivo)

| Sistema | Como o dado chega |
|---|---|
| {{ex.: CapIQ, Bloomberg, PitchBook}} | {{ex.: exporto em Excel para confidencial/inbox/}} |

## Proibidas

- {{o que o compliance não permite, ex.: WhatsApp, e-mail pessoal}}
