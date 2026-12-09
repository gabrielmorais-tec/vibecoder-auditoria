# Padrões técnicos de referência

> Parte do [Pente-fino Vibecoder](../README.md). Texto-fonte: [`skill/pente-fino/SKILL.md`](../skill/pente-fino/SKILL.md).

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
