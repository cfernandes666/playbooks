# Security/Beyondtrust

Playbook de exemplo para o **BeyondTrust Secrets Safe** (Password Safe),
usando a collection oficial `beyondtrust.secrets_safe`.

| Playbook | Função |
|---|---|
| `create_folder_secret.yml` | Garante uma pasta e uma credencial de exemplo |

A collection só publica módulos de **criação** (`folders_create`, `secrets_create`).
Eles não são idempotentes sozinhos: uma segunda chamada devolve erro de nome
duplicado (HTTP 400 na pasta, HTTP 409 no secret). O playbook consulta o estado
antes e só cria o que falta.

---

## Pré-requisitos

A collection declara Python 3.12+ e um ansible-core suportado por ela
(`meta/runtime.yml` e `requirements.txt` da collection). O passo do `pip`
instala o `ansible-core` pinado pela BeyondTrust e o `beyondtrust-bips-library`.
Faça isso num virtualenv, para não trocar o Ansible do sistema.

```bash
cd Security/Beyondtrust/
ansible-galaxy collection install -r requirements.yml
pip install -r ~/.ansible/collections/ansible_collections/beyondtrust/secrets_safe/requirements.txt
```

O caminho da collection muda se `COLLECTIONS_PATH` não for o padrão.

Cliente OAuth do Password Safe com permissão de leitura e criação em
Secrets Safe (pastas e secrets). A pasta pai já precisa existir.

---

## Autenticação

OAuth client credentials, como nos exemplos da collection.

### Opção 1 — arquivo de variáveis

```bash
cp vars/bt_auth.yml.example vars/bt_auth.yml
```

```yaml
bt_api_url: "https://passwordsafe.exemplo.local/BeyondTrust/api/public/v3"
bt_client_id: "<CLIENT_ID_OAUTH>"
bt_client_secret: "<CLIENT_SECRET_OAUTH>"
bt_verify_ca: true
```

`bt_verify_ca` aceita `true`, `false` ou o caminho de um CA bundle.

> Não versionar `vars/bt_auth.yml` com o segredo real (já está no `.gitignore`).

### Opção 2 — variáveis de ambiente

```bash
export PASSWORD_SAFE_API_URL='https://passwordsafe.exemplo.local/BeyondTrust/api/public/v3'
export PASSWORD_SAFE_CLIENT_ID='<CLIENT_ID_OAUTH>'
export PASSWORD_SAFE_CLIENT_SECRET='<CLIENT_SECRET_OAUTH>'
export PASSWORD_SAFE_VERIFY_CA='true'   # opcional
```

---

## Configuração

Edite `vars/example.yml` antes da primeira execução.

| Variável | Função |
|---|---|
| `bt_parent_folder` | Nome da pasta pai **já existente**. Substitua `PASTA_PAI`. |
| `bt_folder_name` | Pasta de exemplo criada sob o pai (`ansible-example`) |
| `bt_secret_title` | Título da credencial de exemplo |
| `bt_secret_username` / `bt_secret_password` | Usuário e senha gravados só na criação |
| `bt_api_version` | `3.1` (recomendado pela collection). Aceita `3.0`–`3.3` |
| `bt_secret_owners` | Dono do secret. Na API 3.1+ é `user_id`; na 3.0 é `owner_id` |
| `bt_secret_folder_path` | Caminho da pasta para o lookup. Vazio monta a cadeia pelo `ParentId` |

`folders_create` recebe o **nome** da pasta pai, não o GUID, e usa a primeira
pasta com esse nome. O playbook exige que o pai apareça uma única vez em
`folders_list` e que `bt_folder_name` também seja único.

A listagem de pastas segue o limite padrão da API (1000). Se o pai existir
e não vier na lista, a validação falha em vez de criar no lugar errado.

Owners na API 3.0:

```yaml
bt_api_version: "3.0"
bt_secret_owners:
  - owner_id: 12
```

---

## Execução

```bash
cd Security/Beyondtrust/
ansible-playbook create_folder_secret.yml
```

Senha só nesta execução, sem gravar no arquivo:

```bash
ansible-playbook create_folder_secret.yml -e bt_secret_password='senha-da-primeira-criacao'
```

Não use `--check`. Os módulos de criação não implementam check mode.

Não use `-vv` ou mais. A collection avisa que o Ansible escreve os argumentos
do lookup na saída, inclusive `client_secret` e o valor do secret.

O log da collection fica em `beyondtrust-ansible.log` nesta pasta
(`bt_log_level: WARNING`). O arquivo está no `.gitignore`.

---

## Idempotência

1. `folders_list` lista as pastas. `folders_create` só roda se
   `bt_folder_name` ainda não existe sob o pai. A task fica `changed`
   nessa criação e `skipped` na seguinte.
2. `secrets_safe_lookup` lê o secret pelo caminho `pasta/titulo`.
   Se a API responder que ele não existe, a mensagem contém
   `Secret was not found` e o playbook segue para `secrets_create`.
   Essa falha do lookup aparece no output e é tratada no `rescue`;
   na primeira execução isso é esperado.
3. Se o lookup não achar o secret, mas o título já existir na pasta,
   o POST devolve HTTP 409. O playbook trata 409 como "já existe"
   (`ok`, sem `changed`), para um `FolderPath` diferente do caminho
   montado não quebrar a reexecução.
4. Se o caminho automático não for o `FolderPath` da API, defina
   `bt_secret_folder_path` (sem o título). Aí a segunda execução
   encontra o secret no lookup e nem chama o POST.

Objetos que já existem **não são atualizados**. Descrição, senha e owners
permanecem como estavam. Para trocar a senha é preciso outro fluxo
(a collection 1.3.3 não tem módulo de update).

O valor do secret não entra no `debug`. A consulta só testa se o lookup
retornou conteúdo. A task de criação marca `password` como `no_log`.
