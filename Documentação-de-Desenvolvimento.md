<p align="center">
     <a href="#padroes">Padrões</a> •
     <a href="#branches">Branches</a> •
     <a href="#rotas">Documentação das rotas</a> •
     <a href="#entregas">Entregas</a> •
     <a href="#backlog">Backlog</a> •
</p>

<h2>1 - Padrões da equipe👥</h2>

<p></bold>1.1 - Padrões de branches: </bold></P>
<p>Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.<p>

<p><bold>1.2 - Padrões de commits: </bold></p>
<p>Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.</p>
<p>Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:
<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 
</p>
<br>
<p><bold>1.3 - Padrão da descrição do <i>pull request</i>: </bold></p>
<p>Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18</p>


<span id="branches">

<h2>2 - Branches🗂</h2>

Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto. | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ para desenvolvimento de _tasks_, originária da _branch_ _development_. |

<span id="rotas">

<h2>3 - Rotas🔀</h2>

<a href="https://app.swaggerhub.com/apis-docs/KAUERIKI/Seth/1.0.0"> Documentação de rotas no swagger </a>

<span id="entregas">

<h2>4 - Entregas✅ </h2>

Sprint ID | Data | Status  |
----------|------| --------|
#1 | 09.09.2024 - 29.09.2024 | ✅ | 
#2 | 30.09.2024 - 20.10.2024 | ✅ |
#3 | 21.10.2024 - 10.11.2024 | ❌ | 
#4 | 11.11.2024 - 01.12.2024 | ❌ |
