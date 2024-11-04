## 
# Organização:

Antes de qualquer coisa, é bom deixar claro que esse repositório serve como um submodulo do backend.

Atualmente, o sistema conta com duas instancias do serviço externo Supabase (https://supabase.com/), que serve como a ferramenta para fazer o Deploy. As instancias são referentes ao banco de desenvolviemnto e ao de produção, tendo cada um banco próprio. Alem disso, utilizamos a ORM Prisma para facilitar a comunicação entre os serviços do Backend com o Banco de dados. 

***
<br>

<h2>1 - Organização de Branchs</h2>

1.1 - Main
* Utilizada para armazenar uma versão estável do banco de Dados.

1.2 - Development
* Principal branch utilizada para o desenvolvimento, sempre deve servir como base para as branchs de Tasks

1.3 - Branchs de Tasks
* Sempre que uma tarefa do Backend precisar alterar algo no esquema do Banco, o desenvolvedor deve criar uma branch referenciando a task baseada na Development.

***
<br>

<h2>2 - Pull Requests</h2>

2.1 - Na main:
* Quando uma entrega acabar e o Database estiver funcionando corretamente

2.2 - Na Development:
* Quando uma Task for concluída.

***
<br>

<h2>3 - Versionamento do Banco de Dados</h2>

Como cada Desenvolvedor utiliza uma branch própria, cada um possui algumas migrations especificas para sua tarefa. Portanto, há um versionamento do banco que é atualizado quando há um merge entre a branch da Task e da Development.

***
<br>

<h2>4 - Carga Mínima de Dados</h2>

Após definir com o Responsável pelos testes (Antonio), foi decidido internamente que 5 dados para cada tabela seria suficiente como carga mínima.



