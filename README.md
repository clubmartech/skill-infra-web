# infra-web

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Web e WordPress**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Infraestrutura web e de e-mail: DNS e domínio, SPF/DKIM/DMARC e entregabilidade na ordem certa, hospedagem e servidor, CMS e plugins, front-end vs back-end, performance e Core Web Vitals (campo vs laboratório), certificado e disponibilidade — sempre com o estado medido.

**Quando usar.** Use para "DNS", "registro TXT", "SPF", "DKIM", "DMARC", "e-mail em spam", "entregabilidade", "domínio", "nameserver", "hospedagem", "servidor caiu", "certificado", "site lento", "Core Web Vitals", "cache", "migrar de host".

**Quando não usar.** NÃO use para publicar conteúdo (`site-wordpress`), código de ferramenta (`ferramentas-html`) nem SEO de conteúdo (`seo-e-geo`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Informe o domínio, onde o DNS é gerenciado e qual serviço envia seus e-mails.
2. Peça o diagnóstico (e-mail na caixa de spam, site lento, domínio novo) com os registros atuais colados.
3. Altere um registro por vez e valide a propagação antes do próximo.

## Exemplo

**Pedido ao agente:**

> Os e-mails de confirmação do meu site chegam na caixa de spam. O domínio é de uma loja em Maputo.

**O que você recebe:**

Checagem na ordem certa: SPF, DKIM, DMARC, alinhamento do remetente, reputação e conteúdo. Registros que provavelmente faltam, exemplo do valor de cada um, política de DMARC gradual (monitorar, depois quarentena) e como testar com cabeçalho do e-mail recebido.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  dns-e-email.md
  interface.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.site` | https://exemplo.com |
| `operacao.dominio` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.dns_provedor` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.email_provedor` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.hospedagem` | ver `references/contexto-do-projeto.md` da skill |
| `operacao.waf_cdn` | ver `references/contexto-do-projeto.md` da skill |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `canais.esp` | ferramenta de e-mail (ex.: Mailchimp, RD Station, Brevo, HubSpot) |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `DOMINIO` | sim | não | domínio dos comandos de DNS | sem padrão Ex.: `exemplo.com`. |
| `WP_PATH` | não | não | pasta do WordPress | idem Ex.: `~/public_html`. |
| `WP_SSH_HOST` | não | não | alias SSH | diagnóstico de servidor Ex.: `meusite-prod`. |

## Requisitos

**Programas de linha de comando**

- `ssh` — acesso SSH ao servidor (alias em `~/.ssh/config`)
- `wp` — wp-cli no servidor (acesso por SSH)

## Instalação

```bash
gh repo clone clubmartech/skill-infra-web
cd skill-infra-web
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `infra-web` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`ferramentas-html`](https://github.com/clubmartech/skill-ferramentas-html)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
