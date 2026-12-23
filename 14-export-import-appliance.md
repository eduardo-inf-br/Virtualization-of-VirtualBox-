# Capítulo 14 — Exportação e importação de appliances OVF/OVA

**Data de elaboração:** 2026-12-04  
**Escopo:** exportar e importar a VM `LAMP-SRV01` no Oracle VM VirtualBox, verificar a integridade do pacote e validar a recuperação em outro cadastro/host VirtualBox.

## Sumário

1. [Identificação](#1-identificação)
2. [Conceitos e arquitetura](#2-conceitos-e-arquitetura)
3. [Compatibilidade e requisitos](#3-compatibilidade-e-requisitos)
4. [Planejamento](#4-planejamento)
5. [Pré-verificações e desligamento](#5-pré-verificações-e-desligamento)
6. [Exportação](#6-exportação)
7. [Importação](#7-importação)
8. [Ajustes de hardware, rede e armazenamento](#8-ajustes-de-hardware-rede-e-armazenamento)
9. [Inicialização, integração e validação](#9-inicialização-integração-e-validação)
10. [Backup, restauração e manutenção](#10-backup-restauração-e-manutenção)
11. [Segurança](#11-segurança)
12. [Troubleshooting](#12-troubleshooting)
13. [Checklist de conclusão](#13-checklist-de-conclusão)
14. [Referências](#14-referências)

## 1. Identificação

### 1.1 Objetivo

Documentar um procedimento seguro e repetível para empacotar a máquina virtual `LAMP-SRV01`, transportar o appliance e importá-lo no Oracle VirtualBox em outro computador Windows 10/11 x86_64 ou em uma instalação compatível do VirtualBox. O procedimento contempla desligamento consistente, escolha entre OVF e OVA, exportação por interface gráfica e `VBoxManage`, checksum, importação, ajustes locais e teste funcional.

### 1.2 Descrição e resultado esperado

O resultado é um arquivo OVA autocontido ou um conjunto OVF composto por descritor `.ovf`, disco(s) e, opcionalmente, manifesto `.mf`. O destino cria uma nova VM com discos copiados para seu diretório de máquinas. A VM de origem permanece cadastrada e intacta. O pacote é um mecanismo de portabilidade e recuperação de VM; não substitui backup consistente de banco de dados, arquivos da aplicação, segredos e dados externos.

### 1.3 Convenções

- Host: Windows 10/11 x86_64 com Oracle VirtualBox instalado; consulte a página oficial para a versão atual disponível no dia da instalação.
- VM: `LAMP-SRV01`; sistema convidado principal neste capítulo: AlmaLinux 9 x86_64.
- Usuário convidado administrativo: `adminlab`, com `sudo`.
- IP ilustrativo do servidor: `192.168.10.100/24`, gateway `192.168.10.1`, DNS `1.1.1.1` e `8.8.8.8`; endereço só deve ser usado se estiver livre e pertencer à rede do laboratório.
- Nome DNS de aplicação: `wp.exemplo.test`, placeholder para laboratório.
- Diretório de pacote no Windows: `D:\VirtualBox\Appliances\LAMP-SRV01\` (substitua `D:` por volume real com espaço suficiente).
- Diretório padrão de destino da VM: `C:\Users\<usuario-Windows>\VirtualBox VMs\LAMP-SRV01-restaurada\`.
- Prefixo `PS>`: PowerShell no Windows; comandos `sudo` são executados em terminal do convidado como `adminlab`.

## 2. Conceitos e arquitetura

### 2.1 Appliance e componentes

Um appliance virtual é um pacote que descreve uma ou mais máquinas virtuais, suas configurações de hardware virtual e discos. OVF (Open Virtualization Format) é o padrão de descrição e empacotamento; não é, por si só, um formato de disco virtual. O disco costuma estar em VMDK, podendo o VirtualBox convertê-lo para VDI na importação. O pacote pode conter também metadados de produto, licença e informações de rede. [1]

O formato **OVF** normalmente consiste em arquivos separados no mesmo diretório: descritor `.ovf`, disco(s) e, quando solicitado, manifesto `.mf`. É conveniente para inspecionar, transferir discos separadamente e diagnosticar componentes. O formato **OVA** é um arquivo TAR que agrupa os componentes do appliance em um único arquivo. É mais simples de copiar como unidade, mas precisa ser extraído/importado e costuma exigir espaço temporário adicional. O VirtualBox aceita variantes empacotadas ou descompactadas de OVF; verifique a extensão/formato oferecido na versão instalada. [1]

O manifesto contém hashes dos arquivos do pacote, conforme o padrão usado na exportação. Ele detecta alteração ou corrupção acidental; não prova autenticidade se um atacante puder substituir tanto pacote quanto manifesto. Calcule também SHA-256 do OVA completo por canal independente e proteja a origem confiável do hash.

### 2.2 Limites de portabilidade

OVF transporta configurações e discos, mas não equivale a uma cópia bit a bit do computador hospedeiro. Não transporta snapshots como árvore recuperável: o estado corrente é exportado com discos achatados. Também não garante que extensões proprietárias, dispositivos pass-through, interfaces de rede, discos externos, chaves, mídia ISO ou recursos específicos de outro hipervisor sejam reproduzidos. O próprio manual alerta que o suporte OVF é progressivo e que certas seções avançadas de appliances de terceiros podem ser ignoradas. [1]

O appliance armazena dados do convidado. Senhas, chaves SSH, tokens, dados de usuários, configuração do WordPress e conteúdo do banco podem estar nos discos. Portanto, trate o arquivo com o mesmo controle de acesso de um backup contendo dados sensíveis.

## 3. Compatibilidade e requisitos

### 3.1 Sistemas operacionais convidados

**Linha principal — AlmaLinux 9 x86_64.** Use esta linha para novas implantações RHEL-compatible. AlmaLinux 9 mantém suporte de segurança publicado até maio de 2032, sujeito à política e às atualizações do projeto; confirme datas e erratas na página oficial antes de decisões de ciclo de vida. [3] Para manutenção dentro da VM, esta família usa `dnf`, `systemctl`, `httpd`, `firewalld` e NetworkManager. A exportação/importação é feita no host pelo VirtualBox e independe de executar esses gestores dentro do convidado.

**CentOS Linux 7 — somente histórico.** O CentOS Linux 7 chegou ao fim de vida em **30-06-2024**; não é uma escolha suportada para produção e não deve ser apresentado como equivalente atual ao AlmaLinux. Uma VM histórica pode ser empacotada para arquivo, análise isolada ou migração controlada, mas importá-la não restabelece atualizações nem suporte. Não execute `dnf`/configuração de rede AlmaLinux em CentOS 7: a geração histórica usa `yum` e sua configuração/serviços podem divergir. Planeje migração para uma distribuição mantida em vez de expor o CentOS 7 à rede. [2]

### 3.2 Requisitos no host e capacidade

1. Instale o VirtualBox para Windows por fonte oficial e confirme a versão instalada em **Help > About VirtualBox** ou no comando abaixo. A página de downloads lista os pacotes e manual correntes; a versão muda ao longo do tempo, portanto confira-a em 2026-12-04 e novamente no dia da operação. [4]
2. O host precisa ser x86_64 compatível com a versão do VirtualBox, virtualização por hardware habilitada e recursos suficientes para executar a VM. O host de destino deve dispor de RAM suficiente para o convidado e espaço livre pelo menos equivalente ao tamanho descompactado dos discos, além do espaço para o arquivo de transporte. Não confunda tamanho virtual provisionado do disco com tamanho ocupado do pacote.
3. Use de preferência a mesma versão principal do VirtualBox no host de origem e destino. Versões próximas frequentemente interoperam, mas importação pode ajustar configurações ou alertar sobre recursos; validar a inicialização é obrigatório. Leia a seção de OVF do manual da versão instalada. [1] [4]
4. Para tráfego do host Windows diretamente para serviços do convidado, escolha uma topologia conhecida (Host-Only para laboratório isolado ou Bridge numa LAN controlada). NAT simples permite saída do convidado, mas não torna automaticamente os serviços acessíveis pelo host/rede; NAT requer encaminhamento de portas se essa for a necessidade.
5. Confirme o espaço para exportação, transferência e restauração. Reserve cópia independente do pacote e do hash em outro volume ou repositório protegido.

### 3.3 Dependências e pré-requisitos

- A VM está cadastrada e seu disco virtual está acessível; todos os discos necessários estão anexados.
- O host Windows tem permissão de gravação no diretório de exportação e destino.
- Não há operação de atualização, escrita de dados, importação de conteúdo ou migração de banco em curso.
- Tenha autorização para copiar os dados e licenças de software armazenados no appliance.
- Não é necessário instalar Apache, MariaDB/MySQL, PHP, WordPress, Webmin, FileZilla ou ferramentas da distribuição no host para exportar. Seus estados/configurações estão no convidado, e versões futuras desses softwares devem ser verificadas nas respectivas fontes oficiais quando se planejar atualização; esse tema está fora do escopo do procedimento de appliance.

## 4. Planejamento

### 4.1 Fluxo de dados

```mermaid
flowchart LR
  A[Windows 10/11 x86_64<br/>VirtualBox de origem] -->|Exportar VM desligada| B[OVA ou OVF + discos + manifesto]
  B -->|transferir com controle de acesso e SHA-256| C[Host Windows 10/11 de destino]
  C -->|importar e copiar discos| D[VirtualBox de destino]
  D -->|revisar CPU RAM NIC controladores| E[LAMP-SRV01-restaurada]
  E -->|testes locais, SSH e HTTP| F[adminlab / wp.exemplo.test]
```

### 4.2 Diretórios e nomeação

Organize os arquivos de modo a não sobrescrever uma exportação validada:

```text
D:\VirtualBox\Appliances\LAMP-SRV01\
├── LAMP-SRV01-2026-12-04.ova
├── LAMP-SRV01-2026-12-04.ova.sha256
└── (ou diretório OVF)
    ├── LAMP-SRV01.ovf
    ├── LAMP-SRV01-disk1.vmdk
    └── LAMP-SRV01.mf
```

Mantenha cada componente OVF junto no mesmo diretório. Não renomeie nem edite arquivos depois da geração do manifesto: qualquer alteração invalida o hash declarado. Para nova exportação, use nova pasta ou nova data.

### 4.3 Rede, protocolos e exposição

| Uso | Porta/protocolo | Escopo recomendado |
|---|---:|---|
| SSH/SFTP de administração | TCP 22 | Somente host/rede de administração autorizada |
| HTTP | TCP 80 | Laboratório local; publicar externamente somente após desenho de segurança |
| HTTPS | TCP 443 | Quando TLS estiver configurado; restrito conforme exposição prevista |
| Webmin, se instalado | TCP 10000 | Não publicar na Internet; bloquear ou restringir à rede administrativa |
| Banco MariaDB/MySQL | TCP 3306 | Não expor ao host/LAN sem necessidade e controles explícitos |

O arquivo OVF não cria um endereço IP válido para toda rede. A NIC virtual será conectada ao recurso de rede disponível no destino; IP estático antigo pode colidir ou estar fora da sub-rede nova. Planeje endereço, gateway, DNS, modo de NIC e política de MAC antes da primeira inicialização.

## 5. Pré-verificações e desligamento

### 5.1 Inspecionar o cadastro e estado da VM

No PowerShell do host Windows, abra o terminal como usuário que administra a instalação do VirtualBox (normalmente sem elevação). Confirme o executável e lista de VMs:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" --version
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" list vms
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" showvminfo "LAMP-SRV01"
```

O primeiro comando informa a versão; o segundo deve listar `LAMP-SRV01`; o terceiro detalha estado, sistema convidado, controladores, NICs e discos. Se o executável não estiver nesse caminho, localize `VBoxManage.exe` no diretório de instalação efetivo do VirtualBox. Não prossiga se os discos necessários estiverem ausentes, inacessíveis ou com estado inconsistente.

### 5.2 Verificação no convidado AlmaLinux 9

Conecte-se por console VirtualBox ou SSH como `adminlab`. Os comandos seguintes são apenas leitura e verificam identidade, endereço, volumes e serviços relevantes. `sudo` solicita privilégio administrativo:

```bash
sudo hostnamectl
cat /etc/os-release
ip -brief address
ip route
sudo lsblk -f
sudo systemctl --no-pager --full status NetworkManager firewalld httpd mariadb sshd
```

Interprete o sistema antes de aplicar comandos de manutenção. O esperado para a linha principal é AlmaLinux 9; `lsblk -f` deve mostrar os sistemas de arquivos e discos esperados. Serviços ausentes (por exemplo, `mariadb` se o ambiente usar MySQL fornecido por outro método) podem retornar erro; isso não invalida exportação, mas deve ser registrado e a aplicação validada conforme a arquitetura instalada. Não misture comandos de CentOS 7 e AlmaLinux 9.

### 5.3 Preparar consistência da aplicação

1. Avise usuários e interrompa gravações/aplicações que atualizem conteúdo. Conclua operações pendentes de banco de dados e de arquivos.
2. Faça backup lógico dos dados importantes pelos procedimentos próprios do banco e da aplicação. Snapshot não substitui backup e exportação OVF não preserva a árvore de snapshots.
3. Confirme no monitor do VirtualBox se a VM está **Running** e o convidado responde. Para sistema com banco de dados, desligamento limpo é preferível ao corte de energia.
4. No convidado AlmaLinux 9, desligue pelo systemd. O usuário `adminlab` precisa de `sudo`; o comando encerra os serviços normalmente e desliga o SO:

```bash
sudo systemctl poweroff
```

Aguarde até que a VM apareça como **Powered Off** no VirtualBox Manager. Não exporte se estiver em estado **Saved**, **Aborted** ou ainda executando, salvo se houver razão operacional documentada e aceitação do risco. Um estado salvo não equivale ao desligamento consistente de serviços. Se a máquina estiver inacessível, escolha a ação de desligamento forçado somente como último recurso e marque a exportação como potencialmente inconsistente.

[!IMPORTANT] A exportação inclui o estado atual do disco, não a árvore de snapshots. Se há snapshots, o VirtualBox exporta uma imagem achatada correspondente ao estado corrente. Preserve snapshots importantes por um procedimento independente antes de exportar. [1]

## 6. Exportação

### 6.1 Escolha de OVA ou OVF

Use OVA quando a prioridade for facilitar transporte e arquivamento como um arquivo único. Use OVF em arquivos separados quando for útil inspecionar componentes, copiar discos separadamente ou lidar com tamanho/transferência que não convém concentrar num contêiner único. Ambos contêm informação de configuração e discos; o OVA não torna a VM executável diretamente sem importação.

Na exportação, habilite manifesto. Inclua ISO somente quando for legalmente permitido, necessário e a imagem for parte da entrega; em geral, o sistema já instalado não precisa de sua ISO. Prefira reatribuir MAC ao importar num segmento onde a origem ainda exista.

### 6.2 Pela interface gráfica VirtualBox Manager

1. Confirme que `LAMP-SRV01` está **Powered Off**.
2. Abra VirtualBox Manager no host Windows. Selecione **File > Export Appliance** (em algumas versões, acesse a ação pela tela inicial conforme o layout).
3. Marque somente `LAMP-SRV01` e avance.
4. Escolha o formato OVA ou OVF oferecido pela versão instalada, e o caminho completo, por exemplo `D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova`.
5. Habilite **Write Manifest File**. Deixe **Include ISO Image Files** desmarcado salvo necessidade justificada. Defina a política de MAC conforme a seção de rede; para migração/duplicação de VM na mesma rede, a reatribuição no destino é a opção segura.
6. Revise os atributos do appliance (nome, descrição, produto, fabricante e versão), sem inserir credenciais ou segredos. Confira que a VM e os discos corretos aparecem.
7. Clique em **Finish** e aguarde a conclusão. O processo pode demorar e requer espaço disponível.
8. No Explorador de Arquivos, confirme a criação do OVA ou do conjunto OVF. Para OVF, mantenha descritor, discos e `.mf` juntos.

A interface copia discos e grava uma nova VM no destino escolhido na importação; a exportação não remove nem altera a VM de origem. As opções de formato e apresentação podem variar entre versões, então use o manual da versão instalada. [1] [4]

### 6.3 Por `VBoxManage` no Windows

Execute no PowerShell do host, sem executar dentro do convidado. A VM precisa estar desligada. Crie primeiro o diretório e confirme o espaço em disco:

```powershell
PS> New-Item -ItemType Directory -Force -Path 'D:\VirtualBox\Appliances\LAMP-SRV01' | Out-Null
PS> Get-PSDrive D
```

`New-Item` cria a pasta se ainda não existir. `Get-PSDrive` informa espaço disponível na unidade; escolha volume real com capacidade suficiente. Então exporte como OVA com formato OVF 2.0 e manifesto:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" export "LAMP-SRV01" --output="D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova" --ovf20 --manifest --vmname="LAMP-SRV01"
```

- `export` recebe o nome registrado da VM.
- `--output` define arquivo de saída `.ova`.
- `--ovf20` solicita o perfil OVF 2.0; se um hipervisor de destino não o suportar, exporte novamente usando `--ovf10`, depois de confirmar suporte no manual do produto de destino.
- `--manifest` pede manifesto de integridade do appliance.
- `--vmname` define o nome identificado no appliance.

A sintaxe é documentada no `VBoxManage export`; não acrescente opções presumidas. O comando imprime mensagens de progresso e retorna ao prompt ao terminar. Considere sucesso somente com código de saída zero e arquivo não vazio. [5]

Para gerar pacote OVF em arquivos separados, use uma saída sem `.ova`, por exemplo:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" export "LAMP-SRV01" --output="D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01.ovf" --ovf10 --manifest --vmname="LAMP-SRV01"
```

Use a variante OVF 1.0 para uma necessidade de compatibilidade comprovada com importador mais antigo; confirme o perfil requerido. Não produza simultaneamente OVA e OVF no mesmo caminho/nome. Veja as opções exatas disponíveis na versão instalada com:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" export --help
```

A ajuda local do próprio programa é fonte da sintaxe da versão instalada. `--help` não executa exportação.

### 6.4 Verificar manifesto e SHA-256

Para OVA, confira tamanho, conteúdo e calcule hash depois da exportação:

```powershell
PS> Get-Item 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova' | Select-Object FullName, Length, LastWriteTime
PS> Get-FileHash 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova' -Algorithm SHA256 | Format-List
```

O tamanho deve ser maior que zero. Guarde o valor `Hash` em registro separado e crie um arquivo de texto para transportá-lo junto, mantendo também uma cópia do hash em canal confiável:

```powershell
PS> $ova = 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova'
PS> $hash = (Get-FileHash $ova -Algorithm SHA256).Hash.ToLowerInvariant()
PS> Set-Content -Encoding ascii -Path "$ova.sha256" -Value "$hash  $(Split-Path $ova -Leaf)"
PS> Get-Content "$ova.sha256"
```

No destino, calcule novamente e compare o hash exatamente com o valor obtido antes da transferência:

```powershell
PS> Get-FileHash 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova' -Algorithm SHA256
```

Hashes diferentes significam que não se deve importar: copie novamente ou reexporte e investigue o meio de transporte. Hash igual detecta corrupção acidental, mas não comprova identidade/autoria quando hash e OVA vêm do mesmo canal não confiável.

Para pacote OVF separado, confira o manifesto e todos os arquivos no mesmo diretório. O VirtualBox valida o manifesto durante importação e pode reportar mismatch. Não edite o `.ovf`, `.vmdk` ou `.mf` depois da exportação. O manifesto do appliance não deve ser confundido com um arquivo `.sha256` calculado sobre o OVA inteiro.

## 7. Importação

### 7.1 Pré-checagens no destino

1. Instale o VirtualBox para Windows a partir do site oficial e anote versão. Prefira a mesma versão principal da origem; leia notas e manual da versão corrente. [4]
2. Confirme espaço livre no volume de destino e permissões de gravação. Para OVA, deixe espaço adicional para arquivo comprimido, discos extraídos e eventual cópia independente.
3. Verifique SHA-256 do OVA contra a cópia confiável. Se usar OVF, transfira a pasta completa preservando os nomes e verifique manifesto.
4. Confirme se já existe VM de mesmo nome no destino. Não sobrescreva nem remova uma VM registrada; escolha nome distinto para restauração de teste.
5. Garanta que a origem esteja desligada antes de iniciar a cópia caso as duas máquinas compartilhem segmentos de rede.

### 7.2 Interface gráfica

1. Abra VirtualBox Manager no computador de destino e selecione **Home > Import** ou **File > Import Appliance**, conforme a disposição da versão.
2. Selecione o `.ova` ou o `.ovf`. Em pacote OVF, mantenha os discos no mesmo diretório do descritor.
3. Na página **Appliance Settings**, revise nome, pasta base, CPU, RAM, controladores e adaptadores. Defina uma pasta inequívoca, como `C:\Users\<usuario-Windows>\VirtualBox VMs\LAMP-SRV01-restaurada`.
4. Mantenha política que gere novos endereços MAC se a VM original ainda opera na mesma rede. Preserve MAC somente para uma migração exclusiva e controlada, depois de confirmar que a origem não voltará a operar nesse segmento.
5. Se disponível, habilite importação de discos como VDI quando padronização local for desejada; o formato de entrada do appliance pode ser VMDK. Conversão não altera o sistema de arquivos convidado, mas consome tempo e espaço.
6. Clique em **Finish** e aguarde a cópia dos discos e o cadastro da VM. O tempo depende do tamanho e do armazenamento. [1]
7. Antes de ligar a VM, revise as configurações de rede e boot conforme a seção 8.

### 7.3 Por `VBoxManage`

No PowerShell no host de destino, primeiro faça uma execução de pré-visualização (`--dry-run`), que apresenta as configurações que seriam importadas sem efetuar a importação:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" import 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova' --dry-run
```

Examine a saída: ela deve identificar uma VM, nome compatível e discos esperados. O dry-run não substitui verificação do hash nem validação de compatibilidade.

Importe então para pasta e nome separados. A forma seguinte usa opções documentadas de importação. Ajuste os valores de CPU e RAM para os recursos da origem/destino e confirme a RAM em MB:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" import 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova' --vsys=0 --vmname='LAMP-SRV01-restaurada' --basefolder='C:\Users\<usuario-Windows>\VirtualBox VMs' --cpus=2 --memory=4096 --options=importtovdi
```

`--vsys=0` seleciona o primeiro sistema virtual do appliance; confirme o índice listado no dry-run se houver mais de uma VM. `--vmname` define o cadastro distinto, `--basefolder` aponta para pasta base de máquinas no host, `--cpus=2` solicita dois processadores virtuais, `--memory=4096` aloca 4096 MB e `--options=importtovdi` pede importação dos discos em VDI. Remova ou ajuste opções somente conforme necessidade real e suporte mostrado por `VBoxManage import --help`. O valor `<usuario-Windows>` é um marcador que precisa ser substituído pelo nome efetivo; PowerShell não interpreta esse placeholder literalmente como a pasta de usuário correta.

Confirme antes que a pasta base existe e é gravável. Para evitar espaço e escape de nomes, pode definir o diretório base efetivo em variável:

```powershell
PS> $vmBase = Join-Path $env:USERPROFILE 'VirtualBox VMs'
PS> New-Item -ItemType Directory -Force -Path $vmBase | Out-Null
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" import 'D:\VirtualBox\Appliances\LAMP-SRV01\LAMP-SRV01-2026-12-04.ova' --dry-run
```

Depois de verificar a prévia, execute a importação com `--basefolder="$vmBase"` e os parâmetros revisados. O output normal inclui progresso de importação e a definição de VM/discos; sucesso exige código de saída zero e registro visível na listagem. A sintaxe corrente de `import` e opções deve ser conferida no manual local. [5]

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" list vms
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" showvminfo 'LAMP-SRV01-restaurada'
```

Não execute a importação repetidamente após uma falha parcial sem inspecionar o cadastro e diretório de destino. Uma importação interrompida pode deixar arquivos parciais; confirme que não há VM em uso, remova apenas resíduos identificados e repita em diretório limpo.

## 8. Ajustes de hardware, rede e armazenamento

### 8.1 Hardware virtual

Antes do primeiro boot, abra **Settings** da VM restaurada. Ajuste memória para capacidade real do host, CPU sem exceder recursos razoáveis, firmware compatível com a instalação (BIOS ou EFI), ordem de boot e aceleração. Mantenha chipset, controladores e dispositivo de apontamento compatíveis quando não houver motivo para alterá-los. Mudar firmware ou controlador de disco pode tornar o SO não inicializável; registre a configuração anterior e faça mudança reversível, uma por vez.

O exemplo `--memory=4096 --cpus=2` não é requisito universal. Conserve a alocação de origem como ponto de partida e reduza/aumente com base na carga e capacidade do host. Nunca aumente CPU/RAM sem verificar limites da máquina física e outros convidados simultâneos.

### 8.2 Rede e duplicação

Defina **Settings > Network > Adapter 1** como uma opção intencional:

- **NAT:** apropriado para tráfego de saída do convidado; para alcançar um serviço do convidado pelo host, configure encaminhamento de portas explícito ou escolha outro modo.
- **Bridged Adapter:** coloca a VM na LAN física. Use somente em rede controlada, com autorização e IP/MAC válidos; a máquina pode ficar acessível a outros dispositivos da LAN.
- **Host-Only Adapter:** permite comunicação host-convidado sem exposição direta à LAN física; é adequado para laboratório fechado, mas não fornece por si só saída para Internet.

Se a origem continuar ativa no mesmo segmento, garanta novo MAC e identidade/IP não conflitantes. Não ligue simultaneamente duas cópias com mesmo IP estático `192.168.10.100`. O arquivo OVF não muda automaticamente o hostname e a configuração IP persistente do sistema. A forma de definir IP no AlmaLinux 9 é administrada por NetworkManager, mas endereço, gateway, DNS e nome da conexão dependem da topologia real; não aplique uma conexão inventada sem conferir `nmcli connection show` e a rede local. Para restauração isolada, comece com Host-Only/NAT e console local.

### 8.3 Armazenamento

Em **Settings > Storage**, confirme que o disco importado está ligado à porta correta do controlador e que não há mídia ISO inexistente ou caminho absoluto apontando para a origem. O uso de `--options=importtovdi` converte o disco importado para VDI; sem essa opção, VirtualBox usa o formato padrão de importação, em geral VMDK. [5]

Não remova discos ou controladores apenas por parecerem não usados. Verifique o caminho de cada disco, capacidade e associação na VM. Um appliance pode não empacotar ISO externa; anexe mídia somente quando disponível e licenciada. O disco importado deve residir no armazenamento local de destino e não depender do volume temporário de transferência.

## 9. Inicialização, integração e validação

### 9.1 Primeiro boot controlado

1. Confirme que a VM original está desligada ou isolada da rede para evitar colisões. Se ambas precisam operar em paralelo, altere IP/hostname e valide identidade antes de conectar à LAN.
2. Inicie a VM restaurada pelo botão **Start** em VirtualBox Manager. Observe a console e anote mensagens de boot, erros de dispositivo ou recuperação de filesystem.
3. Entre como `adminlab` pela console. Verifique edição, kernel, hostname, interface e rotas:

```bash
cat /etc/os-release
uname -r
hostnamectl
ip -brief address
ip route
sudo nmcli connection show --active
sudo lsblk -f
```

No AlmaLinux 9, `nmcli` consulta configurações de NetworkManager. `lsblk -f` verifica se os discos e sistemas de arquivos esperados estão presentes. Não substitua valores de rede sem consultar o administrador da sub-rede.

### 9.2 Testar comunicação host-convidado e serviços

A partir do Windows host, teste somente endereços realmente configurados. Exemplo ilustrativo para a topologia em que o host alcança `192.168.10.100`:

```powershell
PS> Test-NetConnection 192.168.10.100 -Port 22
PS> Test-NetConnection 192.168.10.100 -Port 80
PS> Test-NetConnection 192.168.10.100 -Port 443
```

`TcpTestSucceeded : True` indica que a conexão TCP foi estabelecida; `False` pode indicar modo de rede, rota, serviço parado ou firewall, não necessariamente defeito no appliance. Não teste portas de administração em redes públicas.

No convidado AlmaLinux 9, o usuário `adminlab` pode consultar serviços e logs. Comandos `sudo` precisam de privilégio administrativo:

```bash
sudo systemctl --no-pager --full status NetworkManager firewalld sshd httpd mariadb
sudo ss -lntup
sudo journalctl -b -p warning --no-pager
sudo journalctl -u NetworkManager -u firewalld -u sshd -u httpd -u mariadb --since today --no-pager
```

Unidades ausentes devem ser interpretadas à luz dos serviços efetivamente instalados. Para servidor web, confirme HTTP pelo host e pelo próprio convidado. O nome `wp.exemplo.test` é um placeholder: configure resolução local somente em laboratório. Um teste HTTP do convidado, se curl estiver disponível, é:

```bash
curl -I http://127.0.0.1/
```

Uma resposta HTTP (por exemplo, `200`, `301` ou `403` esperado pela política local) confirma comunicação com o servidor, mas não comprova funcionamento do WordPress ou acesso ao banco. Faça os testes funcionais próprios da aplicação e consulte `/var/log/httpd/` e o journal para erros. Não abra portas de administração só para contornar problema de conectividade.

### 9.3 Critérios de aprovação

A recuperação é aprovada quando: o checksum coincide; manifesto é aceito; importação termina sem erro; discos são identificados; VM inicializa sem reparo inesperado; hostname e identidade são os previstos; rede não conflita; SSH e aplicação respondem apenas nos escopos esperados; banco e conteúdo são íntegros; logs não mostram falha crítica nova; a VM restaurada consegue ser desligada e iniciada novamente com sucesso.

Se a cópia for uma recuperação, execute verificações de integridade da aplicação e compare dados críticos com backup lógico independente. A simples tela de login do Linux não confirma consistência do banco nem dos arquivos do WordPress.

## 10. Backup, restauração e manutenção

### 10.1 Política de backup

Use pelo menos uma cópia do appliance em armazenamento separado da máquina original e mantenha hash verificado. Criptografe volume ou contêiner de backup conforme a política da organização, limite acesso, registre data, versão do VirtualBox, sistema convidado, responsável e resultado do teste de restauração. O OVA contém potencialmente credenciais e bases de dados em claro; hash não é criptografia.

Faça backups próprios e consistentes da base de dados, arquivos de aplicações, uploads, configurações, certificados e material necessário à recuperação. Guarde segredos separadamente, com controle de acesso e rotação. Exportação OVF é útil para recuperação de configuração e disco completo, mas não é retenção histórica de snapshots nem backup incremental.

### 10.2 Teste de restauração

Periodicamente copie o appliance para host ou diretório de teste, confira SHA-256, importe com nome exclusivo e NIC Host-Only ou desligada. Valide boot, armazenamento, integridade da aplicação e recuperação dos dados. Não coloque uma réplica com o mesmo hostname/IP/MAC da produção no mesmo segmento. Registre tempo de recuperação e dependências externas que precisem ser reconstruídas.

### 10.3 Parada, reinício e registro operacional

No convidado AlmaLinux 9, `sudo systemctl poweroff` faz encerramento limpo; use VirtualBox Manager para iniciar de novo após ajustes. Para reinício do sistema convidado, execute no console/SSH como `adminlab`:

```bash
sudo systemctl reboot
```

O comando reinicia o SO convidado e exige `sudo`. Não use **Reset** como substituto do reboot normal, pois equivale a interromper abruptamente a VM.

No host Windows, registre inventário e estado da VM:

```powershell
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" showvminfo 'LAMP-SRV01-restaurada'
PS> & "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" list runningvms
```

As mensagens de import/export ficam no terminal ou na interface acionada; preserve a saída de erro e horário para auditoria. Dentro do AlmaLinux, use `journalctl` e logs do serviço para diagnosticar falhas de boot e aplicação. Refaça exportação após mudanças significativas de sistema, configuração ou conteúdo, usando nova versão/data do pacote; não sobrescreva a única cópia conhecida como válida.

## 11. Segurança

- Não envie OVA/OVF por e-mail ou armazenamento público sem autorização e proteção apropriada. Aplique criptografia em repouso e em trânsito e ACLs mínimas.
- Não inclua senhas reais, tokens ou chaves em nomes de arquivo, descrições OVF, linha de comando, scripts compartilhados ou documentação. Proteja hashes e logs de inventário quando revelarem metadados sensíveis.
- Nunca exponha Webmin (normalmente TCP 10000), SSH, banco de dados TCP 3306 ou interfaces de administração diretamente à Internet. Restrinja administração a Host-Only/VPN/rede de gestão com firewall e autenticação forte; SFTP deve ser preferido a FTP sem criptografia.
- Em laboratório, use dados sintéticos e rede isolada. Em produção, exija processo de mudança, janela, aprovação de segurança, cópia consistente, teste de recuperação, plano de retorno, gestão de chaves e política de retenção.
- Ao importar appliance recebido de terceiro, valide procedência e hash por canal confiável, examine configurações de rede e hardware antes do primeiro boot e inicialize-o numa rede isolada. O manifesto não é assinatura digital.
- Não habilite interfaces em Bridge em rede corporativa sem autorização e sem verificar duplicação de MAC/IP. Desligue a cópia de recuperação antes de reconectar a origem.
- Atualize o VirtualBox pelo canal oficial e mantenha sistema convidado dentro de ciclo de suporte. Exportar CentOS 7 não remove sua condição EOL nem o torna apto para produção. [2] [3] [4]

## 12. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Exportação informa que a VM está inacessível/em uso | VM em execução, estado salvo ou processo VirtualBox mantendo lock | Confira estado no Manager e `showvminfo`; identifique processo/estado no host | Faça desligamento limpo com `sudo systemctl poweroff`, aguarde `Powered Off` e tente novamente. Não apague arquivos `.vbox` ou locks manualmente enquanto VirtualBox estiver ativo. |
| Sem espaço durante exportação/importação | OVA comprimido menor que os discos descompactados; pouco espaço temporário | `Get-PSDrive D` e propriedades de diretórios; acompanhe volume usado | Libere ou escolha volume com espaço para pacote, discos extraídos e cópia adicional. Não interrompa operação removendo arquivos ainda abertos. |
| Manifesto/hash incompatível | Arquivo truncado, alteração de componente, transferência corrompida ou nomes modificados | Recalcule SHA-256 do OVA; compare manifesto; preserve log de importação | Não ignore a divergência. Recopie do original confiável ou reexporte; mantenha todos componentes OVF juntos e inalterados. |
| Importação falha por versão/formato OVF | Perfil OVF ou seção não suportada pelo importador, formato mais novo ou metadados de terceiro | Leia mensagem completa; consulte manual da versão origem/destino e `VBoxManage import --help` | Atualize para versão compatível ou reexporte pelo VirtualBox em OVF 1.0 (`--ovf10`) após teste; importador pode ignorar extensões OVF específicas. Não altere XML sem conhecimento do formato. |
| VM importada não aparece na lista | Importação interrompida, pasta base incorreta ou erro de cadastro | `VBoxManage list vms`; examine diretório e saída do comando | Confirme código de saída e resíduos. Reimporte para diretório limpo e distinto apenas depois de confirmar que não há cadastro/VM válida. |
| VM inicia sem rede ou não alcança host | Adaptador desconectado, modo NAT/Host-Only/Bridge inadequado, interface convidada mudou | Confira Settings > Network; `ip -brief address`, `ip route`, `nmcli connection show --active` | Selecione modo que atende o requisito, conecte adaptador e ajuste perfil NetworkManager conforme a interface/rede reais. Não suponha que IP estático de origem pertença à nova LAN. |
| Conflito de IP ou MAC ao ligar clone e origem | Mesmo endereço estático ou MAC preservado no mesmo segmento | Verifique IP de ambas e configuração do adaptador; analise ARP/alertas da rede | Desligue uma das VMs, gere MAC novo e atribua IP/hostname distintos à cópia antes de conectá-la à rede compartilhada. |
| Importou, mas falha ao iniciar com erro de disco/controlador | Disco não copiado/anexado ou controlador/firmware alterado | VirtualBox > Settings > Storage/System; `showvminfo` | Confirme caminho do disco e controlador originais; reanexe disco correto sem formatar. Reimporte se faltar arquivo necessário. Evite alternar BIOS/EFI ou controlador sem plano. |
| SSH/HTTP inacessível embora VM inicialize | Firewall, serviço inativo, endereço errado ou rede sem rota | `systemctl status`, `ss -lntup`, `journalctl`; `Test-NetConnection` no host | Corrija primeiro NIC, endereço e serviço; libere somente portas necessárias no firewall e escopo mínimo. Não desative firewall como solução permanente. |
| OVA íntegro, mas aplicação apresenta erro/dados antigos | Exportação capturou estado anterior; dependências externas ou inconsistência não detectada | Revise hora de backup, logs de aplicação/DB e cópia lógica | Refaça backup consistente e exportação após pausar gravações; restaure banco/arquivos por procedimento da aplicação. Valide dados além do boot. |
| OVA rejeitado após mover/renomear arquivos OVF | Componentes separados não estão no mesmo diretório ou manifesto referencia nomes antigos | Liste arquivos e leia log de importação | Restaure os nomes e diretório originais, transfira conjunto completo; se renomeação for necessária, reexporte para gerar novo descritor e manifesto. |

## 13. Checklist de conclusão

- [x] Confirmei versão do VirtualBox no host de origem e consultei o manual da mesma geração.
- [x] Identifiquei corretamente o convidado. AlmaLinux 9 é a linha principal; CentOS Linux 7 está marcado como EOL histórico.
- [x] Conferi estado, discos, rede e serviços da VM antes da exportação.
- [x] Pausei gravações e encerrei o convidado com `systemctl poweroff`.
- [x] Escolhi OVA ou conjunto OVF conforme necessidade e habilitei manifesto.
- [x] A exportação terminou sem erro; os componentes esperados existem e têm tamanho plausível.
- [x] Registrei SHA-256 do OVA ou verifiquei manifesto e preservei todos componentes OVF juntos.
- [x] Transferi o pacote por canal aprovado e confirmei hash no destino.
- [x] Executei dry-run quando usei `VBoxManage import` e revi nome, CPU, memória, discos e diretório.
- [x] Importei sem sobrescrever outra VM; ajustei storage e MAC/rede antes do primeiro boot.
- [x] Iniciei em rede controlada e verifiquei SO, kernel, discos, interface, rota e hostname.
- [x] Testei SSH/HTTP somente nos escopos necessários e revisei serviços/journals/logs.
- [x] Validei aplicação e dados com testes próprios, não apenas o boot do sistema.
- [x] Registrei versão, data, caminho, hash, responsável e resultado do teste de restauração.
- [x] Guardei cópia independente e protegida; não expus credenciais nem serviços administrativos.

## 14. Referências

- https://www.virtualbox.org/manual/topics/working-with-vms.html "Oracle VirtualBox User Guide 7.2 — Importing and Exporting Virtual Machines"
- https://www.centos.org/centos-linux/ "CentOS Project — CentOS Linux end-of-life dates"
- https://wiki.almalinux.org/FAQ.html "AlmaLinux OS Wiki — Frequently Asked Questions and release end of life"
- https://www.virtualbox.org/wiki/Downloads "Oracle VirtualBox — Downloads, platform packages and User Guide"
- https://www.virtualbox.org/manual/topics/vboxmanage.html "Oracle VirtualBox User Guide 7.2 — VBoxManage export and import"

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
