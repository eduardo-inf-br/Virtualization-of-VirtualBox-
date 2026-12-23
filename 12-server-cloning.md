# Capítulo 12 — Clonagem de servidor virtual

**Data de elaboração:** 2026-12-04  
**Plataforma:** Oracle VM VirtualBox em host Windows 10/11, arquitetura x86_64  
**VM de origem:** `LAMP-SRV01`  
**Sistema principal deste procedimento:** AlmaLinux 9  
**Usuário administrativo no guest:** `adminlab` (com `sudo`)  
**Domínio de laboratório:** `wp.exemplo.test`

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos e limites](#2-conceitos-e-limites)
3. [Requisitos](#3-requisitos)
4. [Planejamento](#4-planejamento)
5. [Procedimento operacional](#5-procedimento-operacional)
6. [Segurança e integração](#6-segurança-e-integração)
7. [Validação e logs](#7-validação-e-logs)
8. [Administração, manutenção, backup e restauração](#8-administração-manutenção-backup-e-restauração)
9. [Troubleshooting](#9-troubleshooting)
10. [Checklist](#10-checklist)
11. [Referências](#11-referências)

## 1. Identificação, objetivo e resultado

Este capítulo descreve como produzir uma cópia operacional de um servidor Linux no VirtualBox, por interface gráfica ou por `VBoxManage`, e como evitar que a cópia concorra com a origem por nome, endereço IP, MAC ou identidade de sistema. O procedimento cobre clone completo e clone vinculado, além da relação dessas opções com snapshots.

Ao concluir, haverá uma VM independente chamada `LAMP-SRV02`, criada a partir de `LAMP-SRV01`, registrada no VirtualBox e preparada para iniciar isolada. A clonagem de disco preserva os dados e as configurações de software da origem; não configura automaticamente o novo hostname, IP, chaves SSH do servidor ou estado de provisionamento da distribuição.

## 2. Conceitos e limites

### 2.1 Clone completo, clone vinculado e snapshot

Um **clone completo** copia os discos dependentes e cria uma VM que pode operar sem a VM de origem. É a escolha recomendada para uma cópia resiliente, transferência para outro host ou uso duradouro. Consome espaço adicional aproximadamente proporcional aos discos copiados.

Um **clone vinculado** cria discos diferenciais dependentes de um disco-base/ponto de snapshot da origem. É mais rápido e econômico em espaço para laboratórios descartáveis, mas depende da disponibilidade e integridade da cadeia-base. Não remova, mova ou altere a VM/discos-base enquanto o clone vinculado precisar deles. Faça cópia independente antes de promover esse clone a ativo importante.

Um **snapshot** registra um ponto recuperável da mesma VM e sua cadeia de discos; não é uma VM nova nem substitui backup. Restaurá-lo pode descartar alterações posteriores. Clonar a partir de um snapshot seleciona o estado-base da cópia, enquanto snapshot e clone têm objetivos distintos. A documentação do VirtualBox descreve as opções e os efeitos na árvore de snapshots [1] [2].

### 2.2 Identificadores que não devem ser confundidos

- **UUID da VM e UUIDs de hardware do VirtualBox:** identificam objetos virtuais. O VirtualBox atribui identificadores novos normalmente; evite opções de preservação em clones simultâneos.
- **MAC:** identifica cada interface virtual na camada Ethernet. Para duas VMs na mesma rede, cada uma precisa de MAC único. A opção padrão da interface gráfica gera novos MACs; no CLI não use `KeepAllMACs` nem `KeepNATMACs` para o clone concorrente.
- **Hostname e IP:** são configuração do guest e precisam ser exclusivos quando origem e clone coexistem.
- **`/etc/machine-id`:** identificador local persistente do systemd. Imagens clonadas para máquinas distintas devem receber IDs distintos; o arquivo vazio permite que systemd gere o ID no boot [4].
- **Chaves de host SSH:** identificam o servidor perante clientes. Clonar as chaves privadas faz com que ambos pareçam ser o mesmo host SSH e pode provocar alertas de chave alterada.

A clonagem não detecta todos os conflitos externos. DNS, DHCP/reservas, monitoramento, certificados, sistemas de inventário, agentes de backup e aplicações podem guardar identidade própria.

### 2.3 Compatibilidade do sistema operacional

**Linha principal: AlmaLinux 9.** Os exemplos dentro do guest usam exclusivamente ferramentas da família RHEL 9: `dnf`, `NetworkManager`/`nmcli`, `hostnamectl`, `firewalld` e serviços como `httpd`. AlmaLinux 9 em x86_64 é a base de laboratório atual deste procedimento. A página de ciclo de vida consultada lista suporte de segurança até 31-05-2032 e suporte ativo até 31-05-2027; releases menores saem de suporte quando uma nova menor é publicada. Confirme a política e a ISO vigentes na data de implantação [5].

**CentOS Linux 7 — somente histórico.** O CentOS Linux 7 encerrou o ciclo de vida em 30-06-2024. Pode-se clonar uma VM antiga para laboratório isolado, preservando o sistema tal como está, mas não se recomenda expô-la nem tratá-la como linha suportada. Este capítulo não fornece comandos de configuração CentOS 7: não misture ferramentas legadas com o procedimento AlmaLinux 9. Planeje migração para sistema mantido [6].

**Cloud-init e rede:** não se presume que `cloud-init` esteja instalado, habilitado ou seja a autoridade da configuração da VM. Inspecione sua presença e configuração antes de editar rede. Em imagens gerenciadas por cloud-init, uma configuração gerada pode ser sobrescrita no boot; siga o mecanismo do provedor/imagem em vez de aplicar cegamente `nmcli` [7]. AlmaLinux instalado manualmente em VirtualBox normalmente pode usar NetworkManager sem cloud-init.

## 3. Requisitos

### 3.1 Host e VirtualBox

- Host Windows 10/11 x64 com Oracle VirtualBox instalado e funcionamento de virtualização de hardware habilitado.
- Espaço livre no volume de destino suficiente para o clone completo, crescimento de snapshots/deltas e margem operacional. Para clone vinculado, espaço para os deltas e a cadeia original permanecer disponível.
- A mesma instalação/versão compatível do VirtualBox para executar `VBoxManage`; a sintaxe pode variar entre versões. Confirme a versão local antes de executar [1].
- A VM de origem deve estar **desligada**, não em estado salvo ou em execução. Para clonagem operacional consistente, prefira desligamento normal do guest.

No PowerShell do Windows, sem elevação administrativa, consulte:

```powershell
$VBox = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBox --version
& $VBox list vms
```

A primeira variável localiza o executável instalado no caminho padrão. Se a instalação estiver em outro diretório, ajuste `$VBox` para o caminho real. O resultado deve mostrar a versão do VirtualBox e as VMs registradas.

### 3.2 Guest Linux

A VM deve inicializar e permitir login administrativo por console ou SSH. Para alterar hostname, identidade e perfil de rede no AlmaLinux, use `adminlab` com `sudo`. Antes de alterar IP, conheça a topologia VirtualBox e o perfil NetworkManager ativo.

## 4. Planejamento

### 4.1 Desenho e endereçamento

Exemplo de laboratório Bridge em uma LAN que tenha gateway `192.168.10.1` e máscara `/24`:

| Elemento | Valor ilustrativo | Regra |
|---|---|---|
| Origem | `LAMP-SRV01`, `192.168.10.100` | permanece ligada apenas quando necessário |
| Clone | `LAMP-SRV02`, `192.168.10.101` | endereço deve estar reservado/livre e na mesma sub-rede |
| Gateway | `192.168.10.1` | substitua pelos dados reais da rede |
| DNS | DNS autorizado da rede | use o DNS definido na rede/laboratório |
| Hostname de aplicação | `wp.exemplo.test` | placeholder; ajuste DNS/arquivo hosts para o destino escolhido |

O IP `192.168.10.101` é apenas exemplo e não é garantido como livre. Verifique DHCP, reservas e inventário antes de usá-lo. Em NAT padrão, o guest não recebe necessariamente endereço diretamente acessível a partir do host; use encaminhamento de portas ou Host-Only para administração host-guest. Bridge conecta a VM à rede física e exige autorização e política de endereçamento adequadas. Evite dois servidores ativos com o mesmo IP.

### 4.2 Localização e portas

Exemplo de diretório no Windows: `D:\VirtualBox\LAMP-SRV02`. Substitua por um volume existente com espaço suficiente. As portas de serviço da VM não são alteradas pela clonagem: SSH TCP/22; HTTP TCP/80; HTTPS TCP/443; Webmin, se instalado, TCP/10000. Em laboratório, exponha somente o necessário e limite portas administrativas à rede de gestão.

## 5. Procedimento operacional

### 5.1 Inventário, consistência e desligamento da origem

1. Registre versão, nome e caminho de armazenamento no VirtualBox Manager. Faça inventário de IP, interface, hostname, serviços e integração externa. Confirme que dispõe de backup recuperável dos dados críticos.
2. No AlmaLinux da origem, como `adminlab`, registre identidade e estado de rede:

```bash
hostnamectl
ip -brief address
ip route
nmcli connection show --active
cat /etc/machine-id
```

Esses comandos não alteram o sistema. Guarde a saída de forma protegida para comparação; `machine-id` é identificador sensível e não deve ser publicado.
3. Pare aplicações de forma controlada se houver gravações ou bancos de dados ativos. Para WordPress/LAMP, utilize as rotinas administrativas da aplicação; se necessário, pare serviços após avaliar o impacto. No AlmaLinux, com `sudo`:

```bash
sudo systemctl stop httpd
sudo systemctl stop mariadb
```

Os comandos param Apache e MariaDB se estiverem instalados e ativos; serviço de banco pode ter outro nome se o produto instalado for MySQL. Não execute a segunda linha sem confirmar o nome do serviço. Se o clone for apenas teste e a aplicação estiver inativa, o desligamento normal da VM ainda assegura consistência do sistema de arquivos. Confirme estado:

```bash
sudo systemctl is-active httpd
sudo systemctl is-active mariadb
```

`inactive` é esperado após parada. Reative os serviços na origem depois que o clone estiver concluído, se foram parados.
4. Desligue o guest normalmente:

```bash
sudo systemctl poweroff
```

Este comando encerra o Linux; não o execute numa sessão remota sem planejar a reconexão. Aguarde no VirtualBox Manager que o estado seja **Desligada (Powered Off)**. Não use estado salvo para este procedimento.

### 5.2 Snapshot opcional como ponto de clonagem

Snapshot é opcional para clone completo da condição atual. Para um clone vinculado, o VirtualBox requer ponto de snapshot. No Manager, selecione `LAMP-SRV01` → **Snapshots** → **Take**. Nomeie, por exemplo, `base-clone-2026-12-04`; descreva o estado da aplicação, atualizações e motivo. Faça-o com VM desligada para um ponto estável. Snapshot consome espaço e não é backup independente.

### 5.3 Clonagem pela interface gráfica

1. No VirtualBox Manager, confirme que `LAMP-SRV01` está desligada. Selecione a VM e escolha **Machine > Clone** (ou menu de contexto **Clone**).
2. Defina **Name** como `LAMP-SRV02` e **Path** como `D:\VirtualBox\LAMP-SRV02` ou diretório disponível.
3. Em política de MAC, escolha **Generate New MAC Addresses For All Network Adapters**. Não preserve os MACs se as VMs puderem coexistir.
4. Não marque **Keep Hardware UUIDs** nem **Keep Disk Names** sem uma necessidade de compatibilidade específica. Evite UUID repetido.
5. Em tipo, selecione **Full Clone** para cópia independente. Selecione **Linked Clone** somente para laboratório com dependência deliberada da origem; o assistente precisa de snapshot/ponto apropriado. Para clone completo, em árvore de snapshots escolha **Current Machine State** para copiar apenas estado atual, ou **Everything** se também precisar da árvore histórica. A cópia integral de snapshots exige espaço adicional.
6. Revise nome, caminho, tipo e estado selecionado e clique **Finish**. Aguarde a conclusão sem interromper o processo.
7. Confirme que `LAMP-SRV02` aparece registrada e desligada. Ainda **não** ligue a clone na mesma rede da origem até separar identidade/IP, seguindo a seção 5.5.

A nomenclatura de menus pode mudar entre versões. O fluxo descrito corresponde ao assistente do VirtualBox 7.1 consultado; confirme a documentação correspondente à versão instalada [2].

### 5.4 Clonagem com VBoxManage no Windows

Abra PowerShell no host como usuário que administra a instalação do VirtualBox. Não é necessário elevar privilégios se a VM e diretórios forem acessíveis. Garanta que a VM esteja desligada. Exemplo de **clone completo** apenas do estado atual, sem copiar snapshots:

```powershell
$VBox = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBox showvminfo "LAMP-SRV01" --machinereadable
& $VBox clonevm "LAMP-SRV01" --name "LAMP-SRV02" --basefolder "D:\VirtualBox" --mode machine --register
```

`showvminfo` permite conferir estado, adaptadores e armazenamento; deve mostrar VM desligada. `clonevm` cria e registra o clone sob o diretório base, com configuração/discos próprios. `--mode machine` seleciona estado atual sem árvore de snapshots. Não passe `--options=link`: sem essa opção o clone é completo. O padrão gera novos MACs e novos UUIDs de hardware; a sintaxe e opções são documentadas pela Oracle [1].

Para **clone vinculado**, crie/identifique primeiro snapshot na GUI, depois use o nome exato do snapshot:

```powershell
& $VBox clonevm "LAMP-SRV01" --name "LAMP-SRV02-LAB" --basefolder "D:\VirtualBox" --snapshot "base-clone-2026-12-04" --options link --register
```

`--options link` pede clone ligado a snapshot; sem snapshot apropriado a operação falha. O clone depende dos discos-base da origem. Não use esta opção para uma cópia independente. O nome da VM e do snapshot deve corresponder exatamente ao registrado. A operação deve terminar com código de saída zero e exibir a nova VM em `list vms`.

Para copiar estado atual **e todas as snapshots** em clone completo, troque `--mode machine` por `--mode all`, sem `--options link`:

```powershell
& $VBox clonevm "LAMP-SRV01" --name "LAMP-SRV02-HIST" --basefolder "D:\VirtualBox" --mode all --register
```

Isso pode aumentar muito o espaço e duração. Use somente quando a árvore histórica for necessária. Não combine opções de preservação de MAC/UUID com clones que coexistirão.

Valide registro e estado pelo PowerShell:

```powershell
& $VBox list vms
& $VBox showvminfo "LAMP-SRV02" --machinereadable
```

**Atenção:** confirme que `D:\VirtualBox` existe e é o local de destino pretendido antes de executar. O VirtualBox cria a pasta da VM conforme necessário, mas não substitua caminho do host por caminho Linux do guest.

### 5.5 Preparação segura da identidade da clone (AlmaLinux 9)

Mantenha a clone desconectada da rede durante a primeira inicialização, ou conecte-a somente a uma rede Host-Only isolada. Pelo Manager, abra **Settings > Network** da `LAMP-SRV02` e desmarque **Enable Network Adapter** temporariamente ou selecione **Host-only Adapter** previamente configurado. Não altere o adaptador da origem.

Inicie a clone pelo console VirtualBox e entre como `adminlab`. Confirme a distribuição antes de executar comandos:

```bash
cat /etc/os-release
rpm -q almalinux-release
```

O resultado deve identificar AlmaLinux 9. Se for outra distribuição, não aplique o bloco de configuração AlmaLinux sem adaptação validada.

#### 5.5.1 Hostname

Como `adminlab`, defina um nome único:

```bash
sudo hostnamectl set-hostname LAMP-SRV02
hostnamectl --static
```

O primeiro comando persiste o hostname via systemd; o segundo deve retornar `LAMP-SRV02`. Para sistemas que exigem registro local explícito, edite `/etc/hosts` sem apagar entradas existentes. Exemplo de linha a acrescentar com `sudo vi /etc/hosts`:

```text
192.168.10.101  LAMP-SRV02.wp.exemplo.test LAMP-SRV02
```

Não use essa linha se o IP final ainda não foi definido. Evite mapear o IP antigo da origem ao novo nome. Revise também configuração de aplicação, certificados e DNS, se armazenarem o hostname anterior.

#### 5.5.2 Machine-id

Verifique primeiro:

```bash
cat /etc/machine-id
readlink -f /var/lib/dbus/machine-id
```

Em uma clone destinada a ser outra máquina, esvazie o ID para o systemd gerar outro no próximo boot. Como `adminlab` com `sudo`:

```bash
sudo cp -a /etc/machine-id /root/machine-id.clone-backup
sudo truncate -s 0 /etc/machine-id
```

`truncate` remove o conteúdo do identificador no guest clone. Não faça isso na origem, nem em clone que precisa representar exatamente o mesmo sistema, e não copie `/root/machine-id.clone-backup` de volta para deixar dois hosts com a mesma identidade. O procedimento é coerente com a semântica de primeiro boot do systemd para arquivo vazio [4]. Reinicie depois das demais mudanças; systemd estabelece e grava um ID válido. Em AlmaLinux 9, `/var/lib/dbus/machine-id` pode apontar para `/etc/machine-id`; não apague cegamente esse caminho. Verifique após reiniciar:

```bash
cat /etc/machine-id
```

Deve haver um identificador hexadecimal de 32 caracteres, diferente da origem. Trate-o como dado confidencial.

#### 5.5.3 Chaves de host SSH

O clone copiou as chaves de host existentes. Para não reutilizar a identidade SSH da origem, **somente na clone**, remova as chaves privadas/públicas de host e gere novas:

```bash
sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo systemctl restart sshd
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

O `rm` é destrutivo: confira console, hostname e VM antes de executar. `ssh-keygen -A` gera chaves ausentes usando os tipos suportados pela política/versão OpenSSH instalada. Se o serviço estiver desabilitado ou política criptográfica excluir um tipo, valide os arquivos existentes e logs; não crie chaves com algoritmos fracos para contornar política. Reiniciar `sshd` não altera a chave de usuário nem credenciais. Clientes Windows que conectem à clone verão uma chave nova; confirme a impressão digital por canal confiável antes de aceitar e remova/atualize a entrada antiga de `known_hosts` para o endereço usado. Nunca distribua chaves privadas.

#### 5.5.4 Investigar cloud-init e autoridade da rede

Antes de configurar IP, como `adminlab`:

```bash
rpm -q cloud-init
systemctl is-enabled cloud-init 2>/dev/null || true
systemctl is-active cloud-init 2>/dev/null || true
sudo grep -RniE 'network:|config:|datasource:' /etc/cloud/cloud.cfg /etc/cloud/cloud.cfg.d 2>/dev/null
nmcli connection show
nmcli device status
```

`rpm -q` informa se o pacote existe; erros de busca por arquivos inexistentes não provam que cloud-init está ativo. Se estiver instalado e habilitado, determine a origem da configuração e se a imagem o usa para hostname/rede/SSH. Não desabilite nem limpe estado de cloud-init genericamente: isso pode invalidar provisionamento no próximo boot. Em imagem local sem cloud-init ativo, continue pelo perfil NetworkManager abaixo. A documentação do cloud-init explica que a rede pode ser gerada por configuração de datasource e backend [7].

#### 5.5.5 Endereço IP no NetworkManager (AlmaLinux 9)

A forma mais segura para evitar colisão é deixar DHCP e atribuir uma reserva no servidor DHCP. Se for necessário IP estático, confirme primeiro que `192.168.10.101/24` está reservado para a clone, que o gateway é realmente `192.168.10.1`, e obtenha DNS da rede. Identifique o perfil ativo; não adivinhe o nome da interface:

```bash
nmcli connection show --active
ip -brief address
ip route
```

Exemplo: supondo que o perfil ativo seja `Wired connection 1` e o IP/gateway ilustrativos estejam autorizados. Execute no console da clone, como `adminlab` com `sudo`:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.10.101/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "1.1.1.1 8.8.8.8" \
  ipv4.dns-search "wp.exemplo.test"
sudo nmcli connection up "Wired connection 1"
```

Substitua o nome pelo perfil verdadeiro. Esses comandos gravam configuração persistente pelo NetworkManager; `connection up` pode interromper SSH, por isso use console local nesta etapa. `wp.exemplo.test` é placeholder, não domínio público. Não configure DNS search se não fizer sentido na rede. Se o perfil DHCP for apropriado, mantenha-o e configure reserva DHCP, em vez de forçar IP estático.

Valide imediatamente:

```bash
nmcli connection show --active
ip -brief address
ip route
getent hosts wp.exemplo.test
```

O IP deve ser único e a rota deve indicar o gateway correto. `getent` só resolve se DNS/hosts estiverem preparados. A ausência de resposta de ping não prova falha, pois ICMP pode estar filtrado. A configuração de IP fixo é objeto de capítulo próprio; este exemplo limita-se a endereçar a identidade de clone.

Quando IP e hostname estiverem diferenciados, desligue a clone se ainda estiver desconectada, retorne ao Manager e habilite o adaptador correto (NAT, Bridge ou Host-Only) sem alterar o MAC recém-gerado. Ligue a origem e clone juntas apenas depois de verificar exclusividade de endereços e identidade.

### 5.6 Particularidades de CentOS Linux 7 legado

CentOS Linux 7 está fora de suporte desde 30-06-2024 [6]. Não use `dnf`, `nmcli` ou caminhos de unidade/serviço documentados para AlmaLinux 9 sem confirmar que o componente existe na instalação legada; a configuração de rede típica pode usar scripts `network-scripts`, que não é o método deste capítulo. Limite clone antiga a rede isolada, preserve-a para fins históricos e migre aplicações/dados para sistema suportado. Não interprete uma clonagem bem-sucedida como atualização ou correção de vulnerabilidades.

## 6. Segurança e integração

- Clone de servidor LAMP duplica conteúdo web, usuários, dados, configuração, segredos de aplicação, credenciais de banco e certificados privados. Trate os discos e snapshots como cópias sensíveis; limite acesso ao diretório do VirtualBox no Windows e proteja backups.
- Nunca exponha SSH, Webmin, banco de dados ou credenciais à Internet para facilitar clonagem. Mantenha o Webmin restrito à rede administrativa e banco acessível apenas às aplicações autorizadas. Use SFTP em vez de FTP sem criptografia.
- Se a clone não for produção, desative ou restrinja integrações que possam enviar e-mail, cobrar, publicar conteúdo, sincronizar arquivos, executar jobs ou atualizar DNS. Em WordPress, revise URL/base, webhooks e plugins antes de conectá-la à rede produtiva.
- Gere credenciais próprias para sistemas externos quando a clone se tornar ambiente separado; revogue tokens/certificados duplicados conforme política. Rotacione segredos copiados quando necessário. Não inclua segredos reais em comandos, scripts de provisionamento ou documentação.
- Um MAC exclusivo não resolve duplicidade de IP, hostname, `machine-id`, chaves SSH, certificado ou identidade na aplicação. Verifique cada camada antes da conexão compartilhada.
- Use clone vinculado apenas onde a dependência do disco-base e a disponibilidade da origem forem aceitáveis. Para produção, prefira cópia completa e estratégia de backup testada.

Fluxo recomendado:

```text
LAMP-SRV01 desligada → clone completa LAMP-SRV02 → primeira inicialização isolada
 → novo hostname / machine-id / host keys / rede exclusiva → validações locais
 → conectar à rede controlada → testes de integração
```

## 7. Validação e logs

### 7.1 Validar no host Windows

No PowerShell:

```powershell
$VBox = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBox list vms
& $VBox showvminfo "LAMP-SRV01" --machinereadable
& $VBox showvminfo "LAMP-SRV02" --machinereadable
```

As duas VMs devem estar registradas e apresentar UUIDs distintos. `macaddress1` deve diferir em adaptadores equivalentes. Se o clone for vinculado, confirme conscientemente a dependência da origem. Veja logs pelo Manager em **Show Log** ou no diretório da VM, normalmente `<pasta da VM>\\\Logs\VBox.log`; o caminho exibido em **Machine > Show in Explorer** é a referência efetiva.

### 7.2 Validar no guest e na rede

Na origem e na clone, execute como `adminlab`:

```bash
hostnamectl --static
ip -brief address
ip route
cat /etc/machine-id
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
nmcli connection show --active
```

Hostname, IP e `machine-id` precisam ser distintos; a impressão digital SSH da clone deve diferir da origem. MAC pode ser inspecionado na GUI do VirtualBox ou no host por `showvminfo`. Testes entre host e clone dependem do modo de rede e firewall. No AlmaLinux, confira serviços sem abrir portas adicionais:

```bash
sudo systemctl --no-pager --full status sshd
sudo systemctl --no-pager --full status httpd
sudo systemctl --no-pager --full status mariadb
sudo firewall-cmd --state
sudo journalctl -b -p warning --no-pager
```

Serviços não instalados ou não previstos podem retornar unidade inexistente; isso não é evidência de falha de clonagem. Para verificar HTTP local, se Apache estiver instalado e ativo:

```bash
curl -I --max-time 5 http://127.0.0.1/
```

Resposta HTTP apropriada (por exemplo `200`, `301` ou `403` conforme aplicação) demonstra resposta local; depois teste da máquina cliente à porta esperada conforme política de firewall. Não abra portas no firewall indiscriminadamente.

Logs Linux relacionados:

```bash
sudo journalctl -b --no-pager
sudo journalctl -u NetworkManager -b --no-pager
sudo journalctl -u sshd -b --no-pager
sudo journalctl -u httpd -b --no-pager
```

No AlmaLinux, logs de Apache podem estar em `/var/log/httpd/`; aplicação e banco têm logs próprios conforme configuração instalada. `journalctl` é a fonte para unidades systemd. Critério de aprovação: clone inicia sem erro; identificadores esperados são exclusivos; rede é endereçada sem colisão; acesso SSH apresenta fingerprint prevista; serviços necessários funcionam apenas nas interfaces/portas planejadas.

## 8. Administração, manutenção, backup e restauração

- **Inicialização e parada:** use Start/Close no Manager e escolha desligamento ACPI/normal. No guest, `sudo systemctl poweroff` desliga; `sudo systemctl reboot` reinicia. Evite **Power Off** forçado, exceto quando o guest estiver travado e após aceitar risco de corrupção.
- **Snapshot:** use como ponto de retorno de laboratório antes de alteração arriscada; documente conteúdo e data. Não mantenha cadeias extensas sem acompanhar consumo e desempenho. Exclusão de snapshot pode demorar e usar espaço temporário.
- **Backup de VM:** para cópia restaurável, desligue a VM e faça backup consistente de toda a pasta da VM (configuração e discos), mantendo a estrutura e permissões. Clone vinculado exige preservar também a cadeia-base e arquivos relacionados; por isso, não é cópia independente. Para produção, complemente com backup consistente de aplicação/banco e cópia em destino separado.
- **Restauração:** teste primeiro em cópia isolada. Registre/reabra a VM pelo Manager ou use **Machine > Add** para arquivo `.vbox` da cópia; não registre simultaneamente uma segunda cópia com identidade duplicada em rede. Se recuperação for feita a partir de backup, confirme integridade e espaço, restaure diretório completo, registre a VM restaurada e corrija hostname/IP/identidades antes de conectá-la junto à origem.
- **Mudança de IP ou perfil:** no AlmaLinux 9, use `nmcli connection show` e `nmcli connection modify` sobre o perfil NetworkManager correto; não edite arquivos legados de outra geração. Se cloud-init for autoridade da rede, altere a fonte de provisionamento documentada.
- **Auditoria:** mantenha inventário de UUID da VM, MAC, IP, hostname, tipo de clone, ponto de snapshot e dependências. Não publique `machine-id`, chaves privadas, tokens ou dados de clientes.

## 9. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| `clonevm` falha informando VM inacessível/em uso | VM em execução, salva, sessão ou mídia bloqueada | `showvminfo` no host e estado exibido no Manager | Desligue normalmente o guest; aguarde `Powered Off`; feche janelas/sessões que mantenham estado e tente novamente. Não descarte estado salvo sem entender o impacto. |
| Clone vinculado não é criado | Snapshot inexistente/nome divergente ou origem inadequada | Confira árvore Snapshots no Manager e nomes exatos; consulte erro do VBoxManage | Crie snapshot estável e use `--snapshot "nome exato" --options link`; confirme versão e sintaxe no manual local. |
| Falta de espaço ou operação de clone interrompida | Volume de destino sem espaço ou crescimento de deltas | Verifique espaço livre no Windows e mensagens/log `VBox.log` | Libere/adicione volume com espaço antes de repetir; não apague manualmente discos/deltas da pasta. Clone completo requer espaço para discos copiados. |
| VirtualBox relata UUID de mídia/VM duplicado | Arquivos copiados manualmente ou UUIDs preservados | `list vms`, `showvminfo` e Virtual Media Manager | Prefira a operação Clone do VirtualBox e UUIDs novos. Não altere UUID de disco à mão nem remova mídia ainda anexada; preserve cópia antes de reparar registro. |
| Origem e clone perdem conectividade ou DHCP alterna | IP duplicado, MAC preservado ou reserva ligada ao MAC antigo | Compare `ip -brief address`, `ip route`, MAC em `showvminfo`/GUI e leases/reservas DHCP | Desconecte clone, atribua MAC novo e IP/reserva exclusivo; verifique rede e DHCP antes de reconectar ambas. |
| Acesso SSH alerta “REMOTE HOST IDENTIFICATION HAS CHANGED” | Clone copiou host keys da origem ou endereço mudou de dono | Compare fingerprint apresentada com a obtida por console confiável | Regenere host keys na clone com `ssh-keygen -A`; confirme fingerprint fora de banda. Remova a entrada antiga de `known_hosts` somente após validar identidade. |
| NetworkManager não ativa perfil após mudar IP | Nome de perfil incorreto, endereço/gateway fora da rede ou SSH interrompido | Console local: `nmcli connection show`, `nmcli device status`, `journalctl -u NetworkManager -b` | Corrija o nome do perfil e parâmetros com `nmcli`; reative do console. Confira máscara, gateway e ausência de IP duplicado. |
| IP/hostname volta após reinício | cloud-init ou ferramenta de provisionamento reescreve configuração | `rpm -q cloud-init`, `systemctl status cloud-init`, revisão de `/etc/cloud/` e logs | Identifique datasource/autoridade e ajuste sua configuração documentada. Não desabilite cloud-init nem apague estado às cegas. |
| Serviço web/banco não inicia após clone | inconsistência de dados, configuração específica do host, serviço não instalado ou segredo inválido | `systemctl status`, `journalctl -u httpd -b`, `journalctl -u mariadb -b` | Corrija configuração da aplicação e identidade; valide arquivos e permissões. Não copie arquivos de banco em execução como substituto de backup consistente. |
| Clone vinculada falha quando origem/disco-base é movido | Dependência da cadeia-base quebrada | Erro de mídia inacessível; confira caminhos e snapshots no Manager | Restaure a estrutura de origem/cadeia ou recupere de backup completo. Para independência, faça clone completo antes de remover/mover a base. |

## 10. Checklist

- [x] Registrei versão do VirtualBox, VM de origem, rede e estado atual.
- [x] Confirmei backup e espaço suficiente no destino.
- [x] Desliguei `LAMP-SRV01` normalmente antes de clonar.
- [x] Escolhi conscientemente clone completo ou clone vinculado e, no último, registrei a dependência da base/snapshot.
- [x] Criei `LAMP-SRV02` com UUIDs e MAC novos.
- [x] Iniciei a clone isolada e confirmei que a distribuição é AlmaLinux 9 antes de usar comandos AlmaLinux.
- [x] Ajustei hostname e endereço sem duplicar origem ou DHCP.
- [x] Regerei `machine-id` e chaves de host SSH somente na clone e validei a diferença.
- [x] Verifiquei se cloud-init/provisionamento controla rede ou identidade, sem presumir sua presença.
- [x] Revisei DNS, firewall, `httpd`, banco, WordPress, Webmin e integrações antes da conexão compartilhada.
- [x] Testei inicialização, rotas, conectividade e serviços; consultei logs do host e do guest.
- [x] Documentei UUID, MAC, hostname, IP, tipo de clone, snapshot e backup.
- [x] Mantive CentOS Linux 7 isolado como sistema histórico, sem tratá-lo como suportado.

## 11. Referências

Referências consultadas em 2026-12-04. Versões do VirtualBox e ciclos de suporte podem mudar; confirme o manual e as páginas oficiais antes de executar em produção.

- https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/vboxmanage.html "Oracle VM VirtualBox 7.1 User Guide — VBoxManage clonevm"
- https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/Introduction.html "Oracle VM VirtualBox 7.1 User Guide — Cloning a Virtual Machine and Snapshots"
- https://www.virtualbox.org/wiki/Downloads "Oracle VM VirtualBox — Downloads e versões"
- https://www.freedesktop.org/software/systemd/man/latest/machine-id.html "systemd — machine-id"
- https://wiki.almalinux.org/release-notes/ "AlmaLinux Wiki — Release Notes e ciclo de suporte"
- https://www.centos.org/centos-linux/ "CentOS Project — CentOS Linux e datas de fim de vida"
- https://docs.cloud-init.io/en/latest/reference/network-config.html "cloud-init — Network Configuration"

------------------------------------------------------------------------

**`Informática para Internet`**

O suporte fornecido por corporações permite-nos o desenvolvimento e implementação de programas, projetos e recursos para Eduardo.Inf.Br. Através dessas parcerias é possível que empreendedores e proprietários de pequenas empresas, recebam ampla variedade de conteúdos e ferramentas por meio de sistemas e suporte. "[Eduardo.Inf.Br](https://informatizar.netlify.app/)".

---

<img 
    align="left" 
    alt="HTML"
    title="HTML" 
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" 
/>
<img 
    align="left" 
    alt="CSS" 
    title="CSS"
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" 
/>
<img 
    align="left" 
    alt="JavaScript" 
    title="JavaScript"
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" 
/>
<img 
    align="left" 
    alt="Bootstrap"
    title="Bootstrap" 
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bootstrap/bootstrap-original.svg" 
/>
<img 
    align="left" 
    alt="Git" 
    title="Git"
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" 
/>
