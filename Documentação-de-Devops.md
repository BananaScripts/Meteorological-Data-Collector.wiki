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
Main| Descrição da main| 
Development | Descrição do development | 
Tasks | Descrição da Tasks |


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
