## Fluxo do desenvolvimento da equipe

1 - Criação das da branches
<br>
2 - Padrão de commit
<br>
3 - Criação do pull request
<br>
4 - Testes
<br>
5 - Marcação da task como concluída

## 1 - Criação das Branches
Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto, pronta para o deploy | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ usada para desenvolver uma task, não é apenas uma branch e sim várias de acordo com o número de tasks no projeto |

### 1.1 - Branch task:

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

### 1.2 - Branch development:

Após a conclusão de uma tarefa é criado um pull request das branchs task para a development, e o código pode apresentar problemas após o merge das branchs. Para evitar isso, foi criada a branch development, que serve como uma versão instável do projeto. Nela, todos os testes unitários das branchs task são rodados novamente para garantir que o código adicionado das branch tasks não quebrem funcionalidades isoladas que estavam funcionando antes. Garantindo que as funcionalidades isoladas estejam funcionando.

### 1.3 - Branch main:
 
A branch main contém a versão estável mais atualizada do projeto. Para a branch development chegar em um estado estável, é realizado testes de integração da branch development para main verificando se diferentes partes do projeto interagem corretamente entre si. Caso passe no teste de integração pode-se considerar o projeto como estável fazendo o merge da development para a main. Na main será realizado o deploy da aplicação.

## 2- Criação de commits:

Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.

Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:

<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 

## 3 - Criação de Pull requests:

Os padrões para a criação de pull requests são simples: basta incluir o comando "close" ou "fix" seguido do número da task, ou ainda adicionar o número da task no título do pull request, com isso, quando uma task é mudada para done, será referenciado esse número, melhorando a organização do desenvolvimento. Dessa forma, a descrição de um PR ficaria assim: 
```
closes #18 ou o título do pull request poderia ser #18
```


## 4 - Testes 

### 4.1 - Testes Unitários:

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


### 4.2 - Testes de integração:

É um arquivo que verifica se ocorreu algum erro após a integração, ele se localiza na pasta Git do projeto e é feito automaticamente.

## 5- Conclusão de uma task

Após a conclusão de uma task, que foi definida como feita e correta, é preciso mudar o estado da tarefa que está na coluna In Progress para a coluna Done:
![image](https://github.com/user-attachments/assets/9b7a8ace-fb1b-4063-982d-2d8bd0aa8d46)
 
Também é necessário referenciar a tarefa com o pull request, deverá estar assim:

![image](https://github.com/user-attachments/assets/923b0596-7181-4445-b64c-ff00a94a8c2b)


## 6 - Rotas
Todas as rotas estão documentadas no swagger, aqui está o link:

<a href="https://app.swaggerhub.com/apis-docs/KAUERIKI/Seth/1.0.0"> Documentação de rotas no swagger </a>
