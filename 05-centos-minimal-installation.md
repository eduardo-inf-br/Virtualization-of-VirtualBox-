# Capítulo 05 — Instalação de CentOS Minimal numa VM

**Data de elaboração:** 2026-12-04  
**Ambiente-alvo:** VirtualBox em Windows 10/11, host x86_64; servidor virtual `LAMP-SRV01`; sistema operacional principal deste procedimento: AlmaLinux 9 x86_64.  
**Escopo:** obtenção/verificação da ISO, planejamento e criação da VM, instalação minimal, acesso SSH, rede inicial, fuso/NTP, atualização, ferramentas básicas e validação. A implantação LAMP, Webmin, aplicações, IP estático, clonagem e transferência de arquivos pertencem a capítulos posteriores.

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos e compatibilidade](#2-conceitos-e-compatibilidade)
3. [Requisitos e planejamento](#3-requisitos-e-planejamento)
4. [Procedimento operacional: AlmaLinux 9](#4-procedimento-operacional-almalinux-9)
5. [Procedimento histórico isolado: CentOS Linux 7.9](#5-procedimento-histórico-isolado-centos-linux-79)
6. [Segurança e integração](#6-segurança-e-integração)
7. [Validação, testes e logs](#7-validação-testes-e-logs)
8. [Administração, manutenção e recuperação](#8-administração-manutenção-e-recuperação)
9. [Troubleshooting](#9-troubleshooting)
10. [Checklist de conclusão](#10-checklist-de-conclusão)
11. [Referências](#11-referências)

## 1. Identificação, objetivo e resultado

Este capítulo instala uma VM Linux sem ambiente gráfico, administrável pelo console do VirtualBox ou por SSH. CentOS Linux 7.9 é tratado apenas como registro histórico: está fora de suporte desde 30 de junho de 2024. O procedimento principal e reproduzível usa AlmaLinux 9, compatível com a família RHEL e em suporte de segurança na data de elaboração. Não se deve instalar CentOS 7 para um serviço novo nem considerar AlmaLinux 9 equivalente a CentOS Linux 7 em política de suporte. [1] [2]

Ao final, a VM `LAMP-SRV01` terá AlmaLinux 9 x86_64 Minimal, hostname `LAMP-SRV01`, disco VDI, uma interface de rede inicialmente em DHCP, usuário administrativo `adminlab` com sudo, servidor SSH ativo, relógio sincronizado por chrony, sistema atualizado e ferramentas básicas. O endereço no modo NAT padrão do VirtualBox tende a estar na rede privada gerenciada pelo hipervisor; não será fixado neste capítulo.

## 2. Conceitos e compatibilidade

### 2.1 Minimal e Anaconda

A imagem minimal instala um conjunto reduzido de pacotes, sem desktop gráfico. O instalador Anaconda permite escolher disco, particionamento automático ou manual, rede/hostname, fuso horário, senha root e usuário. O modo minimal reduz consumo e superfície instalada; ferramentas que não fazem parte da seleção poderão ser adicionadas depois por DNF. A documentação do AlmaLinux distingue imagens `boot`, `minimal` e `dvd`; a ISO minimal é autocontida para instalação offline, enquanto boot depende de repositório de rede. [3]

### 2.2 CentOS Linux 7.9: somente histórico

CentOS Linux 7.9.2009 encerrou manutenção em 30-06-2024. Os conteúdos remanescentes foram arquivados no Vault, que não é um repositório com correções de segurança contínuas. Uma VM CentOS 7 somente deve ser mantida para reprodução de legado, em rede isolada/Host-Only, com snapshot e dados não sensíveis. Não use-a como servidor Internet-facing. [1]

Não há migração automática de uma VM CentOS 7 para AlmaLinux 9 neste procedimento. São gerações distintas: CentOS 7 usa ferramentas/configurações históricas como `yum` e pode depender de componentes de rede legados; AlmaLinux 9 usa `dnf`, `NetworkManager`/`nmcli`, `firewalld` e `chronyd`. As instruções executáveis deste capítulo destinam-se ao AlmaLinux 9. A seção histórica limita-se a identificar a ISO arquivada e a forma correta de verificar seu checksum antes de executar uma instalação experimental isolada.

### 2.3 NAT, Bridge e Host-Only

| Modo VirtualBox | Comportamento | Uso recomendado neste capítulo |
|---|---|---|
| NAT | A VM inicia conexões para fora; por padrão não recebe conexões diretas de outros computadores. O VirtualBox oferece encaminhamento de porta para publicar portas selecionadas. | Opção inicial mais restritiva para atualizar a VM e praticar SSH pelo host com port forwarding. |
| Bridge/Placa em modo Bridge | A VM participa da rede física como um equipamento distinto e recebe endereço daquela rede, se houver DHCP. Pode ficar acessível por outros equipamentos da LAN conforme firewall e política da rede. | Apenas quando for necessário acesso LAN e se a rede permitir; conferir política Wi-Fi/cabeada e DHCP antes de habilitar. |
| Host-Only | Rede privada entre host e VMs, sem acesso externo por si só. | Laboratório isolado; não fornece Internet sem configuração adicional de roteamento. |

O modo Bridge é útil para hospedar serviços acessíveis na LAN; NAT é conveniente para saída à Internet e reduz exposição de entrada por padrão. Para NAT, o endereço usual do primeiro adaptador é atribuído pelo DHCP VirtualBox, frequentemente na faixa `10.0.2.0/24`, mas deve ser consultado no guest, não presumido. O endereço `192.168.10.100` usado como exemplo em outros capítulos não será imposto aqui: só pode ser utilizado se essa sub-rede, gateway e endereço estiverem realmente disponíveis e reservados na rede do laboratório. [4]

## 3. Requisitos e planejamento

### 3.1 Hardware e software

- Host Windows 10/11 x86_64, VirtualBox instalado e virtualização por hardware habilitada no firmware UEFI/BIOS. A versão do VirtualBox e os requisitos do host mudam; obtenha o pacote vigente na página oficial e consulte o manual correspondente. Na consulta desta elaboração, a página oficial apresentava a série 7.2.22; o número não deve ser fixado em instalações futuras. [5]
- CPU host com virtualização Intel VT-x ou AMD-V disponível; atribuir 2 vCPUs à VM em um host com recursos suficientes. Evitar atribuir todos os núcleos do host.
- RAM do host suficiente para Windows e VM. Alocar 4 GiB à VM para esta instalação minimal; não exceder a memória física utilizável pelo host.
- Pelo menos 40 GiB livres no volume onde serão armazenados os arquivos da VM. Criar disco VDI dinamicamente alocado com capacidade virtual de 40 GiB. O arquivo cresce conforme os dados, mas não é automaticamente reduzido ao apagar arquivos do guest.
- ISO oficial AlmaLinux 9 para arquitetura x86_64, acesso à Internet durante atualização e espaço adicional no host para ISO, snapshots e backups.

### 3.2 Convenções desta VM

| Item | Valor planejado |
|---|---|
| Nome no VirtualBox | `LAMP-SRV01` |
| Hostname Linux | `LAMP-SRV01` (FQDN de laboratório: `lamp-srv01.exemplo.test`) |
| Sistema | AlmaLinux 9 x86_64 Minimal |
| CPU / RAM | 2 vCPU / 4 GiB |
| Disco | VDI dinâmico, 40 GiB |
| Controladora | SATA AHCI para disco; ISO conectada temporariamente à unidade óptica virtual |
| Rede inicial | Adaptador 1 NAT, cabo conectado, IPv4 DHCP |
| Usuário administrativo | `adminlab`, administrador via grupo sudo criado pelo instalador |
| SSH | TCP/22 dentro do guest; NAT exige encaminhamento se o host precisar iniciar SSH |
| Aplicação futura | `wp.exemplo.test` é placeholder de capítulos posteriores; não é configurado aqui |
| Fuso | `America/Sao_Paulo` |

Estrutura padrão do VirtualBox no host (o local efetivo pode variar conforme Preferências): pasta da VM definida no VirtualBox Manager; dentro dela, configuração `.vbox`, disco `.vdi` e, se criados, arquivos de snapshot. Guardar a ISO separadamente, por exemplo em `C:\Users\<usuario>\Downloads\AlmaLinux\`. Não armazenar imagens de VM em diretório sincronizado automaticamente sem avaliar bloqueios, consumo e retenção.

Fluxo de administração: Windows/VirtualBox Manager → console da VM ou SSH → AlmaLinux/NetworkManager/sshd. Portas da VM neste estágio: TCP 22 (SSH, somente conforme necessidade), UDP/TCP 123 de saída para sincronização de horário conforme a rede/NTP; não habilitar serviços LAMP ainda.

## 4. Procedimento operacional: AlmaLinux 9

### 4.1 Obter a ISO oficial e validar SHA-256

1. No Windows, abra [Get AlmaLinux OS](https://almalinux.org/get-almalinux/) e selecione explicitamente **AlmaLinux OS 9**, arquitetura **x86_64**, e imagem **Minimal**. Use o download oficial/mirror indicado pela página, junto com o arquivo `CHECKSUM`. A página é dinâmica: selecione a versão 9 minor atualmente suportada; na data de elaboração, 9.9 era a minor corrente listada. As versões minor antigas deixam de ser mantidas quando sai uma nova, portanto não reutilize uma ISO antiga sem motivo. [2] [3]
2. Salve ambos os arquivos na pasta `C:\Users\<usuario>\Downloads\AlmaLinux\`. Não renomeie a ISO antes da verificação, pois o CHECKSUM identifica o nome oficial.
3. Abra PowerShell como usuário normal e calcule o hash. Substitua `<usuario>` pelo perfil real do Windows.

```powershell
$iso = "$env:USERPROFILE\Downloads\AlmaLinux\AlmaLinux-9-latest-x86_64-minimal.iso"
Get-FileHash -Algorithm SHA256 $iso
```

O resultado deve conter `Algorithm : SHA256` e um valor hexadecimal. A URL `latest` ou o nome exato podem mudar; confirme o nome de arquivo mostrado pela página e ajuste `$iso` para esse nome. Alternativamente, no Prompt de Comando:

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\AlmaLinux\AlmaLinux-9-latest-x86_64-minimal.iso" SHA256
```

4. Compare o hash calculado com a entrada correspondente no `CHECKSUM` oficial. Faça download do CHECKSUM na mesma pasta e, no PowerShell, localize a linha da ISO:

```powershell
Select-String -Path "$env:USERPROFILE\Downloads\AlmaLinux\CHECKSUM" -Pattern 'AlmaLinux-9-latest-x86_64-minimal\.iso'
```

O SHA-256 de `Get-FileHash`/`certutil` deve ser idêntico ao hash publicado na linha da imagem minimal. Se não houver correspondência, não inicialize a ISO: remova os arquivos e baixe novamente de fonte oficial. Para confiança reforçada, valide também a assinatura GPG do CHECKSUM conforme o guia oficial de instalação e confira a chave/fingerprint publicada oficialmente; checksum sem autenticação da origem não prova, por si só, quem publicou o arquivo. [3]

### 4.2 Criar e configurar a VM no VirtualBox

No VirtualBox Manager do Windows:

1. Selecione **Machine > New** (ou **Máquina > Nova**, conforme o idioma). Nomeie `LAMP-SRV01`; selecione a pasta da VM planejada; escolha tipo **Linux** e versão compatível com **Red Hat (64-bit)** ou perfil Linux 64-bit disponível. Se a opção 64-bit não aparecer, verifique VT-x/AMD-V no UEFI/BIOS e se o Windows/hipervisor não está impedindo a disponibilidade no VirtualBox; não tente contornar controles corporativos sem autorização.
2. Em instalação automatizada, desative **Unattended Installation** para seguir as telas do Anaconda e criar usuário/partições explicitamente. Configure memória para **4096 MB** e **2 CPUs**. O VirtualBox recomenda não reservar todos os recursos do host; a VM não deve deixar o Windows sem memória/processamento. [6]
3. Crie disco rígido virtual novo, formato **VDI**, armazenamento **dynamically allocated**, tamanho máximo **40 GB**. Confirme que o disco está no volume pretendido. O tamanho dinâmico economiza espaço inicialmente, mas o limite virtual é 40 GiB e o arquivo pode crescer até esse limite.
4. Em **Settings > Storage**, use controladora **SATA/AHCI** com o VDI como disco. Conecte a ISO baixada à unidade óptica virtual. Em **System > Motherboard**, deixe a ordem de boot com Optical antes de Hard Disk apenas durante instalação. Ative EFI somente se houver uma necessidade concreta de compatibilidade com o modo de firmware pretendido; para este roteiro, mantenha o padrão BIOS/EFI do template e instale consistentemente. Não altere controladora após instalar sem planejar, pois pode impedir o boot.
5. Em **Settings > Network > Adapter 1**, marque **Enable Network Adapter**, selecione **Attached to: NAT** e **Cable Connected**. Mantenha o adaptador Intel PRO/1000 padrão/compatível, salvo necessidade diagnosticada. O NAT é o padrão simples para conectividade de saída da VM. [4]
6. Antes de iniciar, confira o resumo: 2 vCPU, 4096 MB RAM, disco SATA VDI de 40 GB, ISO correta e Adaptador 1 NAT.

#### SSH pelo host usando NAT (opcional)

Em NAT puro, o host não pode iniciar conexão diretamente para o guest. Para permitir SSH a partir do Windows host, crie encaminhamento em **Settings > Network > Adapter 1 > Advanced > Port Forwarding**: nome `ssh-lab`, protocolo TCP, Host IP `127.0.0.1`, Host Port `2222`, Guest IP em branco, Guest Port `22`. Vincular o Host IP ao loopback limita a escuta ao host local; não use Host IP vazio se não desejar expor a porta na rede física. Não escolha uma porta host já ocupada. O manual oficial descreve o encaminhamento de portas NAT e os campos correspondentes. [4]

Após instalar e iniciar sshd, conecte do PowerShell do Windows como `adminlab`:

```powershell
ssh -p 2222 adminlab@127.0.0.1
```

Usuário: conta Windows normal; resultado esperado: solicitação de confirmação da chave do host na primeira conexão e depois senha/chave de `adminlab`. Confirme o fingerprint por um canal confiável antes de aceitar em ambiente sensível. A porta 2222 existe no host; o daemon do guest continua ouvindo na porta 22.

### 4.3 Inicializar instalador e executar instalação minimal

1. Inicie `LAMP-SRV01`. No menu do instalador, escolha **Test this media & install AlmaLinux 9** se disponível; o teste detecta alguns erros de leitura antes de gravar no disco. Selecione idioma e teclado.
2. Em **Installation Summary > Time & Date**, escolha região **Americas** e cidade **São Paulo** (`America/Sao_Paulo`) e ative sincronização de rede/NTP, quando a opção estiver disponível. O serviço será validado e habilitado posteriormente com chrony.
3. Em **Software Selection**, selecione **Minimal Install** e não adicione ambiente gráfico.
4. Em **Installation Destination**, selecione apenas o disco virtual de 40 GiB. Para a VM de laboratório de disco único, selecione **Automatic** e confirme a gravação. Isso permite ao Anaconda criar o layout apropriado à configuração de firmware; não use um layout manual copiado de outra VM. A operação apaga o conteúdo do disco selecionado. Para produção, antes de instalar, projete volumes separados, política de criptografia, crescimento, backup e recuperação, e valide o particionamento com responsável de infraestrutura. [3]
5. Em **Network & Host Name**, habilite a interface Ethernet, deixe IPv4 em automático/DHCP e informe hostname `LAMP-SRV01`. O domínio `wp.exemplo.test` é um nome reservado de exemplo para capítulos futuros, não um domínio público nem um registro DNS a ser criado aqui.
6. Em **Root Password**, defina uma senha forte e exclusiva para contingência administrativa local. Não use nem registre segredo em documentação. Considere root com login SSH bloqueado; acesso cotidiano será via `adminlab` e sudo.
7. Em **User Creation**, crie `adminlab`, mantenha senha exigida e marque **Make this user administrator**. Isso concede administração por sudo; utilize a conta nominativa e evite login diário direto como root.
8. Confirme **Begin Installation**. Ao terminar, escolha **Reboot System**. Quando o sistema desligar para reiniciar, remova/desconecte a ISO da unidade óptica virtual (Devices > Optical Drives > Remove disk, ou Storage nas configurações com a VM desligada) para impedir retorno ao instalador. Faça login no console como `adminlab`.

### 4.4 Configuração inicial, SSH, hora e atualização

Os comandos abaixo são executados no terminal do AlmaLinux como `adminlab`. Prefixo `sudo` eleva apenas aquele comando; informe a senha de `adminlab` quando solicitada. Não execute blocos de configuração se a validação anterior falhar.

#### Confirmar sistema, nome e rede

```bash
cat /etc/almalinux-release
hostnamectl status
ip -br address
ip route
nmcli device status
```

Esperado: versão AlmaLinux 9, hostname `LAMP-SRV01`, interface Ethernet conectada e endereço DHCP. Com NAT, o endereço será privado do VirtualBox. Se estiver `disconnected`, ver Troubleshooting antes de prosseguir.

Se o hostname não estiver correto, configure o nome estático (privilégio administrativo):

```bash
sudo hostnamectl set-hostname LAMP-SRV01
hostnamectl --static
```

A segunda saída esperada é `LAMP-SRV01`. `/etc/hostname` é mantido pelo systemd-hostnamed; prefira `hostnamectl` a editar o arquivo diretamente.

#### Instalar e habilitar OpenSSH, NetworkManager e firewall

```bash
sudo dnf install -y openssh-server NetworkManager firewalld
sudo systemctl enable --now NetworkManager
sudo systemctl enable --now sshd
sudo systemctl enable --now firewalld
sudo systemctl status sshd --no-pager
```

`dnf` é o gerenciador da linha AlmaLinux 9; `systemctl enable --now` habilita inicialização futura e inicia agora. Esperado: `sshd` e `firewalld` em `active (running)`. NetworkManager normalmente já está instalado; confirmar e garantir o serviço evita depender de ajustes manuais de interface.

Permita SSH no serviço predefinido do firewalld apenas para a zona ativa:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --query-service=ssh
```

A última saída esperada é `yes`. A regra abre TCP/22 no firewall do guest; em NAT isso não publica automaticamente a porta fora da VM. Em produção restrinja também as fontes autorizadas na rede/host e não habilite acesso público indiscriminadamente. `firewalld` usa serviços predefinidos e zonas; validar a zona ativa evita presumir onde a interface está associada. [7]

#### Configuração segura inicial do sshd

AlmaLinux 9 pode carregar arquivos de `/etc/ssh/sshd_config.d/`. Crie um drop-in para impedir autenticação SSH direta como root, mantendo senha de `adminlab` disponível apenas para o laboratório controlado. A autenticação por chave e política de senhas serão aprofundadas na etapa de administração; não desligue senha até que tenha testado o acesso por chave em uma segunda sessão.

**Arquivo:** `/etc/ssh/sshd_config.d/00-lamp-srv01-lab.conf`

```text
PermitRootLogin no
PasswordAuthentication yes
PubkeyAuthentication yes
```

Crie o arquivo e valide a sintaxe antes de recarregar:

```bash
sudo tee /etc/ssh/sshd_config.d/00-lamp-srv01-lab.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication yes
PubkeyAuthentication yes
EOF
sudo sshd -t
sudo systemctl reload sshd
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication) '
```

Executa `adminlab` com sudo. `sshd -t` sem saída significa sintaxe válida; a consulta efetiva deve mostrar `permitrootlogin no`, `passwordauthentication yes`, `pubkeyauthentication yes`. Antes de fechar console/sessão existente, teste uma segunda conexão SSH. Para produção, prefira chaves protegidas por passphrase, restrinja origens no firewall e avalie desativar autenticação por senha somente depois de comprovar acesso por chave e manter console/recuperação disponível. Nunca habilite root remoto ou exponha SSH aberto à Internet sem controles adicionais.

#### Fuso horário e chrony/NTP

```bash
sudo timedatectl set-timezone America/Sao_Paulo
sudo dnf install -y chrony
sudo systemctl enable --now chronyd
timedatectl
chronyc tracking
chronyc sources -v
```

`timedatectl` deve indicar `Time zone: America/Sao_Paulo` e, após sincronização, `System clock synchronized: yes` (o estado pode levar algum tempo). Em `chronyc tracking`, `Leap status: Normal` é esperado quando sincronizado; `chronyc sources -v` informa fontes observadas. AlmaLinux 9 segue a geração RHEL 9, em que chrony (`chronyd`) implementa NTP; configuração permanente fica em `/etc/chrony.conf`. Não abra o servidor NTP para clientes externos: o guest é cliente, não servidor de horário. [8]

#### Atualizar e instalar ferramentas básicas

Primeiro confirme conectividade DNS e Internet. Depois atualize todos os pacotes disponíveis:

```bash
getent hosts repo.almalinux.org
sudo dnf upgrade --refresh -y
```

O primeiro comando deve retornar um ou mais endereços; falha indica problema de DNS/rede. `dnf upgrade --refresh` atualiza metadados e instala atualizações disponíveis dos repositórios habilitados. Leia a transação e não aceite remoções inesperadas em produção. Se um kernel ou componente central foi atualizado, reinicie em janela apropriada e valide o boot.

Instale ferramentas comuns de diagnóstico e operação:

```bash
sudo dnf install -y sudo curl wget vim-enhanced bind-utils iproute traceroute tar unzip
```

Esses pacotes fornecem utilitários de edição, transferência HTTP(S), consulta DNS (`dig`), comandos de rede (`ip`), rota/traceroute e manipulação de arquivos. Nomes e disponibilidade podem mudar conforme repositórios, arquitetura e estado dos mirrors; se um pacote não for encontrado, confira o erro, habilitação de repositórios e a documentação oficial da versão, sem substituir automaticamente comandos por pacotes de Debian. Para os pacotes selecionados, o comando deve terminar sem erro.

### 4.5 Rede Bridge, caso o laboratório exija acesso LAN

Faça esta alteração com a VM desligada. Em VirtualBox Manager → **Settings > Network > Adapter 1**, troque NAT por **Bridged Adapter** e selecione o adaptador físico realmente conectado (Ethernet ou Wi-Fi); mantenha **Cable Connected**. Ao iniciar, o DHCP da LAN pode atribuir um novo endereço. Identifique-o no console:

```bash
ip -br address
ip route
```

No Windows, teste conectividade com o endereço exibido, por exemplo `ping <IP-do-guest>`; ICMP pode estar bloqueado e não é prova conclusiva. Teste SSH na porta 22 somente se permitido pela firewall/rede. Bridge expõe o guest como equipamento da LAN: aplique firewalld, mantenha sistema atualizado e não use rede pública/compartilhada sem autorização. O endereço `192.168.10.100` só deverá ser configurado num capítulo próprio, depois de confirmar subnet, gateway, DNS, reserva e ausência de conflito. O modo Bridge conecta a VM à interface de rede do host e é direcionado a cenários de VM que presta serviços. [4]

## 5. Procedimento histórico isolado: CentOS Linux 7.9

**Não executar para nova implantação.** Esta seção existe para laboratório legado, treinamento ou reconstrução histórica. CentOS Linux 7.9.2009 encerrou suporte em 30-06-2024; imagens/pacotes no Vault não recebem novas correções de segurança. A página oficial de fim de vida esclarece o arquivamento; consulte o anúncio oficial e o conteúdo do Vault antes de qualquer reprodução. [1] [9]

1. Em fonte CentOS oficial/arquivada, localize a imagem `CentOS-7-x86_64-Minimal-2009.iso` e o arquivo oficial de checksums na mesma localização arquivada. Para a referência pública do Vault, o diretório histórico é `https://vault.centos.org/7.9.2009/isos/x86_64/`. A disponibilidade de arquivos/metadados pode mudar; não invente checksum nem use um hash copiado de fonte não autenticada.
2. Baixe a ISO e o arquivo de checksum a partir do diretório oficial, confirme que a entrada corresponde exatamente ao nome da ISO e calcule SHA-256 localmente no Windows:

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\CentOS-7-x86_64-Minimal-2009.iso" SHA256
```

Compare o valor retornado com a entrada SHA-256 oficial para aquele arquivo. Se o arquivo disponível apresentar outro nome, atualize o caminho. Divergência ou ausência de checksum verificável: interrompa o uso da imagem.
3. Para experimento, crie uma VM separada chamada `CENTOS7-LEGACY`, com hardware semelhante (2 vCPU, 4 GiB RAM, disco VDI separado), sem reutilizar o disco da `LAMP-SRV01`. Instale apenas em uma rede **Host-Only** sem rota para Internet, mantenha snapshot de referência e use dados fictícios. Desabilite adaptadores NAT/Bridge enquanto não forem estritamente necessários.
4. Não copie para esse guest os comandos AlmaLinux 9 deste capítulo. Em particular, não use `dnf`, `/etc/ssh/sshd_config.d` ou pressupostos de NetworkManager/firewalld RHEL 9 como se fossem instruções certificadas para CentOS 7. Tampouco instale a VM histórica em Bridge nem exponha SSH/serviços legados à LAN ou à Internet. Para operação legada real, é obrigatório um plano de isolamento, controles compensatórios e migração suportada aprovado pelo responsável técnico.

O CentOS Linux 7 pode aparecer em materiais antigos com `yum` e ferramentas de rede de gerações anteriores. Isso não torna tais comandos adequados ao procedimento AlmaLinux 9. Este capítulo não prescreve um novo deployment CentOS 7, nem propõe trocar repositórios antigos para manter um servidor descontinuado conectado.

## 6. Segurança e integração

- **Laboratório:** NAT como padrão, port forwarding SSH limitado a `127.0.0.1`, conta `adminlab`, root sem SSH, firewall ativo e nenhum segredo real. Bridge somente em rede controlada e com autorização.
- **Produção:** não tratar VM VirtualBox desktop como substituta de plataforma de virtualização/alta disponibilidade projetada. Use segmentação, controle de mudanças, acesso administrativo por VPN/bastion, chaves SSH, firewall de rede e host, monitoramento, atualização planejada, backup fora do host e teste de restauração. Revise requisitos de suporte do AlmaLinux 9 antes da instalação e durante seu ciclo de vida. [2]
- Nunca publicar credenciais, private keys, senha root, token ou arquivo de configuração com segredo. Não expor SSH, Webmin (que será abordado em outro capítulo), banco de dados nem outros serviços administrativos diretamente à Internet. Neste capítulo só SSH é instalado/ativado.
- Firewalld está habilitado e libera serviço SSH para a zona ativa; não foram liberados HTTP/HTTPS/3306 nem portas de gerenciamento adicionais. O VirtualBox NAT não substitui controles do guest nem firewall Windows.
- Hostname do sistema não cria DNS. `wp.exemplo.test` é placeholder e pertence ao cenário WordPress futuro; teste local futuro poderá usar arquivo hosts ou DNS de laboratório, sem confundir com domínio público.

## 7. Validação, testes e logs

Execute os testes como `adminlab`; use `sudo` quando indicado.

```bash
cat /etc/almalinux-release
hostnamectl --static
uname -m
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ip -br address
ip route
nmcli connection show --active
```

Esperado: AlmaLinux 9, hostname `LAMP-SRV01`, arquitetura `x86_64`, disco virtual de aproximadamente 40 GiB visível e conexão ativa com endereço IP. O layout de partições real depende do Anaconda e da seleção de firmware; confirme montagem de `/` por `findmnt /`, em vez de exigir nomes de partição específicos.

```bash
findmnt /
sudo systemctl is-enabled NetworkManager firewalld sshd chronyd
sudo systemctl is-active NetworkManager firewalld sshd chronyd
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo ss -lntp
```

Esperado: `/` montado no disco virtual, serviços `enabled` e `active`, firewall mostrando serviço ssh na zona ativa e socket TCP 22 em escuta. Não espere `httpd` ou banco escutando: não fazem parte deste capítulo.

```bash
timedatectl
chronyc tracking
chronyc sources -v
getent hosts repo.almalinux.org
sudo dnf check
sudo dnf history list | head
```

Esperado: timezone correto, relógio sincronizado após aguardar a rede e fontes NTP alcançáveis; DNS resolve; `dnf check` não reporta dependências quebradas. Se ainda não sincronizado imediatamente após instalação, aguarde alguns minutos e consulte logs antes de alterar configuração.

No Windows, confirme o caminho SSH por NAT se port forwarding foi criado:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
ssh -p 2222 adminlab@127.0.0.1
```

Esperado: `TcpTestSucceeded : True` e login bem-sucedido. Sem encaminhamento de porta, esse teste falha corretamente; use console ou configure a regra mencionada na seção 4.2. Em Bridge, use IP recebido pelo DHCP na rede local e porta 22 conforme política do firewall.

Logs úteis para diagnóstico:

```bash
sudo journalctl -b -p warning --no-pager
sudo journalctl -u sshd -b --no-pager
sudo journalctl -u NetworkManager -b --no-pager
sudo journalctl -u chronyd -b --no-pager
sudo journalctl -u firewalld -b --no-pager
sudo tail -n 100 /var/log/dnf.log
```

`journalctl -b` restringe ao boot atual; `-p warning` filtra avisos e erros. A existência/conteúdo de `/var/log/dnf.log` pode variar por configuração de logging; o journal e `dnf history` são alternativas. Aprovação: sistema inicializa sem ISO, identidade e hostname corretos, IP/rota coerentes, SSH restrito acessível pelo caminho escolhido, chrony ativo, atualização concluída e nenhum erro crítico não investigado.

## 8. Administração, manutenção e recuperação

### 8.1 Operações básicas

```bash
sudo systemctl status sshd firewalld chronyd --no-pager
sudo systemctl restart sshd
sudo systemctl reload sshd
sudo dnf check-update
sudo dnf upgrade --refresh
sudo reboot
```

`status`/`check-update` podem ser executados sem alterar serviço; restart/reload, atualização e reboot exigem sudo. `check-update` pode retornar código de saída 100 quando existem atualizações, o que não é falha operacional. Antes de atualizar ou reiniciar uma VM de produção, faça janela aprovada e confirme backup restaurável. Após reinício, repita os testes da seção 7 e verifique o kernel com `uname -r`.

### 8.2 Snapshot, backup e restauração

Snapshot do VirtualBox é útil como ponto de retorno curto antes de mudança, mas não é backup independente: fica vinculado à cadeia de disco/snapshot no mesmo host e não protege contra perda/corrupção do host. Para criar um ponto de retorno consistente, desligue o guest e use VirtualBox Manager → **Snapshots > Take**; nomeie com data/objetivo. Não mantenha indefinidamente cadeias grandes. Exclua/mescle snapshots pela interface do VirtualBox, sem apagar manualmente arquivos VDI ou `.vbox`.

Para backup de VM em laboratório, desligue-a completamente e copie a pasta integral da VM (configuração, disco e demais arquivos) para armazenamento separado, ou exporte appliance em procedimento específico posterior. Restauração: copie o conjunto de volta para um local com espaço, use **Machine > Add** para abrir o `.vbox` ou importe o appliance quando aplicável; verifique adaptador de rede e MAC antes de conectar a rede para evitar conflito. Inicie isolada, valide disco, hostname, IP, SSH, chrony e logs. Não substitui backup consistente de aplicações/bancos que serão criados em capítulos posteriores.

Se a instalação não inicializar após atualização, abra o menu GRUB e tente kernel anterior disponível; use snapshot/backup somente se não houver recuperação simples e se o ponto contiver estado válido. Se o problema for config de SSH, use console VirtualBox para corrigir `/etc/ssh/sshd_config.d/00-lamp-srv01-lab.conf`, rode `sudo sshd -t` e recarregue. Nunca remova disco virtual para “reinstalar” sem preservar/confirmar backup, pois isso destrói o sistema.

## 9. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| ISO não inicializa ou checksum diverge | Download incompleto, arquivo renomeado incorretamente ou ISO diferente do CHECKSUM | Recalcule com `Get-FileHash -Algorithm SHA256`; compare nome/hash com CHECKSUM oficial | Apague download inválido e baixe ISO e CHECKSUM novamente de página oficial; não prossiga com hash diferente. |
| Não aparece perfil Linux 64-bit no VirtualBox | VT-x/AMD-V desabilitado no firmware ou conflito com configuração/hipervisor do host | Verifique firmware UEFI/BIOS e estado do VirtualBox; consulte manual/requisitos da versão instalada | Habilite virtualização no firmware se autorizado, reinicie host e confirme compatibilidade; não desative controles gerenciados sem aprovação. |
| VM diz que não há disco de instalação | ISO não conectada à unidade óptica, ordem de boot inadequada ou VDI ausente | Settings > Storage e System > Boot Order | Desligue VM, conecte ISO verificada à unidade óptica e confirme VDI SATA e ordem Optical/Hard Disk. |
| Anaconda não lista disco ou espaço suficiente | VDI não conectado, capacidade menor que planejada ou disco errado selecionado | VirtualBox Storage e tela Installation Destination | Desligue e anexe VDI SATA de 40 GiB; confirme disco selecionado antes de aceitar gravação. Não apagar outro disco. |
| VM sem endereço IP | Adaptador desativado/cabo virtual desconectado, Bridge no adaptador físico errado ou DHCP indisponível | `nmcli device status`, `ip -br address`, Settings > Network | Habilite Adapter 1, marque Cable Connected; no NAT use DHCP VirtualBox. Em Bridge escolha interface física conectada e valide DHCP local. |
| Guest tem IP mas sem resolução DNS/Internet | Gateway/DNS DHCP, conexão do host ou política de proxy/firewall | `ip route`, `nmcli device show`, `getent hosts repo.almalinux.org` | Confirme rede do host, rota e DNS recebidos; corrija conexão VirtualBox/DHCP ou política de saída. Não atribua DNS/IP aleatório em produção. |
| SSH local via NAT falha | sshd parado, firewall não libera SSH ou regra de encaminhamento ausente/porta host ocupada | No guest: `systemctl status sshd`, `ss -lntp`, `firewall-cmd --list-all`; Windows `Test-NetConnection 127.0.0.1 -Port 2222` | Inicie sshd, adicione serviço ssh permanentemente e recarregue firewalld; configure NAT Host 127.0.0.1:2222 → Guest:22. Confirme que 2222 está livre. |
| SSH recusa conexão após alteração de configuração | Erro de sintaxe ou drop-in efetivo diferente do pretendido | `sudo sshd -t`; `sudo sshd -T`; `journalctl -u sshd -b` | Use console da VM, corrija o arquivo drop-in, valide com `sshd -t`, teste nova sessão e só então recarregue. Preserve sessão existente até validar. |
| Horário não sincroniza | Saída NTP bloqueada, fonte indisponível ou chronyd inativo | `systemctl status chronyd`, `chronyc sources -v`, `journalctl -u chronyd -b` | Ative `chronyd`, verifique conectividade/DNS e política de rede para NTP; confira `/etc/chrony.conf`. Não configure o guest como servidor NTP público. |
| `dnf upgrade` falha com erro de mirror/repositório | Falha temporária de DNS/Internet, proxy, repositório indisponível ou metadados antigos | `getent hosts repo.almalinux.org`, `sudo dnf repolist`, `sudo dnf makecache --refresh` | Corrija conectividade/proxy, repita refresh depois; não troque cegamente URLs/repositórios por mirror desconhecido nem use repositórios de CentOS 7. |
| Host não alcança guest em Bridge | IP diferente do esperado, isolamento Wi-Fi, firewall de rede/guest ou adaptador físico errado | `ip -br address`, rota; `Test-NetConnection <IP> -Port 22` no Windows | Selecione adaptador físico correto, confira DHCP e regras firewalld; algumas redes Wi-Fi isolam clientes. Retorne a NAT com encaminhamento se apropriado. |

## 10. Checklist de conclusão

- [x] ISO AlmaLinux 9 x86_64 Minimal baixada de fonte oficial e SHA-256 conferido contra CHECKSUM oficial.
- [x] VM `LAMP-SRV01` criada no VirtualBox para Linux 64-bit, com 2 vCPU, 4 GiB RAM e VDI dinâmico de 40 GiB em SATA.
- [x] ISO removida após instalação e boot feito pelo disco virtual.
- [x] AlmaLinux Minimal instalado sem interface gráfica; particionamento do disco virtual confirmado.
- [x] Hostname `LAMP-SRV01` e usuário `adminlab` com privilégios sudo validados.
- [x] Adaptador inicial NAT/DHCP funcional; escolha Bridge feita somente se necessária e autorizada.
- [x] OpenSSH, NetworkManager, firewalld e chronyd ativos e habilitados no boot.
- [x] Root SSH desabilitado, firewall só liberando SSH neste estágio e acesso administrativo testado.
- [x] Fuso `America/Sao_Paulo`, sincronização chrony e DNS validados.
- [x] Atualização DNF executada e ferramentas básicas instaladas.
- [x] Serviços, sockets, journal e integridade DNF inspecionados; erros relevantes resolvidos.
- [x] Snapshot/backup tratado como recuperação de laboratório, sem confundir snapshot com backup externo.
- [x] CentOS Linux 7.9, se necessário para histórico, permanece em VM separada, isolada e sem serviços expostos.

## 11. Referências

- https://blog.centos.org/2023/04/end-dates-are-coming-for-centos-stream-8-and-centos-linux-7/ "CentOS Project: datas de fim de vida do CentOS Linux 7"

- https://wiki.almalinux.org/release-notes/ "AlmaLinux Wiki: release notes e ciclo de suporte"

- https://wiki.almalinux.org/documentation/installation-guide.html "AlmaLinux Wiki: guia oficial de instalação e verificação de ISO"

- https://www.virtualbox.org/manual/ch06.html "Oracle VirtualBox 7.2 User Guide: Virtual Networking"

- https://www.virtualbox.org/wiki/Downloads "Oracle VirtualBox: downloads oficiais"

- https://www.virtualbox.org/manual/topics/create-vm.html "Oracle VirtualBox 7.2 User Guide: criação de máquina virtual"

- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld_firewall-packet-filters "Red Hat Enterprise Linux 9: firewalld"

- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/configuring-time-synchronization_configuring-basic-system-settings "Red Hat Enterprise Linux 9: configuração de sincronização de horário com chrony"

- https://vault.centos.org/7.9.2009/isos/x86_64/ "CentOS Vault: diretório histórico das ISOs 7.9.2009"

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
