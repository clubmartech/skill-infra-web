# DNS e entregabilidade de e-mail

Referência da skill `infra-web`. Abra quando o assunto for DNS, registro TXT, SPF, DKIM, DMARC, e-mail em spam, nameserver ou subdomínio. Vale para qualquer domínio e provedor; os exemplos usam o domínio fictício `exemplo.com` e os endereços de documentação `203.0.113.x` e `198.51.100.x`. Os nomes de provedor (Google Workspace, Microsoft 365, Zoho, Cloudflare, Route 53, registrar...) são **exemplos**: troque pelo seu.

## Medir o estado antes de agir

Monte uma tabela do **estado medido** do seu domínio, com data, e refaça a medição antes de qualquer mudança: DNS muda e a tabela envelhece.

| Camada | O que registrar | Como conferir |
| --- | --- | --- |
| Nameservers | quem hospeda o DNS (registrar, Cloudflare, Route 53, o provedor da hospedagem) | `dig +short NS $D` |
| A / AAAA (site) | endereços e se todos respondem HTTP 200 (round-robin saudável, nenhum órfão) | `dig +short A $D` |
| MX | onde o e-mail corporativo mora (ex.: Google Workspace, Microsoft 365, Zoho) | `dig +short MX $D` |
| SPF | um único `v=spf1`, quem autoriza, e o fim (`~all` ou `-all`) | `dig +short TXT $D` |
| DKIM | seletor(es) publicados e que respondem | ver script abaixo |
| DMARC | um único `v=DMARC1` em `_dmarc`, política e `rua` | `dig TXT _dmarc.$D` |
| Registro do domínio | onde o domínio é registrado, quem é o titular e se há trava de transferência | painel do registrar / `whois` (ccTLDs variam) |

```bash
D=exemplo.com      # o seu domínio (variável DOMINIO)
dig +short NS $D; dig +short A $D; dig +short MX $D
dig +short TXT $D | grep -i spf
dig TXT _dmarc.$D +noall +answer
for s in google default s1 s2 k1 selector1 selector2 mail; do printf "%s: " "$s"; dig +short TXT $s._domainkey.$D | head -1; echo; done
```

O seletor DKIM depende do provedor (Google costuma usar `google`; Microsoft 365, `selector1`/`selector2`; serviços de envio usam seletor próprio). O correto é o seletor que aparece no cabeçalho `DKIM-Signature` de uma mensagem real enviada.

## Defeito comum 1 — DMARC duplicado, na prática sem DMARC

Se `_dmarc.exemplo.com` responde com **dois** registros TXT que começam com `v=DMARC1`:

```
"v=DMARC1; p=none"
"v=DMARC1; p=reject; rua=mailto:dmarc@exemplo.com, mailto:dmarc@exemplo.com; pct=100; adkim=s; aspf=s"
```

Pela RFC 7489, quando um domínio publica mais de um registro que começa com `v=DMARC1`, o receptor **descarta todos e trata o domínio como sem política**. O `p=reject` não protege nada, e o `p=none` não gera relatório confiável: a configuração aparenta existir em dobro e não existe. Note também o `rua` com o mesmo endereço repetido (inofensivo, mas sinal de edição apressada) e que a caixa do `rua` precisa existir e ser lida, senão o relatório não chega a ninguém.

Correção: remover um dos dois no painel de DNS. **Qual manter tem consequência:**

| Manter | Efeito |
| --- | --- |
| `p=none` | nada é rejeitado; serve para observar antes de endurecer. Exige `rua` válido |
| `p=reject` com `adkim=s; aspf=s` | política dura com alinhamento estrito — se o DKIM estiver ausente, qualquer envio fora do provedor principal passa a ser rejeitado |

## Defeito comum 2 — DKIM sem seletor publicado

Nenhum seletor responde em `<seletor>._domainkey.exemplo.com`, mas existe uma chave `v=DKIM1; k=rsa; p=MII...` publicada **no TXT do domínio raiz**, onde nenhum receptor procura: DKIM é sempre consultado no seletor que vem no cabeçalho `DKIM-Signature`. Essa chave não autentica nada e ainda polui o TXT da raiz.

Correção: gerar a chave no console do provedor de e-mail (ex.: Google Admin → Gmail → Autenticar e-mail; Microsoft 365 Defender → DKIM; painel do serviço de envio), publicar o TXT (ou CNAME, conforme o provedor) no seletor indicado, ativar no painel, e **depois** remover a chave órfã da raiz. Verificação: `dig +short TXT <seletor>._domainkey.exemplo.com` devolve a chave, e um e-mail de teste para caixa externa mostra `dkim=pass` em `Authentication-Results`.

## A ordem correta de correção

Isto importa mais que a correção em si. Fazer na ordem errada derruba o e-mail legítimo.

1. **DKIM primeiro.** Publicar, ativar, confirmar `dkim=pass`.
2. **Deixar um único DMARC**, em `p=none`, com `rua` que chega a uma caixa que alguém lê.
3. **Ler os relatórios por algumas semanas.** Eles mostram quem envia em nome do domínio — inclusive o que você esqueceu (CRM, formulário, plataforma de curso, ferramenta de suporte).
4. **Subir para `p=quarantine`**, observar.
5. **Só então `p=reject`.**

Subir para `reject` sem DKIM e com alinhamento estrito é o caminho mais curto para o e-mail parar de chegar. Não faça em uma tarde.

## SPF — o que mais quebra

- **Autoriza só o provedor principal?** Então qualquer outro sistema que envie em nome do domínio (WordPress por SMTP, plataforma de e-mail marketing, CRM, ferramenta de suporte) **falha SPF** até entrar no registro.
- Limite de **10 lookups de DNS** por registro. Cada `include:` conta. Estourar dá `permerror`, que é falha.
- **Um único registro SPF por domínio.** Dois causam `permerror` — o mesmo tipo de erro do DMARC duplicado.
- `~all` (softfail) é o fim correto enquanto o DMARC está sendo endurecido. `-all` só depois de mapear todos os remetentes legítimos.

## Volume de marketing pede subdomínio

E-mail de marketing em massa a partir do domínio principal contamina a reputação da caixa corporativa. Ao ligar a operação de e-mail, use subdomínio dedicado (`news.`, `envio.`, `mail.`), com SPF e DKIM próprios, e aqueça o volume aos poucos. Confira o ESP em uso em `canais.esp`.

Régua e conteúdo: `crm-lifecycle` e a skill de e-mails do seu projeto. Prática de entregabilidade: uma skill de entregabilidade de e-mail (se instalada) costuma trazer um playbook de rollout de DMARC. Requisitos de remetente em massa dos grandes provedores (autenticação, taxa de reclamação, descadastro em um clique) mudam: confirme a regra vigente na documentação do provedor antes de afirmar um limite.

## Antes de mexer em DNS — pergunte

Alteração de DNS toca produção de terceiros que dependem do domínio, e o efeito só aparece depois da propagação. Diga, na mesma linha: **o registro exato**, o valor exato, o TTL, e como reverter. Depois pergunte. Errar aqui derruba site ou e-mail do domínio inteiro. Se o projeto tem regras de risco (`operacao.regras_do_projeto`), alteração de DNS costuma estar entre os gatilhos de confirmação.
