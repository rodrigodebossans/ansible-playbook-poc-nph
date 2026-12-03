# Playbook de hardening do NPH (AAP)

Playbook compatível com o contrato do NPH descrito em
[docs/hardening_results.md](../../docs/hardening_results.md) e
[docs/hardening_automated_process.md](../../docs/hardening_automated_process.md).

| Arquivo                      | Conteúdo                                                                 |
| ---------------------------- | ------------------------------------------------------------------------ |
| `hardening.yml`              | Playbook do Job Template (3 plays)                                       |
| `tasks/evaluate_control.yml` | Auditoria, correção opcional e nova auditoria de um controle num Ativo   |
| `vars/control_catalog.yml`   | Checagens por `external_reference_id` do controle no CCB                 |
| `vars/defaults.yml`          | Padrões (`nph_remediate`, retentativas, credencial)                      |

Só usa `ansible.builtin`: roda no Execution Environment padrão do AAP, sem coleções extras.

## Fluxo

1. **localhost**: confere `nph_process_id`, `nph_assets` e `nph_controls` recebidos do NPH e cria
   o inventário do Job com `add_host`, um host por Ativo (`nph_asset_<id>`, `ansible_host` = IP ou
   hostname). O inventário do Job Template não é usado: só os Ativos escolhidos no NPH são tocados.
2. **nph_targets**: para cada id em `nph_assets[].control_ids`, procura o controle em
   `nph_controls` e a checagem em `vars/control_catalog.yml` pelo `external_reference_id`.
   Auditoria com saída 0 = `COMPLIANT`, 1 = `NON_COMPLIANT`. Com `nph_remediate: true`, um
   `NON_COMPLIANT` roda a correção e é auditado de novo.
3. **localhost**: envia os resultados para `POST /v1/hardening/ansible-results` em lotes (até 500
   Ativos e 2000 resultados), com `X-NPH-Results-Secret`. Repete em falha de rede, 409 e 5xx. Se
   algum lote não for gravado, o Job falha.

O que fica **pendente** no NPH (não é enviado, porque o NPH só aceita `COMPLIANT`/`NON_COMPLIANT`):

- controle sem checagem no catálogo (`NOT_IMPLEMENTED`);
- checagem que terminou com outro código de saída (`CHECK_ERROR`);
- Ativo inalcançável.

A saída do Job lista cada um desses casos.

## Configuração no AAP

### 1. Projeto

Suba esta pasta para um repositório Git que o AAP alcance (a raiz do repositório pode ser a própria
pasta) e crie um **Project** apontando para ele.

### 2. Tipo de credencial "NPH Hardening Results"

*Automation Execution → Infrastructure → Credential Types → Create*.

Input configuration:

```yaml
fields:
  - id: nph_results_url
    type: string
    label: URL base do NPH (sem /v1), ex. https://nph.lab.local
  - id: nph_results_secret
    type: string
    label: HARDENING_RESULTS_SECRET
    secret: true
  - id: nph_skip_tls_verify
    type: boolean
    label: Não validar o certificado do NPH (só laboratório)
required:
  - nph_results_url
  - nph_results_secret
```

Injector configuration:

```yaml
env:
  NPH_RESULTS_URL: '{{ nph_results_url }}'
  NPH_RESULTS_SECRET: '{{ nph_results_secret }}'
  NPH_SKIP_TLS_VERIFY: '{{ nph_skip_tls_verify }}'
```

Crie uma credencial desse tipo. A URL é a mesma base usada no Notification Template do webhook.
O segredo é o mesmo valor de `HARDENING_RESULTS_SECRET` no `.env` do NPH (mínimo 32 caracteres,
diferente de `AAP_WEBHOOK_SECRET`; gere com `openssl rand -hex 32`). O segredo fica só na
credencial: ele nunca passa por `extra_vars` e o envio usa `no_log`.

### 3. Credencial de máquina

Uma credencial **Machine** com usuário e chave SSH válidos nos Ativos e escalonamento por `sudo`.
Use um usuário **não root**: a correção do controle `CIS-5.2.4` desliga o login root por SSH.

### 4. Job Template

| Campo                         | Valor                                                                    |
| ----------------------------- | ------------------------------------------------------------------------ |
| Inventory                     | Qualquer um (ex.: um inventário vazio "NPH - Dinâmico")                  |
| Project / Playbook            | O projeto do passo 1 / `hardening.yml`                                   |
| Credentials                   | A Machine do passo 3 e a "NPH Hardening Results" do passo 2              |
| Variables                     | `nph_remediate: false` (só auditoria) ou `true` (audita e corrige)       |
| Variables → Prompt on launch  | **Habilitado** (sem isso o AAP descarta `nph_assets` e `nph_controls`)  |
| Notifications                 | O webhook do NPH em Start, Success e Failure (já configurado)            |

Dê ao usuário técnico `nph-integration` o papel **Execute** nesse template, para ele aparecer em
`GET /v1/hardening/job-templates`.

O nó de execução precisa alcançar os Ativos por SSH (IP ou hostname cadastrado no NPH) e o NPH por
HTTP(S).

### 5. NPH

`HARDENING_RESULTS_SECRET` no `.env` e o app reiniciado. Sem ele, a rota responde 401 para tudo.

## Teste ponta a ponta

1. No NPH, crie um processo Automatizado com o novo template, uma baseline do seed
   (`SEED · Linux servidor — genérica`), Ativos com IP alcançável pelo AAP e os controles.
2. Dispare (`POST /v1/hardening/automated-processes/:id/launch`).
3. No AAP, a saída do Job mostra o escopo recebido, o resultado por Ativo e o que o NPH gravou
   (`created`, `updated`, `unchanged`, `rejected`).
4. No NPH, `GET /v1/hardening/processes/:id/results` traz as contagens, e
   `GET /v1/hardening/processes/:id/assets/:assetId/results` os resultados por controle, com a
   saída da auditoria como evidência.

Relançar pelo AAP ("Relaunch") gera outro Job, e o NPH recusa esses resultados com 409
`HARDENING_RESULT_JOB_MISMATCH`: hoje é um Job por processo.

## Teste das checagens sem o NPH

```bash
ansible-playbook -i inventario.ini hardening.yml -e @extra_vars.json -e nph_post_results=false
```

Aqui `extra_vars.json` tem o formato que o NPH envia (exemplo em `docs/hardening_results.md`).
`nph_post_results=false` audita e imprime sem chamar o NPH.

## Novo controle

Acrescente uma entrada em `vars/control_catalog.yml` com a chave igual ao `external_reference_id`
do controle no CCB, um script `audit` (saída 0 ou 1, imprimindo o que encontrou) e, se fizer
sentido, `remediate`. Não use `{{` nem `{%` nos scripts.
