# Documentação do Sistema de Coleta de Dados de Estações Meteorológicas

## 1. Visão Geral do Produto

O Sistema de Coleta de Dados de Estações Meteorológicas é uma solução desenvolvida para a Tecsus, visando expandir seu portfólio para o monitoramento ambiental. O sistema consiste em estações meteorológicas de baixo custo, um servidor para recepção e processamento de dados, e um portal web para visualização e análise dos dados coletados.

### 1.1 Objetivo:

O objtivo deste projeto é desenvolver uma solução web que auxilie na coleta, processamento e visualização de dados gerados por estações meteorológica. O sistema desenvolvido deverá ser capaz de exibir dashboards interativos com as informações meteorológicas em tempo real, além de gerar relatórios e alertas automáticos. Além disso, a plataforma terá uma função educativa, explicando os cálculos e conceitos matemáticos por trás dos parâmetros meteorológicos, promovendo o aprendizado por meio da prática e do uso de problemas reais.​

### 1.2 Público-alvo


- Administradores do sistema
- Usuários visualizadores
- Alunos do ensino médio
- Público em geral

### 1.3 Requisitos

### Requisitos Funcionais

| **ID** | **Requisitos Funcionais**                                                           | **Prioridade** |
|--------|-------------------------------------------------------------------------------------|----------------|
| 1      | Captação de dados das estações ao longo do tempo                                    | Alta           |
| 2      | Montagem de uma estação meteorológica                                               | Alta           |
| 3      | Gerenciamento das estações, parâmetros, alertas e usuários                          | Alta           |
| 4      | Recepção de dados das estações meteorológicas                                       | Alta           |
| 5      | Dashboards para visualização dos parâmetros meteorológicos                          | Média          |
| 6      | Geração de alertas                                                                  | Média          |
| 7      | Visualização dos alertas quando disparados                                          | Média          |
| 8      | Tutorial para os alunos sobre o significado de cada parâmetro meteorológico         | Média          |
| 9      | Cricação de conta para diferenciar ADM de Usuário                                   | Média          |

### Requisitos Não Funcionais

| **ID** | **Requisitos Não Funcionais**                                          |
|--------|-----------------------------------------------------------------------|
| 10      | Implementar CI/CD                                                     |
| 11     | Instigar nos alunos do ensino médio o gosto pelo estudo através da aprendizagem baseada em problemas |
| 12     | Documentação                                                          | 
| 13     | Deploy automático                                                     |

### 1.4 Product Backlog

| **Requisito** | **ID** | **Item**                                                                                               | **Prioridade** |
|---------------|--------|--------------------------------------------------------------------------------------------------------|----------------|
| 3             | 1      | Gerenciamento completo das estações: cadastro, listagem, edição, exclusão e visualização               | Alta           |
| 3             | 2      | Gerenciamento de parâmetros monitorados: definição, listagem, edição, exclusão e visualização          | Alta           |
| 3             | 3      | Gerenciamento de usuários: cadastro, listagem, edição, exclusão e visualização                         | Alta           |
| 6             | 4      | Gerenciamento de alertas: definição de condições, visualização e histórico, com opções de exclusão e edição | Alta           |
| 4             | 5      | Implementação do banco de dados relacional para armazenar dados de estações, parâmetros e alertas      | Alta           |
| 5             | 6      | Dashboards interativos para visualização de dados coletados                                            | Média          |
| 1             | 7      | Processamento de dados: recepção automática das estações e organização dos dados recebidos             | Média          |
| 7             | 8      | Sistema de notificações automáticas para alertas, com registro no histórico                            | Média          |
| 8             | 9      | Montagem física e operacional de uma estação meteorológica                                             | Média          |
| 12            | 10     | Deploy do sistema e banco de dados na web                                                              | Média          |
| 3             | 11     | Sistema de autenticação e controle de acesso de usuários                                              | Média          |
| 2             | 12     | Funcionalidades educativas: textos explicativos e visuais sobre o significado dos parâmetros          | Baixa          |


## 2. Arquitetura do Sistema

A arquitetura do sistema é dividida em três camadas principais: Backend, Sistema de Inventário e Frontend. Cada camada tem componentes específicos que trabalham em conjunto para fornecer a funcionalidade completa do sistema.

![image](https://github.com/user-attachments/assets/3e76fa51-dda7-4f4b-ba2e-2764854f9b23)

 ### 2.1 Componentes Principais

 **Backend**

- Estações Meteorológicas: Dispositivos de hardware que coletam dados meteorológicos, equipados com DATALOGGER para registro e transmissão de dados.
- Coletor de Dados (Servidor HTTP): Recebe os dados das estações via requisições HTTP POST.
- 1ª Etapa de Tratamento de Dados: Inclui a coleta de dados e o tratamento inicial das informações recebidas.
- Banco de Dados Raw/Relacional: Armazena os dados brutos coletados.

 **Sistema de Inventário**

- Gerenciamento de Sistema: Controla aspectos gerais do sistema.
- Gerenciamento de Estações e Parâmetros: Gerencia as estações meteorológicas e seus parâmetros de coleta.

 2ª Etapa de Tratamento de Dados e Enriquecimento de Dados

- Enriquecimento de Dados: Processa e enriquece os dados coletados.
- Correlações/Dados/Parâmetros: Analisa correlações entre diferentes dados e parâmetros.

 **Frontend**

- Funcionalidades Administrativas: Interface para gerenciamento do sistema (Cargo Administrador).
- Dashboards e Gráficos Interativos: Visualização dos dados coletados e processados.
- Geração de Dashboards e Gráficos: Criação de relatórios visuais (Cargo Visualizador).

### 2.2 Fluxo de Dados

1. As Estações Meteorológicas coletam dados através de seus sensores.
2. Os dados são enviados via requisição HTTP POST para o Coletor de Dados no Backend.
3. O Backend realiza a 1ª Etapa de Tratamento de Dados e armazena no Banco de Dados Não Relacional.
4. O Sistema de Inventário gerencia as estações e parâmetros.
5. A 2ª Etapa de Tratamento de Dados realiza o enriquecimento e correlações dos dados.
6. O Frontend acessa os dados processados para exibição em dashboards e relatórios.

### 2.3 Tecnologias Utilizadas

- Backend: Typescript e Node.js
- Frontend: React e Typescript
- Banco de Dados: MySQL (Relacional) e MongoDB (Raw)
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

- Tutorial para alunos sobre o significado de cada parâmetro meteorológico
- Demonstração de conceitos matemáticos envolvidos nos cálculos dos parâmetros

## 4. Uso do Sistema

O sistema oferece diferentes funcionalidades dependendo do tipo de usuário:

### 4.1 Usuários Visualizadores

Acesso aos dashboards com dados coletados das estações meteorológicas
- Geração de relatórios a partir dos dashboards
- Acesso à página educacional com informações sobre parâmetros meteorológicos

### 4.2 Administrador (ADM)

- Acesso a todas as funcionalidades do Usuário Visualizador
- CRUD (Criar, Ler, Atualizar, Deletar) de estações meteorológicas
- CRUD de alertas
- CRUD de usuários
- CRUD de parâmetros meteorológicos

 Utilização do Sistema
 Para utilizar o sistema como ADM, siga estes passos:
</br>

1. Faça login com sua conta de Adminstrador
2. Acesse o menu de "Administração"
3. Utilize as opções de gerenciamento de Usuário, Estações, Alertas e Parâmetros

 Para utilizar o sistema como Usuário Visualizador, siga estes passos:
</br>

1. Na página inicial, selecione a funcionalidade desejada no menu principal
2. Para visualizar dashboards, escolha a opção correspondente e selecione os parâmetros de interesse
3. Para gerar relatórios, use a opção de exportação disponível nos dashboards
4. Acesse a página educacional através do menu "Educação", para ver explicações sobre o significado de cada parâmetro meteorológico e demonstrações de conceitos matemáticos envolvidos nos cálculos dos parâmetros
</br>

**OPCIONAL**
1. Crie e/ou faça login em sua conta
2. Logado em sua conta seu progresso na aba de educação será salva

## 5. Sistema de Alertas

O sistema registra os Alertas gerados em um histórico. Armazenando hora, data, estação, parâmetro responsável e a descrição do que ocorreu. Este Alerta é demonstrado visualmente no site.

## 6. Glossário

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