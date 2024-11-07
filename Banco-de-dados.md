## 
# Organização:

Antes de tudo, é importante deixar claro que o submodulo do Banco de Dados está configurado para funcionar de forma isolada, porém para a execução correta do sistema, ele deve ser carregado na raiz do Backend.

## Organização Geral:

De forma objetiva, o banco de dados está estruturado de forma que permita o versionamento para cada desenolvedor, contendo um padrão para a carga minima de dados e para os testes. Alem disso o sistema possui as funcionalidades que: reinicia o banco, que alimenta ele com uma carga minima e, por ultimo uma que testa o banco.

Além disso, é importante destacar que o sistema conta com 5 instancias criadas no sistema externo Supabase (https://supabase.com/), onde estamos hospedando o banco de dados. Sendo elas: 
* 1 para servir como Banco de Desenvolvimento de Produção 
* 1 para servir como Banco de Desenvolvimento Padrão
* 3 que servem para o versionamento de cada um dos deesenvolvedores (Douglas, Gabriel e Bruno)

### Funcionalidades:
 O sistema do Banco de Dados mantem uma base com 3 funcionalidades: reiniciar o banco, deletando tudo e reiniciando a contagem dos dados; inserir a carga minima de dados, que popula o banco de dados com uma quantidade minima de dados e a de testar o banco, que cria um dado para cada tabela e depois o deleta.

### Comandos/ Scripts:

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

### Arquivos Configuraveis:

Dentre os arquivos que devem ser alterados para a execução correta do sistema, estão o .env e os arquivos da pasta Data Config.



***
<br>

## 1 - Organização de Branchs

### 1.1 - Main
* Utilizada para armazenar uma versão estável do banco de Dados.

### 1.2 - Development
* Principal branch utilizada para o desenvolvimento, sempre deve servir como base para as branchs de Tasks

### 1.3 - Branchs de Tasks
* Sempre que uma tarefa do Backend precisar alterar algo no esquema do Banco, o desenvolvedor deve criar uma branch referenciando a task baseada na Development.

***
<br>

## 2 - Pull Requests

### 2.1 - Na main:
* Quando uma entrega acabar e o Database estiver funcionando corretamente

### 2.2 - Na Development:
* Quando uma Task for concluída, baseada nos padrões do DOR.

***
<br>

## 3 - Versionamento do Banco de Dados

Como cada Desenvolvedor utiliza uma branch própria, cada um possui algumas migrations especificas para sua tarefa. Portanto, há um versionamento do banco que é atualizado quando há um merge entre a branch da Task e da Development.

Além disso, como o codigo do Banco de Dados reinicia o banco de desenvolvimento sempre que se inicia o Backend, é garantido que o Banco de Dados pode suportar diversas versões de um mesmo Banco de Dados.

Contudo, também é bom lembrar que quando houver uma alteração no prisma, é preciso alterar tambem o modelo lógico do banco de dados, presente na Pasta Docs do Repositório do Banco de Dados

***
<br>

## 4 - Carga Mínima de Dados

Após definir com o Responsável pelos testes (Antonio), foi decidido internamente que 5 dados para cada tabela seria suficiente como carga mínima (Com exceção da tabela de Dados, em que foi feito 5 inserts para cada parametro).

***
<br>

## 5 - Migrations

Sempre que um desenvolvedor estiver na sua própria branch do Banco de dados, ele pode criar uma migration para atualizar o banco de dados. Porém, há um padrão de Migration a ser seguido, visando o melhor controle das diversas alterações que haverão no banco de dados.

**Padrão de Migration:**

1. Numero da Migration, em ordem crescente

2. Função que foi executada/ alterada

3. Tabela ou Schema que foi alterado 


**Exemplo: 003-alterTable-Alarmes**

***
<br>


**Como Rodar:**

> Podem haver variações, dependendo da instancia do Banco de dados deseja se conectar (Desenvolvimento e Produção)

De forma geral, é necessário:

**Criar um arquivo .env na raiz do Backend**

Esse arquivo deve conter:
```
DATABASE_URL="postgresql://postgres.otkrzedzgbwgywqjrgwq:codeApiSeth%2301@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL="postgresql://postgres.otkrzedzgbwgywqjrgwq:codeApiSeth%2301@aws-0-us-west-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
``` 

**Instalar as Dependencias**

Abrir o terminal na raiz do backend e digitar:

```
npm install
```

**Rodar Schema do Prisma e Reiniciar o Banco**

No mesmo terminal usado para instalar as dependências, digite:
```
npm run DB
```