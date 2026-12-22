# Capítulo 03 — O que é Software Livre

**Elaborado em:** 2026-12-04  
**Projeto:** Virtualização com Oracle VM VirtualBox  
**Escopo:** fundamentos de software livre e licenciamento, aplicados ao laboratório VirtualBox e à VM `LAMP-SRV01`.

## Sumário

1. [Identificação](#1-identificação)
2. [Conceitos técnicos](#2-conceitos-técnicos)
3. [Licenças abordadas](#3-licenças-abordadas)
4. [GNU/Linux e comunidades](#4-gnulinux-e-comunidades)
5. [Software livre e proprietário](#5-software-livre-e-proprietário)
6. [Licenciamento do VirtualBox](#6-licenciamento-do-virtualbox)
7. [Requisitos e contexto do laboratório](#7-requisitos-e-contexto-do-laboratório)
8. [Planejamento](#8-planejamento)
9. [Procedimento operacional de verificação](#9-procedimento-operacional-de-verificação)
10. [Segurança e aspectos jurídicos](#10-segurança-e-aspectos-jurídicos)
11. [Integração com a infraestrutura](#11-integração-com-a-infraestrutura)
12. [Testes, validação e logs](#12-testes-validação-e-logs)
13. [Administração, manutenção e recuperação](#13-administração-manutenção-e-recuperação)
14. [Troubleshooting](#14-troubleshooting)
15. [Checklist de conclusão](#15-checklist-de-conclusão)
16. [Referências](#16-referências)

## 1. Identificação

### Objetivo

Explicar o que caracteriza software livre, apresentar suas quatro liberdades, diferenciar liberdade de preço, contextualizar o movimento open source e comparar licenças permissivas e copyleft. O capítulo também identifica as condições distintas do pacote-base Oracle VirtualBox e do Extension Pack, para que a escolha e o uso no laboratório sejam feitos de forma consciente.

### Conteúdo

O escopo inclui definição, liberdades fundamentais, software gratuito, código-fonte aberto, GPL, LGPL, MIT, Apache 2.0, GNU/Linux, comunidades, modelos proprietário e livre, vantagens, limitações e cuidados jurídicos. Não instala o hipervisor nem distribui arquivos de software; essas tarefas pertencem aos capítulos próprios.

### Resultado esperado

Ao concluir, o leitor deverá conseguir identificar a licença e a versão em uso, distinguir o pacote-base GPLv3 do Extension Pack sob PUEL, reconhecer obrigações comuns de redistribuição e encaminhar situações de uso comercial ou distribuição para análise jurídica apropriada.

## 2. Conceitos técnicos

### 2.1 Definição de software livre

Software livre é aquele cuja licença respeita a liberdade de quem o utiliza para executar, estudar, modificar e compartilhar o programa. “Livre” refere-se à liberdade concedida ao usuário, não à ausência de preço. A disponibilização do código-fonte em forma adequada à modificação é condição essencial para estudar e alterar o programa [1].

Software livre não significa software sem titular ou sem direitos autorais. Em geral, o titular mantém direitos autorais e concede permissões por meio de uma licença. Essas permissões vêm acompanhadas de condições, como preservar avisos autorais, fornecer código-fonte ao redistribuir certas obras derivadas ou repassar os termos da licença.

### 2.2 As quatro liberdades fundamentais

A numeração começa em zero por convenção do projeto GNU [1].

| Liberdade | O que permite | Exemplo prático |
|---|---|---|
| 0 — executar | Executar o programa para qualquer finalidade, sem discriminação de usuário ou área de atividade. | Usar VirtualBox em uma estação para testar uma VM, respeitando a licença específica de cada componente. |
| 1 — estudar e modificar | Examinar como funciona e adaptar o programa às necessidades. Requer acesso ao código-fonte correspondente. | Estudar código publicado e manter uma versão alterada para uso interno. |
| 2 — redistribuir cópias | Compartilhar cópias do programa, com ou sem cobrança, para ajudar outras pessoas. | Entregar cópia a um colega preservando avisos e cumprindo a licença. |
| 3 — distribuir versões modificadas | Publicar modificações para que outras pessoas possam se beneficiar delas. Também depende de acesso ao código-fonte. | Distribuir uma versão adaptada, aplicando avisos, termos e disponibilização de fonte exigidos pela licença. |

As liberdades são direitos definidos pela licença, não promessa de que o programa funcionará em qualquer hardware, que haverá suporte técnico ou que o fabricante fornecerá atualizações.

### 2.3 Livre versus gratuito

“Gratuito” descreve preço zero; “livre” descreve direitos de uso, estudo, alteração e compartilhamento. Um programa pode ser livre e vendido por um preço. O comprador pode, dentro dos termos da licença, redistribuir cópias gratuitamente ou cobrar pela cópia, suporte, instalação ou serviços. Também há software proprietário gratuito, como uma edição oferecida sem custo mas sem acesso ao código nem autorização geral para modificar e redistribuir [1].

| Situação | Preço | Direitos de estudar/modificar/redistribuir |
|---|---:|---|
| Software livre vendido | Pode haver preço | Concedidos conforme a licença aplicável |
| Software livre obtido sem custo | Zero para aquela obtenção | Continuam definidos pela licença, não pelo preço |
| Freeware proprietário | Em geral zero | Limitados pelo contrato/licença proprietária |
| Serviço hospedado gratuito | Pode ser zero | O acesso ao serviço não implica acesso ao código nem liberdade de executar uma cópia própria |

### 2.4 Código aberto e software livre

A Open Source Initiative (OSI) define critérios para licenças open source, incluindo redistribuição livre, disponibilidade do código-fonte, permissão de obras derivadas e ausência de discriminação por pessoa ou campo de atuação [2]. Na prática, a maior parte do software que satisfaz a definição OSI também concede as liberdades fundamentais. As expressões, porém, enfatizam dimensões diferentes: o movimento do software livre destaca as liberdades e os efeitos sociais; “open source” costuma enfatizar o modelo de desenvolvimento, revisão e colaboração [1] [2].

“Código disponível” sozinho não torna o produto livre nem open source: é necessário avaliar os termos da licença. Uma licença que permite apenas leitura, uso não comercial ou modificação sem redistribuição pode não cumprir essas definições.

### 2.5 Copyleft e licenças permissivas

Copyleft usa o direito autoral para assegurar que redistribuições cobertas continuem respeitando liberdades equivalentes. A GPL é o exemplo mais conhecido. Licenças permissivas, como MIT e Apache 2.0, permitem usos e redistribuições amplos, inclusive incorporação em produtos proprietários, desde que sejam cumpridas as condições próprias da licença. Permissiva não significa sem obrigações: avisos, texto de licença e, no caso da Apache 2.0, condições específicas de atribuição, alterações, patentes e NOTICE continuam relevantes [3] [4] [5].

## 3. Licenças abordadas

Uma licença é um instrumento de autorização e condições de uso. Não existe uma única licença “open source” padrão: deve-se conferir o arquivo `LICENSE`, os avisos de copyright, eventuais arquivos `NOTICE`, a versão e licenças de componentes de terceiros.

| Licença | Modelo geral | Obrigações que merecem atenção |
|---|---|---|
| GNU GPLv3 | Copyleft forte para redistribuição de obra coberta e derivados conforme o alcance da licença. | Ao redistribuir, observar as condições da GPL, preservar avisos, fornecer ou oferecer o código-fonte correspondente conforme aplicável e manter os direitos dos destinatários. A análise de combinação/derivação depende dos fatos e da licença concreta [3]. |
| GNU LGPL | Copyleft voltado a bibliotecas, com condições próprias para biblioteca modificada e para aplicações que a utilizam. | Não presumir que “linkar” uma biblioteca elimina obrigações. Verificar versão LGPL, forma de ligação, possibilidade de substituição/rel vinculação e requisitos de redistribuição [3]. |
| MIT | Permissiva e curta. | Preservar aviso de copyright e texto de permissão em cópias ou partes substanciais; inclui exclusão de garantias conforme o texto da licença [4]. |
| Apache License 2.0 | Permissiva com concessão expressa de licença de patentes e regras de redistribuição. | Incluir cópia da licença, marcar arquivos modificados, preservar avisos pertinentes e reproduzir atribuições `NOTICE` quando aplicáveis; há regras específicas de patentes e marcas [5]. |

Esta tabela é uma introdução, não substitui a leitura do texto integral. Licenças podem ter versões diferentes; componentes em um único produto podem estar sob licenças distintas. A GPLv3 e a LGPLv3 são textos diferentes; não se deve inferir a versão apenas pela sigla.

### 3.1 Boas práticas de conformidade

Antes de usar código de terceiros em software próprio, registre o componente, a versão, a origem, a licença e eventuais modificações. Guarde os textos de licença e avisos. Se redistribuir binários, revise as obrigações de fonte, avisos, atribuição e compatibilidade de licenças. Não remova metadados ou cabeçalhos para ocultar origem.

## 4. GNU/Linux e comunidades

Linux é o kernel: componente que administra recursos de hardware e oferece serviços básicos a processos. Sistemas normalmente chamados “Linux” combinam esse kernel com utilitários, bibliotecas e aplicações; muitas distribuições integram componentes do projeto GNU, motivo pelo qual “GNU/Linux” descreve essa composição de forma mais explícita [6]. Distribuições variam: podem incluir software livre, componentes sob outras licenças ou firmware não livre. Portanto, o nome da distribuição não prova que todos os componentes tenham a mesma licença.

O desenvolvimento comunitário ocorre em projetos com mantenedores, contribuidores, revisões de código, repositórios, listas de discussão, fóruns, rastreadores de problemas e processos de lançamento. Empresas podem financiar, manter ou utilizar projetos comunitários. A governança e o fluxo de contribuição variam; “comunitário” não significa ausência de regras, responsáveis, marcas ou direitos autorais.

Para AlmaLinux, a comunidade publica uma distribuição empresarial de código aberto, compatível em binários com RHEL conforme a descrição oficial do projeto [8]. Essa característica é relevante para a linha Linux principal deste material, mas não significa que todos os pacotes incluídos tenham uma licença única.

## 5. Software livre e proprietário

| Critério | Software livre | Software proprietário |
|---|---|---|
| Código-fonte | Disponível nos termos da licença, em forma apropriada para estudo/modificação. | Em geral, não disponibilizado ao usuário, salvo permissões contratuais específicas. |
| Modificação | Permitida, sujeita a condições da licença e direitos de terceiros. | Normalmente limitada ou proibida sem autorização do titular. |
| Redistribuição | Permitida dentro das regras da licença. | Normalmente restrita pelo contrato ou licença. |
| Preço | Pode ser gratuito ou vendido. | Pode ser gratuito, por assinatura, licença paga ou outro modelo. |
| Suporte | Pode vir da comunidade, de empresas ou do próprio titular. | Frequentemente fornecido pelo fabricante conforme contrato, mas não é garantido apenas por ser proprietário. |
| Dependência de fornecedor | Pode reduzir dependência do titular, mas pode persistir por formatos, serviços ou conhecimento especializado. | Pode ser maior quando código, formato ou serviço dependem do fornecedor. |

Nenhum modelo garante por si só segurança, qualidade, compatibilidade ou continuidade. Em ambos, é necessário avaliar atualizações, equipe responsável, histórico de vulnerabilidades, dependências, suporte, interoperabilidade e condições contratuais.

### 5.1 Vantagens e limitações

**Vantagens possíveis:** auditabilidade do código quando há capacidade técnica para revisá-lo; possibilidade de adaptar e manter versões; colaboração e compartilhamento de correções; maior liberdade para selecionar fornecedor de suporte; e uso sem royalties de licença em diversos cenários, conforme termos aplicáveis.

**Limitações e custos possíveis:** exige competência para avaliar, integrar e manter; suporte pode depender de contratos separados ou de disponibilidade comunitária; compatibilidade de licenças pode ser complexa; há projetos com manutenção insuficiente; e migração, treinamento, operação e auditoria geram custos mesmo quando não há preço de licença.

## 6. Licenciamento do VirtualBox

A informação de licenciamento da FAQ oficial da Oracle, indicada como aplicável ao VirtualBox 7.1 e posteriores, distingue claramente duas peças [7]:

| Componente | Licença indicada pela Oracle | Consequência prática |
|---|---|---|
| Pacote-base VirtualBox | GNU General Public License versão 3 (GPLv3) | O pacote-base pode ser usado, modificado e redistribuído dentro das condições da GPLv3. A Oracle declara que Guest Additions também são GPLv3. |
| VirtualBox Extension Pack | VirtualBox Extension Pack Personal Use and Educational License (PUEL) | É uma licença própria, separada da GPL do pacote-base. A FAQ descreve uso pessoal e educacional conforme definições da PUEL e indica licença comercial para usos comerciais que não se enquadrem. Não redistribua o pacote sem licença específica para distribuição. |

Não trate “o VirtualBox é GPL” como afirmação aplicável a qualquer download com esse nome. O Extension Pack é separado, sujeito à sua licença própria; possuir o pacote-base não concede automaticamente direitos sobre o Extension Pack. A política e os termos podem mudar: na data de elaboração, 2026-12-04, consulte a página oficial e leia a PUEL vinculada à versão exata antes de instalar, usar, redistribuir ou implantar em organização [7].

A FAQ consultada informa que uso pessoal é limitado a uma instância instalada em um computador hospedeiro e acessada nesse mesmo host ou por um cliente conectado para exibição remota não comercial; define uso educacional como uso por professores ou estudantes em instituição acadêmica como parte do currículo; e exclui desses usos atividades comerciais ou operação de negócio, organização, órgão governamental ou instituição educacional. Para fins de conformidade, prevalece o texto integral da licença aplicável e a orientação atual da Oracle, não esta paráfrase [7].

## 7. Requisitos e contexto do laboratório

Este capítulo não instala software nem altera a VM. Para realizar as verificações abaixo, são necessários:

- Computador hospedeiro Windows 10/11 x86_64 com Oracle VirtualBox previamente instalado.
- Acesso ao VirtualBox Manager e ao Prompt de Comando ou PowerShell do Windows.
- VM de laboratório identificada como `LAMP-SRV01`, com AlmaLinux 9 x86_64 como linha principal para os capítulos operacionais seguintes.
- Utilizador administrativo Linux `adminlab`, com `sudo` conforme política local.
- Conectividade à página oficial de licenciamento da Oracle e acesso ao instalador/pacotes já usados.

**Compatibilidade da distribuição:** CentOS Linux 7 atingiu fim de vida em 30-06-2024; deve ser tratado apenas em contexto histórico, sem uso como linha de produção ou recomendação operacional corrente [9]. AlmaLinux 9 é a linha de referência para a família compatível com RHEL neste projeto. Este capítulo não mistura gestores de pacotes: não há instalação de pacotes Linux aqui. Nos capítulos de AlmaLinux, os exemplos de administração devem seguir ferramentas RHEL, como `dnf`, `httpd`, `firewalld` e NetworkManager; comandos históricos de CentOS 7 devem estar claramente separados [8] [9].

## 8. Planejamento

### 8.1 Arquitetura relevante

```mermaid
flowchart LR
    H[Windows 10/11 x86_64] --> V[VirtualBox pacote-base GPLv3]
    V --> VM[VM LAMP-SRV01]
    VM --> AL[AlmaLinux 9 x86_64]
    H -. opcional e separado .-> E[Extension Pack sob PUEL]
    E -. recursos adicionais conforme versão .-> V
```

### 8.2 Convenções deste ambiente

| Item | Valor ou regra |
|---|---|
| Host | Windows 10/11 x86_64 |
| Hipervisor | Oracle VirtualBox; versão exata a registrar no inventário |
| VM | `LAMP-SRV01` |
| Sistema operacional principal | AlmaLinux 9 x86_64 |
| Sistema histórico | CentOS Linux 7, somente para documentação/comparação histórica |
| Administrador Linux | `adminlab`, usando `sudo` apenas quando necessário |
| Rede / IP | Definidos pelo capítulo de rede; o capítulo atual não fixa IP nem abre portas |
| Domínio de referência futura | `wp.exemplo.test`, placeholder reservado a laboratório |
| Diretório de evidências | `C:\Users\<usuario>\Documents\VirtualBox-Licencas\` (criar manualmente se desejado) |
| Componentes sob análise | Pacote-base e, se instalado, Extension Pack separadamente |

### 8.3 Laboratório versus produção

No laboratório isolado, o objetivo é aprender a identificar os termos e registrar evidências. Em produção ou organização, valide as licenças com responsável jurídico/compliance e compras, sobretudo antes de uso do Extension Pack, distribuição de instaladores, oferta de VMs a terceiros, uso em treinamento institucional ou operação comercial. Não presuma que “não cobrei pelo download” torna uma redistribuição autorizada.

## 9. Procedimento operacional de verificação

Os passos abaixo são inventário de licença, não instalação. Não baixe pacotes de espelhos não oficiais nem aceite termos sem autorização organizacional.

### 9.1 Registrar a versão do VirtualBox no Windows

1. Abra o menu Iniciar, pesquise **Oracle VirtualBox** e execute o VirtualBox Manager. No menu **Ajuda > Sobre o VirtualBox**, anote a versão apresentada.
2. Para registrar pelo terminal, abra o **Prompt de Comando do Windows** como usuário comum. Execute `VBoxManage --version`:

```bat
VBoxManage --version
```

O executável deve estar no `PATH`. Se o Windows não localizar o comando, use o caminho padrão, ajustando-o apenas se o produto tiver sido instalado em outro local:

```bat
"C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

O comando consulta a versão do utilitário e do produto. Não requer privilégios administrativos. Resultado esperado: uma cadeia de versão, por exemplo `7.x.y`; não use esse exemplo como indicação da versão mais recente. Registre a saída junto à data de consulta e confira a licença correspondente àquela versão na FAQ oficial da Oracle [7].

### 9.2 Verificar se o Extension Pack está instalado

No mesmo Prompt de Comando, execute:

```bat
VBoxManage list extpacks
```

O comando lista os Extension Packs detectados pela instalação. Não requer privilégios administrativos em instalação padrão. Resultado esperado: um bloco com nome, versão e estado, ou indicação de que não há pacotes instalados. Compare a versão do Extension Pack com a do VirtualBox e consulte a PUEL pertinente. A presença na lista comprova apenas que está instalado; não comprova que o uso esteja autorizado.

### 9.3 Identificar o sistema convidado

Na VM `LAMP-SRV01`, abra um terminal Linux com o usuário `adminlab` e confirme a distribuição e arquitetura:

```bash
cat /etc/os-release
uname -m
```

São comandos somente de leitura e não requerem `sudo`. Resultado esperado: identificação de AlmaLinux e versão 9 na linha principal, e `x86_64` para a arquitetura prevista. Se aparecer CentOS Linux 7, classifique a VM como histórica e não a trate como base suportada; a data de EOL publicada pelo projeto CentOS é 30-06-2024 [9].

### 9.4 Reunir os documentos de licença

1. No navegador do host, abra a FAQ oficial de licenciamento do VirtualBox e siga o link para o texto PUEL e para o texto GPLv3 [7].
2. Para componentes de terceiros usados em código próprio, obtenha os arquivos `LICENSE`, `COPYING` e `NOTICE` da origem oficial do componente e arquive-os com a versão e a origem. Não confunda a licença do produto integrado com a licença individual de cada dependência.
3. Registre no inventário: nome do produto/componente, versão, origem, licença identificada, finalidade, ambiente pessoal/educacional/comercial, decisão aprovada e responsável pela validação. Não inclua chaves, tokens ou credenciais.

Modelo de registro para preencher localmente:

| Campo | Registro |
|---|---|
| Produto/componente | VirtualBox pacote-base / Extension Pack |
| Versão identificada | Preencher com saída real dos comandos ou do Manager |
| Licença | GPLv3 / PUEL, conforme componente |
| Finalidade e contexto | Laboratório, educação, uso comercial ou redistribuição |
| Fonte oficial consultada e data | URL oficial e data da consulta |
| Aprovador interno, quando aplicável | Nome/função conforme procedimento organizacional |

### 9.5 Interpretar o resultado sem extrapolar

- Se somente o pacote-base estiver instalado, aplique a referência GPLv3 ao pacote-base e verifique outros componentes individualmente.
- Se o Extension Pack estiver instalado, identifique quem usa, em que contexto e com que finalidade; compare esses fatos com a PUEL e obtenha aprovação quando necessária.
- Se a intenção for compartilhar o instalador do Extension Pack, não o faça sem autorização de distribuição da Oracle. A FAQ informa que as licenças usuais de uso não autorizam redistribuir os binários [7].
- Se a versão local e os termos consultados não coincidirem, interrompa a decisão de uso e consulte a documentação/licença específica da versão.

## 10. Segurança e aspectos jurídicos

### 10.1 Proteção do ambiente

Licença de software não substitui controles de segurança. Baixe o VirtualBox, as imagens de sistema e os complementos apenas de fontes oficiais. Verifique assinatura/hash quando o fornecedor disponibilizar instruções para o artefato específico. Restrinja direitos administrativos no Windows e `sudo` no AlmaLinux. Mantenha host, hipervisor e convidados atualizados; não exponha serviços administrativos da VM à Internet e não reutilize credenciais reais neste laboratório.

### 10.2 Pontos jurídicos essenciais no Brasil

A Lei nº 9.609/1998 trata da proteção da propriedade intelectual de programas de computador, determina a proteção autoral e dispõe que o uso de programa no país será objeto de contrato de licença; a lei também trata de titularidade e consequências de violações [10]. Software livre continua protegido por direitos autorais: a licença concede autorizações condicionadas, não equivale a domínio público.

Ao receber, modificar ou redistribuir software, respeite os avisos, as condições de licença, direitos de marca e licenças de componentes incluídos. A licença não necessariamente concede direito de usar marcas, nomes ou logotipos. A Apache 2.0, por exemplo, explicita que não concede licença geral de marcas [5]. Regras de licença são específicas de cada componente; manter inventário e evidências de conformidade ajuda a demonstrar diligência.

Este conteúdo é educativo e não constitui parecer jurídico. Questões de combinação de código, obras derivadas, distribuição de appliances, uso corporativo do Extension Pack, obrigações trabalhistas de titularidade e obrigações de fornecedores devem ser encaminhadas a profissional jurídico/compliance. A redação consolidada da lei e os termos atuais das licenças prevalecem sobre esta explicação [7] [10].

> [!WARNING]
> Não publique nem distribua o Extension Pack em repositórios, sites, compartilhamentos ou imagens de VM. A Oracle informa que a PUEL e a licença empresarial de uso não concedem por si só direito de redistribuir os binários; obtenha licença específica para distribuição, se aplicável [7].

> [!IMPORTANT]
> Não exponha SSH, Webmin, bancos de dados ou interfaces administrativas à Internet sem necessidade, arquitetura de controle de acesso e aprovação. Nunca coloque credenciais reais ou arquivos de licença/contrato confidenciais em logs públicos ou repositórios.

## 11. Integração com a infraestrutura

O pacote-base VirtualBox é instalado no host Windows e executa a máquina virtual. O sistema operacional convidado `LAMP-SRV01` funciona dentro dessa VM; a licença do sistema convidado, do servidor web, do banco de dados, do PHP, do WordPress e das ferramentas administrativas deve ser verificada individualmente. A licença do VirtualBox não determina a licença de todos os programas da VM.

| Componente | Onde está | Ação de conformidade neste projeto |
|---|---|---|
| VirtualBox pacote-base | Host Windows | Registrar versão; observar GPLv3 segundo Oracle. |
| Extension Pack, se utilizado | Host Windows | Tratar separadamente sob PUEL; confirmar o contexto de uso antes de instalar. |
| AlmaLinux 9 | VM `LAMP-SRV01` | Consultar avisos e licença de componentes/pacotes; não presumir uma licença uniforme. |
| Apache, MariaDB/MySQL, PHP, WordPress | VM, em capítulos posteriores | Conferir documentação e licença oficial da versão efetivamente selecionada antes de implantar ou redistribuir. |
| Imagem exportada OVF/OVA | Host/armazenamento de backup | Inventariar licenças de todos os componentes incluídos e proteger a imagem; a exportação não altera direitos. |

No fluxo de trabalho compartilhado, o Extension Pack é opcional e não deve ser requisito implícito. Se uma funcionalidade exigir o complemento, documente a necessidade, a licença e a aprovação antes de habilitá-lo.

## 12. Testes, validação e logs

### 12.1 Critérios de aprovação

Considere o inventário aprovado quando: a versão do host estiver registrada; o estado do Extension Pack estiver conhecido; o sistema convidado estiver identificado corretamente; a licença dos componentes estiver associada à versão; e o contexto de uso estiver confrontado com os termos oficiais. Um comando bem-sucedido não valida conformidade jurídica.

### 12.2 Evidências e registros

Guarde, em pasta acessível apenas aos responsáveis, a saída textual dos comandos, a data/hora da verificação, a URL da página consultada e a versão do produto. Evite capturas de tela com dados pessoais ou nomes de conta desnecessários. No Linux, os comandos de inventário não escrevem logs de sistema nem alteram configurações; no Windows, redirecionar a saída para arquivo é opcional:

```bat
VBoxManage --version > "%USERPROFILE%\Documents\VirtualBox-versao.txt"
VBoxManage list extpacks > "%USERPROFILE%\Documents\VirtualBox-extpacks.txt"
```

Execute como usuário do Windows que administra o VirtualBox. Os arquivos serão gravados em `Documents` do perfil atual; resultado esperado é texto com versão e estado do complemento. Proteja e atualize esses registros quando o software mudar. Eles são evidência operacional, não substituem contratos ou licenças.

## 13. Administração, manutenção e recuperação

Este capítulo não configura serviços de software, portanto não há daemon a iniciar ou parar, porta a abrir nem serviço Linux a reiniciar. A manutenção pertinente é de inventário e conformidade:

- Repetir a verificação de versão e Extension Packs após cada atualização do VirtualBox.
- Comparar a versão instalada com as páginas oficiais e os textos de licença atuais antes de nova instalação, implantação corporativa ou redistribuição [7].
- Atualizar o inventário de dependências quando novos pacotes forem adicionados à VM ou ao appliance.
- Manter cópias dos textos `LICENSE`/`NOTICE` e da documentação de aprovação junto ao inventário, com controle de acesso e cópia de segurança institucional.
- Em recuperação de host, reinstalar apenas a versão necessária obtida da fonte oficial e rever novamente licenças e complementos; não presumir que uma cópia antiga de Extension Pack pode ser redistribuída ou reutilizada fora dos termos.

Um backup da VM preserva dados e configurações, mas não transfere automaticamente direitos de uso ou distribuição dos programas contidos nela. Antes de entregar uma VM ou appliance a terceiros, inventarie os componentes e obtenha autorização para cada redistribuição aplicável.

## 14. Troubleshooting

| Problema | Causa provável | Diagnóstico | Solução |
|---|---|---|---|
| `VBoxManage` não é reconhecido no Windows | Diretório de instalação não está no `PATH` ou VirtualBox não está instalado. | Executar o caminho completo padrão informado na seção 9.1; verificar no Explorer se o arquivo existe. | Usar o caminho completo correto ou abrir terminal após instalação. Não alterar licença nem baixar executável de terceiros para contornar. |
| `VBoxManage list extpacks` não mostra complemento | Extension Pack pode não estar instalado, ou consulta foi feita em instalação diferente. | Conferir o caminho de `VBoxManage`, versão do Manager e resultado completo da listagem. | Confirmar se o complemento é realmente necessário. Se for, consultar os termos atuais e obter aprovação antes de instalar pela fonte oficial. |
| Extension Pack aparece, mas versão difere do VirtualBox | Complemento de versão incompatível ou atualização parcial. | Comparar `VBoxManage --version` com a versão do Extension Pack indicada pela listagem/Manager. | Não presumir funcionamento ou autorização; alinhar versões conforme documentação oficial da edição em uso, respeitando a PUEL. |
| Usuário interpreta “gratuito” como “sem restrições” | Confusão entre custo monetário e direitos licenciados. | Conferir a licença do componente e identificar as ações pretendidas: uso, modificação ou redistribuição. | Aplicar a licença escrita; consultar texto integral e encaminhar cenários comerciais/ambíguos a compliance. |
| Pacote-base é GPLv3, então presumem que o Extension Pack também é | Confusão entre componentes distribuídos separadamente. | Consultar FAQ oficial, seção de licenciamento, e identificar artefato instalado. | Tratar pacote-base e Extension Pack de forma independente; validar PUEL do Extension Pack [7]. |
| Uso de Extension Pack em instituição/empresa sem clareza de elegibilidade | Contexto pode ficar fora das definições de uso pessoal/educacional da PUEL. | Mapear quem usa, finalidade, host e se há atividade de negócio, organização ou uso institucional. | Suspender implantação até verificar o texto integral e obter licença/parecer apropriado junto à Oracle e à área jurídica. |
| Equipe pretende colocar Extension Pack em pasta compartilhada para terceiros | Licença de uso não implica direito de distribuição. | Identificar quem receberá os binários e consultar as regras de redistribuição na FAQ/PUEL. | Não compartilhar; obter licença específica de distribuição com a Oracle se o caso exigir [7]. |
| VM ainda executa CentOS Linux 7 como se fosse sistema suportado | Sistema confundido com alternativa atual ou cópia histórica. | `cat /etc/os-release` na VM e verificar ciclo de vida oficial do CentOS. | Marcar como legado, isolá-lo e planejar migração/reconstrução com AlmaLinux 9 para a linha principal; não apresentar CentOS 7 como suportado [8] [9]. |
| Inventário não registra licença de pacotes da VM | Assume-se incorretamente que a licença do hipervisor cobre o convidado. | Rever lista de pacotes, arquivos de licença e documentação dos capítulos de instalação. | Manter inventário separado por componente e versão; consultar fontes oficiais e preservar `LICENSE`/`NOTICE` quando aplicáveis. |

## 15. Checklist de conclusão

- [x] Identifiquei software livre como liberdade de uso, estudo, modificação e compartilhamento, não como sinônimo de preço zero.
- [x] Sei distinguir GPLv3, LGPL, MIT e Apache 2.0 em nível introdutório e reconheço que cada texto tem obrigações próprias.
- [x] Registrei a versão real do VirtualBox no host Windows 10/11 x86_64.
- [x] Verifiquei separadamente se existe Extension Pack instalado.
- [x] Consultei a licença específica aplicável ao Extension Pack antes de qualquer uso relevante.
- [x] Identifiquei `LAMP-SRV01` como VM AlmaLinux 9 x86_64 na linha principal.
- [x] Reconheço CentOS Linux 7 como EOL desde 30-06-2024 e apenas histórico.
- [x] Sei que o licenciamento do VirtualBox não substitui a verificação das licenças do sistema convidado e das aplicações.
- [x] Não compartilhei binários do Extension Pack sem direito expresso de distribuição.
- [x] Arquivei evidências sem credenciais ou segredos reais.
- [x] Encaminhei uso comercial, redistribuição ou dúvida jurídica à área responsável.

## 16. Referências

As URLs abaixo são fontes primárias para conceitos, licenças ou ciclo de vida. A documentação e os termos podem ser atualizados; como esta edição foi elaborada em 2026-12-04, confirme a versão e a página oficial antes de tomar decisões de implantação.

- https://www.gnu.org/philosophy/free-sw.html "GNU — O que é software livre e as quatro liberdades"
- https://opensource.org/osd "Open Source Initiative — The Open Source Definition"
- https://www.gnu.org/licenses/licenses.html "GNU — Lista e explicação das licenças GNU GPL e LGPL"
- https://opensource.org/license/mit "Open Source Initiative — The MIT License"
- https://www.apache.org/licenses/LICENSE-2.0 "Apache Software Foundation — Apache License, Version 2.0"
- https://www.gnu.org/gnu/linux-and-gnu.html "GNU — Linux and the GNU System"
- https://www.virtualbox.org/wiki/Licensing_FAQ "Oracle VirtualBox — Licensing FAQ"
- https://almalinux.org/ "AlmaLinux OS — Projeto, comunidade e compatibilidade com RHEL"
- https://www.centos.org/centos-linux/ "CentOS Project — CentOS Linux e data de fim de vida do CentOS Linux 7"
- https://www.planalto.gov.br/ccivil_03/leis/l9609.htm "Presidência da República — Lei nº 9.609, de 19 de fevereiro de 1998"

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
