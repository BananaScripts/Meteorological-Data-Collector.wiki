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

#### 1.1 - Funcionais:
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

#### 1.2 - Não funcionais:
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


### 2.3 - Branches:

#### 2.3.1 Branch Task
- **Descrição**: Usada para desenvolvimento ou correção de uma tarefa específica a partir da branch `development`.
- **Tipos de branches**:
  - **`Feat/`**: Para novas funcionalidades.
    - Padrão: `Feat/(nome_da_task_que_está_no_issues)`
  - **`Fix/`**: Para correções de bugs.
    - Padrão: `Fix/(nome_da_task_que_será_corrigida)`
- **Responsabilidade do desenvolvedor**:
  - Resolver erros de teste detectados na própria branch task.

#### 2.3.2 Branch Development
- **Descrição**: Versão instável do projeto usada para integrar as branches task antes de chegar na `main`.
- **Processo de integração**:
  - Após concluir uma tarefa, criar um pull request da branch task para a `development`.
  - Executar **testes unitários** para garantir que novas funcionalidades ou correções não quebraram funcionalidades isoladas.

#### 2.3.3 Branch Main
- **Descrição**: Versão estável do projeto, usada para deploy em produção.
- **Processo de integração**:
  - Realizar **testes de integração** na branch `development` antes do merge para a `main`.
  - Garantir que o sistema esteja estável antes do merge


### 2.4- Padrões de branches:
Para as <i>Tasks Branches</i> foi definido um padrão de nome, todas as <i>branches</i> de <i>task</i> são nomeadas com <i>Fix</i> ou <i>Feat</i> no começo, sendo <i>Fix</i> para correção de erros e <i>Feat</i> para desenvolvimento de novas <i>features</i>. Após a definição de <i>Fix</i> ou <i>Feat</i> colocamos o nome da <i>task</i> ou um nome que se refere ao nome da task.<br/> 
Aplicando o padrão uma <i>Task branch</i> ficaria da seguinte forma: <b>Feat/sistema-de-login</b>.

### 2.5 - Padrões de commits:
Os padrões de <i>commits</i> a seguir são aplicados no desenvolvimento ou correção de uma de uma parte do sistema, sempre fazendo referência à uma task do projeto. <br/>
<p>No exemplo de uma <i>task</i> de desenvolver sistema de login, para todo commit na <i>task branch</i> referente à <i>task</i> de sistema de <i>login</i>, é necessário referenciar o número da <i>task</i>, por exemplo: caso o número da <i>task</i> de desenvolver sistema de <i>login</i> seja #18, todos os commits na <i>task branch</i> vão referenciar a <i>task</i>, desta forma o commit ficaria como no seguinte exemplo: <b>Add funcao de token(ref #18)</b>.

Vale ressaltar o seguinte padrão para títulos de <i>commit</i>:

<li><b>Add: </b>Para adição de algo no código;</li>
<li><b>Fix: </b>Para correção de algo no código;</li>
<li><b>Update: </b> Para atualização de código</li> 

### 2.6 - Padrão do <i>pull request</i>:
Os padrões definidos para os _pull requests_ são simples, basta comentar _close_ ou _fix_ e o número da _task_ ou colocar o número da _task_ no nome do _pull request_, sendo assim a descrição de um PR ficaria de acordo com o seguinte exemplo: closes #18 ou nome do pull request # 18.


## 3 - Testes

O projeto implementa uma abordagem robusta para garantir a qualidade do código por meio de testes unitários e testes de integração, desenvolvidos com Jest em TypeScript. A estrutura dos testes segue uma organização modular e escalável, permitindo fácil manutenção e extensibilidade.

### 3.1 - Testes unitários

Os testes unitários verificam o comportamento de funções e métodos de forma isolada, garantindo que cada componente do sistema funcione conforme esperado. Eles estão organizados na pasta `src/__tests__/unit`, com cada funcionalidade possuindo sua própria subpasta. Essa estrutura facilita a identificação e execução de testes específicos.

Nesses testes deve ser utilizado mocks para testar o funcionamento específico dessa funcionalidade. Um exemplo prático é o teste da função de migração de dados entre MongoDB e Prisma, onde seria necessário criar mocks personalizados para os métodos do Prisma, garantindo a simulação do comportamento real em um ambiente controlado.

### 3.1.1 - Quem é responsável pelos testes unitários e quando devem ser feitos?

Os testes unitários devem ser criados durante o desenvolvimento de uma task pelo próprio desenvolvedor dessa task, utilizando mocks para garantir que não hajam erros e tendo o foco de testar o funcionamento isolado da funcionalidade sendo criada

### 3.1.2 - Execução dos testes

- **1.** Manualmente, o desenvolvedor deve executar o teste e verificar o funcionamento sempre que desejar utilizando
- **2.** Automaticamente a cada commit na branch de task

Para rodar os testes de utiliza o comando `npm test`

### 3.2 - Testes de integração

Os testes de integração para o projeto são responsáveis por validar a interação entre diferentes componentes e garantir que o fluxo de dados funcione conforme o esperado nos cenários mais próximos ao ambiente de produção.

### 3.2.1 - Quando devem ser feitos?

Os testes devem ser feitos após do desenvolvimento de uma funcionalidade. O desenvolvedor do teste deverá criar um script que irá verificar o funcionamento da funcionalidade, baseando na interação de todos os componentes internos dela. Por exemplo, no desenvolvimento dos usuários dentro do sistema, o teste de integração deverá seguir o fluxo de criar um usuário novo, visualizar ele, atualizar, visualizar novamente e deleta-lo, assim garantindo que todas as unidades internas dele funcionam enquanto estão interagindo entre si.

Eles estão organizados na pasta `src/__tests__/integration`

### 3.2.2 - Quem deve fazer?

Um desenvolvedor dedicado ou alguém com mais experiência na area de testes será encarregado para essa tarefa, seguindo como base os critérios de aceitação das features definidos para a tarefa

### 3.3 - Exemplo de teste de integração

Para ser utilizado de referência e exemplo de funcionamento, segue o teste de integração responsável pelo funcionamento das estações no backend, realizando uma ordem de funções, onde é criado uma estação, ela é cadastrada por meio de uma chamada, verificada novamente, atualiza-la então deleta-la, onde antes de cada passo é verificado se a estação foi criada e recebeu as devidas atualizações. O código tem o objetivo de garantir que, mesmo com mudanças futuras, todos esses passos necessários para o funcionamento das estações permaneça funcional

```typescript

import request from 'supertest';
import app from '../../Controller/app';

describe('Station Controller Integration Tests', () => {
  let createdStationId: number;
  let randomID = generateRandomString(6);
  const newStation = {
    macAdress: generateRandomMacAddress(),
    nome: "Estação " + randomID,
    cidade: "Cidade Teste",
    estado: "Estado Teste",
    numero: 123,
    cep: "12345-678",
  };

  const updatedStation = {
    macAdress: generateRandomMacAddress(),
    nome: "Estação Atualizada " + randomID,
    cidade: "Nova Cidade",
    estado: "Novo Estado",
    numero: 456,
    cep: "98765-432",
  };

  test('Deve listar estações (GET /api/estacoes)', async () => {
    const response = await request(app).get('/api/estacoes');
    expect(response.status).toBe(200);
    expect(Array.isArray(response.body)).toBe(true);
  });

  test('Deve cadastrar uma estação (POST /api/estacao/cadastrar)', async () => {
    const response = await request(app).post('/api/estacao/cadastrar').send(newStation);
    console.log('Resposta - Cadastrar Estação:', response.text);
    expect(response.status).toBe(201);

    const listResponse = await request(app).get('/api/estacoes');
    createdStationId = listResponse.body.find(
      (station: any) => station.macAdress === newStation.macAdress && station.nome === newStation.nome
    )?.cod_estacao;
    expect(createdStationId).toBeDefined();
  });

  test('Deve buscar uma estação (GET /api/estacao/:cod_estacao)', async () => {
    const response = await request(app).get(`/api/estacao/${createdStationId}`);
    expect(response.status).toBe(302);
    expect(response.body).toHaveProperty('nome', newStation.nome);
  });

  test('Deve atualizar uma estação (PUT /api/estacao/atualizar/:cod_estacao)', async () => {
    const response = await request(app)
      .put(`/api/estacao/atualizar/${createdStationId}`)
      .send(updatedStation);

    expect(response.status).toBe(200);
    expect(response.text).toBe('Estação atualizada com sucesso.');

    const getResponse = await request(app).get(`/api/estacao/${createdStationId}`);
    expect(getResponse.body).toHaveProperty('nome', updatedStation.nome);
  });

  test('Deve deletar uma estação (DELETE /api/estacao/deletar/:cod_estacao)', async () => {
    const response = await request(app).delete(`/api/estacao/deletar/${createdStationId}`);
    expect(response.status).toBe(200);
    expect(response.text).toBe('Estação deletada com sucesso.');

    // Verifica se foi realmente deletada
    const getResponse = await request(app).get(`/api/estacao/${createdStationId}`);
    expect(getResponse.status).toBe(404);
  });
});

function generateRandomString(length: number): string {
  //Aqui vai o código de utilidade para geração de strings pseudo-aleatórias no teste
}

function generateRandomMacAddress(): string {
  //Aqui vai o código de utilidade para geração de strings pseudo-aleatórias no teste
}


```

#### Resultado do teste:




### 3.4 - Fluxo dos testes

#### 1. Desenvolvimento Inicial da Task  
O desenvolvedor inicia a implementação da task seguindo o fluxo padrão de desenvolvimento.  
- A task é desenvolvida com base nos critérios de aceitação definidos previamente.  
- O código deve ser estruturado e funcional para atender aos requisitos estabelecidos.

#### 2. Criação de Teste Unitário  
Após a conclusão da implementação inicial, o desenvolvedor cria testes unitários para validar o comportamento das funcionalidades de forma isolada.  
- **Objetivo**: Garantir que cada método ou função funcione conforme o esperado.  
- **Estratégia**: Utilizar mocks, quando necessário, para simular dependências externas.  
- Os testes devem ser adicionados à branch da feature criada pelo desenvolvedor.  
- A execução dos testes ocorre automaticamente em cada commit ou pull request nesta branch.

#### 3. Desenvolvimento de Teste de Integração  
Quando a task e os testes unitários estiverem prontos, o desenvolvedor responsável pelos testes de integração cria casos para validar o funcionamento da task no contexto do sistema completo.  
- **Objetivo**: Verificar a interação entre componentes e simular cenários reais (ex.: conexões com APIs ou bancos de dados).  
- O código dos testes de integração é incluído na branch **develop**, centralizando a gestão de integração.

#### 4. Execução de Testes de Integração no Merge  
Ao enviar a branch **development** para a **main**, os testes de integração são automaticamente executados no pipeline de CI/CD.  
- **Objetivo**: Garantir que a task integrada ao sistema não introduza regressões ou quebras.  
- Caso algum teste falhe, o merge é bloqueado até que os problemas sejam corrigidos.

#### 5. Finalização da Task  
Após o sucesso no pipeline, a task é considerada pronta para ser implementada na produção.  
- Toda a documentação do código, testes e critérios de aceitação é atualizada.  
- A entrega é registrada para manter o rastreamento das mudanças realizadas.

### 3.5 - O que fazer em caso de erros

- **Caso um erro ocorra durante o desenvolvimento da dask**, antes do merge para a development for feito, o desenvolvedor deve já corrigir os erros, garantindo que a feature só seja colocada na development quando os testes unitários estiverem corretos
- **Caso um erro em um teste ocorra por uma alteração especifica**, o desenvolvedor que fez essa alteração deverá verificar o que aconteceu que levou ao erro e realizar as devidas alterações.
- **Caso um erro ocorra por uma alteração anterior**, o desenvolvedor deverá verificar o fluxo do github para identificar o commit responsável pelo erro e comunicar tanto para a equipe quanto para o desenvolvedor responsável pela alteração

## 4 - Release

A versão estável do projeto é mantida na branch main. Após a execução e validação de todos os testes, que garantem que as funcionalidades desenvolvidas estão operando conforme o esperado e sem regressões, realizamos o merge da branch de desenvolvimento para a main, incorporando as últimas atualizações e melhorias ao código estável. Esse processo assegura que a main contenha sempre uma versão funcional e pronta para produção, minimizando riscos e mantendo a qualidade do sistema.

## 5 - Deploy Automático

### 5.1 - Introdução

Este projeto utiliza uma arquitetura modular para facilitar a manutenção e escalabilidade. Os três principais componentes do sistema são:

1. **Frontend:** A interface pública para os usuários finais.
2. **Backend:** Dividido em dois módulos para controle de lógica e coleta de dados.
3. **Banco de Dados:** Responsável pelo armazenamento dos dados meteorológicos.

O deploy é realizado utilizando contêineres Docker, configurados e enviados automaticamente para o **Google Cloud Run** via **GitHub Actions**.

---

### 5.2 - Ferramentas Utilizadas

- **Docker**: Contêineres para isolar e empacotar o ambiente.
- **Google Cloud**: Hospedagem escalável e sem servidor.
- **GitHub Actions**: CI/CD para automação do build e deploy.

---

### 5.3 - Arquitetura do Projeto

O projeto possui três imagens Docker principais:

1. **meteorological-data-collector**  
   - **Descrição:** Imagem do frontend baseada em React.  
   - **Função:** Expor a interface ao usuário final.  

2. **seth-backend-app**  
   - **Descrição:** Backend responsável pela lógica de controle.  
   - **Função:** Processar e distribuir dados.  

3. **seth-backend-server**  
   - **Descrição:** Backend para coleta de dados meteorológicos.  
   - **Função:** Capturar e enviar dados ao banco.

---

### 5.4 - **Configuração do Deploy**

#### 5.4.1 - Construção do Frontend**
O frontend é construído em um ambiente Node.js e empacotado em um contêiner Docker.

 **Dockerfile do Frontend**
```dockerfile

**Etapa 1: Construção da aplicação React**
FROM node:20 AS build

WORKDIR /app

 **Copiar dependências**
COPY seth/package.json seth/package-lock.json ./
RUN npm cache clean --force && npm install

 **Copiar o código restante e construir o aplicativo**
COPY seth ./
RUN npm run build
```

---

#### 5.4.2 - Configuração do Servidor Nginx
Após o build do frontend, os arquivos estáticos são servidos por um contêiner Nginx.

 **Dockerfile do Nginx**
```dockerfile
**Etapa 2: Servir o aplicativo com Nginx**
FROM nginx:alpine

 **Copiar o build para o diretório público do Nginx**
COPY --from=build /app/build /usr/share/nginx/html

 **Configurar o servidor**
COPY default.conf /etc/nginx/conf.d/default.conf

 **Iniciar o servidor Nginx**
CMD ["nginx", "-g", "daemon off;"]
```

---

#### 5.4.3 - Automação do Build e Deploy
O workflow do **GitHub Actions** automatiza a criação das imagens Docker e o deploy no **Google Cloud Run**.

 **Exemplo de Workflow:**
Arquivo: `.github/workflows/development.yml`

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout do Código
      uses: actions/checkout@v3

    - name: Autenticação no Google Cloud
      run: gcloud auth configure-docker $REGION-docker.pkg.dev --quiet

    - name: Build da Imagem Docker
      run: docker build -t $FULL_IMAGE_PATH:latest .

    - name: Push para o Artifact Registry
      run: docker push $FULL_IMAGE_PATH:latest

    - name: Deploy no Cloud Run
      run: |
        gcloud run deploy meteorological-data-collector \
          --image $IMAGE_PATH:latest \
          --platform managed \
          --region $REGION \
          --allow-unauthenticated \
          --timeout 600
```

---

### 5.5 - Resumo do Processo

1. **Construção do Frontend:**  
   - Utiliza o Node.js para criar o build da aplicação React.  
   - Empacotado em um contêiner Docker para consistência.  

2. **Configuração do Servidor Nginx:**  
   - Os arquivos estáticos do frontend são servidos por um contêiner baseado em Nginx.  

3. **Automação com GitHub Actions:**  
   - O pipeline realiza o build, teste e deploy automaticamente.  

4. **Deploy no Google Cloud Run:**  
   - O Google Cloud Run gerencia os contêineres em um ambiente escalável e sem servidor.

---

### 5.6 - Comandos Úteis

- **Autenticação do Docker com Artifact Registry:**  
  ```bash
  gcloud auth configure-docker $REGION-docker.pkg.dev --quiet
  ```

- **Build da Imagem Docker:**  
  ```bash
  docker build -t $FULL_IMAGE_PATH:latest .
  ```

- **Push da Imagem para o Artifact Registry:**  
  ```bash
  docker push $FULL_IMAGE_PATH:latest
  ```

- **Deploy no Cloud Run:**  
  ```bash
  gcloud run deploy meteorological-data-collector \
    --image $IMAGE_PATH:latest \
    --platform managed \
    --region $REGION \
    --allow-unauthenticated \
    --timeout 600
  ```

---

**Observação:** Ajuste as variáveis como `$REGION`, `$FULL_IMAGE_PATH` e `$IMAGE_PATH` de acordo com o ambiente do seu projeto. 

## 6 - Workflow 

O workflow é uma sequência de tarefas ou etapas automatizadas executadas em resposta a eventos específicos em um repositório de código, com o objetivo de automatizar processos como testes, build e deploy.

***6.1 Porque e para o que usá-los:***

***6.1.1 Porque:***
* Automação: O workflow permite automatizar tarefas repetitivas, como a execução de testes, a compilação (build) e a implementação (deploy), economizando tempo e evitando a necessidade de ações manuais.
* Consistência: Garante que processos sejam realizados de forma consistente, com os mesmos parâmetros e condições para cada execução.
* Integração Contínua (CI) e Entrega Contínua (CD): Facilita a prática de CI/CD, permitindo testes e deploys automáticos a cada alteração no código, aumentando a qualidade e velocidade do desenvolvimento.
* Eficiência: Reduz o risco de erros humanos, como falhas no processo devido a esquecimentos ou inconsistências na execução de tarefas repetitivas.

***6.1.2 Para o que:***
* Testes automáticos: Executar testes de unidade, integração ou outros sempre que houver alterações no código.
* Build/Compilação: Automatizar o processo de build de software, incluindo compilação e geração de artefatos.
* Deploy: Realizar o deploy automático de aplicações para ambientes de produção ou staging após a aprovação.

***6.2 Worflow utilizado***

Frontend:
```yml
name: CI development

on:
  push:
    branches:
      - development
      - Fix/*
      - Feat/*
      - feat/*
      - fix/*
      - main
  pull_request:
    branches:
      - main

jobs:
  build-e-teste:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Configurar Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '20'  

    - name: Instalar Dependências
      run: |
        cd seth
        npm install

    - name: Buildar Projeto
      run: |
        cd seth
        npm run build
    
    - name: Rodar Testes
      run: |
        # Extração do nome da branch
        BRANCH_NAME=${GITHUB_REF#refs/heads/}

        echo "Nome da branch: $BRANCH_NAME"
  
        # Rodando testes de integração para PRs entre 'development' e 'main'
        if [[ "$GITHUB_BASE_REF" == "main" && "$GITHUB_HEAD_REF" == "development" ]]; then
          echo "Rodando testes de integração da branch development para main"
          cd seth
          npm test -- seth/src/__tests__/integration

        # Rodando testes para a branch 'development' (mas não deve rodar em PR)
        elif [[ "$BRANCH_NAME" == "development" ]]; then
          echo "Rodando testes para branch development"
          cd seth
          npm test -- seth/src/__tests__/unit

        # Rodando testes para branches 'Fix/*' ou 'Feat/*'
        elif [[ "$BRANCH_NAME" == Feat/* ]] || [[ "$BRANCH_NAME" == Fix/* ]] || [[ "$BRANCH_NAME" == feat/* ]] || [[ "$BRANCH_NAME" == fix/* ]]; then
          FEATURE_TEST_DIR="seth/src/__tests__/unit/tasks/${BRANCH_NAME//\//-}"
          echo "Verificando se os testes existem em: $FEATURE_TEST_DIR"
            
          # Verifica se o diretório de testes da feature existe
          if [ -d "$FEATURE_TEST_DIR" ]; then
            echo "Rodando testes para a branch $BRANCH_NAME em $FEATURE_TEST_DIR"
            cd seth
            npm test -- $FEATURE_TEST_DIR
          else
            echo "Nenhum teste foi encontrado para $BRANCH_NAME. Finalizando."
          fi
        fi

  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Autenticar com o Google Cloud
      uses: google-github-actions/auth@v2
      with:
        credentials_json: ${{ secrets.GCP_SA_KEY }}

    - name: Configurar Google Cloud CLI
      uses: google-github-actions/setup-gcloud@v2
      with:
        project_id: ${{ secrets.GCP_PROJECT_ID }}

    - name: Verificar a autenticação
      run: |
        gcloud auth list
        gcloud config list

    - name: Build e Push da Imagem Docker para o Artifact Registry
      run: |
        # Definir variáveis do caminho completo da imagem
        REGION=southamerica-east1
        PROJECT_ID=${{ secrets.GCP_PROJECT_ID }}
        REPOSITORY=meteorological-data-collector
        IMAGE_NAME=meteorological-data-collector
        FULL_IMAGE_PATH=$REGION-docker.pkg.dev/$PROJECT_ID/$REPOSITORY/$IMAGE_NAME

        # Configurar o Docker para autenticar com o Artifact Registry
        gcloud auth configure-docker $REGION-docker.pkg.dev --quiet

        # Buildar a imagem Docker
        docker build -t $FULL_IMAGE_PATH:latest .

        # Push da imagem para o Artifact Registry
        docker push $FULL_IMAGE_PATH:latest


    - name: Verificar a Imagem Docker no Artifact Registry
      run: |
        IMAGE_PATH=southamerica-east1-docker.pkg.dev/meteorological-data-collector/meteorological-data-collector/meteorological-data-collector

        echo "Verificando se a imagem Docker foi empurrada corretamente para o Artifact Registry"
        gcloud artifacts docker images list $IMAGE_PATH --filter="tags:latest" --limit=5


    - name: Deploy no Cloud Run
      run: |
        REGION=southamerica-east1
        IMAGE_PATH=southamerica-east1-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/meteorological-data-collector/meteorological-data-collector

        gcloud run deploy metereological-data-collector \
          --image $IMAGE_PATH:latest \
          --platform managed \
          --region $REGION \
          --allow-unauthenticated \
          --timeout 600
```

Backend: se consiste no mesmo fluxo, porém, com a adição de 3 paços
```yml
 #Inciar Banco de Dados
    - name: Iniciar Submodulo
      run: |
        cd db
        git submodule init
        git submodule update
        
    - name: Mudar para branch Development no submodulo de BD
      run: |
        cd db
        git checkout Development

#Inciado Servidor
    - name: Iniciar Servidor
      run: |
          npm run dev & 
          echo $! > server_pid.txt
```


***6.3 Pipelines Utilizadas***
* As pipelines do workflow são configuradas para diferentes estágios do processo de desenvolvimento e implantação. As pipelines específicas para cada situação são as seguintes:

_1. Pipeline de Build e Testes para Branch de Task_
* Objetivo: Quando você trabalha em uma branch de task (ex: Fix/*, Feat/*), essa pipeline faz o build do projeto e executa os testes específicos da tarefa.
* Ações:
* * Instalar dependências.
* * Inicia o banco de dados e o servidor (caso esteja no backend)
* * Rodar os testes específicos da feature.

_2. Pipeline de Build e Testes para a Branch development_
* Objetivo: Após um merge de uma branch de task para a development, essa pipeline executa todos os testes unitários da branch development para garantir que as mudanças recém adicionadas não quebrem nada no código.
* Ações:
* * Instalar dependências.
* * Inicia o banco de dados e o servidor (caso esteja no backend)
* * Rodar todos os testes unitários da branch development.

_3. Pipeline de Testes de Integração no Pull Request de development para main_
* Objetivo: Quando um pull request é feito para integrar development com main, essa pipeline roda os testes de integração para garantir que a alicação esteja funcionando como um todo.
* Ações:
* * Inicia o banco de dados e o servidor (caso esteja no backend)
* * Rodar os testes de integração.

_4. Pipeline de Deploy na Branch main_
* Objetivo: Quando a branch main é atualizada após o merge do pull request feito da development para a main, o código é implantado no ambiente de produção.
* Ações:
* * Autenticação no Google Cloud
* * Build e push da imagem Docker para o Google Artifact Registry.
* * Deploy da imagem Docker no Google Cloud Run.

***6.4 Fluxo de exucação do Worflow***
1. Durante o desenvolvimento: Pipelines 1 e 2 são executadas para garantir que o código das branches de tarefa está funcionando corretamente antes de ser mesclado com a development e que a development está livre de erros após o merge.

1. Durante o Pull Request: Pipeline 3 é executada no PR de development para main, rodando os testes de integração.

1. Após o merge da development para main: Pipeline 4 é executada e configurada para fazer o deploy do código para o ambiente de produção.

***6.5 Conclusão***
Este workflow automatiza todas as etapas de desenvolvimento, desde o build e testes nas branches de tarefa até o deploy da aplicação na branch main. Cada mudança no código é validada de forma consistente, assegurando que o código principal esteja sempre em funcionamento e pronto para ser disponibilizado em produção. A integração contínua e a entrega contínua (CI/CD) são fundamentais para garantir a qualidade do software e a rapidez na entrega de novos recursos e correções.




