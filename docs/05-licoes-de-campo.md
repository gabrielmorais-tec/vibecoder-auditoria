# Lições de campo

> Parte do [Pente-fino Vibecoder](../README.md). Texto-fonte: [`skill/pente-fino/SKILL.md`](../skill/pente-fino/SKILL.md).

Casos que aconteceram de verdade num produto em produção (anonimizados). Cada um virou um ponto do catálogo ou uma regra do método.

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
