
# **Projeto de Meteorologia - Deploy**

Este repositório documenta o processo de deploy do projeto de meteorologia, incluindo a configuração do frontend, backend e banco de dados. O objetivo é garantir que o sistema seja facilmente escalável, utilizando tecnologias modernas como Docker, Google Cloud e GitHub Actions.

---

## **Índice**
1. [Introdução](#introdução)
2. [Ferramentas Utilizadas](#ferramentas-utilizadas)
3. [Arquitetura do Projeto](#arquitetura-do-projeto)
4. [Configuração do Deploy](#configuração-do-deploy)
   - [Construção do Frontend](#1-construção-do-frontend)
   - [Configuração do Servidor Nginx](#2-configuração-do-servidor-nginx)
   - [Automação do Build e Deploy](#3-automação-do-build-e-deploy)
5. [Resumo do Processo](#resumo-do-processo)

---

## **Introdução**

Este projeto utiliza uma arquitetura modular para facilitar a manutenção e escalabilidade. Os três principais componentes do sistema são:

1. **Frontend:** A interface pública para os usuários finais.
2. **Backend:** Dividido em dois módulos para controle de lógica e coleta de dados.
3. **Banco de Dados:** Responsável pelo armazenamento dos dados meteorológicos.

O deploy é realizado utilizando contêineres Docker, configurados e enviados automaticamente para o **Google Cloud Run** via **GitHub Actions**.

---

## **Ferramentas Utilizadas**

- **Docker**: Contêineres para isolar e empacotar o ambiente.
- **Google Cloud**: Hospedagem escalável e sem servidor.
- **GitHub Actions**: CI/CD para automação do build e deploy.

---

## **Arquitetura do Projeto**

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

## **Configuração do Deploy**

### **1. Construção do Frontend**
O frontend é construído em um ambiente Node.js e empacotado em um contêiner Docker.

#### **Dockerfile do Frontend**
```dockerfile
# Etapa 1: Construção da aplicação React
FROM node:20 AS build

WORKDIR /app

# Copiar dependências
COPY seth/package.json seth/package-lock.json ./
RUN npm cache clean --force && npm install

# Copiar o código restante e construir o aplicativo
COPY seth ./
RUN npm run build
```

---

### **2. Configuração do Servidor Nginx**
Após o build do frontend, os arquivos estáticos são servidos por um contêiner Nginx.

#### **Dockerfile do Nginx**
```dockerfile
# Etapa 2: Servir o aplicativo com Nginx
FROM nginx:alpine

# Copiar o build para o diretório público do Nginx
COPY --from=build /app/build /usr/share/nginx/html

# Configurar o servidor
COPY default.conf /etc/nginx/conf.d/default.conf

# Iniciar o servidor Nginx
CMD ["nginx", "-g", "daemon off;"]
```

---

### **3. Automação do Build e Deploy**
O workflow do **GitHub Actions** automatiza a criação das imagens Docker e o deploy no **Google Cloud Run**.

#### **Exemplo de Workflow:**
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

## **Resumo do Processo**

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

## **Comandos Úteis**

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
