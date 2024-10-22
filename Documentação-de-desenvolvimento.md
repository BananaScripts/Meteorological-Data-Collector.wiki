<h1 align="center">Documentação de desenvolvimento</h1>

<p align="center">
     <a href="#metodologia">Metodologia</a> •
     <a href="#padroes">Padrões</a> •
     <a href="#branches">Branches</a> •
     <a href="#rotas">Documentação das rotas</a> •
     <a href="#entregas">Entregas</a> •
     <a href="#backlog">Backlog</a> •
</p>

<span id="metodologia">

<h2>Metodologia Scrum</h2>

<h4>O Scrum é uma estrutura ágil para gerenciamento e desenvolvimento de produtos complexos. Ele é amplamente utilizado no desenvolvimento de software, mas pode ser aplicado em uma variedade de projetos que exijam adaptabilidade, colaboração e entrega incremental de valor. O Scrum é centrado em pessoas e na forma como elas trabalham juntas para atingir objetivos comuns, promovendo transparência, inspeção e adaptação contínua durante o processo.</h4>

<span id="padroes">

<h2>Padrões estabelecidos pela equipe: </h2>

<h4>Nesse tópico é abordado padrões definidos pela equipe, sendo eles padrões de branches, commits e PR's.</h4>

<h3>Padrões de branches: </h3>
<p>Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.<p>

<h3>Padrões de commits: </h3>
<p>Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.</p>
<p>Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:
<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 
</p>

<h3>Padrão da descrição do <i>pull request</i>: </h3>
<p>Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18</p>


<span id="branches">

<h2>🗂 Branches:</h2>

Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto. | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ para desenvolvimento de _tasks_, originária da _branch_ _development_. |

<span id="rotas">

<h2> 🔀 Rotas: </h2>

<a href="https://app.swaggerhub.com/apis-docs/KAUERIKI/Seth/1.0.0"> Documentação de rotas no swagger </a>

<span id="entregas">

### Entregas✅

Sprint ID | Data | Status | Relatório |
----------|------| --------|--------- |
#1 | 09.09.2024 - 29.09.2024 | ✅ | <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/wiki/Sprint-%E2%80%90-1">Sprint 1</a>
#2 | 30.09.2024 - 20.10.2024 | ❌ | <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/wiki/Sprint-%E2%80%90-2">Sprint 2</a> 
#3 | 21.10.2024 - 10.11.2024 | ❌ | <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/wiki/Sprint-%E2%80%90-3">Sprint 3</a>
#4 | 11.11.2024 - 01.12.2024 | ❌ | <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/wiki/Sprint-%E2%80%90-4">Sprint 4</a>

<span id="backlog">

## Backlog

### Requisitos

| **ID** | **Requisitos Funcionais**                                                           | **Prioridade** |
|--------|-------------------------------------------------------------------------------------|----------------|
| 1      | Desenvolvimento de um datalogger para uma estação meteorológica                                                           | Alta           |
| 2      | Montagem de uma estação meteorológica                                                          | Alta           |
| 3      | Gerenviamento das estações, parâmetros, alertas e usuários                                                             | Alta           |
| 4      | Recepção de dados das estações meteorológicas                                                             | Alta           |
| 5      | Dashboards para visualização dos parâmetros meteorológicos                                     | Média          |
| 6      | Geração de alertas        | Média          |
| 7      | Tutorial para os alunos do significado de cada parâmetro meteorológico                          | Média          |

| **ID** | **Requisitos Não Funcionais**                                                    |
|--------|----------------------------------------------------------------------------------|
| 1      | Prezar pelo o UX dos dashboards                                                                |
| 2      | Instigar nos alunos do ensino médio o gosto pe pelo estudo através da aprendizagem baseada em problemas                                                                     |
| 3      | Documentaçôes de rotas das APIs                      |
| 4      | Pipeline de IC | 
| 5      | Deploy automático |

## Product Backlog📖

| **ID** | **Descrição**                                                                                             | **Sprint** | **Dificuldade** | **Prioridade** |
|--------|-----------------------------------------------------------------------------------------------------------|------------|-----------------|----------------|
| 1      | Desenvolver uma tela de cadastro para estação com campos para nome, localização e UUID único. Validar dados e evitar duplicidades. | 1          | Média           | Alta           |
| 2      | Criar uma interface intuitiva para listar todas as estações cadastradas.                                   | 1          | Média           | Alta           |
| 3      | Implementar a funcionalidade de editar informações das estações                                            | 1          | Média           | Alta           |
| 4      | Desenvolver uma opção de exclusão e edição das estações.                                                   | 1          | Baixa           | Alta           |
| 5      | Definir e configurar tipos de parâmetros monitorados por estação, como nome, unidade e fator de conversão. | 1          | Alta            | Alta           |
| 6      | Editar tipos de parâmetros monitorados por estação, com atualização de nome, unidade e fator de conversão. | 1          | Alta            | Alta           |
| 7      | Criar uma tela para exibir todos os tipos de parâmetros cadastrados com suas unidades e fatores.           | 1          | Média           | Alta           |
| 8      | Permitir exclusão de parâmetros, garantindo que não haja dados vinculados antes de proceder.               | 1          | Baixa           | Alta           |
| 9      | Desenvolver formulário de cadastro de usuários com nome, email, senha.                                     | 1          | Média           | Alta           |
| 10     | Criar uma tela para listar todos os usuários cadastrados.                                                  | 1          | Baixa           | Alta           |
| 11     | Implementar funcionalidade de edição de usuários, permitindo alteração de nome, email e senha.             | 1          | Média           | Alta           |
| 12     | Desenvolver opção de exclusão de usuários, garantindo que não haja dados críticos vinculados ao usuário antes da exclusão. | 1 | Baixa           | Alta           |
| 13     | Implementar a definição de condições de alerta para cada parâmetro monitorado.                              | 1          | Alta            | Alta          |
| 14     | Implementar opções de excluir e editar alerta.                                                              | 1          | Alta            | Alta          |
| 15     | Modelar banco da dados relacional MySQL onde serão armazenados os dados de Estação, Parâmetro, Dados do Parâmetro, Tipo do Parâmetro, Alertas, Histórico dos Alertas e Usuário. | 1          | Média           | Alta           |
| 16     | Desenvolver a arquitetura do projeto, englobando a estrutura geral do sistema.                             | 1          | Alta            | Alta           |
| 17     | Refatorar Código do Backend                                                                                | 2          | Média           | Alta           |
| 18     | Sistema de login e criação de conta                                                                                          | 2          | Média           | Alta         |
| 19     | Simular envio de dados das estações                                                                        | 2          | Média           | Média          |
| 20     | Desenvolver sistema para organizar e processar dados recebidos, descartando informações inválidas.         | 2          | Média           | Média          |
| 21     | Criar Banco de dados não relacional                                                                              | 2          | Baixa           | Média          |
| 22     | Implementar Dashboards interativos para os usuários visualizarem os dados coletados pelas estações, incluindo gráficos. | 2          | Baixa           | Média          |     
| 23     | Deploy do banco de dados na web                                                                                     | 2          | Média           | Média          |
| 24     | Implementar banco de dados no prisma                                                                       | 2          | Média           | Média          |
| 25     | Implementar as estações meterológicas funcionando no sistema.                                             | 3          | Alta            | Alta           |
| 26     | Implementar a recepção automática dos dados das estações, registrando data e hora de envio também.         | 3          | Alta            | Média          |
| 27     | O sistema deve identificar estações pelo UUID único ao receber dados e validar a integridade das informações. | 3          | Alta            | Média          |
| 28     | Desenvolver sistema para organizar e processar dados recebidos, descartando informações inválidas.          | 3          | Alta            | Média          |
| 29     | Desenvolver sistema de notificações automáticas para os alertas quando acionadas.                           | 3          | Média           | Alta          |
| 30     | O sistema deve registrar automaticamente alertas armazenado no histórico de alertas, armazenando data, estação e parâmetro responsável. | 3           | Média           | Alta          |
| 31     | Criar uma tela de histórico de alertas, com filtros por data, estação e tipo de parâmetro. | 3           | Média           | Alta          |
| 32     | Desenvolver resposta visual no frontend do alerta gerado.  | 3           | Média           | Alta          |
| 33     | Adicionar a funcionalidade de acessar textos explicativos detalhados para cada tipo de parâmetro monitorado. | 4          | Baixa           | Baixa          |
| 34     | Criar telas que mostrem explicações visuais sobre o significado e importância de cada parâmetro meteorológico, ajudando o usuário a interpretar os dados. | 4 | Baixa | Baixa |

<a href="/Docs/BacklogPorSprint.pdf">Backlog separado por Sprint</a>

## User Stories 📖

| **ID dos Requisitos** | **User Stories**                                                                                                              | **ID Product Backlog** |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------|------------------------|
| 3                     | Como administrador, quero cadastrar novas estações meteorológicas, fornecendo informações como nome, localização e UUID, para que elas possam enviar dados ao sistema. | 1                      |
| 3                     | Como administrador, quero uma interface intuitiva para visualizar e gerenciar todas as estações cadastradas e verificar suas informações. | 2                      |
| 3                     | Como administrador, quero editar as informações de uma estação já cadastrada, como nome ou localização, para manter os dados atualizados. | 3                      |
| 3                     | Como administrador, quero excluir uma estação meteorológica do sistema para remover estações que não estão mais em uso. | 4                      |
| 3                     | Como administrador, quero definir e configurar os tipos de parâmetros monitorados por cada estação, garantindo a coleta de dados adequados. | 5                      |
| 3                     | Como administrador, quero editar os tipos de parâmetros monitorados por cada estação para ajustar medições conforme necessário. | 6                      |
| 3                     | Como administrador, quero visualizar uma lista dos tipos de parâmetros com suas unidades de medida e fatores para ajustar configurações. | 7                      |
| 3                     | Como administrador, quero excluir tipos de parâmetros que não são mais necessários para o monitoramento das estações. | 8                      |
| 6                     | Como administrador, quero configurar alertas baseados em parâmetros monitorados, para que o sistema me avise quando valores críticos forem atingidos. | 13                     |
| 6                     | Como usuário, quero receber notificações automáticas quando um alerta for acionado, para que eu possa tomar as medidas necessárias. | 30                     |
| 6                     | Como administrador, quero que o sistema registre automaticamente os alertas gerados, incluindo o parâmetro que os causou, o valor registrado e a hora do evento. | 31                     |
| 6                     | Como administrador, quero visualizar um histórico dos alertas gerados para revisar eventos anteriores e identificar padrões. | 32                     |
| 3                     | Como administrador, quero cadastrar novos usuários, fornecendo nome, email e senha, para que o sistema controle permissões e acesso seguro. | 9                      |
| 3                     | Como administrador, quero visualizar uma lista de todos os usuários cadastrados no sistema, com detalhes como nome e nível de acesso, para monitorar quem tem acesso. | 10                     |
| 3                     | Como administrador, quero editar as informações de um usuário já cadastrado, como nome ou senha, para manter dados sempre atualizados e garantir segurança. | 11                     |
| 3                     | Como administrador, quero excluir usuários do sistema para manter a integridade dos dados. | 12                     |
| 4                     | Como administrador, quero que o sistema receba os dados enviados pelas estações meteorológicas, para que sejam processados e armazenados corretamente. | 22                     |
| 4                     | Como sistema, preciso identificar cada estação pelo UUID e registrar a data e hora do envio dos dados, garantindo rastreabilidade. | 21                     |
| 4                     | Como sistema, preciso processar e organizar os dados recebidos, descartando informações desnecessárias para armazenar apenas parâmetros relevantes. | 20                     |
| 5                     | Como usuário, quero visualizar os dados coletados das estações meteorológicas através de dashboards, para monitorar as condições climáticas de forma eficiente. | 24                     |
| 6                     | Como usuário, quero acessar textos que expliquem o significado de cada parâmetro meteorológico, para entender os conceitos monitorados pelas estações. | 35                     |
| 7                     | Como usuário, quero telas navegáveis que me permitam visualizar explicações sobre os parâmetros meteorológicos e os dados coletados em dashboards, para uma experiência educativa integrada. | 36                     |
| 3                     | Como usuário, quero criar uma conta e logar no site.                                                                    | 18                     |
| 4                     | Como usuário, quero que o sistema permita simular o envio de dados das estações, para testar a funcionalidade antes de implementá-la. | 19                     |
| 5                     | Como usuário, quero que o sistema organize e processe dados recebidos, descartando informações inválidas para garantir a qualidade dos dados. | 20                     |
| 4                     | Como usuário, quero que o sistema identifique estações pelo UUID único ao receber dados e valide a integridade das informações. | 27                     |
| 4                     | Como administrador, quero implementar dashboards interativos para que os usuários visualizem os dados coletados pelas estações, incluindo gráficos. | 29                     |
| 4                     | Como desenvolvedor, quero criar um banco de dados não relacional MongoDB para coletar e tratar dados das estações meteorológicas, integrando com o banco de dados relacional MySQL. | 34                     |
