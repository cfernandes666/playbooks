# role

Exemplo de **role** e playbook para **registrar uma VM no Red Hat Satellite**
pelo global registration.

| Item | Função |
|---|---|
| `roles/register_satellite_vm` | Role que registra a VM |
| `register_vm.yml` | Playbook de exemplo que aplica a role no grupo `vms` |

A collection é a `theforeman.foreman`, upstream da `redhat.satellite`.
Os módulos são os mesmos e falam com o Red Hat Satellite. O módulo
`registration_command` pede à API o comando de registro. A role executa
esse comando na VM. O host group e a activation key já existem no Satellite.
A VM entra na organização e na localização informadas, com o nome que
`hostname -f` devolver.

---

## Pré-requisitos

```bash
cd role/
ansible-galaxy collection install -r requirements.yml
pip install requests
```

No controlador, o usuário do playbook alcança a API do Satellite e tem a
permissão **Register hosts**.

Na VM:

- SSH e `become` (root)
- `curl`
- `hostname -f` devolve um FQDN
- saída HTTPS para o Satellite na porta 443

`subscription-manager` não precisa estar instalado antes. O comando de
registro instala o que faltar. Se a VM já tiver `/etc/pki/consumer/cert.pem`,
a role trata esse certificado como registro existente.

---

## Autenticação

```bash
cp vars/satellite_auth.yml.example vars/satellite_auth.yml
```

> Não versionar `vars/satellite_auth.yml` com senha (já está no `.gitignore`).

Variáveis de ambiente, se preferir não usar arquivo:

```bash
export SATELLITE_SERVER_URL='https://satellite.exemplo.local'
export SATELLITE_USERNAME='admin'
export SATELLITE_PASSWORD='<SENHA>'
export SATELLITE_VALIDATE_CERTS='true'
```

Se o arquivo e o ambiente definirem a mesma variável, vale o arquivo.
`-e` vale sobre os dois.

---

## Inventário

```bash
cp inventory/hosts.yml.example inventory/hosts.yml
```

O grupo `vms` é o alvo do playbook. O nome no inventário é o alvo de SSH.
O nome cadastrado no Satellite é o FQDN da própria VM.

---

## Configuração

`vars/vms.yml` sobrescreve os defaults da role:

| Variável | Função |
|---|---|
| `satellite_organization` | Organização do registro |
| `satellite_location` | Localização do registro |
| `satellite_hostgroup` | Host group da VM |
| `satellite_activation_keys` | Activation keys do subscription-manager |
| `satellite_insecure` | `true` usa curl sem validar o certificado da VM |
| `satellite_force` | `true` registra de novo e manda `--force` |
| `satellite_update_packages` | `true` atualiza pacotes durante o registro |
| `satellite_setup_insights` | Habilita o Insights no registro |
| `satellite_setup_remote_execution` | Habilita remote execution no registro |
| `satellite_jwt_expiration` | Validade do token do comando, em horas |
| `satellite_no_log` | `true` esconde o comando no output. Ele carrega um token |

`satellite_insecure: false` exige que a VM confie na CA do Satellite.
`satellite_update_packages` fica `false` para o exemplo não atualizar a VM
inteira no meio do registro.

---

## Execução

Só as variáveis, sem SSH na VM e sem chamar a API:

```bash
cd role/
ansible-playbook register_vm.yml -i inventory/hosts.yml --tags validate
```

Registrar:

```bash
ansible-playbook register_vm.yml -i inventory/hosts.yml
```

Para ver o que seria feito, sem gerar o comando nem registrar:

```bash
ansible-playbook register_vm.yml -i inventory/hosts.yml --check
```

---

## Idempotência

1. Se `/etc/pki/consumer/cert.pem` existe e o `hostname` do RHSM é este Satellite, o comando de registro não roda.
2. Se o RHSM aponta para outro servidor, a role falha. `satellite_force: true` registra de novo.
3. Se não há certificado, a role gera o comando e executa na VM.
4. Em seguida confere `subscription-manager identity` e exige exatamente um host com esse FQDN na organização.

Uma segunda execução, com a mesma VM e `satellite_force: false`, deixa a geração e a execução do comando em `skipped`.

Host group e activation key são aplicados no registro. Uma VM que já estava neste Satellite não é movida de host group.
