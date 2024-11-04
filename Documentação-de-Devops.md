<p align="center">
     <a href="#Ferramentas">Ferramentas</a> •
     <a href="#Testes">Testes Unitários</a> • 
     <a href="#CI">Continuous Integration</a> •
     <a href="#QA">Garantia de Qualidade </a> •
     <a href="#Deploy">Deploy</a> 
</p>

<span id="Ferramentas">

<h2>1 - Ferramentas Utilizadas🛠</h2>

Área de Devops | Ferramenta | Descrição |
-------------------------|----------------|---------------------------|
Testes | Nome da ferramenta | Descrição da ferramenta | 
CI | Nome da ferramenta | Descrição da ferramenta | 
QA | Nome da ferramenta | Descrição da ferramenta |
Deploy | Nome da ferramenta | Descrição da ferramenta |

<span id="Branches">

<span id="Testes">

<h2>2 - Testes✅</h2>

<p>A área de testes em DevOps é fundamental para garantir a qualidade e a confiabilidade do software ao longo do ciclo de desenvolvimento. Ela envolve a integração contínua de testes automatizados, que são executados em diferentes fases do pipeline de CI/CD (Integração Contínua/Entrega Contínua). Isso permite identificar e corrigir problemas rapidamente, reduzindo o tempo de feedback e aumentando a eficiência do processo.</p>

<h2>3 - Rastreabilidade de requisitos🗺</h2>
<h3> Requisitos: </h3>
<p><bold>3.1 - Requisito 1: Captação de dados das estações ao longo do tempo</bold></p>
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.2 - Requisito 2: Montagem de uma estação meteorológica</bold></p>
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.3 - Requisito 3: Gerenciamento das estações, parâmetros, alertas e usuários</bold></p>
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.4 - Requisito 4: Recepção de dados das estações meteorológicas</bold></p>
<details>
 <p>Prioridade: Alta</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.5 - Requisito 5: Dashboards para visualização dos parâmetros meteorológicos</bold></p>
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.6 - Requisito 6: Geração de alertas</bold></p>
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.7 - Requisito 7: Visualização dos alertas quando disparados</bold></p>
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<p><bold>3.8 - Requisito 8: Tutorial para os alunos sobre o significado de cada parâmetro meteorológico</bold></p>
<details>
 <p>Prioridade: Média</p>
 <p>Issues relacionada ao requisito:</p>
 <p>Branches relacionadas ao requisito:</p>
</details>

<h3><bold>4 - Padrões</bold></h3>
<p>Os seguintes tópicos descrevem padrões definidos a rastreabilidade dos requisitos</p>
<h4><bold>4.1- Padrões de branches: </bold></h4>
<p>Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.<p>

<h4><bold>4.2 - Padrões de commits: </bold></h4>
<p>Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.</p>
<p>Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:
<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 
</p>

<h4><bold>4.3 - Padrão da descrição do <i>pull request</i>: </bold></h4>
<p>Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18</p>


<span id="CI">

<h2>5 - Entrega Contínua🚚</h2>

<p>A Integração Contínua (CI) é uma prática central no DevOps que visa automatizar o processo de integração de código. Nela, os desenvolvedores enviam suas alterações de código para um repositório central com frequência, muitas vezes várias vezes ao dia. Após cada commit, uma série de testes automatizados é executada para garantir que o novo código não quebre funcionalidades existentes e que atenda aos critérios de qualidade.</p>

<span id="QA">

<h2>6 - Garantia de qualidade⭐️⭐️⭐️</h2>

<p>A área de Quality Assurance (QA) em DevOps é crucial para garantir que o software atenda aos padrões de qualidade esperados antes de ser liberado. QA envolve um conjunto de práticas e processos focados na identificação e prevenção de defeitos, assegurando que o produto final funcione corretamente e atenda às necessidades dos usuários.</p>

<span id="Deploy">

<h2>7 Deploy Automático🌐</h2>

<p>O deploy (ou implantação) é a etapa do processo de DevOps em que o software é disponibilizado para uso em ambientes de produção. Essa fase é crucial, pois envolve a transferência das mudanças feitas no código para um ambiente acessível aos usuários finais.</p>

<br/>

