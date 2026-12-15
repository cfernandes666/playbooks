# VM/Create_vm_vCenter

Playbook simples para **reservar um IP no NetBox** e **criar a VM no vCenter**
com esse IP. O hostname vem de `vm_hostnames`.

Collections oficiais:

| Collection | Uso |
|---|---|
| `netbox.netbox` | Consulta e reserva o IP |
| `vmware.vmware` | Clona o template, aplica hostname/IP e liga a VM |

Cada item de `vm_hostnames` é, ao mesmo tempo:

- o nome da VM no vCenter
- o `dns_name` do IP no NetBox
- o hostname configurado no guest

---

## Pré-requisitos

```bash
cd VM/Create_vm_vCenter/
ansible-galaxy collection install -r requirements.yml
pip install pynetbox 'pyVmomi>=8.0.3.0.1' vmware-vcenter
```

No NetBox, o prefixo de `netbox_prefix` já existe. O token precisa criar IP.

No vCenter, o template, o cluster, o datastore e as pastas já existem.
O template é Linux, com VMware Tools e Perl, e uma placa de rede.

---

## Autenticação

```bash
cp vars/netbox_auth.yml.example vars/netbox_auth.yml
cp vars/vcenter_auth.yml.example vars/vcenter_auth.yml
```

> Não versionar esses arquivos com token ou senha (já estão no `.gitignore`).

Variáveis de ambiente, se preferir não usar arquivo:

```bash
export NETBOX_URL='https://netbox.exemplo.local'
export NETBOX_TOKEN='<TOKEN>'
export VCENTER_HOSTNAME='vcenter.exemplo.local'
export VCENTER_USERNAME='administrator@vsphere.local'
export VCENTER_PASSWORD='<SENHA>'
```

---

## Configuração

`vars/vms.yml`:

| Variável | Função |
|---|---|
| `vm_hostnames` | Hostnames a criar |
| `netbox_prefix` | Prefixo de onde sai o próximo IP |
| `netbox_ip_status` | Status gravado no NetBox (`reserved`) |
| `vm_domain` / `vm_netmask` / `vm_gateway` | Rede do guest |
| `vm_dns_servers` | DNS do guest |
| `vcenter_template` / `vcenter_template_folder` | Template de origem |
| `vcenter_vm_folder` | Pasta da VM nova |

A máscara precisa corresponder ao prefixo. As pastas são caminhos absolutos,
sem barra no final: `/DC1/vm/ansible-example`.

---

## Execução

Só as variáveis, sem chamar NetBox nem vCenter:

```bash
cd VM/Create_vm_vCenter/
ansible-playbook create_vms.yml --tags validate
```

Reservar os IPs e criar as VMs:

```bash
ansible-playbook create_vms.yml
```

---

## Idempotência

1. Se o `dns_name` do hostname já tem um IP no NetBox, esse IP é reutilizado.
2. Se não tem, o próximo IP livre do prefixo é reservado com `state: new`.
3. Se a VM já existe na pasta, ela não é clonada de novo.
4. Hostname e IP estático só são aplicados quando a VM é criada nessa execução.
   A VM nova é ligada em seguida, para o customization do guest rodar.

Uma segunda execução, com os mesmos hostnames, deixa a reserva e a clonagem em `ok`.
