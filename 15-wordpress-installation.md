# Capítulo 15 — Instalação segura do WordPress sobre LAMP

**Data de elaboração:** 2026-12-04  
**Plataforma:** Oracle VM VirtualBox em hospedeiro Windows 10/11; VM `LAMP-SRV01`, arquitetura x86_64; AlmaLinux 9; Apache HTTP Server, MariaDB e PHP.  
**Escopo:** implantação do WordPress em uma instalação LAMP existente ou criada conforme este capítulo. Não cobre instalar o VirtualBox nem configurar todos os serviços de administração da VM.

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos e arquitetura](#2-conceitos-e-arquitetura)
3. [Requisitos e compatibilidade](#3-requisitos-e-compatibilidade)
4. [Planejamento do ambiente](#4-planejamento-do-ambiente)
5. [Procedimento operacional](#5-procedimento-operacional)
6. [Segurança e hardening](#6-segurança-e-hardening)
7. [Integração e validação](#7-integração-e-validação)
8. [Administração, atualização, backup e restauração](#8-administração-atualização-backup-e-restauração)
9. [Logs e troubleshooting](#9-logs-e-troubleshooting)
10. [Checklist de conclusão](#10-checklist-de-conclusão)
11. [Referências](#11-referências)

## 1. Identificação, objetivo e resultado

Este capítulo descreve a preparação do servidor, verificação dos requisitos oficiais vigentes do WordPress, configuração de Apache/PHP/MariaDB, criação de banco e conta dedicados, aquisição e verificação do pacote, configuração de permissões e SELinux, VirtualHost, HTTPS condicional, instalação pelo navegador, proteção, atualização, cópia de segurança e recuperação.

Ao final, `LAMP-SRV01` servirá WordPress pelo Apache com PHP ativo, conexão local ao MariaDB e um banco isolado. O site será acessível pelo nome `wp.exemplo.test` no laboratório ou por um domínio público com DNS válido e TLS em produção.

> [!WARNING]
> Os comandos são para AlmaLinux 9, não CentOS Linux 7. Use uma conta administrativa sudo chamada `adminlab`. Não cole segredos reais em terminal compartilhado, histórico, tickets ou documentação. O WordPress, o banco e as interfaces de administração não devem ser expostos à Internet sem controles apropriados.

## 2. Conceitos e arquitetura

WordPress é uma aplicação PHP que armazena conteúdo, usuários e configurações em MySQL/MariaDB. O navegador solicita páginas ao Apache por HTTP/HTTPS; o Apache entrega arquivos estáticos e encaminha scripts PHP ao PHP-FPM; PHP consulta MariaDB por socket local; o HTML resultante retorna ao cliente. O Apache identifica o site pelo cabeçalho `Host` e pelo `ServerName` do VirtualHost. [1] [2]

```mermaid
flowchart LR
  C[Windows 10/11: navegador] -->|HTTP 80 / HTTPS 443| A[VirtualBox: LAMP-SRV01 AlmaLinux 9]
  A --> H[Apache httpd]
  H --> F[PHP-FPM]
  F -->|socket local| D[(MariaDB: 3306 local)]
  H --> W[/srv/www/wp.exemplo.test/public/]
  S[adminlab por SSH/SFTP] -->|22; restrito| A
```

Apache, PHP-FPM e MariaDB são serviços separados. O banco não precisa aceitar conexão de rede para uma instalação monolítica na mesma VM. SELinux aplica controle obrigatório adicional ao acesso a arquivos; não o desative para corrigir permissões. [3]

## 3. Requisitos e compatibilidade

### 3.1 Requisitos oficiais consultados

Na data de redação, a página oficial do WordPress recomenda **PHP 8.3 ou superior**, **MariaDB 10.11 ou superior** ou **MySQL 8.4 ou superior**, e HTTPS. Recomenda Apache ou Nginx com `mod_rewrite`; versões anteriores ainda podem executar o WordPress, mas o próprio projeto alerta que versões legadas fora de suporte expõem o site a vulnerabilidades. [1] As branches atualmente suportadas do PHP incluem 8.2 a 8.6, com datas de fim distintas; consulte a tabela oficial antes de selecionar uma branch. [4]

AlmaLinux 9 é a linha adotada aqui e permanece em suporte de segurança até 31 de maio de 2032, conforme o cronograma publicado pelo projeto; use sempre a última minor suportada e aplique atualizações. [5] A disponibilidade exata de módulos e RPMs depende dos repositórios habilitados, arquitetura e data. Não presuma que o MariaDB/PHP de fábrica do AlmaLinux 9 satisfaz as recomendações mais recentes do WordPress: confirme versões com `php -v` e `mariadb --version` e interrompa a instalação se não atingirem os mínimos recomendados.

**CentOS Linux 7 é apenas histórico:** atingiu fim de vida em 30 de junho de 2024. Não use CentOS Linux 7 para uma implantação conectada ou produção, e não aplique seus comandos `yum`, layouts ou pacotes a AlmaLinux 9. CentOS Stream é produto distinto; tampouco é sinônimo de CentOS Linux 7. [6]

### 3.2 Recursos recomendados para a VM

Para laboratório didático, reserve ao menos 2 vCPU, 2–4 GiB de RAM e 25 GiB de disco virtual dinâmico, além do espaço para imagens e backups. A necessidade real depende de visitas, plugins, mídia e cache. Em produção, dimensione por carga e faça medições; os valores acima não constituem dimensionamento de produção.

Pré-requisitos: AlmaLinux 9 x86_64 atualizado, rede funcional, relógio sincronizado, acesso SSH administrativo, `sudo`, DNS/nome resolvível, espaço livre, Apache com PHP-FPM, MariaDB local e firewall gerido por firewalld. O procedimento instala ou complementa esses componentes se necessário.

## 4. Planejamento do ambiente

| Item | Valor adotado |
|---|---|
| VM/hostname | `LAMP-SRV01` |
| Sistema | AlmaLinux 9 x86_64, instalação mínima sem GUI |
| Administrador | `adminlab`, membro de grupo sudo; comandos privilegiados prefixados por `sudo` |
| Nome de laboratório | `wp.exemplo.test` (nome reservado, não é domínio público) |
| IP ilustrativo | `192.168.10.100/24`; gateway ilustrativo `192.168.10.1` |
| DocumentRoot | `/srv/www/wp.exemplo.test/public` |
| Configuração Apache | `/etc/httpd/conf.d/wp.exemplo.test.conf` |
| Configuração PHP específica | `/etc/php.d/99-wordpress.ini` |
| Banco / conta | `wordpress` / `wpapp` (exemplos não são senhas) |
| Portas | 80/TCP HTTP; 443/TCP HTTPS; 22/TCP SSH administrativo; 3306/TCP apenas loopback/local |
| Serviços | `httpd`, `php-fpm`, `mariadb`, `firewalld` |

Adapte o IP à rede real da VM. Em VirtualBox, NAT geralmente permite saída, mas exige encaminhamento de portas para acesso externo; Bridge coloca a VM na LAN e exige IP/DHCP apropriado; Host-Only permite acesso do hospedeiro, sem publicação pública. Para este laboratório, a rede Host-Only pode permitir abrir o site no Windows; para Internet pública, use Bridge ou uma arquitetura de rede com IP público/port forwarding corretamente controlado. Não faça encaminhamento de SSH, Webmin ou MariaDB para a Internet.

O nome `.test` não recebe certificado ACME público: ACME exige validar controle de um identificador de domínio elegível e alcançável conforme o desafio escolhido. Em laboratório, use HTTP local ou uma CA privada confiável instalada nos clientes. TLS público só será configurado na seção própria se existir domínio público real, DNS apontando ao servidor e conectividade de validação.

## 5. Procedimento operacional

### 5.1 Preparação, identidade e atualizações

Conecte-se ao console da VM ou via SSH como `adminlab`. Confirme o SO, arquitetura, hostname, rede, relógio, SELinux e espaço em disco. Os comandos de consulta são executados como `adminlab`; instalações e alterações usam `sudo`.

```bash
cat /etc/almalinux-release
uname -m
hostnamectl
ip -brief address
timedatectl status
getenforce
df -h / /var
```

Resultado esperado: AlmaLinux 9, `x86_64`, hostname `LAMP-SRV01`, relógio sincronizado, SELinux `Enforcing` e espaço suficiente. Corrija hostname/IP na configuração persistente de NetworkManager conforme o planejamento da VM; não adote configuração de rede de CentOS 7.

Atualize pacotes e reinicie se o kernel ou componentes centrais tiverem sido atualizados. O segundo comando mostra pacotes pendentes e a atualização instala erratas disponíveis nos repositórios habilitados.

```bash
sudo dnf clean all
sudo dnf makecache
sudo dnf upgrade --refresh -y
sudo reboot
```

Após reconectar, confira estado e repositórios. `dnf repolist` ajuda a identificar de onde virão os RPMs. Não habilite repositórios aleatórios nem desative verificação GPG.

```bash
cat /etc/almalinux-release
sudo dnf repolist --enabled
```

### 5.2 Instalar e validar Apache, PHP-FPM e extensões

AlmaLinux 9 fornece pacotes RPM por repositórios próprios; a versão disponível pode não ser nova o bastante para a recomendação atual do WordPress. Verifique os candidatos antes da instalação. A instalação abaixo usa os repositórios configurados no sistema e não afirma que eles sempre entregam a versão exigida.

```bash
sudo dnf info httpd php php-fpm php-mysqlnd mariadb-server
sudo dnf install -y httpd php php-fpm php-mysqlnd php-gd php-mbstring php-xml php-intl php-opcache php-curl php-zip php-process tar curl wget policycoreutils-python-utils firewalld
```

Se os repositórios não fornecerem PHP 8.3 ou superior, não prossiga com uma versão abaixo do mínimo recomendado. Uma opção comum para Enterprise Linux é o repositório Remi, projeto de terceiros, não parte do AlmaLinux nem do PHP.net. Avalie política de cadeia de fornecimento, origem, assinatura GPG e compatibilidade; consulte a página oficial Remi para AlmaLinux 9 e escolha uma branch ainda suportada pelo PHP. O exemplo abaixo habilita especificamente o fluxo 8.3; adapte-o se a matriz oficial indicar outra branch suportada. Confirme a identidade/chave dos pacotes antes de aprovar transações.

```bash
sudo dnf install -y https://rpms.remirepo.net/enterprise/remi-release-9.rpm
sudo dnf module reset php -y
sudo dnf module enable php:remi-8.3 -y
sudo dnf info php php-fpm php-mysqlnd
sudo dnf install -y php php-fpm php-mysqlnd php-gd php-mbstring php-xml php-intl php-opcache php-curl php-zip php-process
```

`dnf module` seleciona o fluxo da família EL9; não misture pacotes de EL7/EL8 ou instruções Debian. Se a branch não estiver disponível no repositório atual, confira documentação oficial do repositório e substitua pela branch compatível. Reinicie PHP-FPM após trocar de fluxo.

O WordPress depende da extensão PHP de acesso MySQL (`mysqli`, fornecida com `php-mysqlnd`) e beneficia-se de extensões como cURL, DOM/XML, mbstring, GD, Intl e ZIP. Verifique versão, módulos e integração.

```bash
php -v
php -m | sort
php --ri mysqli
sudo systemctl enable --now php-fpm httpd
sudo systemctl status --no-pager php-fpm httpd
sudo httpd -M | grep -E 'rewrite|proxy_fcgi'
```

O resultado deve exibir PHP na versão exigida, `mysqli`, e os módulos Apache necessários ao fluxo PHP-FPM/rewrite. Se `httpd -M` não listar `rewrite_module`, confira o pacote e as configurações instaladas. O pacote Apache do AlmaLinux normalmente inclui o módulo, mas a composição concreta deve ser testada.

Crie limites PHP explícitos adequados ao laboratório. Este arquivo completo é carregado pelo PHP; valores de upload/post devem ser coerentes. Em produção, ajuste após medir e conforme política de conteúdo.

**Arquivo:** `/etc/php.d/99-wordpress.ini`

```ini
; Ajustes locais para o WordPress; não exibir erros no navegador em produção.
file_uploads = On
memory_limit = 256M
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 120
max_input_time = 120
expose_php = Off
display_errors = Off
log_errors = On
```

A ordem de carregamento dos arquivos em `/etc/php.d/` pode ser verificada com `php --ini`. Reinicie PHP-FPM e faça a validação CLI. Não publique arquivo `phpinfo()`.

```bash
php --ini
sudo systemctl restart php-fpm
php -r 'echo PHP_VERSION, PHP_EOL;'
```

### 5.3 Instalar MariaDB em versão compatível

Verifique a versão disponível antes de instalá-la. Como a recomendação oficial exige MariaDB 10.11 ou superior, o MariaDB padrão de uma minor específica do AlmaLinux pode não bastar. O projeto MariaDB documenta repositório RPM/DNF e recomenda escolher o repositório apropriado; o repositório oficial da MariaDB é uma fonte de terceiros à distribuição, com ciclo e chaves próprios. [7]

Quando o AppStream não cumprir requisito, o script oficial de configuração de repositório MariaDB pode configurar uma série de servidor. Use somente após revisar o script/página de configuração atual, confirme repositório e GPG e fixe a série aprovada em mudanças controladas. `mariadb-11.8` abaixo exemplifica uma série moderna que excede 10.11; confirme suporte e versão corrente no dia da execução.

```bash
sudo dnf info mariadb-server
```

Se a versão candidate for inferior a 10.11, configure o repositório MariaDB oficial conforme as instruções vigentes em [7]. Um método documentado pelo fornecedor é executar o setup script oficial com a série desejada; leia as opções atuais antes de aplicar:

```bash
curl -fsSLo /tmp/mariadb_repo_setup https://r.mariadb.com/downloads/mariadb_repo_setup
less /tmp/mariadb_repo_setup
sudo bash /tmp/mariadb_repo_setup --mariadb-server-version="mariadb-11.8"
sudo dnf repolist --enabled
sudo dnf info MariaDB-server
```

O script altera configuração de repositório. Em produção, avalie o conteúdo por processo de mudança, verifique a assinatura/verificação documentada pelo fornecedor e use política de aprovação; não execute scripts remotos cegamente. Se repositório configurado apresentar pacotes corretamente assinados e a versão satisfizer o requisito, instale. Nomes de pacotes diferem entre AppStream (`mariadb-server`) e repositório MariaDB (`MariaDB-server`); consulte `dnf info` e não instale ambos em paralelo.

```bash
sudo dnf install -y MariaDB-server MariaDB-client
sudo systemctl enable --now mariadb
sudo systemctl status --no-pager mariadb
mariadb --version
```

Se usar os pacotes AppStream que satisfazem os requisitos, o nome usual é `mariadb-server`; o comando equivalente deve ser selecionado com base no repositório ativo. Proteja o servidor: mantenha o listener restrito à VM. Faça a verificação inicial local; não é necessário expor 3306 para o site local.

```bash
sudo ss -lntp | grep -E ':(3306)\b' || true
sudo mariadb -e 'SELECT VERSION();'
```

A conexão administrativa por socket sem senha pode existir por configuração de pacote e não significa que o usuário web terá privilégios administrativos. Execute o script de endurecimento interativo se oferecido pela versão instalada, revise cada pergunta e não remova contas/dados sem entender o efeito. A validação essencial é acesso local restrito, sem conta anônima e sem banco de teste. Não atribua senha de root MariaDB sem primeiro verificar método de autenticação da distribuição.

### 5.4 Criar banco e conta WordPress com privilégio mínimo

Gere uma senha aleatória fora do histórico e guarde-a num cofre de segredos. O exemplo `SUBSTITUA_POR_SEGREDO_ALEATORIO` é marcador, não senha utilizável. Não use a senha do usuário Linux nem a conta root do MariaDB. Conecte localmente como administrador do banco:

```bash
sudo mariadb
```

No prompt MariaDB, execute os comandos SQL abaixo, substituindo o marcador por segredo forte. O usuário fica limitado a conexões locais e recebe privilégios apenas sobre o schema WordPress. `CREATE USER` e `GRANT` alteram estado persistente; evite executar a senha literal num comando de shell.

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpapp'@'localhost' IDENTIFIED BY 'SUBSTITUA_POR_SEGREDO_ALEATORIO';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpapp'@'localhost';
SHOW GRANTS FOR 'wpapp'@'localhost';
EXIT;
```

WordPress precisa criar e modificar suas tabelas, justificando privilégios completos **no banco próprio**, não globais. O usuário MariaDB não deve ter `*.*`, `GRANT OPTION`, nem acesso remoto neste arranjo. Teste login sem colocar a senha no argumento:

```bash
mariadb -u wpapp -p -h localhost wordpress -e 'SELECT DATABASE(), CURRENT_USER();'
```

Digite a senha no prompt. Espera-se schema `wordpress` e conta `wpapp@localhost`. Se houver falha, confirme senha, plugin de autenticação e concessões sem imprimir segredo.

### 5.5 Baixar WordPress oficial e verificar o pacote

Faça download somente de `wordpress.org`, usando HTTPS. O guia oficial indica `https://wordpress.org/latest.tar.gz` e extração para diretório `wordpress`. [8] O endereço `latest` é móvel: anote a versão efetivamente baixada e guarde-a junto ao registro da mudança.

A API oficial de checksums do WordPress fornece checksums por versão/locale, mas não há necessariamente uma assinatura detached publicada para o artefato `latest.tar.gz` no fluxo descrito aqui. Não alegue verificação de assinatura inexistente. Um hash calculado localmente apenas detecta corrupção depois do download; só uma comparação contra checksum oficial obtido por canal HTTPS independente do arquivo é verificação de origem. O WP-CLI possui comando de verificação dos arquivos do core contra checksums oficiais; se disponível, use-o após extração. [9]

Baixe para `/var/tmp`, confirme TLS e teste integridade estrutural do gzip/tar. Esses testes não substituem assinatura criptográfica.

```bash
cd /var/tmp
sudo curl --fail --location --proto '=https' --tlsv1.2 -o latest.tar.gz https://wordpress.org/latest.tar.gz
file latest.tar.gz
gzip -t latest.tar.gz
tar -tzf latest.tar.gz | head
sha256sum latest.tar.gz
```

A saída de `sha256sum` documenta o artefato recebido, mas não prova por si só que ele veio do autor. Para obter versão: após extração, consulte o arquivo `wp-includes/version.php`. O endpoint oficial de checksum deve ser consultado para a versão e locale correspondentes; compare todos os arquivos com ferramenta WP-CLI mantida oficialmente e valide sua instalação/origem segundo documentação própria. Não instale WP-CLI como root sem conferir a forma de distribuição e seus checksums.

```bash
sudo tar -xzf /var/tmp/latest.tar.gz -C /var/tmp
sudo grep -E "\$wp_version|\$wp_local_package" /var/tmp/wordpress/wp-includes/version.php
```

Para uma verificação efetiva sem instalar outra ferramenta, compare os MD5 publicados pela API oficial para a versão e locale `en_US` com cada arquivo do core extraído. O script Python abaixo é executado pelo usuário `adminlab`, usa HTTPS, retorna erro se houver divergência ou arquivo ausente e não verifica arquivos adicionais que não constem no manifesto oficial. `VERSION` deve ser o número efetivamente exibido em `wp-includes/version.php`; obtenha-o e substitua o marcador. Esta verificação detecta alterações dos arquivos do core frente ao manifesto oficial, mas não é assinatura do arquivo compactado e não protege contra comprometimento simultâneo da API/cadeia TLS.

```bash
grep "\$wp_version =" /var/tmp/wordpress/wp-includes/version.php
```

```bash
VERSION='SUBSTITUA_PELA_VERSAO_EXATA' python3 - <<'PY'
import hashlib, json, os, sys, urllib.parse, urllib.request
version = os.environ['VERSION']
if version.startswith('SUBSTITUA_'):
    sys.exit('Defina VERSION com a versão exata encontrada em version.php')
query = urllib.parse.urlencode({'version': version, 'locale': 'en_US'})
url = 'https://api.wordpress.org/core/checksums/1.0/?' + query
with urllib.request.urlopen(url, timeout=30) as response:
    data = json.load(response)
if not data.get('checksums'):
    sys.exit('API não retornou checksums para esta versão/locale; não declare verificação aprovada')
root = '/var/tmp/wordpress'
bad = []
for relpath, expected in data['checksums'].items():
    path = os.path.join(root, relpath)
    if not os.path.isfile(path):
        bad.append((relpath, 'ausente'))
        continue
    digest = hashlib.md5()
    with open(path, 'rb') as stream:
        for block in iter(lambda: stream.read(1024 * 1024), b''):
            digest.update(block)
    if digest.hexdigest() != expected:
        bad.append((relpath, 'divergente'))
if bad:
    print('\n'.join(f'{name}: {state}' for name, state in bad), file=sys.stderr)
    sys.exit(1)
print(f"OK: {len(data['checksums'])} arquivos do core conferem com os checksums oficiais WordPress {version} en_US")
PY
```

Se a API não reconhecer uma versão disponibilizada recentemente ou houver divergência legítima de locale, interrompa a instalação e consulte os checksums/documentação oficiais correspondentes; não ignore a falha nem altere hashes para fazê-los coincidir.

Se a versão baixada mudou entre a verificação e implantação, repita a verificação para a versão exata. Remova artefatos temporários após validação, quando não forem necessários.

### 5.6 Criar DocumentRoot e instalar arquivos

O diretório do site ficará fora do `DocumentRoot` genérico `/var/www/html`, isolado por domínio. O proprietário será `root`, grupo `apache`; os arquivos não serão graváveis pelo processo web, exceto o diretório de mídia `wp-content/uploads`. Essa política evita que comprometimento de processo web altere core, plugins ou temas sem controle administrativo.

```bash
sudo install -d -o root -g apache -m 0755 /srv/www/wp.exemplo.test/public
sudo cp -a /var/tmp/wordpress/. /srv/www/wp.exemplo.test/public/
sudo chown -R root:apache /srv/www/wp.exemplo.test/public
sudo find /srv/www/wp.exemplo.test/public -type d -exec chmod 0755 {} +
sudo find /srv/www/wp.exemplo.test/public -type f -exec chmod 0644 {} +
sudo install -d -o apache -g apache -m 0750 /srv/www/wp.exemplo.test/public/wp-content/uploads
```

A conta `apache` precisa de leitura nos arquivos e travessia nos diretórios; não precisa escrever no core. Um administrador atualiza arquivos via `sudo` e janela de manutenção ou mecanismo de deployment. `uploads` precisa ser gravável pelo PHP para mídia. Não use `chmod -R 777`.

### 5.7 SELinux: rótulos corretos sem desativar proteção

Em RHEL/AlmaLinux, arquivos em `/srv` podem não receber automaticamente o rótulo apropriado de conteúdo web. Registre os contextos persistentes: leitura web para a árvore; escrita web apenas em `uploads`. `semanage` é fornecido por `policycoreutils-python-utils`; `restorecon` aplica a política persistida. [3]

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/www/wp\.exemplo\.test/public(/.*)?'
sudo semanage fcontext -a -t httpd_sys_rw_content_t '/srv/www/wp\.exemplo\.test/public/wp-content/uploads(/.*)?'
sudo restorecon -RFv /srv/www/wp.exemplo.test/public
ls -Zd /srv/www/wp.exemplo.test/public /srv/www/wp.exemplo.test/public/wp-content/uploads
```

O diretório público deve aparecer com tipo `httpd_sys_content_t`; uploads, com `httpd_sys_rw_content_t`. Se a regra já existir, `semanage -a` pode reportar duplicidade: examine `semanage fcontext -l`, use `-m` apenas para regra já existente e alvo exato, e reaplique `restorecon`. Não mude permissividade global do SELinux. Para conectividade externa iniciada por PHP, avalie a política `httpd_can_network_connect` somente quando a aplicação realmente exigir; não é necessária para acesso local ao MariaDB.

### 5.8 Criar `wp-config.php`, salts e proteção

Gere oito chaves únicas pelo serviço HTTPS oficial de secrets WordPress. A resposta contém segredos; não a registre em logs nem a cole em chat. [10] Como procedimento, salve a resposta localmente em editor seguro e substitua as oito linhas marcadoras no arquivo. Não use valores de exemplo como segredos reais.

```bash
curl --fail --silent --show-error https://api.wordpress.org/secret-key/1.1/salt/
```

Crie o arquivo a partir do modelo oficial. Edite localmente com `sudoedit`, mantenha segredo fora da linha de comando/histórico e substitua cada placeholder. O bloco abaixo é configuração aplicável completa mínima e deliberadamente contém valores marcadores que **devem** ser substituídos antes do uso. As oito definições `AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY`, `AUTH_SALT`, `SECURE_AUTH_SALT`, `LOGGED_IN_SALT` e `NONCE_SALT` devem receber oito linhas únicas geradas no passo anterior.

**Arquivo:** `/srv/www/wp.exemplo.test/public/wp-config.php`

```php
<?php
/** Configuração privada do WordPress para AlmaLinux 9. */
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpapp' );
define( 'DB_PASSWORD', 'SUBSTITUA_PELA_SENHA_DO_USUARIO_wpapp' );
define( 'DB_HOST', 'localhost' );
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', '' );
define( 'AUTH_KEY',         'SUBSTITUA_PELA_CHAVE_UNICA_1' );
define( 'SECURE_AUTH_KEY',  'SUBSTITUA_PELA_CHAVE_UNICA_2' );
define( 'LOGGED_IN_KEY',    'SUBSTITUA_PELA_CHAVE_UNICA_3' );
define( 'NONCE_KEY',        'SUBSTITUA_PELA_CHAVE_UNICA_4' );
define( 'AUTH_SALT',        'SUBSTITUA_PELA_CHAVE_UNICA_5' );
define( 'SECURE_AUTH_SALT', 'SUBSTITUA_PELA_CHAVE_UNICA_6' );
define( 'LOGGED_IN_SALT',   'SUBSTITUA_PELA_CHAVE_UNICA_7' );
define( 'NONCE_SALT',       'SUBSTITUA_PELA_CHAVE_UNICA_8' );
$table_prefix = 'wp_';
define( 'DISALLOW_FILE_EDIT', true );
define( 'WP_DEBUG', false );
define( 'WP_DEBUG_DISPLAY', false );
define( 'WP_DEBUG_LOG', false );
if ( ! defined( 'ABSPATH' ) ) {
    define( 'ABSPATH', __DIR__ . '/' );
}
require_once ABSPATH . 'wp-settings.php';
```

O arquivo guarda senha e chaves criptográficas. Restrinja leitura ao root e grupo Apache (`0640`); PHP executado pelo Apache lê por grupo, sem tornar o arquivo público. O usuário Apache não deve conseguir escrever `wp-config.php`.

```bash
sudoedit /srv/www/wp.exemplo.test/public/wp-config.php
sudo chown root:apache /srv/www/wp.exemplo.test/public/wp-config.php
sudo chmod 0640 /srv/www/wp.exemplo.test/public/wp-config.php
sudo restorecon -v /srv/www/wp.exemplo.test/public/wp-config.php
sudo -u apache test -r /srv/www/wp.exemplo.test/public/wp-config.php && echo 'Apache lê wp-config.php'
sudo -u apache test -w /srv/www/wp.exemplo.test/public/wp-config.php && echo 'ERRO: gravável' || echo 'OK: Apache não grava wp-config.php'
```

Antes de seguir, examine a configuração sem exibir conteúdo secreto: confirme apenas presença das definições e que nenhum texto `SUBSTITUA_` permaneceu. Não use `cat wp-config.php` em terminal gravado.

```bash
sudo grep -n 'SUBSTITUA_' /srv/www/wp.exemplo.test/public/wp-config.php || true
sudo php -l /srv/www/wp.exemplo.test/public/wp-config.php
```

A primeira saída deve ser vazia e o PHP deve informar ausência de erros de sintaxe. Considere mover `wp-config.php` para fora do DocumentRoot como medida adicional apenas após seguir as regras de carregamento suportadas pelo WordPress; neste procedimento, permissões e leitura restrita protegem o arquivo.

### 5.9 Configurar Apache VirtualHost

Crie um VirtualHost com `ServerName` explícito, raiz separada e logs próprios. `AllowOverride None` evita depender de `.htaccess`; habilite `mod_rewrite` e aplique as regras no próprio vhost para links permanentes. [2]

**Arquivo:** `/etc/httpd/conf.d/wp.exemplo.test.conf`

```apache
<VirtualHost *:80>
    ServerName wp.exemplo.test
    DocumentRoot "/srv/www/wp.exemplo.test/public"

    DirectoryIndex index.php index.html
    <Directory "/srv/www/wp.exemplo.test/public">
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    <Directory "/srv/www/wp.exemplo.test/public/wp-content/uploads">
        Options -Indexes
        AllowOverride None
        Require all granted
    </Directory>

    RewriteEngine On
    RewriteRule ^index\.php$ - [L]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . /index.php [L]

    ErrorLog "/var/log/httpd/wp-exemplo-error.log"
    CustomLog "/var/log/httpd/wp-exemplo-access.log" combined
</VirtualHost>
```

A regra envia apenas caminhos que não correspondem a arquivo ou diretório real para o front controller `index.php`. Para instalador inicial, HTTP serve conteúdo sem confidencialidade; não faça login nem digite senha administrativa em rede não confiável antes de habilitar TLS.

```bash
sudo httpd -t
sudo httpd -S
sudo systemctl reload httpd
sudo systemctl status --no-pager httpd
```

`Syntax OK` e o vhost de `wp.exemplo.test` associado à porta 80 são esperados. Se `httpd -t` falhar, não recarregue: corrija o arquivo primeiro.

### 5.10 DNS/IP e firewall

Em produção, crie registro DNS A para o IP público e, se usar IPv6, AAAA para endereço realmente roteável. Não publique AAAA incorreto. Teste resolução de forma externa e verifique que roteador/NAT, firewall de nuvem e firewall do host permitem tráfego necessário. Em laboratório `.test`, adicione entrada apenas no arquivo `hosts` do Windows, por exemplo `C:\Windows\System32\drivers\etc\hosts` (editor como administrador):

```text
192.168.10.100 wp.exemplo.test
```

No Windows, teste DNS e HTTP:

```powershell
ping 192.168.10.100
Resolve-DnsName wp.exemplo.test
curl.exe -I http://wp.exemplo.test/
```

`ping` pode ser bloqueado sem indicar falha HTTP. A resolução deve retornar IP esperado e o HTTP inicial deve responder. No AlmaLinux, permita HTTP/HTTPS pela zona firewalld ativa. Primeiro confira zona e regras; o comando adiciona serviços permanentes e recarrega configuração.

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

Não abra 3306 ao público. SSH (22) deve permanecer acessível somente a partir de rede administrativa confiável; não altere regra SSH em sessão remota sem plano de acesso alternativo.

### 5.11 TLS ACME em domínio público (condicional)

**Execute somente** quando houver domínio público sob seu controle, registro DNS apontando ao IP alcançável, relógio correto, TCP 80 alcançável para validação HTTP-01 e TCP 443 disponível. ACME não emite certificado público para `wp.exemplo.test`, IP privado ou serviço inacessível por validação compatível. Para laboratório, mantenha acesso local sem senha por HTTP apenas em rede isolada, ou instale CA privada confiável; não apresente o certificado de laboratório como publicamente confiável.

A EFF mantém as instruções de Certbot por sistema/webserver e estas mudam conforme plataforma; consulte a página oficial para a combinação vigente antes de instalar. [11] No EL9, a disponibilidade do plugin Apache no repositório padrão varia; não presuma `dnf install certbot` como suficiente. Escolha o método oficial Certbot indicado para RHEL-like/AlmaLinux e confirme pacote/plugin. Um fluxo com plugin Apache disponível é:

```bash
sudo dnf info certbot python3-certbot-apache
sudo dnf install -y certbot python3-certbot-apache
sudo certbot --apache -d SEU_DOMINIO_PUBLICO
```

Substitua `SEU_DOMINIO_PUBLICO` pelo FQDN público, não execute literalmente. Certbot solicita e altera configurações Apache e pode instalar redirecionamento; revise diff e teste. Se o plugin não existir ou a página atual indicar outro método, siga as instruções correntes do Certbot, não instale RPM de origem desconhecida.

Valide certificado, HTTPS, redirecionamentos e renovação com os subcomandos fornecidos pela versão instalada. Teste renovação simulada sem esperar expiração; mantenha serviço e acesso público necessários para o método de validação.

```bash
sudo certbot certificates
sudo certbot renew --dry-run
curl -I https://SEU_DOMINIO_PUBLICO/
```

Se TLS público foi configurado, defina o endereço canônico no WordPress como HTTPS (ver seção de finalização) e garanta redirecionamento HTTP→HTTPS sem loops. Restrinja cookies de sessão a HTTPS e considere HSTS apenas após validar todos os subdomínios e a estratégia de reversão.

### 5.12 Executar instalador web

No navegador do hospedeiro, abra `http://wp.exemplo.test/` (laboratório) ou o URL HTTPS real (produção). Se houver conexão correta, o instalador solicita idioma, título do site, nome de usuário administrativo, senha forte e e-mail. Não use `admin` como login e não reutilize senha. Desative indexação de mecanismos no laboratório; em produção configure e-mail transacional antes de depender de recuperação de conta. O WordPress cria tabelas e finaliza instalação no banco `wordpress`. [8]

Depois do assistente, entre no painel `/wp-admin/`. Em **Configurações → Geral**, confira endereço WordPress/endereço do site com protocolo e hostname corretos. Em **Configurações → Links permanentes**, selecione estrutura apropriada e salve. Como o vhost aplica rewrite, as URLs amigáveis devem funcionar. Teste página, painel, mídia e saída/entrada de sessão.

## 6. Segurança e hardening

### 6.1 Arquivos e permissões

Mantenha core, plugins e temas não graváveis pelo usuário `apache`. Somente `wp-content/uploads` recebe escrita pelo processo web. Verifique permissões:

```bash
sudo find /srv/www/wp.exemplo.test/public -type d -perm -0002 -ls
sudo find /srv/www/wp.exemplo.test/public -type f -perm -0002 -ls
namei -l /srv/www/wp.exemplo.test/public/wp-config.php
```

As buscas não devem listar caminhos graváveis por todos. Aplique novamente propriedade/permissões conforme 5.6 após instalações manuais. Se o painel não conseguir atualizar por política de proprietário, atualize por `dnf`? Não: arquivos WordPress não são RPM. Use processo de deployment administrativo documentado, backup, verificação de origem e atualização com permissão temporária mínima; não torne toda a árvore gravável pelo Apache como solução permanente.

Bloqueie execução PHP em uploads com configuração Apache adicional. Como o diretório deve conter apenas conteúdo enviado, negue scripts PHP ali; teste antes de produção:

```apache
<Directory "/srv/www/wp.exemplo.test/public/wp-content/uploads">
    Options -Indexes
    AllowOverride None
    Require all granted
    <FilesMatch "\.(?i:php|phtml|phar)$">
        Require all denied
    </FilesMatch>
</Directory>
```

Insira as diretivas no bloco `<Directory>` já existente, sem criar bloco duplicado conflitante, teste `httpd -t` e recarregue. Esta regra não substitui validação de upload nem monitoramento.

### 6.2 Contas, componentes e painel

Use contas pessoais nomeadas e privilégio mínimo. Exija senhas longas exclusivas e MFA para administradores quando viável. Remova contas e plugins/temas não usados; instale extensões somente do diretório WordPress.org ou fornecedor confiável, confira autoria, manutenção e histórico de segurança. Desconfie de temas/plugins “premium” redistribuídos. Evite excesso de plugins e não conceda papel de administrador a quem só publica conteúdo. [12]

`DISALLOW_FILE_EDIT` desativa o editor de código do painel. Configure atualizações automáticas de segurança apropriadas e um processo de homologação para grandes mudanças. Não desative atualizações de segurança. Antes de qualquer atualização de core/plugin/tema, faça backup íntegro e valide compatibilidade; atualizações aplicam código executável.

Não exponha `/wp-admin`, SSH, Webmin ou painel do hipervisor desnecessariamente. O acesso a Webmin, quando instalado em outra etapa do projeto, deve ficar restrito à rede de administração/VPN e nunca ser aberto à Internet sem controles fortes. FileZilla deve usar SFTP, não FTP simples. Nunca compartilhe credenciais em URLs, scripts ou documentos.

### 6.3 Apache, PHP, banco e rede

Mantenha SELinux `Enforcing`; firewalld habilitado; MariaDB escutando apenas localmente. Confirme listeners e serviços:

```bash
getenforce
sudo systemctl is-enabled firewalld httpd php-fpm mariadb
sudo ss -lntp
sudo mariadb -NBe "SHOW VARIABLES LIKE 'bind_address';"
```

O listener SQL não deve estar disponível em interfaces públicas. Se `bind_address` não for local, examine `/etc/my.cnf.d/` e a origem da configuração, restrinja a localhost e reinicie `mariadb` em janela controlada. Não exponha a porta 3306 por firewall/roteador.

Não exiba erros PHP em navegadores de produção. Proteja backups fora do DocumentRoot, criptografe cópias remotas, limite acesso SSH/SFTP e aplique atualizações do sistema com procedimento de rollback. Política de retenção, criptografia, monitoramento e testes de restauração são requisitos operacionais, não opcionais.

## 7. Integração e validação

### 7.1 Verificações por componente

Execute como `adminlab`; use `sudo` para status e logs conforme permissões. A combinação de testes confirma serviço, configuração, resolução, socket PHP e acesso SQL.

```bash
sudo httpd -t
sudo httpd -S
sudo systemctl is-active httpd php-fpm mariadb firewalld
php -v
php -m | grep -Ei 'mysqli|curl|gd|intl|mbstring|xml|zip'
mariadb --version
mariadb -u wpapp -p -h localhost wordpress -e 'SELECT 1;'
curl -sSI -H 'Host: wp.exemplo.test' http://127.0.0.1/
```

Esperado: `Syntax OK`; vhost correspondente; serviços `active`; PHP e MariaDB iguais/acima do mínimo vigente; query `1`; resposta HTTP `200` ou redirecionamento intencional. `curl` com Host permite testar vhost local mesmo antes de DNS estar configurado.

### 7.2 Testes funcionais após o assistente

No navegador, verifique página inicial, `/wp-admin/`, login/logout, links permanentes, upload de imagem e edição de conteúdo. Se TLS foi habilitado, valide cadeia/certificado no navegador e redirecionamento HTTP para HTTPS. No painel **Ferramentas → Saúde do site**, trate avisos de segurança e atualizações como itens operacionais.

Confirme banco e tabelas sem exibir conteúdo privado:

```bash
sudo mariadb -e "SHOW DATABASES LIKE 'wordpress';"
sudo mariadb -e "SELECT COUNT(*) AS tabelas FROM information_schema.tables WHERE table_schema='wordpress';"
```

A contagem deve ser maior que zero após concluir o instalador. Verifique logs no mesmo instante do teste para correlacionar falhas.

## 8. Administração, atualização, backup e restauração

### 8.1 Operação de serviços

Use `systemctl` para administrar unidades no AlmaLinux. `reload` aplica configuração Apache sem encerrar conexões quando suportado; reinicialização é necessária para alguns ajustes de serviço.

```bash
sudo systemctl status --no-pager httpd php-fpm mariadb
sudo systemctl reload httpd
sudo systemctl restart php-fpm
sudo systemctl restart mariadb
```

Antes de reiniciar MariaDB, planeje indisponibilidade e confirme backup. Monitore CPU/memória/disco e crescimento de `wp-content/uploads`, além de avisos de segurança do WordPress, PHP, AlmaLinux e MariaDB.

### 8.2 Atualizações seguras

Atualize o sistema via `dnf` e atualize WordPress core/plugins/temas pelo painel ou por ferramenta de implantação confiável. Não permita que os segredos de banco sejam incluídos em imagem pública. Consulte changelog e compatibilidade do plugin antes da atualização. Faça backup imediatamente antes e teste o fluxo completo em staging sempre que possível.

```bash
sudo dnf upgrade --refresh
php -v
mariadb --version
```

O comando apresenta transações disponíveis; em servidor crítico, não use `-y` sem revisão de impacto. Após atualização do PHP, Apache ou bibliotecas, reinicie os serviços pertinentes e repita as validações de HTTP e banco.

### 8.3 Backup consistente

WordPress precisa de ambos: banco de dados e arquivos, incluindo `wp-config.php`, temas, plugins e uploads. Guarde conjuntos coerentes, retenha ao menos três cópias e mantenha cópia fora da VM e do local primário. Faça backup antes de upgrade; teste restauração periodicamente. [13]

Crie uma pasta de backup protegida, por exemplo sob `/var/backups/wordpress`; confirme espaço, controle acesso e cópia externa criptografada. `mariadb-dump` solicita a senha no prompt. O arquivo SQL pode conter dados pessoais e não deve ser publicado.

```bash
sudo install -d -o root -g root -m 0700 /var/backups/wordpress
sudo sh -c 'umask 077; mariadb-dump --single-transaction --routines --triggers -u wpapp -p wordpress > /var/backups/wordpress/wordpress-$(date +%F-%H%M%S).sql'
sudo tar --numeric-owner -czf /var/backups/wordpress/wordpress-files-$(date +%F-%H%M%S).tar.gz -C /srv/www/wp.exemplo.test public
sudo chmod 0600 /var/backups/wordpress/*
sudo ls -lh /var/backups/wordpress
```

Ao ser solicitado, digite a senha do usuário `wpapp`. A compactação de arquivos deve ocorrer com consistência operacional: para conteúdo dinâmico, coloque o site em manutenção ou coordene snapshots/backup e dump no mesmo intervalo. Os comandos mostrados usam nomes com timestamp separadamente; anote quais dois artefatos formam um conjunto. Copie os arquivos para armazenamento remoto cifrado com controle de acesso.

### 8.4 Restaurar em caso de falha

Restauração sobrescreve conteúdo e pode perder alterações posteriores ao backup. Confirme data/conjunto, faça cópia do estado atual antes de sobrescrever e restaure primeiro arquivos e depois banco. Para retorno no mesmo caminho, habilite manutenção/retire o site do tráfego, faça uma cópia de segurança do estado atual e valide checksum/tamanho do arquivo escolhido.

```bash
sudo systemctl stop httpd
sudo tar -tzf /var/backups/wordpress/wordpress-files-AAAA-MM-DD-HHMMSS.tar.gz | head
sudo tar -xzf /var/backups/wordpress/wordpress-files-AAAA-MM-DD-HHMMSS.tar.gz -C /srv/www/wp.exemplo.test
sudo chown -R root:apache /srv/www/wp.exemplo.test/public
sudo find /srv/www/wp.exemplo.test/public -type d -exec chmod 0755 {} +
sudo find /srv/www/wp.exemplo.test/public -type f -exec chmod 0644 {} +
sudo chown apache:apache /srv/www/wp.exemplo.test/public/wp-content/uploads
sudo chmod 0750 /srv/www/wp.exemplo.test/public/wp-content/uploads
sudo restorecon -RFv /srv/www/wp.exemplo.test/public
```

Substitua `AAAA-MM-DD-HHMMSS` pelo arquivo real. O arquivo tar contém a pasta `public` sob o caminho registrado com `-C`; confirme a listagem antes de extrair. Reaplique permissões específicas do `wp-config.php` conforme 5.8. Importe o dump correto no banco: a operação substitui dados existentes; a forma mais segura é restaurar em banco limpo ou fazer dump do estado atual antes.

```bash
sudo mariadb
```

No prompt do administrador do banco, recrie/troque o schema somente após confirmar que os dados atuais foram preservados. Para banco vazio já criado e usuário concedido, saia e importe:

```bash
sudo mariadb wordpress < /var/backups/wordpress/wordpress-AAAA-MM-DD-HHMMSS.sql
sudo systemctl start mariadb php-fpm httpd
sudo httpd -t
sudo systemctl status --no-pager mariadb php-fpm httpd
```

Ajuste nomes dos arquivos; proteja SQL de redirecionamentos em logs e confira saída do cliente. Ao restaurar domínio ou ambiente diferente, revise `wp-config.php`, URLs canônicas, DNS, TLS, SELinux e permissões; mudança de hostname pode exigir atualização de URLs no banco com ferramenta WordPress apropriada, não substituição textual indiscriminada em SQL serializado.

## 9. Logs e troubleshooting

Logs padrão deste VirtualHost: `/var/log/httpd/wp-exemplo-error.log` e `/var/log/httpd/wp-exemplo-access.log`. Logs de sistema: `journalctl -u httpd`, `journalctl -u php-fpm`, `journalctl -u mariadb`; eventos SELinux negados podem ser consultados com `ausearch` se auditd estiver instalado/ativo.

```bash
sudo tail -n 100 /var/log/httpd/wp-exemplo-error.log
sudo tail -n 100 /var/log/httpd/wp-exemplo-access.log
sudo journalctl -u httpd -u php-fpm -u mariadb --since '30 minutes ago' --no-pager
sudo ausearch -m AVC -ts recent
```

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Navegador não resolve `wp.exemplo.test` | Entrada `hosts` inexistente/incorreta ou DNS não propagado | `Resolve-DnsName` no Windows; `curl -H 'Host: ...' http://127.0.0.1/` na VM | Corrija arquivo hosts do laboratório ou registros DNS A/AAAA; confirme IP e rede VirtualBox. `.test` não é domínio público. |
| Timeout ou conexão recusada na porta 80/443 | VM inacessível, serviço parado, firewalld ou NAT sem encaminhamento | `systemctl status httpd`; `ss -lntp`; `firewall-cmd --list-all`; `curl` local | Ative `httpd`; abra serviço HTTP/HTTPS na zona correta; corrija modo de rede/encaminhamento sem expor portas administrativas. |
| Apache responde 403 | Permissões, diretiva `<Directory>`, SELinux ou arquivo index ausente | error log, `namei -l`, `ls -Z`, `ausearch -m AVC -ts recent` | Corrija leitura/travessia, `Require all granted` no escopo correto e rótulos por `semanage fcontext`/`restorecon`; não desative SELinux. |
| Apache não inicia após vhost | Erro de sintaxe, módulo ou bloco duplicado | `sudo httpd -t`; `journalctl -u httpd -b` | Corrija a linha indicada, confira aspas/caminhos e teste `httpd -t` antes do reload. |
| Página PHP é baixada/exibida como texto ou retorna 503 | PHP-FPM parado ou integração Apache ausente | `systemctl status php-fpm`; logs; `httpd -M`; verificar `/etc/httpd/conf.d/php.conf` | Instale/ative `php-fpm` e integração dos pacotes EL9, reinicie PHP-FPM/Apache e nunca deixe scripts PHP servidos como texto. |
| Instalador acusa erro de conexão com banco | Banco parado, versão/incompatibilidade, senha/host/grant incorretos | `systemctl status mariadb`; `mariadb -u wpapp -p -h localhost wordpress -e 'SELECT 1'`; revisar credenciais sem divulgá-las | Corrija `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`; ajuste usuário local e privilégio apenas no schema; não abra 3306 ao público. |
| `wp-config.php` não pode ser lido ou há erro de sintaxe | Segredo/arquivo ausente, modo incorreto, placeholder ou PHP inválido | `sudo php -l ...`; `sudo -u apache test -r ...`; conferir `grep SUBSTITUA_` | Edite com `sudoedit`, substitua todos os marcadores, defina `root:apache` e `0640`, reaplique contexto SELinux. Não torne o arquivo world-readable. |
| Upload falha com “could not create directory” | `uploads` sem escrita, contexto SELinux incorreto ou disco cheio | `df -h`; `namei -l`; `ls -Zd`; log de erro/AVC | Garanta propriedade/grupo `apache` apenas em uploads, modo restrito e rótulo `httpd_sys_rw_content_t`; não dê escrita a toda a árvore. |
| Links permanentes dão 404 | `mod_rewrite` ausente, regras não aplicadas ou configuração vhost inconsistente | `httpd -M`; teste homepage e `httpd -t`; logs | Ative módulo `rewrite`, confira as regras do VirtualHost e salve novamente estrutura de links permanentes no painel. |
| Certbot falha ao emitir/renovar | Domínio não público, DNS errado, portas bloqueadas, proxy/NAT ou desafio ACME inacessível | `dig`/DNS público, `curl` externo, `certbot certificates`, logs de Certbot | Use domínio sob controle e IP correto; permita temporariamente o método ACME; siga instruções atuais; para `.test` use CA privada, nunca solicite certificado público. |
| Atualização de plugin/core não funciona | Arquivos pertencem a root e Apache não tem escrita (política intencional) | Painel WordPress, permissões e logs | Faça deployment administrativo controlado, backup e manutenção; não altere toda árvore para `apache`/`777`. |
| Tela branca/erro 500 após plugin ou atualização | Fatal PHP, incompatibilidade ou limite de recursos | Logs Apache/PHP-FPM; `journalctl`; Saúde do site | Reverta plugin/tema ou restaure backup, atualize dependências compatíveis, habilite log temporário sem exposição pública e desative debug ao concluir. |

## 10. Checklist de conclusão

- [x] VM é AlmaLinux 9 x86_64 atualizado; CentOS Linux 7 não foi usado como plataforma operacional.
- [x] PHP instalado está em versão oficialmente recomendada e ainda suportada; extensões exigidas estão carregadas.
- [x] MariaDB instalado é 10.11+ (ou MySQL 8.4+); versão foi confirmada no servidor real.
- [x] `httpd`, `php-fpm`, `mariadb` e `firewalld` estão ativos e habilitados.
- [x] Banco `wordpress` e usuário `wpapp@localhost` foram criados com privilégio apenas no schema necessário.
- [x] Pacote foi obtido por HTTPS de WordPress.org, tar validado e checksum/verificação oficial aplicada quando disponível para versão exata; limitação de assinatura ficou registrada.
- [x] Arquivos estão em `/srv/www/wp.exemplo.test/public`; core não é gravável pelo Apache; uploads é a única área gravável necessária.
- [x] `wp-config.php` contém senha e oito salts exclusivos, não contém placeholders, possui modo `0640` e não é gravável por Apache.
- [x] SELinux continua `Enforcing` com contextos web persistentes corretos; não foi desativado.
- [x] Apache VirtualHost passa em `httpd -t`, DNS/hosts aponta ao IP correto e vhost responde pelo hostname.
- [x] Firewalld permite somente HTTP/HTTPS conforme necessidade; MariaDB 3306 não está exposto.
- [x] HTTPS público só foi ativado com domínio público validável e certificado ACME válido; laboratório está identificado como tal.
- [x] Instalador concluiu; login administrativo forte, MFA quando disponível, links permanentes e upload foram testados.
- [x] Plugins/temas são de origem confiável, removidos componentes não usados e processo de atualização definido.
- [x] Backup inclui arquivos e banco, cópia está fora da VM e restauração foi testada.
- [x] Logs, monitoramento de espaço/serviços e procedimento de resposta a falhas estão acessíveis à equipe autorizada.

## 11. Referências

As versões e URLs de download podem mudar. Revise os requisitos e instruções oficiais antes de cada nova implantação. Para instalações de produção, fixe versões e repositórios em processo de mudança, mantenha inventário de componentes e monitore boletins de segurança.

- https://wordpress.org/about/requirements/ "WordPress — Requirements"  
- https://httpd.apache.org/docs/2.4/vhosts/name-based.html "Apache HTTP Server 2.4 — Name-based Virtual Host Support"  
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index "Red Hat Enterprise Linux 9 — Using SELinux"  
- https://www.php.net/supported-versions.php "PHP — Supported Versions"  
- https://wiki.almalinux.org/release-notes/ "AlmaLinux OS — Release Notes and Support Lifecycle"  
- https://www.centos.org/centos-linux-eol/ "The CentOS Project — CentOS Linux EOL"  
- https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/installing-mariadb/binary-packages/rpm/yum "MariaDB — Installing MariaDB with yum/dnf"  
- https://developer.wordpress.org/advanced-administration/before-install/howto-install/ "WordPress Developer Resources — How to install WordPress"  
- https://api.wordpress.org/core/checksums/1.0/ "WordPress.org — Core Checksums API"  
- https://api.wordpress.org/secret-key/1.1/salt/ "WordPress.org — Secret Key and Salt Generator"  
- https://certbot.eff.org/instructions "EFF — Certbot Instructions"  
- https://developer.wordpress.org/advanced-administration/security/hardening/ "WordPress Developer Resources — Hardening WordPress"  
- https://developer.wordpress.org/advanced-administration/security/backup/ "WordPress Developer Resources — Backups"  
- https://rpms.remirepo.net/ "Remi's RPM repository — Enterprise Linux packages"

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
