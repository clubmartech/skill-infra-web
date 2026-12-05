---
name: infra-web
description: >-
  Infraestrutura web e de e-mail: DNS e domínio, SPF/DKIM/DMARC e entregabilidade na ordem certa,
  hospedagem e servidor, CMS e plugins, front-end vs back-end, performance e Core Web Vitals
  (campo vs laboratório), certificado e disponibilidade — sempre com o estado medido. Use para
  "DNS", "registro TXT", "SPF", "DKIM", "DMARC", "e-mail em spam", "entregabilidade", "domínio",
  "nameserver", "hospedagem", "servidor caiu", "certificado", "site lento", "Core Web Vitals",
  "cache", "migrar de host". NÃO use para publicar conteúdo (`site-wordpress`), código de
  ferramenta (`ferramentas-html`) nem SEO de conteúdo (`seo-e-geo`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu projeto pelo arquivo de contexto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto,
ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.site`, `canais.cms`, `canais.esp`,
`operacao.dominio`, `operacao.dns_provedor`, `operacao.email_provedor`, `operacao.hospedagem`,
`operacao.waf_cdn`, `operacao.regras_do_projeto`. Variáveis dos comandos: `DOMINIO` (obrigatória nos
comandos de DNS; ex.: `exemplo.com`), `WP_SSH_HOST` e `WP_PATH` quando houver WordPress por SSH.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Infraestrutura web e de e-mail — o estado real, medido

Repertório técnico mínimo aplicado à infra que se opera de fato — com o que foi **medido**, não presumido. Vale para qualquer domínio, hospedagem e provedor de e-mail.

## E-mail: a ordem de correção importa

DMARC com dois registros = domínio tratado como *sem política*. DKIM sem seletor publicado = assinatura ausente. Ordem: **DKIM primeiro → DMARC em `p=none` → ler relatório → só então endurecer.** Comandos de medição, estado atual e a ordem completa em [`references/dns-e-email.md`](references/dns-e-email.md). Ligar volume de e-mail marketing no domínio principal antes disso queima a reputação da caixa corporativa — considere subdomínio dedicado.

## Servidor e diagnóstico (leitura, livre)

Disco, memória e carga; versão do CMS e plugins ativos; headers e tempo de resposta; validade do certificado. Acesso por alias SSH configurado na máquina — chave e host **não** ficam no acervo. Código de recuperação, chave ou token encontrado em acervo compartilhado se move para o gerenciador de segredos e se **regera**.

**Os dois caches** (construtor de página e servidor) se limpam juntos após qualquer mudança visual — é o erro que mais faz parecer que um deploy falhou.

**Bot e agente legítimo no WAF/CDN** (agentes de IA que navegam a pedido de pessoas, crawlers que ignoram robots.txt): libere só o pedido verificado (cabeçalho + IP publicado + assinatura), antes das regras amplas, sem desligar a proteção — passo a passo em [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md).

## Performance e Core Web Vitals

Leia o que já foi feito antes de propor otimização (CSS serializado por `@import`, CSS inline duplicado, bibliotecas de terceiros carregadas por fragmento em vez de enfileiradas uma vez pelo tema ou pelo bundler). **Campo** (dado real de usuário, CrUX) e **laboratório** (Lighthouse) não se confundem — laboratório não prova experiência de usuário. INP substituiu o FID.

### Orçamento de performance para mudanças de interface

Em LPs e ferramentas cujo fluxo carregue imagens, fontes ou motion, meça uma versão de referência com URL, viewport, rede e condições repetíveis. A partir dela, acordar limites de laboratório pertinentes (por exemplo, bytes transferidos de JS ou imagem principal e LCP/CLS no perfil adotado). Compare caminho crítico e fallback sem motion quando aplicável. Use a mediana de execuções equivalentes; mantenha INP de campo separado e marque como indisponível quando a amostra não comportar a comparação. Comece em modo informativo; transforme em bloqueio no CI só depois de estabilizar a medição, registrar a exceção aceitável e demonstrar que o limite aponta regressão útil.

## Front-end, back-end e o que isso muda

O que roda no navegador (HTML, CSS, JS, armazenamento local) versus no servidor (linguagem do CMS ou da aplicação, banco, CLI, cron). Consequências: chave de API em JavaScript é chave pública; validação no front é conveniência, não segurança; armazenamento local é por navegador e origem, não é banco; cache do servidor e do navegador se pensam juntos.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| DNS, TXT, SPF, DKIM, DMARC, spam, nameserver, subdomínio — método de medição, defeitos comuns e ordem de correção | [`references/dns-e-email.md`](references/dns-e-email.md) |
| campos do contexto, comandos de diagnóstico do servidor, liberação de agentes legítimos no WAF/CDN | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Publicar, editar post, mídia, cache | [`site-wordpress`](../site-wordpress/SKILL.md) |
| Código de ferramenta e deploy de assets | [`ferramentas-html`](../ferramentas-html/SKILL.md) |
| `robots.txt`, `llms.txt`, schema, auditoria técnica de SEO | [`seo-e-geo`](../seo-e-geo/SKILL.md) |
| E-mail como canal | [`crm-lifecycle`](../crm-lifecycle/SKILL.md) · skill de entregabilidade, se instalada |
| Acesso, credencial, segredo | [`governanca-e-privacidade`](../governanca-e-privacidade/SKILL.md) |
| Escolher host, CDN, serviço de e-mail | [`stack-martech`](../stack-martech/SKILL.md) |

## Guard-rails

Medir, consultar DNS, ler log e propor: livre. Alterar DNS, endurecer DMARC, mexer em SPF, trocar nameserver, instalar/atualizar plugin, alterar servidor: pergunte uma vez antes — erro em DNS derruba site ou e-mail do domínio inteiro e só aparece após a propagação. Diga registro, valor, TTL e como reverter **antes** de pedir o sim.

Skill da suíte não instalada? Siga o método desta e avise o usuário de qual apoio ficou de fora.
