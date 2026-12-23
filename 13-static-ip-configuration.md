# Capítulo 13 — Configuração de endereço IP fixo

**Data de elaboração:** 2026-12-04  
**Servidor de referência:** `LAMP-SRV01` — x86_64  
**Sistema principal deste capítulo:** AlmaLinux 9  
**Hospedeiro:** Windows 10/11 com Oracle VM VirtualBox  
**Endereço ilustrativo:** `192.168.10.100/24`

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos técnicos](#2-conceitos-técnicos)
3. [Requisitos e pressupostos](#3-requisitos-e-pressupostos)
4. [Planejamento e topologia](#4-planejamento-e-topologia)
5. [Procedimento principal: AlmaLinux 9](#5-procedimento-principal-almalinux-9)
6. [Rede no VirtualBox e acesso a partir do Windows](#6-rede-no-virtualbox-e-acesso-a-partir-do-windows)
7. [Rotas, firewall e integração](#7-rotas-firewall-e-integração)
8. [Validação e testes](#8-validação-e-testes)
9. [Procedimento histórico: CentOS Linux 7](#9-procedimento-histórico-centos-linux-7)
10. [Administração, manutenção, backup e restauração](#10-administração-manutenção-backup-e-restauração)
11. [Segurança](#11-segurança)
12. [Troubleshooting](#12-troubleshooting)
13. [Checklist de conclusão](#13-checklist-de-conclusão)
14. [Referências](#14-referências)

## 1. Identificação, objetivo e resultado

Este capítulo descreve como planejar e configurar um endereço IPv4 estático, máscara, gateway padrão e servidores DNS para a VM `LAMP-SRV01`. O procedimento principal usa `nmcli` e NetworkManager no AlmaLinux 9. Também aborda rotas, `firewalld`, conectividade e os modos de rede NAT, Bridge e Host-only do VirtualBox.

Ao concluir, a conexão persistente do AlmaLinux terá IPv4 `192.168.10.100/24`, gateway `192.168.10.1` e DNS `1.1.1.1` e `8.8.8.8`; o nome local da conexão será `LAMP-SRV01-static`. A VM terá acesso ao Windows hospedeiro conforme o modo de rede escolhido e às redes externas somente se a rede upstream fornecer conectividade e rota. O IP é um exemplo: não o aplique sem confirmar que `192.168.10.0/24` é realmente a rede alcançável pela interface Bridge e que `.100` está livre/reservado.

> [!WARNING]
> Alterar o endereço ou ativar uma conexão remotamente pode interromper a sessão SSH. Mantenha aberto o console da VM no VirtualBox e execute primeiro a identificação e o planejamento abaixo. Não presuma que a faixa ilustrativa corresponde à LAN real.

## 2. Conceitos técnicos

IPv4 é um endereço de 32 bits, normalmente escrito em quatro octetos decimais. A notação CIDR `/24` significa que 24 bits identificam a rede e os 8 restantes identificam os endereços de host. Para este exemplo, `/24` equivale à máscara `255.255.255.0`; a rede é `192.168.10.0`, o broadcast é `192.168.10.255`, e `192.168.10.100` é um endereço de host. O gateway `192.168.10.1` é o roteador de próximo salto para destinos que não pertencem à rede local. O gateway precisa ser alcançável pela interface e pela mesma rede de camada 2/sub-rede apropriada.

DNS traduz nomes como `wp.exemplo.test` ou domínios públicos em registros/endereço. Os DNS configurados são resolvedores recursivos indicados ao sistema; `1.1.1.1` e `8.8.8.8` são exemplos públicos e podem estar sujeitos a política, bloqueio ou indisponibilidade da rede. Configurar servidores DNS não cria conectividade de Internet. O nome reservado `.test` é para testes e não deve ser esperado em DNS público.

No AlmaLinux 9, NetworkManager mantém perfis de conexão. `nmcli connection modify` altera o perfil persistente; `nmcli connection up` ativa-o. Interface (dispositivo) e conexão (perfil) são conceitos distintos: uma interface como `enp0s3` pode ser controlada por um perfil com outro nome. A documentação RHEL 9 demonstra a configuração de `ipv4.method manual`, endereços, gateway, DNS, ativação e verificação com `ip` e `nmcli` [1].

Uma rota conectada à sub-rede é instalada a partir do endereço e prefixo; a rota padrão determina o próximo salto quando não há rota mais específica. Não se deve adicionar rota padrão duplicada sem uma necessidade de roteamento e métricas explicitamente planejada. `firewalld` controla tráfego local permitido, mas não corrige endereço, gateway, DNS, ligação Bridge ou regras no roteador [5].

## 3. Requisitos e pressupostos

- VM `LAMP-SRV01`, arquitetura x86_64, executando AlmaLinux 9 atualizado e inicializado. A família AlmaLinux 9 tem suporte ativo publicado até 31 de maio de 2027 e suporte de segurança até 31 de maio de 2032; cada versão secundária deixa de ser suportada quando a seguinte é lançada. Confirme a versão menor e o ciclo vigente na página oficial antes da implantação [4].
- VirtualBox instalado no Windows 10/11, com adaptador virtual habilitado e a interface de rede física adequada selecionada se utilizar Bridge.
- Conta administrativa `adminlab` com privilégio `sudo`; o sistema deve usar NetworkManager. Os comandos abaixo são executados no terminal da VM, por SSH com console disponível ou diretamente no console VirtualBox.
- Um endereço IPv4 não duplicado, fora do pool DHCP ou reservado no servidor DHCP. Confirme faixa, gateway, VLAN, máscara e política DNS com o administrador da LAN; não use arbitrariamente um IP público ou uma sub-rede diferente.
- Para acesso do Windows ao servidor no mesmo segmento sem encaminhamento de portas, escolha Bridge e uma configuração que pertença à LAN do hospedeiro. O IP de exemplo só serve se a LAN e o gateway forem efetivamente `192.168.10.0/24` e `192.168.10.1`.

Não é necessário instalar ferramenta de rede adicional. Se `nmcli` não existir ou `NetworkManager` não estiver ativo, pare e confirme a imagem/versão e o serviço antes de alterar arquivos ou instalar pacotes. Não misture instruções de Debian/Ubuntu.

## 4. Planejamento e topologia

| Parâmetro | Valor de referência | Observação |
|---|---|---|
| VM/hostname | `LAMP-SRV01` | Nome do servidor; este capítulo não muda hostname |
| Interface provável | `enp0s3` | Apenas exemplo; identificar o nome real |
| Perfil de conexão | `LAMP-SRV01-static` | O procedimento o cria associado à interface existente |
| IPv4 | `192.168.10.100/24` | IP da VM em Bridge na LAN ilustrada |
| Máscara | `255.255.255.0` | Prefixo `/24` |
| Gateway padrão | `192.168.10.1` | Deve existir e responder na rede upstream |
| DNS | `1.1.1.1`, `8.8.8.8` | Resolvedores; podem ser substituídos pela política local |
| Portas de administração/serviço | TCP 22 (SSH), 80 (HTTP), 443 (HTTPS quando configurado) | Abrir somente os serviços necessários |
| Hostname de aplicação | `wp.exemplo.test` | Placeholder para testes; não é DNS público |

Fluxo pretendido em Bridge:

```mermaid
flowchart LR
  W[Windows 10/11] <-->|LAN física / Bridge| R[Roteador ou rede upstream]
  V[VirtualBox Bridge] <-->|Adaptador virtual ligado à NIC física| R
  V <-->|enp0s3: 192.168.10.100/24| G[LAMP-SRV01 AlmaLinux 9]
  G -->|DNS UDP/TCP 53| D[Resolvedores configurados]
  G -->|gateway 192.168.10.1| R
  W -->|SSH 22 / HTTP 80 / HTTPS 443 conforme firewall| G
```

Em Bridge, a VM participa da rede ligada ao adaptador físico escolhido e precisa obedecer às regras dessa rede: DHCP/reserva, VLAN, autenticação Wi-Fi, isolamento de clientes e firewall do hospedeiro/roteador. Não configure no servidor apenas um IP “parecido” com o IP do Windows; endereço, prefixo e gateway têm de ser válidos na LAN em que o adaptador Bridge está conectado.

## 5. Procedimento principal: AlmaLinux 9

### 5.1 Confirmar sistema, privilégios e estado da rede

No console da VM ou em uma sessão SSH de `adminlab`, confirme a versão e a presença do NetworkManager:

```bash
cat /etc/os-release
nmcli --version
systemctl is-active NetworkManager
```

`cat` e `nmcli --version` podem ser executados como `adminlab`; a consulta ao estado também costuma ser permitida sem privilégios. Resultado esperado: identificação AlmaLinux 9, versão do cliente `nmcli` e `active`. Se o sistema for CentOS 7, não use este procedimento como linha principal; siga a seção 9, de caráter histórico.

Liste perfis e dispositivos:

```bash
nmcli connection show
nmcli device status
ip -br link
ip -br -4 address
```

Esses comandos são somente leitura. Identifique a placa Ethernet (`DEVICE`) ligada, por exemplo `enp0s3`, e a conexão que a controla. Se a placa estiver sem perfil, desconectada ou houver múltiplas interfaces, investigue a topologia da VM antes de continuar. Os exemplos seguintes adotam `enp0s3`; substitua-o pelo nome real em todos os comandos. Não copie o nome presumido às cegas.

Registre estado e configuração atuais para recuperação:

```bash
nmcli -f NAME,UUID,TYPE,DEVICE connection show
nmcli device show enp0s3
ip -4 route
```

`nmcli device show` e `ip route` não alteram configuração. Anote o nome do perfil ligado a `enp0s3`, endereço atual, gateway, DNS e rotas antes de prosseguir.

### 5.2 Verificar a rede upstream e escolher Bridge

No Windows, verifique o IPv4 do adaptador conectado à rede que será selecionada para Bridge:

```powershell
ipconfig
```

No PowerShell, é uma consulta local. Confirme com o responsável pela rede que `192.168.10.0/24` é a sub-rede dessa interface, que `192.168.10.1` é seu gateway, e que `192.168.10.100` está disponível e reservado/excluído do DHCP. Um teste de ping sem resposta não comprova que o endereço esteja livre; consulte o DHCP/IPAM e política da rede. Em Wi-Fi corporativo ou redes com isolamento, Bridged pode ser bloqueado ou limitado; use apenas uma rede autorizada.

No VirtualBox Manager, desligue a VM de forma limpa. Abra **Configurações > Rede > Adaptador 1**, marque **Habilitar placa de rede**, escolha **Placa em modo Bridge (Bridged Adapter)** e selecione no campo de nome o adaptador físico correto do Windows, conectado à LAN planejada. Mantenha o tipo de placa padrão oferecido pelo VirtualBox salvo requisito documentado. Inicie a VM. O procedimento exato de interface gráfica pode variar conforme versão do VirtualBox; consulte o manual da versão instalada [2].

### 5.3 Criar perfil persistente de IPv4 estático

> [!CAUTION]
> O comando de ativação pode derrubar SSH e tornar o endereço anterior inacessível. Execute pelo console VirtualBox sempre que possível. Não desligue nem feche o console até validar a nova conexão.

Com privilégio administrativo via `sudo`, crie um novo perfil dedicado para a interface identificada. Este comando associa o nome escolhido ao nome real da interface:

```bash
sudo nmcli connection add type ethernet con-name "LAMP-SRV01-static" ifname enp0s3
```

Resultado esperado: uma conexão Ethernet chamada `LAMP-SRV01-static`. Se já houver perfil com esse nome, examine-o com `nmcli connection show "LAMP-SRV01-static"` em vez de duplicar. Criar um perfil adicional pode deixar outros perfis disponíveis; confira quais estão ativos antes de ativá-lo.

Defina endereço, gateway e DNS de forma persistente:

```bash
sudo nmcli connection modify "LAMP-SRV01-static" \
  ipv4.method manual \
  ipv4.addresses 192.168.10.100/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "1.1.1.1 8.8.8.8" \
  ipv4.ignore-auto-dns yes \
  ipv4.never-default no \
  connection.autoconnect yes
```

`connection modify` altera o perfil persistido no NetworkManager, e `sudo` é necessário para modificar a conexão do sistema. `ipv4.method manual` desativa DHCP para a configuração IPv4 desse perfil; `ipv4.addresses` define o endereço/prefixo; `ipv4.gateway` configura a rota padrão; `ipv4.dns` lista resolvedores; `ignore-auto-dns yes` evita combinar DNS obtido automaticamente para IPv4; `never-default no` permite que esse perfil seja candidato a rota padrão; `autoconnect yes` solicita ativação automática. Não há arquivo manual a editar: NetworkManager armazena o perfil em sua configuração do sistema.

Inspecione os parâmetros gravados antes de ativar:

```bash
nmcli connection show "LAMP-SRV01-static"
```

Resultado esperado: `ipv4.method: manual`, `ipv4.addresses: 192.168.10.100/24`, gateway `.1`, dois DNS e autoconnect habilitado. Se algum campo diferir, corrija antes de ativar. A forma `nmcli connection modify ... ipv4.method manual ipv4.addresses ... ipv4.gateway ... ipv4.dns ...` corresponde ao procedimento oficial documentado para RHEL 9 [1].

### 5.4 Ativar perfil e confirmar persistência

Pelo console da VM, ative o perfil:

```bash
sudo nmcli connection up "LAMP-SRV01-static"
```

Resultado esperado: mensagem de conexão ativada. Se houver falha, não apague o perfil anterior; consulte os logs na seção 12. Confirme estado de perfil, dispositivo, endereços e rotas:

```bash
nmcli connection show --active
nmcli device status
ip -4 address show dev enp0s3
ip -4 route
ip route get 1.1.1.1
```

Esperado: `enp0s3` com `192.168.10.100/24`; uma rota conectada para `192.168.10.0/24`; uma única rota `default via 192.168.10.1 dev enp0s3` (métrica pode variar); `ip route get 1.1.1.1` indica a interface e gateway planejados. Se várias conexões gerarem mais de uma rota padrão, corrija a concorrência de perfis/métricas, não acrescente outra rota padrão por tentativa.

Confirme DNS aplicado:

```bash
nmcli device show enp0s3
cat /etc/resolv.conf
```

O estado da interface deve mostrar os DNS pretendidos. `/etc/resolv.conf` é apresentado para diagnóstico; não o edite manualmente como configuração persistente quando NetworkManager o administra, pois poderá ser recriado. O conteúdo observado pode ter diferenças de formatação ou integração com resolvedor local, mas os servidores ativos devem corresponder à política esperada.

### 5.5 Persistência após reinício

A persistência vem do perfil de conexão e de `connection.autoconnect yes`, não de um comando temporário `ip address`. Confira os valores:

```bash
nmcli -g connection.id,connection.interface-name,connection.autoconnect,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "LAMP-SRV01-static"
```

Depois de concluir os testes, reinicie a VM em uma janela apropriada:

```bash
sudo systemctl reboot
```

Comando administrativo que encerra a sessão e reinicia o sistema; prefira console se houver dúvida de acesso. Após o retorno, entre como `adminlab` e repita `nmcli connection show --active`, `ip -4 address show dev enp0s3`, `ip -4 route` e `nmcli device show enp0s3`. O IP, a rota padrão e DNS devem permanecer iguais.

## 6. Rede no VirtualBox e acesso a partir do Windows

O modo de rede do hipervisor define conectividade distinta da configuração IP dentro da VM. O VirtualBox documenta que Bridge liga a VM à placa de rede do hospedeiro; Host-only cria uma rede entre hospedeiro e VMs sem depender da interface física; NAT permite saída da VM, mas conexões iniciadas de fora exigem encaminhamento de portas [2].

| Modo VirtualBox | VM → Internet/LAN | Windows hospedeiro → VM | Uso e implicação para o IP |
|---|---|---|---|
| NAT | Em geral, saída através do NAT do VirtualBox | Não há acesso direto de entrada por padrão; requer regra de port forwarding | O IP privado do guest é fornecido pela rede NAT do VirtualBox, frequentemente não `192.168.10.0/24`. Não aplique o exemplo `.100/24` sem redesenhar a topologia. NAT não promete nem fornece acesso direto do Windows ao endereço do guest. |
| Bridge | A VM aparece na rede ligada ao adaptador físico, conforme política dessa rede | Em geral, o host consegue acessar o guest pela LAN, se firewall, isolamento e roteamento permitirem | Opção apropriada para tornar o servidor diretamente acessível na mesma LAN do host. O IP estático deve pertencer à sub-rede daquela LAN e o gateway deve ser o gateway upstream real. |
| Host-only | Não, por si só; não oferece saída à rede física/Internet | Sim, entre host e VM na rede host-only se endereços, firewall e adaptador estiverem ativos | Adequado para administração isolada. Use endereçamento da rede host-only criada no VirtualBox, não automaticamente `192.168.10.100/24`. Para Internet seria necessária uma segunda interface e roteamento deliberadamente projetados. |

A documentação Oracle descreve NAT como uma rede privada separada e explicitamente requer port forwarding para disponibilizar serviços do guest externamente; host-only limita conectividade ao host e às VMs participantes; Bridge integra a VM com a rede física [2]. Portanto, para acessar diretamente `http://192.168.10.100/` ou `ssh adminlab@192.168.10.100` a partir do Windows, configure Bridge com endereço válido na LAN, ou use Host-only e um IP da rede host-only se o acesso necessário for apenas do host. Não declare que NAT, sozinho, disponibiliza o endereço do guest ao Windows; regras de encaminhamento são outra arquitetura e não tornam o endereço interno do guest diretamente roteável.

Para ver endereço e rotas do Windows, use PowerShell:

```powershell
ipconfig
route print -4
```

Os comandos são de leitura. Compare a interface e o prefixo conectados com a rede escolhida. Para serviço HTTP, use navegador em `http://192.168.10.100/` somente se Apache estiver instalado/ativo e permitido no firewall. Para SSH, use um cliente SSH no Windows:

```powershell
ssh adminlab@192.168.10.100
```

O comando pede autenticação configurada; não inclua senha em linha de comando. O teste é pertinente apenas após configurar SSH e permitir acesso de forma segura.

## 7. Rotas, firewall e integração

### 7.1 Rotas

A rota padrão é gerada pelo parâmetro `ipv4.gateway`. Examine a tabela com:

```bash
ip -4 route
ip route get 192.168.10.1
ip route get 1.1.1.1
```

São consultas sem privilégio. A rota ao gateway deve sair por `enp0s3`; a rota a `1.1.1.1` deve usar o gateway `192.168.10.1`. Rotas adicionais devem ser configuradas apenas quando houver uma rede remota e próximo salto definidos pelo administrador. Exemplo de rota persistente para uma rede interna hipotética **somente se** `10.20.0.0/16` for acessível pelo roteador `192.168.10.254`:

```bash
sudo nmcli connection modify "LAMP-SRV01-static" \
  +ipv4.routes "10.20.0.0/16 192.168.10.254"
sudo nmcli connection up "LAMP-SRV01-static"
ip -4 route show 10.20.0.0/16
```

Não execute esse exemplo sem confirmação da rota e do próximo salto; ele não é necessário para o cenário base. `+ipv4.routes` acrescenta a rota ao perfil, e reativar a conexão aplica as alterações. Para desfazer exatamente essa rota:

```bash
sudo nmcli connection modify "LAMP-SRV01-static" \
  -ipv4.routes "10.20.0.0/16 192.168.10.254"
sudo nmcli connection up "LAMP-SRV01-static"
```

### 7.2 Firewalld para serviços necessários

O firewall é separado do endereçamento. Em AlmaLinux 9 use `firewalld`, não comandos de firewall de outras distribuições. Verifique serviço, zona ativa e regras:

```bash
sudo systemctl is-active firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

A consulta exige `sudo` em certas configurações. A interface deve estar associada a uma zona compatível com o nível de confiança da rede. Para um laboratório Bridge privado, se e somente se a política permitir e o nome da zona correta for `public`, habilite persistentemente SSH e HTTP (e HTTPS apenas se TLS estiver instalado/configurado):

```bash
sudo firewall-cmd --zone=public --permanent --add-service=ssh
sudo firewall-cmd --zone=public --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-services
```

Os comandos alteram a configuração permanente da zona `public` e recarregam-na; o resultado esperado é `ssh` e `http` na lista. Não habilite `https` antes de o serviço estar preparado, nem abra Webmin, banco de dados ou portas administrativas para toda a LAN/Internet sem autorização. Se a interface estiver em outra zona, use essa zona explicitamente e valide com `--get-active-zones`. A documentação RHEL explica firewalld, zonas, serviços e aplicação persistente das regras [5].

Para verificar vínculo zona/conexão, sem fazer alteração:

```bash
nmcli -f NAME,DEVICE,connection.zone connection show --active
sudo firewall-cmd --get-active-zones
```

Não desative o firewall como “correção”. A conectividade depende também do firewall do Windows, roteador e políticas de rede.

### 7.3 Integração com LAMP e nomes de teste

O endereço fixo permite que o Windows e clientes autorizados localizem serviços do servidor, desde que o VirtualBox, a LAN e firewalls permitam. Portas típicas são TCP 22 para SSH, TCP 80 para HTTP e TCP 443 para HTTPS quando configurado. O DNS público escolhido não cria um registro para `wp.exemplo.test`; para laboratório, configure resolução local nos clientes de forma controlada ou acesse o IP. Não altere o arquivo `hosts` sem necessidade e sem explicar que a alteração é local a cada cliente.

## 8. Validação e testes

Execute os testes na ordem abaixo para localizar a camada que falhou.

1. **Link e endereço**, como `adminlab`:

   ```bash
   nmcli device status
   ip -br -4 address
   ```

   Critério: interface conectada e `192.168.10.100/24` associada à interface Bridge esperada.

2. **Rede local e gateway**, como `adminlab`:

   ```bash
   ip route get 192.168.10.1
   ping -c 4 192.168.10.1
   ```

   A consulta à rota deve escolher `enp0s3`; o ping pode falhar se ICMP for filtrado, então ausência de resposta não prova, isoladamente, falha do gateway. Confirme também com o administrador da LAN.

3. **Saída por IP**, como `adminlab`:

   ```bash
   ip route get 1.1.1.1
   ping -c 4 1.1.1.1
   ```

   A rota deve apontar para o gateway correto. ICMP pode ser filtrado upstream; valide conectividade por serviço TCP/DNS permitido em vez de concluir somente pelo ping.

4. **Resolução DNS**, como `adminlab`:

   ```bash
   getent ahostsv4 example.com
   ```

   Espera-se uma ou mais respostas IPv4. Se não resolver, examine `nmcli device show enp0s3`, `/etc/resolv.conf` e logs do NetworkManager; DNS não será testável se a rota upstream estiver indisponível.

5. **Acesso do Windows ao guest em Bridge**, no PowerShell:

   ```powershell
   ping 192.168.10.100
   Test-NetConnection 192.168.10.100 -Port 22
   Test-NetConnection 192.168.10.100 -Port 80
   ```

   `ping` verifica ICMP e pode ser filtrado. `Test-NetConnection` indica se a porta TCP está alcançável; `TcpTestSucceeded` só será verdadeiro se o serviço estiver ouvindo e firewalls permitirem. Não interprete porta HTTP fechada como falha do IP se Apache ainda não estiver instalado.

6. **Persistência e configuração final**, como `adminlab` após reiniciar:

   ```bash
   nmcli connection show --active
   nmcli -g ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "LAMP-SRV01-static"
   ip -4 route
   ```

   Critério: os valores persistem, uma rota padrão correta está ativa e o perfil esperado controla a interface.

Logs e estado de serviço para diagnóstico:

```bash
sudo journalctl -b -u NetworkManager --no-pager
sudo journalctl -b -u firewalld --no-pager
sudo systemctl status NetworkManager firewalld --no-pager
```

Os comandos são de leitura administrativa. `journalctl -b` consulta o boot corrente; procure falha ao ativar perfil, dispositivo inexistente, DHCP/perfil concorrente ou erro de configuração. Não compartilhe logs publicamente sem remover endereços, nomes, identificadores e dados sensíveis.

## 9. Procedimento histórico: CentOS Linux 7

> [!WARNING]
> CentOS Linux 7 chegou ao fim de vida em **30 de junho de 2024**. Esta subseção é somente para manutenção de laboratório legado ou migração; não representa uma plataforma suportada em 2026. Não exponha esse sistema a redes não confiáveis. Planeje migração para uma distribuição mantida, como AlmaLinux 9 [3] [4].

CentOS 7 é uma geração diferente. Não aplique cegamente caminhos de pacotes, serviços, versões ou procedimentos modernos; identifique o gerenciador realmente instalado. O exemplo abaixo usa o cliente `nmcli` do NetworkManager quando presente, em vez de misturá-lo com configuração de outra geração. A interface e a conexão precisam ser identificadas como na seção 5.

Verifique o sistema e a ferramenta:

```bash
cat /etc/centos-release
nmcli --version
nmcli connection show
nmcli device status
```

Execute como usuário administrativo; use `sudo` conforme a configuração do sistema. Confirme que é CentOS Linux 7 e que o perfil listado é gerido pelo NetworkManager. Se `nmcli` ou NetworkManager não estiver em uso, não force este procedimento: o legado pode usar `network-scripts` e arquivos `ifcfg`, cuja configuração e ciclo de serviço são distintos e devem ser tratados conforme a instalação específica, preferencialmente durante migração.

Supondo interface `enp0s3` existente e perfil criado com nome `CentOS7-LAMP-static`, os comandos históricos de `nmcli` são:

```bash
sudo nmcli connection add type ethernet con-name "CentOS7-LAMP-static" ifname enp0s3
sudo nmcli connection modify "CentOS7-LAMP-static" \
  ipv4.method manual \
  ipv4.addresses 192.168.10.100/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "1.1.1.1 8.8.8.8" \
  ipv4.ignore-auto-dns yes \
  connection.autoconnect yes
sudo nmcli connection up "CentOS7-LAMP-static"
```

Use somente se a interface e a sub-rede forem realmente válidas. Ativar a conexão pode encerrar SSH; prefira console VirtualBox. Verifique com:

```bash
ip -4 address show dev enp0s3
ip -4 route
nmcli device show enp0s3
```

Não execute `dnf` nem presuma pacotes, repositórios ou suporte atual para CentOS 7. O suporte terminou; os repositórios arquivados não equivalem a atualizações de segurança. O valor histórico de endereçamento não muda a recomendação de substituir o sistema.

## 10. Administração, manutenção, backup e restauração

### 10.1 Operação cotidiana

Ver perfil ativo, ligação e rotas sem alterá-los:

```bash
nmcli connection show --active
nmcli device status
ip -4 address
ip -4 route
```

Ativar novamente um perfil já configurado, se necessário, exige `sudo` e pode interromper a rede:

```bash
sudo nmcli connection up "LAMP-SRV01-static"
```

Para reiniciar apenas NetworkManager, faça-o somente com console disponível e janela aprovada, pois todas as conexões gerenciadas podem ser momentaneamente interrompidas:

```bash
sudo systemctl restart NetworkManager
```

Confirme depois com `nmcli device status` e `ip -4 route`. Não reinicie o serviço como primeira tentativa de diagnóstico remoto.

### 10.2 Backup do perfil e recuperação

Antes de mudanças, registre a configuração textual e uma cópia administrativa dos perfis do NetworkManager. O diretório `/etc/NetworkManager/system-connections/` pode conter perfis protegidos e segredos de outras conexões; não os publique nem os copie para locais sem controle de acesso. Para este perfil, registre os valores com:

```bash
sudo nmcli connection show "LAMP-SRV01-static" \
  > /root/LAMP-SRV01-static-nmcli.txt
sudo install -d -m 700 /root/backup-networkmanager
sudo cp -a /etc/NetworkManager/system-connections/. \
  /root/backup-networkmanager/
sudo chmod -R go-rwx /root/backup-networkmanager
```

`sudo` é obrigatório; os arquivos são dados administrativos. Guarde cópias fora da VM em armazenamento criptografado e controle o acesso. O primeiro comando salva uma representação de propriedades do perfil (não é um formato de importação direta). A cópia do diretório é uma cópia dos arquivos persistentes, mas não substitui backup integral da VM.

Para restaurar o estado funcional, use o console VirtualBox e redefina explicitamente o perfil correto com os valores conhecidos. Por exemplo, para retornar à configuração deste capítulo:

```bash
sudo nmcli connection modify "LAMP-SRV01-static" \
  ipv4.method manual \
  ipv4.addresses 192.168.10.100/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "1.1.1.1 8.8.8.8" \
  ipv4.ignore-auto-dns yes
sudo nmcli connection up "LAMP-SRV01-static"
```

Se a rede upstream ou o IP planejado tiver mudado, substitua pelos dados aprovados, não restaure automaticamente um endereço obsoleto. Para restaurar a conectividade anterior, configure os parâmetros previamente documentados ou ative o perfil anterior conhecido com `sudo nmcli connection up "NOME-DO-PERFIL-ANTERIOR"`; não use esse marcador literalmente. Reaplicar arquivos em `/etc/NetworkManager/system-connections/` manualmente pode falhar por permissões, formato ou UUID conflitante; prefira `nmcli` e console local, e valide após reiniciar.

## 11. Segurança

- Reserve o endereço no DHCP/IPAM ou exclua-o do pool para evitar conflito. Um endereço duplicado pode causar conectividade intermitente e impacto em outro sistema.
- Aplique Bridge somente em rede autorizada. A VM passa a ser participante da LAN e pode ficar visível a outros dispositivos, ao contrário do isolamento relativo do NAT.
- Mantenha `firewalld` ativo e permita somente serviços necessários. SSH deve ser restrito a origens administrativas quando possível; HTTP/HTTPS só quando serviços correspondentes estiverem em execução. Não abra portas de banco de dados, Webmin ou painéis administrativos à Internet.
- Não inclua senhas, tokens ou credenciais reais em comandos, arquivos de documentação ou logs. Nunca exponha credenciais administrativas, SSH, Webmin, FileZilla/SFTP ou banco de dados em redes públicas sem desenho de segurança, autenticação forte, criptografia e controles adicionais.
- Para produção, use endereço e DNS geridos, política de firewall formal, monitoramento, backups testados e controle de mudança. Este exemplo é didático e não constitui plano de endereçamento de produção.
- DNS público pode não ser permitido pela política local; em ambientes corporativos utilize resolvedores aprovados. Não confunda configuração de DNS com criptografia de consultas DNS.
- Faça alterações de rede com console fora de banda disponível e janela de manutenção quando houver dependência operacional.

## 12. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| `nmcli connection up` falha ou `enp0s3` não existe | Interface presumida incorreta, placa desabilitada ou nome diferente | `nmcli device status`; `ip -br link`; conferir **Configurações > Rede** no VirtualBox | Use o nome real mostrado por `nmcli`, habilite o adaptador virtual e associe perfil à interface correta. Não renomeie interface sem necessidade. |
| VM tem IP `.100`, mas Windows não alcança | NAT sem encaminhamento, Bridge na NIC errada, host/guest em sub-redes distintas, firewall ou isolamento Wi-Fi | Identifique modo no VirtualBox; `ip -4 route`; Windows `ipconfig`; `Test-NetConnection 192.168.10.100 -Port 22` | Para acesso direto, configure Bridge na interface física correta e IP na LAN real; ou Host-only com endereço da rede host-only. NAT não oferece acesso de entrada direto por padrão. Verifique regras de firewall e isolamento. |
| Gateway `.1` não responde ou saída externa não funciona | Gateway errado, rede upstream não é `192.168.10.0/24`, máscara errada, Bridge/VLAN ou rota bloqueada | `ip route get 192.168.10.1`; `ip -4 route`; `nmcli device show enp0s3`; confirme dados com administrador | Corrija endereço, prefixo e gateway no perfil segundo plano de endereçamento real; confirme modo Bridge, cabo/Wi-Fi e VLAN. Ping pode ser filtrado. |
| Endereço duplicado ou conectividade intermitente | `.100` já usado ou concedido por DHCP | Consulte DHCP/IPAM; compare com os dispositivos e logs da rede; não confie apenas em ping | Remova o conflito: selecione IP aprovado e fora do pool ou crie reserva DHCP. Ative a conexão novamente em janela controlada. |
| Endereço correto, mas nomes não resolvem | DNS incorreto, filtrado, não aplicado ou sem rota upstream | `nmcli device show enp0s3`; `cat /etc/resolv.conf`; `getent ahostsv4 example.com`; journal NetworkManager | Configure resolvedores aprovados no perfil, confirme rota e política UDP/TCP 53. Não edite manualmente `resolv.conf` como correção persistente. |
| Perfil reverte após reboot ou DHCP reaparece | Perfil errado ativo, autoconnect desabilitado ou outro perfil com prioridade | `nmcli connection show --active`; `nmcli connection show`; consulte campos de autoconnect e IPv4 | Ative o perfil estático correto, habilite `connection.autoconnect yes`, examine perfis concorrentes e remova apenas perfis obsoletos após backup. |
| Windows alcança IP, mas SSH/HTTP não conecta | Serviço não instalado/ouvindo ou regra de firewall ausente; firewall do Windows/rede também pode interferir | Na VM: `sudo ss -lntp`; `sudo firewall-cmd --get-active-zones`; no Windows: `Test-NetConnection` para a porta | Inicie/configure o serviço no capítulo correspondente e abra apenas o serviço necessário na zona correta. Não desligue o firewall. |
| Mais de uma rota padrão ativa ou tráfego sai por interface errada | Vários perfis conectados ou múltiplas NICs com gateways | `ip -4 route`; `nmcli connection show --active`; `ip route get 1.1.1.1` | Defina qual interface deve ser padrão, ajuste perfis e prioridades/métricas com planejamento; evite adicionar gateway duplicado. |
| `firewall-cmd` mostra zona sem SSH/HTTP apesar de regra criada | Regra aplicada à zona errada ou interface vinculada a outra zona | `sudo firewall-cmd --get-active-zones`; `sudo firewall-cmd --zone=public --list-all`; `nmcli connection show --active` | Aplique a regra à zona realmente associada e recarregue. Mantenha somente portas necessárias e valide a origem permitida. |
| SSH caiu durante a ativação do perfil | Endereço antigo deixou de existir ou Windows perdeu rota ao segmento | Console VirtualBox; `ip -br -4 address`; `ip -4 route`; logs NetworkManager | Entre pelo console, restaure a configuração correta ou reative perfil anterior conhecido; verifique que Windows e VM compartilham rota válida antes de tentar SSH novamente. |

## 13. Checklist de conclusão

- [x] Confirmei que a VM executa AlmaLinux 9 e que NetworkManager está ativo.
- [x] Identifiquei a interface e o perfil reais; não presumi `enp0s3` sem conferência.
- [x] Confirmei com a rede upstream que `192.168.10.0/24`, gateway `.1` e IP `.100` são válidos e que o endereço não está em uso.
- [x] Escolhi Bridge para acesso direto desde o Windows na LAN; entendi que NAT exige encaminhamento para conexões de entrada e não expõe diretamente o IP interno do guest.
- [x] Criei/ajustei perfil persistente `LAMP-SRV01-static` usando `nmcli` e `sudo`.
- [x] Validei `192.168.10.100/24`, gateway `192.168.10.1`, DNS `1.1.1.1` e `8.8.8.8`, além da rota padrão.
- [x] Mantive `firewalld` habilitado e autorizei somente serviços necessários na zona efetiva.
- [x] Testei link, gateway, rota externa, resolução DNS e acesso TCP a partir do Windows conforme serviços existentes.
- [x] Reiniciei em janela controlada e confirmei persistência do perfil e das rotas.
- [x] Guardei backup protegido e instruções de recuperação; não incluí credenciais reais.
- [x] Se encontrei CentOS Linux 7, tratei-o como legado sem suporte desde 30-06-2024 e planejei migração.

## 14. Referências

As páginas de produto e documentação evoluem. Esta edição foi elaborada em 2026-12-04; confirme sempre a documentação e os requisitos da versão efetivamente instalada antes de mudanças.

- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/assembly_configuring-and-managing-network-access_configuring-basic-system-settings "Red Hat Enterprise Linux 9 — Configuring and managing network access"
- https://www.virtualbox.org/manual/ch06.html "Oracle VM VirtualBox User Manual — Virtual Networking"
- https://www.centos.org/centos-linux/ "The CentOS Project — CentOS Linux e datas de fim de vida"
- https://wiki.almalinux.org/release-notes/ "AlmaLinux OS Wiki — Release Notes e ciclo de suporte"
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/ "Red Hat Enterprise Linux 9 — Configuring firewalls and packet filters"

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
