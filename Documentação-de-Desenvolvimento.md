## 1 - Criação das Branches

Foi decidido pela equipe que o projeto será dividido em três branches, pois

Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto, pronta para o deploy | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ usada para desenvolver uma task, não é apenas uma branch e sim várias de acordo com o número de tasks no projeto |

### 1.1 - Branch task:

Uma criação de uma Branch task ocorre quando se inicia o desenvolvimento de um requisito. Quando se criar a branch da task específica, o nome será feat ou fix:

* Feat quando o desenvolvimento da task é iniciado, portanto o padrão do nome da branch estabelecido para uma feature é:

```
feat/(nome_da_task_que_está_no_issues)
```

* Fix para quando será desenvolvido a correção de algo que foi equivocado, o nome da branch estabelecido para uma correção é:

```
fix/(nome_da_task_que_será_corrigida)
```

### 1.2 - Branch development:

Após a conclusão de uma tarefa, o código pode apresentar problemas após o merge. Para evitar isso, foi criada a branch development, que serve como uma versão instável do projeto. Nela, são realizadas verificações para identificar e corrigir erros antes de integrar as alterações à branch main.

### 1.3 - Branch main:
 
A branch main contém a versão estável mais atualizada do projeto. Após a realização de testes e a verificação da qualidade na branch development, as alterações são integradas à main por meio de um push.

## 2- Criação de commits

## 3 - Rotas

<a href="https://app.swaggerhub.com/apis-docs/KAUERIKI/Seth/1.0.0"> Documentação de rotas no swagger </a>

## 4 - Criação de Pull requests