<br id="inicio">

<h1 align="center">Documentação de Devops - SETH</h1>

<p align="center">
     <a href="#Ferramentas">Ferramentas</a> •
     <a href="#Branches">Estrutura das branches</a> •
     <a href="#Rotas">Documentação das rotas</a> •
     <a href="#Testes">Testes Unitários</a> • 
     <a href="#CI">Continuous Integration</a> •
     <a href="#QA">Garantia de Qualidade </a> •
     <a href="#Deploy">Deploy</a> 
</p>


<h2>O que é Devops?</h2>

<h4>DevOps é uma abordagem que integra desenvolvimento de software (Dev) e operações de TI (Ops) com o objetivo de melhorar a colaboração, aumentar a eficiência e acelerar a entrega de software. Essa prática promove a automação de processos, o uso de ferramentas de integração contínua e entrega contínua (CI/CD), e uma cultura de comunicação aberta entre equipes. O foco é reduzir o ciclo de vida do desenvolvimento, melhorar a qualidade do software e atender melhor às necessidades dos usuários.</h4>

<span id="Ferramentas">

<h2>🛠 Ferramentas Utilizadas:</h2>

Área de Devops | Ferramenta | Descrição |
-------------------------|----------------|---------------------------|
Testes | Nome da ferramenta | Descrição da ferramenta | 
CI | Nome da ferramenta | Descrição da ferramenta | 
QA | Nome da ferramenta | Descrição da ferramenta |
Deploy | Nome da ferramenta | Descrição da ferramenta |

<span id="Branches">

<h2>🗂 Branches:</h2>

Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto. | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ para desenvolvimento de _tasks_, originária da _branch_ _development_. |

<h2>Padrões: </h2>
<h4>Nesse tópico é abordado padrões definidos pela equipe, sendo eles padrões de branches, commits e PR's.</h4>

<h3>Padrões de branches: </h3>
<p>Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.<p>

<h3>Padrões de commits: </h3>
<p>Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.</p>
<p>Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:
<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 
</p>

<h3>Padrão da descrição do <i>pull request</i>: </h3>
<p>Os padrões definidos para as descrições dos pull requests são simples, basta comentar close ou fix e o número da task, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18</p>


<span id="Rotas">

<h2>Documentação das rotas:</h2>

<span id="Testes">

<h2>✅Testes:</h2>

<h4>A área de testes em DevOps é fundamental para garantir a qualidade e a confiabilidade do software ao longo do ciclo de desenvolvimento. Ela envolve a integração contínua de testes automatizados, que são executados em diferentes fases do pipeline de CI/CD (Integração Contínua/Entrega Contínua). Isso permite identificar e corrigir problemas rapidamente, reduzindo o tempo de feedback e aumentando a eficiência do processo.</h4>

<span id="CI">

<h2>🚚 Entrega Contínua:</h2>

<h4>A Integração Contínua (CI) é uma prática central no DevOps que visa automatizar o processo de integração de código. Nela, os desenvolvedores enviam suas alterações de código para um repositório central com frequência, muitas vezes várias vezes ao dia. Após cada commit, uma série de testes automatizados é executada para garantir que o novo código não quebre funcionalidades existentes e que atenda aos critérios de qualidade.</h4>

<span id="QA">

<h2>⭐️⭐️⭐️ Garantia de qualidade:</h2>

<h4>A área de Quality Assurance (QA) em DevOps é crucial para garantir que o software atenda aos padrões de qualidade esperados antes de ser liberado. QA envolve um conjunto de práticas e processos focados na identificação e prevenção de defeitos, assegurando que o produto final funcione corretamente e atenda às necessidades dos usuários.</h4>

<span id="Deploy">

<h2>🌐 Deploy Automático:</h2>

<h4>O deploy (ou implantação) é a etapa do processo de DevOps em que o software é disponibilizado para uso em ambientes de produção. Essa fase é crucial, pois envolve a transferência das mudanças feitas no código para um ambiente acessível aos usuários finais.</h4>

<h2> Banco de Dados Relacional: </h2>
<h4> 
O banco de dados, de acordo com a arquitetura proposta, armazena os dados coletados das estações após o tratamento. 
</h4>

<h4> 
 De acordo com oque foi acordado com o grupo, o banco de dados, incialmente feito no Mysql, está utilizando o ORM Prisma que facilita o desenvolvimento do backend. O banco de dados, para ter seu deploy, foi alterado para o postgreesql, e teve seu deploy feito no site: Supabase.
</h4>

<h4> 
O controle das versões é feito por meio das Branchs e dos commits feitos no repositorio Database, que é incluido no repositorio principal como um Submodulo.
</h4>

<br/>

<a href="#inicio">[Voltar ao início]</a>
