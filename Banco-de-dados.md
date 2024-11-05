## 
# Organização:

Antes de qualquer coisa, é bom deixar claro que o Submodulo do Banco de Dados deve ser usado como uma parte do Backend, e não como um código independente.

Atualmente, o sistema conta com duas instâncias do serviço externo Supabase (https://supabase.com/), que serve como a ferramenta para fazer o Deploy. As instâncias são referentes ao banco de desenvolvimento e ao de produção, tendo cada um banco próprio. Alem disso, utilizamos a ORM Prisma para facilitar a comunicação entre os serviços do Backend com o Banco de dados. 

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


#### Exemplo: 003-alterTable-Alarmes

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