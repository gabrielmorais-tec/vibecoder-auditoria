# Pente-fino Vibecoder: auditoria de segurança e performance antes de pôr no ar

**269 pontos que todo software precisa passar antes de ir para produção, cada um com o jeito de PROVAR, e não só de "achar que está ok".**

> **Um guia aberto para ajudar quem constrói com IA a encontrar riscos antes do lançamento e a produzir evidência.** Não é certificação, não é pentest profissional e não é parecer jurídico. Um GO aqui quer dizer "os pontos aplicáveis foram verificados, com estas provas e estes limites", e não "o sistema é seguro".

Feito para quem constrói com IA (vibe code) e quer lançar sem deixar a porta aberta: chave secreta no front, `/admin` sem proteção, cupom usado 100 vezes, webhook de pagamento falso, foto com GPS do usuário, LGPD sem nem saber por onde começar.

Funciona como **skill** para o Claude (Claude Code e claude.ai) e como **guia** para qualquer outra IA ou para um humano.

---

## O que tem aqui

| | |
|---|---|
| 🧠 **[`skill/pente-fino/SKILL.md`](skill/pente-fino/SKILL.md)** | A skill completa: o método, o catálogo e as lições de campo. É o arquivo que a IA lê. |
| 📋 **[Catálogo detalhado](docs/02-catalogo.md)** | Os 269 pontos em 17 blocos, cada um com **o risco, como provar e como consertar** |
| 🎯 **[Pacotes por cenário](docs/pacotes/)** | Pagamentos, app com IA, Supabase, Cloudflare e SaaS multi-tenant: o que se aplica e que evidência coletar |
| 🧾 **[Exemplo de relatório](exemplos/relatorio-exemplo.md)** | Uma auditoria inteira de um app **fictício**, do achado à prova de fechamento |
| 🔗 **[Referências e ferramentas](docs/06-referencias-e-ferramentas.md)** | Mapa (parcial) para OWASP ASVS e API Top 10, e as ferramentas abertas que automatizam parte da prova |
| 📚 **[Fontes e metodologia](docs/07-metodologia-das-fontes.md)** | As 124 fontes catalogadas uma a uma — tipo, data, a afirmação que cada uma sustenta, **limitações e correções** — e o CSV das 86 buscas |
| 🧭 **[O método](docs/01-metodo.md)** | As 10 regras, as fases 0–7, a escala de severidade e os entregáveis |
| 🔧 **[Padrões técnicos](docs/03-padroes-tecnicos.md)** | SQL de RLS/permissões, webhooks, SSRF, backup, rate limit, rito de migration, e os novos §5.9–5.11: **a bateria em camadas, os mutantes e a sentinela** |
| 🔍 **[SonarQube](docs/04-sonarqube.md)** | Subir de graça, rodar e triar sem "zerar na marra" |
| 🩹 **[Lições de campo](docs/05-licoes-de-campo.md)** | Falhas reais (anonimizadas) que viraram pontos do catálogo |
| 📄 **[Modelos](templates/)** | Relatório, prompt de conserto, plano de incidentes (LGPD/ANPD) e registro de tratamento de dados |

## Os 17 blocos

| | Bloco | Exemplos |
|---|---|---|
| **A** | Ataques | `/admin` pela URL, IDOR, chave no front, preço alterado, webhook falso, cupom ×100, prompt injection, XSS, SSRF, RAG vazando entre clientes |
| **B** | Autenticação | MFA no admin, alerta de troca de senha, expiração de sessão, conta de teste que é admin, token e dado pessoal no `localStorage`, cookie HttpOnly |
| **C** | Autorização e dados | RLS em toda tabela (e provada com dois usuários), `SECURITY DEFINER`, superfície exposta da API, claim editável pelo usuário, trilha de auditoria |
| **D** | Dinheiro | Livro-razão imutável, corrida no saque, idempotência, máquina de estados, eventos fora de ordem, reconciliação com o provedor, escopo PCI |
| **E** | Bordas | Webhook assinado, CORS, rate limit em camadas (sem bloquear imagem!), headers, timeouts, source maps fora de produção |
| **F** | Segredos e dependências | Secret scanner que falha de verdade, rotação provada, `audit` no CI, **2FA em toda conta de provedor** |
| **G** | Infra | TLS, CAA, DNSSEC, SPF/DKIM/DMARC, preview fora do Google, borda não contornável, cache sem resposta privada |
| **H** | Operação | Backup fora do PC + restauração ensaiada, runbook, plano de incidentes, crons |
| **I / J** | Performance | WebP, lazy load, `content-visibility`, fontes, índices, N+1, keyset, `pg_stat_statements` |
| **K** | LGPD e Marco Civil | Base legal, registro de tratamento, direitos do titular, log de acesso de 6 meses, DPO |
| **L** | Consumidor (CDC) | Termos, CNPJ visível, arrependimento de 7 dias, dark patterns, promessa falsa |
| **M** | Acessibilidade | alt, contraste, teclado, axe |
| **N** | Qualidade | SonarQube, testes de sabotagem, revisão |
| **P** | Upload | SVG com script, zip bomb, imagem gigante, **GPS no EXIF**, storage virando CDN |
| **Q** | Abuso | IA em loop, código de login ×10.000, chat como proxy de IA, trial infinito |
| **O** | Produto | Onboarding, concorrência, canal de aquisição *(recomendação, não bloqueia)* |

## Como usar (resumo; o passo a passo está em [`docs/00-como-usar.md`](docs/00-como-usar.md))

**Claude Code:** copie a pasta `skill/pente-fino` para `.claude/skills/` do teu projeto (ou para `~/.claude/skills/`) e peça:
> "Terminei o sistema. Roda o pente-fino completo antes de eu pôr no ar."

**claude.ai:** compacte a pasta `skill/pente-fino` num `.zip` e envie na área de Skills das configurações.

**Outra IA (Cursor, Codex, Windsurf…):** coloque o `SKILL.md` nas regras do projeto (`AGENTS.md`, `.cursor/rules/`…) e faça o mesmo pedido.

## O que torna isto diferente de "mais um checklist"

0. **Segurança antes do teste.** Escopo escrito, ambiente de teste para o que é ativo, e a lista do que é proibido em produção ([§0 do método](docs/01-metodo.md)).
1. **Medir, não deduzir.** Cada ponto diz **como provar**: comando, payload, query. "O código parece seguro" não fecha nada.
2. **Prova nos dois sentidos.** Todo conserto vem com um teste que fica **vermelho sem ele** e verde com ele.
3. **Aplicabilidade explícita.** O perfil do software (`[PAG]`, `[IA]`, `[UP]`, `[MT]`…) diz o que se aplica; o que não se aplica sai como N/A **com o motivo**. Nenhum ponto some calado.
4. **Brasil de verdade.** LGPD, Marco Civil, CDC e a Resolução nº 15/2024 da ANPD (3 dias úteis para comunicar incidente), com o modelo pronto.
5. **Evidência com grau de confiança.** Cada ponto sai com resultado, evidência, ambiente (código, local, staging, produção), tipo de verificação e **limites da prova**. "Não verificado" é resposta honesta e aparece no placar.
6. **Veredito GO / NO-GO** no fim, com o relatório e os erros do próprio auditor.
7. **O verde de hoje é vigiado.** Bateria de testes em camadas, mutantes como a prova da prova, e uma sentinela semanal que re-mede as defesas no vivo ([§5.9–5.11](docs/03-padroes-tecnicos.md)).

## Base científica — e o que ela NÃO garante

Os pontos 190–269 nasceram de uma varredura da literatura de 2020–2026 e das normas e documentações oficiais: **124 fontes catalogadas**, cada uma com tipo ([artigo], [norma], [doc oficial], [relato de indústria]), data de consulta, a afirmação exata que sustenta e as limitações — **inclusive** a lista do que ficou *sem* fonte conferida e das correções feitas na reconferência. Está tudo público: [o registro de fontes](docs/fontes/fontes-190-269.md), [o CSV das buscas](docs/fontes/artigos-google-academico.csv) e [o protocolo](docs/07-metodologia-das-fontes.md).

**Leia isto antes de confiar:** não existe sistema "inhackeável", e este projeto não torna o seu. Uma fonte prova que o risco **existe** e foi medido em algum contexto — não que o controle dê imunidade. Um **GO** no fim da auditoria significa "os pontos aplicáveis foram verificados, com estas provas e estes limites, **nesta data**" — nunca "o sistema é seguro para sempre": classes novas de ataque surgem, dependências e configurações mudam amanhã. Segurança é processo contínuo; por isso o método termina em vigia (seção "Depois do lançamento"), e não em carimbo. Quem prometer 100% está vendendo outra coisa.

## ⚠️ Avisos

- **Não é aconselhamento jurídico.** Os itens de LGPD, Marco Civil e CDC são um checklist técnico com a referência legal; confirme prazos e enquadramento com um advogado ou contador.
- **Teste só o que é teu.** Os ataques do bloco A são para rodar no teu próprio sistema, num ambiente de teste. Carga, força bruta, fuzzing, scan ativo e pagamento real **não** rodam em produção sem escopo escrito e autorização. Atacar sistema de terceiros sem autorização é crime (Lei 12.737/2012).
- **Revisão independente é bem-vinda.** O catálogo nasceu da auditoria de um sistema real e ainda não foi validado por uso amplo. Se você é da área (pentest, AppSec, jurídico), abra uma issue: crítica vale mais que estrela.
- A stack de referência dos exemplos é Supabase/Postgres + Vercel + Cloudflare, mas os princípios valem para qualquer stack: traduza os comandos.

## Contribuir

Achou um ponto que falta, um comando melhor ou um erro? Veja o [CONTRIBUTING.md](CONTRIBUTING.md). A regra de ouro: **todo ponto novo vem com o "como provar"**.

## Licença

[MIT](LICENSE) © 2026 Gabriel Sebastião Magalhães Ramos Morais ([gabex.dev](https://gabex.dev)). Use, copie, adapte e distribua à vontade, inclusive comercialmente; só mantenha o crédito e o aviso de licença.
