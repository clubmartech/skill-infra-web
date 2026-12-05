# Contexto do projeto — infraestrutura web e de e-mail

A `SKILL.md` e o `dns-e-email.md` trazem o método. O estado do **seu** domínio, host e provedores vem de
configuração e de medição. Nunca invente valores: se faltar, meça (comandos abaixo) ou pergunte.

## Campos do contexto que a skill usa

Do `CONTEXTO-DO-PROJETO.md` (raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`):

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.site` | URL pública a medir (TLS, headers, tempo de resposta) | https://exemplo.com | sim |
| `operacao.dominio` | domínio principal e subdomínios de envio | `exemplo.com`; `news.exemplo.com` | sim para DNS/e-mail |
| `operacao.dns_provedor` | onde o DNS é editado | registrar, Cloudflare, Route 53 | sim para alterar DNS |
| `operacao.email_provedor` | onde o e-mail corporativo mora | Google Workspace, Microsoft 365, Zoho | sim para SPF/DKIM |
| `operacao.hospedagem` | host/servidor e como se acessa | VPS, hospedagem gerenciada, PaaS; alias SSH | para diagnóstico de servidor |
| `operacao.waf_cdn` | camada de proteção/CDN e onde se configuram regras | Cloudflare, AWS WAF, CrowdSec, plugin de segurança | para liberar bots legítimos |
| `canais.cms` | CMS e, se WordPress, ver `site-wordpress` | WordPress | não |
| `canais.esp` | ferramenta de e-mail marketing (define o que precisa entrar no SPF/DKIM) | Mailchimp, Brevo, HubSpot | para entregabilidade |
| `operacao.regras_do_projeto` | guardrails que vencem a skill | `REGRAS.md` | não |

Variáveis: `DOMINIO` (nos comandos de DNS), `WP_SSH_HOST` e `WP_PATH` (se WordPress por SSH). Chave SSH e
códigos de recuperação **nunca** ficam no acervo: gerenciador de segredos; se achar código de recuperação
em pasta compartilhada, mova-o para o gerenciador e **regere** o código.

## Hospedagem e servidor — diagnóstico (leitura, livre)

```bash
ssh "$WP_SSH_HOST" 'df -h; free -m; uptime'                        # disco, memória, carga
ssh "$WP_SSH_HOST" "cd $WP_PATH && wp core version && wp plugin list --status=active --format=csv"   # se WordPress
curl -sI "$SITE_URL" | head -20                                     # headers, servidor, cache
curl -s -o /dev/null -w "%{time_total}s  %{http_code}\n" "$SITE_URL/"
openssl s_client -connect "$DOMINIO:443" -servername "$DOMINIO" </dev/null 2>/dev/null | openssl x509 -noout -dates
```

**Os dois caches** (construtor de página e servidor/CDN) se limpam juntos após qualquer mudança visual — é o
erro que mais faz parecer que um deploy falhou. Receita em [`site-wordpress`](../../site-wordpress/SKILL.md).

## Agentes e bots legítimos: liberar sem baixar a segurança

Provedores de busca e de IA publicam guias para liberar o tráfego de seus agentes em CDN, WAF e detecção de
bots (ex.: o guia "Allow Google-Agent traffic" da documentação para desenvolvedores do Google). Um agente que
navega e age a pedido de uma pessoa (busca interna, filtros, página de produto, carrinho, reserva), tratado
pelo WAF como bot de datacenter, recebe desafio e a tarefa não termina. **A decisão de liberar é de negócio
— pergunte antes.** Quando liberar, siga a ordem:

1. **Verificar, não confiar no nome:** cabeçalho `User-Agent` com o nome do agente **e** IP dentro da lista oficial publicada pelo provedor; quando a requisição vier assinada (ex.: Web Bot Auth, experimental), validar `Signature-Agent`, `Signature` e `Signature-Input`. Só o pedido verificado é isento — liberar qualquer `User-Agent` que contenha o texto abre a porta para imitação.
2. **Ordem das regras:** a exceção verificada vem antes de bloqueio amplo por ASN de nuvem/datacenter, de regra gerenciada de bots e de política contra categoria de agente de IA.
3. **Desafios e limites:** pular CAPTCHA e desafio de JavaScript (inclusive o da busca e do envio de formulário) e contar ou isentar as faixas verificadas no limite por IP, porque muitos usuários saem dos mesmos IPs.
4. **Percurso inteiro:** busca do site, filtros, detalhe, carrinho, reserva e endpoints XHR/GraphQL/API.
5. **Proxy e balanceador:** preservar IP original, `User-Agent` e os cabeçalhos de assinatura até a camada que decide.
6. **Faixas vivas:** regra por IP sincronizada com o JSON publicado pelo provedor (tarefa agendada), nunca lista copiada à mão.

Onde aplicar: a camada de bloqueio do **seu** stack (`operacao.waf_cdn`: um WAF/CDN, um bouncer de IP na borda
dos serviços, a proteção de bots da hospedagem). Antes de mexer, meça: filtre os logs pelo cabeçalho, conte
requisições barradas e em que etapa. O mesmo raciocínio vale para crawlers de caso especial e fetchers
acionados pelo usuário que ignoram robots.txt (ver `seo-e-geo`): o controle deles é firewall/CDN, com origem
validada.

## Performance e Core Web Vitals — o que conferir antes de otimizar

Leia o que já foi feito (relatórios, histórico de commits) antes de propor otimização. Padrões que costumam
render: `@import` dentro de `<style>` serializa o download de CSS (troque por `<link>`); CSS inline repetido
em muitas páginas vira arquivo compartilhado e cacheável; bibliotecas de terceiros (frameworks de CSS, fontes,
ícones) carregadas por fragmento em cada página devem ser enfileiradas **uma vez** pelo tema ou pelo bundler.

Medição de **campo** (dado real de usuário) vem do CrUX / relatório de Core Web Vitals do Search Console;
medição de **laboratório**, do Lighthouse. Não confunda os dois — laboratório não prova experiência de usuário.
INP substituiu o FID.

## Comportamento sem os campos

- **Sem `operacao.dns_provedor`:** meça e diagnostique, mas entregue o registro exato para o usuário aplicar; não suponha o painel.
- **Sem acesso ao servidor:** limite-se a medição externa (DNS, headers, TLS, tempo de resposta) e diga o que só o acesso interno responderia.
- **Sem `operacao.waf_cdn`:** pergunte qual camada bloqueia antes de propor regra.
