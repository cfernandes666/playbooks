# Security/Hashicorp_Vault

Playbook de exemplo para o **HashiCorp Vault** (KV versão 2),
usando a collection `community.hashi_vault`.

| Playbook | Função |
|---|---|
| `create_folder_secret.yml` | Garante uma pasta e uma credencial de exemplo |

No KV v2 não existe objeto de pasta. A pasta é o prefixo do path.
Gravar `ansible-example/ansible-example-credential` no mount `secret`
faz a UI mostrar a pasta `secret/ansible-example/`.

A escrita usa `read_before_write: true`, o modo idempotente do módulo
`vault_kv2_write`. Se o secret não existe, ele é criado. Se o `data`
é igual ao que já está no Vault, a task fica `ok` e **não** gera versão
nova. Se usuário, senha ou descrição mudarem nas vars, a próxima execução
grava uma versão nova.

---

## Pré-requisitos

```bash
cd Security/Hashicorp_Vault/
ansible-galaxy collection install -r requirements.yml
pip install 'hvac>=1.2.1'
```

O `hvac` é a biblioteca que a collection exige (mínimo 1.2.1 a partir da
collection 5.0.0).

Mount **KV v2** já habilitado. O exemplo usa o mount `secret`.
O token precisa de `read` e `create`/`update` nesse path
(`read` entra no `read_before_write`).

---

## Autenticação

Token, o método padrão da collection.

### Opção 1 — arquivo de variáveis

```bash
cp vars/vault_auth.yml.example vars/vault_auth.yml
```

```yaml
vault_addr: "https://vault.exemplo.local:8200"
vault_token: "<VAULT_TOKEN>"
vault_namespace: ""
vault_ca_cert: ""
vault_validate_certs: true
```

> Não versionar `vars/vault_auth.yml` com o token real (já está no `.gitignore`).

### Opção 2 — variáveis de ambiente

```bash
export VAULT_ADDR='https://vault.exemplo.local:8200'
export VAULT_TOKEN='<VAULT_TOKEN>'
# opcionais
export VAULT_NAMESPACE=''
export VAULT_CACERT='/etc/pki/tls/certs/ca-bundle.crt'
export VAULT_SKIP_VERIFY='true'
```

`ANSIBLE_HASHI_VAULT_ADDR` e `ANSIBLE_HASHI_VAULT_TOKEN` também são lidas
e têm preferência sobre `VAULT_ADDR` e `VAULT_TOKEN`.

`VAULT_SKIP_VERIFY` só vale quando `vault_validate_certs` não está definido
no arquivo. Com `vault_validate_certs: true` no arquivo, o certificado é validado.

Se o token resolvido ficar vazio, a collection tenta o arquivo `~/.vault-token`.

---

## Configuração

`vars/example.yml`:

| Variável | Função |
|---|---|
| `vault_engine_mount_point` | Mount KV v2 já existente (`secret`) |
| `vault_folder` | Prefixo que aparece como pasta |
| `vault_secret_name` | Nome do secret dentro da pasta |
| `vault_secret_username` / `vault_secret_password` | Campos gravados no secret |
| `vault_secret_description` | Descrição gravada junto com a credencial |

O path final é `<mount>/<pasta>/<secret>`, sem incluir `data/` ou `metadata/`.
O módulo monta o caminho da API KV v2.

---

## Execução

```bash
cd Security/Hashicorp_Vault/
ansible-playbook create_folder_secret.yml
```

Senha só nesta execução:

```bash
ansible-playbook create_folder_secret.yml -e vault_secret_password='senha-inicial'
```

`--check` funciona com `read_before_write: true`: a collection compara o
secret e não grava. Sem esse parâmetro o check mode sempre marcaria `changed`.

O campo `data` do módulo é `no_log`. A saída não mostra usuário nem senha.

---

## Idempotência

1. `vault_kv2_write` lê o path antes de escrever.
2. Path ausente: cria o secret e, com ele, o prefixo da pasta. Task `changed`.
3. Path presente com o mesmo `username`, `password` e `description`: não escreve. Task `ok`.
4. Algum desses campos diferente: grava uma versão nova do secret. Task `changed`.

A comparação é do dicionário inteiro. Chaves extras que já existam nesse path
e não estejam no playbook são removidas nessa atualização, porque o KV v2
substitui o `data` da versão nova.
