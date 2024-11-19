## Fluxo do desenvolvimento da equipe

<p>
     <a href="#tasks">1 - Criação das tasks</a>
<br>
     <a href="branch">2 - Criação das branches</a>
<br>
     <a href="#commit">3 - Padrão de commit</a>
<br>
     <a href="#pr">4 - Criação do pull request</a>
<br>
     <a href="#testes">5 - Testes</a>
<br>
     <a href="#conclusao">6 - Marcação da task como concluída</a>
<br>
     <a href="#ambiente">7 - Ambiente de desenvolvimento</a>
<br>
     <a href="#rotas">8 - Rotas</a> 
</p>

<br>



<span id="tasks">

## 1 - Padrão de criação de _issue/task_:

### 1.1 Labels:
Para separar as _issues/tasks_ por requisito e _sprint_, foram criadas etiquetas que organizam e facilitam o rastreamento dos requisitos, informando qual requisito a _task_ cumpre e qual sprint ela pertence. [Link para as etiquetas](https://github.com/BananaScripts/Meteorological-Data-Collector/labels).

### 1.2 _Pull request_ referenciado na _task_:
Para toda _issue/task_ tem um _PR_ referenciado, assim é possível saber em quais _branchs_ foram usadas para o desenvolvimento da _issue/task_ em questão.

### 1.3 Descrição:
Toda _issue/task_ deve ter uma descrição que fique claro o que deve ser desenvolvido.

### 1.4 - Exceções
Foi definido que para **pequenas** correções de código para suportar um PR ou resolver conflitos, não é obrigatório seguir o padrão de _branch_ e _commits_ referenciados, caso a alteração seja grande, é obrigatório seguir os padrões.


<span id="branch">

## 2 - Criação das Branches
Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto, pronta para o deploy | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ usada para desenvolver uma task, não é apenas uma branch e sim várias de acordo com o número de tasks no projeto |

### 2.1 - Branch task:

Uma criação de uma Branch task ocorre quando se inicia o desenvolvimento ou correção de um requisito a partir da branch development. Quando se criar a branch da task específica, o nome será feat ou fix:

* Feat quando o desenvolvimento da task é iniciado, portanto o padrão do nome da branch estabelecido para uma feature é:

```
feat/(nome_da_task_que_está_no_issues)
```

* Fix para quando será desenvolvido a correção de algo que foi equivocado, o nome da branch estabelecido para uma correção é:

```
fix/(nome_da_task_que_será_corrigida)
```

Em caso de erro de teste na branch task em que está trabalhando o próprio desenvolvedor é responsável por arrumar ele.

### 2.2 - Branch development:

Após a conclusão de uma tarefa é criado um pull request das branchs task para a development, e o código pode apresentar problemas após o merge das branchs. Para evitar isso, foi criada a branch development, que serve como uma versão instável do projeto. Nela, todos os testes unitários das branchs task são rodados novamente para garantir que o código adicionado das branch tasks não quebrem funcionalidades isoladas que estavam funcionando antes. Garantindo que as funcionalidades isoladas estejam funcionando.

### 2.3 - Branch main:
 
A branch main contém a versão estável mais atualizada do projeto. Para a branch development chegar em um estado estável, é realizado testes de integração da branch development para main verificando se diferentes partes do projeto interagem corretamente entre si. Caso passe no teste de integração pode-se considerar o projeto como estável fazendo o merge da development para a main. Na main será realizado o deploy da aplicação.

<span id="commit">

## 3- Criação de commits:

Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.

Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:

<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 

<span id="pr">

## 4 - Criação de Pull requests:

Os padrões para a criação de pull requests são simples: basta incluir o comando "close" ou "fix" seguido do número da task, ou ainda adicionar o número da task no título do pull request, com isso, quando uma task é mudada para done, será referenciado esse número, melhorando a organização do desenvolvimento. Dessa forma, a descrição de um PR ficaria assim: 
```
closes #18 ou o título do pull request poderia ser #18
```

<span id="testes">

## 5 - Testes 

### 5.1 - Testes Unitários:

A realização de testes de código é uma etapa fundamental para garantir a qualidade do projeto. Estabelecemos diretrizes específicas que devem ser seguidas durante a criação e execução dos testes. Cada desenvolvedor tem a responsabilidade de escrever os testes para a funcionalidade na própria branch da task que está trabalhando, para verificar que seu código está funcionando corretamente.

Para desenvolver os testes unitários para branch task crie ela dentro de /_tests/unit/Nome_de_sua_branch_task/:

```
projeto-raiz/
└── __tests__/
    ├── unit/
    │   ├── Fix-Sistema-de-Alerta/       # Nome da Branch
    │   │   └── sistemaDeAlertaTest.ts   # Teste desta Branch
    │   └── controller/
    │       └── criarUsuario.ts
    └── integration/
        └── loginTest.ts                  # Exemplo de teste de integração
            
            
```


### 5.2 - Testes de integração:

É um arquivo que verifica se ocorreu algum erro após a integração, ele se localiza na pasta Git do projeto e é feito automaticamente.


<span id="conclusao">

## 6- Conclusão de uma task

Após a conclusão de uma task, que foi definida como feita e correta, é preciso mudar o estado da tarefa que está na coluna In Progress para a coluna Done:
![image](https://github.com/user-attachments/assets/9b7a8ace-fb1b-4063-982d-2d8bd0aa8d46)
 
Também é necessário referenciar a tarefa com o pull request, deverá estar assim:

![image](https://github.com/user-attachments/assets/923b0596-7181-4445-b64c-ff00a94a8c2b)

<span id="ambiente">

## 7 - Configuração do Ambiente de Desenvolvimento

 **- Softwares Necessários**
É necessário ter instalado na sua máquina as seguintes tecnologias:

| Tecnologia      | Versão            |
|------------------|------------------|
| Node             | 20 ou superior    |
| Git              | 2.46 ou superior   |
| Prisma           | 5.16 ou superior   |
| NPM ou Yarn      | 10.8 ou superior   |

 **- Dependências**

 Front-end

- Typescript
- React

 Back-end 

- MongoDb
- Typescript
- Prisma

---


### 7.1 - Como Rodar o Projeto

**Baixar os Arquivos dos Repositórios**

 Usando Git
Em uma pasta, use o seguinte comando no terminal para baixar os arquivos do repositório **frontend**:

```bash
git clone https://github.com/BananaScripts/Meteorological-Data-Collector-Frontend.git .
```

Em outra pasta, use o seguinte comando no terminal para baixar os arquivos do repositório **backend**:
```bash
git clone https://github.com/BananaScripts/Meteorological-Data-Collector-Backend.git .
```

 Baixando Arquivos Compactados
- **Frontend:** [⬇️](https://github.com/BananaScripts/Meteorological-Data-Collector-Frontend/archive/refs/heads/main.zip)
- **Backend:** [⬇️](https://github.com/BananaScripts/Meteorological-Data-Collector-Backend/archive/refs/heads/main.zip)

Após isso, basta extrair os arquivos em pastas separadas.

---

<span id="frontend">

### 7.2 - Frontend

 Instalar Dependências do Projeto
Use o seguinte comando na raiz do projeto:
```bash
npm install
```
**AVISO:** Use o comando acima na pasta que contém o arquivo `package.json`.

 **Rodar a Aplicação**
Para rodar a aplicação, use o seguinte comando:
```bash
npm start
```
A aplicação será hospedada localmente na porta 3000 ou 3001.

**AVISO:** Para que algumas funcionalidades funcionem, é necessário seguir os próximos passos!

---

### 7.3 - Backend

**Como Rodar o Backend Localmente**

Instale as dependências na raiz do backend:
```bash
npm install
```

 **Configuração do Submódulo**

- Inicie:
    ```bash
    git submodule init
    ```
- Atualize:
    ```bash
    git submodule update
    ```

**AVISO:** Para desenvolvedores, é importante checar a branch que o git submodule se encontra de acordo com os padrões definidos pela equipe.

**Configuração Adicional para Desenvolvedores**

Caso você seja parte da equipe de desenvolvedores e esteja desenvolvendo uma nova feature integrada com o banco de dados, utilize o seguinte comando **na pasta do BD**:
```bash
git checkout <branch desejada>
```
Exemplo:
```bash
git checkout development
```

**Rodar Todos os Serviços do Backend** 
Insira o seguinte comando no terminal:
```bash
npm run dev
```

**Rodar Serviços Específicos**
Defina um dos serviços que deseja rodar:
- **Collector:** Inicia o serviço que recebe dados das estações.
- **Keeper:** Inicia o serviço de tratamento dos dados.
- **Controller:** Inicia o serviço de Cruds.
- **Simulator:** Inicia o envio de dados simulados.

**AVISO:** Para iniciar o Controller, primeiro é necessário se conectar ao banco de dados (npm run DB). Para iniciar o Simulator, primeiro é necessário iniciar o Collector.

**Comandos para Serviços** 
```bash
npm run dev:Collector    # Para o serviço Collector
npm run dev:Controller    # Para o serviço Controller
npm run dev:Keeper       # Para o serviço Keeper
npm run dev:Simulator    # Para o serviço Simulator
```

---


### 7.4 - Banco de Dados

> Podem haver variações, dependendo da instancia do Banco de dados deseja se conectar (Desenvolvimento, Produção, e as individuais)

De forma geral, é necessário:

**Criar um arquivo .env na raiz do Backend**

Esse arquivo deve conter, para se conectar com o banco de desenvolvimento Padrão:
```
DATABASE_URL="postgresql://postgres.otkrzedzgbwgywqjrgwq:codeApiSeth%2301@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.otkrzedzgbwgywqjrgwq:codeApiSeth%2301@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
``` 

**Iniciar Schema do Prisma e Conectar com a Instancia do Banco de Dados**

Abra um terminal na raiz do Backend, digite:
```
npm run DB
```

### 6.5 - Padrão de Migration
1. Data com dia e Mês

2. Versão do Banco (Task)

3. Desenvolvedor responsavel (primeiro nome)

4. Sprint na qual a alteração foi feita

**Exemplo: 07.11_Versionamento.do.Banco_Douglas_03**

Assim que houver uma nova alteração no schema do Prisma, é prciso rodar o comando 'npm run DB:Deploy', alem do commit, para que a alteração seja aplicada na instancia própria do Banco.

<span id="rotas">

## 8 - Rotas
Todas as rotas estão documentadas no swagger, aqui está o link:

<a href="https://app.swaggerhub.com/apis-docs/KAUERIKI/Seth/1.0.0"> Documentação de rotas no swagger </a>
