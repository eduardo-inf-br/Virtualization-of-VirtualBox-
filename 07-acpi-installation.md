# Capítulo 07 — Instalação e validação de ACPI

**Documento:** `07-instalacao-acpi.md`  
**Data de elaboração:** 2026-12-04  
**Ambiente de referência:** VirtualBox 7.x em host Windows 10/11; VM x86_64 `LAMP-SRV01`; AlmaLinux 9 como linha principal; CentOS Linux 7 apenas como referência histórica.  
**Administrador Linux:** `adminlab`, com `sudo`.  
**IP ilustrativo:** `192.168.10.100` (não é requisito para ACPI).  
**Domínio de laboratório:** `wp.exemplo.test` (não é requisito para ACPI).

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos e arquitetura](#2-conceitos-e-arquitetura)
3. [Requisitos e planejamento](#3-requisitos-e-planejamento)
4. [Instalação e configuração no AlmaLinux 9](#4-instalação-e-configuração-no-almalinux-9)
5. [Procedimento histórico: CentOS Linux 7](#5-procedimento-histórico-centos-linux-7)
6. [Integração com VirtualBox, desligamento e reinicialização](#6-integração-com-virtualbox-desligamento-e-reinicialização)
7. [Testes, validação e logs](#7-testes-validação-e-logs)
8. [Segurança, administração, manutenção e recuperação](#8-segurança-administração-manutenção-e-recuperação)
9. [Troubleshooting](#9-troubleshooting)
10. [Checklist de conclusão](#10-checklist-de-conclusão)
11. [Referências](#11-referências)

## 1. Identificação, objetivo e resultado

Este capítulo descreve como a interface de energia ACPI apresentada pelo Oracle VirtualBox é recebida no Linux convidado, quando o serviço `acpid` é necessário e como testar eventos e desligamento limpo de `LAMP-SRV01`. O conteúdo se limita a ACPI e eventos de energia. Não instala nem configura Apache, banco de dados, PHP, Webmin ou WordPress.

Ao concluir, o operador saberá confirmar que o firmware virtual ACPI está ativo, identificar os mecanismos de tratamento do sistema convidado, opcionalmente instalar e validar `acpid`/`acpi_listen` se o pacote existir nos repositórios habilitados e enviar um sinal ACPI de desligamento pelo VirtualBox sem confundi-lo com corte forçado de energia.

> [!IMPORTANT]
> Na data de elaboração, a documentação Oracle consultada é a versão 7.2. Consulte o manual e as páginas de download oficiais antes de atualizar o hipervisor, pois telas e opções podem variar entre versões [1].

## 2. Conceitos e arquitetura

ACPI (Advanced Configuration and Power Interface) define interfaces entre firmware, sistema operacional e hardware para descoberta de dispositivos e gerenciamento de energia. Em uma VM, não há botão físico diretamente conectado ao kernel convidado: o VirtualBox apresenta dispositivos/firmware virtuais e pode encaminhar um evento equivalente ao pressionamento do botão de energia.

O percurso relevante é:

```text
Windows 10/11 (host)
  └─ VirtualBox Manager / VBoxManage
      └─ evento ACPI de botão de energia
          └─ firmware/dispositivo ACPI virtual da VM
              └─ kernel Linux e/ou serviço de gerenciamento de energia
                  └─ desligamento ordenado do sistema convidado
```

O serviço `acpid` é um daemon que pode receber eventos ACPI e despachá-los a ações em espaço de usuário. Ele não cria a ACPI virtual nem é requisito universal para o convidado responder ao evento. Em versões Linux com `systemd`, mecanismos do sistema (incluindo `systemd-logind`, conforme configuração e distribuição) podem tratar o botão; portanto, não se deve instalar/habilitar `acpid` às cegas como condição para todo desligamento. `acpi_listen` é um cliente que observa eventos entregues pelo daemon `acpid`; não substitui o teste do desligamento nem prova sozinho que o botão foi recebido pelo VirtualBox.

### 2.1 Interface ACPI não é Guest Additions

**ACPI** é a interface de firmware/dispositivo usada, entre outras funções, para eventos de energia. **VirtualBox Guest Additions** é um conjunto separado de componentes/integrações no sistema convidado, como drivers e funcionalidades adicionais. Desligamento por sinal ACPI pode funcionar sem Guest Additions. Instalar Guest Additions não corrige, por si só, um tratamento ACPI ausente ou mal configurado. A ativação de ACPI é uma configuração da VM no VirtualBox; o tratamento do evento é responsabilidade do guest OS [1].

### 2.2 Diferenças por geração de sistema

- **AlmaLinux 9 — linha principal deste procedimento:** sistema da família RHEL 9, com `dnf` e `systemd`. Para desligamento ACPI comum, primeiro teste o tratamento padrão do sistema. Instale `acpid` somente se houver uma necessidade observável (por exemplo, consumir eventos com `acpi_listen`) e se o pacote estiver disponível em repositório confiável habilitado. A disponibilidade pode variar com os repositórios e a composição da distribuição; confirme com `dnf repoquery`/`dnf info` no próprio sistema [3][4].
- **CentOS Linux 7 — histórico, fora de suporte desde 30-06-2024:** sistemas existentes podem usar `yum`, `systemd` e o pacote `acpid` dos repositórios históricos. Não use instruções de atualização/instalação do CentOS 7 como procedimento para AlmaLinux 9. Não exponha um CentOS 7 à rede pública [2][5].

## 3. Requisitos e planejamento

### 3.1 Requisitos

| Item | Requisito para este procedimento |
|---|---|
| Host | Windows 10/11 x86_64 com Oracle VirtualBox instalado e VM `LAMP-SRV01` registrada |
| Guest principal | AlmaLinux 9 x86_64 instalado e inicializável; acesso local ao console ou SSH como `adminlab` com `sudo` |
| Guest legado | CentOS Linux 7 x86_64 somente para operação histórica/laboratório isolado |
| Recursos | Sem requisito especial de CPU/RAM além dos requisitos do sistema guest e do VirtualBox; ACPI não demanda serviço web nem porta de rede |
| Rede | NAT, Bridge ou Host-Only são independentes do canal ACPI; desligamento ACPI local host→VM não requer abrir portas IP |
| Ferramentas opcionais | `acpid` e `acpi_listen`, caso disponíveis; `systemctl`, `journalctl`, `rpm`, `dnf`/`yum` |

O manual do VirtualBox deve ser consultado para requisitos e compatibilidade da versão específica instalada. Não há dependência de LAMP, SSH, `httpd`, `firewalld`, NetworkManager, Webmin, PHP ou banco de dados para o funcionamento da interface ACPI.

### 3.2 Planejamento e convenções

O nome esperado da VM no VirtualBox é `LAMP-SRV01`. Dentro do AlmaLinux/CentOS, os comandos de diagnóstico são executados como `adminlab`; operações de pacote e controle de serviço usam `sudo`. Os comandos `VBoxManage` são comandos do **host Windows**, não do shell Linux guest. Exemplos PowerShell usam o executável instalado pelo VirtualBox. Se ele não estiver no `PATH`, use o caminho padrão abaixo ou ajuste ao diretório real de instalação.

Não é preciso editar arquivos de configuração do Linux para habilitar o dispositivo ACPI virtual. A configuração deve ser verificada no VirtualBox Manager ou por `VBoxManage showvminfo`. No AlmaLinux 9, não crie um unit `acpid` manualmente antes de confirmar que o pacote fornece essa unidade.

## 4. Instalação e configuração no AlmaLinux 9

### 4.1 Identificar a distribuição e estado da VM

No terminal da VM, como `adminlab`:

```bash
cat /etc/os-release
uname -m
systemd --version
```

`cat /etc/os-release` identifica a distribuição e versão; `uname -m` deve retornar `x86_64` para a arquitetura deste capítulo; `systemd --version` confirma o gerenciador de sistema. Não prossiga com as instruções de AlmaLinux se o sistema identificado for CentOS 7.

Para confirmar privilégios administrativos, execute:

```bash
sudo -v
```

O comando valida a credencial sudo sem alterar configurações. Resultado esperado: retorno ao prompt sem erro.

### 4.2 Confirmar ACPI na configuração do VirtualBox

No host Windows, encerre a VM de forma ordenada antes de alterar propriedades de hardware. Não use “Salvar estado” como se fosse desligamento. No VirtualBox Manager:

1. Selecione `LAMP-SRV01` e confirme que o estado é **Desligada**.
2. Abra **Configurações > Sistema > Placa-mãe**.
3. Confirme que **Habilitar ACPI** está marcado. A nomenclatura/localização pode variar um pouco conforme versão.
4. Salve as alterações e inicie a VM.

Alternativamente, no **PowerShell do host Windows**, consulte a configuração:

```powershell
& "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" showvminfo "LAMP-SRV01" --machinereadable | Select-String -Pattern '^acpi='
```

Esse comando consulta propriedades da VM por nome. Resultado esperado: linha `acpi="on"` (o formato pode diferir na exibição). Se o executável estiver em outro diretório, substitua o caminho pelo local instalado. O manual registra que alterações com `modifyvm` devem ser feitas com a VM desligada [1].

Para habilitar ACPI se estiver desabilitada, com a VM completamente desligada, execute no PowerShell do host:

```powershell
& "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" modifyvm "LAMP-SRV01" --acpi on
```

`modifyvm` altera a configuração da VM registrada; `--acpi on` ativa a interface ACPI virtual. Execute no host e não dentro do Linux. Depois confirme novamente com `showvminfo` e inicie a VM. Não altere a identidade de uma VM em execução.

### 4.3 Verificar tratamento ACPI do sistema antes de instalar pacote

No AlmaLinux 9, como `adminlab`:

```bash
systemctl status systemd-logind --no-pager
journalctl -b -u systemd-logind --no-pager
```

O primeiro comando verifica o estado do serviço de sessão/gerenciamento; o segundo mostra mensagens desta inicialização. Estado `active (running)` é normal. A presença do serviço ativo não garante que todo evento ACPI seja encaminhado, então o teste real de desligamento descrito na seção 6 é decisivo. Não pare nem desabilite `systemd-logind` para “testar ACPI”: isso pode afetar sessões e operações do sistema.

Verifique se o kernel expõe informações ACPI, sem presumir que todo caminho exista em toda versão:

```bash
ls -ld /sys/firmware/acpi /proc/acpi 2>/dev/null
```

Uma ou mais entradas presentes indicam interfaces expostas pelo kernel; ausência de `/proc/acpi` isoladamente não determina falha, pois interfaces modernas podem estar sob `/sys`.

### 4.4 Instalar `acpid` apenas se necessário e disponível

Para somente testar o botão de energia padrão do VirtualBox, avance à seção 6 antes de instalar `acpid`. Se for necessário observar eventos com `acpi_listen`, consulte primeiro os repositórios habilitados no **AlmaLinux 9**, como `adminlab`:

```bash
sudo dnf makecache
sudo dnf repoquery --available acpid
sudo dnf info acpid
```

`dnf makecache` atualiza os metadados locais; `repoquery` lista candidatos disponíveis nos repositórios configurados; `info` detalha o pacote, se encontrado. Se não houver resultado/candidato, não invente um URL RPM nem habilite um repositório aleatório. Confirme se os repositórios oficiais esperados estão habilitados e consulte o catálogo oficial da versão/distribuição [3][4]. A disponibilidade do pacote pode variar; ele pode não estar no conjunto de repositórios já habilitados.

Somente se a consulta mostrar o pacote correto de origem confiável e a necessidade estiver estabelecida, instale-o no AlmaLinux 9:

```bash
sudo dnf install acpid
```

Leia a transação proposta antes de confirmar. Em seguida verifique os arquivos e a unidade fornecidos pelo pacote:

```bash
rpm -q acpid
rpm -ql acpid | grep -E '/(acpid|acpi_listen)$|systemd'
systemctl list-unit-files 'acpid*'
```

Se `rpm -q` disser que o pacote não está instalado, a instalação não foi concluída. Se não houver pacote/unidade nos repositórios atuais, pare aqui: **não crie uma unidade systemd manualmente** e não assuma que o nome do serviço seja o mesmo em todas as distribuições.

Se o pacote instalado realmente fornecer `acpid.service`, inicie e habilite a unidade com:

```bash
sudo systemctl enable --now acpid.service
systemctl status acpid.service --no-pager
```

`enable --now` configura inicialização automática e inicia o serviço imediatamente. Resultado esperado: `enabled` e `active (running)`. Se o pacote não fornecer exatamente essa unidade, use o nome listado por `systemctl list-unit-files` e a documentação correspondente; não execute esse comando às cegas.

> [!NOTE]
> `acpid` é opcional para a resposta de desligamento do VirtualBox quando outro componente do sistema guest já trata o evento. Sua instalação é pertinente sobretudo quando se quer escutar/despachar eventos por esse daemon. Não atribua ao daemon a habilitação ACPI da VM.

## 5. Procedimento histórico: CentOS Linux 7

> [!WARNING]
> CentOS Linux 7 encerrou o suporte em 30 de junho de 2024. Esta seção serve para compreender ou manter temporariamente uma VM legada já existente, em laboratório isolado. Não é recomendação de instalação nova nem de produção; planeje migração para AlmaLinux 9 ou outra plataforma suportada [2].

Não misture `yum` desta seção com os comandos `dnf` da seção AlmaLinux. Confirme o sistema antes de agir:

```bash
cat /etc/centos-release
uname -m
```

Em um CentOS Linux 7 legado, `cat /etc/centos-release` deve identificar explicitamente a versão 7; se não, não aplique esta seção.

Historicamente, verifique pacote e repositórios existentes:

```bash
sudo yum makecache
yum info acpid
rpm -q acpid
```

`yum info` consulta metadados e `rpm -q` confirma instalação local. Repositórios de sistemas EOL podem ter sido movidos/arquivados; se `yum` não localizar o pacote, não altere repositórios com scripts aleatórios nem desative a verificação TLS. Trate a indisponibilidade como sinal de que não se deve improvisar uma fonte de pacotes.

Se o pacote estiver disponível em origem que o administrador já validou como apropriada para o sistema legado, instale-o:

```bash
sudo yum install acpid
```

Confirme se o pacote fornece a unidade e os binários:

```bash
rpm -ql acpid | grep -E '/(acpid|acpi_listen)$|systemd'
systemctl list-unit-files 'acpid*'
```

Em instalações CentOS 7 com a unidade `acpid.service` fornecida, habilite e inicie:

```bash
sudo systemctl enable --now acpid.service
systemctl status acpid.service --no-pager
```

Resultado esperado: serviço habilitado e ativo. Se a unidade não existir, consulte o conteúdo do pacote e logs; não fabrique um nome ou arquivo unitário. O VirtualBox também deve ter ACPI habilitado, conforme seção 4.2.

## 6. Integração com VirtualBox, desligamento e reinicialização

### 6.1 Desligamento por evento ACPI

Primeiro, salve o trabalho e confirme que não há operações críticas no guest. Existem duas formas equivalentes para enviar o evento do host:

**Pelo VirtualBox Manager:** com a VM iniciada, use **Máquina > ACPI Shutdown** (a tradução/localização do menu pode variar). Isso simula solicitação de pressionamento do botão de energia ao guest. Não escolha “Desligar”/“Fechar a máquina” com opção de desligamento forçado.

**Pelo PowerShell do Windows host:**

```powershell
& "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" controlvm "LAMP-SRV01" acpipowerbutton
```

`controlvm` envia uma ação a uma VM em execução; `acpipowerbutton` envia sinal de desligamento ACPI, como pressionar o botão de energia, conforme o comando documentado pela Oracle [1]. O usuário Windows precisa ter acesso ao processo/VM VirtualBox. Resultado esperado: Linux inicia o desligamento ordenado e a VM passa a estado **Desligada** no Manager. Esse comando não é um corte imediato de energia; a resposta depende do guest e das políticas do sistema.

### 6.2 Desligamento dentro do Linux

Como administrador autorizado dentro do guest, a alternativa previsível para desligar é:

```bash
sudo systemctl poweroff
```

O comando solicita o desligamento ordenado do Linux, independentemente de um evento ACPI iniciado pelo host. Use-o para manutenção; não o use como prova isolada da rota ACPI host→guest.

### 6.3 Reinicialização

O evento `acpipowerbutton` é uma solicitação de botão de energia e não deve ser documentado como comando de reboot. Para reinicializar o guest de forma ordenada, entre no Linux e execute:

```bash
sudo systemctl reboot
```

Ou, no VirtualBox Manager, solicite reinicialização pelo sistema convidado, quando a opção estiver disponível. Aguarde o boot completar e valide novamente o serviço. Não use `VBoxManage controlvm ... reset` como reboot normal: reset equivale a reinicialização abrupta e pode causar perda de dados ou corrupção de sistema de arquivos.

### 6.4 Quando a VM não responde

Aguarde a finalização e verifique console e logs antes de tomar ação. Se houver necessidade operacional urgente e o guest estiver comprovadamente travado, a opção de desligamento forçado no VirtualBox interrompe a alimentação virtual e tem risco semelhante a remover energia de um computador. Use apenas como último recurso, documente o incidente e execute verificações do sistema de arquivos/bancos na inicialização seguinte. Para serviços LAMP, desligamentos abruptos podem deixar transações incompletas.

## 7. Testes, validação e logs

### 7.1 Confirmar utilitários e listener opcional

Se `acpid` foi instalado e seus arquivos estão no `PATH`, valide:

```bash
command -v acpid
command -v acpi_listen
systemctl is-enabled acpid.service
systemctl is-active acpid.service
```

`command -v` informa a localização do executável; `is-enabled` deve retornar `enabled` se inicialização automática foi configurada; `is-active` deve retornar `active`. Se os executáveis não existirem, não significa por si só que o botão ACPI do VirtualBox falhará: pode simplesmente não haver o daemon/cliente instalado.

Para observar eventos, abra um console Linux e execute como `adminlab`:

```bash
acpi_listen
```

O processo permanece aguardando eventos. Em outra janela do host, envie uma vez o comando `acpipowerbutton` da seção 6.1. O guest pode começar a desligar logo após a entrega, então não interprete ausência de uma linha impressa como prova conclusiva de falha. Saia do listener com `Ctrl+C` se ainda estiver ativo. Se evento for exibido, registre a saída exata para diagnóstico; nomes/formato variam conforme dispositivo e handler.

> [!CAUTION]
> Executar o teste `acpipowerbutton` pode desligar a VM. Salve o trabalho, encerre processos críticos e não use o teste durante atualização, backup, escrita de banco ou manutenção de disco.

### 7.2 Teste operacional recomendado

1. Na VM, confirme que o sistema está ocioso e, se pertinente, registre o horário:

   ```bash
   date --iso-8601=seconds
   uptime
   ```

2. No host, envie `VBoxManage controlvm "LAMP-SRV01" acpipowerbutton`.
3. Observe o console virtual e o estado no VirtualBox Manager.
4. Critério de aprovação: o sistema guest encerra seus serviços e alcança estado **Desligada** sem ação forçada. O teste comprova o percurso funcional ainda que `acpi_listen` não esteja instalado.
5. Inicie novamente a VM pelo Manager e valide boot normal.

### 7.3 Logs e diagnóstico do guest

No AlmaLinux 9, como `adminlab`:

```bash
sudo journalctl -b -k --no-pager | grep -iE 'ACPI|button|power'
sudo journalctl -b -u systemd-logind --no-pager
sudo journalctl -b -u acpid.service --no-pager
```

Os comandos consultam mensagens do kernel, do `systemd-logind` e do `acpid` na inicialização atual. A última consulta é aplicável somente se a unidade existir. A ausência de mensagens com “ACPI” não prova falha: log level, versão de kernel e handler afetam o conteúdo.

Para examinar o boot anterior após uma tentativa de desligamento/reinicialização:

```bash
sudo journalctl -b -1 --no-pager
```

`-b -1` seleciona o boot anterior, se o journal persistente e os registros estiverem disponíveis. Caso contrário, use o journal existente e a captura do console; a ausência de boot anterior retido não deve ser confundida com falha ACPI.

## 8. Segurança, administração, manutenção e recuperação

### 8.1 Segurança

O canal de sinalização ACPI usado pelo VirtualBox é uma ação de controle do host sobre uma VM, não um serviço TCP do guest. Não abra portas no `firewalld` para que o comando local do Manager funcione. Restrinja o acesso à conta Windows que administra o VirtualBox e proteja o console e os arquivos da VM.

Não exponha interfaces administrativas, SSH, Webmin ou credenciais em redes públicas como parte deste procedimento. ACPI não exige senha nova, regra de firewall, usuário adicional, certificado TLS ou serviço de rede. A conta `adminlab` deve manter privilégios mínimos e usar `sudo` apenas para tarefas administrativas autorizadas. Não inclua senhas reais em scripts, histórico de terminal, documentação ou capturas.

Diferencie **laboratório** de **produção**: em laboratório, pode-se executar teste controlado após salvar dados; em produção, coordene janela de manutenção, notifique responsáveis por cargas de trabalho, confirme backup recuperável e monitore o desligamento. Não utilize VM CentOS 7 EOL em produção conectada a redes não confiáveis.

### 8.2 Operação e manutenção

Verificar configuração de ACPI é uma tarefa de inventário, não algo que exija alteração periódica. Após atualização do VirtualBox, migração/clonagem da VM ou mudança de hardware virtual, revalide `acpi="on"` com `showvminfo` e execute teste controlado. Atualizações do AlmaLinux devem seguir o ciclo de manutenção regular da organização; este capítulo não prescreve atualizações de aplicações.

Para verificar status de `acpid` quando instalado:

```bash
systemctl status acpid.service --no-pager
systemctl is-enabled acpid.service
```

Para reiniciar o daemon somente se ele estiver instalado, a unidade existir e houver motivo administrativo:

```bash
sudo systemctl restart acpid.service
```

Reiniciar `acpid` não é requisito para testar o botão VirtualBox e não reinicializa o guest.

### 8.3 Backup e restauração

Não existe arquivo de configuração Linux específico de ACPI que este procedimento altere no guest. A opção `--acpi` pertence à definição da VM VirtualBox. Antes de mudanças planejadas, registre a configuração e garanta backup/snapshot consistente conforme política local. Snapshot não substitui backup independente e não deve ser tomado enquanto o guest realiza operações sensíveis sem avaliar consistência.

No host Windows, exporte a definição legível da VM como registro operacional usando PowerShell:

```powershell
& "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" showvminfo "LAMP-SRV01" --machinereadable | Out-File -Encoding utf8 "$env:USERPROFILE\Documents\LAMP-SRV01-showvminfo.txt"
```

O comando salva propriedades da VM num arquivo de inventário; não copia nem faz backup do disco virtual. Guarde o arquivo com controle de acesso, pois metadados podem revelar informações de ambiente. Para recuperar a configuração ACPI, desligue a VM e reative-a no Manager ou use `modifyvm --acpi on` conforme seção 4.2. Restauração de disco/snapshot/appliance deve seguir o procedimento de backup próprio do ambiente VirtualBox; não tente reparar ACPI alterando partições ou arquivos de boot.

## 9. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| O comando `acpipowerbutton` falha informando que a VM não está executando | VM desligada, em estado salvo ou nome incorreto | No host, confira o nome/estado em VirtualBox Manager; execute `VBoxManage list vms` | Inicie a VM e use exatamente o nome registrado. Não use `modifyvm` para substituir controle de VM em execução. |
| O sinal é aceito, mas o guest continua ligado | ACPI virtual desativada, guest não processa botão, política de energia ou VM ocupada | Confirme `acpi="on"` com `showvminfo`; consulte console e `journalctl`; teste desligamento pelo próprio guest | Desligue a VM, habilite ACPI pelo Manager/`modifyvm --acpi on`, inicialize e repita em janela segura. Verifique política do sistema; não force a energia como rotina. |
| `acpi_listen: command not found` | `acpid`/cliente não instalado ou pacote não disponível no repositório | AlmaLinux: `dnf repoquery --available acpid`; legado: `yum info acpid` | No AlmaLinux, instale somente se pacote estiver disponível em origem validada e listener for necessário. Não é pré-requisito para o desligamento padrão. |
| `Unit acpid.service could not be found` | Pacote ausente ou pacote não fornece essa unidade nessa versão | `rpm -q acpid`, `rpm -ql acpid`, `systemctl list-unit-files 'acpid*'` | Instale apenas pacote confirmado e use unidade listada. Não crie unit file manualmente nem confunda com `systemd-logind`. |
| `acpi_listen` não mostra saída no teste | Evento não chega ao daemon, botão tratado por outro mecanismo, sessão encerrada pelo desligamento ou formato não observado | Teste novamente com listener ativo antes do evento; consulte logs de kernel e serviço; avalie se o guest desligou | Priorize critério operacional: desligamento limpo após ACPI. Se não desligar, valide ACPI no VirtualBox e logs. A ausência de linha isolada não é conclusiva. |
| CentOS 7 não localiza `acpid` ao executar `yum install` | Sistema EOL e repositórios arquivados/inativos | `cat /etc/centos-release`; examine a saída de `yum makecache` e `yum info acpid` | Não instale RPM de origem aleatória nem desative TLS. Mantenha isolado e planeje migração; para AlmaLinux 9 use exclusivamente `dnf`. |
| A VM para abruptamente durante o teste | Foi escolhida ação forçada/reset em vez do evento ACPI, ou política personalizada desligou imediatamente | Reveja a ação no Manager/histórico da operação e logs do guest após boot | Refaça somente após backup e usando `ACPI Shutdown` ou `acpipowerbutton`. Se houve corte forçado, verifique sistema de arquivos e aplicações antes de uso normal. |
| O operador tenta executar `VBoxManage` dentro do Linux e não encontra o comando | Comando de host foi executado no guest | Identifique o prompt/terminal e confira se está no PowerShell Windows ou shell Linux | Execute `VBoxManage` no host Windows com caminho correto. Dentro do Linux, use `systemctl` para controle de energia local. |
| `modifyvm --acpi on` recusa alteração | A VM está em execução ou em estado salvo | Consulte o estado no VirtualBox Manager | Faça desligamento ordenado e confirme estado **Desligada**; então altere a configuração e verifique novamente. |

## 10. Checklist de conclusão

- [x] Confirmei que o sistema guest é AlmaLinux 9 (linha principal) ou identifiquei expressamente CentOS 7 como sistema legado.
- [x] No host Windows, confirmei que a VM registrada se chama `LAMP-SRV01`.
- [x] Verifiquei no Manager ou em `showvminfo` que ACPI está habilitada.
- [x] Não confundi ACPI com VirtualBox Guest Additions.
- [x] Em AlmaLinux 9, verifiquei o comportamento padrão antes de instalar daemon opcional.
- [x] Se instalei `acpid`, confirmei disponibilidade/origem do pacote, arquivos e nome da unidade antes de habilitá-la.
- [x] Se testei `acpi_listen`, iniciei-o antes de enviar evento e interpretei a ausência de evento com cautela.
- [x] Testei desligamento controlado com `ACPI Shutdown` ou `VBoxManage controlvm "LAMP-SRV01" acpipowerbutton` e confirmei que a VM encerrou sem corte forçado.
- [x] Diferenciei desligamento ACPI de `systemctl reboot` e de reset abrupto.
- [x] Consultei logs do guest e registrei o resultado do teste.
- [x] Em ambiente de produção, coordenei janela, proteção de dados e acesso administrativo.
- [x] Não abri portas de rede nem expus credenciais para habilitar ACPI.
- [x] Tratei CentOS Linux 7 como EOL e não o utilizei como recomendação de produção.

## 11. Referências

- https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/ "Oracle VirtualBox User Guide, Release 7.2"  
- https://www.centos.org/centos-linux/ "CentOS Linux: ciclo de vida e fim de suporte do CentOS Linux 7"  
- https://repo.almalinux.org/almalinux/9/ "Repositório oficial AlmaLinux 9"  
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool "Red Hat Enterprise Linux 9: Managing software with the DNF tool"  
- https://www.centos.org/cl-vs-cs/ "CentOS: diferenças entre CentOS Linux e CentOS Stream"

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
