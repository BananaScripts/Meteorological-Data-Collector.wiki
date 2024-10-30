<h2>Softwares necessários: </h2>

<p> - É necessário ter instalado na sua máquina as seguintes tecnologias:</p>

Tecnologia | Versão |
----------|---------| 
Node | 20 ou superior | 
Git | 2.46 ou superior |
Prisma | 5.16 ou superior |  
NPM ou Yarn | 10.8 ou superiores |  

<h2> Dependências: </h2>

<p><bold>Front-end</bold></p>

- Typescript
- React

<p><bold>Back-end</bold></p>

- MongoDb
- Typescript
- Prisma

<h2>Como rodar o projeto:</h2>

<p><bold> Baixar os arquivos dos repositórios</bold></p>
<p>Baixar arquivos com o _Git_</p>
No caso de preferir usar o _Git_ para baixar os arquivos, siga o seguinte passo:
Em uma pasta, use o seguinte comando no _cmd_ para baixar os arquivos do repositório _frontend_:

```
git clone https://github.com/BananaScripts/Meteorological-Data-Collector-Frontend.git .
```

Em outra pasta, use o seguinte comando no _cmd_ para baixar os arquivos do repositório _backend_:

```
git clone https://github.com/BananaScripts/Meteorological-Data-Collector-Backend.git .
```
 
<p> Baixar arquivos compactados</p>
No caso de preferir baixar os arquivos compactados:

Frontend: [⬇️](https://github.com/BananaScripts/Meteorological-Data-Collector-Frontend/archive/refs/heads/main.zip)<br/> 
Backend: [⬇️](https://github.com/BananaScripts/Meteorological-Data-Collector-Backend/archive/refs/heads/main.zip)<br/>

Após isso basta extrair os arquivos em pastas separadas.
 
<h2> Frontend</h2>
<p> Instalar dependências do projeto </p>
Use o seguinte comando na raiz do projeto (seth/):

```
npm install
```

**AVISO**: Use o comando acima na pasta que se encontra o arquivo com as dependências (package.json)
 
Rodar a aplicação
 
Para rodar a aplicação use o seguinte comando:

```
npm start
```

A aplicação será hospedada localmente na porta 3000 ou 3001.
 
>[!WARNING]
>*Para que algumas funcionalidades funcionem, é necessário seguir os próximos passos!.*
 
<h2> Backend: </h2>

<p><bold> Como rodar o _backend_ localmente </bold></p>

Instale as dependências na raiz do backend:

```
npm install
```

Configuração do submódulo
- Inicie:

```
git submodule init
```

- Atualize:

```
git submodule update
```

>[!WARNING]
>*Para desenvolvedores é importante checar a _branch_ que o _git submodule_ se encontra de acordo com os padrões definidos pela equipe*

<p> Configuração adicional para desenvolvedores: </p>
Caso você seja parte da equipe de desenvolvedores e esteja desenvolvendo uma nova _feature_ integrada com o banco de dados, é importante checar suas necessidades e verificar se vai precisar de uma _branch_ específica do banco de dados, sendo assim, utilize o seguinte comando **na pasta do BD**:


```
git checkout <branch desejada>
```

De forma aplicada ficaria:

```
git checkout development
```

<p><bold> Rodar o projeto </bold></p>


Para rodar todos os serviços do Backend, insira o seguinte comando no terminal:

```
npm run dev
```

<p> Caso busque rodar um serviço especifico, siga os passos abaixo: </p>

Defina um dos serviços que deseja rodar:

- Database: (Gera o cliente do Prisma, baseado no schema presente no submodulo do prisma)
- Collector: (Incia o seviço que pode receber dados das estações)
- Keeper: (Inicia o serviço de tratamento dos dados presentes no MongoDB)
- Controller: (Inicia o serviço que possui os Cruds de estações, parametros, usúarios e alarmes)
- Simulator: (Incia o envio de dados das estações simulados ao sistema)

>[!WARNING]
>*Para inciar o Controller, primeiro é necessário iniciar o Database  ||  Para inciar o Simulator, primeiro é necessário iniciar o Collector.*

<hr>

<p> Tendo definido o serviço, digite o comando referente ao serviço </p>

Serviço Database:

```
npm run dev:Database
```

Serviço Collector:

```
npm run dev:Collector
```

Serviço Controller:

```
npm run dev:Controller
```

Serviço Keeper:

```
npm run dev:Keeper
```

Serviço Simulator:

```
npm run dev:Simulator
```
 
<h2> Banco de dados:</h2>

> Antes de tudo, é bom explicar que o database não deve rodar de forma isolada. É necessário utiliza-lo como um submodulo do Backend


<br>

<p><bold> Requisitos: </bold></p>

 Como o sistema por padrão se conecta ao banco de desenvolvimento, é nescessário seguir alguns passos:

<br>

<p><bold> Defina qual Banco de Dados deseja Conectar: </bold></p>

<br>

> Para se Conectar ao Banco de Desenvolvimento, não altere o .env(que está localizado na wiki do submodulo do banco de dados).

<p> Rode os comandos abaixo (Na fonte do Backend): </p>

```
npm run DB
```

* Esse comando serve para, alem de gerar o schema e as migrations do prisma, reiniciar os dados do banco

<br>

> Para se Conectar ao Banco de Produção:
No arquivo .env, haverá quatro variaveis:
* Deploy_URL
* Deploy_Direct_URL
* Database_URL
* Direct_URL


Delete o Database_url e o Direct_url

Renomeie o Deploy_url para "DATABASE_URL" e o Deploy_direct_url para "DIRECT_URL"

<br>

<p> Como atualizar o Banco de Produção: <p>

> Não use esse comando caso haja duvida, Apenas deve ser rodado quando houver um PR para a Main

```
npm run DB:Deploy
```


<h2> Padrão de Migration: </h2>

1. Numero da Migration, em ordem crescente, sem repetição

2. Função que foi executada/ alterada

3. Tabela ou Schema que foi alterado 

<br/>

