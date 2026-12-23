# Capítulo 11 — Transferência segura de arquivos com FileZilla

**Data de elaboração:** 2026-12-04  
**Ambiente de referência:** host Windows 10/11 e Oracle VM VirtualBox; VM `LAMP-SRV01`, x86_64, AlmaLinux 9; usuário administrativo sudo `adminlab`; endereço ilustrativo `192.168.10.100`; site de laboratório `wp.exemplo.test`.

## Sumário

1. [Identificação](#1-identificação)
2. [Conceitos e arquitetura](#2-conceitos-e-arquitetura)
3. [Requisitos e planejamento](#3-requisitos-e-planejamento)
4. [Procedimento operacional](#4-procedimento-operacional)
5. [Configuração do FileZilla e transferência](#5-configuração-do-filezilla-e-transferência)
6. [Segurança e integração](#6-segurança-e-integração)
7. [Validações, testes e logs](#7-validações-testes-e-logs)
8. [Administração, manutenção e recuperação](#8-administração-manutenção-e-recuperação)
9. [Troubleshooting](#9-troubleshooting)
10. [Checklist de conclusão](#10-checklist-de-conclusão)
11. [Referências](#11-referências)

## 1. Identificação

**Objetivo.** Instalar o FileZilla Client no Windows e habilitar transferências de arquivos criptografadas por SFTP entre o host e a VM `LAMP-SRV01`, com destino ao conteúdo web em `/var/www/html`.

**Escopo.** O capítulo cobre FTP, FTPS e SFTP; instalação do cliente Windows; serviço OpenSSH no AlmaLinux 9; conta dedicada sem privilégios administrativos; permissões de implantação; SELinux; configuração do Site Manager; transferência, validação, diagnóstico e manutenção.

**Resultado esperado.** O usuário autorizado conecta-se ao serviço SSH da VM na porta TCP 22 usando SFTP, confirma a identidade do servidor, envia arquivos ao document root sem root/sudo e sem abrir permissões globais de escrita, e valida conteúdo e logs.

## 2. Conceitos e arquitetura

FTP tradicional transporta comandos e dados sem criptografia, inclusive credenciais. FTPS acrescenta TLS ao FTP, mas preserva a arquitetura FTP com canal de controle e conexões de dados; firewalls/NAT normalmente exigem tratamento de portas passivas. SFTP significa SSH File Transfer Protocol: é um subsistema do SSH, não uma variante de FTP nem FTP protegido por TLS. O FileZilla Client oferece suporte a FTP, FTPS e SFTP [1] [2].

**Prioridade deste ambiente: SFTP.** Uma única conexão SSH criptografada (TCP 22) autentica o servidor e o usuário e protege comandos, credenciais, metadados e conteúdo. Use FTPS somente quando a infraestrutura exigir FTP/TLS e seus canais/portas forem deliberadamente projetados; nunca use FTP sem criptografia em redes não confiáveis. Em qualquer protocolo, a chave de host deve ser verificada antes de ser aceita.

```mermaid
flowchart LR
  W[Windows 10/11<br/>FileZilla Client] -->|SFTP sobre SSH<br/>TCP 22| F[VirtualBox / rede da VM]
  F --> S[AlmaLinux 9<br/>LAMP-SRV01 / sshd]
  S --> U[deploywp<br/>sem sudo]
  U -->|escrita controlada| D[/var/www/html]
  D --> A[Apache httpd<br/>leitura HTTP]
```

### Compatibilidade do sistema

A linha executável aqui é **AlmaLinux 9**, usando `dnf`, `systemctl`, `firewalld` e caminhos de configuração da família RHEL. AlmaLinux se declara distribuição Linux empresarial compatível em nível binário com RHEL [3]. Os comandos deste capítulo não são comandos para CentOS Linux 7.

**CentOS Linux 7 está EOL desde 30/06/2024** e deve ser tratado apenas como histórico: não há manutenção de segurança regular do projeto para essa versão [4]. Não se recomenda expor uma instalação CentOS 7 à rede nem usar a configuração descrita como se fosse uma plataforma suportada. Planeje migração para uma distribuição mantida. Não confundir CentOS Linux com CentOS Stream.

## 3. Requisitos e planejamento

### 3.1 Requisitos

- VM AlmaLinux 9 x86_64 instalada e atualizada, com acesso administrativo via `adminlab` e `sudo`.
- Apache instalado para servir `/var/www/html`; se este diretório não for o document root real, confirme-o antes de aplicar permissões.
- Windows 10/11 com conectividade IP à VM.
- FileZilla Client obtido exclusivamente da página oficial [1]. A versão disponível muda; confira a página oficial na data da instalação.
- Rede VirtualBox configurada para que o Windows alcance a VM. Em Bridge, use o IP atribuído à VM; em Host-Only, use o IP dessa rede. Em NAT simples, conexões iniciadas do host para a VM não são automaticamente encaminhadas: configure uma regra de encaminhamento VirtualBox, por exemplo host TCP 2222 → guest TCP 22, ou use Host-Only/Bridge. Não exponha a interface de administração à Internet.

Não é necessário reservar CPU ou RAM adicionais especificamente para SFTP além dos recursos da VM. Espaço livre deve comportar os arquivos do site e os logs.

### 3.2 Arquitetura, usuários, caminhos e portas

| Item | Valor de referência |
|---|---|
| Host | Windows 10/11, FileZilla Client |
| VM | `LAMP-SRV01`, AlmaLinux 9 x86_64 |
| IP ilustrativo | `192.168.10.100` (substituir pelo endereço realmente alcançável) |
| Serviço | `sshd`, unidade `sshd.service` |
| Protocolo/porta | SFTP sobre SSH, TCP 22 |
| Conta de implantação | `deploywp`, sem sudo |
| Grupo de publicação | `webdeploy` |
| Raiz web | `/var/www/html` |
| Configuração SSH | `/etc/ssh/sshd_config` e possíveis drop-ins em `/etc/ssh/sshd_config.d/` |
| Logs | `journalctl -u sshd`; autenticação também em `/var/log/secure` quando disponível |

O usuário `adminlab` permanece como administrador sudo para manutenção do sistema. Não se usa sua conta administrativa para a rotina de upload. `deploywp` só recebe acesso SFTP/SSH normal e escrita controlada no conteúdo publicado. A conta não ganha sudo nem acesso irrestrito ao sistema.

## 4. Procedimento operacional

### 4.1 Preparar e atualizar o servidor AlmaLinux 9

Execute no console da VM ou em sessão SSH administrativa já existente, como `adminlab`:

```bash
cat /etc/os-release
sudo dnf upgrade --refresh -y
sudo dnf install -y openssh-server firewalld acl
```

`cat` confirma a distribuição; a atualização sincroniza metadados e aplica pacotes disponíveis. `openssh-server` fornece `sshd`, `firewalld` gerencia regras locais e `acl` disponibiliza ferramentas ACL. A disponibilidade exata de pacotes pode variar conforme versão menor, repositórios habilitados e políticas da imagem; se `dnf` não localizar um pacote, verifique a identidade do sistema e os repositórios habilitados antes de habilitar fontes adicionais.

Valide:

```bash
rpm -q openssh-server firewalld acl
```

O resultado deve listar versões instaladas. Reinicialização do sistema pode ser necessária se a atualização atualizar componentes centrais; planeje-a em laboratório antes de prosseguir.

### 4.2 Ativar SSH e liberar somente o serviço necessário

Como `adminlab` com `sudo`:

```bash
sudo systemctl enable --now sshd
sudo systemctl enable --now firewalld
sudo systemctl status sshd --no-pager
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-services | grep -w ssh
```

`enable --now` ativa o serviço agora e no boot. O estado de `sshd` deve ser `active (running)`. A zona ativa indica em qual zona deve ser criada a regra. Para a configuração padrão, geralmente é `public`; substitua `public` pela zona efetivamente associada à interface da VM, caso seja diferente:

```bash
sudo firewall-cmd --zone=public --add-service=ssh --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --query-service=ssh
```

Resultado esperado do último comando: `yes`. A regra `ssh` abre TCP 22 no firewall local; não abra FTP/FTPS nem portas de faixa passiva para este procedimento SFTP. Uma regra de firewall do VirtualBox ou do roteador pode ser necessária conforme o modo de rede. Não altere regras remotas sem preservar uma sessão administrativa alternativa para evitar bloqueio.

### 4.3 Inspecionar e validar a configuração efetiva de OpenSSH

A configuração padrão do pacote já habilita o subsistema SFTP em instalações usuais. Verifique o arquivo e os drop-ins antes de alterar algo:

```bash
sudo grep -nE '^[[:space:]]*(Include|Port|PermitRootLogin|PasswordAuthentication|PubkeyAuthentication|Subsystem|AllowGroups|AllowUsers)' /etc/ssh/sshd_config
sudo ls -la /etc/ssh/sshd_config.d/
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|subsystem) '
```

`sshd -T` mostra parâmetros efetivos após processamento da configuração. Confirme `port 22` e um subsistema `sftp` apontando para o mecanismo fornecido pelo pacote. A linha `Subsystem sftp` pode usar `internal-sftp` ou o executável empacotado, dependendo da configuração instalada; não a substitua cegamente. Não inclua `AllowUsers`/`AllowGroups` sem considerar todos os administradores autorizados, pois essas diretivas podem impedir o acesso administrativo.

Neste capítulo não é preciso substituir o arquivo completo `/etc/ssh/sshd_config`: preservar o arquivo do pacote reduz o risco de remover opções necessárias. Se uma alteração for indispensável, faça backup, edite somente a diretiva necessária, valide sintaxe e mantenha console VirtualBox disponível:

```bash
sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak-$(date +%F-%H%M%S)
sudo sshd -t
```

`sshd -t` sem saída e código de retorno zero indica sintaxe válida. Só então aplique a mudança:

```bash
sudo systemctl reload sshd
sudo systemctl status sshd --no-pager
```

`reload` recarrega a configuração sem encerrar deliberadamente conexões existentes; valide uma nova conexão antes de fechar a sessão administrativa atual. Não habilite login SSH de root.

### 4.4 Criar usuário dedicado e conceder privilégios mínimos

Como `adminlab` com `sudo`, crie o grupo e a conta de implantação. Se a conta já existir, não repita `useradd`; inspecione-a e ajuste somente o que estiver faltando.

```bash
sudo groupadd --system webdeploy
sudo useradd --create-home --shell /bin/bash --groups webdeploy deploywp
sudo passwd deploywp
id deploywp
```

`webdeploy` é o grupo que terá escrita no conteúdo publicado. `deploywp` precisa de um shell válido para uma sessão SSH normal do FileZilla; não recebe grupo `wheel`, `sudo` nem privilégios administrativos. `passwd` solicita interativamente uma senha forte; não a coloque em linha de comando, arquivo de histórico ou documentação. O comando `id` deve mostrar `deploywp` como membro de `webdeploy`, sem grupo administrativo.

A autenticação por senha é simples para laboratório. Para produção, prefira chave pública SSH e avalie desabilitar autenticação por senha apenas depois de confirmar, em uma segunda sessão, que a chave funciona para todos os administradores autorizados. Nunca bloqueie o único acesso administrativo.

### 4.5 Dar escrita controlada em `/var/www/html`

Primeiro confirme o document root Apache:

```bash
sudo httpd -S
sudo ls -ldZ /var/www/html
sudo find /var/www/html -maxdepth 2 -printf '%M %u:%g %p\n' | head -80
```

`httpd -S` mostra hosts virtuais e arquivos de configuração; prossiga somente se `/var/www/html` for a raiz que se pretende publicar. O padrão abaixo mantém o proprietário existente e concede escrita ao grupo dedicado com ACL, sem executar `chown -R` e sem tornar o site gravável por todos.

Como `adminlab` com `sudo`, primeiro assegure que o diretório existe e que o grupo foi criado:

```bash
sudo install -d -o root -g root -m 0755 /var/www/html
sudo setfacl -R -m g:webdeploy:rwX /var/www/html
sudo find /var/www/html -type d -exec setfacl -m d:g:webdeploy:rwx {} +
sudo getfacl -p /var/www/html
```

`install -d` não altera o dono de diretório existente; suas opções de proprietário/modo são aplicadas ao criar o diretório. `setfacl -R` concede ao grupo leitura/escrita e execução onde necessária para percorrer diretórios e acessar arquivos; a ACL padrão em cada diretório faz arquivos e subdiretórios novos herdarem acesso de grupo apropriado. ACL não deve ser aplicada indiscriminadamente a todo o sistema. O resultado de `getfacl` deve exibir entradas `group:webdeploy:rwX` e `default:group:webdeploy:rwx`.

Em um site preexistente, revise a lista antes de conceder escrita recursiva: isso permite à conta de implantação substituir código servido pelo Apache. Em produção, prefira um processo de release controlado (diretório de staging, revisão, backup e publicação atômica por administrador/CI) e restrinja os diretórios graváveis. Não conceda escrita ao grupo em uploads, configurações ou código sem avaliar o risco da aplicação.

### 4.6 SELinux: preservar enforcing e rótulos corretos

Verifique o estado e os contextos. O SELinux impõe uma camada de controle de acesso independente das permissões Unix; não deve ser desativado para “corrigir” upload ou HTTP [5].

```bash
getenforce
sudo ls -Zd /var/www/html
sudo matchpathcon -V /var/www/html
```

No AlmaLinux 9, mantenha normalmente `Enforcing`. O document root padrão deve ter contextos da política web para conteúdo HTTP (comumente `httpd_sys_content_t`). Para restaurar rótulos padrão no caminho padrão, como `adminlab` com `sudo`:

```bash
sudo restorecon -RFv /var/www/html
sudo ls -Zd /var/www/html
```

`restorecon` restaura os rótulos previstos pela política local; ele não concede permissões Unix. Confira novamente `getfacl` se uma reetiquetagem ou operação de cópia tiver afetado ACLs. Não rotule todo o site como `httpd_sys_rw_content_t` apenas para permitir upload por SFTP: esse tipo autoriza escrita do processo Apache, que aumenta o impacto de uma falha web. Para o objetivo deste capítulo, Apache lê o conteúdo e a conta SFTP escreve via ACL; SELinux permanece ativo.

Se o document root estiver em caminho diferente do padrão, não invente o tipo de contexto. Consulte a política instalada e configure um mapeamento persistente apropriado com `semanage fcontext` e `restorecon`, após identificar o tipo necessário. A instalação/disponibilidade de `semanage` varia conforme os repositórios e pacotes de utilitários SELinux da imagem; confirme com `dnf provides '*/semanage'` antes de instalar o pacote correspondente.

### 4.7 Autenticação opcional por chave SSH

No Windows, abra PowerShell como o usuário que executará FileZilla. Gere um par Ed25519 sem senha embutida na linha de comando; o comando solicita frase secreta opcional:

```powershell
ssh-keygen -t ed25519 -a 64 -f "$env:USERPROFILE\.ssh\id_ed25519_filezilla"
```

A chave privada fica no Windows em `%USERPROFILE%\.ssh\id_ed25519_filezilla`; nunca a envie ao servidor. Copie o conteúdo da chave pública para o servidor usando um canal já autenticado e confiável. Uma forma prática é abrir o arquivo `.pub` no PowerShell e copiar seu texto:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_filezilla.pub"
```

No servidor, como `adminlab` com `sudo`, substitua o conteúdo placeholder abaixo pela única linha integral copiada da chave pública. Este é um procedimento manual: não inclua a chave privada nem quebre a chave pública em linhas.

```bash
sudo install -d -o deploywp -g deploywp -m 0700 /home/deploywp/.ssh
sudoedit /home/deploywp/.ssh/authorized_keys
sudo chown deploywp:deploywp /home/deploywp/.ssh/authorized_keys
sudo chmod 0600 /home/deploywp/.ssh/authorized_keys
sudo restorecon -RFv /home/deploywp/.ssh
```

`sudoedit` abre o arquivo com segurança para edição administrativa. Cole uma linha começando pelo tipo da chave (por exemplo, `ssh-ed25519`) e salve. Valide proprietário e modos:

```bash
sudo namei -l /home/deploywp/.ssh/authorized_keys
sudo sshd -T | grep -E '^(pubkeyauthentication|authorizedkeysfile) '
```

Teste uma nova sessão antes de alterar `PasswordAuthentication`:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_filezilla" deploywp@192.168.10.100
```

Aceite a chave de host somente após verificá-la por canal confiável. Uma vez autenticado, encerre com `exit`. A chave pública cadastrada não contém segredo; proteja a chave privada no host, use frase secreta quando viável e remova imediatamente chaves perdidas de `authorized_keys`. FileZilla pode importar chaves privadas suportadas pelo próprio cliente; se a chave requer conversão/formato, use a ferramenta/importação de chave oferecida pela versão oficial instalada e não envie a chave a conversores online.

## 5. Configuração do FileZilla e transferência

### 5.1 Instalação no Windows

1. No Windows, acesse a página oficial de download FileZilla Client [1]. Escolha o cliente Windows apropriado à arquitetura apresentada pelo site e não confunda **Client** com **Server**.
2. Baixe o instalador do domínio oficial e execute-o com aprovação UAC. Use uma instalação por usuário ou para todos conforme a política do computador. Leia as telas do instalador e recuse ofertas opcionais não necessárias, se forem apresentadas.
3. Ao concluir, abra FileZilla Client pelo menu Iniciar. Confira a versão em **Ajuda → Sobre** e mantenha o cliente atualizado.

O fornecedor pode alterar versão, fluxo do instalador e nomes das telas; consulte a página oficial vigente, em vez de reutilizar um instalador antigo. A documentação do projeto recomenda obter o cliente da fonte oficial [6].

### 5.2 Criar conexão SFTP no Gerenciador de Sites

No FileZilla Client:

1. Abra **Arquivo → Gerenciador de Sites → Novo site** e dê o nome `LAMP-SRV01-SFTP`.
2. Em **Protocolo**, escolha **SFTP - SSH File Transfer Protocol**. Não escolha FTP com a intenção de usar SFTP.
3. **Host:** `192.168.10.100` ou endereço real alcançável do Windows. **Porta:** `22` (ou a porta host definida no encaminhamento VirtualBox, por exemplo 2222, se NAT simples for usado). **Tipo de logon:** normal para senha, ou baseado em chave conforme suporte/versão do cliente. **Usuário:** `deploywp`.
4. Para laboratório com senha, informe a senha no diálogo quando solicitado. Evite salvar senha em estação compartilhada. Para autenticação por chave, associe/importa a chave privada local em **Editar → Configurações → Conexão → SFTP** ou no fluxo de identidade apresentado pela versão instalada; selecione a chave privada gerada acima. As telas e formatos aceitos variam entre versões; consulte a documentação oficial correspondente [2] [6].
5. Conecte. Na primeira conexão, compare a impressão digital (fingerprint) da chave de host mostrada pelo FileZilla com o valor obtido por canal confiável no servidor ou pelo administrador. Não aceite uma impressão digital inesperada sem investigação.

Para descobrir no servidor a impressão digital das chaves de host existentes, como `adminlab` com `sudo`:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compare algoritmo e fingerprint exatamente. Se esse arquivo não existir, liste `/etc/ssh/ssh_host_*_key.pub` e use a chave/algoritmo correspondente disponível.

Alternativamente, no campo de host da conexão rápida, a documentação do FileZilla aceita prefixos como `sftp://` para selecionar SFTP [2]. O Gerenciador de Sites é preferível porque deixa explícitos protocolo e porta.

### 5.3 Upload para o document root

Ao conectar, o painel esquerdo mostra arquivos locais e o direito o sistema de arquivos remoto. A conta `deploywp` inicia em sua home, não necessariamente em `/var/www/html`.

1. No painel remoto, informe `/var/www/html` no campo de caminho remoto e confirme. A conta deve conseguir listar e entrar nos diretórios.
2. No painel local, navegue até a pasta que contém o release aprovado. Evite enviar pastas de build, arquivos temporários, `.env`, dumps SQL, backups, chaves privadas ou credenciais.
3. Selecione os arquivos e pastas e use botão direito **Enviar** ou arraste-os para o painel remoto. Observe a fila e o log de mensagens. Ao sobrescrever, escolha deliberadamente substituir, renomear ou cancelar.
4. Confirme no painel remoto que os arquivos aparecem e que a fila termina sem falhas. Um upload concluído não comprova que o conteúdo web está correto; faça as validações abaixo.

**Importante:** Não tente enviar para `/etc`, `/usr`, `/root` ou diretórios de sistema. Não use login de root no FileZilla. Para atualizar uma aplicação, primeiro valide em laboratório; em produção, preserve cópia da versão atual e execute publicação controlada.

## 6. Segurança e integração

### 6.1 Fronteiras de confiança e rede

O fluxo é Windows → rede VirtualBox → `sshd`/TCP 22 → conta `deploywp` → ACL em `/var/www/html` → leitura do Apache. A rede pode ser Bridge, Host-Only ou NAT com encaminhamento explicitamente configurado. O exemplo IP `192.168.10.100` é ilustrativo e não deve ser presumido como endereço da VM. Não exponha a porta SSH diretamente à Internet sem necessidade, controle de origem, hardening, monitoramento e política de atualização.

SFTP usa o serviço SSH, portanto não abra um serviço FTP separado. Firewalld deve autorizar somente SSH na zona ligada à interface pertinente. Em host Windows, regras de firewall local e políticas corporativas também podem bloquear conexões.

### 6.2 Permissões e privilégio mínimo

A ACL permite ao membro `webdeploy` modificar conteúdo servido; isso é um privilégio significativo, mesmo sem sudo. Só atribua `deploywp` a pessoa/automação responsável. Evite `chmod -R 777`, `chown -R apache:apache /var/www/html` e alteração recursiva de proprietário para a conta de upload. O processo Apache não precisa ser dono do código para servi-lo.

Em produção, conceda escrita somente onde estritamente necessária, revise ACLs periodicamente e publique releases versionados via pipeline. WordPress ou aplicações que precisem gravar uploads/cache devem receber escrita apenas nos diretórios dedicados e requerem análise específica, fora do escopo de tornar todo o webroot gravável.

### 6.3 Laboratório versus produção

Em laboratório isolado, senha forte é aceitável para exercício, desde que não seja reutilizada. Em produção, use chave SSH individual protegida, rotação/revogação, cópias de segurança, controle de origem, janela de mudança e revisão do conteúdo antes de publicação. Não exponha Webmin, banco de dados, credenciais ou interfaces administrativas à Internet. Não compartilhe senha, chave privada ou fingerprint não verificada. O FileZilla pode armazenar dados de conexão; aplique política de endpoint, bloqueio de tela e proteção da conta Windows.

## 7. Validações, testes e logs

### 7.1 Conectividade a partir do Windows

No PowerShell do host Windows:

```powershell
Test-NetConnection 192.168.10.100 -Port 22
```

Substitua pelo IP e porta efetivos. `TcpTestSucceeded : True` indica conexão TCP alcançável, não autenticação bem-sucedida. Em NAT com redirecionamento, use o endereço do host e a porta host configurada, por exemplo:

```powershell
Test-NetConnection 127.0.0.1 -Port 2222
```

### 7.2 Testar serviço e autenticação SSH

No servidor, como `adminlab` com `sudo`:

```bash
sudo systemctl is-active sshd
sudo ss -lntp | grep ':22'
sudo sshd -t
```

Esperado: `active`, listener na interface adequada e teste de sintaxe sem erro. Do PowerShell, teste login SFTP/SSH com a mesma conta:

```powershell
sftp -P 22 deploywp@192.168.10.100
```

Para porta alternativa, por exemplo 2222, use `-P 2222`. O prompt `sftp>` confirma autenticação. Saia com `bye`. Não copie um prompt/saída de exemplo como credencial.

### 7.3 Confirmar permissões e conteúdo publicado

No servidor:

```bash
id deploywp
sudo getfacl -p /var/www/html
sudo -u deploywp test -w /var/www/html && echo 'escrita SFTP permitida' || echo 'sem escrita'
```

Depois do upload, substitua `arquivo-de-teste.txt` pelo nome realmente enviado:

```bash
sudo stat /var/www/html/arquivo-de-teste.txt
sudo ls -lZ /var/www/html/arquivo-de-teste.txt
curl -I http://127.0.0.1/arquivo-de-teste.txt
```

O `stat` confirma existência/tamanho; `ls -lZ` mostra modo e contexto SELinux; `curl` deve retornar status HTTP esperado, normalmente 200 para arquivo publicado e permitido. Se o virtual host exigir nome de host, teste-o explicitamente:

```bash
curl -I -H 'Host: wp.exemplo.test' http://127.0.0.1/arquivo-de-teste.txt
```

O placeholder `wp.exemplo.test` precisa resolver no ambiente de teste ou ser informado pelo cabeçalho Host. Não crie registro DNS público para o domínio de exemplo.

### 7.4 Logs e auditoria

Durante uma tentativa de conexão, como `adminlab` com `sudo`:

```bash
sudo journalctl -u sshd --since '15 minutes ago' --no-pager
sudo tail -n 100 /var/log/secure
sudo ausearch -m AVC,USER_AVC -ts recent
```

O journal é a fonte principal da unidade; `/var/log/secure` pode ou não estar presente/conter eventos conforme configuração do sistema. `ausearch` ajuda a localizar negações SELinux, se audit estiver disponível. No FileZilla, leia o **log de mensagens** acima dos painéis e os estados da fila; remova ou proteja os logs se contiverem nomes de usuário, endereços ou dados operacionais sensíveis.

Critério de aprovação: TCP alcançável; chave de host verificada; autenticação da conta não privilegiada; navegação e upload permitidos somente nos diretórios autorizados; arquivo existente com ACL/contexto adequados; Apache consegue servi-lo; sem falhas relevantes em logs.

## 8. Administração, manutenção e recuperação

### 8.1 Operação do serviço

Como `adminlab` com `sudo`:

```bash
sudo systemctl status sshd --no-pager
sudo systemctl restart sshd
sudo systemctl stop sshd
sudo systemctl start sshd
```

Use `restart` somente após alteração que exija reinício; para alterações compatíveis, `reload` reduz impacto. Parar SSH interrompe novas conexões e pode retirar seu acesso remoto; use console VirtualBox ou confirme uma sessão alternativa antes. `enable --now` ativa no boot; consulte `systemctl is-enabled sshd` para confirmar.

### 8.2 Atualizações e revisão de acesso

Atualize AlmaLinux em janela apropriada:

```bash
sudo dnf upgrade --refresh
```

Revise periodicamente contas, associação ao grupo e chaves autorizadas:

```bash
getent group webdeploy
sudo passwd -S deploywp
sudo ls -laZ /home/deploywp/.ssh
sudo cat /home/deploywp/.ssh/authorized_keys
```

A última operação revela chaves públicas, não privadas; limite a leitura do arquivo. Remova contas/chaves revogadas e membros que não devam publicar. Antes de mudar opções do `sshd`, faça cópia do arquivo, `sshd -t` e mantenha console de recuperação.

### 8.3 Backup e restauração

Antes de implantação, crie um backup versionado em volume protegido fora do document root. Exemplo ilustrativo, executado por `adminlab` com sudo; escolha um destino com espaço e proteção apropriada:

```bash
sudo install -d -o root -g root -m 0700 /var/backups/webroot
sudo tar --acls --xattrs -czf "/var/backups/webroot/html-$(date +%F-%H%M%S).tar.gz" -C /var/www html
sudo ls -lh /var/backups/webroot/
```

Mantenha arquivos de backup fora de `/var/www/html` para não os publicar. Em produção, copie-os também para armazenamento independente e criptografado e teste a restauração. Para restaurar um arquivo de backup específico, confira-o primeiro e use uma área temporária:

```bash
sudo tar -tzf /var/backups/webroot/html-AAAA-MM-DD-HHMMSS.tar.gz | head -50
sudo mkdir -p /var/tmp/webroot-restore
sudo tar --acls --xattrs -xzf /var/backups/webroot/html-AAAA-MM-DD-HHMMSS.tar.gz -C /var/tmp/webroot-restore
```

Substitua o nome pelo arquivo real. Revise o conteúdo extraído, faça backup do estado atual e copie os dados aprovados de `/var/tmp/webroot-restore/html` para a raiz web. Depois restaure contextos SELinux e confira ACLs:

```bash
sudo restorecon -RFv /var/www/html
sudo getfacl -p /var/www/html
```

Restauração pode sobrescrever conteúdo. Não execute extração de arquivo não confiável diretamente sobre o webroot.

## 9. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| FileZilla expira ou não conecta à porta 22 | IP incorreto, VM inacessível, zona firewalld sem SSH ou NAT sem encaminhamento | PowerShell `Test-NetConnection IP -Port 22`; servidor `systemctl status sshd`; `firewall-cmd --get-active-zones` | Corrija o IP/modo de rede, habilite `ssh` na zona efetiva ou configure encaminhamento NAT TCP. Não abra portas FTP para resolver SFTP. |
| `Connection refused` | `sshd` parado, porta diferente ou listener não disponível | `sudo systemctl status sshd`; `sudo ss -lntp`; `sudo sshd -T` | Inicie `sshd`, use a porta configurada e confira interfaces/listener. |
| `Permission denied` ao autenticar | Usuário/senha incorretos, chave ausente, chave não autorizada ou permissões inadequadas em `.ssh` | `sudo journalctl -u sshd`; `sudo namei -l /home/deploywp/.ssh/authorized_keys`; revisar método de logon FileZilla | Corrija usuário/método; garanta `.ssh` modo 0700, `authorized_keys` 0600, dono `deploywp`; confirme `PubkeyAuthentication` efetivo. Não habilite root. |
| FileZilla alerta sobre chave de host diferente | VM reinstalada, chave regenerada ou possível interceptação | Compare fingerprint obtida por canal confiável com `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Não aceite automaticamente. Investigue a mudança; remova a chave antiga do cache somente depois de verificar a nova fingerprint. |
| Conecta, mas não lista `/var/www/html` | ACL/permissão de travessia ausente, caminho remoto incorreto ou raiz document root diferente | `httpd -S`; `namei -l /var/www/html`; `getfacl -p /var/www/html` | Confirme caminho, ACL do grupo `webdeploy` e permissões de travessia. Evite `chmod 777` e não torne o usuário root. |
| Upload resulta em `Permission denied` | Conta fora de `webdeploy`, ACL não aplicada, ACL mask restritiva ou destino sem escrita | `id deploywp`; `getfacl -p /var/www/html`; `sudo -u deploywp test -w /var/www/html` | Ajuste associação/ACL de forma deliberada, encerre e reabra sessão para atualizar grupos. Verifique em qual subdiretório ocorre a falha. |
| Upload termina, mas página retorna 403 ou não exibe o arquivo | Modo/contexto SELinux, virtual host, regra Apache ou nome/path incorretos | `ls -lZ`; `matchpathcon -V`; `journalctl -u httpd`; logs Apache em `/var/log/httpd/` | Restaure contexto padrão com `restorecon -RFv /var/www/html`; confirme o DocumentRoot e leia os logs. Não desative SELinux. |
| Login funciona no console `sftp`, mas não no FileZilla | Protocolo selecionado incorretamente, porta/host distintos, chave incompatível ou configuração de logon | Conferir log de mensagens e Gerenciador de Sites | Defina protocolo explicitamente como SFTP, use host/porta corretos e selecione o método de autenticação compatível com a versão do cliente. |
| Transferência fica na fila ou arquivo parcial | Queda de rede, espaço em disco, desconexão ou nome/permissão do arquivo | FileZilla fila/log; `df -h`; `df -i`; `journalctl -u sshd` | Reconecte e reenvie após confirmar espaço e estado do arquivo. Para publicação, faça upload com nome temporário e renomeie após validação, quando a aplicação permitir. |
| SSH remoto deixou de responder após alteração | Erro sintático, serviço parado ou firewall alterado | Console VirtualBox; `sudo sshd -t`; `sudo journalctl -u sshd -b` | Use o console da VM para reverter backup da configuração, validar `sshd -t` e reiniciar/recarregar. Mantenha sessão e acesso de console durante mudanças. |

## 10. Checklist de conclusão

- [x] Distribuição confirmada como AlmaLinux 9; CentOS Linux 7 tratado somente como sistema histórico EOL.
- [x] FileZilla Client instalado da fonte oficial, não FileZilla Server nem pacote de terceiros.
- [x] `sshd` ativo e habilitado no boot; `sshd -t` sem erro.
- [x] Firewall libera SSH somente na zona e rede necessárias; conectividade TCP testada.
- [x] Chave de host verificada por fingerprint confiável.
- [x] Conta `deploywp` dedicada, sem sudo e no grupo `webdeploy` apenas se autorizada.
- [x] Autenticação testada; chaves privadas permanecem somente no host Windows.
- [x] `/var/www/html` confirmado como DocumentRoot antes de aplicar ACL.
- [x] Escrita ao webroot limitada ao grupo de implantação; sem `chmod 777` ou `chown` inseguro.
- [x] SELinux permanece ativo e os rótulos padrão do document root foram validados.
- [x] Upload e download de teste concluídos; fila FileZilla sem falhas.
- [x] Arquivo validado por `stat`, `ls -lZ` e resposta HTTP local apropriada.
- [x] Logs SSH, FileZilla e Apache revisados; sem erros inexplicados.
- [x] Backup fora do webroot disponível e procedimento de restauração conhecido.
- [x] Acesso SSH, Webmin, banco de dados e credenciais não foram expostos desnecessariamente.

## 11. Referências

As versões de FileZilla e dos pacotes AlmaLinux podem mudar. Este capítulo foi elaborado em 2026-12-04; confira as páginas oficiais antes de instalar ou aplicar atualização.

- https://filezilla-project.org/download.php?platform=win64 "Download oficial do FileZilla Client para Windows"
- https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_%28en%29 "Tutorial oficial do FileZilla Client"
- https://wiki.almalinux.org/ "Wiki oficial AlmaLinux"
- https://www.centos.org/cl-vs-cs/ "CentOS Project — comparação e datas de fim de vida"
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index "Red Hat Enterprise Linux 9 — Using SELinux"
- https://wiki.filezilla-project.org/Client_Installation "Documentação do projeto FileZilla — instalação do Client"
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/configuring-openssh-servers_configuring-basic-system-settings "Red Hat Enterprise Linux 9 — configuração de servidores OpenSSH"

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
