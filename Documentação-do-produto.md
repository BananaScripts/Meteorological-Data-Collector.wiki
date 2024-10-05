# Documentação do Sistema de Coleta de Dados de Estações Meteorológicas

## 1. Visão Geral do Produto

O Sistema de Coleta de Dados de Estações Meteorológicas é uma solução desenvolvida para a Tecsus, visando expandir seu portfólio para o monitoramento ambiental. O sistema consiste em estações meteorológicas de baixo custo, um servidor para recepção e processamento de dados, e um portal web para visualização e análise dos dados coletados.

### 1.1 Objetivo

Coletar, processar e apresentar dados meteorológicos de forma eficiente e educativa, proporcionando uma ferramenta para monitoramento ambiental e aprendizagem baseada em problemas para alunos do ensino médio.

### 1.2 Público-alvo

- Administradores do sistema
- Usuários visualizadores
- Alunos do ensino médio
- Público em geral

## 2. Arquitetura do Sistema

A arquitetura do sistema é dividida em três camadas principais: Backend, Sistema de Inventário e Frontend. Cada camada tem componentes específicos que trabalham em conjunto para fornecer a funcionalidade completa do sistema.

### 2.1 Componentes Principais

### Backend

- Estações Meteorológicas: Dispositivos de hardware que coletam dados meteorológicos.
- Datalogger: Componente responsável por registrar e transmitir os dados coletados pelas estações.
- Tratamento de Dados: Inclui a coleta de dados e o tratamento inicial das informações recebidas.
- Banco de Dados Não Relacional: Armazena os dados brutos coletados.
- Banco de Dados Relacional: Recebe os dados coletados e tratados do Banco de Dados Não Relacional

### Frontend

- Funcionalidades Administrativas: Interface para gerenciamento do sistema.
- Dashboards e Gráficos Interativos: Visualização dos dados coletados e processados.
- Geração de Dashboards e Gráficos: Criação de relatórios visuais.

### 2.2 Tecnologias Utilizadas

O sistema utiliza as seguintes tecnologias:

- Backend: Typescript e Node.js
- Frontend: React e Typescript
- Banco de Dados: MySQL e MongoDB
- IoT: Conceitos aplicados na coleta e transmissão de dados das estações meteorológicas

## 3. Funcionalidades

### 3.1 Coleta de Dados

- Desenvolvimento de datalogger para estação meteorológica
- Montagem de estações meteorológicas
- Coleta periódica de dados (direção e velocidade do vento, índice pluviométrico, umidade, temperatura e pressão)

### 3.2 Processamento e Armazenamento

- Recepção dos dados das estações meteorológicas
- Tratamento e armazenamento dos dados recebidos

### 3.3 Visualização e Análise

- Dashboards para visualização dos parâmetros meteorológicos
- Geração de alertas
- Mínimo de 3 relatórios

### 3.4 Gerenciamento

- Cadastro das estações, parâmetros, alertas e usuários
- Controle de acesso (perfil administrador, perfil usuário visualizador)

### 3.5 Educacional

- Explicação para alunos sobre o significado de cada parâmetro meteorológico
- Demonstração de conceitos matemáticos envolvidos nos cálculos dos parâmetros

## 4. Uso do Sistema

O sistema oferece diferentes funcionalidades dependendo do tipo de usuário:

### 4.1 Usuários Visualizadores

- Acesso aos dashboards com dados coletados das estações meteorológicas
- Geração de relatórios a partir dos dashboards
- Acesso à página educacional com informações sobre parâmetros meteorológicos

### 4.2 Administrador (ADM)

- Acesso a todas as funcionalidades do Usuário Visualizador
- CRUD (Criar, Ler, Atualizar, Deletar) de estações meteorológicas
- CRUD de alertas
- CRUD de usuários
- CRUD de parâmetros meteorológicos

### Utilização do Sistema
### Para utilizar o sistema como ADM, siga estes passos:</br>

**OBRIGATÓRIO**
1. Faça login com sua conta de Adminstrador
2. Acesse o menu de "Administração"
3. Utilize as opções de gerenciamento de Usuário, Estações, Alertas e Parâmetros

### Para utilizar o sistema como Usuário Visualizador, siga estes passos:</br>

**OBRIGATÓRIO**
1. Na página inicial, selecione a funcionalidade desejada no menu principal
2. Para visualizar dashboards, escolha a opção correspondente e selecione os parâmetros de interesse
3. Para gerar relatórios, use a opção de exportação disponível nos dashboards
4. Acesse a página educacional através do menu "Educação", para ver explicações sobre o significado de cada parâmetro meteorológico e demonstrações de conceitos matemáticos envolvidos nos cálculos dos parâmetros</br>

**OPCIONAL**
1. Crie e/ou faça login em sua conta
2. Logado em sua conta seu progresso na aba de educação será salva


## 5. Sistema de Alertas

O sistema registra os Alertas gerados em um histórico. Armazenando hora, data, estação, parâmetro responsável e a descrição do que ocorreu. Este Alerta é demonstrado visualmente no site.

## 6. Glossário

Definições dos termos técnicos utilizados no sistema e na área de meteorologia:
- Backend: Parte do sistema que processa dados, gerencia a lógica de negócios e se comunica com o banco de dados. No nosso sistema, é responsável por receber, processar e armazenar os dados das estações meteorológicas.
- Frontend: Interface do usuário com a qual os usuários interagem diretamente. Em nosso sistema, inclui os dashboards, formulários e páginas educacionais que os usuários veem e utilizam no navegador.
- Banco de Dados: Sistema de armazenamento estruturado de dados. No nosso caso, usamos MySQL e MongoDB para armazenar informações sobre estações, medições, usuários e configurações do sistema.
- Datalogger: Dispositivo eletrônico que registra dados ao longo do tempo. Em nossas estações meteorológicas, o datalogger coleta e armazena temporariamente as medições dos sensores antes de transmiti-las ao servidor.
- Dashboard: Painel visual que apresenta informações importantes de forma concisa e intuitiva. Nossos dashboards exibem dados meteorológicos em tempo real e históricos através de gráficos e tabelas.
- IoT (Internet das Coisas): Rede de dispositivos físicos conectados à internet, capazes de coletar e trocar dados. Nossas estações meteorológicas são exemplos de dispositivos IoT, coletando e transmitindo dados ambientais automaticamente.
- Estação Meteorológica: Conjunto de instrumentos e sensores que medem variáveis atmosféricas como temperatura, umidade, pressão, velocidade do vento e precipitação. Em nosso sistema, são os dispositivos de hardware que coletam dados ambientais em campo.
- Fator: Fator de conversão ou ajuste para o parâmetro.
- Offset: Valor de compensação para ajuste fino das medições.
- Unidade de Medida: Representações das grandezas físicas utilizadas em diversas áreas do conhecimento com o intuito de quantificar uma matéria, uma sensação, o tempo ou o tamanho de algo.