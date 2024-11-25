## Ferramentas Utilizadas

Área de Devops | Ferramenta |
-------------------------|----------------|
Testes | Jest |
Entrega Contínua | GitHub Actions | 
Deploy | Docker, Google Cloud |


<img width="350" alt="devops" src="https://github.com/user-attachments/assets/68397b0c-530e-475d-b51b-1e4e28ca94fa">


## 1 - Rastreabilidade de requisitos
### - Requisitos:
***

#### Funcionais:
Issues relacionadas com requisitos funcionais: [link](https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+Funcional%22)

**1.1.1 - Requisito 1: Captação de dados das estações ao longo do tempo**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+1%22">Link</a></p>
</details>

**1.1.2 - Requisito 2: Montagem de uma estação meteorológica**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+2%22">Link</a></p>
</details>

**1.1.3 - Requisito 3: Gerenciamento das estações, parâmetros, alertas e usuários**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+3%22+">Link</a></p>
</details>

**1.1.4 - Requisito 4: Recepção de dados das estações meteorológicas**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+4%22+">Link</a></p>
</details>

**1.1.5 - Requisito 5: Dashboards para visualização dos parâmetros meteorológicos**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+5%22+">Link</a></p>
</details>

**1.1.6 - Requisito 6: Geração de alertas**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+6%22+">Link</a></p>
</details>

**1.1.7 - Requisito 7: Visualização dos alertas quando disparados**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+label%3A%22Requisito+7%22+is%3Aclosed+">Link</a></p>
</details>

**1.1.8 - Requisito 8: Tutorial para os alunos sobre o significado de cada parâmetro meteorológico**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+label%3A%22Requisito+8%22+is%3Aclosed+">Link</a></p>
</details>

**1.1.9 - Requisito 9: Criação de conta para diferenciar ADM de Usuário**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+label%3A%22Requisito+9%22+is%3Aclosed+">Link</a></p>
</details>

***

#### Não funcionais:
Issues relacionadas com requisitos não funcionais: [link](https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+N%C3%A3o+Funcional%22)

**1.2.1 - Requisito 10: Implementar CI/CD**
<details>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+10%22">Link</a></p>
</details>

**1.2.2 - Requisito 11: Instigar nos alunos do ensino médio o gosto pelo estudo através da aprendizagem baseada em problemas**
<details>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+11%22+">Link</a></p>
</details>

**1.2.3 - Requisito 12: Documentação**
<details>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+12%22+">Link</a></p>
</details>

**1.2.4 - Requisito 13: Deploy automático**
<details>
 <p>Issues relacionadas ao requisito: <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/issues?q=is%3Aissue+is%3Aclosed+label%3A%22Requisito+13%22+">Link</a></p>
</details>

***

## 2 - Padrões

 Os seguintes tópicos descrevem padrões definidos a rastreabilidade dos requisitos

### 2.1 - Padrão de criação de _issue/task_:

**2.1.1 Labels:**
Para separar as _issues/tasks_ por requisito e _sprint_, foram criadas etiquetas que organizam e facilitam o rastreamento dos requisitos, informando qual requisito a _task_ cumpre e qual sprint ela pertence. [Link para as etiquetas](https://github.com/BananaScripts/Meteorological-Data-Collector/labels).

**2.1.2 _Pull request_ referenciado na _task_:**
Para toda _issue/task_ tem um _PR_ referenciado, assim é possível saber em quais _branchs_ foram usadas para o desenvolvimento da _issue/task_ em questão.

**2.1.3 Descrição:**
Toda _issue/task_ deve ter uma descrição que fique claro o que deve ser desenvolvido.

### 2.2 - Exceções
Foi definido que para **pequenas** correções de código para suportar um PR ou resolver conflitos, não é obrigatório seguir o padrão de _branch_ e _commits_ referenciados, caso a alteração seja grande, é obrigatório seguir os padrões.


### 3.1 - Branches:

Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto. | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ para desenvolvimento de _tasks_, originária da _branch_ _development_. |

### 3.2- Padrões de branches:
Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.

### 3.3 - Padrões de commits:
Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.

Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:

<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 

### 3.4 - Padrão do <i>pull request</i>:
Os padrões definidos para os _pull requests_ são simples, basta comentar _close_ ou _fix_ e o número da _task_ ou colocar o número da _task_ no nome do _pull request_, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18 ou nome do pull request # 18.


## 4 - Testes

### 4.1 - Testes Unitários:

Para um sistema como o nosso, é preciso garantir ao cliente que todas as funcionalidades operam como esperado e estão prontas para serem usadas pelo usuário final. Portanto é necessário que cada funcionalidade tenha no mínimo um teste, e posteriormente haja testes que envolvam mais que uma funcionalidade, também chamados de testes unitários e testes de integração. 

Cada desenvolvedor tem a responsabilidade de escrever os testes para a funcionalidade na própria branch da task que está trabalhando, para verificar que seu código está funcionando corretamente.


#### Padrão e Ferramentas

Por conta do nosso sistema utilizar Typescript em toda a sua estrutura, optamos por utilizar a ferramenta Jest para que pudéssemos testar nosso produto.

Como padrão, definimos que o desenvolvedor é responsavel por criar o teste depois de ter feito o código, para garantir a qualidade do sistema.


Para desenvolver os testes unitários para branch task crie ela dentro de /_tests/unit/Nome_de_sua_branch_task/:

```
projeto-raiz/
└── __tests__/
    ├── unit/
    |   └── tasks
    │       └── Fix-Sistema-de-Alerta/       # Nome da Branch
    │           └── sistemaDeAlertaTest.ts   # Teste desta Branch
    │  
    │       
    └── integration/
        └── loginTest.ts                  # Exemplo de teste de integração
            
            
```


#### Ambiente de Teste

Os testes passam pro 3 estágios onde os testes são rodados automaticamente.

1. Na própria branch da Task, quando houver um commit, automaticamente os testes referentes a branch atual são iniciados e testados na própria branch. O ambiente em que o teste será executado é o oferecido pelo Github Actions
2. Na branch de development, quando houver um merge, todos os testes unitários são testados no mesmo ambiente, o Github Actions
3. Quando houver um Pull Request da Development para a Main, os testes de integração são rodados, usando o ambiente do Github Actions.
          
Seguindo esse padrão, podemos garantir maior qualidade aos testes que serão desenvolvidos.


#### Script de Testes

Para executar os testes, primeiro é necessário clonar o repositório e instalar as dependencias, assim como já foi descrito em outras áreas da documentação

```
npm install
```

Para inicar todos os testes, é só digitar no terminal:
```
npm test
```



#### Utilização de Simuladores nos Testes

Para que os testes façam sua verificação de forma inidividual, é comum utilizar propriedades que simulem outras funcionalidades. No jest, podemos utilizar o termo "Mock" para simular um dado retirado do banco de dados, ou então uma chamada de outra parte do sistema que possui um teste próprio. Caso algum desenvolvedor simule algo que deveria ser testado, o progesso da task em questão é anulado, e é necessário refazer o teste, pois a qualidade dessa função e do sistema como um todo foi prejudicada. 


### 4.2  Testes de Integração

Os testes de integração são tão importantes quanto os unitários, já que garantem a qualidade e segurança da comunicação entre uma funcionalidade e outra dentro do sistema.

Graças a testes como esse, podemos ter uma experiencia mais próxima do usuário e evitar certos erros que passariam sem os testes de integração.

 **Padrões de testes**

Os testes de integração são feitos, até certo ponto, de forma semelhante aos testes unitários, porem há algumas diferenças principais.

** Como criar seu teste**

1. Vá até a raiz do projeto e procure a pasta "__tests__".
2. Entre na pasta "__tests__", entre na pasta "integration" e crie uma nova pasta com o nome do que será testado.
3. Com a pasta criada, crie no mínimo um arquivo referente a funcionalidade a ser testada com .test.tsx no final. Exemplo abaixo.
4. Com o que será testado em mãos, crie um teste que avalia não somente a comunicação de dois serviços ou funcionalidades, mas que tambem veirfique a qualidade de segurança da comunicação.
5. Com os testes feitos e tendo tido um resultado positivo localmente, suba os códigos para a branch Feat/ Testes-Integração e faça um Pull Request para a development.
6. Verifique se o resultado do CI será como esperado, e se for faça o merge na branch de development e avise a equipe via Whatsapp do novo teste de integração


* O objetivo final, conforme for possivel, é aumentar ao máximo a cobertura de testes unitários e de integração, garantindo maior qualidade ao sistema.

## 5 - Release

A versão estável do projeto é mantida na branch main. Após a execução e validação de todos os testes, que garantem que as funcionalidades desenvolvidas estão operando conforme o esperado e sem regressões, realizamos o merge da branch de desenvolvimento para a main, incorporando as últimas atualizações e melhorias ao código estável. Esse processo assegura que a main contenha sempre uma versão funcional e pronta para produção, minimizando riscos e mantendo a qualidade do sistema.

## 6 - Deploy Automático

O deploy (ou implantação) é a etapa do processo de DevOps em que o software é disponibilizado para uso em ambientes de produção. Essa fase é crucial, pois envolve a transferência das mudanças feitas no código para um ambiente acessível aos usuários finais.

## 7 - Workflow

Workflow é uma sequência de tarefas ou etapas automatizadas que são executadas automaticamente em resposta a um evento no repositório. O propósito do workflow é automatizar processos como testes, build e deploy.

## 7.1 Porque e para o que usá-los:

***7.1.1 Porque:***
* Automação: Automatiza tarefas repetitivas como testes, builds e deploys, economizando tempo e esforço manual.
* Consistência: Garante que processos sejam realizados de forma consistente, sempre com os mesmos parâmetros e condições.
* Integração contínua: Facilita a integração contínua (CI) e a entrega contínua (CD), permitindo testes automáticos e deploys após cada alteração no código.
* Eficiência: Reduz o risco de erro humano, como esquecimentos ou inconsistências na execução de tarefas.

***7.1.2 Para o que:***
* Testes automáticos: Executar testes de unidade, integração ou outros sempre que houver alterações no código.
* Build/Compilação: Automatizar o processo de build de software, incluindo compilação e geração de artefatos.
* Deploy: Realizar o deploy automático de aplicações para ambientes de produção ou staging após a aprovação.
* Análise de código: Integrar ferramentas de análise estática de código para verificar problemas de qualidade ou segurança.
* Notificações: Enviar alertas ou relatórios de status (sucesso ou falha) de builds ou testes.

## 7.2 Workflow da equipe

***7.2.1 Branch Task***
- **Descrição**: Usada para desenvolvimento ou correção de uma tarefa específica a partir da branch `development`.
- **Tipos de branches**:
  - **`Feat/`**: Para novas funcionalidades.
    - Padrão: `Feat/(nome_da_task_que_está_no_issues)`
  - **`Fix/`**: Para correções de bugs.
    - Padrão: `Fix/(nome_da_task_que_será_corrigida)`
- **Responsabilidade do desenvolvedor**:
  - Resolver erros de teste detectados na própria branch task.

***7.2.2 Branch Development***
- **Descrição**: Versão instável do projeto usada para integrar as branches task antes de chegar na `main`.
- **Processo de integração**:
  - Após concluir uma tarefa, criar um pull request da branch task para a `development`.
  - Executar **testes unitários** para garantir que novas funcionalidades ou correções não quebraram funcionalidades isoladas.

***7.2.3 Branch Main***
- **Descrição**: Versão estável do projeto, usada para deploy em produção.
- **Processo de integração**:
  - Realizar **testes de integração** na branch `development` antes do merge para a `main`.
  - Garantir que o sistema esteja estável antes do merge




<br/>

