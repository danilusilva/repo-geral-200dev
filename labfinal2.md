# Laboratório Final 3 de Red Hat OpenShift — Enunciados (8 horas)

> **Curso:** 200DEV
> **Carga horária:** 8 horas (480 min de atividade, com 1 hora de almoço fora da carga)
> **Formato:** prático, individual, em cluster compartilhado
> **Versão de referência do cluster:** OpenShift 4.22
> **Cenário:** Agenda de Salas (aplicação `agenda-web`)

> [!NOTE]
> Este documento contém apenas os enunciados. Cada tarefa diz **o que** deve ser entregue e **como saber** que ela está concluída. **Como fazer é com você.**

---

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Cronograma](#2-cronograma)
3. [Bloco 1 — Acesso, CLI e console](#3-bloco-1--acesso-cli-e-console-08300915)
4. [Bloco 2 — Arquitetura do cluster e Operators](#4-bloco-2--arquitetura-do-cluster-e-operators-09301010)
5. [Bloco 3 — Cargas de trabalho e diagnóstico](#5-bloco-3--cargas-de-trabalho-e-diagnóstico-10101050)
6. [Bloco 4 — Segurança e isolamento](#6-bloco-4--segurança-e-isolamento-10501130)
7. [Bloco 5 — Imagens e builds](#7-bloco-5--imagens-e-builds-12301310)
8. [Bloco 6 — Services, Routes, armazenamento e templates](#8-bloco-6--services-routes-armazenamento-e-templates-13251350)
9. [Bloco 7 — Observabilidade e diagnóstico](#9-bloco-7--observabilidade-e-diagnóstico-13501415)
10. [Bloco 8 — CI com OpenShift Pipelines](#10-bloco-8--ci-com-openshift-pipelines-14151515)
11. [Bloco 9 — GitOps e estratégias de deploy](#11-bloco-9--gitops-e-estratégias-de-deploy-15151615)
12. [Desafio final — Plantão de incidentes](#12-desafio-final--plantão-de-incidentes-16151700)
13. [Apêndice — Referência rápida de nomes](#apêndice--referência-rápida-de-nomes)

---

## 1. Visão geral

### 1.1 Objetivo

Ao final do laboratório, você deverá:

1. Autenticar-se no cluster, usar a CLI `oc` e navegar pelo console.
2. Explicar a arquitetura do cluster (nós, Cluster Operators e Operators).
3. Criar, escalar e diagnosticar cargas de trabalho.
4. Aplicar isolamento e segurança com RBAC, ServiceAccounts, UIDs, SCC e Secrets.
5. Gerar uma imagem dentro do cluster a partir de um Dockerfile.
6. Expor aplicações com Services e Routes (HTTP e TLS) e usar armazenamento persistente.
7. Diagnosticar o cluster com eventos, métricas, logs e ferramentas `oc adm`.
8. Construir um pipeline de CI com OpenShift Pipelines (Tekton).
9. Entregar com GitOps (OpenShift GitOps / Argo CD), promover e reverter versões.
10. Resolver incidentes em um cenário de plantão.

### 1.2 Escopo

| | Conteúdo |
|---|---|
| ✅ **Dentro do escopo** (somente OpenShift) | Módulos **05** (Fundamentos da Administração do Red Hat OpenShift) e **09** (DevOps e CI/CD no Red Hat OpenShift), nas partes que tratam do OpenShift e de seus componentes. |
| ❌ **Fora do escopo** | Virtualização (módulo 06), Ansible (módulo 07), Linux, RHEL, redes e Podman (módulos 01 a 04), cultura DevOps (módulo 08), supply chain, SBOM, assinatura de imagens e RHACS. |

### 1.3 Pré-requisitos

| Item | Detalhe |
|---|---|
| **Acesso ao cluster** | Usuário e token ou SSO fornecidos pelo instrutor. Permissão para criar projetos, ou projetos pré-criados pelo instrutor. |
| **CLI `oc`** | Versão compatível com o cluster. Disponível em **Help → Command Line Tools** no console. |
| **CLI `tkn`** | Tekton CLI, usada no Bloco 8. |
| **CLI `argocd`** | Argo CD CLI, usada no Bloco 9. |
| **Git e conta no GitHub** | Para fazer fork dos repositórios `lab3-openshift-app` e `lab3-openshift-config`. |
| **Navegador** | Acesso ao console web do cluster. |
| **Editor de texto** | Para criar os arquivos YAML pedidos nos blocos 8 e 9. |

### 1.4 Convenções

| Marcador | Significado |
|---|---|
| `<usuario>` | Seu identificador na turma (exemplo: `aluno01`). Use em todos os nomes de projetos. |
| `<REGISTRY>` | Endereço do registry de imagens indicado pelo instrutor. |
| `<SEU-USUARIO-GITHUB>` | Seu usuário no GitHub. |

- **Projetos:** `<usuario>-dev` e `<usuario>-prod`. O projeto de incidentes é `<usuario>-plantao`, criado pelo instrutor no Desafio.
- Os nomes de recursos dados nos enunciados devem ser usados **exatamente** como estão escritos.
- Os comandos da aula são executados em **PowerShell (Windows)**.

### 1.5 Repositórios de partida

| Repositório | Conteúdo | Modelo |
|---|---|---|
| `lab3-openshift-app` | Aplicação com um `index.html` (texto **versão 1**) e um `Dockerfile` que parte de `registry.access.redhat.com/ubi9/nginx-126`. A aplicação escuta na porta **8080**. | <https://github.com/phximenes/lab3-openshift-app> |
| `lab3-openshift-config` | Manifestos Kustomize, com `base/` (Deployment, Service e Route de `agenda-web`) e `overlays/dev` e `overlays/prod`. | <https://github.com/phximenes/lab3-openshift-config> |

> [!IMPORTANT]
> Faça o fork dos dois **antes do Bloco 5**. Os forks devem ser **públicos**, porque o build, o pipeline e o Argo CD leem os repositórios sem credenciais.

### 1.6 Regras

- Trabalho individual. Consulte a documentação oficial do OpenShift, do OpenShift Pipelines e do OpenShift GitOps à vontade.
- Não use credenciais de outros alunos nem de arquivos da turma.
- **Não altere SCC, RBAC de cluster ou configurações do operador.** Se algo do cluster estiver quebrado, avise o instrutor.
- Entregue as respostas no arquivo **`relatorio-<usuario>.md`**, que você cria na sua pasta de trabalho. Cada tarefa tem o seu item no relatório.

---

## 2. Cronograma

| Horário | Duração | Atividade |
|---|---:|---|
| 08:00–08:30 | 30 min | Abertura e checagem do ambiente |
| 08:30–09:15 | 45 min | **Bloco 1:** Acesso, CLI `oc` e console |
| 09:15–09:30 | 15 min | ☕ Pausa |
| 09:30–10:10 | 40 min | **Bloco 2:** Arquitetura do cluster e Operators |
| 10:10–10:50 | 40 min | **Bloco 3:** Cargas de trabalho e diagnóstico |
| 10:50–11:30 | 40 min | **Bloco 4:** Segurança e isolamento |
| 11:30–12:30 | 60 min | 🍽️ Almoço (fora da carga horária) |
| 12:30–13:10 | 40 min | **Bloco 5:** Imagens e builds |
| 13:10–13:25 | 15 min | ☕ Pausa |
| 13:25–13:50 | 25 min | **Bloco 6:** Services, Routes, armazenamento e templates |
| 13:50–14:15 | 25 min | **Bloco 7:** Observabilidade e diagnóstico do cluster |
| 14:15–15:15 | 60 min | **Bloco 8:** CI com OpenShift Pipelines |
| 15:15–16:15 | 60 min | **Bloco 9:** GitOps e estratégias de deploy |
| 16:15–17:00 | 45 min | **Desafio final:** plantão de incidentes e encerramento |

**Total de atividade:** 480 min (8 horas).

---

## 3. Bloco 1 — Acesso, CLI e console (08:30–09:15)

> 🎯 **Objetivo:** autenticar-se, criar seu projeto e localizar informações da API e do console.

### Tarefa 1.1 — Projeto de desenvolvimento

Crie o projeto `<usuario>-dev`, com o nome de exibição **`Agenda <usuario> dev`**, e deixe-o ativo.

| | |
|---|---|
| 📦 **Entrega** | No relatório, a saída que mostra o projeto ativo. |
| ✅ **Critério de aceite** | O projeto `<usuario>-dev` existe e está selecionado como projeto atual. |

### Tarefa 1.2 — Descobrir a API

**Sem consultar a documentação na web**, use a própria CLI para responder:

1. Qual é o grupo de API do recurso **Route**?
2. Quais são os três valores aceitos para a **terminação TLS** de uma Route?
3. Qual é o significado do campo **`type`** de um Service? Qual é o valor padrão?

| | |
|---|---|
| 📦 **Entrega** | As três respostas no relatório. |
| ✅ **Critério de aceite** | As respostas coincidem com a saída da CLI. |

### Tarefa 1.3 — Console

No console, mostre como encontrar:

1. A visualização **Topology** do projeto `<usuario>-dev`, na perspectiva **Developer**.
2. O **download da CLI `oc`** compatível com a versão do cluster.
3. A definição do recurso **Deployment** no **API Explorer**, com a versão de API listada.

| | |
|---|---|
| 📦 **Entrega** | No relatório, uma frase para cada item, com o caminho de menus que você usou. |
| ✅ **Critério de aceite** | Os três caminhos estão corretos. |

---

## 4. Bloco 2 — Arquitetura do cluster e Operators (09:30–10:10)

> 🎯 **Objetivo:** ler o estado do cluster e dos Operators.

### Tarefa 2.1 — Nós

Liste os nós do cluster com os papéis (**control plane** e **worker**).

| | |
|---|---|
| 📦 **Entrega** | O número de nós de cada papel e o nome de um nó worker. |
| ✅ **Critério de aceite** | Os números batem com a saída da CLI. |

### Tarefa 2.2 — Saúde dos Cluster Operators

Verifique os Cluster Operators do cluster.

| | |
|---|---|
| 📦 **Entrega** | A lista dos operadores com `DEGRADED=True`, ou a frase **"nenhum degradado"**. |
| ✅ **Critério de aceite** | A resposta corresponde à saída do cluster no momento da verificação. Se algum operador estiver degradado, descreva o que aparece na coluna de mensagem, **sem tentar corrigi-lo**. |

### Tarefa 2.3 — Pools de máquinas e Operators instalados

Verifique o estado dos MachineConfigPools **`master`** e **`worker`**, e dos Operators **OpenShift Pipelines** e **OpenShift GitOps**.

| | |
|---|---|
| 📦 **Entrega** | O valor de `UPDATED` de cada pool e a fase (`PHASE`) dos dois Operators. |
| ✅ **Critério de aceite** | Os quatro valores batem com a saída da CLI. |

### Questão 2.4

Qual é a diferença entre um **Node** e uma **Machine**? Responda em **até três frases** no relatório.

| | |
|---|---|
| ✅ **Critério de aceite** | A resposta diferencia o objeto do Kubernetes da descrição de infraestrutura do OpenShift. |

---

## 5. Bloco 3 — Cargas de trabalho e diagnóstico (10:10–10:50)

> 🎯 **Objetivo:** criar pods e Deployments, escalar, testar a autorrecuperação e diagnosticar falhas comuns.

### Tarefa 3.1 — Pod avulso

Crie um pod chamado **`relogio-agenda`** no projeto `<usuario>-dev`, com a imagem `registry.access.redhat.com/ubi9/ubi-minimal`.

Requisitos do pod:

- Deve imprimir a linha **`agenda pronta`**.
- Deve continuar em execução por **pelo menos dez minutos**.
- **Não** deve reiniciar sozinho depois de terminar.

Com o pod em execução, confirme a mensagem nos logs e rode `hostname` dentro dele.

| | |
|---|---|
| 📦 **Entrega** | A linha que aparece nos logs e o resultado de `hostname`. |
| ✅ **Critério de aceite** | O pod está com o nome exato pedido, a mensagem aparece nos logs e o `hostname` retorna o nome do pod. |

### Tarefa 3.2 — Deployment e autorrecuperação

Crie o Deployment **`vitrine`** com a imagem `registry.access.redhat.com/ubi9/nginx-126:latest` e **três réplicas**. Apague um dos pods e observe o resultado.

| | |
|---|---|
| 📦 **Entrega** | O nome do pod apagado, o nome do pod que apareceu no lugar e a contagem de réplicas depois da remoção. |
| ✅ **Critério de aceite** | O Deployment volta a ter três réplicas disponíveis, com um pod novo. |

### Tarefa 3.3 — Diagnóstico de imagem

Crie um Deployment chamado **`vitrine-antiga`** com a imagem `registry.access.redhat.com/ubi9/nginx-126:versao-antiga`. Observe o estado do pod e os eventos.

| | |
|---|---|
| 📦 **Entrega** | O estado final do pod e a mensagem de erro dos eventos (copie a frase relevante). **Depois, remova o Deployment.** |
| ✅ **Critério de aceite** | A entrega identifica a causa exata e o Deployment foi removido. |

### Tarefa 3.4 — Diagnóstico de reinício

Crie um pod chamado **`instavel`**, com a imagem `registry.access.redhat.com/ubi9/ubi-minimal`, que:

- imprime **`iniciando`**;
- termina com **código de saída 4**;
- tem política de reinício **`Always`**.

Espere até o pod entrar em **`CrashLoopBackOff`**.

| | |
|---|---|
| 📦 **Entrega** | O código de saída que aparece na seção do **último estado** do container, o **número de reinícios** e a frase que aparece nos **logs da execução anterior**. **Depois, remova o pod.** |
| ✅ **Critério de aceite** | Os três dados correspondem ao pod criado. |

### Tarefa 3.5 — Acesso local

Crie um encaminhamento de porta local do Deployment `vitrine` para a porta **9100** do seu computador, apontando para a porta **8080** do container. Com o encaminhamento ativo, acesse <http://localhost:9100> e confirme a resposta.

| | |
|---|---|
| 📦 **Entrega** | O código HTTP recebido. |
| ✅ **Critério de aceite** | Código **200**. |

### 🧹 Limpeza do bloco

- [ ] Remova o pod `relogio-agenda`.
- [ ] **Mantenha** o Deployment `vitrine` para os próximos blocos.

### ❓ Questões (Bloco 3)

1. Por que um pod avulso não se recupera sozinho, e um pod de Deployment se recupera?
2. Qual é a diferença entre `ImagePullBackOff` e `CrashLoopBackOff`, e qual informação você olha primeiro em cada caso?

---

## 6. Bloco 4 — Segurança e isolamento (10:50–11:30)

> 🎯 **Objetivo:** verificar permissões, criar uma identidade para a aplicação, confirmar o UID de execução e tratar um Secret.

### Tarefa 4.1 — Permissões

Verifique, no projeto `<usuario>-dev`:

1. Se você pode **criar Deployments**.
2. Se você pode **criar namespaces** no cluster.
3. Se você pode **ler Secrets** do namespace `openshift-gitops`.
4. Quais **RoleBindings** existem no seu projeto.

| | |
|---|---|
| 📦 **Entrega** | As quatro respostas no relatório. |
| ✅ **Critério de aceite** | A resposta de criação de Deployments é **"sim"**, e a de criação de namespaces é **"não"** (exceto se o instrutor avisar outra configuração da turma). A resposta do item 3 deve ser anotada como ela aparece. |

### Tarefa 4.2 — Identidade da aplicação

Crie uma ServiceAccount chamada **`agenda-sa`** no projeto `<usuario>-dev`. Faça com que o Deployment `vitrine` use essa identidade.

| | |
|---|---|
| 📦 **Entrega** | O nome da ServiceAccount que aparece no campo do Deployment. |
| ✅ **Critério de aceite** | O Deployment `vitrine` usa `agenda-sa`, e os pods recriados são executados com ela. |

### Tarefa 4.3 — UID e SCC

Para um pod do Deployment `vitrine`, verifique:

1. A **faixa de UIDs** do projeto.
2. A **SCC** aplicada ao pod.
3. O **UID efetivo** do processo principal.

| | |
|---|---|
| 📦 **Entrega** | Os três dados no relatório, e uma frase explicando **por que o UID não é zero**. |
| ✅ **Critério de aceite** | O UID pertence à faixa do projeto, a SCC é uma das restritivas, e a frase está correta. |

### Tarefa 4.4 — Segredo

Crie um Secret chamado **`conexao-agenda`** com as chaves **`usuario`** e **`senha`**, com valores de teste. Leia o Secret e decodifique o valor de `senha`.

| | |
|---|---|
| 📦 **Entrega** | Uma frase dizendo **por que base64 não é proteção**, e a confirmação de que o Secret foi removido ao final. |
| ✅ **Critério de aceite** | A frase está correta e o Secret **não existe mais** no fim do bloco. |

### 🧹 Limpeza do bloco

- [ ] **Mantenha** o Deployment `vitrine` e a ServiceAccount `agenda-sa`.
- [ ] Confirme que o Secret `conexao-agenda` foi removido (Tarefa 4.4).

### ❓ Questões (Bloco 4)

1. Qual é a diferença entre um usuário e uma ServiceAccount?
2. O que o papel `view` permite? O que o papel `edit` acrescenta?
3. Em que situação o uso de `anyuid` pode ser justificado, e como você limitaria o impacto?

---

## 7. Bloco 5 — Imagens e builds (12:30–13:10)

> 🎯 **Objetivo:** construir a imagem `agenda` dentro do cluster a partir do Dockerfile do repositório, acompanhar o build e entender tag e digest.

### Tarefa 5.1 — BuildConfig com estratégia Docker

Crie um BuildConfig chamado **`agenda`** no projeto `<usuario>-dev`, que:

- usa como fonte o **seu fork** de `lab3-openshift-app`;
- usa a estratégia **Docker**, com o Dockerfile do repositório;
- publica a imagem na ImageStream **`agenda`**, com a tag **`v1`**.

Inicie o build e acompanhe os logs até o fim.

| | |
|---|---|
| 📦 **Entrega** | O nome do build concluído e o status final. |
| ✅ **Critério de aceite** | O build **`agenda-1`** está **`Complete`**, e a ImageStream `agenda` tem a tag `v1`. |

### Tarefa 5.2 — Gatilhos

Descreva o BuildConfig e identifique os **gatilhos** configurados. Dispare um novo build.

| | |
|---|---|
| 📦 **Entrega** | A lista de gatilhos e a identificação do novo build. |
| ✅ **Critério de aceite** | O novo build termina com `Complete`. A resposta lista os gatilhos reais do BuildConfig. |

### Tarefa 5.3 — Tag e digest

Obtenha o **digest** (`sha256:...`) da tag `v1` na ImageStream `agenda`.

| | |
|---|---|
| 📦 **Entrega** | O digest e uma frase explicando por que ele é mais reprodutível que uma tag. |
| ✅ **Critério de aceite** | O digest é obtido **da ImageStream**, não copiado de outro lugar, e a frase está correta. |

### Questão 5.4

Quando você escolheria **S2I** em vez da estratégia **Docker**? Use a sua experiência com a agenda como base. Responda em **até três frases**.

---

## 8. Bloco 6 — Services, Routes, armazenamento e templates (13:25–13:50)

> 🎯 **Objetivo:** expor a aplicação com HTTP e TLS, anexar armazenamento persistente e ler um template.

### Tarefa 6.1 — Route HTTP

1. Crie um Service chamado **`vitrine`** para o Deployment `vitrine`, com a porta **8080** (o Service deve selecionar os pods pela **mesma label** do Deployment).
2. Exponha esse Service por uma Route HTTP, com o nome **`vitrine`**.
3. Acesse o hostname da Route.

| | |
|---|---|
| 📦 **Entrega** | O hostname e o código HTTP recebido. |
| ✅ **Critério de aceite** | Código **200** e a página do nginx. |

### Tarefa 6.2 — Route com TLS

Crie uma Route com o nome **`vitrine-tls`**, que:

- termina o TLS na borda (**`edge`**);
- **redireciona** o tráfego HTTP para HTTPS;
- aponta para o mesmo Service de `vitrine`.

| | |
|---|---|
| 📦 **Entrega** | A terminação e a política de HTTP da Route, copiadas da saída da CLI. |
| ✅ **Critério de aceite** | A Route existe com terminação `edge` e redirecionamento configurado. |

### Tarefa 6.3 — Armazenamento persistente

Anexe ao Deployment `vitrine` um volume persistente com:

| Atributo | Valor |
|---|---|
| Tamanho | **2Gi** |
| Nome do PVC | **`arquivos-agenda-pvc`** |
| Ponto de montagem | **`/opt/app-root/src/arquivos`** |

> [!WARNING]
> Como o volume é **ReadWriteOnce**, reduza o Deployment a **uma réplica** enquanto anexa o volume e **restaure três réplicas** ao fim da tarefa.

Verifique o estado do PVC.

| | |
|---|---|
| 📦 **Entrega** | O estado do PVC e o caminho de montagem visto no Deployment. |
| ✅ **Critério de aceite** | O PVC está **`Bound`**. Se estiver `Pending`, descreva a causa a partir da seção de eventos (**sem alterar o cluster**). |

### Tarefa 6.4 — Template

Liste os parâmetros do template **`postgresql-persistent`** do namespace `openshift`. **Não aplique o template.**

| | |
|---|---|
| 📦 **Entrega** | O nome do parâmetro de tamanho do volume e o valor padrão dele. |
| ✅ **Critério de aceite** | Os dois dados batem com a saída da CLI. |

### ❓ Questões (Bloco 6)

1. Qual é a diferença entre um Service e uma Route?
2. Qual é a relação entre PV, PVC e StorageClass?
3. O que é um template, e quando ele é útil?

---

## 9. Bloco 7 — Observabilidade e diagnóstico (13:50–14:15)

> 🎯 **Objetivo:** usar métricas, eventos, logs e ferramentas `oc adm` para diagnosticar o cluster e a aplicação.

### Tarefa 7.1 — Consumo de recursos

Relate:

- o **pod** do projeto `<usuario>-dev` com **maior consumo de memória**;
- o **nó** com **maior consumo de CPU**.

| | |
|---|---|
| 📦 **Entrega** | Os dois nomes e os valores de consumo que a CLI mostrou. |
| ✅ **Critério de aceite** | Os nomes e valores batem com a saída de `oc adm top`. |

### Tarefa 7.2 — Eventos de aviso

Liste os eventos do tipo **Warning** do projeto `<usuario>-dev`. Se a lista estiver vazia, gere um evento de aviso com um pod de teste, observe-o e remova o pod.

| | |
|---|---|
| 📦 **Entrega** | O número de eventos Warning e a mensagem de um deles. |
| ✅ **Critério de aceite** | O relatório traz pelo menos um evento real de Warning. |

### Tarefa 7.3 — Métrica no console

Na perspectiva **Administrator**, abra **Observe → Metrics** e consulte o número de réplicas disponíveis dos Deployments do projeto `<usuario>-dev`, usando a métrica:

```
kube_deployment_status_replicas_available
```

| | |
|---|---|
| 📦 **Entrega** | O valor da série do Deployment `vitrine`. |
| ✅ **Critério de aceite** | O valor é compatível com a Tarefa 3.2 (**três réplicas**). |

### Tarefa 7.4 — Logs do nó e inspeção (com o instrutor)

Com acompanhamento do instrutor:

1. Colete as últimas linhas dos logs do serviço **kubelet** de um nó worker.
2. Gere a coleta de **inspeção** do projeto `<usuario>-dev` em uma pasta local.

| | |
|---|---|
| 📦 **Entrega** | Três linhas dos logs e o nome da pasta gerada. |
| ✅ **Critério de aceite** | As linhas são do serviço pedido e a pasta contém os recursos do projeto. |

### ❓ Questões (Bloco 7)

1. Quando você usaria `oc adm top` e quando usaria o console de métricas?
2. Para que serve o `must-gather`, e quem costuma receber o resultado?
3. Qual é a diferença entre um evento Normal e um evento Warning?

---

## 10. Bloco 8 — CI com OpenShift Pipelines (14:15–15:15)

> 🎯 **Objetivo:** construir um pipeline que clona o repositório da aplicação, constrói a imagem com `buildah`, publica no registry e registra o digest.

### Tarefa 8.1 — Ambiente de CI

Confirme que:

1. O Operator **OpenShift Pipelines** está **`Succeeded`**;
2. Os pods do namespace **`openshift-pipelines`** estão **`Running`**;
3. A ServiceAccount **`pipeline`** existe no projeto `<usuario>-dev`.

| | |
|---|---|
| 📦 **Entrega** | Os três resultados no relatório. |
| ✅ **Critério de aceite** | Os três itens estão confirmados. Se a ServiceAccount não existir, crie-a e avise o instrutor. |

### Tarefa 8.2 — Projeto de produção e credencial do registry

1. Crie o projeto **`<usuario>-prod`**, com o nome de exibição **`Agenda <usuario> prod`**.
2. No projeto `<usuario>-dev`, crie um Secret do tipo **`docker-registry`**, com o nome **`registry-agenda`**, apontando para o `<REGISTRY>`.
3. Vincule o Secret à ServiceAccount `pipeline`, para uso em **pull** e em **mount**.

| | |
|---|---|
| 📦 **Entrega** | A seção de `secrets` da ServiceAccount `pipeline`, em YAML. |
| ✅ **Critério de aceite** | `registry-agenda` aparece entre os secrets vinculados à ServiceAccount `pipeline`. |

### Tarefa 8.3 — Recursos do pipeline

Crie no projeto `<usuario>-dev` os recursos abaixo, **em arquivos YAML**.

#### PVC

| Atributo | Valor |
|---|---|
| Nome | **`fonte-agenda-pvc`** |
| Modo de acesso | **`ReadWriteOnce`** |
| Tamanho | **1Gi** |

#### Pipeline `agenda-pipeline`

| Elemento | Especificação |
|---|---|
| **Parâmetros de entrada** | `git-url` (string) e `image` (string) |
| **Workspace** | `source` |
| **Resultado** | `image-digest`, com o valor vindo do resultado `IMAGE_DIGEST` da task `build` |

**Tasks (nesta ordem):**

| # | Nome | Task referenciada | Resolver | Parâmetros | Workspace | Dependência |
|---|---|---|---|---|---|---|
| 1 | **`clone`** | `git-clone` (namespace `openshift-pipelines`) | cluster resolver | `git-url` → `url` | `source` → `output` | — |
| 2 | **`build`** | `buildah` (namespace `openshift-pipelines`) | cluster resolver | `image` → `IMAGE` | `source` | Só roda **depois de `clone`** |

Aplique os recursos e descreva o pipeline com a CLI.

| | |
|---|---|
| 📦 **Entrega** | Os dois arquivos YAML no relatório (ou o caminho deles) e a saída do `describe`. |
| ✅ **Critério de aceite** | O pipeline existe, a task `build` depende de `clone`, e os dois recursos foram aplicados sem erro. |

### Tarefa 8.4 — Execução

Execute o pipeline `agenda-pipeline` no projeto `<usuario>-dev`, com:

| Entrada | Valor |
|---|---|
| `git-url` | O seu fork de `lab3-openshift-app` |
| `image` | `<REGISTRY>/<usuario>/agenda:v1` |
| Workspace `source` | Ligado ao PVC `fonte-agenda-pvc` |

Acompanhe os logs até o fim.

| | |
|---|---|
| 📦 **Entrega** | O nome da execução (PipelineRun) e o status final. |
| ✅ **Critério de aceite** | A execução termina com **`Succeeded`**. |

### Tarefa 8.5 — Digest

Localize o resultado **`image-digest`** da última execução e registre-o.

| | |
|---|---|
| 📦 **Entrega** | O digest `sha256:...`. |
| ✅ **Critério de aceite** | O digest é o do **resultado da execução**, e não o da tag `v1` obtida no Bloco 5. *(Os dois podem ser iguais; registre o que a execução mostrou.)* |

### Tarefa 8.6 — Console

Na perspectiva **Developer**, abra a execução no console, em **Pipelines**, e confira que o resultado é o mesmo.

| | |
|---|---|
| 📦 **Entrega** | Uma frase dizendo onde no console você viu os logs de cada task. |

### Questão 8.7 (discussão)

Descreva, em **até cinco frases**, o caminho desde um `git push` no repositório até a criação de um PipelineRun, quando o pipeline é disparado por **Triggers** e **Pipelines as Code**.

### ❓ Questões (Bloco 8)

1. Qual é a diferença entre uma Task e um Pipeline? E entre TaskRun e PipelineRun?
2. Como o resultado de uma task é usado por outra?
3. Por que as credenciais do registry ficam na ServiceAccount, e não nos steps?
4. Por que o CI não deve fazer deploy direto em produção?

---

## 11. Bloco 9 — GitOps e estratégias de deploy (15:15–16:15)

> 🎯 **Objetivo:** entregar a aplicação com OpenShift GitOps, observar a reconciliação, promover por pull request e reverter pelo Git.

### Tarefa 9.1 — Verificação do GitOps

1. Confirme que o Operator **OpenShift GitOps** está **`Succeeded`**.
2. Descubra o endereço do servidor do Argo CD.
3. Faça login pelo **SSO**.

| | |
|---|---|
| 📦 **Entrega** | A versão do cliente e do servidor do Argo CD que o login mostrou. |
| ✅ **Critério de aceite** | O login funciona. |

### Tarefa 9.2 — Namespaces para o Argo CD

Marque os projetos `<usuario>-dev` e `<usuario>-prod` com o rótulo:

```
argocd.argoproj.io/managed-by=openshift-gitops
```

| | |
|---|---|
| 📦 **Entrega** | A saída do `--show-labels` dos dois namespaces. |
| ✅ **Critério de aceite** | Os dois namespaces têm o rótulo. |

### Tarefa 9.3 — Configuração do ambiente de desenvolvimento

No seu fork de `lab3-openshift-config`:

1. Altere `overlays/dev/kustomization.yaml` para usar a imagem **`<REGISTRY>/<usuario>/agenda`** com a tag **`v1`**.
   > A entrada de `images` **já existe** nos dois overlays; **ajuste-a** em vez de criar outra.
2. Faça o mesmo em `overlays/prod`.
3. Faça commit e push.
4. Valide os dois overlays localmente com o **Kustomize**.

| | |
|---|---|
| 📦 **Entrega** | A confirmação de que os dois overlays renderizam, e o hash do commit. |
| ✅ **Critério de aceite** | Os dois renderizam sem erro, e a imagem nos manifestos é a pedida. |

### Tarefa 9.4 — Application de desenvolvimento

Crie a Application **`agenda-dev`** no namespace **`openshift-gitops`**. Ela deve:

| Configuração | Valor |
|---|---|
| **Origem** | Seu fork de `lab3-openshift-config`, branch **`main`**, caminho **`overlays/dev`** |
| **Destino** | Cluster local, projeto **`<usuario>-dev`** |
| **Sincronização** | Automática, com **remoção de recursos que saíram do Git** (prune) e **reversão de alterações manuais** (self-heal) |

Sincronize a Application e confirme o estado.

| | |
|---|---|
| 📦 **Entrega** | O estado de sincronização e de saúde da Application. |
| ✅ **Critério de aceite** | **`Synced`** e **`Healthy`**, e os recursos `agenda-web` existem no projeto de desenvolvimento. |

### Tarefa 9.5 — Drift

Altere o número de réplicas do Deployment **`agenda-web`** no projeto de desenvolvimento para **4**, e observe o que acontece.

| | |
|---|---|
| 📦 **Entrega** | O número de réplicas no fim do teste e uma frase explicando o motivo. |
| ✅ **Critério de aceite** | O número volta ao definido no Git, e a frase é correta. |

### Tarefa 9.6 — Nova versão

1. No seu fork de `lab3-openshift-app`, altere o `index.html` para mostrar **versão 2**. Faça commit e push.
2. Execute o pipeline `agenda-pipeline` com a imagem **`<REGISTRY>/<usuario>/agenda:v2`**. Registre o digest.
3. No seu fork de `lab3-openshift-config`, altere o overlay de desenvolvimento para a tag **`v2`** (ou para o digest). Faça commit e push.
4. Compare a diferença entre o Git e o cluster, sincronize a Application `agenda-dev` e confirme a imagem do Deployment.
5. Acesse a Route de desenvolvimento e confirme o texto **versão 2**.

| | |
|---|---|
| 📦 **Entrega** | O digest da versão 2, a imagem final do Deployment e a confirmação do texto. |
| ✅ **Critério de aceite** | O Deployment usa a versão 2 e a página mostra **versão 2**. |

### Tarefa 9.7 — Promoção para produção por pull request

1. Crie a Application **`agenda-prod`** a partir da `agenda-dev`, com o caminho **`overlays/prod`** e o destino **`<usuario>-prod`**. Sincronize.
2. No seu fork de `lab3-openshift-config`, crie a branch **`promocao-v2`**, altere o overlay de produção para a tag **`v2`** e abra um **pull request** para `main`.
3. Faça o **merge** do pull request e sincronize `agenda-prod`.

| | |
|---|---|
| 📦 **Entrega** | O link do pull request, o estado de `agenda-prod` e a quantidade de pods de produção. |
| ✅ **Critério de aceite** | `agenda-prod` está **`Synced`** e **`Healthy`**, com **três pods** usando a versão 2. |

### Tarefa 9.8 — Rollback pelo Git

Reverta, no Git, o **merge** do pull request de promoção de produção.

> [!TIP]
> O merge tem **dois pais**, então a reversão precisa indicar qual é a **linha principal**.

Faça push e sincronize `agenda-prod`.

| | |
|---|---|
| 📦 **Entrega** | O SHA do commit de reversão e o histórico de sincronização da Application. |
| ✅ **Critério de aceite** | A Route de produção volta a mostrar **versão 1**. |

### Tarefa 9.9 — Reversão manual

Com `agenda-dev` na versão 2, execute um **rollback manual** do Deployment `agenda-web` no projeto de desenvolvimento. Acompanhe o resultado e o estado da Application.

| | |
|---|---|
| 📦 **Entrega** | Uma frase explicando o que aconteceu com a versão do Deployment depois de alguns instantes. |
| ✅ **Critério de aceite** | A frase explica o papel do Git e da política de sincronização. |

### Tarefa 9.10 — Canary

Escreva, em um arquivo **`canary-agenda.yaml`** (**sem aplicar no cluster**), o trecho de uma Route chamada **`agenda-web`** que envia:

| Service | Peso |
|---|---:|
| `agenda-web` | **80%** |
| `agenda-web-v2` | **20%** |

| | |
|---|---|
| 📦 **Entrega** | O arquivo. |
| ✅ **Critério de aceite** | Os pesos somam 100, os dois Services estão corretos e o arquivo é YAML válido. |

### ❓ Questões (Bloco 9)

1. Por que a Application fica `OutOfSync` depois de uma alteração manual?
2. Qual é a diferença entre `prune` e `selfHeal`?
3. Por que o rollback recomendado é pelo Git?
4. Quando você escolheria `Recreate` em vez de `RollingUpdate`?

---

## 12. Desafio final — Plantão de incidentes (16:15–17:00)

> 🎯 **Objetivo:** resolver quatro incidentes, usando os conceitos dos blocos 1 a 9.

### 12.1 Regras

- Trabalho individual. Use a CLI e o console.
- Os incidentes estão no projeto **`<usuario>-plantao`**, criado pelo instrutor. Esse projeto **não é gerenciado pelo Argo CD**.
- **Não apague o projeto** nem recursos fora dos incidentes.
- Cada chamado tem um critério de aceite. Só considere o chamado resolvido quando o critério for atendido.
- **Tempo sugerido:** 7 minutos por chamado (28 min), mais 2 minutos de checagem final.
- ⚠️ **Não é permitido aumentar a cota do projeto.**

### 12.2 Chamados

#### 🚨 CH-01 — "A aplicação `plantao-api` aparece como não pronta"

| | |
|---|---|
| **Sintoma relatado** | O Deployment `plantao-api` tem pods em execução, mas nenhum deles fica pronto (`READY 0/1`). Os pods não reiniciam. |
| ✅ **Critério de aceite** | O pod de `plantao-api` está **`Running`** e **`Ready`**. |
| 💡 **Pista** | Compare a configuração de verificação de prontidão com a resposta real da aplicação. |

#### 🚨 CH-02 — "A Route `plantao-web` retorna 503"

| | |
|---|---|
| **Sintoma relatado** | A URL da Route `plantao-web` responde com *"Application is not available"*. |
| ✅ **Critério de aceite** | A URL da Route retorna código **200**. O nome da Route **não deve mudar**. |
| 💡 **Pista** | Compare o destino configurado na Route com os Services do projeto. |

#### 🚨 CH-03 — "O `plantao-fila` não inicia"

| | |
|---|---|
| **Sintoma relatado** | O Deployment `plantao-fila` tem um pod que não chega a `Running`. |
| ✅ **Critério de aceite** | O pod de `plantao-fila` está **`Running`** e **`Ready`**, e o Secret **`plantao-credenciais`** existe no projeto. |
| 💡 **Pista** | Leia os eventos do pod e confirme quais recursos ele precisa. |

#### 🚨 CH-04 — "O `plantao-lote` não cria todas as réplicas"

| | |
|---|---|
| **Sintoma relatado** | O Deployment `plantao-lote` pede 4 réplicas e tem menos pods em execução. Há mensagens de cota nos eventos. |
| ✅ **Critério de aceite** | Nenhum evento novo de cota excedida aparece para o Deployment depois da correção, e o número de pods em execução é igual ao número de réplicas configurado. **Os pods de todos os chamados precisam caber na cota do projeto.** |
| 💡 **Pista** | Leia a cota com a CLI e compare com os recursos pedidos pelos pods do projeto. |

### 12.3 Checagem final e fechamento (16:45–17:00)

Marque cada item no relatório:

- [ ] Projeto e acesso (Bloco 1)
- [ ] Pods e Deployment diagnosticados, com autorrecuperação observada (Bloco 3)
- [ ] RBAC, ServiceAccount e UID verificados (Bloco 4)
- [ ] Build com estratégia Docker concluído (Bloco 5)
- [ ] Route HTTP e TLS e PVC criados (Bloco 6)
- [ ] Eventos e métricas consultados (Bloco 7)
- [ ] Pipeline executado com o digest registrado (Bloco 8)
- [ ] `agenda-dev` e `agenda-prod` em `Synced` e `Healthy`, com promoção e rollback pelo Git (Bloco 9)
- [ ] CH-01 a CH-04 resolvidos

> [!NOTE]
> **Fechamento:** cada aluno conta, em até dois minutos, uma falha que resolveu e qual recurso foi decisivo. Entregue o **`relatorio-<usuario>.md`** ao instrutor.

---

## Apêndice — Referência rápida de nomes

> Compilado a partir dos enunciados acima, para consulta rápida. Os nomes devem ser usados **exatamente** como escritos.

### Projetos

| Projeto | Nome de exibição | Criado em |
|---|---|---|
| `<usuario>-dev` | `Agenda <usuario> dev` | Tarefa 1.1 |
| `<usuario>-prod` | `Agenda <usuario> prod` | Tarefa 8.2 |
| `<usuario>-plantao` | — (criado pelo instrutor) | Desafio |

### Recursos por bloco

| Bloco | Tipo | Nome | Destino final |
|---|---|---|---|
| 3 | Pod | `relogio-agenda` | 🗑️ Remover no fim do bloco |
| 3 | Deployment | `vitrine` | ✅ Manter |
| 3 | Deployment | `vitrine-antiga` | 🗑️ Remover na tarefa |
| 3 | Pod | `instavel` | 🗑️ Remover na tarefa |
| 4 | ServiceAccount | `agenda-sa` | ✅ Manter |
| 4 | Secret | `conexao-agenda` | 🗑️ Remover no fim do bloco |
| 5 | BuildConfig | `agenda` | — |
| 5 | ImageStream | `agenda` (tag `v1`) | — |
| 6 | Service | `vitrine` (porta 8080) | — |
| 6 | Route | `vitrine` (HTTP) | — |
| 6 | Route | `vitrine-tls` (edge + redirect) | — |
| 6 | PVC | `arquivos-agenda-pvc` (2Gi) | — |
| 8 | Secret | `registry-agenda` (docker-registry) | — |
| 8 | PVC | `fonte-agenda-pvc` (1Gi, RWO) | — |
| 8 | Pipeline | `agenda-pipeline` | — |
| 9 | Application | `agenda-dev` | — |
| 9 | Application | `agenda-prod` | — |
| 9 | Branch Git | `promocao-v2` | — |
| 9 | Arquivo | `canary-agenda.yaml` | 📄 Não aplicar |

### Imagens

| Uso | Imagem |
|---|---|
| Pods de teste | `registry.access.redhat.com/ubi9/ubi-minimal` |
| Deployment `vitrine` | `registry.access.redhat.com/ubi9/nginx-126:latest` |
| Deployment `vitrine-antiga` | `registry.access.redhat.com/ubi9/nginx-126:versao-antiga` |
| Pipeline v1 | `<REGISTRY>/<usuario>/agenda:v1` |
| Pipeline v2 | `<REGISTRY>/<usuario>/agenda:v2` |