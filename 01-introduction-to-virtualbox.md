# Capítulo 01 — Introdução ao Oracle VM VirtualBox

**Data de elaboração:** 2026-12-04  
**Ambiente de referência:** host Windows 10/11 x86_64, Oracle VirtualBox, VM Linux `LAMP-SRV01`.  
**Linha Linux principal do projeto:** AlmaLinux 9 x86_64. CentOS Linux 7 é tratado somente como sistema histórico, sem suporte desde 30/06/2024 [3].

## Sumário

1. [Identificação](#1-identificação)
2. [Conceitos de virtualização](#2-conceitos-de-virtualização)
3. [Arquitetura do VirtualBox e da VM](#3-arquitetura-do-virtualbox-e-da-vm)
4. [Requisitos e planejamento](#4-requisitos-e-planejamento)
5. [Procedimento operacional: inspecionar e validar o ambiente](#5-procedimento-operacional-inspecionar-e-validar-o-ambiente)
6. [Discos, snapshots, clones e appliances](#6-discos-snapshots-clones-e-appliances)
7. [Comparação com outras plataformas](#7-comparação-com-outras-plataformas)
8. [Segurança, integração e operação](#8-segurança-integração-e-operação)
9. [Validações e critérios de aprovação](#9-validações-e-critérios-de-aprovação)
10. [Administração, manutenção, backup e restauração](#10-administração-manutenção-backup-e-restauração)
11. [Troubleshooting](#11-troubleshooting)
12. [Checklist de conclusão](#12-checklist-de-conclusão)
13. [Referências](#13-referências)

## 1. Identificação

**Objetivo.** Apresentar os fundamentos e a arquitetura de virtualização necessários para planejar e operar máquinas virtuais no Oracle VM VirtualBox, com uma configuração de referência reproduzível e segura.

**Conteúdo.** O capítulo explica hipervisores, virtualização de CPU e memória, armazenamento e redes virtuais, formatos de disco, snapshots, clonagem, appliances e alternativas de mercado. Não instala o VirtualBox nem implanta o LAMP: essas atividades pertencem a capítulos posteriores.

**Resultado esperado.** Ao final, o leitor saberá distinguir host de guest, estimar recursos para uma VM Linux, selecionar um modo de rede e explicar como preservar, clonar e transportar uma VM sem confundir snapshot com backup.

## 2. Conceitos de virtualização

### 2.1 Máquina virtual e hipervisor

Virtualização permite executar sistemas operacionais convidados (guest) isolados sobre recursos físicos compartilhados. O sistema físico onde o VirtualBox foi instalado é o **host**. Cada sistema convidado é uma **VM**. O **hipervisor** cria e administra a representação virtual de CPU, memória, armazenamento, firmware e interfaces de rede que o guest enxerga como hardware.

A VM não é simplesmente uma janela com outro sistema operacional: ela tem configuração persistente (por exemplo, arquivo `.vbox`), discos virtuais, estado de execução e dispositivos virtuais. O guest pode ser desligado e iniciado independentemente do host, mas depende do host e dos arquivos que o compõem. A Oracle descreve VirtualBox como uma aplicação multiplataforma que permite executar vários sistemas operacionais simultaneamente no computador existente [1].

### 2.2 Hipervisores tipo 1 e tipo 2

A classificação didática distingue:

- **Tipo 1 (bare-metal):** o hipervisor opera diretamente sobre o hardware, com serviços de gerenciamento integrados ou em partições de controle. É comum em servidores e plataformas de datacenter, por exemplo Hyper-V e VMware ESXi.
- **Tipo 2 (hosted):** o hipervisor é instalado como aplicação sobre um sistema operacional host. O VirtualBox e VMware Workstation são exemplos de hipervisores de desktop hospedados; dependem do host para acesso ao hardware, dispositivos e sistema de arquivos.

A fronteira nem sempre é terminologicamente uniforme entre fabricantes. O essencial é a arquitetura de execução: VirtualBox no Windows é administrado como aplicação do host, ao passo que plataformas de servidor como ESXi e Hyper-V são instaladas/ativadas no nível de virtualização da máquina. Hyper-V é descrito pela Microsoft como hipervisor tipo 1 [6].

### 2.3 CPU, VT-x/AMD-V e memória

O guest recebe vCPUs, que são processadores lógicos apresentados pelo hipervisor; eles compartilham capacidade dos processadores físicos do host. Alocar mais vCPUs do que o necessário não cria capacidade física e pode aumentar contenção. Para laboratório, comece com poucos vCPUs e ajuste por medição.

Intel VT-x e AMD-V (também chamadas extensões de virtualização de hardware) permitem executar guests com isolamento e transições controladas pelo processador. A opção deve estar habilitada no firmware UEFI/BIOS do computador; firmware, configuração do Windows, recursos de segurança e hipervisores coexistentes podem afetar sua disponibilidade. O VirtualBox 7.2 pode indicar a presença de outro hipervisor nativo por um ícone de tartaruga verde, sinal de que a execução está ocorrendo sob uma camada de virtualização do host [1]. O efeito concreto sobre desempenho e compatibilidade varia conforme versão do Windows, VirtualBox e configuração; não se deve presumir que desabilitar recursos do Windows seja sempre necessário.

RAM alocada à VM fica reservada para o guest enquanto a VM roda, reduzindo memória disponível para o Windows. Não atribua toda a memória física ao guest: o host precisa manter recursos para si e para as demais aplicações. Em pressão de memória, paginação do host e do guest pode tornar a VM muito lenta.

### 2.4 Disco e rede virtual

O disco virtual é armazenado como arquivo ou conjunto de arquivos no host. O guest acessa blocos através de um controlador virtual; ele não acessa diretamente um disco físico, a menos que uma configuração específica de passagem seja deliberadamente feita. Discos podem ser de tamanho fixo ou alocado dinamicamente. Um disco dinâmico cresce à medida que dados são escritos, mas o limite máximo configurado continua sendo relevante: é necessário manter espaço livre no volume do host.

A interface de rede virtual liga a VM a uma rede interna do VirtualBox ou à rede física. Os modos mais comuns são:

| Modo | Comunicação típica | Uso e ressalva |
|---|---|---|
| NAT | Guest inicia conexões para fora; host/Internet não iniciam conexões de entrada sem encaminhamento de portas | Opção inicial simples e isolada; encaminhamento expõe serviços selecionados. |
| Bridge (Placa em modo bridge) | Guest aparece como dispositivo na rede física, recebendo conectividade conforme DHCP/regras da LAN | Acesso direto do host e de outros dispositivos da LAN; depende da rede e pode expor serviços à LAN. |
| Host-Only | Comunicação entre host e guests da rede host-only; normalmente sem acesso externo por essa interface | Laboratório isolado e acesso do Windows ao servidor; para Internet, adicionar outra interface NAT se necessário. |

Os nomes e opções disponíveis podem variar com a versão e o sistema host. Para acessar a VM a partir do Windows hospedeiro sem publicá-la na LAN, uma rede Host-Only é frequentemente adequada. O exemplo de endereço `192.168.10.100/24`, gateway `192.168.10.1` e DNS `1.1.1.1`/`8.8.8.8` é apenas ilustrativo e só pode ser usado se corresponder ao plano de endereçamento real. Não copie-o cegamente para uma rede NAT, bridge ou Host-Only cuja faixa seja diferente.

## 3. Arquitetura do VirtualBox e da VM

O VirtualBox Manager oferece interface de administração; `VBoxManage` é a ferramenta de linha de comando para consultar e controlar recursos. Uma VM combina configuração, disco(s), dispositivos virtuais, mídia de instalação opcional e estado. Cada guest recebe um conjunto configurável de CPU, RAM, firmware, controlador(es) de armazenamento, interfaces de rede e dispositivos adicionais. O manual Oracle descreve a configuração desses dispositivos e o acesso do guest à rede e ao armazenamento [1].

```mermaid
flowchart TB
  H[Host físico x86_64<br/>Windows 10/11] --> V[Oracle VirtualBox<br/>Manager + VBoxManage]
  V --> M[VM LAMP-SRV01]
  M --> C[vCPU e RAM virtuais]
  M --> D[Controlador virtual<br/>disco VDI + ISO opcional]
  M --> N[Adaptador virtual<br/>NAT ou Host-Only ou Bridge]
  D --> G[Guest Linux x86_64<br/>AlmaLinux 9 recomendado]
  N --> W[Host Windows / LAN conforme o modo]
```

A representação conceitual não implica que cada VM tenha arquivos em caminhos idênticos em todas as instalações. Por padrão, o VirtualBox cria uma pasta `VirtualBox VMs` no perfil do usuário do host, mas o local pode ser alterado nas preferências e em cada VM. Em uma instalação Windows padrão, um caminho possível é `C:\Users\<usuario>\VirtualBox VMs\LAMP-SRV01\`; confirme o caminho real no Manager ou em `VBoxManage showvminfo` antes de mover, copiar ou fazer manutenção.

### 3.1 Linha de sistema operacional deste projeto

A especificação geral menciona CentOS Minimal, mas a linha principal aqui é AlmaLinux 9 x86_64, distribuição comunitária compatível em binários com RHEL segundo o projeto AlmaLinux [4]. A seleção final de versão, ISO e requisitos deve ser conferida nas páginas oficiais na data de instalação. **Não misture instruções de gerações:** nas etapas de configuração Linux da linha AlmaLinux 9, o padrão será `dnf`, `systemctl`, `firewalld` e NetworkManager; comandos e caminhos históricos de CentOS Linux 7 não devem ser presumidos aplicáveis.

CentOS Linux 7 encerrou suporte em 30/06/2024; sua utilização deve ficar restrita a estudo histórico ou ambiente isolado sem exposição de rede, sem credenciais reais e sem dados sensíveis [3]. Não é uma escolha apropriada para novos servidores conectados à Internet. AlmaLinux 9 é a alternativa principal escolhida neste projeto; confirme sempre o ciclo de vida, imagens e erratas atuais nos canais oficiais [4].

## 4. Requisitos e planejamento

### 4.1 Requisitos do host e capacidade

A arquitetura do ambiente é x86_64. Confirme a compatibilidade do VirtualBox com a versão exata do Windows e os requisitos vigentes antes da instalação no manual e na página oficial de downloads [1] [2]. Como planejamento mínimo de laboratório, use estes valores de partida, não como mínimos oficiais universais:

| Recurso | Host Windows | VM `LAMP-SRV01` — ponto de partida de laboratório |
|---|---|---|
| CPU | Processador x86_64 com VT-x ou AMD-V habilitável | 2 vCPUs; aumentar apenas após observar carga e margem do host |
| RAM | Recomendável 8 GB ou mais para host + VM de laboratório; mais RAM facilita múltiplas VMs | 2–4 GB para Linux sem GUI e serviços leves; planejar mais para banco, WordPress ou carga concorrente |
| Armazenamento | Espaço para VirtualBox, ISO, VM e cópias de segurança | Disco virtual de 40 GB como exemplo inicial, dinâmico; dimensionar segundo dados e retenção |
| Rede | Adaptador suportado pelo Windows e conectividade necessária | Um adaptador NAT para saída, ou Host-Only para laboratório host-guest; bridge somente se for necessário acesso na LAN |
| Firmware | UEFI/BIOS com VT-x/AMD-V habilitado | Firmware virtual conforme guest e configuração planejada |

Os números são um perfil pedagógico, não garantia de desempenho nem requisito oficial da distribuição. A capacidade necessária depende de serviços, banco, concorrência, tamanho do conteúdo e espaço de snapshots. Reserve espaço adicional no host para crescimento do disco virtual e alterações diferenciais de snapshots.

### 4.2 Convenções do laboratório

| Item | Valor de referência |
|---|---|
| Nome da VM | `LAMP-SRV01` |
| Host | Windows 10/11 x86_64 |
| Guest principal | AlmaLinux 9 x86_64, instalação sem interface gráfica nas etapas futuras |
| Usuário administrativo Linux previsto | `adminlab`, com privilégios `sudo`; não usar root em login remoto rotineiro |
| Domínio de desenvolvimento futuro | `wp.exemplo.test` (placeholder local, não domínio público) |
| IP ilustrativo futuro | `192.168.10.100/24`; gateway ilustrativo `192.168.10.1`; verificar a sub-rede efetiva antes de aplicar |
| Interfaces de rede | NAT para saída conveniente; Host-Only para administração privada a partir do host, se necessário |
| Diretório previsto no Windows | `C:\Users\<usuario>\VirtualBox VMs\LAMP-SRV01\` — confirmar no host |
| Serviços futuros, fora do escopo de instalação deste capítulo | SSH/SFTP 22/TCP; HTTP 80/TCP e HTTPS 443/TCP; banco não deve ser publicado sem necessidade; Webmin não deve ser exposto à Internet |

A configuração de IP estático ilustrativa e a reserva DHCP precisam ser coordenadas com a topologia real. Em Host-Only, o gateway/DNS ilustrado pode não existir; em NAT, a faixa e o gateway são geridos pelo VirtualBox. Um nome `.test` serve para ensaios locais; resolução poderá exigir entrada controlada em DNS interno ou no arquivo `hosts` do cliente.

### 4.3 Planejamento de implantação

1. Inventariar processador, RAM, espaço livre e versão do Windows.
2. Confirmar VT-x/AMD-V e eventuais recursos de virtualização concorrentes antes de instalar.
3. Definir propósito da VM, faixa de rede, acessos que realmente serão necessários e local de armazenamento.
4. Definir CPU/RAM/disco com margem para o host e manter o disco da VM em volume com espaço monitorado.
5. Escolher AlmaLinux 9 para a nova linha; preservar CentOS 7 exclusivamente para demonstrações históricas isoladas.
6. Definir convenção de snapshots temporários, backups independentes e destino de cópias fora da pasta ativa da VM.

## 5. Procedimento operacional: inspecionar e validar o ambiente

Este procedimento não instala o produto nem cria uma VM; verifica uma instalação existente e permite conferir os objetos do laboratório. Execute em PowerShell no host Windows com a sessão do usuário que administra o VirtualBox. Para operações normais, não abra o terminal como administrador sem necessidade: o perfil do usuário define o contexto de acesso aos arquivos e VMs.

### 5.1 Conferir arquitetura e virtualização no Windows

No PowerShell:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled, VMMonitorModeExtensions
```

O comando consulta processadores via WMI/CIM. `VirtualizationFirmwareEnabled` deve indicar `True` quando o firmware reportar a extensão ativada; a saída pode variar conforme firmware e driver. Confirme também em Gerenciador de Tarefas → Desempenho → CPU, onde o Windows costuma indicar “Virtualização”. Se estiver desativada, habilite VT-x/AMD-V na UEFI/BIOS seguindo a documentação do fabricante do computador. O nome do menu varia; não há um caminho de firmware universal.

### 5.2 Consultar VBoxManage

O executável normalmente está em `C:\Program Files\Oracle\VirtualBox\VBoxManage.exe`. Use o caminho instalado, que pode variar. Os exemplos abaixo consultam todas as VMs registradas e sua configuração:

```powershell
$VBoxManage = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBoxManage --version
& $VBoxManage list vms
& $VBoxManage list runningvms
```

A variável aponta para o programa; `--version` imprime a versão, `list vms` lista VMs registradas e `list runningvms` lista as que estão em execução. Resultado esperado: versão reconhecida e listagens coerentes; listas vazias são válidas se ainda não houver VMs.

Se a VM `LAMP-SRV01` estiver registrada, consulte sua configuração:

```powershell
& $VBoxManage showvminfo "LAMP-SRV01"
```

A saída exibe, entre outros dados, estado, memória, CPU, interfaces e mídias associadas. Não publique a saída sem revisar caminhos, nomes de usuário e informações que possam identificar o ambiente.

Para observar os discos virtuais conhecidos:

```powershell
& $VBoxManage list hdds
```

O comando mostra imagens registradas e metadados. Verifique formato, UUID, localização e eventual relação de snapshot. Não remova nem mova arquivos com base apenas nessa lista: confirme dependências e estado da VM.

### 5.3 Inspecionar ou operar pela interface

1. Abra Oracle VirtualBox Manager pelo menu Iniciar do Windows.
2. Localize `LAMP-SRV01`, se já criada, e abra **Configurações** para revisar Sistema, Processador, Armazenamento e Rede.
3. Registre os valores antes de alterá-los; mudanças de hardware virtual podem exigir desligamento completo do guest.
4. Não anexe um disco existente a duas VMs simultaneamente em modo de escrita. Para compartilhar dados, use mecanismos apropriados, não montagem concorrente acidental do mesmo sistema de arquivos.
5. Inicie a VM apenas se ela estiver em estado consistente e houver espaço livre no volume do host.

O procedimento de instalação do VirtualBox, download/verificação do instalador, criação guiada da VM e instalação do sistema operacional será detalhado em capítulos próprios. Não baixe instaladores de terceiros nem altere configurações do Windows para contornar uma falha sem diagnosticar a causa.

## 6. Discos, snapshots, clones e appliances

### 6.1 VDI, VMDK e VHD

O formato do arquivo de disco virtual não é o sistema de arquivos do guest. O guest pode formatar partições como ext4 ou XFS dentro de um disco que, no host, seja VDI, VMDK ou VHD.

| Formato | Origem/uso típico | Considerações |
|---|---|---|
| VDI | Formato nativo do VirtualBox | Conveniente para VMs usadas principalmente no VirtualBox. Pode ser fixo ou dinamicamente alocado. |
| VMDK | Formato associado à família VMware e amplamente usado para intercâmbio | Há variantes; nem toda opção avançada é idêntica entre produtos. Teste importação e compatibilidade antes de depender dela. |
| VHD | Formato de disco virtual usado por tecnologias Microsoft | Existem variantes e limites próprios do formato; não presuma equivalência com VHDX. Confirme suporte e compatibilidade na versão do VirtualBox em uso. |

O VirtualBox documenta suporte a discos como VDI e VMDK, além de outros formatos, e comandos de gerenciamento/conversão no manual de usuário [1] [5]. A conversão de formato não substitui backup, não converte automaticamente o sistema operacional e não garante inicialização em hipervisor diferente. Mantenha intacta a origem até validar a cópia convertida.

### 6.2 Snapshot não é backup

Um snapshot registra um estado da VM em determinado instante, incluindo estado de disco e, conforme opção usada, estado de memória. Após sua criação, escritas podem passar por discos diferenciais ligados à cadeia do disco-base. Snapshots são úteis para retornar rapidamente a um ponto antes de uma alteração ou teste; sua gestão depende dos discos-base e diferenciais relacionados [1].

Um snapshot **não** é cópia independente: se o host/volume falhar, a cadeia de arquivos pode ser perdida. Snapshots acumulados consomem espaço e tornam a cadeia mais complexa; apagar arquivos diferenciais manualmente pode inutilizar a VM. Para recuperação contra falha, roubo ou corrupção, faça backup da VM desligada ou use procedimento de backup compatível com VirtualBox, preserve todos os arquivos dependentes e teste restauração. Guarde a cópia em dispositivo/local distinto da pasta ativa.

### 6.3 Clonagem

Clone é outra VM derivada de uma VM original. Um clone completo possui sua própria cópia de discos e é normalmente mais autônomo; um clone vinculado usa disco-base da origem e ocupa menos espaço, mas depende dela e não é uma cópia de segurança independente. Ao clonar, escolha a geração de novos identificadores/MAC quando apropriado. Depois do primeiro boot, configure hostname, identidade do sistema e endereço IP exclusivos para evitar colisões. O procedimento detalhado será tratado no capítulo de clonagem.

Antes de clonar: desligue o guest se possível, faça backup, documente os endereços e confirme espaço suficiente para clone completo. Não inicialize dois clones idênticos simultaneamente em uma LAN sem corrigir identidades de rede.

### 6.4 OVF e OVA

OVF (Open Virtualization Format) é uma especificação para empacotar e descrever appliances virtuais; uma exportação pode conter descritor(es) OVF e arquivos de disco, além de manifesto. OVA é uma distribuição encapsulada em um único arquivo TAR com os componentes do appliance. O VirtualBox suporta importação e exportação de appliances e registra limitações/considerações de compatibilidade no manual [1].

Um appliance facilita transporte e reprodução, mas não garante que qualquer hipervisor preserve todas as configurações específicas, drivers, interfaces ou desempenho. Antes da exportação, desligue a VM de forma limpa, remova dados e segredos que não devam ser compartilhados, revise rede e licenciamento de software incluído, exporte para armazenamento com espaço, e teste a importação em ambiente separado. Use hash para verificar a integridade da transferência, não como prova de que o sistema convidado está correto.

## 7. Comparação com outras plataformas

| Plataforma | Modelo geral | Pontos fortes | Quando considerar |
|---|---|---|---|
| Oracle VirtualBox | Hipervisor de desktop hospedado | Multiplataforma, interface acessível, discos/appliances e redes virtuais úteis em laboratório | Aprendizado, desenvolvimento, demonstração e testes locais. |
| Microsoft Hyper-V | Hipervisor tipo 1 integrado a versões compatíveis de Windows/Windows Server; recursos variam por edição | Integração com ecossistema Microsoft e funções de virtualização para hosts Windows [6] | Laboratórios Windows e infraestrutura Microsoft, após conferir edição/licenciamento e requisitos atuais. |
| VMware Workstation | Hipervisor de desktop hospedado | Ecossistema desktop VMware e interoperabilidade conforme versões e formatos suportados | Laboratórios que dependem de recursos/compatibilidade VMware; conferir disponibilidade, requisitos e licenciamento vigentes com Broadcom [7]. |
| KVM com QEMU/libvirt | KVM usa recursos de virtualização do kernel Linux; QEMU fornece emulação/dispositivos e libvirt oferece API e gerenciamento | Integração nativa a hosts Linux e automação/gestão de servidores; amplo uso em infraestrutura Linux [8] | Hosts Linux, datacenter, automação e operação integrada ao ecossistema Linux. |

Não existe vencedor universal. Compare compatibilidade com o host, suporte a guest, gestão de rede/armazenamento, requisitos de desempenho, portabilidade, recuperação, automação, licenciamento e experiência da equipe. KVM não é simplesmente uma aplicação desktop idêntica ao VirtualBox; sua operação típica é centrada em host Linux e ferramentas do ecossistema. Recursos e licenças de fornecedores mudam: verifique páginas oficiais antes de uma decisão de produção.

## 8. Segurança, integração e operação

### 8.1 Separação entre laboratório e produção

Uma VM de laboratório pode tolerar interrupções e dados descartáveis. Não a trate como produção apenas porque inicia aplicações reais. Em produção são necessários desenho de disponibilidade, capacidade, cópias de segurança verificadas, monitoramento, atualização controlada, recuperação testada, controle de acesso, segmentação e suporte compatíveis com o risco. VirtualBox desktop sobre Windows não substitui automaticamente uma plataforma de servidor com alta disponibilidade.

### 8.2 Controles essenciais

- Instale VirtualBox e extensões somente a partir dos canais oficiais; confira versão, notas e compatibilidade [1] [2].
- Use uma conta Windows protegida e permissões mínimas na pasta das VMs. Não compartilhe diretórios de VM sem necessidade.
- Restrinja interfaces de rede. NAT não significa isolamento absoluto; serviços iniciados pelo guest ainda podem estabelecer conexões de saída. Bridge torna a VM participante da rede local.
- Evite encaminhar portas administrativas. **Não exponha SSH, Webmin, banco de dados ou credenciais à Internet.** Se acesso remoto for indispensável, aplique VPN, firewall de origem, autenticação forte, chaves e monitoramento; não armazene segredos reais em exemplos ou imagens exportadas.
- Desative integração de dispositivos, clipboard, pastas compartilhadas e USB quando não forem necessários, principalmente ao executar software não confiável.
- Use snapshots temporários antes de mudança arriscada, mas mantenha backup independente e atualizado fora da VM.
- Atualize host e guest de forma planejada. O guest AlmaLinux futuro será administrado com ferramentas da família RHEL 9 (`dnf`, `systemctl`, `firewalld`, NetworkManager), não com receitas de Debian nem configurações históricas de CentOS 7.

### 8.3 Integração prevista

No desenho maior, VirtualBox fornece a VM; o guest Linux hospeda futuramente Apache, banco de dados e PHP; o cliente do Windows acessa a aplicação via navegador. SSH/SFTP destina-se à administração/transferência, e HTTP/HTTPS ao serviço web. O acesso do Windows dependerá do modo de rede e regras do firewall do guest. Não abrir portas de banco ou painel administrativo para simplificar testes; valide cada fluxo necessário separadamente. O domínio `wp.exemplo.test` é placeholder e não resolve publicamente sem configuração local.

## 9. Validações e critérios de aprovação

Execute os comandos de inspeção da seção 5 e compare com o planejamento. A VM está pronta para avançar ao capítulo de instalação quando:

1. O host for x86_64 e a virtualização de hardware estiver habilitada/disponível para o VirtualBox.
2. VirtualBox iniciar sem erro e `VBoxManage --version` retornar versão.
3. `LAMP-SRV01`, se criada, aparecer em `VBoxManage list vms` e `showvminfo` mostrar CPU, RAM, discos e adaptadores esperados.
4. O volume do host tiver espaço livre suficiente para o crescimento do disco e para manutenção/cópia de segurança.
5. O modo de rede escolhido corresponder ao acesso pretendido, sem exposição de serviços não planejados.
6. A escolha do guest estiver registrada: AlmaLinux 9 para linha principal; CentOS 7 somente histórico e isolado.

Para registrar diagnóstico, use a interface do VirtualBox para consultar o log da VM; o `VBox.log` normalmente fica no subdiretório `Logs` junto aos arquivos da VM, mas confirme a pasta efetiva. Pela interface, selecione a VM e abra **Mostrar Log**; não edite o log. O arquivo pode conter detalhes do host, nomes de usuário e caminhos locais: remova dados sensíveis antes de compartilhá-lo. Registre data, versão, estado da VM e ação que precedeu o erro.

## 10. Administração, manutenção, backup e restauração

### 10.1 Operação segura

Prefira desligar o sistema convidado pelo próprio Linux antes de mudanças físicas na VM, exportações e cópias. Encerramento abrupto equivale a perda de energia do guest e pode causar corrupção. `VBoxManage list runningvms` ajuda a verificar VMs em execução; `showvminfo` permite inspecionar configuração. Para iniciar/parar e gerir snapshots/clones use Manager ou a sintaxe documentada para a versão instalada, conferindo cuidadosamente nome e destino antes de qualquer ação.

### 10.2 Plano de cópia e restauração

1. Defina frequência conforme taxa de mudança e perda tolerável; registre responsável e destino.
2. Para cópia simples e coerente, desligue a VM normalmente e confirme que deixou de constar em `list runningvms`.
3. Copie o conjunto completo da VM (configuração `.vbox`, discos e demais arquivos necessários) para armazenamento distinto da origem, preservando estrutura e permissões. Não copie apenas o disco-base se houver snapshots/diferenciais.
4. Gere um hash de arquivo para detectar corrupção na transferência. Exemplo PowerShell, para um arquivo de backup já copiado:

```powershell
Get-FileHash -Algorithm SHA256 "D:\Backups\LAMP-SRV01\arquivo-de-backup.ova"
```

`Get-FileHash` calcula SHA-256 do arquivo indicado; registre o resultado junto ao inventário. Se o backup for uma pasta com vários arquivos, calcule hash dos arquivos relevantes individualmente ou use um manifesto operacional de hashes. Um hash confirma identidade dos bytes comparados, não que a cópia consiga iniciar.

5. Teste restauração importando appliance ou registrando/copiando a VM de acordo com o método de backup adotado, em local de teste e sem conectar simultaneamente à rede de produção.
6. Verifique boot, arquivos, rede e serviços esperados; só então considere o backup recuperável.

Exportação OVF/OVA é conveniente para transporte, mas pode não ser o método mais eficiente para backup frequente de VMs grandes. Para qualquer operação de cópia em execução, use método de backup consistente documentado para a versão e armazenamento; uma cópia de arquivos feita sem coordenação enquanto há gravações pode ficar inconsistente.

## 11. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| VirtualBox informa que VT-x/AMD-V não está disponível | Extensão desabilitada no UEFI/BIOS; política/recursos do Windows ou hipervisor concorrente | Verifique Gerenciador de Tarefas, saída CIM da seção 5.1, versão do VirtualBox e `VBox.log` | Habilite virtualização no firmware. Confira documentação Microsoft/Oracle para configuração específica do host; não desligue recursos de segurança às cegas. Reinicie o Windows após mudança de firmware. |
| VM não inicia após atualização do VirtualBox ou Windows | Incompatibilidade de versão, driver, extensão ou recurso de virtualização do host | Registre versões, estado exibido no Manager e primeiras mensagens relevantes do `VBox.log` | Consulte notas e requisitos oficiais da versão instalada; atualize componentes compatíveis por canal oficial ou retorne a uma configuração suportada após backup. |
| VM inicia, mas fica extremamente lenta | RAM excessiva para o host, pouca RAM, CPU concorrida, paginação ou contenção de disco | Observe CPU/memória no Gerenciador de Tarefas e uso no guest; confira vCPU/RAM em `showvminfo` | Desligue a VM e reduza recursos alocados se necessário; feche cargas concorrentes, assegure espaço livre e ajuste com medições. |
| Guest sem acesso à Internet em NAT | Adaptador desconectado, configuração de guest ou rede/serviço do host | Revise **Configurações → Rede**, estado “cabo conectado”, endereço/rota no guest e conectividade do host | Corrija adaptador/modo e configuração do guest. NAT normalmente permite conexões iniciadas pelo guest, mas não garante que DNS/firewall do host ou rede externa estejam funcionais. |
| Windows hospedeiro não alcança serviço no guest | NAT sem encaminhamento, firewall guest bloqueando, serviço não escutando ou interface inadequada | Confirme modo de rede, endereço guest, serviço/porta e regra de firewall; use Host-Only para acesso privado planejado | Use Host-Only ou configure encaminhamento estritamente necessário em NAT; restrinja origem e não exponha serviço administrativo à Internet. |
| Host sem espaço ou falha durante gravação | Disco dinâmico/snapshot cresceu; volume esgotado | Verifique espaço livre no Windows, propriedades dos discos e tamanho da pasta da VM | Libere ou amplie armazenamento após backup e planejamento. Não apague arquivos `.vdi`, `.vmdk` ou diferenciais manualmente; consolide/remova snapshots pela interface documentada. |
| VM falha ao abrir disco após mover/copiar arquivos | Caminho de mídia inválido, disco diferencial separado do pai ou cópia incompleta | Examine `showvminfo`, localização das mídias e `VBox.log`; confirme se todos os arquivos foram copiados | Restaure o conjunto inteiro preservando estrutura; reassocie mídia somente após identificar cadeia correta. Nunca altere UUIDs ou remova arquivos sem cópia recuperável. |
| Clone apresenta conflito de rede ou identidade | MAC, hostname, IP ou identificador do sistema duplicado | Compare configuração de adaptador e identidade no guest; procure endereços duplicados na LAN | Gere MAC/identificadores conforme fluxo de clonagem e configure hostname/IP exclusivos antes de conectar ambos à rede. |
| Appliance não importa em outra versão/plataforma | Diferenças de versão, controlador/dispositivo ou recurso específico não suportado | Consulte mensagem de importação, descritor OVF e versões de origem/destino | Atualize dentro de compatibilidade suportada, ajuste opções de importação e valide cópia de origem. Teste a VM importada antes de substituir a original. |

## 12. Checklist de conclusão

- [x] Entendo a diferença entre host, guest, VM e hipervisor.
- [x] Sei explicar hipervisor tipo 1 e tipo 2 e identificar VirtualBox como solução desktop hospedada neste cenário.
- [x] Confirmei arquitetura x86_64 e disponibilidade de Intel VT-x ou AMD-V no host.
- [x] Planejei CPU, memória e espaço de disco com margem para o Windows.
- [x] Defini o propósito e o modo de rede adequado, sem copiar endereços ilustrativos sem validar a sub-rede.
- [x] Registrei `LAMP-SRV01`, usuário futuro `adminlab` e domínio placeholder `wp.exemplo.test` como convenções, não credenciais reais.
- [x] Sei distinguir VDI, VMDK e VHD, snapshot e backup, clone completo e vinculado, OVF e OVA.
- [x] Sei onde localizar a configuração, discos e logs efetivos da VM antes de manutenção.
- [x] Sei que snapshots não substituem cópias independentes e restaurações testadas.
- [x] Adotei AlmaLinux 9 como linha principal e reconheço CentOS Linux 7 como EOL/histórico.
- [x] Não exporei serviços administrativos nem utilizarei segredos reais em exemplos, snapshots ou appliances compartilhados.

## 13. Referências

As versões e requisitos de produtos evoluem. As fontes abaixo foram consultadas em 2026-12-04; antes de baixar ou alterar uma implantação, confira as páginas oficiais vigentes e as notas específicas da versão instalada.

[1]: https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html "Oracle VirtualBox 7.2 User Guide — Working with Virtual Machines"
[2]: https://www.virtualbox.org/wiki/Downloads "Oracle VirtualBox — Downloads"
[3]: https://www.centos.org/centos-linux/ "The CentOS Project — CentOS Linux e datas de fim de vida"
[4]: https://almalinux.org/ "AlmaLinux OS — projeto, compatibilidade e downloads"
[5]: https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/vboxmanage.html "Oracle VirtualBox 7.2 User Guide — VBoxManage"
[6]: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/hyper-v-technology-overview "Microsoft Learn — Hyper-V virtualization in Windows Server and Windows"
[7]: https://knowledge.broadcom.com/external/article/368667/download-and-license-vmware-desktop-hype.html "Broadcom — Download and license VMware Desktop Hypervisor"
[8]: https://libvirt.org/drvqemu.html "libvirt — QEMU/KVM hypervisor driver"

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
