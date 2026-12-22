# Capítulo 06 — Instalação de PuTTY, Lynx, Wget e Webmin

> **Data de elaboração:** 2026-12-04. Versões, pacotes e requisitos mudam; antes de uma implantação, confirme as páginas oficiais indicadas em [Referências](#referências-técnicas).

## Sumário

1. [Identificação](#1-identificação)
2. [Introdução e conceitos técnicos](#2-introdução-e-conceitos-técnicos)
3. [Requisitos técnicos](#3-requisitos-técnicos)
4. [Planejamento e arquitetura](#4-planejamento-e-arquitetura)
5. [Procedimento operacional](#5-procedimento-operacional)
   - [5.1 PuTTY no Windows](#51-putty-no-windows-ssh-e-chaves)
   - [5.2 Lynx e Wget no AlmaLinux 9](#52-lynx-e-wget-no-almalinux-9)
   - [5.3 Webmin no AlmaLinux 9](#53-webmin-no-almalinux-9)
   - [5.4 CentOS Linux 7 — somente histórico](#54-centos-linux-7--somente-histórico)
6. [Segurança](#6-segurança)
7. [Integração entre ferramentas](#7-integração-entre-ferramentas)
8. [Testes, validação e logs](#8-testes-validação-e-logs)
9. [Administração, manutenção e recuperação](#9-administração-manutenção-e-recuperação)
10. [Troubleshooting](#10-troubleshooting)
11. [Checklist de conclusão](#11-checklist-de-conclusão)
12. [Referências técnicas](#referências-técnicas)

## 1. Identificação

**Capítulo:** 06 — Instalação de PuTTY, Lynx, Wget e Webmin.  
**Objetivo:** preparar ferramentas de acesso, navegação textual, download e administração remota para a VM Linux do laboratório VirtualBox.  
**Conteúdo:** instalação e configuração PuTTY no Windows 10/11; implantação de Lynx, Wget e Webmin em AlmaLinux 9; validações, controle de acesso, HTTPS, manutenção e diferenças históricas do CentOS 7.  
**Resultado esperado:** o administrador `adminlab` acessa por SSH a VM `LAMP-SRV01`; Lynx e Wget funcionam na VM; Webmin atende em HTTPS na porta TCP 10000, restrito à rede autorizada, sem exposição pública.

## 2. Introdução e conceitos técnicos

PuTTY é um cliente SSH para Windows. Ele abre uma sessão cifrada com o serviço SSH do Linux; também inclui PuTTYgen para gerar/importar chaves, Pageant para manter chaves carregadas durante uma sessão Windows, PSCP para cópia via SCP e PSFTP para transferências SFTP. A identidade do servidor é verificada por uma chave de host; a primeira conexão apresenta a impressão digital para confirmação. Confirme-a por um canal confiável antes de aceitar, pois aceitar uma chave inesperada pode ocultar um servidor impostor. A documentação do projeto descreve o fluxo de autenticação por chave pública e a proteção da chave privada com frase-senha [1] [2].

Lynx é um navegador de texto: útil para verificar respostas e conteúdo HTTP(S) sem interface gráfica. Wget é um cliente não interativo de download HTTP, HTTPS e FTP. Ele pode buscar um arquivo individual ou percorrer links recursivamente. Um espelho recursivo pode gerar grande volume de tráfego e dados; não use essa função indiscriminadamente em sites de terceiros [3] [4].

Webmin é um painel web de administração de sistema. Seu processo privilegiado permite alterar configurações do sistema, portanto uma conta Webmin comprometida pode equivaler a controle administrativo. O serviço usa HTTPS e, por padrão, atende em TCP 10000. A instalação oficial recomenda o script que configura o repositório e a chave GPG e, em seguida, `dnf install webmin` em sistemas RHEL e derivados [5]. O painel disponibiliza módulos; permissões podem ser limitadas por usuário e por módulo, mas essa delegação deve ser testada cuidadosamente porque o Webmin conserva acesso privilegiado ao sistema [6].

### Compatibilidade e ciclo de vida

Este capítulo adota **AlmaLinux 9 x86_64** como linha operacional principal da família compatível com RHEL 9. Os comandos abaixo usam `dnf`, `systemctl`, `firewalld` e, para a configuração persistente de rede, NetworkManager. A disponibilidade e versão exata de `lynx` e `wget` podem depender dos repositórios habilitados e da edição/minimalidade da instalação; confirme com `dnf info`/`dnf list` antes de instalar.

**CentOS Linux 7 chegou ao fim de vida em 30-06-2024.** Não recebe manutenção regular nem atualizações de segurança do projeto; não o instale como novo servidor conectado à rede. A seção histórica não recomenda nem promete que os repositórios antigos ainda estejam disponíveis. Para produção, planeje migração para uma plataforma mantida, como AlmaLinux 9, conforme ciclo de suporte vigente [7] [8]. CentOS Stream não é CentOS Linux 7 e não se deve inferir equivalência entre eles.

## 3. Requisitos técnicos

| Item | Requisito para este procedimento |
|---|---|
| Hospedeiro | Windows 10/11 x64 com Oracle VirtualBox instalado e conectividade à VM |
| VM | `LAMP-SRV01`, AlmaLinux 9 x86_64, sem GUI, acesso ao terminal como `adminlab` com `sudo` |
| Recursos | 2 vCPU, 2 GiB RAM como base de laboratório; espaço livre para sistema, atualizações e logs (dimensionar conforme serviços adicionais) |
| Rede | Interface de VM acessível pelo Windows. Exemplo: IP `192.168.10.100/24`, somente se essa rede existir e não conflitar com a rede real |
| Software Windows | PuTTY instalado a partir da página oficial. A página de download informa versão corrente variável e oferece instalador MSI assinado; confira a versão vigente [1] |
| Dependências Linux | Acesso a repositórios AlmaLinux para `lynx`, `wget`, `firewalld`; saída HTTPS para o repositório oficial Webmin e GitHub Raw durante a configuração inicial |
| Webmin | Pacote RPM do repositório oficial e TCP 10000 liberado apenas da origem administrativa necessária |

> [!IMPORTANT]
> IPs aqui apresentados são exemplos documentais. Antes de usar `192.168.10.100`, confira endereçamento, máscara, gateway e modo de rede previamente definidos no capítulo de rede. Em NAT simples, o Windows normalmente não alcança diretamente o endereço privado do convidado; use port forwarding explícito ou uma rede Host-Only/Bridge conforme a política do laboratório. O modo Bridge pode colocar a VM diretamente na LAN. VirtualBox documenta esses modos e as combinações de rede no manual [9].

## 4. Planejamento e arquitetura

| Elemento | Valor de referência | Observação |
|---|---|---|
| VM | `LAMP-SRV01` | AlmaLinux 9, arquitetura x86_64 |
| Conta Linux | `adminlab` | Conta nominativa, membro do grupo autorizado a usar `sudo`; não é uma senha compartilhada do painel |
| IP da VM | `192.168.10.100` | Ilustrativo; substituir pelo endereço realmente atribuído |
| Nome DNS de aplicação | `wp.exemplo.test` | Placeholder para capítulos de LAMP/WordPress; não é nome público real |
| SSH | TCP 22 | Cliente PuTTY → `sshd`; mudar a porta só quando houver decisão explícita de arquitetura |
| Webmin | TCP 10000/TLS | Abrir apenas para a estação/rede de administração; não encaminhar ao exterior |
| HTTP/HTTPS | TCP 80/443 | Pertencem ao serviço web, não são necessários para administrar Webmin diretamente |
| Diretório de chaves SSH | `/home/adminlab/.ssh/` | Chave pública autorizada em `authorized_keys`; privada permanece no Windows |
| Configuração Webmin | `/etc/webmin/` | Arquivos geridos pelo pacote; fazer cópia antes de alterações manuais |
| Logs Webmin | `/var/webmin/` | Diretório de logs/dados do serviço; confirmar os arquivos efetivos no sistema instalado |

Fluxo simplificado:

```text
Windows 10/11 (PuTTY) -- SSH/TCP 22 --> LAMP-SRV01 (sshd)
Windows 10/11 (browser) -- HTTPS/TCP 10000 --> LAMP-SRV01 (Webmin)
LAMP-SRV01 (Lynx/Wget) -- HTTP(S) de saída --> sites/repos autorizados
```

Para usar nome de teste `wp.exemplo.test`, configure-o no DNS do laboratório ou apenas no arquivo `hosts` do cliente de teste. Não associe esse nome ao painel Webmin, nem publique DNS ou encaminhamento externo para o serviço administrativo.

## 5. Procedimento operacional

### 5.1 PuTTY no Windows: SSH e chaves

#### 5.1.1 Obter e instalar com procedência

No Windows, baixe o instalador x64 da página oficial do projeto PuTTY [1]. A página muda quando há lançamento novo; não fixe um link de versão antiga como fonte de atualização. Verifique na mesma página o nome da versão, o instalador Windows Installer e a assinatura GPG publicada para o arquivo. Instale o MSI baixado, confira o editor/assinatura digital apresentada pelo Windows e conclua o assistente. O pacote inclui PuTTY e os utilitários associados, entre eles PuTTYgen.

Depois da instalação, abra **Iniciar → PuTTY**. Se a política corporativa exigir verificação independente de assinatura, use a documentação de verificações do projeto e a assinatura correspondente ao arquivo exato; não compare hash de versões diferentes.

#### 5.1.2 Preparar o servidor SSH

Na VM AlmaLinux 9, pelo console VirtualBox ou sessão administrativa já existente, execute como `adminlab` com `sudo`:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo systemctl status sshd --no-pager
sudo ss -ltnp | grep ':22'
```

`dnf install` instala o servidor OpenSSH; `enable --now` inicia o serviço agora e habilita o início no boot. Resultado esperado: `sshd` aparece `active (running)` e há um socket TCP em escuta na porta 22. Se o pacote estiver ausente dos repositórios, verifique `dnf repolist` e conectividade antes de buscar RPMs externos.

Confira a conta:

```bash
id adminlab
sudo -l -U adminlab
ip -brief address
```

Os comandos são somente leitura. Confirme que `adminlab` é a conta pretendida, possui `sudo` conforme a política local e que o IP exibido é o endereço que será usado no cliente. Não crie senha de exemplo nem compartilhe credenciais neste documento.

Para permitir SSH em firewall local AlmaLinux quando `firewalld` estiver ativo, um administrador executa:

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --query-service=ssh
```

`--permanent` grava a regra para reinicializações; `--reload` aplica a configuração permanente. A consulta final deve responder `yes`. Se a VM usa zona diferente de `public`, determine a zona da interface com `--get-active-zones` e aplique a regra explicitamente nessa zona (por exemplo, `--zone=trusted-lab`), em vez de abrir portas às cegas. O guia AlmaLinux documenta `firewalld` e `firewall-cmd` como método de firewall da plataforma [8].

#### 5.1.3 Conectar por senha na primeira validação

Na janela PuTTY:

1. Em **Session**, informe `Host Name (or IP address)`: `192.168.10.100` (substitua pelo IP real).
2. Em **Port**, informe `22`; selecione **SSH**.
3. Em **Connection → Data**, opcionalmente informe `adminlab` em **Auto-login username**.
4. Volte a **Session**, informe um nome em **Saved Sessions** (por exemplo, `LAMP-SRV01-lab`) e pressione **Save**.
5. Clique **Open**. Na primeira conexão, compare a impressão digital da chave de host exibida com a obtida por console confiável no servidor:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

O comando é executado na VM por `adminlab` com `sudo`; ele imprime o fingerprint da chave pública Ed25519 do host. Se a chave/algoritmo exibido pelo PuTTY for diferente, não aceite: confirme chave apresentada e algoritmo com o administrador. Em instalações sem essa chave, liste `/etc/ssh/ssh_host_*_key.pub` e valide a impressão digital da chave correspondente. Após confirmação, aceite e autentique-se com a conta autorizada. Uma mudança inesperada de chave em uma conexão posterior deve ser investigada, não apagada automaticamente do cache.

#### 5.1.4 Gerar e instalar chave pública PuTTY

Em Windows, abra **PuTTYgen**. Gere uma chave Ed25519 se o servidor e a política criptográfica a aceitarem; RSA também pode ser usado quando for necessário interoperar com sistemas que não aceitem Ed25519. Defina uma frase-senha robusta. Salve a chave privada como arquivo `.ppk` em local protegido, acessível apenas à sua conta Windows. Copie exatamente o texto do campo **Public key for pasting into OpenSSH authorized_keys file**. Não compartilhe a chave privada nem a cole em chamado, repositório ou e-mail. O processo de geração, salvamento e frase-senha é descrito no manual PuTTY [2].

Conecte-se inicialmente por método já autorizado. Na VM, como `adminlab`:

```bash
install -d -m 700 ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

`install -d` cria o diretório privado, `nano` abre o arquivo para receber a chave pública em uma única linha e `chmod` aplica permissões restritivas. Não inclua aspas nem quebras de linha dentro da chave. Para verificar sem exibir seu conteúdo:

```bash
stat -c '%A %U:%G %n' ~/.ssh ~/.ssh/authorized_keys
```

Resultado esperado: diretório sob propriedade de `adminlab`, modo `drwx------`, arquivo modo `-rw-------`. Confirme também que SELinux está ativo sem desabilitá-lo:

```bash
getenforce
```

Com permissões erradas, corrija ownership e contexto se necessário:

```bash
sudo chown -R adminlab:adminlab /home/adminlab/.ssh
sudo restorecon -RFv /home/adminlab/.ssh
```

Na configuração PuTTY, abra **Connection → SSH → Auth → Credentials** (o rótulo exato pode variar entre versões), selecione o arquivo `.ppk` em **Private key file for authentication**, retorne a **Session** e salve. Conecte-se e informe a frase-senha quando solicitada. Não desative autenticação por senha no servidor antes de testar a chave em uma segunda sessão e manter uma via de recuperação pelo console. Se a política do ambiente optar por desativar senhas, revise `/etc/ssh/sshd_config` e os arquivos incluídos com a documentação OpenSSH, valide com `sudo sshd -t` antes de recarregar `sshd` e mantenha o acesso de console.

### 5.2 Lynx e Wget no AlmaLinux 9

#### 5.2.1 Atualizar metadados e confirmar disponibilidade

Na VM, no shell de `adminlab`:

```bash
sudo dnf makecache
sudo dnf info lynx wget
```

O primeiro comando atualiza metadados; o segundo mostra disponibilidade e versão nos repositórios habilitados. Se um pacote não for encontrado, examine `sudo dnf repolist` e a configuração de repositórios AlmaLinux antes de habilitar fontes adicionais. Não baixe RPM aleatório de espelho desconhecido. A lista e versões de pacotes variam com repositórios e atualização da distribuição.

Instale os pacotes:

```bash
sudo dnf install -y lynx wget ca-certificates
lynx -version
wget --version | head -n 2
```

A instalação requer `sudo`; os comandos de versão podem ser executados como usuário comum. Resultado esperado: versões são impressas e o pacote de certificados de confiança está instalado. `ca-certificates` sustenta validação TLS do cliente; não contorne erros de certificado com opções que desativem validação.

#### 5.2.2 Navegar e testar uma aplicação com Lynx

Como `adminlab`, abra o endereço de teste real:

```bash
lynx -dump https://wp.exemplo.test/
```

`-dump` imprime o conteúdo textual e encerra, apropriado para teste automatizado; sem `-dump`, Lynx inicia navegação interativa no terminal. Se o nome `wp.exemplo.test` não estiver resolvido ou a aplicação ainda não existir, use o IP/endereço correto e o endpoint já implantado. Um teste local de resposta HTTP sem seguir redirecionamentos pode ser feito com:

```bash
lynx -head -dump http://127.0.0.1/
```

Esse teste só é válido quando Apache estiver instalado na própria VM. Código de resposta e cabeçalhos dependem do estado do servidor; `404` confirma que houve resposta HTTP, mas não aprova a aplicação. Lynx valida acesso web em texto, não executa JavaScript como navegador moderno nem substitui teste funcional completo.

#### 5.2.3 Downloads seguros com Wget

Baixe arquivo público de origem confiável para um diretório temporário de trabalho:

```bash
mkdir -p "$HOME/downloads"
cd "$HOME/downloads"
wget --https-only --server-response -O wget-1.25.0.tar.gz 'https://ftp.gnu.org/gnu/wget/wget-1.25.0.tar.gz'
```

`-O` grava com nome indicado e substitui eventual arquivo anterior; o exemplo usa um tarball publicado no servidor oficial GNU. O cabeçalho de resposta aparece com `--server-response`. Para software diferente, use o endereço HTTPS oficial do artefato correspondente.

Para inspecionar um URL real sem gravar corpo no arquivo:

```bash
wget --spider --server-response 'https://www.gnu.org/software/wget/'
```

Para retomar download parcial de servidor que suporte requisições de intervalo:

```bash
wget --continue --https-only 'https://servidor-oficial.example/artefato.tar.gz'
```

Para download recursivo limitado a uma página/site sob controle ou com autorização:

```bash
wget --recursive --level=1 --no-parent --page-requisites --convert-links --directory-prefix="$HOME/site-local" 'https://site-autorizado.example/documentacao/'
```

`--recursive` segue links, `--level=1` limita profundidade, `--no-parent` evita subir na hierarquia, `--page-requisites` busca recursos de apresentação, `--convert-links` ajusta links locais e `--directory-prefix` define a pasta. Inspecione uso de disco e escopo antes; não use como espelhador genérico de sites. O manual GNU detalha os modos recursivos e alerta que usuário/senha embutidos em URL podem ficar visíveis via listagem de processos [4].

Quando o servidor exige autenticação, prefira mecanismo interativo ou arquivo de credenciais com permissões privadas; nunca coloque segredo literal em histórico do shell, URL ou linha de comando. Exemplo usando entrada interativa de senha do HTTP Basic (com `--user` e senha omitida para o Wget solicitar):

```bash
wget --https-only --user='USUARIO_AUTORIZADO' 'https://servico.example/arquivo-protegido'
```

O comando solicitará a senha; não a coloque após `--password=`. Esse mecanismo só é seguro se o serviço usar HTTPS com certificado validado e se a conta possuir autorização apropriada. Se for preciso não interativo, use armazenamento de credenciais com controle de acesso aprovado pela organização, não um arquivo world-readable.

Para validar integridade, obtenha o SHA-256 publicado pelo fornecedor por canal confiável e compare:

```bash
sha256sum arquivo.teste
```

O resultado calculado deve ser idêntico ao valor SHA-256 oficial do artefato exato. A soma calculada isoladamente não prova autenticidade; assinatura digital verificada com chave confiável é preferível quando publicada. Remova downloads inválidos e não os execute.

### 5.3 Webmin no AlmaLinux 9

#### 5.3.1 Pré-verificações e repositórios

Confirme o sistema e arquitetura antes de instalar:

```bash
cat /etc/os-release
uname -m
sudo dnf repolist
```

Esperado: AlmaLinux 9 e `x86_64`. Atualize o sistema em janela apropriada:

```bash
sudo dnf update -y
```

Em produção, planeje reinicialização quando atualização de kernel ou componente crítico exigir; faça backup e avalie impacto. O guia AlmaLinux recomenda DNF para atualização do sistema [8].

Instale dependências utilitárias apenas se ainda não existirem:

```bash
sudo dnf install -y curl ca-certificates gnupg2
```

Se `gnupg2` não estiver disponível por composição específica do repositório, consulte `dnf info gnupg2` e a documentação atual da distribuição; a instalação oficial do Webmin configura a chave do projeto por seu script. Confirme relógio correto, resolução DNS e saída HTTPS antes de prosseguir.

#### 5.3.2 Configurar repositório RPM oficial e instalar

O método oficial para derivados RHEL é buscar `webmin-setup-repo.sh` do repositório GitHub oficial, executá-lo com privilégios administrativos e instalar o RPM pelo DNF [5]. Como executar um script remoto concede a ele os privilégios de root, primeiro baixe, leia/revise e só então execute. Na VM, como `adminlab`:

```bash
cd /tmp
curl --fail --location --proto '=https' --tlsv1.2 \
  --output webmin-setup-repo.sh \
  https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sha256sum webmin-setup-repo.sh
less webmin-setup-repo.sh
```

`curl` usa HTTPS e falha em respostas HTTP de erro; `--location` segue redirecionamentos, `--proto` restringe protocolo permitido. O hash registra o arquivo obtido, mas só confirma integridade após comparação com hash/assinatura confiável publicada. A revisão do script não substitui confiança na origem. Confirme que o código provém da organização oficial `webmin/webmin` e que a URL continua sendo a indicada na página oficial.

Execute como administrador depois da revisão:

```bash
sudo sh /tmp/webmin-setup-repo.sh
sudo dnf repolist
sudo dnf install -y webmin
```

O script adiciona configuração de repositório e chave de assinatura do projeto; o comando seguinte instala o pacote e dependências. Se aparecer erro de chave GPG, **não** use `--nogpgcheck`; investigue configuração do repositório, validade da chave e instruções oficiais atualizadas. Confirme pacote e serviço:

```bash
rpm -q webmin
sudo systemctl status webmin --no-pager
sudo systemctl enable --now webmin
sudo ss -ltnp | grep ':10000'
```

Esperado: pacote `webmin` instalado, serviço ativo e processo escutando em TCP 10000. O acesso padrão indicado pelo fornecedor é `https://<servidor>:10000` [5]. A primeira implantação pode apresentar certificado autoassinado; isso cifra a conexão, mas não autentica a identidade do servidor por uma CA pública. Para produção, configure certificado emitido por autoridade confiável e correspondente ao nome DNS.

#### 5.3.3 Firewall: autorizar somente a origem de administração

Não abra 10000 para toda a Internet. Identifique zona e interface primeiro:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

Para teste isolado, a regra pode ser aplicada apenas à rede de administração do laboratório. Substitua `192.168.10.0/24` pela sub-rede real, e `public` pela zona efetivamente associada à interface:

```bash
sudo firewall-cmd --permanent --zone=public \
  --add-rich-rule='rule family="ipv4" source address="192.168.10.0/24" port port="10000" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-rich-rules
```

A regra abre TCP 10000 somente para a sub-rede informada. Para limitar ainda mais a uma estação, substitua a rede pelo endereço individual `/32` (por exemplo `192.168.10.25/32`). Verifique também regras de rede do VirtualBox, roteadores e firewall Windows; firewall convidado não controla sozinho o caminho inteiro. Se `firewalld` não estiver ativo, não o substitua por comandos `iptables` improvisados: confirme a estratégia de firewall do sistema e habilite/planeje a mudança com acesso de console disponível.

> [!WARNING]
> Não crie encaminhamento VirtualBox de TCP 10000 para uma interface pública. Não exponha SSH, Webmin ou credenciais administrativas na Internet. Em produção, prefira VPN ou bastion host e restrinja adicionalmente a origem na rede.

#### 5.3.4 TLS e acesso por IP

Abra no navegador do Windows:

```text
https://192.168.10.100:10000/
```

Use o IP real. Não use `http://`; não envie credenciais em HTTP. Se houver alerta por certificado autoassinado, não o ignore sem validar a impressão digital/cadeia por canal confiável. Para laboratório isolado, pode-se continuar apenas depois de verificar que o destino é a VM correta; em produção, substitua-o por certificado confiável.

Webmin permite configurar certificados TLS e restrições de acesso na área **Webmin Configuration** [10]. O certificado padrão e os caminhos internos podem variar por versão/instalação; evite adivinhar opções ou sobrescrever arquivos geridos pelo pacote. Configure no módulo Webmin ou siga a documentação específica da versão instalada. Após alterar certificado, valide o HTTPS e a identidade DNS no browser, e confira o log do serviço. Se o painel estiver atrás de proxy reverso, exponha o proxy TLS apenas com configuração segura e mantenha Webmin ligado a loopback/rede privada conforme o desenho documentado; não improvise cabeçalhos de proxy.

Na interface, abra **Webmin → Webmin Configuration → IP Access Control** e habilite **Only allow from listed addresses**. Insira somente IPs administrativos ou a rede de gestão necessária, salve e teste uma sessão permitida e outra origem não autorizada, se houver estação de teste controlada. O Webmin documenta que, por padrão, pode aceitar conexões de qualquer endereço e recomenda a restrição [10]. Não faça a alteração sem manter uma sessão/console de recuperação para evitar bloqueio acidental.

#### 5.3.5 Contas, privilégio mínimo e módulos

O primeiro acesso usa uma credencial administrativa do sistema conforme a forma de instalação e política de autenticação local. Não reutilize a senha root em estações, não a grave neste manual e, após o primeiro login, confirme contas habilitadas em **Webmin → Webmin Users**. Em muitos sistemas instalados por RPM o usuário `root` ou `admin` pode ter acesso total; valide a instalação real em vez de presumir o nome inicial [6].

Para criar um usuário Webmin de escopo limitado:

1. Abra **Webmin → Webmin Users → Create a new Webmin user**.
2. Escolha um identificador individual. Use autenticação e política de senha aprovadas pela organização.
3. Selecione somente os módulos que a função exige. Não conceda **Webmin Configuration**, shell, gerenciamento de pacotes, usuários/grupos ou comandos arbitrários sem necessidade administrativa comprovada.
4. Em **Module access control**, limite operações e objetos conforme o módulo permitir.
5. Salve e faça login de teste com esse usuário; confirme que recursos não autorizados não aparecem ou não podem ser acessados.

Não confunda uma conta Webmin com uma conta Linux: o Webmin pode autenticar contas de sistema, mas também mantém usuários e permissões próprias conforme configuração. Verifique comportamento da versão instalada. Remova ou desabilite contas de teste não utilizadas.

Módulos padrão são instalados com o pacote oficial `webmin`; componentes opcionais e pacotes modulares podem variar conforme repositório. Não instale arquivos de módulo aleatórios nem misture módulos de instalações de origem diferente. Use o catálogo/documentação oficial e o gerenciador de pacotes apropriado [5] [6].

### 5.4 CentOS Linux 7 — somente histórico

CentOS Linux 7 encerrou suporte em 30-06-2024 [7]. Esta subseção serve apenas para reconhecer instalações legadas. **Não** é um procedimento recomendado para criar VM nova, expor serviços, ou manter produção. Repositórios podem estar arquivados, versões de ferramentas antigas e vulnerabilidades sem correção. Priorize migração planejada para AlmaLinux 9 ou outra distribuição mantida; migração entre versões principais não é substituída por `yum update`.

Diferenças operacionais históricas:

| Item | CentOS Linux 7 legado | AlmaLinux 9 deste capítulo |
|---|---|---|
| Gerenciador | `yum` (DNF pode existir como base, mas não se deve presumir comando/config igual) | `dnf` |
| Firewall | Com frequência firewalld; validar serviço/zona em cada legado | `firewalld`/`firewall-cmd` |
| Rede | NetworkManager pode estar instalado, mas legado pode ter configurações antigas | NetworkManager; `nmcli`/`nmtui` |
| Repositórios | Conteúdo arquivado, espelhos podem ter sido removidos | Repositórios suportados AlmaLinux 9 |
| Segurança | EOL; sem manutenção normal | Linha mantida conforme ciclo de vida oficial, verificar datas vigentes |

Em um host CentOS 7 existente, diagnóstico **somente de leitura**:

```bash
cat /etc/centos-release
uname -m
sudo yum repolist
sudo systemctl status sshd firewalld --no-pager
```

Esses comandos identificam release, arquitetura, repositórios e serviços; não reparam nem tornam o sistema suportado. Não troque URLs de repositório às cegas, não instale RPMs de terceiros para contornar metadados arquivados e não habilite acesso externo ao Webmin de uma máquina EOL. Faça backup verificável e planeje migração/recuperação segundo os requisitos da aplicação.

## 6. Segurança

- **PuTTY/SSH:** obtenha instalador da página oficial e atualize conforme política. Confirme fingerprint de host em canal confiável. Proteja `.ppk` com frase-senha, ACL NTFS restritiva e backup cifrado; nunca copie chave privada para o servidor. Use conta nominativa `adminlab`, não root direto, e mantenha `sudo` no mínimo necessário.
- **Webmin:** trate o painel como acesso administrativo privilegiado. TLS é obrigatório; em produção, certificado confiável, autenticação forte conforme suporte e restrição IP/VPN. Libere TCP 10000 apenas para origens autorizadas. Desative usuários de teste e limite módulos.
- **Downloads:** prefira HTTPS e fontes primárias; mantenha validação de certificado ativada. Compare SHA-256 com valor oficial e verifique assinatura quando disponível. Nunca execute instalador cujo hash não corresponda ou cuja origem seja duvidosa.
- **Wget com autenticação:** não use `--password` em linha de comando nem credenciais em URL. O manual GNU alerta que dados em URL podem ser expostos em listagens de processos [4].
- **Firewall e VirtualBox:** teste regras de ponta a ponta. NAT, Bridge e Host-Only têm alcance diferente; não interprete firewall do convidado como proteção suficiente contra exposição no host/rede [9].
- **Laboratório versus produção:** laboratório isolado pode usar certificado temporário e IP privado, aceitando limitações explicitamente. Produção exige sistema suportado, política de patch, certificado válido, controle de identidade, gestão centralizada de logs e estratégia testada de backup/restauração. Nunca publique serviços administrativos ou credenciais.

## 7. Integração entre ferramentas

PuTTY oferece terminal SSH ao servidor; as mesmas credenciais autorizadas não precisam ser inseridas no Webmin. Wget e Lynx são executados no Linux e ajudam a verificar acesso externo, repositórios e respostas HTTP(S). Webmin usa TCP 10000/TLS de forma independente do Apache; habilitar Apache nas portas 80/443 não abre Webmin automaticamente. SFTP também trafega pelo SSH, mas não é FTP simples. O hostname `wp.exemplo.test` é para a aplicação WordPress, não uma recomendação de endereço público do painel.

Se o convidado estiver em NAT e for necessário conectar do Windows, configure um encaminhamento específico de porta SSH no VirtualBox, por exemplo host TCP 2222 → convidado TCP 22, usando o VirtualBox Manager e endereço/adapter corretos. Nesse caso, PuTTY conecta a `127.0.0.1` porta `2222`; essa regra **não** expõe o serviço à rede se o host bind for loopback. Para Webmin, prefira Host-Only/rede de gestão ou túnel SSH seguro em vez de encaminhamento público. Não aplique simultaneamente endereços e regras de topologias distintas sem documentar a rota.

## 8. Testes, validação e logs

### 8.1 Testes no servidor

Como `adminlab`:

```bash
rpm -q lynx wget webmin openssh-server
lynx -version
wget --version | head -n 1
sudo systemctl is-active sshd webmin firewalld
sudo ss -ltnp | grep -E ':(22|10000)\b'
sudo firewall-cmd --list-all
```

Esperado: pacotes presentes, `sshd` e Webmin `active`; `firewalld` ativo se essa for a política; listeners nas portas previstas e regra 10000 limitada à rede administrativa. Se `grep` não encontrar porta, investigue serviço e firewall em vez de abrir todas as portas.

### 8.2 Testes do cliente Windows

No PowerShell do Windows, valide a rota básica para o IP/porta realmente utilizados:

```powershell
Test-NetConnection -ComputerName 192.168.10.100 -Port 22
Test-NetConnection -ComputerName 192.168.10.100 -Port 10000
```

`TcpTestSucceeded : True` indica estabelecimento TCP, não autenticação nem validação de certificado. Abra PuTTY e confirme login SSH. No navegador acesse `https://192.168.10.100:10000/` e valide certificado/identidade. Para redes NAT com port forwarding, use host e portas efetivamente configurados, não o IP ilustrativo.

### 8.3 Logs e eventos

Consulte logs systemd sem alterar estado:

```bash
sudo journalctl -u sshd --since '1 hour ago' --no-pager
sudo journalctl -u webmin --since '1 hour ago' --no-pager
sudo journalctl -u firewalld --since '1 hour ago' --no-pager
```

Em instalações RPM, o log de acesso do Webmin costuma ficar sob `/var/webmin`, mas confirme os nomes efetivos:

```bash
sudo find /var/webmin -maxdepth 2 -type f -printf '%p\n' 2>/dev/null
```

Leia os arquivos de log encontrados com `sudo less <caminho>`; não presuma nome específico. Em SSH, observe `journalctl -u sshd` e `/var/log/secure` quando disponível. Não publique logs sem remover nomes de usuário, endereços, tokens e informações sensíveis.

Critérios de aprovação: conexão PuTTY ao host correto com fingerprint validado; login autorizado; chave pública funciona se configurada; Lynx consegue recuperar conteúdo de teste; Wget transfere artefato confiável e checksum confere; Webmin responde em HTTPS a partir da origem permitida e nega acesso a origens não permitidas; nenhum serviço administrativo está encaminhado para a Internet.

## 9. Administração, manutenção e recuperação

Operações systemd são executadas por `adminlab` com `sudo`:

```bash
sudo systemctl status sshd webmin --no-pager
sudo systemctl restart webmin
sudo systemctl restart sshd
sudo dnf check-update
sudo dnf update webmin
```

`restart` interrompe e inicia o serviço; não reinicie `sshd` remotamente após alterar configuração sem primeiro validar e manter uma sessão/console alternativa. Para editar configuração SSH, valide sintaxe antes de recarregar:

```bash
sudo sshd -t
sudo systemctl reload sshd
```

Se `sshd -t` não imprimir erros, a sintaxe é válida; se imprimir falha, não recarregue. Atualize Lynx/Wget pelo DNF da distribuição, Webmin pelo repositório oficial DNF e PuTTY pela página oficial do projeto. Antes de atualização em produção, faça janela, snapshot/backup consistente quando apropriado e teste em ambiente de homologação.

### Backup e recuperação de configuração

Antes de ajustes manuais em Webmin, salve configuração e permissões em local protegido:

```bash
sudo tar --acls --xattrs -czf "/root/webmin-config-$(date +%F).tar.gz" /etc/webmin
sudo chmod 600 /root/webmin-config-$(date +%F).tar.gz
```

O arquivo pode conter dados sensíveis; mantenha cópia cifrada fora da VM e controle de acesso. Não considere snapshot VirtualBox como único backup. Para restaurar, primeiro pare Webmin e preserve estado atual; restaure somente configuração compatível e revise ownership/SELinux antes de iniciar:

```bash
sudo systemctl stop webmin
sudo tar -xzf /root/webmin-config-AAAA-MM-DD.tar.gz -C /
sudo restorecon -RFv /etc/webmin
sudo systemctl start webmin
sudo systemctl status webmin --no-pager
```

Substitua `AAAA-MM-DD` pelo nome real do backup. A restauração sobrescreve arquivos de configuração existentes; faça cópia do estado atual e confirme compatibilidade da versão. Para recuperação de acesso, use console VirtualBox, verifique serviço, firewall, IP Access Control e certificados; não desligue controles de segurança permanentemente para contornar login.

## 10. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| PuTTY retorna “Network error: Connection timed out” | IP errado, modo NAT sem encaminhamento, rota ou firewall bloqueando | No Windows, `Test-NetConnection -ComputerName <IP> -Port 22`; na VM `ip -brief address` e `sudo ss -ltnp | grep ':22'` | Corrija IP/topologia; inicie `sshd`; libere SSH somente na zona/rede apropriada; em NAT configure encaminhamento específico no VirtualBox. |
| PuTTY informa “Connection refused” | Não há serviço escutando, porta incorreta ou regra de encaminhamento aponta para porta errada | `sudo systemctl status sshd --no-pager`; `sudo ss -ltnp` | Instale/inicie `openssh-server`, valide porta configurada e regra de rede. Não altere para porta aleatória sem atualizar firewall e cliente. |
| PuTTY alerta que a chave de host mudou | Reinstalação legítima, troca de host/IP ou possível interceptação | Compare fingerprint com `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` via console confiável | Não aceite nem apague o cache até confirmar identidade. Atualize a entrada armazenada apenas depois da validação por canal confiável. |
| Autenticação por chave falha | Chave pública colada incorretamente, `.ssh`/arquivo com permissões abertas ou formato incompatível | `stat -c '%A %U:%G %n' ~/.ssh ~/.ssh/authorized_keys`; `sudo journalctl -u sshd -n 50 --no-pager` | Corrija uma chave por linha, ownership, modos 700/600 e contexto SELinux com `restorecon`; confirme a chave privada selecionada no PuTTY. |
| `dnf install lynx wget` não encontra pacote | Metadados/repositórios indisponíveis, rede/DNS ou pacote não incluído na combinação atual | `sudo dnf repolist`; `sudo dnf makecache`; `sudo dnf info lynx wget` | Corrija DNS/conectividade e habilite somente repositório oficial necessário. Confirme disponibilidade da versão atual; não misture pacotes de CentOS 7/RHEL 7. |
| Wget reporta erro de certificado | Relógio incorreto, CA desatualizada, proxy TLS ou certificado inválido | `timedatectl`; `sudo dnf reinstall ca-certificates`; `wget --server-response <URL>` | Ajuste hora/NTP, atualize CAs e investigue proxy/cadeia. Não use `--no-check-certificate` como solução. |
| Wget autenticado expõe segredo | Credencial foi colocada em URL ou argumento de senha | Inspecione histórico e scripts; considere que processo pode ter sido visível | Troque a credencial se exposta; remova o segredo do histórico conforme política; use prompt interativo/HTTPS e armazenamento de segredo aprovado. |
| Webmin não instala ou erro GPG | Script/repositório/chave falhou, DNS/HTTPS ou metadata desatualizada | `sudo dnf repolist`; `sudo dnf makecache`; revise saída do script e chave/repo configurados | Baixe script novamente somente do URL oficial, revise e repita seguindo a página atual. Nunca contorne com `--nogpgcheck`. |
| Browser não abre Webmin, mas serviço está ativo | TCP 10000 bloqueado, firewall na zona errada, rota/NAT ou IP incorreto | `sudo ss -ltnp | grep ':10000'`; `sudo firewall-cmd --get-active-zones`; `Test-NetConnection ... -Port 10000` | Corrija zona e regra de origem; verifique VirtualBox/roteador. Não abra porta para qualquer origem. |
| Webmin abre, mas certificado gera alerta | Certificado autoassinado, hostname incompatível ou validade/cadeia inadequada | Inspecione detalhes do certificado no navegador e compare fingerprint/hostname por canal confiável | Laboratório: confirme identidade antes de continuar. Produção: instale certificado confiável válido para o DNS e teste novamente. |
| Webmin bloqueia até o administrador autorizado | IP Access Control ou regra de origem incluiu rede errada | Use console VirtualBox; consulte logs e política no módulo Webmin Configuration | Corrija IP/rede permitida por console, mantenha firewall restritivo e revalide de estação autorizada. |
| Webmin ativo, mas falha após atualização/restauro | Configuração incompatível, arquivo sobrescrito, dependência ou contexto SELinux | `sudo systemctl status webmin --no-pager`; `sudo journalctl -u webmin -n 100 --no-pager`; `sudo restorecon -RFv /etc/webmin` | Preserve logs e cópia atual; reverta apenas configuração conhecida e compatível; atualize pelo repositório oficial e valide serviço antes de liberar acesso. |


## 11. Checklist de conclusão

- [x] PuTTY foi obtido da página oficial e instalado no Windows; versão conferida.
- [x] IP e modo de rede da VM foram confirmados, sem tratar o IP ilustrativo como universal.
- [x] `sshd` está ativo e habilitado; TCP 22 alcançável somente pela rede prevista.
- [x] Fingerprint de host SSH foi confirmado por canal confiável antes de aceitar.
- [x] Chave privada está protegida no Windows; chave pública instalada com permissões restritivas, caso usada.
- [x] AlmaLinux 9 foi identificado como sistema operacional da linha principal; não foram usados comandos CentOS 7.
- [x] Lynx, Wget e certificados CA foram instalados de repositórios confiáveis e suas versões verificadas.
- [x] Wget usa HTTPS com validação de certificado e checksum foi comparado com fonte oficial.
- [x] Repositório Webmin foi configurado pelo procedimento oficial e assinatura GPG não foi contornada.
- [x] Webmin está ativo, acessível por HTTPS/TCP 10000 e restrito no firewall e no controle por IP.
- [x] Usuários Webmin têm somente módulos e ações necessários; credenciais não foram incluídas em arquivos/logs compartilhados.
- [x] Nenhuma porta administrativa foi encaminhada/exposta à Internet.
- [x] Logs SSH/Webmin foram verificados; backup de `/etc/webmin` guardado com proteção apropriada.
- [x] Se havia CentOS Linux 7, foi tratado como legado EOL e existe plano de migração/isolamento.

## Referências técnicas

- https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html "Download oficial do PuTTY"
- https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html "Manual PuTTY: autenticação SSH com chaves públicas"
- https://lynx.invisible-island.net/ "Lynx: navegador web textual e documentação oficial"
- https://www.gnu.org/software/wget/manual/wget.html "Manual oficial GNU Wget"
- https://webmin.com/download/ "Webmin: instalação e repositórios oficiais"
- https://webmin.com/docs/modules/webmin-users/ "Webmin: usuários, permissões e acesso a módulos"
- https://www.centos.org/centos-linux-eol/ "Projeto CentOS: fim de vida do CentOS Linux"
- https://wiki.almalinux.org/documentation/after-installation-guide.html "AlmaLinux: atualização, rede e firewall após instalação"
- https://www.virtualbox.org/manual/ "Oracle VM VirtualBox User Guide 7.2"
- https://webmin.com/docs/modules/webmin-configuration/ "Webmin: controle de acesso, portas e configuração TLS"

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
