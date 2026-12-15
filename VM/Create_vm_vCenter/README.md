# VM/Create_vm_vCenter

Playbook para garantir **várias VMs** no vCenter a partir de uma lista,
usando a collection `community.vmware`.

| Playbook | Função |
|---|---|
| `create_vms.yml` | Cria ou reconcilia as VMs de `vars/vms.yml` e confere o resultado |

`vars/vms.yml` é o estado desejado. A execução percorre essa lista.
VM que já existe na pasta não é clonada de novo. CPU, memória, anotação,
rede e discos de dados são ajustados para bater com o item.
No fim, cada VM da lista é lida no vCenter e comparada com o item.

VM retirada da lista **permanece** no vCenter. Este playbook não apaga VM
e rejeita `state: absent`.

---

## Pré-requisitos

```bash
cd VM/Create_vm_vCenter/
ansible-galaxy collection install -r requirements.yml
pip install 'pyVmomi>=8.0.3.0.1' vmware-vcenter 'vcf-sdk>=9.0.0.0'
```

`community.vmware` 7.x exige ansible-core >= 2.21. A instalação também traz
a collection `vmware.vmware`. As bibliotecas acima são as exigidas por essas
collections.

No vCenter:

- template de VM já existente (`vcenter_template`)
- cluster **ou** host ESXi de destino
- datastore
- port group
- pasta de VM já criada

O caminho da pasta inclui o datacenter e não leva barra no final:

```text
/DC1/vm/ansible-example
```

A barra no final faz o módulo não achar a VM na segunda execução e tentar
criá-la de novo.

Conta com permissão para criar VM, alocar datastore, atribuir rede e
ler a configuração da VM.

---

## Autenticação

### Opção 1 — arquivo de variáveis

```bash
cp vars/vcenter_auth.yml.example vars/vcenter_auth.yml
```

```yaml
vcenter_hostname: "vcenter.exemplo.local"
vcenter_username: "administrator@vsphere.local"
vcenter_password: "<SENHA_DO_VCENTER>"
vcenter_validate_certs: true
vcenter_port: 443
```

> Não versionar `vars/vcenter_auth.yml` com a senha real (já está no `.gitignore`).

### Opção 2 — variáveis de ambiente

```bash
export VCENTER_HOSTNAME='vcenter.exemplo.local'
export VCENTER_USERNAME='administrator@vsphere.local'
export VCENTER_PASSWORD='<SENHA_DO_VCENTER>'
export VCENTER_VALIDATE_CERTS='true'   # opcional
export VCENTER_PORT='443'              # opcional
```

`VMWARE_HOST`, `VMWARE_USER`, `VMWARE_PASSWORD`, `VMWARE_VALIDATE_CERTS`
e `VMWARE_PORT` também são lidas, se as variáveis `VCENTER_*` não estiverem definidas.

---

## Configuração

`vars/vms.yml` tem o destino comum e a lista `vcenter_vms`.

| Variável | Função |
|---|---|
| `vcenter_datacenter` | Datacenter de destino |
| `vcenter_cluster` / `vcenter_esxi_hostname` | Um dos dois. Os dois juntos são rejeitados |
| `vcenter_folder` | Pasta absoluta da VM (`/DC/vm/...`), sem barra no final |
| `vcenter_datastore` | Datastore das VMs novas |
| `vcenter_template` | Template usado só quando a VM ainda não existe |
| `vcenter_network` | Port group padrão |
| `vcenter_vm_state` | `present`, `poweredon` ou `poweredoff` |

`present` garante a configuração e **não mexe na energia**.
`poweredon` e `poweredoff` garantem a energia numa task separada da clonagem.

Cada item de `vcenter_vms` precisa de `name`, `memory_mb` e `num_cpus`.
O resto herda a tabela acima. `memory_mb` é múltiplo de 4.
`num_cpus` é múltiplo de `num_cpu_cores_per_socket` (padrão 1).

O exemplo cria três VMs na mesma pasta:

| VM | CPU | Memória | Energia |
|---|---|---|---|
| `ansible-example-web-01` | 2 | 2048 MB | a da lista (`present`) |
| `ansible-example-web-02` | 2 | 2048 MB | a da lista (`present`) |
| `ansible-example-app-01` | 4 (2 núcleos por socket) | 4096 MB | `poweredoff` |

### Customization e disco extra

`customize: true` define o hostname (e o IP, se `ip`, `netmask` e `gateway`
estiverem preenchidos) **somente na criação**. A execução seguinte não
refaz o customization do guest.

`data_disks` acrescenta disco. A unidade 0 em geral já é o disco do template.
Na controladora SCSI a unidade 7 é reservada. O playbook não diminui disco.

---

## Execução

Só a lista, sem conectar no vCenter:

```bash
cd VM/Create_vm_vCenter/
ansible-playbook create_vms.yml --tags validate
```

Criar ou reconciliar e, em seguida, conferir no vCenter:

```bash
ansible-playbook create_vms.yml
```

`--check` consulta o vCenter e mostra o que mudaria. Não cria VM nova.
A conferência final, no check mode, cobre só as VMs que já existiam.

Alterar CPU ou memória de uma VM ligada exige hot-add no hardware da VM,
ou a VM desligada. Com `state: present` o playbook não desliga a VM
para aplicar essa mudança.

---

## Validação

Antes do vCenter, o playbook recusa a lista quando:

- a lista está vazia ou tem `name` repetido
- falta `name`, `memory_mb` ou `num_cpus`, ou o tamanho não fecha
- o estado não é `present`, `poweredon` ou `poweredoff`
- a pasta não é `/DATACENTER/vm/...` ou termina com `/`
- `cluster` e `esxi_hostname` estão os dois vazios ou os dois preenchidos
- o IP está sem `customize`, `netmask` ou `gateway`
- o disco de dados está sem tamanho, tipo ou unidade, ou repete `unit_number`

Depois da garantia, cada item é lido com `vmware_guest_info` e comparado
com a lista: nome, CPU, núcleos por socket, memória, pasta, datastore,
rede, anotação e, se o estado for `poweredon` ou `poweredoff`, a energia.
`present` não cobra energia.

---

## Idempotência

1. A lista é validada e os padrões do arquivo são aplicados em cada item.
2. As pastas da lista são lidas. Nome que já está na pasta não recebe `template`.
3. VM ausente é clonada do template com `state: present` (não liga nesta task).
4. VM presente tem CPU, memória, anotação, rede e `data_disks` reconciliados.
   Datastore, cluster e template não são reenviados, para não disparar migração.
5. Customization de guest só entra na criação.
6. `poweredon` ou `poweredoff` roda numa task só de energia.
7. A leitura final falha se algum item da lista não bater com o vCenter.

A segunda execução, com a mesma lista e as VMs já iguais, deixa as tasks
de VM em `ok`.
