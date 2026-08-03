# Move Tech Orders API — Arquitetura Cloud-Native e DevOps

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.110+-green?style=for-the-badge&logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/Kubernetes-K3s-blueviolet?style=for-the-badge&logo=kubernetes" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Magalu%20Cloud-Container%20Registry%20%26%20VM-orange?style=for-the-badge" alt="Magalu Cloud">
  <img src="https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-yellow?style=for-the-badge&logo=githubactions" alt="GitHub Actions">
</p>

---

## 📖 Sobre o Projeto

Este repositório armazena o código e a estrutura de implantação da **Move Tech Orders API**, desenvolvida para o laboratório prático de publicação e consumo de serviços em infraestrutura nativa em nuvem. O projeto percorre todo o ciclo de vida de entrega de software (*Software Delivery Lifecycle*): desde a escrita da aplicação e validação local via containers até a automação de build por esteira de CI/CD e orquestração em cluster Kubernetes (K3s).

---

## 🏗️ Arquitetura e Componentes da Solução

A infraestrutura foi organizada de forma modular para desacoplar o código-fonte da camada de execução em nuvem:

* **Desenvolvimento e Validação Local:** Empacotamento OCI através de `Dockerfile` e testes locais isolados utilizando **Docker**.
* **Integração Contínua (CI):** Automação de testes, geração de metadados e publicação de imagens no **Magalu Cloud Container Registry** por meio do **GitHub Actions**.
* **Orquestração e Runtime (CD):** Cluster **K3s** (Kubernetes *single-node*) executando em uma Máquina Virtual Ubuntu provisionada na **Magalu Cloud**.
* **Exposição de Tráfego:** Roteamento e exposição consolidados utilizando um manifesto unificado (`app.yaml`) com **Kubernetes Service do tipo LoadBalancer** na porta `8000`, permitindo a validação direta e ágil dos endpoints via IP público e `curl`

---

## 🔄 Fluxo de Entrega Contínua (CI/CD)

A esteira automatizada executa as seguintes etapas estruturais a cada alteração enviada ao repositório:
1. **Checkout e Validação:** Varredura do código e verificação da integridade do contexto de build e do `Dockerfile`.
2. **Autenticação Segurada:** Conexão criptografada com o Container Registry da Magalu Cloud utilizando os segredos injetados no repositório (`MAGALU_REGISTRY_USERNAME` e `MAGALU_REGISTRY_PASSWORD`).
3. **Build e Push:** Construção da imagem otimizada e envio para o repositório privado na nuvem.
4. **Deploy no Cluster:** Atualização controlada dos Pods no cluster K3s utilizando a política de pull sempre atualizada (`imagePullPolicy: Always`).

---

## 🛠️ Tecnologias Empregadas

* **Linguagem & Framework:** Python 3.11, FastAPI, Uvicorn 
* **Infraestrutura Cloud:** Magalu Cloud (VMs Ubuntu, Container Registry)
* **Orquestração:** Kubernetes (K3s), `kubectl`
* **Automação de Build:** GitHub Actions, Docker Buildx 

---

## 🚀 Execução e Testes Rápidos

### 1. Validação Local
Para subir a aplicação localmente para testes rápidos de contrato:
```bash
docker build -t move-tech-orders-api:local .
docker run --rm --name move-tech-orders-api -p 8000:8000 move-tech-orders-api:local
```
Em seguida, valide o endpoint de saúde:
```bash
curl -i http://127.0.0.1:8000/health
```

### 2. Endpoints Principais na Nuvem
Após a conclusão do deploy no cluster K3s da Magalu Cloud, a aplicação fica acessível através do IP público da VM provisionada. Os principais endpoints são:
* **Health Check:** `http://IP_PUBLICO_DA_VM/health`
* **Documentação Interativa (Swagger UI):** `http://IP_PUBLICO_DA_VM/docs`
