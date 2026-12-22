# Capítulo 09 — Instalação de servidor LAMP

**Data de elaboração:** 2026-12-04  
**Plataforma principal:** AlmaLinux 9 x86_64 em Oracle VM VirtualBox  
**VM:** `LAMP-SRV01` · **Administrador:** `adminlab` (sudo) · **Nome DNS de laboratório:** `wp.exemplo.test`

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Escopo, conceitos e arquitetura](#2-escopo-conceitos-e-arquitetura)
3. [Requisitos e planejamento](#3-requisitos-e-planejamento)
4. [Procedimento integrado no AlmaLinux 9](#4-procedimento-integrado-no-almalinux-9)
5. [Segurança e integração](#5-segurança-e-integração)
6. [Validação e testes](#6-validação-e-testes)
7. [Administração, manutenção e recuperação](#7-administração-manutenção-e-recuperação)
8. [Troubleshooting](#8-troubleshooting)
9. [Checklist de conclusão](#9-checklist-de-conclusão)
10. [Alternativa histórica: CentOS Linux 7](#10-alternativa-histórica-centos-linux-7)
11. [Referências](#11-referências)

## 1. Identificação, objetivo e resultado

Este capítulo documenta a instalação operacional de Apache HTTP Server, MariaDB e PHP numa VM AlmaLinux 9. O procedimento cria um VirtualHost por nome para `wp.exemplo.test`, define um DocumentRoot fora do diretório padrão, preserva SELinux e firewalld e cria uma base de dados com utilizador de privilégios mínimos. A execução pressupõe acesso administrativo por console VirtualBox ou SSH como `adminlab`, usuário membro do grupo `wheel` com sudo.

Ao concluir, a VM servirá conteúdo HTTP na porta TCP 80, executará PHP por PHP-FPM e permitirá acesso SQL local pela aplicação sem expor o MariaDB à rede. O exemplo é um laboratório reproduzível; não configura TLS, DNS público, alta disponibilidade nem hardening completo de produção.

> [!IMPORTANT]
> A linha principal é AlmaLinux 9, com `dnf`, `httpd`, `firewalld`, `systemctl` e NetworkManager. CentOS Linux 7 aparece somente na seção histórica e não deve receber uma instalação nova: atingiu EOL em 30-06-2024.[1]

## 2. Escopo, conceitos e arquitetura

LAMP combina Linux, Apache, MariaDB ou MySQL e PHP. O navegador resolve o nome do site e envia HTTP ao Apache. O Apache seleciona o VirtualHost pelo cabeçalho `Host`, mapeia o caminho URL para o DocumentRoot e encaminha scripts PHP ao PHP-FPM por meio da configuração distribuída pelos pacotes do sistema. A aplicação PHP abre conexão local com MariaDB, normalmente via socket Unix ou TCP loopback. O MariaDB não precisa estar acessível por interfaces externas.

Um VirtualHost nomeado permite hospedar mais de um site no mesmo endereço IP. `DocumentRoot` é a raiz dos arquivos publicados. A configuração abaixo cria logs separados por site, arquivos legíveis pelo serviço `apache` e evita permitir que o processo web altere todo o código. A documentação Apache detalha VirtualHosts, arquivos de configuração e testes de sintaxe.[2] [3]

```text
Windows 10/11 (navegador / FileZilla SFTP)
             │ VirtualBox Host-Only ou Bridge
             ▼
VM LAMP-SRV01 · AlmaLinux 9 · 192.168.10.100 (exemplo)
  firewalld: HTTP TCP/80 permitido na zona apropriada
  httpd (Apache) ── PHP-FPM ── socket local ── MariaDB
  /var/www/wp.exemplo.test/public
  logs: /var/log/httpd/wp.exemplo.test-*.log
```

O procedimento usa exclusivamente os repositórios configurados e habilitados no AlmaLinux 9. BaseOS e AppStream vêm habilitados por padrão; versões e nomes de módulos/pacotes variam conforme atualização e espelhamento. Conferir primeiro `dnf module list php`, `dnf list --showduplicates mariadb-server php` e a política de compatibilidade da aplicação. Não habilite repositórios de terceiros sem avaliar suporte, atualização e conflito de pacotes.[4]

## 3. Requisitos e planejamento

### 3.1 Requisitos

- Host Windows 10/11 com Oracle VirtualBox e VM x86_64 inicializada; consultar o manual/download oficial para versão e requisitos atuais, que mudam ao longo do tempo.[5]
- AlmaLinux 9 instalado, atualizado, com acesso à internet para repositórios; hora correta e hostname definido. A distribuição e seus repositórios oficiais documentam a manutenção da plataforma.[6]
- Para laboratório pequeno: 2 vCPU, 2–4 GiB de RAM e 20 GiB de disco dinâmico são um ponto inicial ilustrativo, não requisito oficial; dimensionar conforme carga, banco e retenção de logs/backup.
- Conta `adminlab` com `sudo`; acesso ao console da VM para recuperação caso rede/SSH falhe.
- Endereço da VM definido. Neste capítulo, `192.168.10.100/24` é **ilustrativo** e pressupõe rede `192.168.10.0/24`, gateway `192.168.10.1`; não o atribua se já estiver em uso. Para simples teste local, o Host-Only permite acesso do host ao guest sem publicar o servidor na LAN. Bridge coloca a VM na LAN e exige autorização e controles de rede; NAT isolado geralmente não permite conexões iniciadas do host sem encaminhamento de portas.

| Item | Valor de laboratório | Observação |
|---|---|---|
| Hostname | `LAMP-SRV01` | Nome da VM e do sistema |
| IP ilustrativo | `192.168.10.100/24` | Ajustar à rede VirtualBox existente; evitar duplicidade |
| Nome HTTP | `wp.exemplo.test` | Placeholder, não domínio público |
| HTTP | TCP/80 | Apenas laboratório sem credenciais sensíveis |
| HTTPS | TCP/443 | Necessário para publicação; configurar certificado à parte |
| MariaDB | loopback/socket | Não abrir porta 3306 no firewall para este cenário |
| SSH/SFTP | TCP/22 | Apenas rede administrativa confiável |
| DocumentRoot | `/var/www/wp.exemplo.test/public` | Conteúdo público apenas |
| Logs do site | `/var/log/httpd/wp.exemplo.test-{access,error}.log` | Rotação administrada pelo sistema |

### 3.2 Preparação e identificação

Execute como `adminlab` no terminal da VM. Os comandos `sudo` exigem autenticação administrativa. Confirme versão, hostname, interfaces e repositórios antes de qualquer alteração:

```bash
cat /etc/os-release
hostnamectl
ip -brief address
ip route
sudo dnf repolist --enabled
sudo dnf module list php
sudo dnf list --showduplicates mariadb-server php php-fpm
```

O resultado deve identificar AlmaLinux 9 x86_64, interface/IP esperados e repositórios válidos. Se comandos de consulta indicarem pacote ausente, não substitua silenciosamente por RPM externo; identifique repositório/módulo apropriado na documentação atual.

## 4. Procedimento integrado no AlmaLinux 9

### 4.1 Atualizar o sistema e instalar componentes

Como `adminlab`, atualize metadados e pacotes. Uma atualização de kernel ou bibliotecas críticas pode requerer reinicialização; agende-a em produção. Não use `-y` sem revisar a transação em servidores importantes.

```bash
sudo dnf makecache
sudo dnf upgrade --refresh
sudo dnf install httpd mariadb-server php php-fpm php-cli php-mysqlnd php-json php-mbstring php-xml php-gd php-curl php-zip policycoreutils-python-utils firewalld
```

A linha de instalação pode informar pacote já instalado ou indisponível: confirme quais extensões a aplicação realmente necessita usando `dnf info` e `dnf module list php`. `php-mysqlnd` fornece o driver MySQL/MariaDB usado pelas extensões PHP habituais. Não fixe uma versão upstream incompatível com o PHP mantido no AppStream. Para requisitos de software como WordPress, compare as versões efetivamente disponíveis com a página oficial de requisitos no momento do uso.[7] Requisitos de PHP e atualizações de segurança mudam; consulte também a tabela oficial de versões PHP.[8]

Registre versões instaladas e liste transações para auditoria:

```bash
rpm -q almalinux-release httpd mariadb-server php php-fpm php-mysqlnd
sudo dnf history list
```

### 4.2 Habilitar serviços e confirmar inicialização

Como `adminlab`, habilite e inicie o firewall, Apache, PHP-FPM e MariaDB. `enable --now` habilita início no boot e tenta iniciar imediatamente; consulte o estado de cada serviço.

```bash
sudo systemctl enable --now firewalld
sudo systemctl enable --now mariadb
sudo systemctl enable --now php-fpm
sudo systemctl enable --now httpd
systemctl is-active firewalld mariadb php-fpm httpd
systemctl is-enabled firewalld mariadb php-fpm httpd
```

O resultado esperado é `active` e `enabled` para os quatro serviços. Se a política local não permitir iniciar firewalld remotamente sem planejamento, faça a mudança pelo console da VM para evitar perda de acesso.

### 4.3 Definir o hostname (opcional se já estiver correto)

Como `adminlab`, o comando abaixo define o nome local pretendido. Ele não cria DNS. A alteração é persistente; reabra sessões ou reinicie se alguma aplicação mantiver hostname em cache.

```bash
sudo hostnamectl set-hostname LAMP-SRV01
hostnamectl --static
```

Resultado esperado: `LAMP-SRV01`. Configure endereço IP persistente com NetworkManager conforme o capítulo de rede do projeto; não invente gateway ou perfil. Consulte o estado dos perfis antes de alterá-los:

```bash
nmcli connection show --active
nmcli device status
```

### 4.4 Criar diretórios, proprietário e permissões

Neste modelo, administrador e processo web têm leitura; arquivos enviados pela aplicação não devem ser confundidos com código. O comando cria raiz e log; `apache` é o usuário/grupo habitual do serviço no pacote RHEL, confira com `httpd -t -D DUMP_RUN_CFG` ou `ps`. Como `adminlab`, execute:

```bash
sudo install -d -o root -g apache -m 0750 /var/www/wp.exemplo.test
sudo install -d -o root -g apache -m 0750 /var/www/wp.exemplo.test/public
sudo install -d -o root -g apache -m 0750 /var/log/httpd
printf '%s\n' '<!doctype html><html lang="pt-BR"><meta charset="utf-8"><title>LAMP-SRV01</title><h1>Apache operacional</h1>' | sudo tee /var/www/wp.exemplo.test/public/index.html >/dev/null
sudo chown root:apache /var/www/wp.exemplo.test/public/index.html
sudo chmod 0640 /var/www/wp.exemplo.test/public/index.html
```

Para desenvolver, edite arquivos como administrador ou use um grupo de deploy controlado. Não aplique `chmod -R 777` nem torne todo o código gravável por Apache. Uma aplicação que precise gravar uploads deve ter diretório específico, segregado e com permissões/contexto SELinux limitados.

### 4.5 Criar VirtualHost completo

O pacote inclui configuração principal em `/etc/httpd/conf/httpd.conf` e carrega arquivos adicionais de `/etc/httpd/conf.d/`. Crie `/etc/httpd/conf.d/wp.exemplo.test.conf` com o conteúdo integral abaixo. O `ServerName` é o placeholder do laboratório. `AllowOverride None` mantém configuração centralizada; aplicações que dependam de `.htaccess`/`mod_rewrite` exigirão uma decisão explícita e ajuste do bloco `Directory`.

Como `adminlab`:

```bash
sudo tee /etc/httpd/conf.d/wp.exemplo.test.conf >/dev/null <<'EOF'
<VirtualHost *:80>
    ServerName wp.exemplo.test
    DocumentRoot "/var/www/wp.exemplo.test/public"

    <Directory "/var/www/wp.exemplo.test/public">
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.php index.html
    ErrorLog "/var/log/httpd/wp.exemplo.test-error.log"
    CustomLog "/var/log/httpd/wp.exemplo.test-access.log" combined
</VirtualHost>
EOF
sudo apachectl configtest
sudo apachectl -S
sudo systemctl reload httpd
```

`Syntax OK` confirma sintaxe; `apachectl -S` deve mostrar o VirtualHost para `wp.exemplo.test`. Só recarregue após validação. Não substitua `/etc/httpd/conf/httpd.conf` inteiro; o arquivo distribuído pelo pacote inclui definições essenciais.[2] [3]

### 4.6 Contexto SELinux para DocumentRoot personalizado

Mantenha SELinux em enforcing. Conteúdo fora do DocumentRoot padrão pode não ter contexto de leitura web apropriado apenas por permissões Unix. Registre contexto persistente `httpd_sys_content_t` e aplique-o à árvore; esse tipo permite servir conteúdo, não concede gravação ao Apache. Com `policycoreutils-python-utils` instalado:

```bash
getenforce
sudo semanage fcontext -a -t httpd_sys_content_t '/var/www/wp\.exemplo\.test(/.*)?'
sudo restorecon -Rv /var/www/wp.exemplo.test
ls -Zd /var/www/wp.exemplo.test /var/www/wp.exemplo.test/public
```

Resultado esperado: `Enforcing` e rótulo apropriado `httpd_sys_content_t`. Se a regra já existir, use `semanage fcontext -m` em vez de `-a`. Para conteúdo dinâmico gravável, estabeleça diretório dedicado e tipo SELinux correto seguindo documentação RHEL; nunca desligue SELinux como correção genérica.[9]

### 4.7 Firewall para HTTP

Permita HTTP somente na zona ligada à interface da VM e à rede esperada. Primeiro identifique a zona ativa e suas interfaces:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --get-default-zone
sudo firewall-cmd --zone=public --list-all
```

O exemplo presume que a conexão da VM pertence a `public`. Se a saída apontar outra zona, substitua `public` pela zona real. Como `adminlab`, abra somente o serviço HTTP e persista a regra; a configuração de firewalld diferencia regras runtime e permanentes.[10]

```bash
sudo firewall-cmd --zone=public --add-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --query-service=http
```

A resposta deve ser `yes`. **Não** habilite o serviço `mysql`/porta 3306, Webmin (10000) ou FTP neste procedimento. SSH deve ser liberado apenas conforme a necessidade e política da rede de administração.

### 4.8 Configurar MariaDB com privilégio mínimo

MariaDB é o servidor SQL instalado a partir dos repositórios do AlmaLinux; sua versão exata depende do AppStream/repo ativo. Confirme-a antes de avaliar compatibilidade:

```bash
mariadb --version
sudo mariadb -e 'SELECT VERSION(), @@bind_address, @@port;'
```

Execute o assistente oficial de instalação segura e responda às perguntas. A autenticação root pode usar socket Unix no pacote; por isso, não suponha uma senha vazia nem habilite login root remoto. Remova usuários anônimos, acesso root remoto e base `test` quando o assistente oferecer essas opções.[11]

```bash
sudo mariadb-secure-installation
```

Se o nome executável não existir, confira `rpm -ql mariadb-server | grep secure` e a documentação da versão instalada; algumas distribuições oferecem alias `mysql_secure_installation`. Não passe credenciais na linha de comando.

Crie banco e conta da aplicação. Escolha uma senha forte exclusiva, substituindo `SUBSTITUA_POR_SEGREDO_FORTE` **antes** de executar; é um marcador, não credencial. Evite colocar senha real no histórico, repositório de código ou documento. Nesta configuração, a conta só autentica localmente por `'localhost'` e recebe direitos no banco específico.

```bash
sudo mariadb
```

No prompt SQL, execute (substitua o marcador por segredo seguro; comandos SQL completos):

```sql
CREATE DATABASE lamp_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'lamp_app'@'localhost' IDENTIFIED BY 'SUBSTITUA_POR_SEGREDO_FORTE';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP
ON lamp_app.* TO 'lamp_app'@'localhost';
SHOW GRANTS FOR 'lamp_app'@'localhost';
EXIT;
```

Os privilégios cobrem operações comuns de instalação e manutenção da aplicação, mas aplicações distintas podem necessitar direitos diferentes. Remova `DROP` ou reduza direitos para produção quando o ciclo de atualização permitir. Não conceda `ALL ON *.*`, `GRANT OPTION` nem acesso remoto sem requisito arquitetural explícito.

Valide login interativo e consulta. Ao ser solicitada, digite a mesma senha escolhida, sem incluí-la no comando:

```bash
mariadb -u lamp_app -p lamp_app -e 'SELECT DATABASE(), CURRENT_USER();'
```

A saída deve indicar `lamp_app` como banco e usuário autenticado. Testar socket local evita expor SQL à rede. O bind de rede fica no padrão do pacote; inspecione antes de editar qualquer arquivo. Arquivos de configuração MariaDB no RHEL podem variar por pacote; examine `sudo mariadb --help --verbose | grep -A1 'Default options'` e `/etc/my.cnf`/`/etc/my.cnf.d/`. Não copie configurações de MySQL ou de Debian sem confirmar aplicabilidade.

### 4.9 Integrar PHP ao Apache por PHP-FPM

No AlmaLinux 9, a forma de integração e os pacotes exatos dependem do stream habilitado. Este procedimento instala `php-fpm` e deixa o Apache usar a configuração de integração fornecida pelo RPM quando presente; não pressupõe `mod_php`. Verifique configuração carregada e unidades antes de alterações:

```bash
php --version
php --ini
php -m
sudo httpd -M | grep -E 'proxy|fcgi|php'
sudo grep -R -nE 'php-fpm|proxy:fcgi|SetHandler' /etc/httpd/conf.d
sudo systemctl status php-fpm
```

Os pacotes RHEL normalmente configuram o encaminhamento Apache/PHP-FPM em arquivo incluído de `/etc/httpd/conf.d/`. Confirme que existe handler PHP e que `php-fpm` está ativo. Se pacote/repo atual não fornecer integração automática, não improvise um handler incompatível: consulte a documentação do stream/distribuição e ajuste a configuração validada para a versão instalada. Use `php-fpm -tt` (teste da configuração FPM) antes de reiniciar quando houver mudança.

Ajuste limites em um arquivo drop-in, sem substituir o `php.ini` completo. `/etc/php.d/99-lamp-limits.ini` é carregado conforme a configuração PHP reportada por `php --ini`; em alguns builds pode ser outro diretório, use o caminho efetivo mostrado pela consulta. Valores moderados para laboratório:

```bash
sudo tee /etc/php.d/99-lamp-limits.ini >/dev/null <<'EOF'
expose_php = Off
memory_limit = 256M
upload_max_filesize = 32M
post_max_size = 34M
max_execution_time = 60
max_input_time = 60
EOF
```

`post_max_size` precisa ser maior que `upload_max_filesize` para acomodar os dados multipart; valores devem refletir a RAM e as necessidades reais. Diretivas `memory_limit`, `upload_max_filesize` e `post_max_size` são documentadas no manual PHP.[12] Em produção, prefira limites mais baixos quando possível. Reinicie os serviços após alteração e confira os valores efetivos pelo processo web no teste abaixo:

```bash
sudo php-fpm -tt
sudo systemctl restart php-fpm
sudo systemctl restart httpd
```

O PHP CLI e PHP-FPM podem carregar arquivos ou valores distintos; uma consulta `php -i` confirma CLI, não necessariamente a configuração da requisição HTTP.

### 4.10 Resolver o nome para teste no Windows

`wp.exemplo.test` é placeholder e não deve ser tratado como domínio público. Para acessar do próprio Windows, identifique o IP realmente configurado na VM e edite como administrador o arquivo `C:\Windows\System32\drivers\etc\hosts`, acrescentando uma linha, substituindo IP se necessário:

```text
192.168.10.100 wp.exemplo.test
```

Alternativamente, teste com `curl --resolve` no host, se o curl estiver instalado. Não publique uma entrada hosts como substituto de DNS em produção. Se usar NAT, configure encaminhamento de porta no VirtualBox conforme o projeto; Host-Only ou Bridge costuma simplificar o acesso direto do host, cada qual com implicações de isolamento diferentes.

## 5. Segurança e integração

- Atualize AlmaLinux e os componentes regularmente; planeje reboot e valide aplicações após atualizações. Use repositórios confiáveis e confira assinatura/metadados fornecidos pelo gerenciador de pacotes.
- Mantenha SELinux enforcing e firewalld ativo. Abra apenas portas necessárias: 80 para HTTP de laboratório, 443 após configurar TLS, 22 somente em rede administrativa. Não exponha 3306, Webmin/10000 ou interfaces administrativas à Internet.
- HTTP não cifra tráfego. Não transmita credenciais ou sessões reais pelo domínio de laboratório em HTTP. Em produção, use HTTPS com certificado válido, redirecionamento e renovação monitorada; verifique a documentação oficial da autoridade certificadora escolhida.
- Use SFTP sobre SSH para transferência; não instale FTP sem necessidade. A conta `adminlab` e credenciais de banco não devem ser compartilhadas. Prefira chaves SSH protegidas e controle de origem da conexão.
- MariaDB deve permanecer local neste desenho. Não habilite login root remoto. Guarde segredos fora do DocumentRoot, controle permissões e faça rotação quando houver exposição.
- Propriedade dos arquivos publicados deve favorecer deploy controlado (root/admin), com leitura pelo grupo web. Só diretórios de dados que precisem receber uploads devem ser graváveis pelo serviço, com regras SELinux restritas.
- Apache e PHP devem ser mantidos nos streams suportados. Desabilite diretórios de listagem e não exponha `phpinfo()` ou arquivos de diagnóstico em produção. Não publique backups SQL sob o DocumentRoot.
- Snapshot de VM não substitui backup testado do banco nem cópia externa. Proteja backup em repouso, limite leitura e retenha cópia fora do host.

A disponibilidade de PHP, extensões e versões MariaDB varia por AlmaLinux 9, stream e estado dos repositórios. Um pacote que instala com sucesso não implica que seja versão recomendada por qualquer aplicação. Exemplo: WordPress recomenda PHP 8.3+ e MariaDB 10.11+ ou MySQL 8.4+ conforme sua página consultada; confirme as versões efetivamente ofertadas por AlmaLinux e a compatibilidade, sem elevar versão via repositório aleatório.[7] Se houver diferença, escolha conscientemente uma plataforma/stack suportada e documente o suporte antes de produção.

## 6. Validação e testes

### 6.1 Apache e HTTP

Na VM, como `adminlab`:

```bash
sudo apachectl configtest
sudo apachectl -S
sudo systemctl --no-pager --full status httpd
curl -i -H 'Host: wp.exemplo.test' http://127.0.0.1/
ss -ltnp | grep -E ':(80|443)\b'
```

Resultado esperado: sintaxe `Syntax OK`, VirtualHost listado, serviço ativo, resposta HTTP `200` com `Apache operacional` e listener TCP/80. Uma resposta default em vez da página indica correspondência de VirtualHost ou configuração carregada incorretamente.

### 6.2 PHP sob o servidor web

Crie um teste temporário que não revele configuração sensível. Como `adminlab`:

```bash
sudo tee /var/www/wp.exemplo.test/public/health.php >/dev/null <<'EOF'
<?php
header('Content-Type: text/plain; charset=utf-8');
echo "PHP_OK ", PHP_VERSION, "\n";
echo "pdo_mysql=", extension_loaded('pdo_mysql') ? 'sim' : 'nao', "\n";
echo "mysqli=", extension_loaded('mysqli') ? 'sim' : 'nao', "\n";
echo "memory_limit=", ini_get('memory_limit'), "\n";
echo "upload_max_filesize=", ini_get('upload_max_filesize'), "\n";
EOF
sudo chown root:apache /var/www/wp.exemplo.test/public/health.php
sudo chmod 0640 /var/www/wp.exemplo.test/public/health.php
curl -i -H 'Host: wp.exemplo.test' http://127.0.0.1/health.php
```

A resposta deve conter `PHP_OK`, versão PHP e extensões esperadas. Se o navegador baixar/mostrar código PHP, suspenda o acesso ao site e corrija integração; não deixe código-fonte exposto. Após validação, remova imediatamente o arquivo:

```bash
sudo rm -f /var/www/wp.exemplo.test/public/health.php
```

### 6.3 SQL e comunicação aplicação/banco

Como `adminlab`, teste versão, tabela e privilégio. A solicitação interativa de senha é preferível a `-pSENHA` (que pode revelar segredo em histórico/processos):

```bash
mariadb -u lamp_app -p lamp_app
```

No prompt SQL, crie e leia uma tabela de teste, depois remova-a:

```sql
CREATE TABLE validacao (id INT PRIMARY KEY, mensagem VARCHAR(40) NOT NULL);
INSERT INTO validacao VALUES (1, 'SQL_OK');
SELECT id, mensagem FROM validacao;
DROP TABLE validacao;
EXIT;
```

Resultado esperado: consulta retorna `SQL_OK`; criação e remoção funcionam segundo os grants. Confirme que MariaDB não escuta em interface externa:

```bash
sudo ss -ltnp | grep ':3306' || true
sudo mariadb -e 'SHOW VARIABLES LIKE "bind_address";'
```

Se o servidor usar socket local sem listener TCP, é compatível com este desenho. Não altere bind address para `0.0.0.0` para resolver indiscriminadamente um problema de conexão.

### 6.4 Acesso a partir do host e logs

No Windows, após configurar `hosts`, abra `http://wp.exemplo.test/`. O resultado esperado é a página de teste. Pode-se usar PowerShell:

```powershell
Test-NetConnection 192.168.10.100 -Port 80
```

Esperado: `TcpTestSucceeded : True`, se IP e rede estiverem corretos. Para testar porta/firewall dentro da VM:

```bash
sudo firewall-cmd --zone=public --list-services
sudo journalctl -u httpd -u php-fpm -u mariadb --since '30 minutes ago' --no-pager
sudo tail -n 50 /var/log/httpd/wp.exemplo.test-access.log
sudo tail -n 50 /var/log/httpd/wp.exemplo.test-error.log
sudo tail -n 50 /var/log/httpd/error_log
```

A aprovação requer: página correta no host e localmente; PHP executado (não servido como texto); consulta SQL com usuário restrito; firewall persistente na zona correta; nenhum erro relevante nos logs. Em caso de falha SELinux, examine `sudo ausearch -m AVC -ts recent` se `audit`/`ausearch` estiver disponível; consulte eventos antes de propor regra.

## 7. Administração, manutenção e recuperação

### 7.1 Operação de serviços

Como `adminlab`, o uso de `systemctl` requer sudo para alterar estado. Apache pode receber reload após configuração testada; reinicie PHP-FPM ao modificar seus arquivos ou ini. MariaDB deve ser reiniciado apenas quando necessário e após backup/planejamento.

```bash
sudo systemctl status httpd php-fpm mariadb firewalld
sudo systemctl reload httpd
sudo systemctl restart php-fpm
sudo systemctl restart mariadb
sudo systemctl stop httpd
sudo systemctl start httpd
```

`stop` interrompe o serviço e pode indisponibilizar o site. `systemctl enable --now` habilita início automático e inicia de imediato; `disable --now` é apropriado apenas se houver plano para removê-lo.

### 7.2 Backup lógico e restauração MariaDB

O backup abaixo salva apenas o banco `lamp_app` e rotinas/eventos se existirem. `mariadb-dump` é utilitário oficial para exportar SQL; parâmetros suportados dependem da versão instalada.[13] Arquivo temporário com modo restrito; operação executada como `adminlab` com privilégio de leitura no banco. A conta da aplicação não tem `LOCK TABLES` nem privilégios de administração; para consistência transacional, `--single-transaction` funciona com tabelas transacionais como InnoDB. Planeje backup consistente e valide restauração, especialmente para outros mecanismos/tabelas.

```bash
sudo install -d -o adminlab -g adminlab -m 0700 /var/backups/lamp
umask 077
mariadb-dump -u lamp_app -p --single-transaction --routines --events lamp_app > "$HOME/lamp_app-$(date +%F).sql"
sudo install -o adminlab -g adminlab -m 0600 "$HOME/lamp_app-$(date +%F).sql" "/var/backups/lamp/lamp_app-$(date +%F).sql"
sha256sum "/var/backups/lamp/lamp_app-$(date +%F).sql"
```

Se a conta da aplicação não tem permissão suficiente para exportar rotinas/eventos, use uma conta de backup local, separada e com privilégios mínimos necessários, em vez de promover o usuário da aplicação. Não automatize senha em linha de comando. O backup deve ser copiado para armazenamento protegido fora da VM; o arquivo SQL contém dados potencialmente sensíveis.

Para restaurar, escolha dump e banco-alvo conscientemente. A importação pode criar ou substituir objetos homônimos, mas não apaga objetos exclusivos do destino. Faça cópia de segurança do estado atual antes e use ambiente isolado para teste. O usuário `lamp_app` possui privilégios apenas em `lamp_app`; para testar a recuperação sem tocar nos dados de produção, um DBA cria uma base temporária e concede direitos nela.[13]

```bash
sudo mariadb
```

```sql
CREATE DATABASE lamp_app_restore CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP
ON lamp_app_restore.* TO 'lamp_app'@'localhost';
EXIT;
```

Com a base temporária criada e autorização confirmada, importe o arquivo real, substituindo `AAAA-MM-DD` pela data existente:

```bash
mariadb -u lamp_app -p lamp_app_restore < /var/backups/lamp/lamp_app-AAAA-MM-DD.sql
mariadb -u lamp_app -p lamp_app_restore -e 'SHOW TABLES;'
```

Remova os grants/banco temporário após validação, se não forem necessários. Guarde as permissões/contas de produção à parte: dump de dados não substitui backup de configuração, código, chaves/certificados ou privilégios. Faça teste de recuperação periódico em instância isolada.

### 7.3 Logs, rotação e atualizações

- Apache: `/var/log/httpd/`; os logs específicos do VirtualHost são os dois arquivos configurados. O sistema pode aplicar `logrotate`; verifique `/etc/logrotate.d/httpd` antes de mudar política.
- Serviços: `journalctl -u httpd`, `journalctl -u php-fpm`, `journalctl -u mariadb`; eventos SELinux podem estar no audit log.
- MariaDB: destino do log depende da configuração RPM; consulte `SHOW VARIABLES LIKE 'log_error';` e unidade/systemd. Não assuma caminho fixo de outra distribuição.
- Atualização: revise a transação, aplique atualização suportada, valide `httpd -t`, serviços e aplicação. Agende reinicialização se kernel/bibliotecas exigirem.

```bash
sudo dnf check-update
sudo dnf upgrade --refresh
sudo apachectl configtest
sudo systemctl --failed
sudo journalctl -p warning --since today --no-pager
```

### 7.4 Remoção ou reversão de configuração do site

Para reverter somente o VirtualHost: salve configuração e conteúdo antes; retire o arquivo de configuração, teste e recarregue. Não apague DocumentRoot nem banco sem confirmar backup e autorização.

```bash
sudo cp -a /etc/httpd/conf.d/wp.exemplo.test.conf /root/wp.exemplo.test.conf.$(date +%F).bak
sudo mv /etc/httpd/conf.d/wp.exemplo.test.conf /etc/httpd/conf.d/wp.exemplo.test.conf.disabled
sudo apachectl configtest
sudo systemctl reload httpd
```

## 8. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Host recebe timeout na porta 80 | Zona firewalld errada, interface isolada ou rede VirtualBox | `firewall-cmd --get-active-zones`; `ip -brief address`; PowerShell `Test-NetConnection IP -Port 80` | Abrir serviço HTTP na zona efetiva, verificar Host-Only/Bridge/NAT e rota; não desativar firewall |
| Apache inicia com erro de sintaxe | Erro no arquivo do VirtualHost, diretiva malformada ou arquivo incluído conflitante | `sudo apachectl configtest`; `sudo journalctl -u httpd -b --no-pager` | Corrigir `/etc/httpd/conf.d/wp.exemplo.test.conf`, validar novamente e só então reiniciar/recarregar |
| Apache exibe página padrão em vez do site | `Host` não corresponde ao `ServerName`, VirtualHost não carregado ou DNS/hosts incorreto | `sudo apachectl -S`; `curl -H 'Host: wp.exemplo.test' http://127.0.0.1/` | Corrigir `ServerName`, confirmar arquivo `.conf` e resolver o nome no host; recarregar após `configtest` |
| HTTP 403 apesar de permissões aparentemente corretas | ACL/permissão de diretório, contexto SELinux ou `Require` incorreto | `namei -l /var/www/wp.exemplo.test/public/index.html`; `ls -Z`; `ausearch -m AVC -ts recent` | Corrigir travessia/permissões mínimas, aplicar `semanage fcontext` e `restorecon`; não desabilitar SELinux |
| PHP aparece como texto ou é baixado | Integração PHP-FPM/handler ausente ou PHP não instalado | `php --version`; `httpd -M`; `grep -R -nE 'php-fpm|proxy:fcgi|SetHandler' /etc/httpd/conf.d`; logs | Instalar/validar integração do pacote compatível, reiniciar php-fpm e httpd; retirar imediatamente scripts de teste se houver exposição |
| PHP retorna erro de conexão SQL | Driver não instalado, nome/socket incorreto, usuário/senha ou grant insuficiente | `php -m`; `mariadb -u lamp_app -p lamp_app -e 'SELECT 1'`; log do Apache | Instalar extensão disponível apropriada (`php-mysqlnd`), conferir credenciais e grant para `'localhost'`; não habilitar root remoto |
| `mariadb-secure-installation` não encontrado | Nome de utilitário varia ou pacote ausente | `rpm -ql mariadb-server | grep -E 'secure|mysql_secure'`; `dnf provides '*/mariadb-secure-installation'` | Confirmar pacote/repos e utilizar executável documentado para a versão instalada; não baixar script avulso |
| `dnf` informa extensão/pacote PHP indisponível | Stream habilitado ou AppStream/repositório diferente | `dnf module list php`; `dnf repolist --enabled`; `dnf info php-*` | Escolher módulos e extensões disponíveis no AlmaLinux 9, conferir versão e compatibilidade oficial; não misturar EL7 ou Ubuntu |
| MariaDB não inicia após alteração | Opção inválida, permissões ou arquivo incluído conflitante | `sudo systemctl status mariadb`; `sudo journalctl -u mariadb -b`; `mariadb --help --verbose` | Reverter última alteração em `/etc/my.cnf*`, testar configuração segundo versão do servidor e reiniciar após corrigir |
| Dump falha por acesso negado ou dump incompleto | Conta de aplicação sem privilégio de exportar rotinas/eventos ou objeto não coberto | Mensagem de erro do `mariadb-dump`; `SHOW GRANTS` | Criar conta de backup restrita com privilégios necessários; testar dump e restauração, não conceder privilégio global indiscriminadamente |
| Nome `wp.exemplo.test` não resolve no Windows | Arquivo hosts ausente/erro de IP ou cache DNS | `ping wp.exemplo.test`; `Resolve-DnsName wp.exemplo.test`; comparar IP do guest | Corrigir hosts com IP atual e executar `ipconfig /flushdns`; confirmar conectividade da rede VirtualBox |

## 9. Checklist de conclusão

- [x] `cat /etc/os-release` confirma AlmaLinux 9 x86_64; nenhum comando EL7/Debian foi aplicado.
- [x] VM `LAMP-SRV01` tem IP exclusivo e rede VirtualBox acessível ao host apenas conforme a necessidade.
- [x] Atualizações foram aplicadas e versões/repositórios registrados.
- [x] `httpd`, `php-fpm`, `mariadb` e `firewalld` estão ativos e habilitados.
- [x] VirtualHost `wp.exemplo.test` passa `apachectl configtest` e aparece em `apachectl -S`.
- [x] DocumentRoot `/var/www/wp.exemplo.test/public` possui proprietário/permissões mínimas e contexto SELinux apropriado.
- [x] HTTP responde local e do host; firewalld permite somente a zona/serviço planejados.
- [x] PHP é executado pelo Apache; arquivo de saúde temporário foi removido.
- [x] MariaDB tem usuário local de aplicação e grants limitados ao banco `lamp_app`; porta 3306 não está exposta à LAN.
- [x] Backup SQL protegido foi gerado, checksum registrado, cópia externa feita e restauração testada em ambiente controlado.
- [x] Logs de serviço e VirtualHost foram verificados; alertas não explicados foram tratados.
- [x] Não há credenciais reais no capítulo, scripts públicos, histórico de shell ou arquivos acessíveis via HTTP.
- [x] Para produção, foi planejado HTTPS, monitoramento, política de atualização e recuperação testada.

## 10. Alternativa histórica: CentOS Linux 7

CentOS Linux 7 encerrou suporte em 30-06-2024; não recebe atualizações regulares de segurança e não é base aceitável para novo serviço exposto.[1] Esta subseção é exclusivamente histórica, para reconhecer comandos em instalações antigas ou planejar migração. **Não combine os procedimentos seguintes com AlmaLinux 9 e não use CentOS 7 para reproduzir o laboratório novo.** CentOS 7 usava `yum`, versões de pacotes/streams e políticas SELinux/firewalld próprias da geração; repositórios podem ter sido movidos para vault e não devem ser tratados como fonte suportada.

Em sistema CentOS 7 legado, registrar inventário e rede sem instalar novos pacotes:

```bash
cat /etc/centos-release
uname -m
sudo yum history list
sudo systemctl status httpd mariadb firewalld
```

Não execute `yum update` de arquivo-repositório antigo esperando recuperar suporte. Não habilite EPEL/RPM externos ou altere URLs de mirror às cegas. Planeje migração para AlmaLinux 9 (ou outra plataforma mantida), incluindo inventário de aplicações, exportação SQL, cópia de conteúdo/configuração, teste de compatibilidade e janela de corte. O método de migração deve ser escolhido e verificado na documentação oficial vigente da distribuição; backup completo e rollback testado são pré-requisitos. Para novos comandos, caminhos e versões deste capítulo, use exclusivamente as seções AlmaLinux 9.

## 11. Referências

Versões e requisitos de componentes mudam após a data de elaboração. Antes de aplicar em produção, confirme suporte, advisories e disponibilidade atual nas páginas oficiais. As páginas WordPress e PHP consultadas em 2026-12-04 indicam requisitos/branches sujeitos a mudança; a versão instalada no AppStream precisa ser comparada com a versão recomendada pela aplicação.

- https://www.centos.org/centos-linux/ "CentOS Linux — datas de fim de vida"
- https://httpd.apache.org/docs/2.4/vhosts/ "Apache HTTP Server 2.4 — Virtual Hosts"
- https://httpd.apache.org/docs/2.4/configuring.html "Apache HTTP Server 2.4 — arquivos de configuração"
- https://wiki.almalinux.org/repos/AlmaLinux.html "AlmaLinux — repositórios oficiais"
- https://www.virtualbox.org/wiki/Downloads "Oracle VirtualBox — downloads oficiais e versões"
- https://wiki.almalinux.org/ "AlmaLinux Wiki — documentação oficial"
- https://wordpress.org/about/requirements/ "WordPress.org — requisitos de hospedagem"
- https://www.php.net/supported-versions.php "PHP — versões suportadas"
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/ "Red Hat Enterprise Linux 9 — usando SELinux"
- https://firewalld.org/documentation/ "firewalld — documentação oficial"
- https://mariadb.com/docs/server/clients-and-utilities/deployment-tools/mariadb-secure-installation "MariaDB — mariadb-secure-installation"
- https://www.php.net/manual/en/ini.core.php "PHP Manual — diretivas php.ini centrais"
- https://mariadb.com/docs/server/clients-and-utilities/backup-restore-and-import-clients/mariadb-dump "MariaDB — mariadb-dump, backup e restauração"
- https://mariadb.com/docs/server/mariadb-quickstart-guides/mariadb-backup-guide "MariaDB — guia de backup lógico"
- https://www.virtualbox.org/manual/ "Oracle VirtualBox — User Manual"
- https://webmin.com/docs/ "Webmin — documentação oficial"
- https://filezilla-project.org/ "FileZilla — site oficial"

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
