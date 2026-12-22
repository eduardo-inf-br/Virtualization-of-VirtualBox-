# Capítulo 02 — Instalação do VirtualBox no Windows 10/11

**Data de elaboração:** 2026-12-04  
**Plataforma:** Windows 10/11 x86_64, Oracle VM VirtualBox 7.2.x  
**Máquina de referência:** `LAMP-SRV01` (VM Linux x86_64)

## Sumário

1. [Identificação e resultado](#1-identificação-e-resultado)
2. [Conceitos e componentes](#2-conceitos-e-componentes)
3. [Requisitos técnicos](#3-requisitos-técnicos)
4. [Planejamento do laboratório](#4-planejamento-do-laboratório)
5. [Procedimento operacional](#5-procedimento-operacional)
6. [Segurança](#6-segurança)
7. [Integração com o ambiente](#7-integração-com-o-ambiente)
8. [Validação, testes e logs](#8-validação-testes-e-logs)
9. [Administração, manutenção e recuperação](#9-administração-manutenção-e-recuperação)
10. [Troubleshooting](#10-troubleshooting)
11. [Checklist de conclusão](#11-checklist-de-conclusão)
12. [Referências](#12-referências)

## 1. Identificação e resultado

Este capítulo descreve a preparação do computador Windows 10/11, a instalação do Oracle VM VirtualBox, a configuração inicial de armazenamento e rede e a integração básica entre hospedeiro e máquina virtual. Inclui verificações de VT-x/AMD-V, Extension Pack, pastas compartilhadas, Guest Additions e uso inicial do `VBoxManage`.

Ao final, o VirtualBox deve estar instalado e iniciando sem erro; o hospedeiro deve reconhecer a virtualização de hardware; e o administrador deve conseguir criar ou iniciar `LAMP-SRV01`, verificar as redes virtuais e administrar a VM pelo VirtualBox Manager ou pela linha de comando. Este capítulo não instala o Linux convidado nem configura seus serviços.

## 2. Conceitos e componentes

O Windows hospedeiro executa o VirtualBox e mantém os arquivos de configuração e discos das VMs. Uma VM recebe CPU, memória, controladores, discos e interfaces de rede virtuais. A extensão de virtualização do processador (Intel VT-x ou AMD-V) permite executar instruções privilegiadas do sistema convidado com suporte do hardware. Ela deve estar habilitada no firmware UEFI/BIOS; o nome do ajuste varia por fabricante [1] [2].

O pacote base do VirtualBox para Windows x86_64 contém o gerenciador e os drivers necessários aos recursos instalados. Drivers de rede Bridged e Host-only são componentes instaláveis do host; aceitar avisos de instalação de driver é necessário para que os recursos correspondentes funcionem. O Extension Pack é opcional e separado: oferece recursos adicionais, não é requisito para iniciar uma VM Linux comum, e possui licença distinta do pacote base [3] [4].

As **Guest Additions** são instaladas dentro do sistema convidado, e não no Windows hospedeiro. Elas fornecem drivers e serviços de integração, como ajuste de resolução e pastas compartilhadas. Convém manter sua versão alinhada à versão do VirtualBox no host [5].

## 3. Requisitos técnicos

| Item | Requisito ou recomendação |
|---|---|
| Hospedeiro | Windows 10 ou Windows 11 x86_64, atualizado e ainda dentro do ciclo de suporte aplicável; o manual de instalação lista essas combinações para hosts Windows x86_64 [2]. |
| Processador | CPU x86_64 compatível com VT-x (Intel) ou AMD-V/SVM (AMD), habilitado em UEFI/BIOS. CPUs Intel host devem possuir SSE2 segundo o manual [2]. |
| Memória | Não há um valor único que sirva a todos os convidados. Para o laboratório, recomenda-se host com 8 GB ou mais e reservar RAM ao Windows. A memória atribuída à VM deixa de estar disponível ao host enquanto a VM estiver ativa. |
| Armazenamento | Espaço livre para o programa, discos virtuais, snapshots e cópias. Para o laboratório, reserve no mínimo 60 GB livres; um VDI dinâmico cresce conforme os dados, até o limite virtual definido. |
| Conta | Conta Windows com privilégios de administrador para instalar o programa e os drivers. Uso cotidiano da VM pode ser feito por usuário padrão. |
| Rede | Driver de rede VirtualBox necessário se for usar Bridged ou Host-only. NAT costuma atender acesso de saída sem acesso de entrada direto à VM. |
| Sistema convidado | VM planejada como Linux x86_64. A compatibilidade concreta depende da versão do VirtualBox e do sistema convidado; conferir a lista no manual da versão escolhida [2]. |

**Hyper-V e recursos dependentes:** a Microsoft documenta que Hyper-V, Memory Integrity (Integridade da memória) e Credential Guard podem impedir aplicações de virtualização de terceiros de usar VT-x/AMD-V diretamente ou fazê-las operar em modo mais lento [6]. O comportamento depende das versões do Windows e do VirtualBox. Não desative Hyper-V, VBS, Integridade da memória ou Credential Guard como primeira tentativa: isso reduz proteções ou pode afetar WSL2, Sandbox, subsistema de virtualização e políticas corporativas. Se houver conflito, consulte o administrador do equipamento, avalie a prioridade dos recursos e teste após reinicialização, documentando as alterações.

## 4. Planejamento do laboratório

### 4.1 Arquitetura

```mermaid
flowchart LR
  H[Windows 10/11 x86_64] --> VB[VirtualBox 7.2.x]
  VB --> VM[LAMP-SRV01 Linux x86_64]
  H <-->|NAT ou Host-only| VM
  H --> SH[Diretório compartilhado opcional]
  SH --> VM
  VM -->|SSH/SFTP e HTTP conforme firewall do convidado| H
```

NAT permite à VM iniciar conexões para fora usando a conexão do host; por padrão não disponibiliza a VM diretamente a outros equipamentos. Bridged conecta a interface virtual à rede física e pode permitir acesso de outros dispositivos, sujeito ao roteador e firewall. Host-only cria uma rede privada entre host e VMs, sem saída externa por si só [7].

### 4.2 Convenções e caminhos

Adote caminhos sem sincronização automática em nuvem e com espaço em disco suficiente:

| Conteúdo | Caminho sugerido no Windows |
|---|---|
| Aplicação VirtualBox | `C:\Program Files\Oracle\VirtualBox\` |
| Diretório padrão das VMs | `%USERPROFILE%\VirtualBox VMs\` |
| Diretório recomendado de máquinas deste laboratório | `D:\VirtualBox\VMs\` (ajuste a unidade caso não exista) |
| Mídias ISO | `D:\VirtualBox\ISO\` |
| Exportações e cópias | `E:\VirtualBox\Backup\` ou outro volume físico dedicado |
| Pasta de troca, se necessária | `C:\VM-Exchange\` |

A instalação do programa e o diretório das VMs são coisas distintas. A alteração do diretório padrão em **File/Arquivo > Preferences/Preferências > General/Geral > Default Machine Folder/Pasta padrão de máquinas** só afeta novas VMs. Não mova manualmente uma VM registrada: use o gerenciador de mídias e o processo de movimentação oferecido pela interface, ou desligue e documente a mudança antes de ajustar os caminhos.

### 4.3 Rede e portas

| Uso | Configuração ou porta | Exposição recomendada |
|---|---|---|
| Administração do host | VirtualBox Manager e `VBoxManage` locais | Somente administradores do Windows. |
| NAT convidado | Sem encaminhamento configurado | Acesso de saída do convidado; não criar encaminhamento desnecessário. |
| SSH/SFTP de laboratório | TCP 22 no convidado | Acesso apenas do host ou rede confiável; serviço configurado nos capítulos do Linux. |
| HTTP de laboratório | TCP 80 no convidado | Restringir a rede de laboratório; não publicar sem necessidade. |
| Host-only | Adaptador virtual, sub-rede privada escolhida no Gerenciador de Rede | Não roteada para rede física por padrão. |
| Pasta compartilhada | Recurso de integração local | Compartilhar somente diretório dedicado, sem dados pessoais ou segredos. |

O exemplo de rede deste capítulo não fixa IP da VM, pois essa configuração pertence ao capítulo de rede do convidado. Em Host-only, consulte o endereço e a máscara efetivamente atribuídos no **Tools/Ferramentas > Network/Rede > Host-only Networks**; evite escolher faixa que conflite com VPN, LAN ou outras redes virtuais.

## 5. Procedimento operacional

### 5.1 Verificar o Windows, arquitetura e virtualização

1. No Windows, abra **Configurações > Sistema > Sobre** e confirme a edição e arquitetura. O VirtualBox 7.2 para Windows x86_64 requer host x86_64; instalações ARM seguem limitações distintas e experimentais no manual [2].
2. Abra o Gerenciador de Tarefas (`Ctrl`+`Shift`+`Esc`), selecione **Desempenho > CPU** e observe **Virtualização**. O resultado desejado é **Habilitada**.
3. Para obter fabricante/modelo, abra **Informações do Sistema** (`msinfo32`) ou use PowerShell padrão, sem elevação:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model, SystemType
Get-CimInstance Win32_Processor | Select-Object Name, VirtualizationFirmwareEnabled
```

Esses comandos consultam fabricante/modelo e indicador de virtualização do firmware. `VirtualizationFirmwareEnabled` deve ser `True` quando reportado corretamente; a interface do Gerenciador de Tarefas e o firmware também devem ser verificados. Se o resultado for falso, prossiga ao UEFI/BIOS.

### 5.2 Habilitar VT-x ou AMD-V no UEFI/BIOS

1. Salve o trabalho e identifique fabricante/modelo do computador. As telas e nomes mudam entre fabricantes; não altere parâmetros não relacionados.
2. Para abrir as opções de firmware pelo Windows 11: **Configurações > Sistema > Recuperação > Inicialização avançada > Reiniciar agora > Solução de problemas > Opções avançadas > Configurações de Firmware UEFI > Reiniciar**. No Windows 10, a recuperação fica em **Atualização e Segurança > Recuperação**. O percurso pode variar segundo fabricante [1].
3. No firmware, habilite a opção identificada como **Intel Virtualization Technology**, **Intel VT-x**, **SVM Mode**, **AMD-V** ou equivalente. Não confunda com VT-d/IOMMU: essa opção não substitui VT-x/AMD-V.
4. Salve e saia conforme a instrução do fabricante. Após iniciar o Windows, verifique novamente **Gerenciador de Tarefas > Desempenho > CPU > Virtualização: Habilitada**.

> [!WARNING]
> Alterações incorretas no firmware podem impedir a inicialização ou alterar a segurança do computador. Consulte a documentação do fabricante; não desligue Secure Boot por rotina para habilitar virtualização [1].

### 5.3 Baixar o instalador e conferir autenticidade/integridade

1. Acesse somente a página oficial de downloads [3]. Selecione **Windows hosts** para Windows x86_64. No momento da redação, a página apresenta a família **VirtualBox 7.2.22**; versões podem mudar, portanto confirme versão, requisitos e notas de versão na página oficial antes de cada implantação [3].
2. Baixe também a soma SHA-256 oficial correspondente, indicada na página de downloads. Guarde o instalador e o arquivo de soma em `D:\VirtualBox\Downloads\` (crie a pasta no Explorador, se necessário).
3. No PowerShell, substitua os caminhos pelos nomes realmente baixados:

```powershell
Get-FileHash -Algorithm SHA256 "D:\VirtualBox\Downloads\VirtualBox-7.2.22-175245-Win.exe"
```

Compare o valor da coluna `Hash`, caractere por caractere, com a soma SHA-256 oficial da mesma versão [3]. Se não houver correspondência, não execute o arquivo; baixe novamente pelo site oficial. Não valide um instalador com soma de versão diferente.
4. Opcionalmente, confira **Propriedades > Assinaturas Digitais** do executável e confirme que a assinatura é válida e pertence à Oracle. A assinatura complementa, mas não substitui, a origem oficial e a comparação SHA-256.

O número de versão, revisão, nome de arquivo e checksum são mutáveis; não copie cegamente o exemplo. Use exatamente os dados da página oficial consultada no dia da instalação.

### 5.4 Instalar o pacote base

1. Feche aplicações que possam usar interfaces de rede ou dispositivos USB. Execute o instalador baixado com clique duplo e aceite a solicitação de elevação UAC por uma conta administradora do computador.
2. No assistente, mantenha a pasta de instalação padrão `C:\Program Files\Oracle\VirtualBox\`, a menos que haja uma razão operacional para alterá-la. Selecione componentes de rede/USB necessários ao uso planejado. Bridged e Host-only precisam de seus drivers correspondentes. O manual descreve componentes e opções de instalação Windows [2].
3. Leia os avisos sobre redefinição temporária de interfaces de rede. Salve transferências e trabalhos; durante a instalação, a rede pode ser interrompida por alguns instantes.
4. Quando o Windows solicitar autorização para instalar drivers Oracle/VirtualBox, confirme a instalação se o pacote foi baixado da fonte oficial e a assinatura for válida. Recusar os drivers pode deixar componentes como Bridged ou Host-only indisponíveis.
5. Conclua o assistente. Reinicie o Windows se solicitado, principalmente após a instalação de drivers.
6. Inicie **Oracle VM VirtualBox** pelo menu Iniciar. Confirme que a janela do Manager abre sem erro.

Se for necessária instalação em diretório não padrão, o manual impõe requisitos de ACL aos diretórios ancestrais. Prefira o caminho padrão; não instale em diretórios de permissões permissivas/inseguras ou em compartilhamento de rede [2].

### 5.5 Instalar o Extension Pack (opcional)

O Extension Pack não é obrigatório para as funções básicas deste capítulo. Antes de instalar, confirme necessidade funcional e leia a licença PUEL vigente. A página oficial declara que o pacote base é GPLv3, enquanto o Extension Pack é separado, sob termos próprios para uso pessoal/educacional e também disponível sob termos comerciais/empresariais [3]. Não presuma que “gratuito para baixar” autoriza uso comercial. Organizações devem verificar e aceitar os termos comerciais adequados.

1. Na mesma página oficial de downloads, localize o Extension Pack da **mesma versão exata** do VirtualBox instalado. Baixe o `.vbox-extpack` oficial e, quando publicada, confira sua soma SHA-256 [3].
2. No VirtualBox Manager, abra **Tools/Ferramentas > Extension Pack Manager/Gerenciador de Pacotes de Extensão**, escolha **Install/Instalar**, selecione o arquivo e leia/aceite os termos apenas se autorizado.
3. Verifique a instalação em **File/Arquivo > Tools/Ferramentas > Extension Pack Manager**: o nome e versão devem corresponder ao pacote instalado. Também é possível executar:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list extpacks
```

O comando consulta Extension Packs reconhecidos. Resultado esperado: o pacote listado e versão compatível com o VirtualBox. Se não houver recurso que dependa dele, deixe-o ausente em vez de instalar software/licença desnecessários.

### 5.6 Configurar diretórios padrão e armazenamento

1. Crie diretórios no Explorador, por exemplo `D:\VirtualBox\VMs`, `D:\VirtualBox\ISO` e `E:\VirtualBox\Backup`. A unidade deve existir, ter espaço e permanecer conectada; evite pastas temporárias e diretórios sincronizados.
2. No Manager, acesse **File/Arquivo > Preferences/Preferências > General/Geral > Default Machine Folder/Pasta padrão de máquinas**, selecione `D:\VirtualBox\VMs` e confirme. Se não houver unidade D:, escolha um caminho local equivalente, como `%USERPROFILE%\VirtualBox VMs`.
3. Ao criar `LAMP-SRV01`, escolha tipo Linux e distribuição/versão mais próxima da ISO a usar, arquitetura x86_64, tipo de firmware adequado ao sistema, memória compatível com a capacidade do host e disco VDI. Defina o disco virtual com limite compatível com o plano do convidado. Um VDI dinamicamente alocado economiza espaço inicialmente, mas pode crescer até o limite configurado; reserva fixa ocupa o espaço alocado desde o começo.
4. Não coloque snapshots, discos nem arquivos de configuração em diretório de backup que será removido ou desconectado durante a execução. O formato do disco e controladores serão definidos no capítulo de criação/instalação da VM.

### 5.7 Configurar redes NAT, Bridged e Host-only

A topologia pode ser alterada por VM, em **Settings/Configurações > Network/Rede**. Desligue a VM antes de alterar adaptadores para evitar resultados ambíguos.

- **NAT (padrão recomendado para início):** selecione **Adapter 1 > Enable Network Adapter > Attached to: NAT**. O convidado pode iniciar conexões para fora por meio do host. Conexões iniciadas de fora não chegam ao convidado sem regra de encaminhamento explícita. Não crie encaminhamentos de portas salvo necessidade e restrinja-os ao host quando possível.
- **Bridged Adapter (adaptador em ponte):** selecione **Attached to: Bridged Adapter** e escolha a interface física correta (Ethernet ou Wi-Fi). A VM aparece na rede física e obtém conectividade segundo DHCP/políticas da LAN. Isso amplia a superfície de exposição; em Wi-Fi, VPNs e redes corporativas, o funcionamento pode ser limitado. Não use em rede alheia sem autorização.
- **Host-only Adapter:** em **Tools > Network > Host-only Networks**, crie uma rede host-only, mantendo a faixa sugerida pelo ambiente ou selecionando uma sub-rede privada que não conflite com LAN/VPN. Na configuração da VM, habilite o adaptador e escolha a rede host-only criada. Isso permite comunicação entre host e convidado sem expor diretamente a VM à LAN. O acesso à Internet não é fornecido por Host-only isoladamente.

Para `LAMP-SRV01`, adote inicialmente **Adapter 1: NAT** para atualizações de saída durante a instalação do sistema convidado. Se precisar de acesso host→VM sem encaminhamento, acrescente **Adapter 2: Host-only** e configure os endereços no sistema convidado no capítulo apropriado. Evite Bridged, salvo requisito de acessibilidade na LAN e aprovação do responsável pela rede. A semântica e os tipos de rede estão documentados no manual [7].

### 5.8 Configurar uma pasta compartilhada

Pasta compartilhada é conveniência de laboratório, não substitui backup nem transferência autenticada. Primeiro crie no host uma pasta dedicada, por exemplo `C:\VM-Exchange\LAMP-SRV01`. Não compartilhe a raiz do perfil do usuário, diretórios de credenciais, chaves privadas ou dados pessoais.

1. Instale e reinicie o sistema convidado antes da configuração das Guest Additions (próxima seção).
2. Com a VM desligada, abra **Settings/Configurações > Shared Folders/Pastas Compartilhadas > Add/Adicionar**. Selecione o caminho `C:\VM-Exchange\LAMP-SRV01`; use nome de compartilhamento simples `exchange`; marque **Auto-mount/Montagem automática** apenas se necessário. **Make Permanent/Tornar permanente** mantém a configuração após desligamentos.
3. Deixe **Read-only/Somente leitura** habilitado quando o convidado só precisa consumir arquivos. Desabilite-o apenas se a VM precisar gravar e se o conteúdo for confiável.
4. No Linux convidado, Guest Additions e permissões do grupo `vboxsf` são necessárias para acesso usual. A localização automática pode variar conforme distribuição/versão; valide no convidado e configure montagem conforme o manual e o sistema operacional. Não presuma um caminho Linux específico antes de instalar o convidado. No Windows convidado, o compartilhamento pode ser acessado por `\\VBOXSVR\exchange`.

A funcionalidade de pastas compartilhadas e seus requisitos são explicados no manual oficial [5]. Nunca execute na VM arquivos recebidos por pasta compartilhada sem verificação antimalware e de origem.

### 5.9 Instalar Guest Additions no convidado Linux

Guest Additions só fazem sentido após o sistema operacional convidado estar instalado. A imagem ISO acompanha o VirtualBox e normalmente está em `C:\Program Files\Oracle\VirtualBox\VBoxGuestAdditions.iso` [5].

1. Inicie a VM e entre no Linux convidado com uma conta administrativa autorizada.
2. No menu da janela da VM, escolha **Devices/Dispositivos > Insert Guest Additions CD Image/Inserir Imagem de CD dos Adicionais para Convidado**. Se a opção não estiver disponível, use **Devices > Optical Drives > Choose/Create a Disk Image** e selecione o ISO citado acima [5].
3. Para distribuições Linux que constroem módulos externos, instale os pré-requisitos de compilação e cabeçalhos do kernel de acordo com o gestor de pacotes e a versão daquela distribuição. Este passo pertence à distribuição convidada; não use comandos de Windows ou de outra família Linux.
4. Monte o CD no convidado, localize `VBoxLinuxAdditions.run` e execute-o como `root` conforme o manual:

```bash
sudo sh ./VBoxLinuxAdditions.run
```

O comando deve ser executado no diretório do CD montado; `sudo` eleva privilégios. Resultado esperado: instalação dos módulos/serviços sem erro fatal. Reinicie o convidado e confirme os recursos disponíveis. Se a distribuição ou política não permitir `sudo`, use sessão administrativa equivalente.
5. No Linux convidado, verifique módulos e estado conforme o manual da versão. Examine saída da instalação e logs do sistema. Após atualização do kernel, pode ser necessário reconstruir os módulos. Atualize Guest Additions usando o ISO correspondente ao VirtualBox instalado; crie snapshot antes de substituir instalações preexistentes [5].

> [!NOTE]
> Em CentOS Linux 7, encerrado em 30-06-2024, não se deve tratar a instalação como linha suportada atual. Essa distribuição é apenas histórica; para continuidade do laboratório, use uma versão suportada, como AlmaLinux 9, e siga os procedimentos próprios daquela geração. A instalação das Guest Additions deve obedecer aos pré-requisitos e políticas da distribuição específica; este capítulo não mistura comandos de pacotes entre gerações.

### 5.10 Utilizar VBoxManage

`VBoxManage` é a interface de linha de comando do host para administrar o VirtualBox; no Windows, o executável padrão é `C:\Program Files\Oracle\VirtualBox\VBoxManage.exe` [8]. Abra **PowerShell** como usuário que possui/registrou as VMs. Elevação administrativa não é necessária para as consultas comuns; use privilégios elevados apenas quando a operação e o Windows solicitarem.

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $VBox --version
& $VBox list vms
& $VBox list runningvms
```

`--version` informa a versão da ferramenta; `list vms` lista VMs registradas e UUIDs; `list runningvms` lista as que estão em execução. Resultado esperado: versão igual à instalada e `LAMP-SRV01` na lista se já criada. Se nenhuma VM foi criada, lista vazia é normal.

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $VBox showvminfo "LAMP-SRV01"
```

`showvminfo` exibe configuração registrada e estado da VM. Use o nome entre aspas. Confirme que caminho, adaptadores e estado correspondem ao planejado.

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $VBox startvm "LAMP-SRV01" --type gui
```

`startvm` inicia a VM com interface gráfica (`gui`). Execute apenas se a VM estiver desligada. Resultado esperado: janela da VM aberta. Se o nome não existir, consulte `list vms` e corrija o identificador. Não use `controlvm poweroff` para desligar normalmente: equivale a cortar energia e pode causar perda de dados; prefira desligamento pelo sistema convidado ou `acpipowerbutton` quando ACPI estiver funcional [8].

Para descobrir sintaxe de subcomando na versão instalada, use:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" help
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" help list
```

A saída da ajuda local é autoritativa para opções implementadas na versão instalada. Não execute comandos copiados de versões diferentes sem conferir o manual correspondente.

## 6. Segurança

- Baixe binários somente de `virtualbox.org`/`download.virtualbox.org`. Verifique SHA-256 e assinatura digital antes da execução [3].
- Instale com conta administradora somente durante a instalação; opere diariamente com uma conta Windows de privilégios mínimos. Não compartilhe credenciais de administrador.
- O Extension Pack tem termos diferentes do pacote base. Leia a licença PUEL e obtenha autorização/licença apropriada para uso organizacional ou comercial [3].
- Mantenha Windows, VirtualBox e Extension Pack atualizados de forma coordenada. Leia notas de versão e faça backup das VMs antes de atualizar.
- Prefira NAT ou Host-only para laboratório isolado. Bridged pode expor serviços da VM à rede física; firewall do convidado deve permitir apenas o estritamente necessário.
- Não publique nem encaminhe portas administrativas (SSH, Webmin, interfaces de gestão) ou portas de banco de dados para Internet. Não inclua senhas, tokens, chaves privadas ou credenciais reais em pastas compartilhadas, scripts, capturas, snapshots ou exportações.
- Proteja a pasta de VMs com ACLs NTFS restritas ao usuário e administradores necessários. Criptografia de volume (por exemplo, BitLocker quando disponível e administrado) protege dados em repouso, mas não substitui backup.
- Em ambiente corporativo, não desligue Hyper-V/VBS/Integridade da memória/Credential Guard sem avaliação de segurança e autorização. São recursos que a Microsoft identifica como dependentes de Hyper-V [6].

**Laboratório versus produção:** esta configuração serve a ensaios isolados, formação e desenvolvimento. Uma VM de laboratório em PC pessoal não constitui automaticamente infraestrutura de produção: faltam alta disponibilidade, monitoramento, controle formal de mudanças, backup externo testado e suporte dimensionado. Em produção, planeje plataforma, licenças, rede, proteção, RPO/RTO e recuperação com responsáveis técnicos; não exponha serviços administrativos diretamente.

## 7. Integração com o ambiente

A configuração proposta mantém uma interface NAT para atualizações de saída e permite adicionar Host-only para administração a partir do próprio Windows. Acesso SSH/SFTP, HTTP ou Webmin só existirá se os serviços forem instalados e iniciados no convidado e se o firewall do sistema convidado permitir a origem/porta. Esses serviços não são instalados pelo VirtualBox.

O Extension Pack não habilita compartilhamento de arquivos por si só: pastas compartilhadas dependem das Guest Additions e de permissões do convidado. Para transferências administrativas, prefira SFTP em rede controlada; para troca pontual no laboratório, use diretório dedicado, com acesso restrito e somente leitura quando possível. Use IP e portas efetivamente configurados no convidado, sem assumir que DHCP manterá o mesmo endereço.

## 8. Validação, testes e logs

### 8.1 Testes no host

Execute em PowerShell:

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $VBox --version
& $VBox list hostinfo
& $VBox list vms
```

A primeira linha deve informar a versão instalada; `list hostinfo` apresenta informações do host reconhecidas pelo VirtualBox; `list vms` lista as VMs registradas. Confirme que a VM aparece, se já foi criada. Para conferir adaptadores host-only registrados:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list hostonlyifs
```

A saída lista interfaces host-only existentes; nenhuma interface é esperada se nenhuma foi criada. Confirme ainda no Gerenciador de Tarefas que virtualização está habilitada e no Manager que a VM pode ser iniciada.

### 8.2 Teste de inicialização

Inicie `LAMP-SRV01` pelo Manager ou pelo comando `startvm` acima. Confirme que o sistema convidado chega ao login, que o estado no Manager é **Running/Em execução**, e que não surge erro de VT-x/AMD-V. Faça desligamento gracioso pelo menu do sistema convidado. Não use reset ou poweroff como teste de rotina.

### 8.3 Logs para diagnóstico

Cada VM mantém um diretório próprio (por padrão dentro da pasta da VM). O log principal de execução é `Logs\VBox.log`; logs anteriores podem aparecer rotacionados como `VBox.log.1` e similares. No Manager, selecione a VM e use **Show Log/Mostrar Log** ou abra o arquivo com editor de texto depois de desligar a VM. Preserve o log completo ao reportar problema, mas remova nomes pessoais, caminhos sensíveis e dados de rede antes de compartilhar publicamente.

No Windows, consulte **Visualizador de Eventos > Logs do Windows > Sistema** para falhas de driver/dispositivo, e **Aplicativos e Serviços** quando houver eventos relevantes do instalador. Logs não devem ser alterados manualmente. Critério de aprovação: instalação sem erro, versão coerente, virtualização disponível e uma VM inicia e encerra corretamente.

## 9. Administração, manutenção e recuperação

- **Iniciar:** pelo VirtualBox Manager ou `VBoxManage startvm`. **Parar:** desligamento normal no convidado; ACPI pode ser solicitado quando habilitado. Evite `poweroff`, pois equivale a corte de energia [8].
- **Atualizar:** baixe versão suportada pela página oficial, leia notas e compatibilidades, desligue as VMs, faça backup e instale o pacote base. Se usado, atualize Extension Pack para a mesma versão. Confira Guest Additions nos convidados e teste-os antes de retomar trabalho [3] [5].
- **Backup:** desligue o convidado de forma graciosa e copie o diretório integral da VM para outro volume físico ou repositório de backup com acesso restrito. Inclua discos (`.vdi`), configuração (`.vbox`) e logs úteis. Não considere snapshot como backup independente: snapshots dependem da cadeia de discos e do mesmo armazenamento.
- **Restauração:** copie a VM completa de volta ao armazenamento, abra o arquivo `.vbox` pelo Manager (**Machine > Add**) ou registre-a conforme a interface disponível. Se a VM for movida para outro host, use a opção de manter/regenerar identificadores conforme o cenário e confira rede/MAC para evitar duplicidade. Inicie isoladamente e valide sistema de arquivos e serviços.
- **Desinstalação:** feche VMs, remova o VirtualBox em **Configurações do Windows > Aplicativos > Aplicativos instalados**, e confirme a remoção de componentes pelo assistente. A desinstalação do programa não é procedimento de backup: preserve antes os diretórios de VM, ISO e exportação.
- **Revisão preventiva:** verifique espaço livre no volume, estado dos discos, atualização de host e hypervisor, integridade dos backups e teste periódico de restauração. Nunca apague arquivos `.vdi`, `.vbox` ou snapshots manualmente enquanto a VM estiver registrada ou em execução.

## 10. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Erro “VT-x/AMD-V is not available” ou VM não inicia | Virtualização desativada no firmware, CPU não compatível ou hypervisor concorrente | Verifique Gerenciador de Tarefas > CPU, `msinfo32` e `VBox.log`; confirme CPU e firmware | Habilite Intel VT-x/AMD-V no UEFI/BIOS e reinicie. Se Hyper-V/VBS estiver ativo, avalie o conflito conforme seção 3; não desligue recursos de segurança sem autorização [1] [6]. |
| VirtualBox funciona lentamente ou falha após habilitar Hyper-V | Hyper-V, Integridade da memória ou Credential Guard ocupando a virtualização | `msinfo32` pode mostrar “A hypervisor has been detected”; confira recursos do Windows e políticas institucionais | Escolha entre VirtualBox e recursos dependentes de Hyper-V com base no requisito. Siga orientação oficial Microsoft e considere impactos antes de alterar [6]. |
| Instalador falha ou solicita permissões | Conta sem elevação, diretório customizado com ACL incompatível ou instalador incompleto | Confirme assinatura/hash, diretório destino e permissões; consulte log do Windows Installer | Execute instalador oficial com elevação. Prefira `C:\Program Files\Oracle\VirtualBox\`; corrija ACL conforme manual apenas se diretório customizado for indispensável [2] [3]. |
| Adaptador Bridged não aparece ou não tem conectividade | Driver de rede não instalado, interface física incorreta ou restrição de Wi-Fi/VPN/rede corporativa | Confira componentes instalados e seleção do adaptador em Settings > Network; teste com NAT | Repare instalação incluindo suporte de rede, confirme driver e interface e teste NAT. Consulte política da LAN antes de usar Bridged [2] [7]. |
| Host-only não aparece | Componente VBoxNetworkAdp não instalado, adaptador ainda não criado ou driver falhou | Veja Tools > Network > Host-only Networks e execute `VBoxManage list hostonlyifs` | Crie adaptador host-only pelo Manager; repare instalação do componente de rede se necessário e reinicie host quando solicitado. Evite instalar driver de fonte não oficial [2]. |
| Extension Pack rejeitado por incompatibilidade | Versão do Extension Pack difere da versão base | `VBoxManage list extpacks` e `VBoxManage --version` | Baixe na página oficial o Extension Pack da mesma versão do pacote base; instale/atualize de modo coordenado [3]. |
| Extension Pack instalado, mas recurso indisponível ou dúvida de uso | Recurso exige pacote, licença não aplicável ou VM não tem dispositivo configurado | Verifique Extension Pack Manager e documentação/licença | Confirme necessidade, habilite o recurso específico na configuração da VM e valide termos PUEL/empresariais antes de uso [3]. |
| Pastas compartilhadas não montam no Linux | Guest Additions ausentes/incompatíveis, VM não reiniciada ou permissões do convidado | Confira instalação e versão das Additions; procure erros nos logs da VM e do convidado | Instale Guest Additions compatíveis, reinicie, confira pré-requisitos de módulos e associação/permissões do usuário convidado [5]. |
| Instalador de Guest Additions falha após atualização do kernel | Cabeçalhos/ferramentas de compilação ausentes ou incompatíveis com o kernel | Leia a saída de `VBoxLinuxAdditions.run` e logs do sistema convidado | Instale os pré-requisitos corretos para aquela distribuição e kernel, reconstrua módulos seguindo o manual e reinicie; não misture comandos de gestores de pacotes de distribuições diferentes [5]. |
| Checksum não corresponde | Download incompleto, arquivo adulterado ou soma de outra versão | Reexecute `Get-FileHash` e compare com SHA-256 da mesma versão oficial | Não execute o arquivo; descarte-o, baixe novamente de `virtualbox.org` e repita a comparação [3]. |
| VM não encontra ISO ou disco | Caminho alterado/unidade externa desconectada | Confira armazenamento em Settings > Storage e caminhos existentes no Explorer | Reconecte o volume correto ou reassocie a mídia pela interface do VirtualBox. Não renomeie/apague discos manualmente. |

## 11. Checklist de conclusão

- [x] Windows 10/11 x86_64 e modelo do host identificados.
- [x] Intel VT-x ou AMD-V habilitado no firmware e confirmado no Windows.
- [x] Impacto de Hyper-V/VBS e recursos de segurança avaliado sem desativação inadvertida.
- [x] Instalador obtido da página oficial e SHA-256 conferido com a mesma versão.
- [x] VirtualBox instalado com drivers necessários e Manager abre normalmente.
- [x] Diretórios de VMs, ISOs e backups definidos em volumes adequados.
- [x] Rede NAT inicial configurada; Host-only ou Bridged adicionados apenas conforme necessidade.
- [x] Extension Pack omitido se desnecessário ou instalado com versão correspondente e licença analisada.
- [x] Pasta compartilhada, se utilizada, é dedicada e não contém segredos.
- [x] Guest Additions instaladas no sistema convidado compatível e verificadas após reinicialização.
- [x] `VBoxManage --version`, `list vms` e `showvminfo` executados sem erro.
- [x] `LAMP-SRV01` inicia e encerra graciosamente.
- [x] Logs e procedimento de backup/restauração conhecidos.
- [x] Nenhum serviço administrativo ou credencial foi exposto/publicado indevidamente.

## 12. Referências

- https://support.microsoft.com/en-us/windows/experience/enable-virtualization-on-windows "Microsoft — Enable Virtualization on Windows 10 and 11"

- https://www.virtualbox.org/manual/topics/installation.html "Oracle VirtualBox 7.2 — Installing VirtualBox"

- https://www.virtualbox.org/wiki/Downloads "Oracle VirtualBox — Downloads, checksums e Extension Pack"

- https://www.virtualbox.org/wiki/VirtualBox_PUEL "Oracle VirtualBox — Personal Use and Educational License"

- https://www.virtualbox.org/manual/topics/guestadditions.html "Oracle VirtualBox 7.2 — Guest Additions"

- https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v "Microsoft Learn — Virtualization applications and Hyper-V"

- https://www.virtualbox.org/manual/topics/networking.html "Oracle VirtualBox 7.2 — Networking"

- https://www.virtualbox.org/manual/topics/vboxmanage.html "Oracle VirtualBox 7.2 — VBoxManage"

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
