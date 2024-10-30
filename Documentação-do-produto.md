# Documentação do Sistema de Coleta de Dados de Estações Meteorológicas

## 1. Visão Geral do Produto

<p>O Sistema de Coleta de Dados de Estações Meteorológicas é uma solução desenvolvida para a Tecsus, visando expandir seu portfólio para o monitoramento ambiental. O sistema consiste em estações meteorológicas de baixo custo, um servidor para recepção e processamento de dados, e um portal web para visualização e análise dos dados coletados.</p>

<p> 1.1 Objetivo:</p>

<p>O objtivo deste projeto é desenvolver uma solução web que auxilie na coleta, processamento e visualização de dados gerados por estações meteorológica. O sistema desenvolvido deverá ser capaz de exibir dashboards interativos com as informações meteorológicas em tempo real, além de gerar relatórios e alertas automáticos. Além disso, a plataforma terá uma função educativa, explicando os cálculos e conceitos matemáticos por trás dos parâmetros meteorológicos, promovendo o aprendizado por meio da prática e do uso de problemas reais.​</p>

<p> 1.2 Público-alvo</p>


<p>- Administradores do sistema</p>
<p>- Usuários visualizadores</p>
<p>- Alunos do ensino médio</p>
<p>- Público em geral</p>

## 2. Arquitetura do Sistema

<p>A arquitetura do sistema é dividida em três camadas principais: Backend, Sistema de Inventário e Frontend. Cada camada tem componentes específicos que trabalham em conjunto para fornecer a funcionalidade completa do sistema.</p>

![image](https://github.com/user-attachments/assets/3e76fa51-dda7-4f4b-ba2e-2764854f9b23)

<p> 2.1 Componentes Principais</p>

<p> Backend

<p>- Estações Meteorológicas: Dispositivos de hardware que coletam dados meteorológicos, equipados com DATALOGGER para registro e transmissão de dados.</p>
<p>- Coletor de Dados (Servidor HTTP): Recebe os dados das estações via requisições HTTP POST.</p>
<p>- 1ª Etapa de Tratamento de Dados: Inclui a coleta de dados e o tratamento inicial das informações recebidas.</p>
<p>- Banco de Dados Raw/Relacional: Armazena os dados brutos coletados.</p>

<p> Sistema de Inventário</p>

<p>- Gerenciamento de Sistema: Controla aspectos gerais do sistema.</p>
<p>- Gerenciamento de Estações e Parâmetros: Gerencia as estações meteorológicas e seus parâmetros de coleta.</p>

<p> 2ª Etapa de Tratamento de Dados e Enriquecimento de Dados</p>

<p>- Enriquecimento de Dados: Processa e enriquece os dados coletados.</p>
<p>- Correlações/Dados/Parâmetros: Analisa correlações entre diferentes dados e parâmetros.</p>

<p> Frontend</p>

<p>- Funcionalidades Administrativas: Interface para gerenciamento do sistema (Cargo Administrador).</p>
<p>- Dashboards e Gráficos Interativos: Visualização dos dados coletados e processados.</p>
<p>- Geração de Dashboards e Gráficos: Criação de relatórios visuais (Cargo Visualizador).</p>

<p> 2.2 Fluxo de Dados</p>

<p>1. As Estações Meteorológicas coletam dados através de seus sensores.</p>
<p>2. Os dados são enviados via requisição HTTP POST para o Coletor de Dados no Backend.</p>
<p>3. O Backend realiza a 1ª Etapa de Tratamento de Dados e armazena no Banco de Dados Não Relacional.</p>
<p>4. O Sistema de Inventário gerencia as estações e parâmetros.</p>
<p>5. A 2ª Etapa de Tratamento de Dados realiza o enriquecimento e correlações dos dados.</p>
<p>6. O Frontend acessa os dados processados para exibição em dashboards e relatórios.</p>

<p> 2.3 Tecnologias Utilizadas</p>

<p>- Backend: Typescript e Node.js</p>
<p>- Frontend: React e Typescript</p>
<p>- Banco de Dados: MySQL (Relacional) e MongoDB (Raw)</p>
<p>- IoT: Conceitos aplicados na coleta e transmissão de dados das estações meteorológicas</p>

## 3. Funcionalidades

<p> 3.1 Coleta de Dados</p>

<p>- Desenvolvimento de datalogger para estação meteorológica</p>
<p>- Montagem de estações meteorológicas</p>
<p>- Coleta periódica de dados (direção e velocidade do vento, índice pluviométrico, umidade, temperatura e pressão)</p>

<p> 3.2 Processamento e Armazenamento</p>

<p>- Recepção dos dados das estações meteorológicas</p>
<p>- Tratamento e armazenamento dos dados recebidos</p>

<p>3.3 Visualização e Análise</p>

<p>- Dashboards para visualização dos parâmetros meteorológicos</p>
<p>- Geração de alertas</p>
<p>- Mínimo de 3 relatórios</p>

<p> 3.4 Gerenciamento</p>

<p>- Cadastro das estações, parâmetros, alertas e usuários</p>
<p>- Controle de acesso (perfil administrador, perfil usuário visualizador)</p>

<p> 3.5 Educacional</p>

<p>- Tutorial para alunos sobre o significado de cada parâmetro meteorológico</p>
<p>- Demonstração de conceitos matemáticos envolvidos nos cálculos dos parâmetros</p>

## 4. Uso do Sistema

<p>O sistema oferece diferentes funcionalidades dependendo do tipo de usuário:</p>

<p> 4.1 Usuários Visualizadores</p>

<p>- Acesso aos dashboards com dados coletados das estações meteorológicas</p>
<p>- Geração de relatórios a partir dos dashboards</p>
<p>- Acesso à página educacional com informações sobre parâmetros meteorológicos</p>

<p> 4.2 Administrador (ADM)</p>

<p>- Acesso a todas as funcionalidades do Usuário Visualizador</p>
<p>- CRUD (Criar, Ler, Atualizar, Deletar) de estações meteorológicas</p>
<p>- CRUD de alertas</p>
<p>- CRUD de usuários</p>
<p>- CRUD de parâmetros meteorológicos</p>

<p> Utilização do Sistema</p>
<p> Para utilizar o sistema como ADM, siga estes passos:</p>
</br>

<p>1. Faça login com sua conta de Adminstrador</p>
<p>2. Acesse o menu de "Administração"</p>
<p>3. Utilize as opções de gerenciamento de Usuário, Estações, Alertas e Parâmetros</p>

<p> Para utilizar o sistema como Usuário Visualizador, siga estes passos:</p>
</br>

<p>1. Na página inicial, selecione a funcionalidade desejada no menu principal</p>
<p>2. Para visualizar dashboards, escolha a opção correspondente e selecione os parâmetros de interesse</p>
<p>3. Para gerar relatórios, use a opção de exportação disponível nos dashboards</p>
<p>4. Acesse a página educacional através do menu "Educação", para ver explicações sobre o significado de cada parâmetro meteorológico e demonstrações de conceitos matemáticos envolvidos nos cálculos dos parâmetros</p>
</br>

**OPCIONAL**
<p>1. Crie e/ou faça login em sua conta</p>
<p>2. Logado em sua conta seu progresso na aba de educação será salva</p>


## 5. Sistema de Alertas

<p>O sistema registra os Alertas gerados em um histórico. Armazenando hora, data, estação, parâmetro responsável e a descrição do que ocorreu. Este Alerta é demonstrado visualmente no site.</p>

## 6. Glossário

<p>- Backend: Parte do sistema que processa dados, gerencia a lógica de negócios e se comunica com o banco de dados. No nosso sistema, é responsável por receber, processar e armazenar os dados das estações meteorológicas.</p>
<p>- Frontend: Interface do usuário com a qual os usuários interagem diretamente. Em nosso sistema, inclui os dashboards, formulários e páginas educacionais que os usuários veem e utilizam no navegador.</p>
<p>- Banco de Dados: Sistema de armazenamento estruturado de dados. No nosso caso, usamos MySQL e MongoDB para armazenar informações sobre estações, medições, usuários e configurações do sistema.</p>
<p>- Datalogger: Dispositivo eletrônico que registra dados ao longo do tempo. Em nossas estações meteorológicas, o datalogger coleta e armazena temporariamente as medições dos sensores antes de transmiti-las ao servidor.</p>
<p>- Dashboard: Painel visual que apresenta informações importantes de forma concisa e intuitiva. Nossos dashboards exibem dados meteorológicos em tempo real e históricos através de gráficos e tabelas.</p>
<p>- IoT (Internet das Coisas): Rede de dispositivos físicos conectados à internet, capazes de coletar e trocar dados. Nossas estações meteorológicas são exemplos de dispositivos IoT, coletando e transmitindo dados ambientais automaticamente.</p>
<p>- Estação Meteorológica: Conjunto de instrumentos e sensores que medem variáveis atmosféricas como temperatura, umidade, pressão, velocidade do vento e precipitação. Em nosso sistema, são os dispositivos de hardware que coletam dados ambientais em campo.</p>
<p>- Fator: Fator de conversão ou ajuste para o parâmetro.</p>
<p>- Offset: Valor de compensação para ajuste fino das medições.</p>
<p>- Unidade de Medida: Representações das grandezas físicas utilizadas em diversas áreas do conhecimento com o intuito de quantificar uma matéria, uma sensação, o tempo ou o tamanho de algo.</p>