# Virtualização com Oracle VM VirtualBox

> Manual técnico para laboratório de infraestrutura virtualizada, com host Windows 10/11, Oracle VM VirtualBox e uma VM Linux sem interface gráfica que executa SSH/SFTP, Webmin, Apache, MariaDB e PHP, culminando numa instalação WordPress.
>
> **Data de referência editorial:** 4 de dezembro de 2026. Confirme versões e requisitos nas páginas oficiais imediatamente antes da instalação, pois ciclos de suporte e versões de aplicações mudam.

## Índice

1. [Visão geral e objetivos](#visão-geral-e-objetivos)
2. [Arquitetura e topologia](#arquitetura-e-topologia)
3. [Requisitos](#requisitos)
4. [Convenções e decisões de compatibilidade](#convenções-e-decisões-de-compatibilidade)
5. [Capítulos](#capítulos)
6. [Ordem de execução e dependências](#ordem-de-execução-e-dependências)
7. [Topologia de rede e portas](#topologia-de-rede-e-portas)
8. [Roteiro de validação geral](#roteiro-de-validação-geral)
9. [Segurança, backup e recuperação](#segurança-backup-e-recuperação)
10. [Referências técnicas](#referências-técnicas)

## Visão geral e objetivos

Este projeto documenta, de forma reproduzível, a instalação, configuração, operação e manutenção de uma infraestrutura de laboratório com máquinas virtuais x86_64 no Oracle VM VirtualBox. Começa pelos fundamentos da virtualização e pela instalação no Windows, prossegue pela criação e administração de uma VM Linux e termina com uma aplicação PHP de teste e um site WordPress sobre LAMP.

O manual distingue explicitamente procedimentos históricos para CentOS Linux 7, cujo suporte terminou em 30 de junho de 2024, dos procedimentos recomendados para uma instalação nova. O caminho principal da documentação operacional usa **AlmaLinux 9 x86_64 Minimal**, compatível com a família RHEL e ainda mantido pelo projeto. Não instale um sistema operativo sem suporte em rede pública. Para novos deployments, verifique também a disponibilidade e política de suporte da versão estável mais recente de AlmaLinux ou Rocky Linux.

## Arquitetura e topologia

```code
flowchart TB
    H[Computador hospedeiro<br/>Windows 10/11 x64] --> VB[Oracle VM VirtualBox]
    VB --> VM[VM LAMP-SRV01<br/>AlmaLinux 9 Minimal x86_64]
    VM --> SSH[OpenSSH: SSH e SFTP]
    VM --> WM[Webmin: HTTPS administrativo]
    VM --> WEB[Apache httpd :80/:443]
    WEB --> PHP[PHP-FPM / PHP]
    PHP --> DB[(MariaDB :3306<br/>apenas loopback/local)]
    WEB --> TEST[Aplicação PHP de teste]
    WEB --> WP[WordPress]
    H -->|PuTTY: SSH| SSH
    H -->|FileZilla: SFTP| SSH
    H -->|Navegador: HTTP/HTTPS| WEB
    H -->|Navegador: Webmin, acesso restrito| WM
    VB -->|NAT / Bridged / Host-only| VM
```

O VirtualBox fornece CPU, memória, disco e interfaces de rede virtuais. A VM executa os serviços; o host gere o hipervisor, consola, snapshots, clones e appliances. A aplicação recebe HTTP(S) no Apache; PHP executa o código da aplicação e comunica com MariaDB através de socket local ou TCP local, sem expor a porta do banco à LAN.

## Requisitos

### Host e hipervisor

- Computador x86_64 com Windows 10/11 suportado e atualizado, privilégios administrativos para instalar o hipervisor e espaço livre suficiente para imagens ISO, discos dinâmicos, snapshots e cópias de segurança.
- CPU com suporte de virtualização Intel VT-x ou AMD-V habilitado no firmware UEFI/BIOS. A disponibilidade de recursos pode depender da configuração de Hyper-V, VBS/Memory Integrity e da versão do VirtualBox.
- RAM: 8 GB é um mínimo prático para host mais uma VM leve; 16 GB ou mais é recomendado para uso confortável. Aloque apenas uma fração da RAM ao guest e deixe memória para o Windows.
- Armazenamento: reservar pelo menos 40 GB para uma VM LAMP de laboratório, além do espaço para snapshots/exports. O tamanho ocupado por disco VDI dinâmico cresce com os dados, mas snapshots também consomem espaço.
- Instalar uma versão do VirtualBox atualmente suportada para Windows e usar um Extension Pack da **mesma versão exata** apenas se uma função licenciada for necessária.

### Máquina virtual de referência

- Sistema operativo: AlmaLinux 9 x86_64 Minimal (linha operacional principal); CentOS Linux 7 apenas em secções históricas isoladas.
- Configuração inicial sugerida: 2 vCPU, 2–4 GB RAM, VDI dinâmico de 40–60 GB, controlador SATA/AHCI, firmware BIOS virtual padrão salvo requisito específico.
- Rede: NAT durante instalação e atualizações; Bridged para endereço alcançável na LAN; Host-only para laboratório isolado e acesso do host. NAT não fornece, por si só, conexão entrante direta do host às portas do guest.
- Utilizadores: `root` reservado a operações de recuperação/configuração; conta administrativa `adminlab` com sudo. Substitua o exemplo por política local de identidade.

### Componentes de serviço

Apache httpd, PHP e extensões necessárias ao WordPress, MariaDB, OpenSSH, firewalld, NetworkManager e SELinux. As versões suportadas e o estado dos pacotes variam com a edição do sistema operativo; valide a matriz oficial do WordPress e os repositórios oficiais antes de escolher versões. Webmin é uma superfície administrativa privilegiada e deve ficar acessível apenas por rede de gestão ou túnel SSH.

## Convenções e decisões de compatibilidade

- Comandos Linux são para shell da VM. `sudo` significa execução pela conta `adminlab`; comandos no host Windows estão identificados como PowerShell ou interface gráfica.
- Exemplo de servidor: `LAMP-SRV01`; zona de exemplo: `wp.exemplo.test`. Não é um domínio público; resolva-o localmente no ficheiro `hosts` do Windows se necessário.
- IP fixo ilustrativo do capítulo 13: `192.168.10.100/24`, gateway `192.168.10.1`, DNS `1.1.1.1` e `8.8.8.8`. Use-o apenas se a LAN real tiver essa sub-rede e se o endereço estiver reservado, fora do pool DHCP ou reservado no servidor DHCP.
- Em AlmaLinux 9/RHEL 9 usam-se `dnf`, `systemctl`, `firewalld`, NetworkManager (`nmcli`), `httpd` e os caminhos `/etc/httpd` e `/var/www`. CentOS 7 tem ciclo EOL e diferenças de repositório, OpenSSL, PHP e ferramentas de rede; nunca copie comandos entre as gerações sem a nota de compatibilidade apropriada.
- `VirtualBox`, `VBoxManage`, VDI, VMDK, VHD, OVF e OVA são tratados nos capítulos próprios. Snapshot não substitui backup independente.
- Palavras-passe, chaves privadas, salts, tokens e dados pessoais nos exemplos devem ser gerados para o ambiente real e não devem ser versionados nem publicados.
- Os blocos de código identificam o sistema e o privilégio necessário. Execute primeiro em laboratório e valide cada alteração antes de avançar.

## Capítulos

| Ficheiro | Conteúdo |
|---|---|
| [01 — Introdução ao VirtualBox](01-introduction-to-virtualbox.md) | Hipervisores, arquitetura, formatos, snapshots, clones e appliances |
| [02 — Instalação do VirtualBox](02-virtualbox-installation.md) | Instalação Windows, firmware, redes, Guest Additions e VBoxManage |
| [03 — Software Livre](03-free-software-concepts.md) | Liberdades, licenças e licenciamento do VirtualBox |
| [04 — Arquitetura LAMP](04-introduction-lamp.md) | Componentes e fluxo cliente-servidor |
| [05 — Instalação Linux Minimal](05-centos-minimal-installation.md) | CentOS histórico e procedimento moderno AlmaLinux |
| [06 — Ferramentas de administração](06-installation-of-administration-tools.md) | PuTTY, Lynx, Wget e Webmin |
| [07 — ACPI](07-acpi-installation.md) | Eventos de energia ACPI na VM |
| [08 — Administração com Webmin](08-administration-webmin.md) | Operações Webmin e equivalentes no terminal |
| [09 — Servidor LAMP](09-lamp-server-installation.md) | Apache, MariaDB, PHP e integração |
| [10 — Aplicação de teste PHP](10-php-application-test.md) | Scripts PHP, PDO e validação SQL |
| [11 — FileZilla e SFTP](11-transferencia-filezilla-files.md) | Transferências seguras do Windows para o servidor |
| [12 — Clonagem](12-server-cloning.md) | Clones completos/vinculados e prevenção de colisões |
| [13 — IP fixo](13-static-ip-configuration.md) | NetworkManager, endereçamento e modos de rede |
| [14 — Appliances](14-export-import-appliance.md) | Exportar/importar OVF e OVA |
| [15 — WordPress](15-wordpress-installation.md) | Instalação, hardening, atualização e recuperação |

Fontes oficiais agrupadas por tema: [Referências técnicas](REFERENCES.md).

## Ordem de execução e dependências

A ordem abaixo respeita as dependências operacionais, mas os capítulos conceituais podem ser lidos em qualquer altura.

1. Ler os capítulos 01–04 para compreender hipervisor, licenciamento e arquitetura da aplicação.
2. Executar o capítulo 02 para instalar VirtualBox no host.
3. Executar o capítulo 05 e criar `LAMP-SRV01`. Usar o perfil AlmaLinux 9 para instalação nova; consultar a secção CentOS 7 apenas para sistemas legados isolados.
4. Executar capítulos 06 e 07 para ferramentas e eventos de energia. Limitar Webmin conforme as regras de segurança.
5. Executar capítulos 08 e 09 para administração e instalação dos serviços LAMP.
6. Executar capítulo 10 para provar a integração PHP–MariaDB; remover `info.php` após o diagnóstico.
7. Executar capítulo 11 para SFTP, preferencialmente com chave SSH.
8. Executar capítulo 13 para endereço estático, apenas após confirmar a sub-rede e o modo de rede necessários.
9. Depois de configurar uma VM-base, executar capítulo 12 para clone e capítulo 14 para exportar/importar appliance. São operações complementares: clone cria outra VM no VirtualBox; appliance é um pacote de portabilidade.
10. Executar capítulo 15 para instalar WordPress sobre o LAMP validado.

## Topologia de rede e portas

| Serviço | Protocolo/porta | Origem permitida recomendada | Observações |
|---|---|---|---|
| SSH/SFTP | TCP/22 | Host ou subnet de administração | Preferir autenticação por chave; não habilitar login root remoto |
| HTTP | TCP/80 | LAN/host conforme o modo de rede | Necessário para testes; redirecionar para HTTPS em produção |
| HTTPS | TCP/443 | LAN/Internet apenas quando aplicável | TLS válido requer hostname/DNS e validação apropriada |
| Webmin | TCP/10000 | Host-only ou IP de gestão | Não publicar na Internet; preferir túnel SSH |
| MariaDB | TCP/3306 | Localhost/VM apenas | Não abrir no firewall para o host sem requisito concreto |
| DNS | UDP/TCP 53 | Resolvedor configurado | Tráfego de saída conforme rede local |

**NAT:** a VM sai para a rede, mas conexões de entrada necessitam port forwarding explícito. **Bridged:** a VM aparece como equipamento da LAN e recebe IP dessa rede; pode ser bloqueada por Wi-Fi, políticas corporativas ou DHCP. **Host-only:** liga host e guests numa rede privada isolada, normalmente sem Internet por si só. Para acesso a partir do Windows host, Host-only é adequado em laboratório; Bridged também funciona quando a LAN permite. Para NAT, configure port forwarding no host para cada serviço necessário, evitando encaminhar Webmin ou MariaDB publicamente.

## Roteiro de validação geral

Preencha o estado após concluir os capítulos. Os comandos `systemctl`, `ss`, `curl` e `nmcli` executam-se no Linux da VM, exceto quando indicado.

| Componente | Procedimento de teste | Resultado esperado | Estado |
|---|---|---|---|
| VirtualBox | VirtualBox Manager → Help/About; `VBoxManage --version` no PowerShell | Versão instalada e VM listada | ☐ |
| VM | Iniciar `LAMP-SRV01` no Manager | Guest arranca sem erro de virtualização | ☐ |
| Linux | `cat /etc/os-release; uname -m` | Distribuição esperada, `x86_64` | ☐ |
| Rede/IP | `ip -br address; ip route; resolvectl status` (ou ferramenta presente) | IP correto, gateway e resolução DNS válidos | ☐ |
| SSH | No host: `ssh adminlab@192.168.10.100` se Bridged/Host-only aplicável | Autenticação e shell bem-sucedidos | ☐ |
| SFTP | FileZilla configurado como SFTP, TCP/22 | Listagem e transferência de ficheiro de teste | ☐ |
| Webmin | Abrir `https://IP_DA_VM:10000` pela rede autorizada | Página TLS de Webmin; acesso só por origem permitida | ☐ |
| ACPI | `sudo systemctl status acpid` se aplicável; validar eventos e teste controlado | Evento reconhecido sem desligamento inesperado | ☐ |
| Apache | `sudo systemctl is-active httpd; curl -I http://127.0.0.1/` | `active` e resposta HTTP válida | ☐ |
| MariaDB | `sudo systemctl is-active mariadb`; `sudo mariadb -e 'SELECT VERSION();'` | Serviço ativo e consulta local bem-sucedida | ☐ |
| PHP | `php -v`; teste da aplicação do capítulo 10 | PHP executa; sem `phpinfo()` exposto | ☐ |
| Aplicação | `curl -i http://127.0.0.1/teste-banco.php` e navegador do host | Resposta esperada e dados de teste, sem segredo na saída | ☐ |
| Firewall | `sudo firewall-cmd --list-all` | Apenas portas planeadas expostas | ☐ |
| Clone | Iniciar clone em rede isolada; conferir hostname, MAC/IP e SSH host key | Identidade independente e sem conflito | ☐ |
| Appliance | Exportar, importar e arrancar cópia de teste | Sistema importado e adaptadores validados | ☐ |
| WordPress | Abrir hostname configurado, iniciar sessão e testar página | Site funcional, HTTPS conforme o cenário, sem alertas críticos | ☐ |
| Backup/restauro | Restaurar dump DB e cópia de ficheiros para VM de teste | Dados e aplicação recuperados | ☐ |

Critério de aprovação: todos os serviços exigidos pelo cenário estão ativos, as portas são alcançáveis apenas a partir das redes previstas, os logs não indicam falhas relevantes e uma restauração é demonstrada numa cópia de teste.

## Segurança, backup e recuperação

Uma VM de laboratório não é automaticamente segura para produção. Restringir SSH e Webmin a redes de administração, usar chaves, firewall de negação por omissão, atualizações regulares e SELinux em modo enforcing. Não abrir TCP/3306 sem desenho de segurança específico. Evitar publicar `phpinfo()`, credenciais, dumps SQL ou a interface de Webmin. Aplicar TLS e DNS adequados antes de expor WordPress à Internet.

Manter cópias independentes do guest: dump consistente do MariaDB, ficheiros WordPress, configurações necessárias e export OVF/OVA quando apropriado. Guardar cópias fora do disco do host e testar restauros. Snapshot serve para reversão pontual e depende dos mesmos discos; não é backup resiliente. Antes de clonar, migrar ou restaurar, confirmar hostname, endereço IP, MAC e identidades de máquina/SSH para evitar duplicados.

## Referências técnicas

A [lista temática de referências](REFERENCIAS/referencias-tecnicas.md) centraliza os portais oficiais utilizados nos capítulos. Consulte também as referências ao fim de cada capítulo para os comandos e requisitos específicos.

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
