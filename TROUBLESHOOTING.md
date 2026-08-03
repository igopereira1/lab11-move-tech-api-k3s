# Guia de Troubleshooting e Relato de Experiência: Deploy de API REST no K3s (Magalu Cloud)

Este documento registra os aprendizados, os obstáculos superados e o passo a passo prático para realizar o deploy de uma API REST conteinerizada em um cluster K3s na Magalu Cloud, contrastando a tentativa frustrada anterior com a abordagem simplificada e bem-sucedida de hoje.

---

## 1. Contexto e Histórico do Problema
* **Ontem:** Tentativa de seguir o laboratório padrão utilizando os múltiplos arquivos manifestos YAML separados (`namespace.yml`, `deployment.yml`, `service.yml`, `ingress.yml`) fornecidos pelo material didático. O processo resultou em falhas consecutivas, erros de configuração de portas (conflito do LoadBalancer com o Traefik) e problemas de rastreabilidade entre os arquivos.
* **Hoje:** Decisão de começar **literalmente do zero** (novo fork, recriação do cluster e consolidação de uma estratégia mais enxuta com um arquivo unificado `k8s/app.yaml`).

---

## 2. A Abordagem Vencedora: O Manifesto Único (`app.yaml`)
Em vez de gerenciar quatro arquivos separados, a estratégia bem-sucedida consistiu em unificar o **Deployment** e o **Service** em um único arquivo de manifesto (`k8s/app.yaml`), utilizando o tipo `LoadBalancer` na porta `8000` para validação direta e rápida.

### O que precisou ser ajustado no arquivo:
1. **Substituição da Imagem:** Substituir o placeholder genérico pela URL real gerada no Container Registry da Magalu Cloud na região `br-ne1`:
   `container-registry.br-ne1.magalu.cloud/cr_move_api/move-tech-orders-api:latest`
2. **Inclusão do `imagePullSecrets`:** Adição explícita do bloco de credenciais do registry dentro da especificação do pod para permitir que o K3s autentique e baixe a imagem privada:
   ```yaml
   spec:
     imagePullSecrets:
     - name: mgc-registry-secret
     containers:
     - name: orders-api
       image: container-registry.br-ne1.magalu.cloud/cr_move_api/move-tech-orders-api:latest
   ```

---

## 3. O Nó Crítico: O Mistério do `mgc-registry-secret`
Uma das maiores dúvidas do processo foi entender como o cluster e o Container Registry conversam. 

### A Dúvida:
> *"Será que apenas criando o Container Registry na Magalu Cloud o cluster já cria o `mgc-registry-secret` automaticamente?"*

### A Realidade Diagnóstica:
* O script de criação do cluster (`k3s.sh`) possui rotinas que *podem* tentar vincular o registry e gerar o secret automaticamente em alguns cenários.
* Porém, na prática do ambiente, o pod inicializou retorando o erro:
  `authorization failed: no basic auth credentials`
* **O Diagnóstico:** O secret gerado de forma automatizada pelo script ou não estava propagado corretamente para o namespace de trabalho, ou continha divergências de metadados. 
* **A Solução Definitiva:** Foi necessário **deletar o secret existente** e **recriá-lo manualmente via linha de comando (`kubectl`)** utilizando a CLI do Kubernetes para injetar de forma explícita o servidor, o usuário e a senha do Container Registry:
  ```bash
  kubectl delete secret mgc-registry-secret -n default
  
  kubectl create secret docker-registry mgc-registry-secret \
    --namespace default \
    --docker-server=container-registry.br-ne1.magalu.cloud \
    --docker-username='SEU_USUARIO_DO_REGISTRY' \
    --docker-password='SUA_SENHA_DO_REGISTRY'
  ```
* Com o secret recriado limpo e diretamente no namespace correto, o K3s finalmente conseguiu negociar a autenticação com o registry da Magalu Cloud.

---

## 4. Conclusão e Validação Final
Após o ajuste do manifesto e a recriação manual do secret, o rollout foi reiniciado:
```bash
kubectl rollout restart deployment/orders-api
```
E o resultado foi o status `1/1 Running` nos Pods e a resposta bem-sucedida do endpoint de saúde:
```bash
$ curl -i "http://201.23.2.147:8000/health"
HTTP/1.1 200 OK
{"status":"ok"}
```
O fluxo de ponta a ponta (Git ➔ GitHub Actions ➔ Container Registry ➔ K3s) foi validado com sucesso.
