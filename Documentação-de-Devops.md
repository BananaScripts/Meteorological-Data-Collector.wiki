<br id="inicio">

<p align="center">
     <a href="#Ferramentas">Ferramentas</a> •
     <a href="#Testes">Testes Unitários</a> • 
     <a href="#CI">Continuous Integration</a> •
     <a href="#QA">Garantia de Qualidade </a> •
     <a href="#Deploy">Deploy</a> 
</p>

<span id="Ferramentas">

<h2>🛠 Ferramentas Utilizadas:</h2>

Área de Devops | Ferramenta | Descrição |
-------------------------|----------------|---------------------------|
Testes | Nome da ferramenta | Descrição da ferramenta | 
CI | Nome da ferramenta | Descrição da ferramenta | 
QA | Nome da ferramenta | Descrição da ferramenta |
Deploy | Nome da ferramenta | Descrição da ferramenta |

<span id="Branches">

<span id="Testes">

<h2>✅Testes:</h2>

<p>A área de testes em DevOps é fundamental para garantir a qualidade e a confiabilidade do software ao longo do ciclo de desenvolvimento. Ela envolve a integração contínua de testes automatizados, que são executados em diferentes fases do pipeline de CI/CD (Integração Contínua/Entrega Contínua). Isso permite identificar e corrigir problemas rapidamente, reduzindo o tempo de feedback e aumentando a eficiência do processo.</p>

<h2> 🗺 Rastreabilidade de requisitos:</h2>
<p>Os requisitos podem ser conferidos <a href="https://github.com/BananaScripts/Meteorological-Data-Collector/wiki/Documenta%C3%A7%C3%A3o-de-desenvolvimento#product-backlog">AQUI</a> .</p>
<p><bold>Padrões de branches: </bold></p>
<p>Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.<p>

<p><bold>Padrões de commits: </bold></p>
<p>Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.</p>
<p>Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:
<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 
</p>

<p><bold>Padrão da descrição do <i>pull request</i>: </bold></p>
<p>Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18</p>


<span id="CI">

<h2>🚚 Entrega Contínua:</h2>

<p>A Integração Contínua (CI) é uma prática central no DevOps que visa automatizar o processo de integração de código. Nela, os desenvolvedores enviam suas alterações de código para um repositório central com frequência, muitas vezes várias vezes ao dia. Após cada commit, uma série de testes automatizados é executada para garantir que o novo código não quebre funcionalidades existentes e que atenda aos critérios de qualidade.</p>

<span id="QA">

<h2>⭐️⭐️⭐️ Garantia de qualidade:</h2>

<p>A área de Quality Assurance (QA) em DevOps é crucial para garantir que o software atenda aos padrões de qualidade esperados antes de ser liberado. QA envolve um conjunto de práticas e processos focados na identificação e prevenção de defeitos, assegurando que o produto final funcione corretamente e atenda às necessidades dos usuários.</p>

<span id="Deploy">

<h2>🌐 Deploy Automático:</h2>

<p>O deploy (ou implantação) é a etapa do processo de DevOps em que o software é disponibilizado para uso em ambientes de produção. Essa fase é crucial, pois envolve a transferência das mudanças feitas no código para um ambiente acessível aos usuários finais.</p>

<h2> Banco de Dados Relacional: </h2>
<p> 
O banco de dados, de acordo com a arquitetura proposta, armazena os dados coletados das estações após o tratamento. 
</p>

<p> 
 De acordo com oque foi acordado com o grupo, o banco de dados, incialmente feito no Mysql, está utilizando o ORM Prisma que facilita o desenvolvimento do backend. O banco de dados, para ter seu deploy, foi alterado para o postgreesql, e teve seu deploy feito no site: Supabase.
</p>

<p> 
O controle das versões é feito por meio das Branchs e dos commits feitos no repositorio Database, que é incluido no repositorio principal como um Submodulo.
</p>

<br/>

<a href="#inicio">[Voltar ao início]</a>
