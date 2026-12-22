# Capítulo 04 — Introdução à arquitetura LAMP

**Data de elaboração:** 2026-12-04  
**Projeto:** Virtualização com Oracle VM VirtualBox  
**Servidor de referência:** `LAMP-SRV01` — x86_64, VM em host Windows 10/11  
**Sistema principal deste capítulo:** AlmaLinux 9  
**Domínio de laboratório:** `wp.exemplo.test`  
**IP ilustrativo:** `192.168.10.100/24` (usar somente se essa rede tiver sido reservada e configurada no laboratório)

> [!IMPORTANT]
> Este capítulo explica a arquitetura, a integração e os procedimentos de reconhecimento e validação da pilha. A instalação detalhada dos pacotes, criação de banco/aplicação WordPress e configuração persistente da rede pertencem aos capítulos próprios. Os comandos abaixo não presumem que os serviços já estejam instalados; primeiro identificam a plataforma e depois testam somente os componentes presentes.

## Sumário

1. [Identificação, objetivo e resultado](#1-identificação-objetivo-e-resultado)
2. [Conceitos e arquitetura](#2-conceitos-e-arquitetura)
3. [Requisitos e compatibilidade](#3-requisitos-e-compatibilidade)
4. [Planejamento do laboratório](#4-planejamento-do-laboratório)
5. [Fluxo HTTP e integração dos componentes](#5-fluxo-http-e-integração-dos-componentes)
6. [Portas e protocolos](#6-portas-e-protocolos)
7. [Diretórios e arquivos típicos no AlmaLinux 9](#7-diretórios-e-arquivos-típicos-no-almalinux-9)
8. [Procedimento operacional de reconhecimento e validação](#8-procedimento-operacional-de-reconhecimento-e-validação)
9. [Segurança: laboratório versus produção](#9-segurança-laboratório-versus-produção)
10. [Administração, manutenção e recuperação](#10-administração-manutenção-e-recuperação)
11. [Troubleshooting](#11-troubleshooting)
12. [Checklist de conclusão](#12-checklist-de-conclusão)
13. [Referências](#13-referências)

## 1. Identificação, objetivo e resultado

Este capítulo apresenta a arquitetura **LAMP**: Linux como sistema operacional, Apache HTTP Server como servidor web, MySQL ou MariaDB como banco de dados relacional e PHP como runtime de aplicações web. Detalha a requisição HTTP, a comunicação entre componentes, as portas, os diretórios habituais da família RHEL e práticas básicas de segurança. Também compara LAMP com LEMP, no qual o servidor web é NGINX.

**Objetivo:** capacitar o leitor a reconhecer os elementos de uma pilha LAMP e a planejar sua implantação coerente na VM `LAMP-SRV01`, sem confundir o ambiente histórico CentOS Linux 7 com a linha AlmaLinux 9.

**Resultado esperado:** ao final, o leitor deverá conseguir explicar o percurso de uma requisição web, identificar componentes/serviços/caminhos/portas, verificar a distribuição e a saúde dos serviços instalados e localizar logs para diagnóstico. Este capítulo não declara a VM pronta para produção nem substitui os capítulos de instalação e hardening.

## 2. Conceitos e arquitetura

LAMP é uma combinação de componentes, não um único produto nem um instalador indivisível. A camada Linux fornece kernel, processos, sistema de arquivos, usuários, permissões, rede, serviços `systemd`, firewall e mecanismos de segurança como SELinux. Apache recebe conexões HTTP(S), seleciona o host virtual e o conteúdo solicitado e encaminha scripts dinâmicos para o interpretador PHP. PHP executa a lógica da aplicação; quando precisa persistir ou consultar dados, usa um driver/conector e abre uma conexão com MySQL ou MariaDB. O banco executa SQL e devolve linhas ou erros à aplicação.

Uma aplicação simples pode servir páginas estáticas sem PHP nem banco. Em uma aplicação dinâmica, como WordPress, PHP interpreta o código e consulta o banco a cada operação que exige conteúdo persistido. O HTML resultante volta por Apache ao navegador. O navegador não recebe o código PHP-fonte nem conversa diretamente com a porta do banco: a separação reduz exposição e centraliza controle de acesso.

```code
flowchart LR
    B[Windows 10/11: navegador ou cliente HTTP] -->|HTTP 80 / HTTPS 443| V[VirtualBox: rede configurada]
    V --> VM[VM LAMP-SRV01: AlmaLinux 9 x86_64]
    VM --> FW[firewalld e SELinux]
    FW --> H[Apache httpd]
    H -->|arquivo estático| R[DocumentRoot /var/www/html ou VirtualHost]
    H -->|script PHP via integração disponível| P[PHP: módulo ou PHP-FPM]
    P -->|SQL pelo socket local ou TCP 3306| D[(MySQL ou MariaDB)]
    D -->|resultado SQL| P
    P -->|resposta gerada| H
    H -->|resposta HTTP(S)| B
```

A conexão ao banco pode usar socket local ou TCP/IP. Para uma instalação monolítica em VM única, o socket local ou loopback é preferível; não é necessário abrir 3306 para o host nem para a rede. Em uma arquitetura separada, com servidor de aplicação e servidor de banco distintos, o tráfego de banco deve ser limitado por rede, firewall, autenticação, privilégio mínimo e, quando aplicável, TLS.

**LAMP versus LEMP.** As duas pilhas podem usar Linux, PHP e MySQL/MariaDB. LAMP associa Apache (`httpd` no AlmaLinux) ao processamento HTTP; LEMP substitui Apache por NGINX. Apache usa configuração e modelo de módulos próprios e pode oferecer `.htaccess` quando permitido. NGINX é frequentemente usado como servidor assíncrono e proxy reverso, e transfere PHP para FastCGI/PHP-FPM. Escolha depende de arquitetura, competências, requisitos de aplicação e operação; nenhuma designação garante, por si só, melhor desempenho ou segurança. Não instale Apache e NGINX para escutar simultaneamente a mesma combinação de IP e porta sem projetar explicitamente proxy e portas.

**Casos de uso:** ambiente didático isolado; aplicação PHP interna; site de conteúdo ou WordPress; desenvolvimento e teste de integração; protótipo. Para alta disponibilidade, escala, dados sensíveis ou exposição pública, é necessário projeto adicional de redundância, monitoramento, TLS, gestão de segredos, atualização, backup externo, recuperação testada e capacidade.

## 3. Requisitos e compatibilidade

### 3.1 Linha principal: AlmaLinux 9

Usar AlmaLinux 9 x86_64 como base principal deste projeto. É uma distribuição da família Enterprise Linux com suporte de ciclo longo; a página oficial consultada informa suporte ativo da série 9 até 31-05-2027 e suporte de segurança até 31-05-2032. Cada versão secundária deixa de ser suportada quando uma nova versão secundária é lançada; mantenha a instalação atualizada para a minor vigente. O ciclo pode mudar: conferir as notas oficiais antes de instalar ou atualizar [1].

Na VM AlmaLinux 9, a família de comandos é `dnf`, `systemctl`, `firewalld` e `NetworkManager`/`nmcli`; Apache é normalmente empacotado como `httpd`. Caminhos comuns incluem `/etc/httpd`, `/var/www`, `/var/log/httpd` e dados do MariaDB em `/var/lib/mysql`. O conteúdo exato e os pacotes PHP/MariaDB disponíveis dependem dos repositórios habilitados e da versão minor. Não se deve presumir uma versão específica de PHP ou banco sem verificar metadados locais e requisitos da aplicação.

### 3.2 CentOS Linux 7: somente histórico

CentOS Linux 7 encerrou suporte em **30-06-2024** [2]. Não é a plataforma de implantação deste manual, não recebe as atualizações regulares de segurança do projeto CentOS e deve aparecer apenas em laboratório histórico, sem acesso à Internet/rede não confiável. Em instalações antigas podem ser encontrados `yum`, `service`/`systemctl`, pacotes e repositórios já arquivados e configurações de versões antigas. **Não copie comandos ou repositórios CentOS 7 para AlmaLinux 9 e não use a VM histórica em produção.** Planeje migração para sistema mantido, como AlmaLinux 9 (ou outra distribuição Enterprise Linux suportada).

### 3.3 Versões de Apache, PHP e banco

Apache HTTP Server 2.4 é a documentação de referência atual do projeto; o pacote efetivamente instalado em AlmaLinux recebe versão e correções conforme o fornecedor/repositório [3]. PHP tem ciclos de suporte por branch; consulte a tabela oficial no momento de instalação e escolha uma versão mantida e compatível com a aplicação [4]. Para WordPress, a página oficial consultada recomenda PHP 8.3 ou superior, MariaDB 10.11 ou superior ou MySQL 8.4 ou superior, e HTTPS; requisitos podem mudar [5]. Isso não significa que esses números estejam disponíveis no repositório habilitado no AlmaLinux: confirme a disponibilidade e suporte antes de escolher repositórios adicionais. Não misture repositórios de terceiros sem avaliar origem, política de atualização, dependências e impacto.

MySQL e MariaDB são alternativas de servidor de banco, com compatibilidade de protocolo/ecossistema, mas não são nomes intercambiáveis para todo detalhe de administração, empacotamento ou versão. Escolha e padronize um deles para a instalação. O serviço pode se chamar `mariadb` no AlmaLinux ao usar MariaDB; MySQL instalado por repositório do fabricante pode usar nomes/arquivos diferentes. Siga a documentação do pacote escolhido [6] [7].

### 3.4 Recursos e pré-requisitos do laboratório

Uma VM de laboratório pode começar com 2 vCPU, 4 GiB de RAM e disco virtual de 30 GiB, ajustando para número de aplicações, tamanho do banco e memória do host. São valores de planejamento, não mínimos oficiais nem dimensionamento de produção. Reserve espaço adicional para atualizações, logs, uploads e cópias de segurança. O hospedeiro Windows 10/11 precisa ter VirtualBox para arquitetura compatível; consultar o manual e a página de downloads oficiais para versão e requisitos vigentes [8].

Pré-requisitos operacionais: VM x86_64 com AlmaLinux 9 atualizado; usuário administrativo `adminlab` com `sudo`; hora correta; conectividade de rede planejada; DNS ou resolução local do domínio de laboratório; acesso ao console da VM para recuperação. Não operar a VM com sessão administrativa remota exposta publicamente.

## 4. Planejamento do laboratório

| Item | Valor de referência | Observação |
|---|---|---|
| VM | `LAMP-SRV01` | Uma VM reúne as três camadas no exercício introdutório. |
| Host | Windows 10/11 com Oracle VirtualBox | O hipervisor apresenta CPU, RAM, disco e adaptador virtual à VM. |
| SO principal | AlmaLinux 9 x86_64 | `dnf`, `httpd`, `firewalld`, NetworkManager. |
| SO histórico | CentOS Linux 7 | EOL; somente referência histórica e isolada. |
| Usuário administrativo | `adminlab` | Com `sudo`; não usar `root` para tarefas ordinárias. |
| IP da VM | `192.168.10.100/24` | Exemplo ilustrativo; deve coincidir com a rede VirtualBox escolhida. |
| Nome web | `wp.exemplo.test` | Domínio reservado para teste; não é domínio público. Resolver pelo DNS de laboratório ou arquivo `hosts` do Windows. |
| Web | TCP 80 e 443 | Abrir somente para clientes autorizados conforme zona/rede. |
| Administração | TCP 22 | SSH apenas de origem administrativa confiável. |
| Banco | TCP 3306 | Apenas loopback/rede interna autorizada; não publicar por padrão. |
| FastCGI | TCP 9000 ou socket | Somente quando o modo PHP-FPM escolhido assim configurar; nunca expor à rede não confiável. |

No VirtualBox, NAT facilita saída da VM, mas conexões iniciadas pelo host para a VM podem exigir encaminhamento de portas. Bridge coloca a VM na rede local como outro equipamento, sujeito às regras dessa rede. Host-only permite comunicação host–VM sem torná-la automaticamente acessível a outros dispositivos. A seleção e o endereçamento dependem da topologia; consultar o manual VirtualBox [8]. Para testar com o host Windows, use uma interface alcançável pelo host (por exemplo, Host-only para laboratório isolado) ou encaminhamento de porta explicitamente configurado em NAT. Não atribua `192.168.10.100` sem antes confirmar que o segmento existe e que o endereço não está em uso.

## 5. Fluxo HTTP e integração dos componentes

1. O usuário digita `http://wp.exemplo.test/` ou `https://wp.exemplo.test/`. O cliente resolve o nome para o IP da VM por DNS ou resolução local. O campo `Host` HTTP identifica o nome requisitado quando vários sites compartilham o mesmo IP.
2. A conexão TCP chega à porta 80 (HTTP) ou 443 (HTTPS), se VirtualBox, rede, firewall do sistema e serviço permitirem. Com HTTPS ocorre negociação TLS antes da troca HTTP protegida.
3. Apache (`httpd`) aceita a requisição, aplica regras do host virtual, seleciona `DocumentRoot`, permissões e módulos, e decide se o recurso é estático ou dinâmico.
4. Arquivo estático é lido e devolvido. Para PHP, Apache encaminha o script ao mecanismo PHP instalado. A integração pode ser por módulo PHP ou por PHP-FPM/FastCGI conforme os pacotes/configuração; não assuma que um pacote ou método está presente. PHP-FPM é um gerenciador de processos FastCGI separado, cuja configuração inclui socket/escuta; seu endpoint não deve ficar acessível por rede não confiável [9].
5. O código PHP valida parâmetros e identidade da aplicação e consulta o banco usando extensão/conector compatível, como `mysqli` ou PDO. O banco responde localmente, normalmente pelo socket, ou por TCP na porta 3306. O usuário SQL da aplicação deve ter apenas os privilégios exigidos sobre sua base, não privilégios administrativos globais.
6. PHP prepara a resposta; Apache envia status HTTP, cabeçalhos e corpo ao cliente. Eventos relevantes podem aparecer nos logs separados de acesso/erro do Apache, nos logs da aplicação, no journal do serviço e nos logs do banco.

Em produção, HTTPS protege credenciais e conteúdo em trânsito entre cliente e servidor. Não transforma aplicação vulnerável em aplicação segura, nem substitui autorização, atualização ou proteção de dados. Para APIs, o fluxo é equivalente, embora o corpo da resposta possa ser JSON em vez de HTML.

## 6. Portas e protocolos

| Porta/protocolo | Uso típico | Política indicada |
|---|---|---|
| TCP 80 / HTTP | Navegação sem TLS e validação inicial | Em produção, redirecionar para HTTPS quando aplicável; limitar conforme exposição. |
| TCP 443 / HTTPS | HTTP protegido por TLS | Abrir quando certificados e VirtualHost TLS estiverem corretamente configurados. |
| TCP 22 / SSH | Administração segura e SFTP | Restringir às origens administrativas; preferir chave e proteção contra tentativas indevidas. |
| TCP 3306 / MySQL/MariaDB | Cliente/servidor SQL | Não abrir ao host/rede para uma pilha em VM única. A porta padrão do MariaDB é normalmente 3306 [6]; configuração pode variar. |
| TCP 9000 ou socket Unix | PHP-FPM via FastCGI, conforme configuração | A porta 9000 é comum, não universal; prefira socket local/loopback quando apropriado e não a publique. |

Porta de destino não é a única condição: o serviço precisa estar escutando, o firewall da VM deve permitir o tráfego e a rede VirtualBox/Windows deve encaminhá-lo. Ver `ss -lntup` localmente; não instalar scanners para “testar” serviços sem autorização. `firewalld` usa zonas e serviços predefinidos, permitindo política por interface/origem [10].

## 7. Diretórios e arquivos típicos no AlmaLinux 9

| Caminho | Finalidade usual |
|---|---|
| `/etc/httpd/conf/httpd.conf` | Configuração principal do Apache. |
| `/etc/httpd/conf.d/` | Arquivos adicionais de configuração e VirtualHosts conforme pacote. |
| `/var/www/html/` | DocumentRoot padrão com conteúdo estático inicial; aplicações podem usar DocumentRoot próprio. |
| `/var/log/httpd/access_log` | Requisições registradas pelo Apache, conforme configuração. |
| `/var/log/httpd/error_log` | Erros e avisos do Apache. |
| `/etc/php.ini` | Configuração global do PHP quando fornecida pelo pacote selecionado. |
| `/etc/php-fpm.conf`, `/etc/php-fpm.d/` | Configuração do PHP-FPM, se instalado. |
| `/var/log/php-fpm/` ou journal | Local de logs dependente da configuração/pacote. |
| `/etc/my.cnf`, `/etc/my.cnf.d/` | Configuração de cliente/servidor do banco, conforme distribuição/pacote. |
| `/var/lib/mysql/` | Diretório de dados comum do MariaDB empacotado para EL; não editar/remover manualmente. |
| `/var/log/` e `journalctl` | Logs de serviços e sistema; destino varia conforme unidade e configuração. |

Os caminhos acima são convenções esperadas para pacotes da família RHEL, não garantia para instalação compilada, contêiner ou repositório alternativo. Verifique arquivos instalados com `rpm -ql nome-do-pacote` e consulte documentação da versão. Não exponha diretórios de dados/configuração por HTTP. SELinux pode bloquear acesso mesmo quando permissões Unix parecem corretas; não desative SELinux como solução genérica.

## 8. Procedimento operacional de reconhecimento e validação

Os comandos desta seção são executados no terminal da VM AlmaLinux 9 como `adminlab`. `sudo` solicita elevação administrativa apenas para o comando indicado. Se algum pacote/serviço não existir, isso indica que a instalação correspondente ainda não foi feita ou que a distribuição é outra; não representa falha automática.

### 8.1 Confirmar sistema, arquitetura, hostname e rede

```bash
cat /etc/os-release
uname -m
hostnamectl
ip -brief address
ip route
```

São comandos de leitura, sem privilégio administrativo. O resultado esperado para esta linha é AlmaLinux 9 e arquitetura `x86_64`; `hostnamectl` deve identificar `LAMP-SRV01` quando o hostname já tiver sido definido. `ip -brief address` mostra endereços de interfaces, e `ip route` a rota. Se IP não corresponder ao plano, não prossiga assumindo conectividade; configuração persistente será tratada no capítulo de rede.

Confirme usuário e possibilidade de `sudo`:

```bash
id
sudo -v
```

`id` mostra usuário e grupos. `sudo -v` valida credenciais/permissão sem executar alteração de serviço. Resultado esperado: usuário `adminlab` autorizado por política local.

### 8.2 Identificar pacotes e versões presentes

```bash
rpm -q httpd php php-fpm mariadb-server mysql-community-server
```

Executar como `adminlab`; leitura de RPM não exige privilégios. `is not installed` significa que aquele nome de pacote não está instalado. MariaDB e MySQL são alternativas: não se espera que ambos estejam instalados. A nomenclatura de pacotes também depende dos repositórios.

```bash
httpd -v
php -v
mariadb --version
mysql --version
```

Cada comando só terá resposta útil se o executável estiver instalado. As versões reportadas devem ser comparadas à política de suporte do fornecedor e aos requisitos atuais da aplicação, não apenas à versão nominal da distribuição.

### 8.3 Inspecionar serviços e escuta de rede

```bash
systemctl status httpd --no-pager
systemctl status mariadb --no-pager
systemctl status php-fpm --no-pager
```

Comandos de leitura; podem retornar unidade não encontrada se o componente não estiver instalado. `active (running)` indica serviço em execução, mas não prova que aplicação ou conexão de banco funcione. Se o banco escolhido for MySQL de repositório externo, o nome da unidade pode ser diferente: consulte `systemctl list-unit-files '*mysql*' '*maria*'`.

```bash
sudo ss -lntup
```

Exige `sudo` para revelar processos associados às portas em todos os casos. Observe `:80`, `:443`, `:3306` ou o socket/porta FastCGI configurado. Em uma implantação monolítica segura, a porta SQL não deve estar escutando em endereço público; verifique a configuração efetiva do servidor em vez de presumir.

### 8.4 Testar Apache e HTTP localmente

Se `httpd` estiver instalado e iniciado:

```bash
sudo apachectl configtest
curl -sS -D - -o /dev/null http://127.0.0.1/
```

`apachectl configtest` valida sintaxe e exige privilégio para ler algumas configurações. Espera-se `Syntax OK`. `curl` é executado como `adminlab` e mostra cabeçalhos/status sem imprimir o corpo. Resposta HTTP `200` ou redirecionamento intencional `301`/`302` comprova resposta local; `403`, `404` ou erro de conexão precisa ser investigado conforme VirtualHost, conteúdo e logs. Se `curl` não estiver presente, instale-o somente após confirmar repositório e política do sistema.

Para acesso pelo host Windows, confirme que a resolução de `wp.exemplo.test` aponta ao endereço alcançável da VM. O sufixo `.test` é para teste e não será resolvido publicamente. Pode-se usar DNS interno do laboratório ou uma entrada local controlada no arquivo `C:\Windows\System32\drivers\etc\hosts` (editar como administrador do Windows), associando o nome ao IP real da VM. Teste no Windows:

```powershell
Resolve-DnsName wp.exemplo.test
Test-NetConnection 192.168.10.100 -Port 80
```

Execute no PowerShell do host. O IP é ilustrativo: substitua pelo endereço alcançável verificado. `TcpTestSucceeded : True` indica conexão TCP, não valida a aplicação PHP. A ausência de resposta pode estar na resolução, VirtualBox, firewall, serviço ou endereço incorreto.

### 8.5 Configuração conceitual de VirtualHost

No AlmaLinux, os arquivos adicionais do Apache normalmente ficam em `/etc/httpd/conf.d/`. O bloco abaixo é uma configuração completa e curta de host virtual HTTP de laboratório, **para aplicar somente quando Apache estiver instalado**. É exemplo de conteúdo, não uma instrução para substituir cegamente um arquivo existente. Como os includes podem variar, confirme a configuração carregada com `apachectl -S` e teste sintaxe antes de recarregar.

**Arquivo:** `/etc/httpd/conf.d/wp.exemplo.test.conf`

```apache
<VirtualHost *:80>
    ServerName wp.exemplo.test
    DocumentRoot "/var/www/html/wp"

    <Directory "/var/www/html/wp">
        Options FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog "/var/log/httpd/wp-exemplo-error.log"
    CustomLog "/var/log/httpd/wp-exemplo-access.log" combined
</VirtualHost>
```

O diretório indicado precisa existir e conter conteúdo autorizado; não se cria WordPress neste capítulo. `AllowOverride None` evita confiar em `.htaccess` sem necessidade; a aplicação que exigir regras deve receber configuração deliberada. O vhost somente escuta na porta 80 e não configura TLS. Não o habilite em produção sem revisar permissões, SELinux, TLS, regras da aplicação e requisitos de URL.

Após inserir o arquivo por editor com privilégio administrativo, valide e consulte o mapeamento:

```bash
sudo apachectl configtest
sudo apachectl -S
sudo systemctl reload httpd
```

`configtest` deve retornar `Syntax OK`; `-S` mostra hosts virtuais interpretados. `reload` solicita recarga sem parada completa, exige `sudo`; use somente depois de validar. Faça o teste HTTP novamente. Se a configuração falhar, não force reload: corrija o erro e consulte o log.

### 8.6 Observação sobre PHP e banco

PHP-FPM pode ser executado por socket Unix ou porta TCP local. A configuração exata é definida pelo pacote e pela integração Apache selecionada. Confirme os arquivos carregados e o destino FastCGI antes de alterar. Não crie uma página `phpinfo()` publicamente acessível para “provar” PHP: ela revela detalhes do ambiente. Nos capítulos de instalação/teste, use página controlada e remova-a ao finalizar.

A validação de integração exige mais que `systemctl`: aplicação de teste precisa executar PHP e realizar consulta ao banco com conta restrita. O capítulo de servidor LAMP/aplicação fornece código e criação de usuário/base; não use root do banco dentro do PHP. Para verificar disponibilidade local do MariaDB sem expor senha no histórico, o cliente deve solicitar senha interativamente:

```bash
mariadb -u adminlab -p -e 'SELECT VERSION();'
```

Execute como `adminlab`; funciona apenas se houver uma conta SQL com esse nome e privilégios adequados. `-p` sem senha na linha de comando solicita segredo no terminal. Se a conta não foi provisionada, o resultado de autenticação negada é esperado; não tente contornar privilégio nem use senha em texto claro no comando. Clientes MySQL podem ter nome/semântica de autenticação diferentes conforme pacote.

## 9. Segurança: laboratório versus produção

> [!WARNING]
> Não exponha serviços administrativos ou credenciais. Não publique SSH, Webmin, painel do hipervisor, phpMyAdmin, FastCGI ou banco SQL diretamente na Internet. Não coloque senha real em documentação, histórico do shell, script de diagnóstico, ticket ou repositório.

**Laboratório isolado:** use Host-only ou NAT com encaminhamento mínimo e temporário; mantenha SELinux e `firewalld` habilitados; use dados fictícios; permita HTTP somente do host/rede do laboratório. Uma VM vulnerável de CentOS 7 deve ficar desconectada de redes não confiáveis. Snapshots ajudam a voltar a um estado de teste, mas não substituem backup.

**Produção:** instalar sistema e componentes suportados, aplicar erratas regularmente e acompanhar anúncios de segurança; usar HTTPS com certificado válido; restringir SSH à rede de gestão e autenticar por chave conforme política; conceder ao usuário SQL somente direitos na base da aplicação; limitar escuta do banco a loopback ou rede privada necessária; não executar aplicação como root; separar identidade e permissões dos arquivos; manter firewall de host e perímetro; guardar backups criptografados, externos e com restaurações testadas; monitorar disponibilidade, uso de disco, autenticação e logs; manter processo de resposta a incidente.

Para abrir serviços web em AlmaLinux com `firewalld`, primeiro confira zona e estado; não desligue o firewall. Os comandos abaixo permitem HTTP/HTTPS **na zona ativa** e devem ser executados somente se a política do laboratório autorizar:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

`firewall-cmd` altera regras e requer `sudo`. `--permanent` persiste; `--reload` aplica a configuração persistente ao runtime. Se a VM não tiver TLS configurado, não habilite 443 apenas por rotina. A saída final deve conter somente os serviços deliberadamente liberados. Para restringir por origem, zona ou política, projete regra específica conforme a documentação `firewalld`; não abra a porta 3306 em uma aplicação monolítica.

Não ajuste permissões para `chmod -R 777`. Use proprietário/grupo e permissões mínimas compatíveis com usuário de serviço; em SELinux enforcing, corrija contexto/política apropriadamente. Não desligue SELinux para mascarar erro de permissão. Proteja `/etc`, arquivos de configuração de banco, `wp-config.php`, chaves TLS e credenciais com acesso restrito.

## 10. Administração, manutenção e recuperação

### Operação de serviços

Para verificar ou administrar serviços instalados em AlmaLinux, utilize `systemctl`; os comandos de controle requerem `sudo`:

```bash
sudo systemctl status httpd
sudo systemctl reload httpd
sudo systemctl restart httpd
sudo systemctl status mariadb
sudo systemctl status php-fpm
```

`reload` reaplica configuração quando suportado; `restart` interrompe e inicia o serviço, podendo causar indisponibilidade. Faça `apachectl configtest` antes de reload/restart. Não execute comandos sobre unidade que não corresponda ao banco/PHP realmente instalado.

Atualizações devem seguir janela, cópia de segurança, notas de versão e testes de compatibilidade. Em AlmaLinux, `dnf check-update` pode retornar código diferente de zero quando atualizações estão disponíveis; leia a saída. Não atualize produção às cegas nem introduza repositórios externos sem avaliação.

```bash
sudo dnf check-update
sudo dnf updateinfo list --security
```

Comandos de consulta ao gestor de pacotes; privilégios podem ser necessários para acessar metadados. A disponibilidade e a nomenclatura de metadados variam por repositório.

### Logs e monitoramento básico

```bash
sudo journalctl -u httpd --since today --no-pager
sudo journalctl -u mariadb --since today --no-pager
sudo journalctl -u php-fpm --since today --no-pager
sudo tail -n 100 /var/log/httpd/error_log
sudo tail -n 100 /var/log/httpd/access_log
```

Leitura administrativa requer `sudo` em algumas instalações. Unidade ausente pode indicar método de integração diferente. O log de erro aponta falha de sintaxe, acesso, módulo e upstream; access log registra requisições conforme configuração. Evite publicar logs, pois podem conter IPs, URLs, identificadores e dados sensíveis.

### Backup e restauração conceituais

Uma recuperação da pilha exige cópia consistente tanto dos dados do banco quanto dos arquivos enviados/código/configuração. Não copie `/var/lib/mysql` enquanto o serviço está escrevendo e trate a cópia bruta como backup consistente. Para MariaDB, `mariadb-dump` permite export lógico; nome e opções devem ser confirmados pela versão instalada. Exemplo conceitual para uma base `wordpress` com usuário de backup autorizado:

```bash
umask 077
mariadb-dump --user=backup_wp --password --single-transaction --routines --triggers wordpress > /var/backups/wordpress-$(date +%F).sql
```

Executar com usuário de sistema autorizado a gravar em `/var/backups` (diretório pode precisar de provisionamento administrativo), e informar a senha no prompt. `umask 077` restringe permissões dos arquivos novos; verifique o arquivo, espaço livre, status de saída do comando e cópia externa. A opção `--single-transaction` é adequada a tabelas transacionais, não garante consistência para todo mecanismo/tabela. Confirme opções na versão instalada e evite imprimir segredos em linha de comando [6] [7]. A restauração exige banco de destino e usuário autorizado; faça primeiro em ambiente isolado, valide aplicação e só então planeje substituição de produção. Backup dentro do mesmo disco virtual não protege contra perda da VM/host.

## 11. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| Host não alcança a VM na porta 80 | Modo NAT sem encaminhamento; IP incorreto; zona do firewall; serviço parado | Na VM: `ip -brief address`, `systemctl status httpd`, `sudo ss -lntp`; no Windows: `Test-NetConnection <IP> -Port 80` | Corrigir topologia/encaminhamento VirtualBox ou usar interface Host-only/Bridge aprovada; iniciar serviço somente após instalado; permitir HTTP na zona correta e validar novamente. |
| `httpd` não inicia após editar configuração | Erro de sintaxe, diretiva inválida ou conflito de porta | `sudo apachectl configtest`; `sudo journalctl -u httpd -b --no-pager` | Corrigir a linha indicada, verificar vhosts com `sudo apachectl -S`, confirmar que outro servidor não ocupa a porta; não ignorar erro e não reiniciar repetidamente. |
| URL retorna 403 Forbidden | Permissão/ACL/SELinux, regra `<Directory>`, host incorreto | `sudo tail -n 100 /var/log/httpd/error_log`; `ls -ldZ <DocumentRoot>`; `sudo ausearch -m AVC -ts recent` se disponível | Corrigir permissões mínimas, regra Apache e contexto SELinux conforme caminho; não resolver com `chmod 777` nem desativar SELinux. |
| URL retorna 404 ou conteúdo do host errado | `DocumentRoot`, `ServerName`, DNS/hosts ou seleção de VirtualHost incorretos | `sudo apachectl -S`; `curl -sS -H 'Host: wp.exemplo.test' -D - http://127.0.0.1/ -o /dev/null`; verificar caminho do arquivo | Corrigir nome/resolução, diretório e mapeamento do vhost; validar sintaxe e recarregar Apache. |
| PHP aparece como texto ou é baixado pelo navegador | Handler PHP ausente ou integração Apache/PHP-FPM quebrada | `rpm -q php php-fpm`; `systemctl status php-fpm`; logs Apache/FPM; verificar configuração do handler | Instalar/configurar pacote e integração compatíveis com AlmaLinux 9 e reiniciar/recarregar o serviço correto. Remover imediatamente arquivo de diagnóstico que exponha código; nunca servir PHP como texto. |
| PHP mostra erro de conexão com banco | Serviço SQL parado; host/socket incorreto; driver PHP ausente; credenciais/grants errados | `systemctl status mariadb`; `php -m`; testar login SQL interativo; consultar logs do banco e aplicação | Corrigir disponibilidade, extensão, destino e privilégios mínimos; não colocar senha em argumentos nem conceder root à aplicação. |
| Conexão TCP 3306 é recusada | Banco não escuta em TCP, serviço inativo ou regra de rede | `sudo ss -lntp`; `systemctl status mariadb`; `sudo journalctl -u mariadb -b` | Se a aplicação é local, preferir socket/loopback; se banco remoto for requisito, configurar escuta privada, firewall por origem e TLS de acordo com documentação. Não abrir publicamente. |
| `wp.exemplo.test` não resolve no Windows | `.test` não é domínio público; DNS/hosts não configurado ou IP errado | `Resolve-DnsName wp.exemplo.test`; conferir IP da VM | Criar registro DNS interno ou entrada de laboratório no `hosts` do Windows com IP atualmente alcançável; limpar/cachear resolução conforme política local e testar novamente. |
| Requisição demora ou retorna 502/503 quando usa PHP-FPM | PHP-FPM inativo; Apache aponta para socket/porta errada; permissões do socket | `systemctl status php-fpm`; `sudo journalctl -u php-fpm -b`; log de erro Apache; conferir destino configurado | Alinhar endpoint no Apache com `listen` do pool FPM, permissões/grupo e estado da unidade; manter endpoint acessível apenas localmente. |
| Mudança de firewall não surte efeito | Regra aplicada a zona errada ou alteração apenas runtime/permanent | `sudo firewall-cmd --get-active-zones`; `sudo firewall-cmd --list-all` | Identificar interface e zona ativa; aplicar a regra mínima nessa zona e recarregar quando a alteração for permanente; confirmar sem expor serviços desnecessários. |
| Após atualização, pacote esperado não está disponível | Repositório/minor/stream diferente ou nome do pacote distinto | `dnf repolist`; `dnf info httpd php mariadb-server`; documentação do fornecedor | Confirmar edição, repositórios e política; não usar repositórios EOL do CentOS 7 nem misturar RPM de gerações diferentes. |

## 12. Checklist de conclusão

- [x] A VM `LAMP-SRV01` está identificada como x86_64 e a distribuição foi verificada por `/etc/os-release`.
- [x] AlmaLinux 9 foi adotado como linha principal; CentOS Linux 7 foi marcado como EOL desde 30-06-2024 e exclusivamente histórico.
- [x] Usuário `adminlab` usa `sudo`; credenciais não foram inseridas no capítulo nem em comandos/histórico.
- [x] Endereço IP corresponde à topologia real do VirtualBox, sem conflito com o segmento.
- [x] O fluxo navegador → HTTP(S) → Apache → PHP → banco foi compreendido e as portas estão documentadas.
- [x] Apache/PHP/banco presentes foram identificados com versão e método de integração efetivos; versões estão dentro do suporte e dos requisitos da aplicação.
- [x] Caminhos RHEL de configuração, conteúdo, dados e logs foram confirmados no sistema, sem presumir layout de pacote alternativo.
- [x] Apache passou por `apachectl configtest`; o VirtualHost, se aplicado, foi confirmado por `apachectl -S`.
- [x] Resolução local e acesso TCP foram testados pelo host sem expor o banco ou interfaces administrativas.
- [x] `firewalld` e SELinux continuam ativos e regras correspondem somente ao escopo necessário.
- [x] Logs de Apache e serviços de backend podem ser consultados e nenhuma informação sensível foi publicada.
- [x] Backup/restauração foram tratados como tarefa operacional que exige cópia externa e teste de recuperação.

## 13. Referências

As páginas e versões mudam. A data deste capítulo é 2026-12-04; antes de instalar ou atualizar, consulte as páginas oficiais e confirme versões, suporte, pacotes e requisitos do seu repositório.

- https://wiki.almalinux.org/release-notes/ "AlmaLinux OS Release Notes e ciclo de vida"
- https://www.centos.org/centos-linux/ "CentOS Linux e data de fim de vida"
- https://httpd.apache.org/docs/2.4/ "Apache HTTP Server 2.4 Documentation"
- https://www.php.net/supported-versions.php "PHP Supported Versions"
- https://wordpress.org/about/requirements/ "WordPress Requirements"
- https://mariadb.com/docs/server/mariadb-quickstart-guides/mariadb-connecting-guide "MariaDB Connecting Guide e porta padrão"
- https://dev.mysql.com/doc/refman/8.4/en/ "MySQL 8.4 Reference Manual"
- https://www.virtualbox.org/manual/ "Oracle VirtualBox User Guide Release 7.2"
- https://www.php.net/manual/en/install.fpm.php "PHP-FPM Installation and Configuration"
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/using-and-configuring-firewalld_firewall-packet-filters "RHEL 9 Configuring firewalld"
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/deploying_web_servers_and_reverse_proxies/setting-apache-http-server_deploying-web-servers-and-reverse-proxies "RHEL 9 Apache HTTP Server deployment"
- https://webmin.com/docs/ "Webmin Documentation"
- https://filezilla-project.org/ "FileZilla Client e documentação oficial"
- https://wiki.rockylinux.org/ "Rocky Linux Wiki e documentação oficial"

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
