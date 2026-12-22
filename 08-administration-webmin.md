# Capítulo 08 — Administração do servidor com Webmin

**Data de elaboração:** 2026-12-04  
**Plataforma principal:** AlmaLinux 9 x86_64 em Oracle VM VirtualBox, VM `LAMP-SRV01`  
**Host:** Windows 10/11  
**Usuário administrativo no Linux:** `adminlab` (sudo)  
**Domínio didático:** `wp.exemplo.test` (placeholder; não é domínio público)  
**IP ilustrativo:** `192.168.10.100/24`, gateway `192.168.10.1`; ajustar à rede VirtualBox real.

> [!WARNING]
> Webmin administra o sistema com privilégios elevados. Não publique a porta TCP 10000 na Internet, não reutilize credenciais reais nos exemplos e não permita acesso administrativo irrestrito em uma interface bridged. Prefira acesso por rede Host-Only ou VPN, HTTPS, contas nominais e firewall limitado ao endereço administrativo. HTTPS não substitui controle de acesso.

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)  
2. [Conceitos e compatibilidade](#2-conceitos-e-compatibilidade)  
3. [Requisitos e planejamento](#3-requisitos-e-planejamento)  
4. [Acesso HTTPS protegido e painel](#4-acesso-https-protegido-e-painel)  
5. [Administração operacional: interface e terminal](#5-administração-operacional-interface-e-terminal)  
6. [Backup, restauração e atualização](#6-backup-restauração-e-atualização)  
7. [Segurança, integração e validações](#7-segurança-integração-e-validações)  
8. [Troubleshooting](#8-troubleshooting)  
9. [Checklist de conclusão](#9-checklist-de-conclusão)  
10. [Referências](#10-referências)

## 1. Identificação, objetivo e resultado

Este capítulo orienta a operação de um servidor Linux pelo Webmin e apresenta, para cada tarefa, a navegação correspondente na interface e o equivalente verificável no terminal. Abrange acesso HTTPS, dashboard, usuários/grupos, pacotes, serviços, rede/hostname, discos, recursos/processos, Apache, banco de dados, firewall, logs, cron, backup e updates.

Ao final, `adminlab` deverá acessar o painel por HTTPS a partir do host autorizado, inspecionar o estado de `LAMP-SRV01`, fazer alterações controladas, validar os serviços e manter cópias recuperáveis. O Webmin é uma interface de administração; seus módulos invocam utilitários e alteram configurações do sistema, não substituem compreensão do impacto nem um plano de recuperação.

## 2. Conceitos e compatibilidade

### 2.1 Modelo de operação

O navegador do Windows conecta-se ao serviço Webmin no Linux pela porta TCP 10000. A sessão é protegida por TLS. Após autenticação, o painel carrega módulos para tarefas como contas locais, systemd, DNF, Apache, MariaDB, firewalld e cron. O daemon pode executar ações privilegiadas; uma conta Webmin com escopo amplo equivale, na prática, a poder alterar o sistema. Por isso, conceda somente os módulos e ações necessários e mantenha SSH como caminho de recuperação.

O dashboard (categoria **Webmin → Dashboard** ou página inicial, conforme tema/versão) resume identidade do sistema, uptime, carga, memória, discos e serviços. Ele é indicador operacional, não sistema de métricas, alerta ou auditoria de longo prazo. Nomes, agrupamento de módulos e telas variam com a versão e tema; os caminhos abaixo usam os nomes usuais dos módulos oficiais e podem aparecer traduzidos.

### 2.2 Distinção obrigatória das gerações

- **Linha principal deste procedimento — AlmaLinux 9:** distribuição compatível com a família RHEL 9. Use `dnf`, `systemctl`, `firewalld`/`firewall-cmd`, `NetworkManager`/`nmcli` e serviços RHEL (`httpd`, `mariadb`). A documentação da família RHEL 9 é referência para essas ferramentas, observando que disponibilidade de módulos e pacotes pode divergir entre distribuições [1] [2].
- **CentOS Linux 7 — somente histórico/laboratório isolado:** chegou ao fim de vida em 30-06-2024; não recebe atualizações regulares de segurança. Não o use como servidor conectado à Internet nem aplique nele os procedimentos de AlmaLinux 9 sem conferir a geração: CentOS 7 usa `yum` como gerenciador corrente, possui versões antigas de pacotes e pode ter interfaces/modos legados. Migre a carga para AlmaLinux 9 ou outra plataforma mantida [3].
- **Não confundir CentOS Linux 7 com CentOS Stream.** Este capítulo não prescreve migração in-place nem atualização direta entre essas gerações.

A versão do Webmin, do módulo MariaDB/MySQL e dos pacotes oferecidos depende dos repositórios configurados e evolui. Confira as páginas oficiais antes de uma instalação ou atualização. A página Webmin lista AlmaLinux/Rocky/RHEL entre sistemas suportados e recomenda o repositório para instalação/atualização [4].

## 3. Requisitos e planejamento

### 3.1 Requisitos e dependências

| Item | Definição para o laboratório |
|---|---|
| VM | `LAMP-SRV01`, x86_64, AlmaLinux 9 Minimal/Server; CPU e RAM conforme capacidade do host Windows |
| Armazenamento | Disco virtual VDI com espaço para sistema, logs, conteúdo web e área de backup; monitorar crescimento |
| Rede | Adaptador Host-Only para administração pelo Windows; NAT pode fornecer saída; Bridge somente quando necessário e controlado |
| Identidade | Conta Linux `adminlab` com sudo; conta Webmin separada recomendada, não compartilhar login |
| Serviços administrados | `sshd`, `webmin`, `httpd` e `mariadb` quando instalados; `firewalld` |
| Portas | 10000/TCP Webmin; 22/TCP SSH; 80/TCP HTTP e 443/TCP HTTPS apenas se o site os utilizar; 3306/TCP banco, normalmente somente loopback/privado |
| Ferramentas | Web browser moderno no host; terminal SSH; `dnf`, `systemctl`, `nmcli`, `firewall-cmd`, `journalctl`, `df`, `free`, `ps` |

Webmin já deve estar instalado conforme o capítulo de ferramentas. Se ainda não estiver, interrompa e siga a instalação oficial para derivados RHEL, em vez de baixar um RPM aleatório: a receita vigente recomenda configurar o repositório oficial com `webmin-setup-repo.sh` e instalar `webmin` com DNF [4]. Confirme previamente origem, assinatura/GPG e mudanças da receita. A presença do módulo específico para MariaDB/MySQL pode depender de instalar o servidor, do cliente disponível e da detecção de configuração; a ausência do módulo não impede administrar o banco pelo cliente SQL e `systemctl`.

### 3.2 Arquitetura e convenções

```text
Windows 10/11 (administrador autorizado)
   | HTTPS TCP/10000 (Host-Only; certificado TLS)
   +---- navegador ----> LAMP-SRV01 / AlmaLinux 9
                              | Webmin (ações privilegiadas)
                              | systemd, DNF, NetworkManager, firewalld
                              | httpd + PHP (se instalado)
                              + MariaDB (se instalado; manter local)
```

A rede ilustrativa do brief é `192.168.10.0/24`, endereço `192.168.10.100`. Não configure esse endereço cegamente: Host-Only usa a sub-rede criada no VirtualBox e pode ter outro gateway ou DHCP; NAT costuma usar outra faixa e requer encaminhamento de porta para conexões de entrada. Obtenha a interface e o endereço reais no host e no guest antes de editar. `wp.exemplo.test` é apenas nome reservado para documentação/testes locais, não configure DNS público para ele.

### 3.3 Pré-validação e cópia de segurança antes de mudanças

Executar no console SSH como `adminlab`; prefixar comandos administrativos com `sudo`. Guarde a saída e confirme SSH funcional antes de tocar em firewall, rede, hostname, disco ou atualizações.

```bash
cat /etc/os-release
hostnamectl
ip -br address
ip route
nmcli connection show --active
sudo systemctl status webmin firewalld sshd --no-pager
sudo ss -lntp
sudo dnf repolist
```

Resultado: AlmaLinux 9 identificado, endereço/interface e rota conhecidos, `sshd` acessível, `webmin` em escuta se instalado, repositórios DNF conhecidos. Se comandos apontarem CentOS Linux 7, não prossiga como se fosse AlmaLinux 9.

## 4. Acesso HTTPS protegido e painel

### 4.1 Confirmar Webmin e conectar

No guest, como `adminlab`:

```bash
sudo systemctl enable --now webmin
sudo systemctl status webmin --no-pager
sudo ss -lntp | grep ':10000'
sudo journalctl -u webmin -n 50 --no-pager
```

`enable --now` habilita inicialização automática e inicia o serviço agora; exige sudo. O esperado é `active (running)` e uma escuta TCP na porta 10000. Se a unidade não existir, o pacote pode não estar instalado, o serviço pode ter nome/estado diferente ou a instalação pode ter falhado; não invente unidade, confira `rpm -q webmin` e a documentação instalada.

No navegador do Windows, abra `https://192.168.10.100:10000/` usando o endereço efetivo do guest. Quando existir DNS local, pode-se usar `https://wp.exemplo.test:10000/`, mas o nome precisa resolver para o IP do guest. A primeira conexão pode exibir alerta de certificado autoassinado/incompatibilidade de nome; o tráfego continua criptografado, porém a identidade do servidor não fica autenticada até instalar um certificado confiável correspondente ao nome. Em produção, emita/instale certificado de CA apropriada e teste sua cadeia, validade e nome. Não desative TLS para contornar aviso.

A página oficial indica a URL HTTPS e a porta TCP 10000 como padrão de acesso [4]. Verifique o certificado no navegador e, em terminal com `curl`, sem ignorar validação TLS em uso normal:

```bash
curl --head --connect-timeout 5 https://192.168.10.100:10000/
```

Executar do Windows (PowerShell com `curl.exe`) ou de estação autorizada; com certificado autoassinado haverá falha de confiança esperada. Não use `-k` como solução permanente. Para teste diagnóstico isolado, prefira inspecionar o certificado no navegador ou instalar a CA/certificado de laboratório no trust store do cliente.

### 4.2 Restringir por firewall e origem

Escolha a zona realmente associada à interface administrativa e identifique-a. Os exemplos usam a zona `public`; substitua-a se `firewall-cmd --get-active-zones` mostrar outra. A fonte `192.168.10.1` abaixo é somente exemplo de IP fixo do PC administrador; troque pelo IP real do Windows/rede Host-Only. Não abra a porta em todas as interfaces sem necessidade.

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.10.1/32" port port="10000" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```

Executar no guest como `adminlab` com sudo. A regra persistente limita o acesso a um IPv4 de origem; `--reload` aplica regras permanentes. Garanta que a zona `public` seja a zona efetiva da NIC administrativa e que a origem corresponda de fato ao Windows. Em laboratório, também se pode usar a interface Host-Only sem rota da Internet e controlar acesso no adaptador VirtualBox. Evite regras duplicadas e não remova regras SSH remotamente sem console de recuperação disponível. O módulo oficial FirewallD exibe zonas/regras e aplica alterações do firewalld [5].

No Webmin, caminho típico **Networking → FirewallD → zona → Add Allowed Port** para regras por porta ou **Add Allowed Service** para serviços; para restrição por origem, use as regras avançadas do módulo, se a versão expuser essa opção, ou `firewall-cmd` documentado acima. Persistir e recarregar conforme a tela. Após aplicar, teste tanto a conexão permitida quanto uma origem não autorizada. Não pare firewalld para “resolver” acesso.

### 4.3 Controle do próprio Webmin

No painel, como administrador, use **Webmin → Webmin Configuration → IP Access Control** para aceitar somente endereços/rede de gestão, e **Webmin → Webmin Users** para criar identidades e restringir módulos. O Webmin pode aceitar clientes de qualquer IP por padrão; a documentação recomenda limitar endereços e explica que usuários adicionais podem receber subconjuntos de módulos [6] [7].

Procedimento: crie uma conta nominal; negue módulos não necessários; se houver opção de ACL detalhada, restrinja ações e escopo; habilite autenticação multifator se disponível na versão/política; configure desconexão de sessões ociosas; valide com uma janela privada e tente abrir uma página que deveria estar vedada. Não conceda “todos os módulos” a operadores apenas por conveniência. Não compartilhe senha Linux nem habilite login remoto de root para acesso Webmin. Para administrar por terminal, use `sudo` em conta individual e autenticação SSH por chave de acordo com a política local.

No menu **Webmin → Webmin Configuration → SSL Encryption/Ports and Addresses**, confirme TLS habilitado, porta e certificado usados. Os nomes exatos dependem da versão. A documentação Webmin cobre controle por IP, portas, logging e opções de SSL [6]. Reinicie Webmin apenas se a alteração exigir; antes, confirme console/SSH e acesso alternativo.

### 4.4 Dashboard

Após login, selecione a página **Dashboard**. Verifique hostname, sistema/versão, uptime, carga, memória/swap, espaço de volumes e estado dos serviços. Adicione widgets disponíveis de CPU/memória, disco e serviço somente quando úteis. Não interprete uma captura de uso instantâneo como histórico ou capacidade futura. Compare leituras com os equivalentes CLI da seção 5 e configure monitoramento externo/alertas para produção.

## 5. Administração operacional: interface e terminal

Os caminhos Webmin a seguir são os módulos/categorias usuais. Uma entrada ausente pode significar pacote/módulo não instalado, serviço inexistente, incompatibilidade ou ACL insuficiente; não instale módulo de terceiros desconhecido para contornar isso. Os comandos abaixo são para AlmaLinux 9. Todos os comandos `sudo` devem ser executados por `adminlab` com privilégios concedidos.

### 5.1 Usuários e grupos

**Webmin:** **System → Users and Groups**. Criar/editar conta local e grupos, definir shell, home e grupos suplementares. Para novo operador do host, não selecione opção de senha exibida em claro; use senha individual e política segura. Adicione ao grupo `wheel` somente se a pessoa realmente precisar de sudo; pertença ao grupo concede poder administrativo conforme `/etc/sudoers` e arquivos em `/etc/sudoers.d`.

**Terminal — exemplo criar usuário normal sem sudo:**

```bash
sudo useradd --create-home --shell /bin/bash operador1
sudo passwd operador1
id operador1
getent passwd operador1
```

Como `adminlab` com sudo. `passwd` solicita a senha interativamente, sem colocá-la no histórico; exemplo de nome não é credencial. Esperado: home criado e `id` mostra UID/grupo. Validar login segundo política SSH.

**Exemplo conceder sudo via grupo administrativo existente `wheel`:**

```bash
sudo usermod -aG wheel operador1
id operador1
sudo visudo -c
```

`-aG` acrescenta sem remover grupos atuais. Executar apenas após aprovação; usuário precisa encerrar e reabrir sessão para grupos terem efeito. `visudo -c` valida sintaxe sudoers. Não edite `/etc/sudoers` com editor comum nem conceda sudo sem necessidade. Para retirar acesso, `sudo gpasswd -d operador1 wheel` remove a associação; validar `id` e nova sessão.

Para um grupo de aplicação, por exemplo:

```bash
sudo groupadd webops
sudo usermod -aG webops operador1
getent group webops
```

No Webmin, confirmar grupo principal/suplementar e salvar. Não altere UID/GID de contas de sistema às cegas.

### 5.2 Pacotes

**Webmin:** **System → Software Packages** para buscar/instalar/remover pacotes e **System → Software Package Updates** para listar atualizações. O módulo de updates exibe e aplica atualizações disponíveis [8]. Leia a transação completa antes de confirmar, em especial remoções e pacotes de kernel.

**Terminal:**

```bash
sudo dnf check-update
sudo dnf info httpd
sudo dnf install httpd
sudo dnf remove nome-pacote
rpm -q httpd
```

`check-update` consulta repositórios; código de saída 100 pode significar que atualizações existem, não falha. Instalar/remover altera o sistema; troque `nome-pacote` pelo pacote real e confira resumo/transação. `rpm -q` valida instalação. Não use `yum` como instrução principal para AlmaLinux 9 e não misture pacotes de EL7.

### 5.3 Serviços e unidades systemd

**Webmin:** **System → Bootup and Shutdown** ou **System → Systemd Services and Units**; localizar serviço, iniciar/parar/reiniciar e habilitar/desabilitar no boot. Confirme dependências antes de parar. O módulo de serviços é interface do gerenciamento de unidades [9].

**Terminal:**

```bash
sudo systemctl status httpd --no-pager
sudo systemctl enable --now httpd
sudo systemctl restart httpd
sudo systemctl reload httpd
sudo systemctl disable --now nome-servico
systemctl is-enabled httpd
systemctl is-active httpd
```

`enable --now` habilita e inicia; `reload` só é válido se o serviço oferecer suporte. Não execute `disable --now` em `sshd`, `firewalld` ou `webmin` sem plano alternativo. Após alteração, valide status e log com `journalctl -u SERVICO`.

### 5.4 Rede e hostname

**Webmin:** **Networking → Network Configuration → Network Interfaces** e **Host Addresses/Hostname and DNS Client** (rótulos variam). Em AlmaLinux, o backend persistente é NetworkManager. Salve cuidadosamente; mudanças de IP podem derrubar a sessão atual. Faça pela console VirtualBox ou mantenha segunda sessão SSH.

**Terminal — consulta:**

```bash
nmcli device status
nmcli connection show --active
ip -br address
ip route
hostnamectl
```

**Alteração de hostname:**

```bash
sudo hostnamectl set-hostname LAMP-SRV01
hostnamectl --static
```

A mudança persistente é feita por systemd-hostnamed; confirmar nome curto. Para configurar IP fixo, não copiar cegamente IP/gateway ilustrativos. Identifique o perfil ativo e a sub-rede real; procedimento do capítulo de IP fixo tem precedência. Exemplo **somente se** conexão, NIC, gateway e endereço forem confirmados para a rede:

```bash
nmcli connection show
sudo nmcli connection modify "System eth0" ipv4.method manual ipv4.addresses 192.168.10.100/24 ipv4.gateway 192.168.10.1 ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli connection up "System eth0"
ip -br address
ip route
getent hosts wp.exemplo.test
```

Troque `System eth0` pelo nome de conexão real; reconectar pode interromper SSH. DNS configurado não cria registro para `wp.exemplo.test`; para laboratório, use DNS privado ou hosts file do cliente com IP correto. Verifique acesso SSH e painel após alteração.

### 5.5 Discos e sistemas de arquivos

**Webmin:** **System → Disk and Network Filesystems**, **Partitions on Local Disks** e, quando aplicável, **Logical Volume Management**. Use para inspecionar discos, partições, montagens e espaço. Formatar, particionar, montar/remontar ou editar `/etc/fstab` pode destruir dados ou impedir boot; faça snapshot/cópia validada e identifique dispositivo por UUID. Não formate o disco do sistema para resolver falta de espaço.

**Terminal — inspeção somente leitura:**

```bash
lsblk -f
findmnt
df -hT
sudo pvs
sudo vgs
sudo lvs
```

`pvs/vgs/lvs` podem não existir se LVM tools não estiverem instaladas; comandos são de consulta. Para checar UUID e fstab sem montar nada novo:

```bash
sudo blkid
sudo findmnt --verify --verbose
```

Esperado: lista de dispositivos/filesystems e montagens consistentes; `findmnt --verify` sinaliza entradas inválidas. Em disco virtual VirtualBox, aumentar VDI não aumenta automaticamente partição/filesystem do guest; essa tarefa requer procedimento próprio de expansão e backup.

### 5.6 Recursos e processos

**Webmin:** **System → System and Server Status** / Dashboard para carga, memória, disco e serviços; **System → Running Processes** para listar/ordenar processos e enviar sinais. Terminar processo pode derrubar aplicações ou corromper dados; tente parar o serviço de forma limpa primeiro.

**Terminal:**

```bash
uptime
free -h
vmstat 1 5
df -hT
ps -eo pid,ppid,user,%cpu,%mem,stat,comm --sort=-%cpu | head -n 15
ps -eo pid,ppid,user,%cpu,%mem,stat,comm --sort=-%mem | head -n 15
```

Executar como usuário normal; alguns detalhes de processos de outros usuários podem exigir sudo. Identifique PID e serviço antes de agir. `kill -TERM PID` solicita encerramento normal; `kill -KILL PID` força término e deve ser último recurso. Para processos geridos por systemd, prefira `sudo systemctl stop unidade`.

### 5.7 Apache HTTP Server

**Webmin:** **Servers → Apache Webserver**. O módulo permite consultar diretivas, Virtual Hosts, configurar parâmetros e controlar Apache [10]. Em AlmaLinux o serviço é `httpd`, configuração base `/etc/httpd/conf/httpd.conf`, configurações adicionais geralmente em `/etc/httpd/conf.d/`, logs normalmente sob `/var/log/httpd/`; pacotes ou configurações locais podem alterar os caminhos. Faça cópia do arquivo antes de editar e use diretiva compatível com a versão instalada.

**Terminal:**

```bash
rpm -q httpd
sudo apachectl configtest
sudo systemctl status httpd --no-pager
sudo systemctl reload httpd
curl -I http://127.0.0.1/
sudo tail -n 50 /var/log/httpd/error_log
sudo tail -n 50 /var/log/httpd/access_log
```

Executar comandos administrativos como `adminlab`; `curl` e `rpm -q` não exigem sudo. `configtest` deve retornar `Syntax OK` antes de reload/restart. `reload` aplica configuração sem reinício completo se suportado. Resposta local HTTP depende de conteúdo/vhost instalado. Não inclua credenciais em arquivos servidos pelo DocumentRoot. Mantenha SELinux habilitado; não use `setenforce 0` como correção permanente.

### 5.8 Banco de dados MariaDB/MySQL

**Webmin:** se módulo detectado, **Servers → MySQL Database Server** (a documentação descreve o módulo como interface de administração do servidor) [11]. Use-o para visualizar bancos/contas e consultas administrativas. Verifique se o módulo suporta a versão efetiva do servidor. Não exponha 3306/TCP nem crie usuário remoto sem requisito, TLS e firewall explícitos.

**Terminal AlmaLinux:** em instalação MariaDB usual, unidade é `mariadb`; confirme o pacote/unidade presentes, pois repositórios e escolhas MySQL/MariaDB variam:

```bash
rpm -q mariadb-server
sudo systemctl status mariadb --no-pager
sudo systemctl enable --now mariadb
sudo ss -lntp | grep ':3306' || true
mariadb --version
```

O operador executa comandos de sistema com sudo; `mariadb --version` é informativo. `grep` sem correspondência pode significar que o daemon usa socket/loopback ou não está ativo; investigar, não abrir firewall por reflexo. Login interativo como administrador de banco:

```bash
sudo mariadb
```

Use sintaxe SQL adequada ao produto/versão para criar contas e privilégios; não altere tabelas internas nem use `GRANT ALL ON *.*` para aplicação. O banco LAMP local deve aceitar conexões locais apenas, salvo projeto de rede deliberado. No Webmin, execute operações somente após revisar o banco e a conta selecionados.

### 5.9 Firewall firewalld

**Webmin:** **Networking → FirewallD**. Escolha zona ativa, inspecione regras, adicione serviço/porta, determine runtime/permanente e aplique/recarregue; o módulo pode configurar firewalld via sua API [5]. Mantenha `ssh` autorizado antes de regras remotas e restrinja 10000 à rede/IP administrativo.

**Terminal — estado e regras de exemplo:**

```bash
sudo systemctl status firewalld --no-pager
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```

Só permita HTTP/HTTPS se o site precisar; confirme zona da interface. Para Webmin, use regra de origem limitada na seção 4.2. A regra `--permanent` persiste e `--reload` aplica. Não desabilite o firewall como solução de conectividade; valide origem/destino/rota e portas escutando.

### 5.10 Logs e auditoria

**Webmin:** **System → System Logs** para leitura/pesquisa dos arquivos e **Webmin → Webmin Actions Log** para ações registradas no painel (módulo e retenção dependem da versão/configuração). Para Apache, examine logs do caminho efetivo do VirtualHost. Webmin pode mostrar apenas arquivos configurados; `journalctl` é fonte para unidades systemd.

**Terminal:**

```bash
sudo journalctl -p warning..alert --since today --no-pager
sudo journalctl -u webmin --since today --no-pager
sudo journalctl -u httpd --since today --no-pager
sudo journalctl -u mariadb --since today --no-pager
sudo tail -n 100 /var/log/secure
sudo tail -n 100 /var/log/messages
sudo tail -n 100 /var/log/httpd/error_log
```

Arquivos podem não existir em instalações mínimas/variações; consulte `journalctl` e configuração de rsyslog. Evite copiar logs com tokens, endereços pessoais ou dados de clientes para compartilhamento aberto. Investigue data/hora, serviço, evento e correlação; preserve cópia do log antes de rotação/limpeza.

### 5.11 Cron e tarefas agendadas

**Webmin:** **System → Scheduled Cron Jobs**. Identifique usuário de execução, comando absoluto, frequência e ambiente; use conta de serviço de privilégios mínimos. Faça tarefa de teste inofensiva e confirme log/resultado. O Webmin usa cron para tarefas regulares de backup do módulo [12].

**Terminal:**

```bash
crontab -l
sudo crontab -u adminlab -l
sudo systemctl status crond --no-pager
sudo journalctl -u crond --since today --no-pager
```

Para criar tarefa do usuário atual, `crontab -e`; para tarefa de sistema, use caminho apropriado em `/etc/cron.d/` com campo de usuário conforme sintaxe do arquivo. Não coloque senha/segredo na linha de comando. Exemplo de teste diário que registra timestamp sob home do `adminlab`:

```cron
15 2 * * * /usr/bin/date -Is >> /home/adminlab/cron-health.log 2>&1
```

Adicionar via `crontab -e` de `adminlab` (não usar `sudo` nesse caso); verificar `crontab -l` e arquivo após 02:15. Use caminho absoluto porque ambiente cron é reduzido. Não agende reboot/limpeza sem janela e rollback.

## 6. Backup, restauração e atualização

### 6.1 Backup do filesystem pelo Webmin

**Webmin:** **System → Filesystem Backup**. Defina diretórios, destino e formato tar; use armazenamento externo/rede com controle de acesso e retenção. O módulo oferece backup manual ou agendado e restauração; a documentação alerta que cópia remota é preferível porque continua acessível se o host falhar [13]. Backup no mesmo disco VDI não protege contra perda/ corrupção da VM.

Exemplo terminal de cópia consistente apenas dos arquivos de configuração relevantes (não substitui backup do banco):

```bash
sudo install -d -m 0700 /var/backups/lamp-srv01
sudo tar --acls --xattrs -czf "/var/backups/lamp-srv01/config-$(date +%F).tar.gz" \
  /etc/httpd /etc/my.cnf.d /etc/NetworkManager/system-connections \
  /etc/firewalld /etc/hostname /etc/hosts /etc/fstab
sudo tar -tzf /var/backups/lamp-srv01/config-"$(date +%F)".tar.gz | head -n 30
```

Executar como `adminlab` com sudo; confirme existência dos caminhos na máquina antes de executar (por exemplo, `/etc/httpd` ou `/etc/my.cnf.d` podem ainda não existir se Apache/MariaDB não estiverem instalados; retire os paths ausentes do comando). A opção tar preserva ACLs/xattrs quando disponíveis. Proteja permissões e transfira a cópia para outro dispositivo/local seguro.

Para dados MariaDB, use utilitário oficial apropriado à versão e teste restauração. O exemplo pressupõe que a autenticação local do usuário `adminlab` via sudo esteja autorizada pela configuração do cliente/servidor; o comando não solicita senha automaticamente. Se sua política exigir senha, use prompt interativo (`-p` sem valor) ou arquivo de opções com permissão restrita, conforme documentação instalada; não exponha segredo em linha de comando, histórico ou arquivo legível. Nome `wpdb` é meramente ilustrativo:

```bash
sudo mariadb-dump --single-transaction --routines --events wpdb > /var/backups/lamp-srv01/wpdb-"$(date +%F)".sql
sudo test -s /var/backups/lamp-srv01/wpdb-"$(date +%F)".sql
```

A autenticação pode depender de socket/política e não necessariamente aceitar login MariaDB como root pelo sudo. Se requer senha, use modo interativo/arquivo de opções protegido conforme documentação local; nunca exponha segredo em linha de comando, histórico ou arquivo legível. `mariadb-dump` gera dump lógico e suas opções/compatibilidade variam entre versões [14]. Dump consistente da base não inclui arquivos do site; backup WordPress exige banco e árvore de conteúdo coordenados.

### 6.2 Restauração

Antes de restaurar, preserve o estado atual e teste em VM de laboratório isolada. No módulo **System → Filesystem Backup**, selecione backup, examine listagem, restaure primeiro para diretório temporário (por exemplo, `/var/tmp/restore-review`) e compare arquivos. Só restaure para `/` depois de confirmar origem, datas, paths, proprietário e impacto. Uma restauração de `/etc` pode substituir configurações vigentes.

Para banco, crie base alvo ou restaure em ambiente isolado; valide compatibilidade de versão/esquema e faça importação com usuário autorizado. Nunca sobrescreva produção antes de obter backup prévio e janela aprovada. Verifique dono/permissões, integridade funcional da aplicação e logs depois da recuperação. Para recuperação da VM inteira, use backup/appliance VirtualBox e procedimento próprio; snapshot não é backup independente.

### 6.3 Atualizações controladas

**Webmin:** **System → Software Package Updates**; verificar lista, revisar mudanças, atualizar em janela de manutenção e reiniciar serviços necessários. Atualizar Webmin pelo repositório/pacote recomendado. A interface não elimina a necessidade de testar aplicação após update.

**Terminal AlmaLinux 9:**

```bash
sudo dnf check-update
sudo dnf update --assumeno
sudo dnf update
sudo dnf needs-restarting -r
```

`--assumeno` simula/recusa a transação para revisão; comportamento exato deve ser conferido na versão DNF instalada. Em produção, primeiro testar em clone/ambiente de homologação, validar backup e janela. `needs-restarting -r` pode não estar instalado ou disponível sem plugin; se indisponível, consulte advisories, kernel ativo e versão instalada; não o trate como requisito. Reinicie de forma planejada quando kernel/bibliotecas exigirem. Após atualizar, validar `systemctl --failed`, `httpd`, banco, SSH, Webmin, site e logs. AlmaLinux recomenda `dnf update` e apresenta também atualização de segurança seletiva em sua documentação [2].

## 7. Segurança, integração e validações

### 7.1 Segurança operacional

1. Restrinja painel por rede/IP no firewalld e no controle de acesso do Webmin; prefira Host-Only/VPN. Em produção, nunca publique 10000 diretamente na Internet.
2. Use HTTPS com certificado cujo nome corresponda ao endereço utilizado. Renove-o antes de expirar e valide a cadeia no host cliente.
3. Use contas nominativas, senha exclusiva e MFA quando disponível; conceda ACL mínima no Webmin e `sudo` apenas a operadores autorizados. Revogue contas e sessões quando necessário.
4. Faça alterações críticas com console VirtualBox disponível e janela de rollback. Guarde cópia de arquivos antes de editar; não interrompa remotamente SSH/firewalld sem via de recuperação.
5. Deixe SELinux ativo e firewalld ligado. Não abra MariaDB 3306 para redes externas por padrão. Apache deve escutar somente interfaces necessárias e não servir arquivos sensíveis.
6. Aplique atualizações de segurança testadas, mantenha Webmin e sistema suportados, monitore logs e mantenha backup offline/remoto criptografado, com teste de restauração.
7. Laboratório permite certificado privado, IP reservado e conteúdo fictício; ainda assim, isole o serviço. Produção requer política de identidade, gestão de certificados, monitoramento, backup externo, retenção, recuperação e mudança aprovada.

### 7.2 Integração dos serviços

| Fluxo | Porta/protocolo | Validação |
|---|---|---|
| Host Windows → Webmin guest | TCP 10000, HTTPS | Navegador com certificado válido e login autorizado |
| Host/administrador → SSH guest | TCP 22, SSH | sessão por chave/conta aprovada; não desabilitar antes de testar |
| Cliente → Apache | TCP 80/443 conforme site | `curl -I` e logs do vhost |
| Apache → MariaDB local | socket local ou loopback; 3306 não exposto | aplicação/cliente conecta localmente |
| Guest → repositórios | HTTPS de saída | `dnf repolist`, consulta e update controlado |

Webmin não é proxy do Apache nem do banco. Seus módulos alteram configurações, enquanto as conexões de usuários finais permanecem nos serviços correspondentes. O hostname não registra DNS por si só; configure resolução privada quando usar `wp.exemplo.test`.

### 7.3 Testes de aprovação

Executar de `adminlab` no guest; testes de navegador a partir do Windows:

```bash
sudo systemctl is-active webmin firewalld sshd
sudo ss -lntp | grep -E ':(22|80|443|3306|10000)\b'
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=public --list-all
sudo apachectl configtest
curl -I http://127.0.0.1/
free -h
df -hT
sudo systemctl --failed
```

Itens não instalados podem não ter porta/unidade; registre como “não aplicável” em vez de inferir falha. Critérios mínimos: Webmin acessível apenas de origem autorizada via HTTPS; autenticação/ACL testadas; firewall ativo; serviço HTTP responde se instalado; configuração Apache válida; espaço e memória sem condição crítica; nenhuma unidade inesperadamente falha. Faça um teste negativo de acesso a partir de origem não autorizada, sem expor o painel a redes públicas.

## 8. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Webmin não abre em `:10000` | Serviço parado, porta não escutando, IP/rota incorretos ou regra de firewall ausente | `systemctl status webmin`; `ss -lntp`; `ip -br a`; `firewall-cmd --list-all`; `journalctl -u webmin` | Confirmar IP e interface; iniciar serviço se instalado; abrir TCP 10000 somente para IP/rede administrativa correta; testar novamente. |
| Browser mostra certificado não confiável ou nome divergente | Certificado autoassinado ou endereço usado não corresponde ao SAN/CN | Inspecionar detalhes do certificado e nome da URL | Em laboratório validar identidade por canal confiável; em produção instalar certificado/CA apropriados e acessar pelo nome correspondente. Não desativar TLS. |
| Login Webmin funciona, mas módulo não aparece ou acesso é negado | Módulo não instalado/detectado ou ACL do usuário restrita | Ver **Webmin Users**, ACL e logs de ações; conferir `rpm -q` do serviço associado | Administrador revisa ACL mínima; instalar apenas módulo/pacote oficial necessário; sincronizar módulo se a versão oferecer função. Não conceder acesso total como atalho. |
| SSH cai após mudança de endereço | Perfil NetworkManager alterado ou rota/IP errados | Console VirtualBox; `nmcli connection show --active`; `ip route` | Corrigir pelo console usando perfil/endereço/gateway confirmados; manter console antes de mudanças de rede. |
| `httpd` falha após alteração no Webmin | Erro de sintaxe, diretiva incompatível ou conflito de VirtualHost | `sudo apachectl configtest`; `journalctl -u httpd`; `/var/log/httpd/error_log` | Restaurar cópia do arquivo, corrigir diretiva no arquivo correto, repetir `configtest` e só então reload. |
| DNF não encontra pacote ou update falha | Repositório desabilitado, rede/DNS, pacote sem build para EL9 ou metadados indisponíveis | `dnf repolist`; `dnf info pacote`; `getent hosts`; saída detalhada do DNF | Verificar repositórios oficiais e conectividade; não instalar RPM EL7 em AlmaLinux 9; consultar disponibilidade oficial do pacote/versão. |
| Usuário não consegue sudo após inclusão no `wheel` | Sessão antiga ou regra sudoers não habilita grupo | `id usuario`; `sudo visudo -c`; `getent group wheel` | Encerrar sessão e autenticar novamente; corrigir sudoers com `visudo`; conceder privilégio só se aprovado. |
| firewalld mostra porta liberada, mas conexão falha | Regra na zona errada, endereço/IP incorreto, NAT sem encaminhamento ou serviço sem escuta | `firewall-cmd --get-active-zones`; `ss -lntp`; `ip route`; configuração VirtualBox | Aplicar regra na zona da NIC correta e origem correta; conferir escuta e modo de rede/encaminhamento. Não parar firewall. |
| MariaDB não aparece no módulo ou não inicia | Servidor não instalado, módulo incompatível ou erro no datadir/config | `rpm -q mariadb-server`; `systemctl status mariadb`; `journalctl -u mariadb` | Confirmar pacote/repositório e unidade; validar configuração e espaço; instalar módulo compatível somente de fonte oficial. Não apagar datadir. |
| Disco cheio ou montagem falha | Volume/logs/backup consumiram espaço, UUID incorreto ou filesystem indisponível | `df -hT`; `lsblk -f`; `findmnt`; `journalctl -p warning..alert` | Identificar arquivos/volume e liberar somente dados aprovados; validar `/etc/fstab`; fazer backup antes de reparticionar. Não apagar arquivos desconhecidos em `/var/lib`. |
| Tarefa cron não executa | Ambiente limitado, horário/fuso, caminho relativo, usuário ou permissão incorretos | `crontab -l`; `systemctl status crond`; `journalctl -u crond`; arquivo de saída | Usar caminhos absolutos, usuário correto, permissão e redirecionamento de saída; testar o comando manualmente como o mesmo usuário. |
| Backup existe, mas não restaura | Arquivo truncado, destino sem espaço/permissão ou conteúdo incompatível | `tar -tzf arquivo.tar.gz`; tamanho/checksum; ensaio em diretório temporário | Obter cópia íntegra externa; restaurar em VM de teste; documentar pré-requisitos/versões; nunca validar pela simples existência do arquivo. |

## 9. Checklist de conclusão

- [x] SO confirmado como AlmaLinux 9; CentOS Linux 7 reconhecido apenas como legado EOL.
- [x] Rede, endereço, rota, hostname e interface reais registrados; não se presumiu que IP ilustrativo corresponde ao VirtualBox.
- [x] Webmin está ativo, HTTPS acessível e certificado compreendido/verificado.
- [x] Acesso a TCP 10000 limitado a origem administrativa; teste negativo de outra origem realizado.
- [x] Conta Webmin nominal e ACL mínima testadas; conta `adminlab` possui sudo apenas conforme necessidade.
- [x] Dashboard comparado com métricas CLI; discos e processos inspecionados sem operações destrutivas.
- [x] Pacotes revisados com DNF; serviços e unidades conferidos com systemd.
- [x] Apache configurado validado com `apachectl configtest`; MariaDB mantido não exposto quando local.
- [x] Firewalld continua ativo e permite somente portas necessárias na zona correta.
- [x] Logs de Webmin, systemd, Apache e banco consultáveis; tarefa cron testada.
- [x] Backup de configuração e banco, quando existentes, armazenado fora do disco original e restauração ensaiada.
- [x] Atualizações executadas/testadas em janela e serviços/aplicação verificados depois.
- [x] Procedimento de recuperação por console VirtualBox/SSH preservado.

## 10. Referências

As interfaces e versões de software mudam. A data deste capítulo é **2026-12-04**; antes de instalar/atualizar, consulte as páginas oficiais para a versão vigente, pacote disponível e requisitos da distribuição.

- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9 "Red Hat Enterprise Linux 9 — documentação oficial"
- https://wiki.almalinux.org/documentation/after-installation-guide.html "AlmaLinux — After-installation Guide"
- https://www.centos.org/centos-linux/ "The CentOS Project — CentOS Linux e datas EOL"
- https://webmin.com/download/ "Webmin — Downloading and Installing"
- https://webmin.com/docs/modules/firewalld/ "Webmin — módulo FirewallD"
- https://webmin.com/docs/modules/webmin-configuration/ "Webmin — Webmin Configuration, SSL e controle de acesso"
- https://webmin.com/docs/modules/webmin-users/ "Webmin — Webmin Users e controle de módulos"
- https://webmin.com/docs/modules/software-package-updates/ "Webmin — Software Package Updates"
- https://webmin.com/docs/modules/systemd-services-and-units/ "Webmin — Systemd Services and Units"
- https://webmin.com/docs/modules/apache-webserver/ "Webmin — Apache Webserver"
- https://webmin.com/docs/modules/mysql-database-server/ "Webmin — MySQL Database Server"
- https://webmin.com/docs/modules/scheduled-cron-jobs/ "Webmin — Scheduled Cron Jobs"
- https://webmin.com/docs/modules/filesystem-backup/ "Webmin — Filesystem Backup"
- https://mariadb.com/kb/en/mariadb-dump/ "MariaDB — mariadb-dump"
- https://httpd.apache.org/docs/2.4/ "Apache HTTP Server 2.4 — documentação"
- https://www.virtualbox.org/manual/ "Oracle VM VirtualBox — User Guide"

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
