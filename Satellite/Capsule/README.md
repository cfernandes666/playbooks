# Satellite/Capsule

Playbook para **instalar um Capsule** no Red Hat Satellite, com a collection
oficial `redhat.satellite_operations`.

| Peça | Função |
|---|---|
| `capsule_certs_generate` | Gera o pacote de certificados no Satellite |
| `installer` | Roda `satellite-installer --scenario capsule` no host |

O host entra por variável. `capsule_hostname` é o FQDN do certificado e do
registro. `capsule_ip` é o endereço de SSH e a linha publicada no `/etc/hosts`
dos dois lados, para o instalador não depender de DNS.

Não há passo manual de copiar a saída do `capsule-certs-generate`. A role
oficial gera o tar. As chaves OAuth saem de `/etc/foreman/settings.yaml` no
Satellite e entram no installer.

---

## Pré-requisitos

```bash
cd Satellite/Capsule/
ansible-galaxy collection install -r requirements.yml
cp vars/satellite_auth.yml.example vars/satellite_auth.yml
```

`redhat.satellite_operations` não está no Galaxy público. Instale pelo
Automation Hub ou pelo RPM `ansible-collection-redhat-satellite_operations`
do repositório do Satellite.

No Satellite:

- manifest importado, com o RHEL do Capsule e os repositórios do Capsule sincronizados
- activation key que entrega esses repositórios
- SSH com `become` até o Satellite e até o IP do Capsule

O host do Capsule é RHEL, com `subscription-manager`, `firewalld` e `chronyd`.
O playbook não faz `dnf upgrade` do sistema inteiro.

---

## O que informar

`vars/capsule.yml`, ou `-e` na execução:

| Variável | Função |
|---|---|
| `capsule_hostname` | FQDN do Capsule |
| `capsule_ip` | IP de SSH e do `/etc/hosts` |

`vars/satellite.yml` é o Satellite de destino: hostname, organização,
localização, activation key, versão e repositórios. `satellite_ip` fica vazio
quando o DNS do Capsule já resolve o Satellite.

```bash
export SATELLITE_USERNAME='admin'
export SATELLITE_PASSWORD='<SENHA>'
```

O arquivo de autenticação ganha do ambiente. `-e` vale sobre os dois.

---

## Execução

Só as variáveis, sem SSH e sem API:

```bash
cd Satellite/Capsule/
ansible-playbook install_capsule.yml -i inventory/hosts.yml --tags validate
```

Instalar:

```bash
ansible-playbook install_capsule.yml -i inventory/hosts.yml
```

Outro host, sem editar o arquivo:

```bash
ansible-playbook install_capsule.yml -i inventory/hosts.yml \
  -e capsule_hostname=capsule2.exemplo.local \
  -e capsule_ip=192.0.2.21
```

---

## O que o playbook faz

1. Confere organização e localização na API e entra no Capsule pelo IP.
2. Grava hostname e `/etc/hosts`, abre as portas do guia de instalação e sobe o `chronyd`.
3. Registra o host com a activation key, se ele ainda não aponta para este Satellite.
4. Deixa habilitados só BaseOS, AppStream, `satellite-capsule` e `satellite-maintenance`.
5. Instala o pacote `satellite-capsule`.
6. Gera o certificado no Satellite e copia o tar para `/root/<fqdn>-certs.tar` no Capsule.
7. Roda o installer com o tar, a URL do Satellite, os trusted hosts e o OAuth.
8. Associa o Capsule à organização e à localização e atualiza as features.

`capsule_registration_insecure: true` faz o curl inicial do registro não validar
a CA. Um Capsule novo ainda não tem essa CA. O script de registro instala a CA
em seguida.

---

## Idempotência

1. Host já registrado neste Satellite não gera outro comando de registro.
2. Registrado em outro servidor, a execução falha. `capsule_force_register: true` registra de novo.
3. O tar de certificados é reaproveitado se já existe no Satellite. Apague o arquivo lá para gerar outro.
4. Se `https://<fqdn>:9090/features` responde, o installer não roda de novo. `capsule_force_install: true` força.
5. Organização e localização só são gravadas quando ainda não estão no Capsule.

O tar no Capsule fica no disco. O upgrade do Capsule precisa dele.
