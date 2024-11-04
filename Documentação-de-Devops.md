## Ferramentas Utilizadas🛠

Área de Devops | Ferramenta |
-------------------------|----------------|
Testes | Jest |
Entrega Contínua | GitHub Actions | 
Garantia de Qualidade | Nome da ferramenta |
Deploy | Nome da ferramenta |

<img width="365" alt="devops" src="https://github.com/user-attachments/assets/b746e8e1-b98a-49f5-b24f-2f871e6e8422">


## 1 - Rastreabilidade de requisitos🗺
### 1.1 - Requisitos:
**1.1.1 - Requisito 1: Captação de dados das estações ao longo do tempo**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.2 - Requisito 2: Montagem de uma estação meteorológica**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.3 - Requisito 3: Gerenciamento das estações, parâmetros, alertas e usuários**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.4 - Requisito 4: Recepção de dados das estações meteorológicas**
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.5 - Requisito 5: Dashboards para visualização dos parâmetros meteorológicos**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.6 - Requisito 6: Geração de alertas**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.7 - Requisito 7: Visualização dos alertas quando disparados**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

**1.1.8 - Requisito 8: Tutorial para os alunos sobre o significado de cada parâmetro meteorológico**
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

### 2 - Padrões
 Os seguintes tópicos descrevem padrões definidos a rastreabilidade dos requisitos
**2.1- Padrões de branches:** 
Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.

**2.2 - Padrões de commits:**
Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.

Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:

<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 

### 2.3 - Padrão da descrição do <i>pull request</i>:
Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18

## 3 - Garantia de qualidade⭐️⭐️⭐️

A área de Quality Assurance (QA) em DevOps é crucial para garantir que o software atenda aos padrões de qualidade esperados antes de ser liberado. QA envolve um conjunto de práticas e processos focados na identificação e prevenção de defeitos, assegurando que o produto final funcione corretamente e atenda às necessidades dos usuários.

## 4 - Testes✅

A área de testes em DevOps é fundamental para garantir a qualidade e a confiabilidade do software ao longo do ciclo de desenvolvimento. Ela envolve a integração contínua de testes automatizados, que são executados em diferentes fases do pipeline de CI/CD (Integração Contínua/Entrega Contínua). Isso permite identificar e corrigir problemas rapidamente, reduzindo o tempo de feedback e aumentando a eficiência do processo.

## 5 - Release

### 5.1 - Padrões de branches:
Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.

### 5.2 - Padrões de commits:
Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.

Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:
<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 

<br>

### 5.3 - Padrão da descrição do <i>pull request</i>:

Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18


## 6 - Deploy Automático🌐

O deploy (ou implantação) é a etapa do processo de DevOps em que o software é disponibilizado para uso em ambientes de produção. Essa fase é crucial, pois envolve a transferência das mudanças feitas no código para um ambiente acessível aos usuários finais.

<br/>

