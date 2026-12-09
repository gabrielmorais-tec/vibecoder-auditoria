# Changelog

## 1.8.0 · 08/12/2026
Método reforçado com o fim de um pente-fino completo num produto real (nenhum ponto novo no catálogo):
- **§5.9 A bateria em camadas**: unidade/comportamento + guardas que medem + stack local que recusa produção + provas de migration + mutantes + vigilância contínua, com ordens de grandeza reais (~8.000 testes de aplicação em ~420 arquivos, ~650 testes da própria vigia).
- **§5.10 Mutantes — a prova da prova**: runner genérico `[nome, trecho, mutação]`, equivalentes DECLARADOS, mutantes nas duas direções da migration (o conserto e a pré-condição), mutante de comportamento > mutante de texto.
- **§5.11 Vigilância contínua — a sentinela**: regressão semanal + sinais diários, "não-medido" como estado visível (nunca verde falso, com controle de cegueira), defesas re-medidas no banco vivo por função só do papel de serviço, vigia de validade de credencial (~14 dias antes de vencer), issue automática em vermelho alto, evolução só por código revisado.
- **10 lições de campo novas** (§8 e docs/05): `create or replace` preserva o ACL; anti-enumeração por resposta constante + balde por hash; ordem de deploy de migration que fecha superfície usada pelo front antigo; cerca SSRF com parser IPv6 real e resolvedor sempre presente; fail-open escondido no erro de leitura; filtro de data por faixa (painel ~85× mais barato); dimensionar pelo painel (CPU-ms/req é o número portável); laço fechado acha o teto, não o dia; token de capability atrás de borda com limite; uso único se prova sob corrida.

## 1.7.0 · 02/12/2026
Fontes consolidadas e auditadas:
- **`docs/fontes/`**: o registro completo (124 fontes, com tipo, data, afirmação sustentada e limitações, mais as seções de correções, não relocalizadas e afirmações sem fonte) e o CSV das 86 buscas (1.702 resultados, 1.567 títulos).
- Correções da reconferência aplicadas ao catálogo: A3 (282 de 444, no lugar do percentual derivado), C29 (99,77%/99,63% na AWS), B258 (forma exata dos 70,27% e 12,68%; Amft/Klivan), B214 (Ang et al., CSUR 2025), I267 (título correto: *When Push Comes to Shove*), E252 (ACSAC 2025; >90% aceitam os dois formatos), B257 (reclassificada como relato de usuário; fonte do rastreio = Mandrill via Piano).
- Afirmações que estavam sem fonte, resolvidas: A203 ganhou a fonte do termo (Simon Willison, 16/06/2025 — conferida); B211 e B215 rebaixadas a prática recomendada onde a fonte não alcança; G67 reescrito pela semântica da RFC 7489; N146 reescrito no que as fontes sustentam.
- README: seção "Base científica — e o que ela NÃO garante"; metodologia (07) reescrita com os números corrigidos do protocolo e a marcação de leitura parcial.

## 1.6.0 · 02/12/2026
Rodada de calibração (revisão externa), sem ponto novo:
- Modelo de evidência: prova heurística não vira ✅ sozinha; ponto com custo operacional é decisão do dono (benefício, custo, exceção, quem decidiu); fonte sustenta o risco, não a obrigação.
- B187: `sessionStorage` reescrito como trade-off (reduz persistência; não protege de XSS), nunca equivalente a `HttpOnly`.
- E254: a prova é "nenhum efeito sem a credencial própria", não "401 em tudo" (webhook, Basic e HMAC respondem diferente).
- I241/I242 marcados como heurística/triagem; C248 amarrado à versão real do PostgREST/pg_net.
- K265: escopo da Res. BCB 85/2021 explícito (obrigatória só para instituição autorizada) e link para a fonte oficial do BCB.
- Nova página docs/07-metodologia-das-fontes.md; a 06-referencias aponta para ela.
- F256: o trade-off da quarentena registrado (atrasa também a correção urgente).

## 1.5.1 · 02/12/2026
- Refinamento no G233: túneis de dev (ngrok, LocalXpose, cloudflared) esquecidos abertos contam como painel exposto.

## 1.5.0 · 02/12/2026
- **24 pontos novos (269), da pesquisa por tecnologia da stack** (artigos + normas + documentação oficial): B257–B261 (link com token × click tracking e scanners, recuperação de MFA, replay de TOTP, SERVIDOR OAuth próprio, KYC só do servidor), C246–C248 e C250 (teto da Data API, UPDATE/DELETE sem filtro, SSRF via RPC do banco, cofre de segredos ilegível), D262–D264 (carência e titularidade do saque, iframe do PSP e escopo PCI 6.4.3/11.6.1, QR Pix do servidor), E252–E254 (um content-type por endpoint, headers de identidade no proxy, rota sem auth da plataforma), F249, F255–F256 (segredo na fila do pg_net, permissões do runtime, quarentena de dependência), H268–H269 (denial-of-wallet, plano comercial), I266–I267 (service worker, Web Push), J251 (RLS performática), K265 (política de segurança cibernética, Res. BCB 85/2021).
- Tag nova `[PWA]`.
- Refinamentos: C31 (drift do EXECUTE para PUBLIC), E47 (rotação de segredo de webhook sem downtime), E55 (data para o enforce da CSP), F63 (só fonte imutável), G67 (data para o DMARC subir), H81 (prazos da Res. CD/ANPD 15/2024), N146 (dois analisadores), F186 (`loadEnv` com prefixo vazio), A201 (Realtime `private: true`), C29 (canal lateral de tempo em RLS).

## 1.4.0 · 02/12/2026
- **56 pontos novos (245), vindos de uma varredura da literatura acadêmica de 2020–2026** (86 buscas, 1.529 títulos; fontes citadas ponto a ponto): A190–A209 (host header poisoning, cache poisoning, smuggling, path traversal, prototype pollution, SSTI, desserialização, ReDoS, XXE, corrida em ação de uso único, DOM XSS/postMessage, realtime por canal, saída da IA não confiável, trifeta letal do agente, MCP tool poisoning, ID público como credencial, fórmula em CSV, HTML em e-mail, log injection, scraping), B210–B219 (pre-hijacking, revogação de sessões, link de reset, senha vazada, MFA sem atalho, SMS pumping, JWT, OAuth, recursos de auth desligados, aleatoriedade), C220 (flag no servidor), E221–E225 (debug, caminhos sensíveis, GraphQL, SRI, circuit breaker), F226–F231 (slopsquatting, lockfile/ignore-scripts, Actions endurecido, agente sem chave de produção, segredo em chat, container/IaC), G232–G235 (subdomain takeover, painéis, bucket privado, security.txt), H236–H237 (backup imutável, threat model), N238–N239 (DAST no CI, matriz de autorização), I240–I242 e J243–J245 (LCP, memória, HTTP/3, cold start, timeouts do Postgres, carga).
- Tag nova `[SELF]`: infraestrutura própria (VPS, Docker, proxy); nos gerenciados, é do provedor.
- Refinamentos: A3 (chave de IA), C29 (migration não liga RLS sozinha; `using (true)`), D38 (single-packet), Q165 (números de 2026).

## 1.3.0 · 02/12/2026
- **5 pontos novos (189), sobre o que fica exposto no navegador:** E185 source maps fora de produção, F186 prefixo público (`VITE_`, `NEXT_PUBLIC_`…) nunca em segredo, B187 token e dado pessoal em `localStorage`/`sessionStorage` (aceitável só com CSP, JWT curto e rotação), B188 cookie de sessão HttpOnly + Secure + SameSite, A189 toda rota privada testada em aba anônima.
- G183: dado de usuário logado nunca vai para cache compartilhado.

## 1.2.1 · 02/12/2026
- Pacote de pagamentos: os 7 critérios que mais se esquecem (reserva atômica antes do provedor, valor/moeda/referência/loja na confirmação, soma dos estornos parciais, cartão fora do backend, autenticação de webhook por provedor, erro do provedor no log, seeds).
- Modelo de evidência: documento que contradiz o vivo é achado; revisão só do repositório classifica em confirmado no código / documentado mas não provado / contraditório / não verificado.

## 1.2.0 · 02/12/2026
- **5 pontos novos (184):** C180 superfície exposta da API (schemas, views, GraphQL, funções de extensão como `net.http_post`), C181 claim editável pelo usuário nunca decide permissão, G182 borda não contornável (`*.vercel.app` e cia.), G183 cache não serve resposta privada, F184 2FA em toda conta de provedor e tokens revisados.
- C29: "RLS ligada" não é prova de isolamento; só a chamada com dois usuários fecha.
- Pacote novo de Cloudflare; pacote Supabase com superfície exposta, metadata e fontes oficiais; fontes oficiais de Supabase, Cloudflare e pagamentos nas referências.
- Lição de campo: três das quatro contas que controlavam a produção estavam sem 2FA.

## 1.1.0 · 02/12/2026
Revisão a partir de uma leitura crítica externa do 1.0.
- **Limite do produto explícito:** auditoria guiada com evidência; não é pentest, certificação, PCI nem parecer jurídico (README, SKILL, relatório).
- **§0 Segurança operacional:** escopo escrito, ambiente, lista do que é proibido em produção (carga, força bruta, scan ativo, pagamento real, apagar dado) e freio.
- **Modelo de evidência:** cada ponto sai com resultado (✅ ❌ ◐ ⏳ ❔ N/A), evidência, ambiente (código, local, staging, produção), tipo e **limites da prova**. Placar e modelo de relatório atualizados.
- **10 pontos novos (179):** D170–D176 (máquina de estados, eventos fora de ordem, estorno, reconciliação externa, provedor ambíguo, ação admin de alto impacto, escopo PCI) e A177–A179 (RAG entre clientes, ferramentas do agente, dado enviado ao provedor de IA).
- **Ajustes de texto:** A2 (o status sozinho não prova IDOR), B21 (limite da prova do hash), Q167 (trial com mínimo de dado pessoal), K/L como sinais para revisar.
- **Novos:** pacotes por cenário (pagamentos, app com IA, Supabase, SaaS multi-tenant), exemplo de relatório de um app fictício, mapa parcial para OWASP ASVS 5.0 e API Top 10 (2023), tabela de ferramentas abertas, duas lições de campo.
- **CI de consistência:** `scripts/verificar-catalogo.mjs` confere IDs contínuos, as duas formas do catálogo, a contagem anunciada, o método em dia e os links relativos.

## 1.0.0 · 02/12/2026
- Primeira versão pública: 169 pontos em 17 blocos (A–Q), o método (10 regras, fases 0–7, severidade), padrões técnicos, triagem do SonarQube, lições de campo e modelos (relatório, prompt de conserto, plano de incidentes LGPD/ANPD e registro de tratamento).
