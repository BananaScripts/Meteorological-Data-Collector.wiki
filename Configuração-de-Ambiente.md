 ## 1 - Softwares Necessários
É necessário ter instalado na sua máquina as seguintes tecnologias:

| Tecnologia      | Versão            |
|------------------|------------------|
| Node             | 20 ou superior    |
| Git              | 2.46 ou superior   |
| Prisma           | 5.16 ou superior   |
| NPM ou Yarn      | 10.8 ou superior   |

## 2 - Dependências

 Front-end

- Typescript
- React

 Back-end 

- MongoDb
- Typescript
- Prisma

---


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


## 3.4 - Banco de Dados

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

## 3.5 - Padrão de Migration
1. Data com dia e Mês

2. Versão do Banco (Task)

3. Desenvolvedor responsavel (primeiro nome)

4. Sprint na qual a alteração foi feita

**Exemplo: 07.11_Versionamento.do.Banco_Douglas_03**

Assim que houver uma nova alteração no schema do Prisma, é prciso rodar o comando 'npm run DB:Deploy', alem do commit, para que a alteração seja aplicada na instancia própria do Banco.
