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

<h2>🗂 Branches:</h2>

Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto. | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ para desenvolvimento de _tasks_, originária da _branch_ _development_. |

<span id="Testes">

<h2>✅Testes:</h2>

<p>A área de testes em DevOps é fundamental para garantir a qualidade e a confiabilidade do software ao longo do ciclo de desenvolvimento. Ela envolve a integração contínua de testes automatizados, que são executados em diferentes fases do pipeline de CI/CD (Integração Contínua/Entrega Contínua). Isso permite identificar e corrigir problemas rapidamente, reduzindo o tempo de feedback e aumentando a eficiência do processo.</p>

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
