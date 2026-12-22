# Capítulo 10 — Aplicação de teste PHP e base de dados

**Data de elaboração:** 2026-12-04  
**Projeto:** Virtualização com Oracle VM VirtualBox  
**Servidor:** `LAMP-SRV01` (VM x86_64; hospedeiro Windows 10/11; VirtualBox)  
**Linha principal deste procedimento:** AlmaLinux 9  
**Domínio de laboratório:** `wp.exemplo.test` (placeholder; não é domínio público)  
**IP ilustrativo:** `192.168.10.100` (substitua pelo endereço efetivamente roteável no seu laboratório)

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos e arquitetura](#2-conceitos-e-arquitetura)
3. [Requisitos e pré-requisitos](#3-requisitos-e-pré-requisitos)
4. [Planejamento](#4-planejamento)
5. [Procedimento operacional](#5-procedimento-operacional)
   - [5.1 Confirmar a plataforma e os serviços](#51-confirmar-a-plataforma-e-os-serviços)
   - [5.2 Preparar a base, a tabela e os privilégios](#52-preparar-a-base-a-tabela-e-os-privilégios)
   - [5.3 Preparar o segredo fora da raiz web](#53-preparar-o-segredo-fora-da-raiz-web)
   - [5.4 Criar os quatro arquivos PHP](#54-criar-os-quatro-arquivos-php)
   - [5.5 Aplicar permissões e validar SELinux](#55-aplicar-permissões-e-validar-selinux)
   - [5.6 Testar localmente e pelo Windows](#56-testar-localmente-e-pelo-windows)
   - [5.7 Remover a página de diagnóstico](#57-remover-a-página-de-diagnóstico)
6. [Segurança e distinção entre laboratório e produção](#6-segurança-e-distinção-entre-laboratório-e-produção)
7. [Integração e fluxo](#7-integração-e-fluxo)
8. [Testes, validação e logs](#8-testes-validação-e-logs)
9. [Administração, manutenção, backup e restauro](#9-administração-manutenção-backup-e-restauro)
10. [Troubleshooting](#10-troubleshooting)
11. [Checklist de conclusão](#11-checklist-de-conclusão)
12. [Referências](#12-referências)

## 1. Identificação, objetivo e resultado

Este capítulo implementa uma aplicação PHP simples em `/var/www/html/` para confirmar, de ponta a ponta, o processamento PHP pelo Apache, a conectividade com MariaDB/MySQL e a leitura de registros por uma instrução SQL preparada com PDO. O procedimento inclui página inicial, página temporária de diagnóstico, módulo de conexão, página de consulta, dados de exemplo, privilégios restritos, controles SELinux, testes por navegador, Lynx e `curl`, inspeção de logs e remoção da página que expõe informações do runtime.

Ao concluir, `http://192.168.10.100/` mostra a aplicação; `teste-banco.php` exibe registros de uma tabela de demonstração sem imprimir credenciais ou mensagens técnicas; os erros detalhados permanecem nos logs do servidor. `info.php` é usado somente durante o diagnóstico e removido ao fim.

**Fora do escopo:** instalação inicial do VirtualBox, AlmaLinux, Apache/PHP/MariaDB e implantação WordPress. Espera-se que o capítulo anterior já tenha fornecido uma pilha LAMP funcional. Este capítulo não configura um VirtualHost WordPress nem substitui o procedimento de produção.

## 2. Conceitos e arquitetura

A requisição HTTP chega ao `httpd`; o handler PHP já instalado executa o arquivo `.php`. A aplicação inclui `conexao.php`, que carrega uma configuração privada fora do `DocumentRoot`, abre conexão PDO pelo driver `pdo_mysql` e devolve um objeto de conexão. `teste-banco.php` prepara `SELECT id, nome, email FROM clientes_teste ORDER BY id`, executa-o e escapa os valores ao inseri-los no HTML. Os parâmetros preparados são importantes quando valores variáveis entram numa consulta; nomes de tabela/coluna e fragmentos SQL não são substituídos por placeholders. [1] [2]

A credencial da aplicação não fica nos quatro arquivos do diretório público. Neste procedimento ela reside em `/etc/php-app-lab/db.php`, com leitura apenas pelo utilizador/grupo do serviço web e pelo root. O usuário SQL da aplicação é local, limitado ao banco `php_teste` e ao privilégio `SELECT`, suficiente para a página de demonstração. O cliente PHP conecta por TCP a `127.0.0.1:3306`, portanto o servidor deve aceitar conexão local e a política SELinux deve permitir que httpd conecte a banco.

```mermaid
flowchart LR
  W[Windows 10/11: navegador, Lynx ou curl] -->|HTTP TCP/80 pela rede da VM| A[AlmaLinux 9: httpd + PHP]
  A -->|PDO / pdo_mysql, TCP loopback 3306| D[(MariaDB/MySQL local)]
  A -->|erros internos| L[/var/log/httpd/error_log/]
  A -->|requisições| Q[/var/log/httpd/access_log/]
  C[/etc/php-app-lab/db.php<br/>fora do DocumentRoot/] --> A
```

O resultado demonstrado não autentica usuários finais, não fornece CSRF, autorização de negócio, TLS, paginação, limitação de taxa ou política de retenção de logs. É adequado a laboratório controlado, não é uma aplicação pronta para publicação.

## 3. Requisitos e pré-requisitos

- VM x86_64 chamada `LAMP-SRV01`, AlmaLinux 9 atualizado e usuário administrativo `adminlab` com `sudo`.
- Acesso de terminal à VM e privilégio root via `sudo` para criar diretórios, editar arquivos do sistema, aplicar política SELinux e configurar MariaDB. Os comandos SQL de criação devem ser executados como administrador do banco.
- Apache (`httpd`), PHP interpretado pelo servidor web, extensão `pdo_mysql` e MariaDB ou MySQL instalados e funcionais. A versão de PHP e os módulos disponíveis dependem dos repositórios habilitados e do fluxo de módulos da instalação; não se deve presumir uma versão minor específica. Verifique os pacotes candidatos nos repositórios AlmaLinux vigentes antes de instalar qualquer componente. [3]
- Serviço de banco acessível localmente em `127.0.0.1:3306`; banco de demonstração vazio ou reservado para este exercício.
- Pelo menos 1 vCPU e 1 GiB de RAM para a VM de laboratório com pilha já instalada; o consumo real depende do restante dos serviços. Espaço livre para pacotes, logs, dados e backup.
- Para teste no Windows, uma interface de rede da VM alcançável pelo hospedeiro (por exemplo, Host-Only ou Bridge, segundo o plano de rede). Em NAT padrão, acesso iniciado do hospedeiro à VM normalmente requer encaminhamento de porta; não presuma que o IP NAT da VM seja diretamente roteável. O capítulo usa o IP ilustrativo, não determina a topologia da rede.

**Compatibilidade de distribuição.** O procedimento efetivo abaixo é para AlmaLinux 9: usa `dnf`, `httpd`, `mariadb`, `firewalld`, `NetworkManager` e política SELinux da família RHEL. Pacotes PHP e versões exatas podem variar segundo os repositórios e módulos ativos; confirme o estado do sistema e a documentação dos repositórios antes de instalar. A documentação AlmaLinux descreve a implantação LAMP para versões 8/9, mas o presente capítulo não copia comandos de CentOS 7 nem supõe que pacotes de terceiros estejam habilitados. [3]

**CentOS Linux 7 — somente histórico.** O CentOS Linux 7 encerrou o ciclo de vida em 30-06-2024 e não recebe atualizações regulares de segurança. Não o use para um serviço exposto ou novo laboratório reproduzível. Se for necessário examinar uma instalação antiga, trate-a como sistema legado isolado, faça inventário e planeje migração; não habilite repositórios antigos para seguir comandos deste capítulo e não misture `yum`/configurações antigas com os passos AlmaLinux 9. [4]

## 4. Planejamento

| Elemento | Valor deste exercício |
|---|---|
| VM / sistema | `LAMP-SRV01`, AlmaLinux 9 x86_64 |
| Hospedeiro | Windows 10/11 com Oracle VM VirtualBox |
| Operador Linux | `adminlab` com `sudo` |
| Nome local ilustrativo | `wp.exemplo.test` |
| IP ilustrativo | `192.168.10.100/24`; confirmar se cabe na rede real |
| Raiz web | `/var/www/html` |
| Arquivos da aplicação | `index.php`, `info.php` (temporário), `conexao.php`, `teste-banco.php` |
| Configuração privada | `/etc/php-app-lab/db.php` |
| Banco/tabela | `php_teste.clientes_teste` |
| Conta SQL da aplicação | `'php_teste_app'@'localhost'`, apenas `SELECT` em `php_teste` |
| HTTP | TCP/80 apenas se necessário para o laboratório e restrito à rede confiável |
| MariaDB/MySQL | TCP/3306 apenas loopback nesta arquitetura; não abrir no firewall externo |
| Logs padrão AlmaLinux/httpd | `/var/log/httpd/access_log`, `/var/log/httpd/error_log` |

Confirme endereço/interface e listeners, em vez de alterar a rede neste capítulo:

```bash
# Executar na VM como adminlab; sudo eleva apenas os comandos de leitura privilegiada.
hostnamectl --static
ip -brief address
sudo ss -lntp | grep -E ':(80|3306)\b' || true
```

Esperado: hostname `LAMP-SRV01` (ou o nome já adotado), interface com IP da VM e listener HTTP. O banco pode aparecer em `127.0.0.1:3306`; se estiver em socket Unix, ajuste a arquitetura de conexão de modo deliberado em vez de abrir a porta publicamente. `wp.exemplo.test` é apenas convenção de exemplo e não é configurado pelo capítulo.

## 5. Procedimento operacional

### 5.1 Confirmar a plataforma e os serviços

No terminal da VM, como `adminlab`:

```bash
cat /etc/os-release
php -v
php -m | grep -E '^(PDO|pdo_mysql)$'
sudo dnf list --installed 'php*' httpd mariadb-server 2>/dev/null
sudo systemctl is-active httpd mariadb
sudo systemctl is-enabled httpd mariadb
```

`/etc/os-release` deve indicar AlmaLinux 9. A extensão `PDO` e o driver `pdo_mysql` devem constar na lista de módulos para o PHP CLI; confirme também a página de informação temporária e a execução web, pois CLI e serviço podem ter configurações diferentes. Se os serviços tiverem nomes diferentes por decisão consciente de usar MySQL em vez de MariaDB, confirme a unidade com `systemctl list-unit-files` e adapte somente o nome do serviço. Não execute instalação às cegas: a disponibilidade de pacotes e versões depende dos repositórios habilitados. Para consultar candidatos:

```bash
sudo dnf repolist
sudo dnf info php php-pdo php-mysqlnd httpd mariadb-server
```

Se o pacote do driver estiver ausente, identifique primeiro os repositórios oficiais ativos e a versão PHP escolhida. Em instalações AlmaLinux 9 que forneçam esses nomes nos repositórios habilitados, a instalação correspondente pode ser feita por `sudo dnf install php-pdo php-mysqlnd`; confira a transação antes de confirmá-la. Se o pacote candidato não existir ou alterar o stream PHP, pare e consulte as instruções oficiais do repositório utilizado. Após uma alteração de pacote, valide `php -m` e recarregue o serviço web:

```bash
sudo systemctl restart php-fpm httpd
sudo systemctl --no-pager --full status php-fpm httpd
```

Use este comando apenas se `php-fpm` estiver instalado e ativo na instalação LAMP; se PHP estiver integrado por outro handler, não invente uma unidade. `systemctl status` deve mostrar os serviços ativos sem falha. Em caso de erro, consulte `journalctl -u httpd -u php-fpm` e a configuração do handler já implantada.

### 5.2 Preparar a base, a tabela e os privilégios

Acesse o cliente como administrador do banco. Em MariaDB nas instalações AlmaLinux, o utilitário costuma chamar-se `mariadb`; em servidor MySQL use `mysql`. A opção `-p` solicita a credencial interativamente e evita colocá-la no comando ou no histórico. Não use `-pSENHA`.

```bash
# Executar na VM; adminlab chama o cliente, que solicita a senha do administrador do banco.
sudo mariadb -u root
```

Execute o SQL abaixo no prompt SQL. O exemplo usa `CREATE DATABASE IF NOT EXISTS`, mas a tabela abaixo é definida explicitamente. Os dados são fictícios. `CREATE USER` define conta local; `GRANT SELECT` concede somente leitura de objetos neste banco. Não conceda `ALL PRIVILEGES`, `GRANT OPTION` ou acesso global ao usuário da aplicação. A sintaxe `GRANT` e o escopo por banco são documentados pelo MariaDB. [5]

```sql
CREATE DATABASE IF NOT EXISTS php_teste
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS php_teste.clientes_teste (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  nome VARCHAR(100) NOT NULL,
  email VARCHAR(190) NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_clientes_teste_email (email)
) ENGINE=InnoDB;

INSERT INTO php_teste.clientes_teste (nome, email)
VALUES
  ('Ana Exemplo', 'ana@example.test'),
  ('Bruno Demonstração', 'bruno@example.test')
ON DUPLICATE KEY UPDATE nome = VALUES(nome);

CREATE USER IF NOT EXISTS 'php_teste_app'@'localhost'
  IDENTIFIED BY 'TROQUE-ESTE-VALOR-POR-SEGREDO-ALEATORIO';

GRANT SELECT ON php_teste.* TO 'php_teste_app'@'localhost';
SHOW GRANTS FOR 'php_teste_app'@'localhost';
SELECT id, nome, email FROM php_teste.clientes_teste ORDER BY id;
```

**Importante sobre o placeholder SQL:** substitua o valor de `IDENTIFIED BY` por uma senha aleatória exclusiva antes de executar. Não reutilize a string de exemplo, não cole senha real em terminal registrado e não guarde-a neste Markdown. Se a conta já existir com senha diferente, `CREATE USER IF NOT EXISTS` não a redefine; redefina-a interativamente conforme a versão do servidor e políticas locais, ou remova/recrie a conta somente depois de verificar dependências. O resultado de `SHOW GRANTS` deve listar o privilégio de leitura do banco `php_teste`, sem privilégio global.

Saia do cliente SQL:

```sql
EXIT;
```

Validação opcional de acesso como usuário da aplicação; o utilitário pode solicitar senha interativamente. A consulta deve retornar as duas linhas de exemplo. Não use a senha embutida no comando:

```bash
mariadb -u php_teste_app -p -h 127.0.0.1 php_teste \
  -e 'SELECT id, nome, email FROM clientes_teste ORDER BY id;'
```

A conta MariaDB `'... '@'localhost'` pode corresponder a conexões locais por socket e, conforme resolução/configuração do cliente, não necessariamente à conexão TCP para `127.0.0.1`. Se a validação TCP falhar embora socket funcione, examine `SELECT USER(), CURRENT_USER();`, contas existentes e o binding local. Não crie uma conta `'%'` nem abra TCP/3306 para a rede apenas para contornar essa diferença. Crie uma conta host-específica apropriada para o loopback, com senha própria, e conceda somente `SELECT` em `php_teste`; valide `SHOW GRANTS`. No presente exemplo, a configuração web usa TCP loopback para deixar explícito o tráfego testado.

### 5.3 Preparar o segredo fora da raiz web

Crie diretório privado fora de `/var/www/html`, com root como proprietário e grupo `apache` para leitura do processo web. Execute como `adminlab`:

```bash
sudo install -d -o root -g apache -m 0750 /etc/php-app-lab
sudo vi /etc/php-app-lab/db.php
```

No editor, substitua a senha de demonstração pela mesma senha aleatória cadastrada no banco. Salve o arquivo com este conteúdo PHP completo:

```php
<?php
declare(strict_types=1);

return [
    'dsn' => 'mysql:host=127.0.0.1;port=3306;dbname=php_teste;charset=utf8mb4',
    'username' => 'php_teste_app',
    'password' => 'SUBSTITUA-PELA-SENHA-ALEATORIA-EXCLUSIVA',
];
```

Depois de salvar, garanta modo e contexto SELinux. `httpd_sys_content_t` é tipo de conteúdo somente leitura adequado para o processo web ler a configuração; não configure a aplicação para escrever nesse diretório. Se `semanage` não estiver instalado, identifique primeiro o pacote fornecido pelos repositórios AlmaLinux habilitados (`policycoreutils-python-utils` é o nome usual na família EL9, mas a disponibilidade deve ser confirmada). [6]

```bash
sudo chown root:apache /etc/php-app-lab/db.php
sudo chmod 0640 /etc/php-app-lab/db.php
sudo semanage fcontext -a -t httpd_sys_content_t '/etc/php-app-lab(/.*)?'
sudo restorecon -Rv /etc/php-app-lab
sudo ls -ldZ /etc/php-app-lab
sudo ls -lZ /etc/php-app-lab/db.php
```

Se a regra `fcontext` já existir, não repita `-a` sem necessidade: consulte `semanage fcontext -l | grep php-app-lab` e use `semanage fcontext -m` para modificar uma regra já cadastrada. O modo esperado é diretório `drwxr-x--- root apache`, arquivo `-rw-r----- root apache`, com contexto que contenha `httpd_sys_content_t`. A conta `apache` deve conseguir ler o arquivo, mas usuários comuns não devem ter leitura. Confirme SELinux em `getenforce`; a recomendação é manter `Enforcing`, não desativá-lo para resolver falhas.

### 5.4 Criar os quatro arquivos PHP

Todos os arquivos públicos pertencem a `root:apache`, são legíveis pelo serviço e não graváveis pelo processo web. Crie-os com `sudo tee`, que substitui o arquivo integralmente. Cada bloco é executado na VM como `adminlab`; `sudo` escreve como root. O operador pode usar `cat` e heredoc para reproduzir o conteúdo exato.

**Arquivo `/var/www/html/index.php`:** página inicial, apresenta links para a consulta e informa que a verificação de dados é controlada.

```bash
sudo tee /var/www/html/index.php >/dev/null <<'PHP'
<?php
declare(strict_types=1);

header('Content-Type: text/html; charset=UTF-8');
?>
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Aplicação PHP de teste — LAMP-SRV01</title>
</head>
<body>
  <main>
    <h1>Aplicação PHP de teste</h1>
    <p>O interpretador PHP processou esta página.</p>
    <p><a href="/teste-banco.php">Testar leitura do banco de dados</a></p>
    <p>A página de informações do PHP é temporária e deve ser removida após o diagnóstico.</p>
  </main>
</body>
</html>
PHP
```

**Arquivo `/var/www/html/info.php`:** diagnóstico temporário. `phpinfo()` divulga versão, módulos, caminhos e parâmetros de compilação/configuração; não deve permanecer acessível publicamente. [7]

```bash
sudo tee /var/www/html/info.php >/dev/null <<'PHP'
<?php
declare(strict_types=1);

phpinfo();
PHP
```

**Arquivo `/var/www/html/conexao.php`:** inclui a configuração privada e cria PDO. O `catch` não imprime exceção nem credenciais; registra detalhe no error log PHP/Apache e devolve mensagem genérica para o chamador. `PDO::ERRMODE_EXCEPTION` permite fluxo de erro estruturado e é o padrão a partir de PHP 8.0, mas é definido explicitamente para tornar o comportamento claro. [2]

```bash
sudo tee /var/www/html/conexao.php >/dev/null <<'PHP'
<?php
declare(strict_types=1);

function abrirConexao(): PDO
{
    $configuracao = require '/etc/php-app-lab/db.php';

    try {
        return new PDO(
            $configuracao['dsn'],
            $configuracao['username'],
            $configuracao['password'],
            [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES => false,
            ]
        );
    } catch (Throwable $erro) {
        error_log('Falha ao conectar ao banco na aplicação de teste: ' . $erro->getMessage());
        throw new RuntimeException('Não foi possível acessar o banco de dados. Consulte o administrador.');
    }
}
PHP
```

A mensagem da exceção original é destinada apenas ao log protegido. Em produção, avalie o volume e o conteúdo dos logs e evite gravar dados sensíveis fornecidos por clientes. O PDO MySQL pode suportar prepared statements nativos; `ATTR_EMULATE_PREPARES` é desativado para solicitar preparação nativa quando suportada pelo driver/servidor. A instrução deste exercício não aceita parâmetros externos, mas permanece preparada para exemplificar o padrão seguro. [1] [8]

**Arquivo `/var/www/html/teste-banco.php`:** conecta, prepara e executa leitura; escapa cada campo com `htmlspecialchars` antes de imprimir. Uma exceção não controlada pela camada de conexão também é tratada com erro genérico e log.

```bash
sudo tee /var/www/html/teste-banco.php >/dev/null <<'PHP'
<?php
declare(strict_types=1);

require_once __DIR__ . '/conexao.php';
header('Content-Type: text/html; charset=UTF-8');

try {
    $pdo = abrirConexao();
    $consulta = $pdo->prepare(
        'SELECT id, nome, email FROM clientes_teste ORDER BY id'
    );
    $consulta->execute();
    $clientes = $consulta->fetchAll();
} catch (Throwable $erro) {
    error_log('Falha na consulta da aplicação de teste: ' . $erro->getMessage());
    http_response_code(500);
    $mensagemErro = 'Não foi possível concluir a consulta. Consulte o administrador.';
    $clientes = [];
}
?>
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Teste da conexão PDO</title>
</head>
<body>
  <main>
    <h1>Teste da conexão PDO</h1>
    <?php if (isset($mensagemErro)): ?>
      <p role="alert"><?= htmlspecialchars($mensagemErro, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8') ?></p>
    <?php else: ?>
      <p>Conexão e consulta concluídas. Registros encontrados: <?= count($clientes) ?>.</p>
      <?php if ($clientes === []): ?>
        <p>A consulta funcionou, mas a tabela ainda não contém registros.</p>
      <?php else: ?>
        <table>
          <thead><tr><th>ID</th><th>Nome</th><th>E-mail</th></tr></thead>
          <tbody>
          <?php foreach ($clientes as $cliente): ?>
            <tr>
              <td><?= (int) $cliente['id'] ?></td>
              <td><?= htmlspecialchars((string) $cliente['nome'], ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8') ?></td>
              <td><?= htmlspecialchars((string) $cliente['email'], ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8') ?></td>
            </tr>
          <?php endforeach; ?>
          </tbody>
        </table>
      <?php endif; ?>
    <?php endif; ?>
    <p><a href="/">Voltar ao início</a></p>
  </main>
</body>
</html>
PHP
```

A instrução SQL é constante e parametrizada por `PDO::prepare()`/`execute()`; não concatene dados recebidos do navegador ao SQL. Se posteriormente adicionar filtro, use placeholder nomeado único ou `?` e forneça valor em `execute()`. Faça validação de entrada no servidor e mantenha escape HTML de saída, pois prepared statements não evitam XSS. [1]

### 5.5 Aplicar permissões e validar SELinux

Como `adminlab` na VM:

```bash
sudo chown root:apache /var/www/html/index.php /var/www/html/info.php \
  /var/www/html/conexao.php /var/www/html/teste-banco.php
sudo chmod 0644 /var/www/html/index.php /var/www/html/info.php \
  /var/www/html/conexao.php /var/www/html/teste-banco.php
sudo restorecon -v /var/www/html/index.php /var/www/html/info.php \
  /var/www/html/conexao.php /var/www/html/teste-banco.php
sudo ls -lZ /var/www/html/{index.php,info.php,conexao.php,teste-banco.php}
```

Resultado esperado: arquivos `root:apache`, modo `0644` e rótulo SELinux padrão web, normalmente `httpd_sys_content_t`. O modo 0644 permite leitura pública no sistema de arquivos, mas não escrita; não coloque segredos nesses arquivos. Verifique a configuração PHP sem expor o segredo:

```bash
sudo -u apache test -r /etc/php-app-lab/db.php && echo 'Configuração privada legível pelo Apache'
php -l /var/www/html/index.php
php -l /var/www/html/conexao.php
php -l /var/www/html/teste-banco.php
```

`php -l` verifica sintaxe CLI, não comprova execução pelo Apache; saída esperada `No syntax errors detected`. `info.php` também pode ser validado por `php -l` antes de removê-lo.

Como o DSN usa TCP loopback, verifique SELinux. Se `getenforce` exibir `Enforcing` e houver AVC negando comunicação httpd→banco, inspecione primeiro os registros. Na política RHEL/AlmaLinux, `httpd_can_network_connect_db` controla conexão de scripts/servidores web a bancos de dados por rede. Ative apenas se esta aplicação realmente usa TCP e após avaliar a política; a alteração persistente amplia a permissão do domínio httpd, portanto documente-a. [6]

```bash
getenforce
sudo getsebool httpd_can_network_connect_db
sudo ausearch -m AVC -ts recent
```

Somente se houver necessidade confirmada e política organizacional aprovar:

```bash
sudo setsebool -P httpd_can_network_connect_db on
sudo getsebool httpd_can_network_connect_db
```

O resultado esperado é `httpd_can_network_connect_db --> on`. Não use `setenforce 0` como correção. `ausearch` pode não estar disponível sem os utilitários de auditoria; se ausente, consulte o journal/auditd instalado e os logs SELinux, sem desativar a proteção. Rótulos SELinux inadequados em arquivo privado podem bloquear leitura; corrija com `semanage fcontext` e `restorecon`, não com `chcon` como solução persistente. [6]

### 5.6 Testar localmente e pelo Windows

1. **Validar sintaxe e serviços.** Já foram executados `php -l` e verificações de serviço. Confirme se o `httpd` responde localmente:

```bash
curl --fail --show-error --include http://127.0.0.1/
curl --fail --show-error --include http://127.0.0.1/teste-banco.php
```

Esperado: HTTP `200`, página inicial interpretada e mensagem de conexão concluída com os registros fictícios. A resposta HTML deve conter o resultado, não o código-fonte PHP nem a senha.

2. **Diagnosticar PHP temporariamente.** Navegue para `http://192.168.10.100/info.php` somente a partir de rede de laboratório restrita. A página deve informar a versão PHP e listar PDO/driver MySQL. `phpinfo()` também revela detalhes de configuração; remova-a assim que concluir o teste. [7]

3. **Testar com Lynx na VM.** Se Lynx já estiver instalado pelo capítulo de ferramentas:

```bash
lynx -dump http://127.0.0.1/
lynx -dump http://127.0.0.1/teste-banco.php
```

Esperado: título, mensagem de consulta e nomes/e-mails de exemplo em texto. Lynx é útil para confirmação HTTP sem navegador gráfico, mas não substitui a inspeção de cabeçalhos ou logs.

4. **Testar do Windows.** Em navegador, acesse `http://192.168.10.100/` e `http://192.168.10.100/teste-banco.php`. Se `wp.exemplo.test` for usado, configure resolução somente no laboratório, por exemplo, entrada `192.168.10.100 wp.exemplo.test` no arquivo de hosts do Windows, em `C:\Windows\System32\drivers\etc\hosts`, editado com privilégios administrativos. Não publique esse nome como DNS público. Para evitar alteração de DNS, use o IP diretamente.

5. **Testar com curl do Windows ou de outra máquina Linux:**

```bash
curl --fail --show-error --include http://192.168.10.100/
curl --fail --show-error --include http://192.168.10.100/teste-banco.php
```

Se a conexão remota falhar, verifique endereço e modo de rede VirtualBox, rota, serviço `httpd` e firewall do AlmaLinux. Use `firewall-cmd` somente se a política de rede exigir HTTP de uma origem autorizada; restrinja a origem confiável quando possível. Não abra MariaDB/3306 para o Windows: a aplicação e banco residem na mesma VM. A gestão de regras/firewall e as particularidades de NAT/Bridge/Host-Only pertencem ao plano de rede definido nos capítulos correspondentes.

### 5.7 Remover a página de diagnóstico

Depois de confirmar versão, driver e funcionamento, remova `info.php`. Não deixe página `phpinfo()` publicada. Execute como `adminlab`:

```bash
sudo rm -f /var/www/html/info.php
sudo test ! -e /var/www/html/info.php && echo 'info.php removido'
curl --silent --output /dev/null --write-out '%{http_code}\n' http://127.0.0.1/info.php
```

Resultado esperado: mensagem de remoção e resposta HTTP `404`. Se a página continuar aparecendo por cache/proxy, faça nova requisição diretamente ao servidor e confirme o caminho solicitado nos logs. `rm -f` é destrutivo; aqui remove apenas a página temporária, mas confira o caminho antes de executá-lo.

## 6. Segurança e distinção entre laboratório e produção

- **Segredos:** nenhuma senha real neste documento. A senha do banco deve ser aleatória, exclusiva e armazenada em `/etc/php-app-lab/db.php`, protegida por proprietário root e grupo apache, fora do DocumentRoot. Não use senha em linha de comando, URL, repositório Git, captura de tela ou arquivo de log. Rotacione a senha ao finalizar o laboratório se foi compartilhada ou exposta.
- **Privilégios mínimos:** o usuário SQL não é root e recebe apenas `SELECT` no banco de teste. Se a aplicação evoluir para escrita, conceda apenas operações necessárias e no escopo estritamente necessário; avalie usuários separados por serviço. `SHOW GRANTS` valida privilégios efetivos. [5]
- **Arquivos:** o processo Apache não deve escrever código PHP. Não atribua `chown -R apache:apache /var/www/html` indiscriminadamente. Evite permissões `0777`. Código público é somente leitura para o serviço. Proteja a pasta `/etc/php-app-lab` e confirme proprietário, modo e rótulo SELinux.
- **Erros:** `display_errors` deve estar desligado em contexto de produção. O código apresenta mensagem genérica e registra detalhe interno; proteja e retenha logs adequadamente. Nunca imprimir `PDOException`, stack trace, DSN, usuário ou senha ao navegador. PHP oferece modos de erro PDO; as exceções devem ser capturadas e tratadas de forma segura. [2]
- **Diagnóstico:** `info.php` não é página de saúde permanente; remover após teste. Não divulgar versões, configurações ou extensões sem necessidade. [7]
- **Rede:** HTTP sem TLS é aceitável apenas em rede isolada de laboratório sem credenciais de usuário final. Em produção, use HTTPS válido, firewall restritivo e exposição apenas dos serviços necessários. Não exponha MariaDB na rede nem publique SSH/Webmin ou outros serviços administrativos sem VPN/ACL/autenticação forte e justificativa operacional.
- **Atualizações:** AlmaLinux 9 recebe manutenção segundo a política de ciclo de vida do projeto; aplique atualizações testadas e consulte fontes oficiais atuais. PHP e componentes possuem calendários próprios, e a disponibilidade de stream/pacote varia conforme repositório. [3] CentOS Linux 7 é EOL e não deve ser tratado como plataforma suportada. [4]
- **Laboratório versus produção:** registros, domínio `.test`, acesso HTTP, teste `phpinfo()` e credencial ilustrativa servem exclusivamente à validação. Em produção, use cofre de segredos ou mecanismo equivalente, TLS, monitoramento, política de retenção/rotação, revisão de código, controle de acesso, backups verificados e arquitetura de configuração aprovada. O arquivo de demonstração não implementa autenticação/autorização de negócio.

## 7. Integração e fluxo

1. Cliente Windows ou ferramenta local envia `GET /teste-banco.php` ao `httpd` pela porta TCP/80 (ou HTTPS/443 se TLS já estiver configurado fora deste capítulo).
2. O handler PHP executa o arquivo sob a identidade do serviço (normalmente `apache` ou pool PHP-FPM configurado).
3. `require_once` carrega `conexao.php`; este carrega a configuração protegida em `/etc/php-app-lab/db.php`.
4. PDO usa `pdo_mysql`, abre conexão TCP a `127.0.0.1:3306` e autentica a conta SQL configurada. A política SELinux, se enforcing, precisa permitir acesso ao segredo e conexão de rede local conforme o desenho adotado.
5. O usuário SQL executa somente a consulta `SELECT` em `php_teste.clientes_teste`. HTML renderizado escapa dados antes de exibi-los.
6. O `httpd` grava requisição em access log e erros técnicos em error log; mensagens detalhadas não vão para o cliente. Os logs padrão AlmaLinux/httpd ficam normalmente em `/var/log/httpd/`; confirme diretivas locais. Apache documenta o papel dos logs de acesso e erro e recomenda controlar o acesso aos arquivos de log. [9]

## 8. Testes, validação e logs

| Verificação | Comando/ação | Critério de aprovação |
|---|---|---|
| Sistema alvo | `cat /etc/os-release` | AlmaLinux 9, não CentOS 7 |
| PHP e driver | `php -v`; `php -m` | PHP instalado; `PDO` e `pdo_mysql` presentes |
| Sintaxe | `php -l` em arquivos existentes | Sem erros de sintaxe |
| HTTP local | `curl -i http://127.0.0.1/` | `200`, HTML processado |
| Consulta | `curl -i http://127.0.0.1/teste-banco.php` | `200`, conexão bem-sucedida e dados de exemplo |
| Exposição indevida | procurar resposta por credenciais/stack trace | Nenhuma credencial, exceção ou fonte PHP enviada |
| Navegador Windows | abrir URL/IP da VM | Mesma aplicação acessível na rede prevista |
| Lynx | `lynx -dump URL` | Texto da página e resultados legíveis |
| Banco | `mariadb -u php_teste_app -p -h 127.0.0.1 php_teste -e 'SHOW TABLES;'` | Acesso restrito e tabela visível |
| Privilégios | `SHOW GRANTS FOR 'php_teste_app'@'localhost';` | Somente leitura de `php_teste` |
| SELinux | `getenforce`; `ls -lZ` | `Enforcing` recomendado; rótulos web apropriados |
| Remoção do diagnóstico | consultar `/info.php` após exclusão | `404`, não há arquivo local |

Inspecione logs em outra sessão SSH durante o teste. Usuário: `adminlab`; `sudo` necessário para logs protegidos.

```bash
sudo tail -n 100 /var/log/httpd/error_log
sudo tail -n 100 /var/log/httpd/access_log
sudo journalctl -u httpd --since '15 minutes ago' --no-pager
sudo journalctl -u php-fpm --since '15 minutes ago' --no-pager
```

Use somente o comando `journalctl -u php-fpm` se esse serviço existir. O access log registra status HTTP e caminho; o error log normalmente é a primeira fonte para falhas de inicialização ou operação. Apache alerta que logs podem conter entradas derivadas de dados do cliente e devem ter acesso controlado. [9]

Para associar requisição a log, gere uma chamada e consulte o final do access log:

```bash
curl --silent --output /dev/null --write-out 'HTTP %{http_code}\n' \
  http://127.0.0.1/teste-banco.php
sudo tail -n 5 /var/log/httpd/access_log
```

Aprovação final: `200` para início e consulta; `404` após remoção de `info.php`; registros aparecem escapados; falhas não expõem segredos; logs não indicam erros inesperados. O teste da aplicação não substitui teste de firewall, TLS, carga ou segurança de produção.

## 9. Administração, manutenção, backup e restauro

**Serviço web:** os procedimentos de ciclo de serviço usam systemd na linha AlmaLinux. Execute como `adminlab` com `sudo`.

```bash
sudo systemctl status httpd
sudo systemctl reload httpd
sudo systemctl restart httpd
sudo systemctl stop httpd
sudo systemctl start httpd
```

`reload` reaplica configuração quando suportado; `restart` reinicia o processo. Não reinicie sem motivo em horário de serviço. Neste capítulo, edição de PHP não exige reiniciar normalmente o Apache, embora alterações de módulos/configuração do handler possam exigir reinício/reload conforme o setup PHP-FPM/mod_php.

**Backup de dados da demonstração.** Para backups consistentes e portáveis, use utilitário do servidor, proteja o arquivo de saída e transfira-o para armazenamento de backup seguro fora da VM. O comando abaixo solicita senha SQL e grava dump no caminho escolhido; use usuário de backup com permissões de leitura apropriadas, ou procedimento aprovado pelo administrador do banco. Não use a conta de runtime com privilégios ampliados para a aplicação.

```bash
install -d -m 0700 "$HOME/backup-php-teste"
mariadb-dump -u root -p --databases php_teste \
  > "$HOME/backup-php-teste/php_teste-$(date +%F).sql"
chmod 0600 "$HOME"/backup-php-teste/*.sql
```

A execução sem `sudo` pressupõe que root do MariaDB possa autenticar o usuário Linux por socket na instalação; caso contrário, use o método administrativo local aprovado (por exemplo, `sudo mariadb-dump` quando a autenticação socket assim permitir) ou uma conta de backup dedicada. Confirme o nome do utilitário (`mariadb-dump` ou `mysqldump`) disponível no pacote instalado. Revise o status do comando e tamanho do dump; não assuma sucesso apenas pela existência do arquivo.

**Restauro de demonstração:** restaure apenas em instância/banco de teste, ciente de que dump completo pode recriar ou alterar objetos. Confirme o arquivo antes de executar; operação requer autenticação privilegiada.

```bash
mariadb -u root -p < "$HOME/backup-php-teste/ARQUIVO-VALIDADO.sql"
```

Substitua `ARQUIVO-VALIDADO.sql` pelo nome existente após conferir `ls -l`. Para restaurar apenas objetos/dados, planeje o alvo e valide em ambiente isolado antes; nunca sobreponha banco de produção sem plano, backup recente e autorização. Após backup/restauro, valide a consulta e os privilégios do usuário de runtime. Mantenha também backup seguro do arquivo de configuração privada por canal autorizado, sem incluí-lo em backup público ou repositório de código.

**Manutenção preventiva:** revisar atualizações do AlmaLinux e PHP; confirmar suporte do stream escolhido; acompanhar espaço e rotação dos logs; testar restauração; revisar `SHOW GRANTS`; conferir contexto SELinux e modo de arquivos; manter `info.php` ausente; verificar se o banco escuta somente no endereço planejado. Pacotes e versões podem mudar, por isso consulte as páginas oficiais no dia da atualização. [3]

## 10. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Navegador mostra código PHP como texto ou baixa o arquivo | Handler PHP ausente/desconfigurado; serviço web não está processando PHP | `curl -i` e `sudo tail -n 100 /var/log/httpd/error_log`; conferir handler e pacotes instalados | Corrigir a integração PHP já definida no capítulo LAMP; verificar pacotes/repositórios com `dnf info`; reiniciar/recarregar o serviço apropriado. Não deixar aplicação acessível enquanto PHP não for interpretado. |
| Página retorna HTTP 500 sem detalhe | Erro PHP, configuração inacessível, exceção PDO ou política SELinux | Examinar `error_log`, `journalctl -u httpd`, `php -l`, `ls -lZ /etc/php-app-lab/db.php`, `ausearch -m AVC -ts recent` | Corrigir a causa indicada nos logs; manter `display_errors` desligado para clientes; não tornar a mensagem técnica pública. |
| `could not find driver` | `pdo_mysql` ausente no PHP usado pelo Apache | `php -m`; abrir temporariamente `info.php` apenas na rede confiável e verificar PDO drivers | Instalar/ativar driver compatível a partir dos repositórios aprovados; confirmar que PHP CLI e PHP web usam a configuração esperada; reiniciar handler se necessário. |
| `Access denied for user` | Senha não coincide, host SQL não corresponde ou grant insuficiente | Testar cliente `mariadb -u php_teste_app -p -h 127.0.0.1`; consultar `SELECT USER(), CURRENT_USER();` e `SHOW GRANTS` como admin | Sincronizar segredo protegido e senha SQL; criar conta host-específica para o loopback se necessário; conceder apenas `SELECT` no banco de teste. Não usar host `%` nem root. |
| Conexão recusada em `127.0.0.1:3306` | Serviço MariaDB parado, bind diferente ou porta local indisponível | `systemctl status mariadb`; `ss -lntp`; `journalctl -u mariadb` | Iniciar/corrigir o serviço e configuração de bind local segundo a arquitetura. Não abrir 3306 no firewall público para contornar problema. |
| SELinux impede leitura do arquivo privado | Label incorreto ou política SELinux | `getenforce`; `ls -lZ`; `sudo ausearch -m AVC -ts recent` | Aplicar regra persistente correta com `semanage fcontext`, executar `restorecon`, testar leitura pelo usuário do serviço. Não desativar SELinux nem aplicar `chcon` como solução definitiva. |
| SELinux bloqueia conexão DB | Aplicação usa TCP loopback e boolean/política nega conexão | Examinar AVC; `getsebool httpd_can_network_connect_db`; testar DB local | Aprovar e ativar o boolean somente se requerido pelo desenho; manter Enforcing. Se for possível usar conexão local suportada sem ampliar política, avalie essa opção conforme configuração instalada. |
| SQL executa, mas não mostra registros | Tabela vazia, banco errado ou dados não foram inseridos | Consultar tabela como administrador e conferir banco/contagem | Executar o SQL de exemplo uma vez; confirmar que DSN usa `php_teste`; preservar a tabela existente antes de reinserir dados. |
| HTTP local funciona, Windows não alcança | VM em NAT sem port forwarding; firewall, IP/rota incorretos ou serviço escutando apenas loopback | No servidor: `ip -brief address`, `ss -lntp`, `firewall-cmd --list-all`; no Windows testar rota/conectividade | Corrigir topologia VirtualBox/rota conforme capítulo de rede; se NAT, configurar encaminhamento conscientemente ou usar Host-Only/Bridge; liberar apenas HTTP de rede confiável se aprovado. |
| `info.php` continua acessível após exclusão | Cache, proxy, exclusão do caminho errado ou outro DocumentRoot | `test -e /var/www/html/info.php`; verificar access log, URL e VirtualHost | Remover arquivo do DocumentRoot correto, testar diretamente o servidor sem proxy; confirmar resposta 404. |
| `php -l` passa, mas a aplicação falha | CLI difere do PHP usado no Apache, extensão ausente no handler ou permissões/SELinux | Comparar módulos por `info.php` temporário e inspecionar logs web | Corrigir instalação/configuração do PHP web; executar teste HTTP real. Remover novamente `info.php` ao encerrar. |

## 11. Checklist de conclusão

- [x] Confirmei AlmaLinux 9 x86_64 e não misturei comandos de CentOS 7.
- [x] Verifiquei o estado do Apache, PHP, driver `pdo_mysql` e banco antes de alterar pacotes.
- [x] Criei o banco `php_teste`, tabela `clientes_teste` e dados fictícios.
- [x] Criei usuário SQL não administrativo e validei `SHOW GRANTS` com privilégio restrito.
- [x] Armazenei a credencial real apenas em `/etc/php-app-lab/db.php`, fora do DocumentRoot, com modo/contexto corretos.
- [x] Criei `/var/www/html/index.php`, `info.php`, `conexao.php` e `teste-banco.php` com os conteúdos completos indicados.
- [x] Validei sintaxe, permissões `root:apache` e rótulos SELinux; mantive SELinux enforcing.
- [x] Testei aplicação via HTTP local, navegador Windows e Lynx/curl conforme disponibilidade.
- [x] Confirmei que HTML escapa dados e erros ao cliente não expõem segredo, SQL interno ou stack trace.
- [x] Inspecionei logs de acesso/erro e resolvi avisos inesperados.
- [x] Apaguei `/var/www/html/info.php` e confirmei resposta HTTP 404.
- [x] Não expus MariaDB/3306 nem serviços administrativos à rede sem necessidade.
- [x] Se fiz backup/restauro, validei o dump, protegi o arquivo e testei em ambiente adequado.

## 12. Referências

Versões, pacotes, módulos PHP e disponibilidade em repositórios podem mudar. Este capítulo tem data de elaboração 2026-12-04; confirme a documentação oficial no momento da implantação e use a versão compatível com a distribuição/repositório efetivamente habilitado.

- https://www.php.net/manual/en/pdo.prepare.php "PHP Manual — PDO::prepare"
- https://www.php.net/manual/en/pdo.error-handling.php "PHP Manual — Errors and error handling"
- https://wiki.almalinux.org/series/LAMP-server.html "AlmaLinux Wiki — Deploy a LAMP server"
- https://blog.centos.org/2023/04/end-dates-are-coming-for-centos-stream-8-and-centos-linux-7/ "CentOS Blog — End dates for CentOS Stream 8 and CentOS Linux 7"
- https://mariadb.com/kb/en/grant/ "MariaDB Documentation — GRANT"
- https://mariadb.com/docs/server/security/securing-mariadb/selinux "MariaDB Documentation — SELinux" 
- https://www.php.net/manual/en/function.phpinfo.php "PHP Manual — phpinfo"
- https://www.php.net/manual/en/ref.pdo-mysql.php "PHP Manual — MySQL PDO Driver"
- https://httpd.apache.org/docs/2.4/logs.html "Apache HTTP Server 2.4 — Log Files"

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
