<p align="center">
     <a href="#softwares">Softwares</a> •
     <a href="#dependencias">Dependências</a> •
     <a href="#comorodar">Como Rodar</a> • 
     <a href="#frontend">Frontend</a> •
     <a href="#backend">Backend</a> •
     <a href="#bd">Banco de dados</a> •
</p>

---

<span id="softwares">

 ## 1 - Softwares Necessários
É necessário ter instalado na sua máquina as seguintes tecnologias:

| Tecnologia      | Versão            |
|------------------|------------------|
| Node             | 20 ou superior    |
| Git              | 2.46 ou superior   |
| Prisma           | 5.16 ou superior   |
| NPM ou Yarn      | 10.8 ou superior   |

<span id="dependencias">

## 2 - Dependências

 Front-end

- Typescript
- React

 Back-end 

- MongoDb
- Typescript
- Prisma

---

<span id="comorodar">

## 3 - Como Rodar o Projeto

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

## 3.1 Frontend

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

<span id="backend">

## 3.2 - Backend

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
- **Database:** Gera o cliente do Prisma.
- **Collector:** Inicia o serviço que recebe dados das estações.
- **Keeper:** Inicia o serviço de tratamento dos dados.
- **Controller:** Inicia o serviço de Cruds.
- **Simulator:** Inicia o envio de dados simulados.

**AVISO:** Para iniciar o Controller, primeiro é necessário iniciar o Database. Para iniciar o Simulator, primeiro é necessário iniciar o Collector.

**Comandos para Serviços** 
```bash
npm run dev:Database    # Para o serviço Database
npm run dev:Collector    # Para o serviço Collector
npm run dev:Controller    # Para o serviço Controller
npm run dev:Keeper       # Para o serviço Keeper
npm run dev:Simulator    # Para o serviço Simulator
```

---

<span id="bd">

## 3.4 - Banco de Dados

Antes de tudo, o banco de dados não deve rodar de forma isolada. É necessário utilizá-lo como um submódulo do Backend.

**Requisitos**
Como o sistema por padrão se conecta ao banco de desenvolvimento, siga os passos:

 Conexão ao Banco de Desenvolvimento
Não altere o arquivo `.env` (localizado na wiki do submódulo do banco de dados).

Rode os comandos abaixo na raiz do Backend:
```bash
npm run DB
```
Esse comando gera o schema e as migrations do Prisma.

 Conexão ao Banco de Produção
No arquivo `.env`, haverá quatro variáveis:
- Deploy_URL
- Deploy_Direct_URL
- Database_URL
- Direct_URL

Delete `Database_URL` e `Direct_URL`. Renomeie `Deploy_URL` para `DATABASE_URL` e `Deploy_Direct_URL` para `DIRECT_URL`.

**Atualização do Banco de Produção**

Não use esse comando caso haja dúvida. Apenas deve ser rodado quando houver um PR para a Main:
```bash
npm run DB:Deploy
```

---

## 3.5 - Padrão de Migration
1. Número da Migration, em ordem crescente, sem repetição.
2. Função que foi executada/alterada.
3. Tabela ou Schema que foi alterado.
```
