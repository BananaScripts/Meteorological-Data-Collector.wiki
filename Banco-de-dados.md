## Organização Geral:

De forma objetiva, o banco de dados está estruturado de forma que permita o versionamento para cada desenolvedor, contendo um padrão para a carga minima de dados e para os testes. Alem disso o sistema possui as funcionalidades que: reinicia o banco, que alimenta ele com uma carga minima e, por ultimo uma que testa o banco.

Além disso, é importante destacar que o sistema conta com 5 instancias criadas no sistema externo Supabase (https://supabase.com/), onde estamos hospedando o banco de dados. Sendo elas: 
* 1 para servir como Banco de Desenvolvimento de Produção 
* 1 para servir como Banco de Desenvolvimento Padrão
* 3 que servem para o versionamento de cada um dos deesenvolvedores (Douglas, Gabriel e Bruno)

**Funcionalidades:**
 O sistema do Banco de Dados mantem uma base com 3 funcionalidades: reiniciar o banco, deletando tudo e reiniciando a contagem dos dados; inserir a carga minima de dados, que popula o banco de dados com uma quantidade minima de dados e a de testar o banco, que cria um dado para cada tabela e depois o deleta.

**Comandos/ Scripts:**


Para inicar o Banco de Dados de forma padrão, execute o comando abaixo na raiz do código:
* Esse comando inicia o esquema do Prisma e cria uma migration de forma local
```
npm run DB
```


Para reiniciar o Banco de Dados, execute o comando abaixo na raiz do código:
* Esse comando reinicia a instancia do banco conectado, apagando os dados e reiniciando a contagem dos IDs
```
npm run DB:Restart
```


Para inserir uma Migration que já foi criada localmente no Banco, execute o comando abaixo na raiz do código:
* Esse comando adiciona uma Migration criada localmente na instancia do Banco que esteja conectada
```
npm run DB:Deploy
```


Para iniciar os testes, execute o comando abaixo na raiz do código:
* Esse comando testa todas as tabelas do banco de dados e não deixa nenhum vestígio
```
npm run Test:DB
``` 
**Arquivos Configuraveis:**

Dentre os arquivos que devem ser alterados para a execução correta do sistema, estão o .env e os arquivos da pasta 'DataConfig'.

Arquivo .env
* Para poder se conectar a instancia do banco de dados, é necessario criar um .env com os links de acesso a instancia do Supabase

Arquivos da pasta 'DataConfig'
* Arquivos onde a carga minima dos dados é definida, podendo ser alterada conforme a versão do desenvolvedor


***
<br>

## 1 - Modelo de dados

![Imagem_ModeloLógico_BD](https://github.com/BananaScripts/Meteorological-Data-Collector/blob/main/Docs/Images/ModeloBD_API-Kickoff.png)

*Ultima atualização do Modelo Lógico: 13/11/2024

***
<br>

## 2 - Dicionário de dados

Variável | Nome da Variável | Tipo da Variável | Descrição | Valores Permitidos | Possui valores nulos?
----------------------------|------------|-------------|-------------------------------------|-----------|-------------|
 |  |  |  |  |  |
 |  |  |  |  |  |
 |  |  |  |  |  |
 |  |  |  
 |  |  | 
 |  |  | 
 |  |  |

***
<br>

## 3 - Organização de Branchs

### 3.1 - Main
* Utilizada para armazenar uma versão estável do banco de Dados.

Armazena o schema do prisma, os dados da carga minima e as Migrations que devem ir para o banco de Produção

### 3.2 - Development
* Principal branch utilizada para o desenvolvimento, sempre deve servir como base para as branchs de Tasks

Armazena o schema do prisma, os dados da carga minima e as Migrations que irão para o o banco de Desenvolvimento Padrão

### 3.3 - Branchs de Tasks
* Sempre que uma tarefa do Backend precisar alterar algo no esquema do Banco, o desenvolvedor deve criar uma branch referenciando a task baseada na Development.

Armazena versões não testadas e em desenvolvimento do schema do Prisma, da carga minima e das Migrations que irão para a instancia do supabase do próprio desenolvedor

***
<br>

## 4 - Pull Requests

### 4.1 - Na main:
* Quando uma entrega acabar, o banco estiver sido testado e puder ser inserido no Banco de Produção

### 4.2 - Na Development:
* Quando uma Task for concluída, baseada nos padrões do DOR e o Banco for Testado.

***
<br>

## 5 - Versionamento do Banco de Dados

O versionamento do banco de dados é baseado nas Tasks da Sprint. Cada desenvolvedor, caso tenha uma task que necessite uma alteração no banco de dados deve: 
1. Criar uma Branch no submodulo do Banco de Dados, com os mesmos padrões de Branchs e Commits do resto do sistema.
2. Alterar o Schema e os dados dos arquivos 'dataConfig_Development' e 'dataConfig_Tests', conforme as alterações feitas
3. Criar o arquivo .env na raiz do submodulo com a conexão da instancia individual
4. Instalar as dependencias com o comando 'npm i'
5. Executar o comando 'npm run DB:Restart' e em seguida, o comando 'npm run DB:Deploy' (Pare o comando quando não houver mais resposta no terminal)
6. Criar um Pull Request para a branch development, quando a tarefa for concluida

Ao seguir esses passos, considerando que cada desenolvedor tem uma instancia própria do banco de dados, com cada um uma branch e cada um dados diferentes, é garantido o versionamento completo do Banco de Dados.


***
<br>

## 6 - Carga Mínima de Dados

Tendo cada desenovlvedor a própria versão e instancia do Banco de dados, é necessário que a caraga minima a ser inserida seja condizente com a versão atual.

Portanto, todos os dados que são usados pelas funções do Banco estão nos arquivos presentes na pasta 'DataConfig'

Para que haja esse versionamento dos dados, é necessário tambem que cada desenvolvedor, ao alterar o Schema do Prisma, aletere tambem o padrão dos dados presentes no arquivo 'dataConfig_Devlopment' e 'dataConfig_Tests', mantendo a quantidade de Dados em cada tabela 
* dataConfig_Production: Deve ter apenas o tipo do dado alterado, as informações devem ser mantidas
* dataConfig_Development: 5 usuarios, 5 estações, 5 tipo de Parametros, 5 parametros, 27 dados, 5 alarmes e 5 hisitorico de Alarmes
* dataConfig_Tests: 1 valor para cada tabela


***
<br>

## 7 - Migrations

Sempre que um desenvolvedor estiver na sua própria branch do Banco de dados, ele pode criar uma migration para atualizar o banco de dados. Porém, há um padrão de Migration a ser seguido, visando o melhor controle das diversas alterações que haverão no banco de dados.

**Padrão de Migration:**

1. Data com dia e Mês

2. Versão do Banco (Task)

3. Desenvolvedor responsavel (primeiro nome)

4. Sprint na qual a alteração foi feita

**Exemplo: 07.11_Versionamento.do.Banco_Douglas_03**

Assim que houver uma nova alteração no schema do Prisma, é prciso rodar o comando 'npm run DB:Deploy', alem do commit, para que a alteração seja aplicada na instancia própria do Banco.

***
<br>

** Conexões com as Instancias do Banco**

Para se conectar a qualquer instancia do Banco é necessário criar um arquivo .env na raiz do codigo, contendo as variaveis 'DATABASE_URL' e 'DIRECT_URL'
O conteudo de ambas as variaveis deve ser o link de para se conectar ao Supabase, junto da senha necessária para a conexão.

Abaixo, está como deve ficar o .env para se conectar na instancia do banco de produção e no de desenvolvimento

* .env Para conectar ao banco de Produção:
```
DATABASE_URL= "postgresql://postgres.kwkjauwkoplxiioaqdwd:codeApiSeth%2301@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.kwkjauwkoplxiioaqdwd:codeApiSeth%2301@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
```

* .env Para conectar ao Banco de Desenolvimento (Padrão)
```
DATABASE_URL="postgresql://postgres.otkrzedzgbwgywqjrgwq:codeApiSeth%2301@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.otkrzedzgbwgywqjrgwq:codeApiSeth%2301@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
```

* .env Para conectar a instancia do desenvolvedor Bruno
```
DATABASE_URL="postgresql://postgres.rnessveevunwpqrvqmmg:fatec123:):(@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.rnessveevunwpqrvqmmgfatec123:):(@aws-0-sa-east-1.pooler.supabase.com:5432/postgres"
```

* .env Para conectar a instancia do desenvolvedor Douglas
```
DATABASE_URL="postgresql://postgres.pykxcphyaqiyqzrongll:fatec123:):(@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.pykxcphyaqiyqzrongll:fatec123:):(@aws-0-sa-east-1.pooler.supabase.com:5432/postgres"
```

* .env Para conectar a instancia do desenvolvedor Gabriel
```
DATABASE_URL="postgresql://postgres.hnhuplipfxckuvwxdddq:qDll82w0IR2wLlpW@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.hnhuplipfxckuvwxdddq:qDll82w0IR2wLlpW@aws-0-us-west-1.pooler.supabase.com:5432/postgres"
```


***
<br>


 **Como Rodar:**

> Podem haver variações, dependendo da instancia do Banco de dados deseja se conectar (Desenvolvimento, Produção e Individual)

De forma geral, é necessário:

**Criar um arquivo .env na raiz do código, conforme os padrões acima**

**Instalar as Dependencias**

Abrir o terminal na raiz do backend e digitar:

```
npm install
```

**Inciar conexão com o Banco** 

No mesmo terminal usado para instalar as dependências, digite:
```
npm run DB
```

