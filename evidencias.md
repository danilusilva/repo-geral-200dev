# Lab 3 – OpenShift
 
## Bloco 1 – Projeto, rotas e ferramentas
 
### 1.1 – Criação do projeto e amostra de qual projeto está selecionado
 
```bash
oc get projects
```
 
```text
NAME              DISPLAY NAME             STATUS
cicd-devdn7                                Active
cicd-hmldn7                                Active
cicd-hmldn7-d                              Active
cicd-proddn7                               Active
danilusilva-dev   Agenda danilusilva dev   Active
```
 
```bash
oc project
```
 
```text
Using project "danilusilva-dev" on server "https://api.riopomba.aopatricio.com:6443".
```
 
### 1.2 – Grupo de API e terminações TLS
 
Ao analisar o YAML, o grupo de API é `route.openshift.io`, obtido com o comando:
 
```bash
oc api-resources | grep route
```
 
```text
grpcroutes                                                                                                                   gateway.networking.k8s.io/v1                  true         GRPCRoute
httproutes                                                                                                                   gateway.networking.k8s.io/v1                  true         HTTPRoute
adminpolicybasedexternalroutes        apbexternalroute                                                                       k8s.ovn.org/v1                                false        AdminPolicyBasedExternalRoute
egressrouters                                                                                                                network.operator.openshift.io/v1              true         EgressRouter
routes                                                                                                                       route.openshift.io/v1                         true         Route
```
 
**Possíveis terminações para o TLS:**
 
- Edge
- Passthrough
- Re-encrypt
O significado do campo `Type` é o determinador de como o serviço será exposto para o tráfego de rede. O valor padrão é `ClusterIP`.
 
### 1.3 – Web console
 
#### 1.3.1 – Topology
 
Acesse o web console → selecione o projeto → navegue para o menu **Workloads** → clique em **Topology**.
 
![alt text](image.png)
 
#### 1.3.2 – Download das ferramentas de linha de comando
 
Com o web console aberto → no canto superior direito, clique sobre o ícone de interrogação → **Command Line Tools** → realizar o download conforme o SO.
 
![alt text](image-1.png)
 
#### 1.3.3 – API Explorer
 
No web console, acesse **Home** → **API Explorer** → filtre por `Deployments`.
 
---
 
## Bloco 2 – Cluster
 
### 2.1 – Nodes
 
```bash
oc get nodes
```
 
```text
NAME               STATUS   ROLES                         AGE   VERSION
cluster-riopomba   Ready    control-plane,master,worker   20d   v1.35.9
```
 
### 2.2 – ClusterOperators
 
Nenhum degradado. Segue a lista dos clusteroperators:
 
```bash
oc get co
```
 
```text
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE   MESSAGE
authentication                             4.22.20   True        False         False      27h
baremetal                                  4.22.20   True        False         False      20d
cloud-controller-manager                   4.22.20   True        False         False      20d
cloud-credential                           4.22.20   True        False         False      20d
cluster-autoscaler                         4.22.20   True        False         False      20d
config-operator                            4.22.20   True        False         False      20d
console                                    4.22.20   True        False         False      20d
control-plane-machine-set                  4.22.20   True        False         False      20d
csi-snapshot-controller                    4.22.20   True        False         False      20d
dns                                        4.22.20   True        False         False      20d
etcd                                       4.22.20   True        False         False      20d
image-registry                             4.22.20   True        False         False      18d
ingress                                    4.22.20   True        False         False      20d
insights                                   4.22.20   True        False         False      20d
kube-apiserver                             4.22.20   True        False         False      20d
kube-controller-manager                    4.22.20   True        False         False      20d
kube-scheduler                             4.22.20   True        False         False      20d
kube-storage-version-migrator              4.22.20   True        False         False      20d
machine-api                                4.22.20   True        False         False      20d
machine-approver                           4.22.20   True        False         False      20d
machine-config                             4.22.20   True        False         False      20d
marketplace                                4.22.20   True        False         False      20d
monitoring                                 4.22.20   True        False         False      18d
network                                    4.22.20   True        False         False      20d
node-tuning                                4.22.20   True        False         False      20d
olm                                        4.22.20   True        False         False      20d
openshift-apiserver                        4.22.20   True        False         False      18d
openshift-controller-manager               4.22.20   True        False         False      18d
openshift-samples                          4.22.20   True        False         False      20d
operator-lifecycle-manager                 4.22.20   True        False         False      20d
operator-lifecycle-manager-catalog         4.22.20   True        False         False      20d
operator-lifecycle-manager-packageserver   4.22.20   True        False         False      20d
service-ca                                 4.22.20   True        False         False      20d
storage                                    4.22.20   True        False         False      20d
```
 
### 2.3 – MachineConfigPools e Operators
 
**Master e Worker:**
 
```bash
oc get mcp
```
 
```text
NAME     CONFIG                                             UPDATED   UPDATING   DEGRADED   MACHINECOUNT   READYMACHINECOUNT   UPDATEDMACHINECOUNT   DEGRADEDMACHINECOUNT   AGE
master   rendered-master-7bc8dcad30fcab860707bba8c3db5310   True      False      False      1              1                   1                     0                      20d
worker   rendered-worker-79cac6fec1d6b5ec375a0daca8b50fe5   True      False      False      0              0                   0                     0                      20d
```
 
**OpenShift Pipelines e OpenShift GitOps:**
 
```bash
oc get csv
```
 
```text
NAME                                      DISPLAY                       VERSION   RELEASE   REPLACES                                  PHASE
openshift-gitops-operator.v1.22.4         Red Hat OpenShift GitOps      1.22.4              openshift-gitops-operator.v1.22.3         Succeeded
openshift-pipelines-operator-rh.v1.24.3   Red Hat OpenShift Pipelines   1.24.3              openshift-pipelines-operator-rh.v1.24.2   Succeeded
```
 
### 2.4 – Node vs. Machine
 
A diferença entre o **Node** e uma **Machine** é que um node em Kubernetes é literalmente uma máquina de trabalho (VM) que executa os serviços necessários para rodar pods. Já a machine no OpenShift é a descrição declarativa da infraestrutura que o sistema utiliza para criar automaticamente o node funcional.
 
---
 
## Bloco 3 – Pods e troubleshooting
 
### 3.1 – Pod `relogio-agenda`
 
![alt text](image-4.png)
 
**Arquivo YAML:**
 
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: relogio-agenda
  namespace: danilusilva-dev
  labels:
    app: relogio-agenda
spec:
  restartPolicy: Never
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: relogio-agenda
      image: registry.access.redhat.com/ubi9/ubi-minimal
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "agenda pronta"
          sleep 600
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
```
 
### 3.2 – Deployment `vitrine`
 
```bash
oc get pods -n danilusilva-dev -l app=vitrine
```
 
```text
NAME                       READY   STATUS             RESTARTS      AGE
vitrine-86c4c8f846-bpr8k   0/1     Completed          4 (62s ago)   113s
vitrine-86c4c8f846-frn7p   0/1     CrashLoopBackOff   3 (60s ago)   113s
vitrine-86c4c8f846-nk7bw   0/1     Completed          3 (49s ago)   72s
```
 
```bash
oc delete vitrine-86c4c8f846-nk7bw pod -n danilusilva-dev
```
 
```text
error: the server doesn't have a resource type "vitrine-86c4c8f846-nk7bw"
```
 
```bash
oc delete pod vitrine-86c4c8f846-nk7bw -n danilusilva-dev
```
 
```text
pod "vitrine-86c4c8f846-nk7bw" deleted from danilusilva-dev namespace
```
 
```bash
oc get pods -n danilusilva-dev
```
 
```text
NAME                       READY   STATUS             RESTARTS      AGE
relogio-agenda             0/1     Completed          0             20m
vitrine-86c4c8f846-bpr8k   0/1     CrashLoopBackOff   4 (86s ago)   3m10s
vitrine-86c4c8f846-frn7p   0/1     CrashLoopBackOff   4 (75s ago)   3m10s
vitrine-86c4c8f846-rmp2p   0/1     CrashLoopBackOff   1 (10s ago)   18s
```
 
```bash
oc get deployment vitrine -n danilusilva-dev
```
 
```text
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
vitrine   0/3     3            0           3m29s
```
 
- **Pod apagado:** `vitrine-86c4c8f846-nk7bw`
- **Pod novo:** `vitrine-86c4c8f846-rmp2p`
- **Contagem após remoção:** 3 réplicas
### 3.3
 
![alt text](image-3.png)
 
### 3.4 – Pod `instavel`
 
```bash
oc describe pod instavel -n danilusilva-dev
```
 
```text
Name:             instavel
Namespace:        danilusilva-dev
Priority:         0
Service Account:  default
Node:             cluster-riopomba/172.20.36.90
Start Time:       Tue, 24 Nov 2026 21:09:51 -0300
Labels:           app=instavel
Annotations:      k8s.ovn.org/pod-networks:
                    {"default":{"ip_addresses":["10.128.1.128/23"],"mac_address":"0a:58:0a:80:01:80","gateway_ips":["10.128.0.1"],"routes":[{"dest":"10.128.0....
                  k8s.v1.cni.cncf.io/network-status:
                    [{
                        "name": "ovn-kubernetes",
                        "interface": "eth0",
                        "ips": [
                            "10.128.1.128"
                        ],
                        "mac": "0a:58:0a:80:01:80",
                        "default": true,
                        "dns": {}
                    }]
                  openshift.io/scc: restricted-v2
                  seccomp.security.alpha.kubernetes.io/pod: runtime/default
                  security.openshift.io/validated-scc-subject-type: user
Status:           Running
SeccompProfile:   RuntimeDefault
IP:               10.128.1.128
IPs:
  IP:  10.128.1.128
Containers:
  instavel:
    Container ID:  cri-o://d3ba487428bedb6475bd8762431abb67c30814a2e1f0e7d396dbaeab6487e7df
    Image:         registry.access.redhat.com/ubi9/ubi-minimal
    Image ID:      registry.access.redhat.com/ubi9/ubi-minimal@sha256:08d4c70f1baf6537a0728656cf7942d561e74a35916509d205b6519861266352
    Port:          <none>
    Host Port:     <none>
    Command:
      /bin/sh
      -c
    Args:
      echo "iniciando"
      exit 4
 
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    4
      Started:      Tue, 24 Nov 2026 21:09:59 -0300
      Finished:     Tue, 24 Nov 2026 21:09:59 -0300
    Ready:          False
    Restart Count:  1
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-g7smd (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       False
  ContainersReady             False
  PodScheduled                True
Volumes:
  kube-api-access-g7smd:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
    ConfigMapName:           openshift-service-ca.crt
    Optional:                false
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason          Age                From               Message
  ----     ------          ----               ----               -------
  Normal   Scheduled       2m37s              default-scheduler  Successfully assigned danilusilva-dev/instavel to cluster-riopomba
  Normal   AddedInterface  30s                multus             Add eth0 [10.128.1.128/23] from ovn-kubernetes
  Normal   Pulled          28s                kubelet            Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.883s (1.884s including waiting). Image size: 108681661 bytes.
  Normal   Pulling         26s (x2 over 29s)  kubelet            Pulling image "registry.access.redhat.com/ubi9/ubi-minimal"
  Normal   Pulled          24s                kubelet            Successfully pulled image "registry.access.redhat.com/ubi9/ubi-minimal" in 1.865s (1.865s including waiting). Image size: 108681661 bytes.
  Normal   Created         23s (x2 over 27s)  kubelet            Container created
  Normal   Started         23s (x2 over 27s)  kubelet            Container started
  Warning  BackOff         21s (x2 over 22s)  kubelet            Back-off restarting failed container instavel in pod instavel_danilusilva-dev(93be50bc-3acb-4734-8bdd-b4175c916af1)
```
 
```bash
oc logs instavel -n danilusilva-dev --previous
```
 
```text
iniciando
```
 
```bash
oc logs instavel -n danilusilva-dev --previous
```
 
```text
unable to retrieve container logs for cri-o://d3ba487428bedb6475bd8762431abb67c30814a2e1f0e7d396dbaeab6487e7df
```
 
```bash
oc delete pod instavel -n danilusilva-dev
```
 
```text
pod "instavel" deleted from danilusilva-dev namespace
```
 
### 3.5
 
![alt text](image-5.png)
 
**Pod deletado:**
 
![alt text](image-6.png)
 
#### Por que um pod avulso não se recupera sozinho, e um pod de Deployment se recupera?
 
O pod avulso não se recupera sozinho porque ele não possui um controlador de réplicas gerenciando o estado desejado. Já o pod de Deployment fica constantemente comparando o número de réplicas desejado com o número real em execução. O gerenciamento é realizado a partir do ReplicaSet.
 
#### Qual é a diferença entre ImagePullBackOff e CrashLoopBackOff, e qual informação você olha primeiro em cada caso?
 
**ImagePullBackOff**
 
- Ocorre antes do início do container, quando o cluster não consegue baixar a imagem do registry. Como experiência própria, coloquei a tag/nome errado e ocasionou `ImagePullBackOff`.
- **O que olhar primeiro:** os eventos do pod, para ler o motivo exato da falha ao baixar a imagem.
**CrashLoopBackOff**
 
- Significa que a imagem foi baixada, mas o processo existente dentro do container inicia e encerra repetidamente. Geralmente o ocasionador são erros na aplicação, configuração ausente ou dependência com falha.
- **O que olhar primeiro:** os logs do container e também o status do container, para visualizar o Exit Code e o motivo do encerramento.
---
 
## Bloco 4 – Segurança e permissões
 
### 4.1 – Permissões
 
```bash
oc auth can-i create deployments -n danilusilva-dev
```
 
```text
yes
```
 
```bash
oc auth can-i create namespaces
```
 
```text
Warning: resource 'namespaces' is not namespace scoped
 
no
```
 
```bash
oc auth can-i get secrets -n openshift-gitops
```
 
```text
no
```
 
```bash
oc get rolebindings -n danilusilva-dev
```
 
```text
NAME                        ROLE                                    AGE
admin                       ClusterRole/admin                       24h
openshift-pipelines-edit    ClusterRole/edit                        24h
pipelines-scc-rolebinding   ClusterRole/pipelines-scc-clusterrole   24h
system:deployers            ClusterRole/system:deployer             24h
system:image-builders       ClusterRole/system:image-builder        24h
system:image-pullers        ClusterRole/system:image-puller         24h
```
 
### 4.2 – Deployment YAML
 
![alt text](image-7.png)
 
### 4.3 – SCC e UID
 
- **Faixa de UIDs (`fsGroup`):** `1001640000`
- **SCC:**
  ![alt text](image-8.png)
- **UID efetivo:**
  ![alt text](image-9.png)
### 4.4 – Secrets e identidades
 
Visualizando no terminal o valor da secret:
 
```bash
oc get secret conexao-agenda -n danilusilva-dev -o jsonpath='{.data.senha}' | base64 -d && echo
```
 
```text
senhateste
```
 
Via web console, é possível visualizar na tela de **Secrets**.
 
**Frase:** Base64 não é proteção porque não é literalmente uma criptografia, mas apenas uma codificação reversível. Qualquer um com um decodificador pode reverter a transformação e ler o conteúdo original instantaneamente.
 
#### Qual é a diferença entre um usuário e uma ServiceAccount?
 
- Um **usuário** é uma identidade humana que acessa o cluster interativamente. Um exemplo somos nós, do curso, rodando comandos `oc` ou navegando via Web Console.
- Uma **ServiceAccount** é um objeto gerenciado como recurso nativo dentro do namespace. Ou seja, representa uma identidade de workload/aplicação e pode ser usada por Pods, Jobs, Deployments ou Pipelines.
#### O que o papel `view` permite? O que o papel `edit` acrescenta?
 
- O papel `view` permite a leitura da maioria dos recursos do projeto ou namespace. Um recurso que não é possível visualizar com `view` são as Secrets.
- O papel `edit` possui tudo aquilo que o papel `view` tem e acrescenta as operações de escrita sobre os recursos do dia a dia do projeto: criação, edição etc.
#### Em que situação o uso de `anyuid` pode ser justificado, e como você limitaria o impacto?
 
**Justificativa:** quando é necessário utilizar uma imagem de terceiros ou legada que exige explicitamente executar com um UID específico e não pode ser reconstruída ou ajustada imediatamente para rodar com um UID arbitrário definido no namespace pela SCC restritiva.
 
**Como limitar o impacto:**
 
- Escopo mínimo de identidade.
- Cuidado para não atribuir privilégios desnecessários.
- Isolamento de redes e recursos.
- Tratar o uso de `anyuid` como recurso temporário.
---
 
## Bloco 5 – Builds e imagens
 
### 5.1 – Build e ImageStream
 
![alt text](image-10.png)
 
**ImageStream com tag `v1`:**
 
![alt text](image-11.png)
 
### 5.2 – Gatilhos e novo build
 
Não há nenhum gatilho configurado.
 
**Identificação do novo build:** `agenda-3`
 
![alt text](image-12.png)
 
### 5.3 – Digest vs. tag
 
Digest obtido da ImageStream `agenda` (tag `v1`):
 
```bash
oc get imagestream agenda -n danilusilva-dev -o jsonpath='{.status.tags[?(@.tag=="v1")].items[0].image}{"\n"}'
```
 
```text
sha256:b6e08a4e1b7520936e7f4a08a98ecec01f14bfaff68d01092c39715fe06017ff
```
 
**Resposta:** Um digest (`sha256:...`) é um identificador criptográfico imutável vinculado exatamente ao conteúdo e às camadas daquela imagem específica, enquanto uma tag (como `v1`) é apenas um ponteiro mutável que pode ser sobrescrito por novos builds. Assim, o mesmo digest sempre implanta exatamente o mesmo artefato.
 
### 5.4 – S2I vs. Docker
 
Eu escolheria **S2I (Source-to-Image)** quando o repositório contiver apenas o código-fonte da aplicação, sem um Dockerfile pronto, e eu quiser que o próprio OpenShift gerencie a imagem base (builder image), a instalação das dependências e as boas práticas de segurança (como rodar sem privilégios de root).
 
No caso da aplicação `agenda`, usamos a estratégia **Docker** porque o repositório já trazia um Dockerfile explícito definindo cada passo e dependência da imagem.
 
Com S2I, a equipe não precisa manter Dockerfiles manualmente e ganha atualizações padronizadas da imagem base direto pelo cluster.
 
---
 
## Bloco 6 – Exposição, armazenamento e templates
 
### 6.1 – Route
 
Route criada, porém o Apache parece estar barrando o acesso. Segue a URL:
 
<http://vitrine-danilusilva-dev.apps.riopomba.aopatricio.com/>
 
### 6.2 – TLS
 
- **Terminação TLS (`spec.tls.termination`):** `edge`
- **Política de HTTP (`spec.tls.insecureEdgeTerminationPolicy`):** `Redirect`
### 6.3 – Armazenamento
 
- **PVC:** Bound, 2Gi, RWO, `local-path`.
- **Montagem:** `/opt/app-root/src/arquivos` aparece no Deployment.
- **Réplicas:** o Deployment está com 3 desejadas, mas só 2 prontas.
### 6.4 – Template
 
- **Parâmetro de tamanho do volume:** `VOLUME_CAPACITY`
- **Valor padrão:** `1Gi`
### Questões (Bloco 6)
 
#### 1. Service e Route
 
- O **Service** dá um IP e um nome DNS estáveis dentro do cluster e faz balanceamento entre os pods selecionados pelo seletor. Ele é acessado internamente, pelo menos no tipo padrão `ClusterIP`.
- A **Route** é um recurso do OpenShift que expõe um Service para fora do cluster, com um hostname público atendido pelo router. A Route aponta para um Service e não diretamente para os pods.
#### 2. PV, PVC e StorageClass
 
- O **PV** é o volume de armazenamento real no cluster.
- O **PVC** é o pedido de armazenamento feito por um usuário/aplicação (tamanho, modo de acesso). Ele é vinculado (*bound*) a um PV compatível, e os pods usam o PVC.
- A **StorageClass** define como e com qual provisionador os PVs são criados dinamicamente quando um PVC os solicita. Ela também define o `volumeBindingMode`, como o `WaitForFirstConsumer` da StorageClass `local-path`, que deixou o PVC `arquivos-agenda-pvc` em `Pending` até existir um pod consumidor (Tarefa 6.3).
#### 3. Template
 
É um conjunto de objetos Kubernetes/OpenShift (Deployment, Service, PVC etc.) em um único manifesto parametrizado, com valores como nome, senha e tamanho de volume que mudam a cada uso.
 
É útil para criar, de forma repetível, aplicações padronizadas (como um PostgreSQL) com `oc process` ou `oc new-app`, sem reescrever os YAMLs a cada vez.
 
---
 
## Bloco 7 – Observabilidade
 
### 7.1 – Consumo de recursos
 
**Pod com maior consumo de memória:**
 
```text
NAME                       CPU(cores)   MEMORY(bytes)   
vitrine-7cbb76cc4b-45tdv   0m           9Mi             
vitrine-7cbb76cc4b-gplgs   0m           9Mi             
vitrine-7cbb76cc4b-j8ss4   0m           9Mi 
```
 
**Nó com maior CPU:** `oc adm top nodes --sort-by=cpu` retornou `NAME               CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)   
cluster-riopomba   2228m        29%      28962Mi         30% `
 
### 7.2
- Eventos Warning no projeto danilusilva-dev: 10
- Exemplo (reason BackOff, pod/vitrine-58487f9c55-mpzz2):
  Back-off restarting failed container vitrine in pod vitrine-58487f9c55-mpzz2_danilusilva-dev(...)
- Causa: a imagem nginx-126 é S2I e, sem comando explícito, imprime a mensagem de uso e sai
  com código 0; corrigido com `nginx -g 'daemon off;'`.
 
### 7.3
- kube_deployment_status_replicas_available{deployment="vitrine"} = 3
- Caminho no console: Administrator → Observe → Metrics

### 7.4
- Nó usado: cluster-riopomba
- Comando: oc adm node-logs cluster-riopomba -u kubelet --tail=10
- Três linhas do log do kubelet (abreviadas):
  1. Nov 26 22:12:54.270521 cluster-riopomba kubenswrapper[13968]: I1126 22:12:54.270404 13968 generic.go:356] "Generic (PLEG): container finished" [...] exitCode=0
  2. Nov 26 22:12:54.271467 cluster-riopomba kubenswrapper[13968]: I1126 22:12:54.271177 13968 kubelet.go:2639] "SyncLoop (PLEG): event for pod" [...] "Type":"ContainerDied" [...]
  3. Nov 26 22:12:55.364639 cluster-riopomba kubenswrapper[13968]: I1126 22:12:55.364639 13968 kubelet.go:2639] "SyncLoop (PLEG): event for pod" [...] "Type":"ContainerStarted" [...]
- Pasta de inspeção gerada: inspecao-danilusilva-dev
- Observação: a inspeção terminou com Forbidden apenas em egressfirewalls, egressqoses
  e servicemonitors; os demais recursos do projeto foram coletados.

  ### ❓ Questões (Bloco 7)

**1. Quando você usaria `oc adm top` e quando usaria o console de métricas?**

Uso o `oc adm top` quando quero uma leitura rápida e pontual de CPU e memória de pods ou nós, direto na linha de comando. Uso o console de métricas (Observe → Metrics) quando preciso fazer consultas em PromQL, como o número de réplicas disponíveis de um Deployment, ou quando quero ver o histórico e a evolução dos valores ao longo do tempo.

**2. Para que serve o `must-gather`, e quem costuma receber o resultado?**

O `must-gather` serve para coletar dados de diagnóstico do cluster (recursos, logs e configurações dos Operators) em uma pasta, para que o problema possa ser analisado sem acesso direto ao cluster. O resultado costuma ser enviado ao suporte da Red Hat ou à equipe responsável pela plataforma. Na tarefa 7.4 usei o `oc adm inspect`, que faz uma coleta parecida, mas limitada a um projeto (`danilusilva-dev`).

**3. Qual é a diferença entre um evento Normal e um evento Warning?**

O evento Normal registra uma operação esperada do cluster, como `Scheduled`, `Pulled` e `Started`. O evento Warning indica que algo deu errado ou pode dar errado, como `Failed` e `BackOff`, e é o ponto de partida do diagnóstico. No meu projeto, apareceram Warnings de `BackOff` no Deployment `vitrine` e de `Failed` (`ImagePullBackOff`) no `vitrine-antiga`.

### Tarefa 8.1 — Ambiente de CI

1. Operator OpenShift Pipelines: `openshift-pipelines-operator-rh.v1.24.3` — Succeeded
2. Pods do namespace `openshift-pipelines`: 18 pods, todos Running (1/1), incluindo
   `tekton-pipelines-controller`, `tekton-pipelines-webhook` e `tekton-pipelines-remote-resolvers`
3. ServiceAccount `pipeline` em `danilusilva-dev`: existe (AGE 2d)

### Tarefa 8.2 — Projeto de produção e credencial do registry

- Projeto de produção criado: `danilusilva-prod` (nome de exibição: Agenda danilusilva prod)
- Secret `registry-agenda` (tipo docker-registry) criado em `danilusilva-dev`, apontando para `image-registry.openshift-image-registry.svc:5000`
- Secret vinculado à ServiceAccount `pipeline` para pull e mount:
  `oc secrets link pipeline registry-agenda --for=pull,mount -n danilusilva-dev`
- O Secret foi recriado com o token da sessão (`oc whoami -t`) como senha, porque o push do pipeline falhou com `invalid username/password: authentication required` usando a senha inicial.

Seção `secrets` da ServiceAccount `pipeline`:

```yaml
secrets:
- name: pipeline-dockercfg-8gq85
- name: registry-agenda
```

`registry-agenda` aparece entre os secrets vinculados à ServiceAccount `pipeline`.

### Tarefa 8.3 — Recursos do pipeline

Arquivos: `fonte-agenda-pvc.yaml` e `agenda-pipeline.yaml` (aplicados em `danilusilva-dev`, sem erro).

```yaml
# fonte-agenda-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: fonte-agenda-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

```yaml
# agenda-pipeline.yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: agenda-pipeline
spec:
  params:
    - name: git-url
      type: string
    - name: image
      type: string
  workspaces:
    - name: source
  tasks:
    - name: clone
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: name
            value: git-clone
          - name: namespace
            value: openshift-pipelines
      params:
        - name: URL
          value: $(params.git-url)
      workspaces:
        - name: output
          workspace: source
    - name: build
      runAfter:
        - clone
      taskRef:
        resolver: cluster
        params:
          - name: kind
            value: task
          - name: name
            value: buildah
          - name: namespace
            value: openshift-pipelines
      params:
        - name: IMAGE
          value: $(params.image)
      workspaces:
        - name: source
          workspace: source
  results:
    - name: image-digest
      type: string
      value: $(tasks.build.results.IMAGE_DIGEST)
```

Saída do `oc apply`:

```
persistentvolumeclaim/fonte-agenda-pvc created
pipeline.tekton.dev/agenda-pipeline created
```

Saída do `tkn pipeline describe agenda-pipeline -n danilusilva-dev`:

```
Name:        agenda-pipeline
Namespace:   danilusilva-dev

⚓ Params

 NAME        TYPE     DESCRIPTION   DEFAULT VALUE
 ∙ git-url   string                 ---
 ∙ image     string                 ---

📝 Results

 NAME             DESCRIPTION
 ∙ image-digest   

📂 Workspaces

 NAME       DESCRIPTION   OPTIONAL
 ∙ source                 false

🗒  Tasks

 NAME      TASKREF   RUNAFTER   TIMEOUT   PARAMS
 ∙ clone                        ---       URL: string
 ∙ build             clone      ---       IMAGE: string
```

A task `build` depende de `clone` (`RUNAFTER: clone`).

Observação: o YAML foi reaplicado (`pipeline.tekton.dev/agenda-pipeline configured`) trocando o parâmetro `url` por `URL`, porque a task `git-clone` do cluster exige o nome em maiúsculo. O erro apareceu na validação do primeiro PipelineRun.

### Tarefa 8.4 — Execução

- PipelineRun: `agenda-pipeline-run-zvs4w`
- Status final: Succeeded
- Parâmetros: `git-url=https://github.com/danilusilva/lab3-openshift-app`,
  `image=image-registry.openshift-image-registry.svc:5000/danilusilva-dev/agenda:v1`,
  workspace `source` ligado ao PVC `fonte-agenda-pvc`
- Observações: a execução `agenda-pipeline-run-285zq` falhou na validação (parâmetro `URL` da task
  `git-clone`) e a `agenda-pipeline-run-pfwlw` falhou no push por autenticação; foram corrigidos o
  parâmetro e o Secret `registry-agenda`.

### Tarefa 8.5 — Digest

- image-digest do resultado da última execução (`agenda-pipeline-run-zvs4w`):
  `sha256:c572dffe5632655caf4de75e645da7e73a0b902a5bf324ae125e2e2f017d4c72`

### Tarefa 8.6 — Console

Na perspectiva **Developer**, em **Pipelines**, abri o PipelineRun `agenda-pipeline-run-zvs4w`. Os logs de cada task (`clone` e `build`) ficam na aba **Logs**, uma entrada por task, e na aba **Details** conferi que o resultado `image-digest` é o mesmo da CLI.

### Questão 8.7 (discussão)

Quando faço um `git push`, o GitHub envia um webhook para o cluster. Com **Triggers**, um EventListener recebe o evento, o TriggerBinding extrai os dados do payload e o TriggerTemplate cria o PipelineRun. Com **Pipelines as Code**, um Repository (ligado a um GitHub App) recebe o evento e cria o PipelineRun a partir do arquivo de pipeline que fica na pasta `.tekton/` do repositório. Nos dois casos, o PipelineRun então executa as tasks (clone, build e push). A diferença é que o Triggers exige criar esses recursos no cluster, enquanto o Pipelines as Code mantém a definição do pipeline junto do código.

### ❓ Questões (Bloco 8)

**1. Qual é a diferença entre uma Task e um Pipeline? E entre TaskRun e PipelineRun?**

A Task é um conjunto de steps que executa uma tarefa específica, como clonar um repositório ou construir uma imagem. O Pipeline organiza várias Tasks em uma ordem, com parâmetros, workspaces e resultados. O TaskRun é a execução de uma Task, e o PipelineRun é a execução de um Pipeline, que cria os TaskRuns de cada etapa.

**2. Como o resultado de uma task é usado por outra?**

A task grava o valor em um *result*, e a outra o lê no Pipeline com `$(tasks.<nome-da-task>.results.<nome-do-resultado>)`. No meu pipeline, o resultado `IMAGE_DIGEST` da task `build` alimenta o resultado `image-digest` do Pipeline.

**3. Por que as credenciais do registry ficam na ServiceAccount, e não nos steps?**

Porque assim a credencial fica separada do código do pipeline, é reutilizada por todas as tasks que rodam com aquela ServiceAccount e não aparece em YAML versionado nem em logs. No meu caso, o Secret `registry-agenda` foi vinculado à ServiceAccount `pipeline`, e o `buildah` o usou no push sem eu escrever a senha em nenhum step.

**4. Por que o CI não deve fazer deploy direto em produção?**

Porque o CI só deve validar e publicar a imagem. O deploy em produção precisa de revisão e aprovação, de preferência por Git (GitOps), para ter rastreabilidade e permitir reverter facilmente. Fazer o deploy direto pelo CI tira esse controle e aumenta o risco de uma mudança errada chegar em produção.

### 9.1 — Verificação do GitOps

- Operator **Red Hat OpenShift GitOps v1.22.4**: fase `Succeeded`.
- Servidor do Argo CD (Route `openshift-gitops-server`): `openshift-gitops-server-openshift-gitops.apps.riopomba.aopatricio.com`.
- Cliente `argocd` instalado a partir do GitHub Releases (download liberado pelo instrutor): **v3.6.3**.
- Servidor consultado em `/api/version`: **v3.5.7**.
- O `argocd login --sso --grpc-web` falhou com `gRPC connection not ready: context deadline exceeded`.
- O servidor responde HTTP 200 e usa certificado autoassinado.
- **O instrutor autorizou pular esta tarefa.** O login e o `argocd version` não foram concluídos.

### 9.2 — Namespaces

- Rotulei `danilusilva-dev` e `danilusilva-prod` com `argocd.argoproj.io/managed-by=openshift-gitops`.
- Comandos:
  - `oc label namespace danilusilva-dev argocd.argoproj.io/managed-by=openshift-gitops`
  - `oc label namespace danilusilva-prod argocd.argoproj.io/managed-by=openshift-gitops`
  - `oc get ns danilusilva-dev danilusilva-prod --show-labels` mostra o rótulo nos dois namespaces.

### 9.3 — Overlays

- Ajustei a entrada `images` já existente em `overlays/dev` e `overlays/prod`:
  - `newName: image-registry.openshift-image-registry.svc:5000/danilusilva-dev/agenda`
  - `newTag: v1`
- Validei com `oc kustomize`: os dois overlays geram `image: image-registry.openshift-image-registry.svc:5000/danilusilva-dev/agenda:v1`.
- Commit e push no `main`.
- Hash do commit: `3bd6fe2ff930200662c973ae35bfe7fd249930f3`

### 9.4 — Application danilusilva-agenda-dev

- Criei a Application no namespace `openshift-gitops`.
- Origem: `https://github.com/danilusilva/lab3-openshift-config.git`, branch `main`, caminho `overlays/dev`.
- Destino: cluster local (`https://kubernetes.default.svc`), namespace `danilusilva-dev`.
- Sincronização automática com `prune` e `selfHeal` ativados.
- O nome `agenda-dev` já era usado por outro aluno no namespace compartilhado. Meu `oc apply` sobrescreveu a Application dele por alguns minutos. Informei o instrutor e passei a usar o nome `danilusilva-agenda-dev`, criado com `oc create` para não sobrescrever nada.
- O pod `agenda-web` ficou `Pending` por alguns minutos ("Too many pods": nó cheio) e depois subiu.
- Resultado: **Synced** e **Healthy**, com `agenda-web` 1/1.

### 9.5 — Drift

- O Git define 1 réplica para o `agenda-web` em dev.
- Alterei no cluster: `oc scale deployment agenda-web --replicas=4 -n danilusilva-dev`.
- O Argo CD detectou a diferença e, com `selfHeal` ativo, devolveu o Deployment para **1 réplica**.
- No final, `agenda-dev` ficou **Synced** e **Healthy**.
- Conclusão: o estado do Git prevalece sobre mudanças manuais no cluster.

9.6 — Nova versão
Alterei o index.html no fork lab3-openshift-app para "versão 2" (commit c92070afbba72af8ec0181b27433cebb8b82580d, enviado ao main).
Rodei o pipeline agenda-pipeline com a imagem image-registry.openshift-image-registry.svc:5000/danilusilva-dev/agenda:v2.
PipelineRun agenda-pipeline-run-d4lm8: Succeeded. Os pods ficaram Pending por alguns minutos ("Too many pods": nó cheio) até abrir vaga.
Digest da v2: sha256:791e550bd15421bfd09be3a826d8f2e34a5f90e1babd8f2c31232973e30d954e
Ajustei overlays/dev para newTag: v2 e enviei ao main (commit b98d3d2b4d4816bcbb82a8f060ab27d188d05e79).
O Argo CD sincronizou o commit: o Deployment agenda-web passou para a imagem agenda:v2 e criou o pod novo agenda-web-f4c8b6b6f-z8rp8.
O pod novo ficou Pending (nó cheio), então o pod antigo seguiu servindo a v1 e a Route (http://agenda-web-danilusilva-dev.apps.riopomba.aopatricio.com/) continuou mostrando "versão 1".
Não consegui confirmar "versão 2" na Route. Registrado como evidência, conforme orientação do instrutor.


### 9.7 — Promoção para produção por pull request

- Criei a branch `promocao-v2` e ajustei `overlays/prod` para `newTag: v2` (commit `513be4fe96d98d12ec4d4eecc7ad9d6bb77cd7e5`).
- Abri o PR #1 (`promocao-v2` → `main`) em `danilusilva/lab3-openshift-config` e fiz o merge com merge commit.
- Hash do merge: `0421a46c41c223164e57a0cc1f6073c67c23c0eb`
- Criei a Application `danilusilva-agenda-prod` (destino `danilusilva-prod`, caminho `overlays/prod`, sync manual) e sincronizei pelo web console do Argo CD, como o instrutor liberou.
- O Deployment `agenda-web` em prod usa `agenda:v2`, com 3 réplicas.
- Resultado: `danilusilva-agenda-prod` ficou **Synced**, mas os 3 pods do `agenda-web` (v2) ficaram `Pending` ("Too many pods": nó cheio, conferido nos eventos). Não consegui confirmar Healthy nem as 3 réplicas Running; registrado como evidência, conforme orientação do instrutor.

### 9.8 — Rollback pelo Git

- Localizei o merge do PR de promoção: `0421a46c41c223164e57a0cc1f6073c67c23c0eb`.
- Confirmei que ele tem dois pais (`b98d3d2` e `513be4f`) com `git show --format='%P' -s 0421a46`.
- Reverti com `git revert -m 1 0421a46`. O `-m 1` indica que o pai 1 (a `main`, onde o merge foi feito) é a linha principal; sem isso o Git não sabe qual lado do merge desfazer.
- **Commit de reversão: `41d7ded0ac064729b2430774339e606f2640550c`**, enviado ao `main` (`0421a46..41d7ded`).
- O revert alterou `overlays/prod/kustomization.yaml`: `newTag: v2` → `newTag: v1`.
- Sincronizei `danilusilva-agenda-prod` pelo web console do Argo CD (a CLI não logou, ver 9.1).
- Histórico de sincronização (horários em UTC):

```text
ID  REVISÃO                                   DEPLOYED AT
0   0421a46c41c223164e57a0cc1f6073c67c23c0eb  2026-11-27T00:06:25Z
1   41d7ded0ac064729b2430774339e606f2640550c  2026-11-27T00:12:42Z
```

- Estado da Application: revisão `41d7ded`, sync **Synced**, saúde **Degraded**.
- O Deployment `agenda-web` em prod passou a usar `.../danilusilva-dev/agenda:v1`.
- **Critério de aceite não atendido.** A Route retornou HTTP **503**. Os 4 pods de `agenda-web` ficaram `Pending` (3 da v2, anteriores ao revert, e 1 da v1, criado depois dele) com `0/1 nodes are available: 1 Too many pods`, ou seja, o nó atingiu o limite de pods. O `rollout status` terminou com `exceeded its progress deadline`.
- O 503 já existia antes do revert, pois os pods da v2 também estavam `Pending`. A causa é a capacidade do nó, não o rollback. O estado desejado no Git voltou à v1, mas não foi possível confirmar a versão 1 na Route. Registrado como evidência, conforme orientação do instrutor.

### 9.9 — Reversão manual

- Com `danilusilva-agenda-dev` na v2, executei `oc rollout undo deployment/agenda-web -n danilusilva-dev`.
- Acompanhei a cada ~10 s a imagem do Deployment e o status da Application:

| Horário | Imagem do Deployment | Sync |
|---------|----------------------|------|
| 21:27:52 | `agenda:v1` | Synced |
| 21:28:02 a 21:29:05 | `agenda:v2` | Synced |

- Eventos do namespace: o ReplicaSet da v1 (`agenda-web-5867f9fc4b`) foi escalado de 0 para 1 e, 4 segundos depois, de 1 para 0. O pod da v2 (`agenda-web-f4c8b6b6f-z8rp8`) permaneceu `Running` durante todo o processo.
- Estado final: **Synced** e **Healthy**, com `agenda-web` 1/1.
- Meu polling não capturou o status `OutOfSync` (o selfHeal agiu mais rápido que a amostragem), então não o registro como observado.

**O que aconteceu:** depois do `oc rollout undo`, o Deployment `agenda-web` ficou na imagem `v1` por poucos segundos e, logo em seguida, voltou sozinho para `v2`: como o Git continua declarando `v2` e a Application tem `selfHeal` ativo, o Argo CD reaplicou o estado do Git e desfez a reversão manual, por isso o rollback duradouro precisa ser feito pelo Git.

### 9.10 — Canary

- Arquivo `canary-agenda.yaml` criado na raiz do repositório `lab3-openshift-config` e enviado ao `main`.
- **Commit: `b2e782c0a768e536970f4e99d346beccf2d4f386`** (`41d7ded..b2e782c`).
- **Não foi aplicado no cluster.** O arquivo fica fora de `overlays/dev` e `overlays/prod`, então nenhuma Application o sincroniza.
- Route `agenda-web` com `agenda-web` (peso 80) em `spec.to` e `agenda-web-v2` (peso 20) em `alternateBackends`.
- Validação: `yaml.safe_load` do Python carregou o arquivo sem erro, e a soma dos pesos impressa foi `100`.

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: agenda-web
spec:
  to:
    kind: Service
    name: agenda-web
    weight: 80
  alternateBackends:
    - kind: Service
      name: agenda-web-v2
      weight: 20
  port:
    targetPort: http
```

### Questões do Bloco 9

1. **Por que a Application fica OutOfSync depois de uma alteração manual?**
   Porque o estado vivo no cluster passa a divergir do estado desejado no Git, e o Argo CD compara os dois continuamente. Na 9.5, ao escalar o `agenda-web` para 4 réplicas, o Git continuava declarando 1.

2. **Qual é a diferença entre prune e selfHeal?**
   `prune` remove do cluster recursos que foram retirados do Git. `selfHeal` desfaz alterações manuais em recursos que ainda estão no Git, devolvendo-os ao estado declarado.

3. **Por que o rollback recomendado é pelo Git?**
   Porque o Git é a fonte da verdade: a reversão fica registrada e auditável, e o `selfHeal` não a desfaz. O rollback manual (9.9) foi revertido pelo Argo CD poucos segundos depois, e o revert feito no Git (9.8, commit `41d7ded`) permaneceu como estado desejado.

4. **Quando escolher Recreate em vez de RollingUpdate?**
   Quando duas versões não podem coexistir (por exemplo, mudança incompatível de schema) ou quando há volume RWO que só um pod pode montar. O custo é o downtime. No meu cenário, com o nó cheio, o RollingUpdate precisa de pods extras (`maxSurge`) e travou (9.8); o Recreate não teria esse problema, ao custo de indisponibilidade durante a troca.

### Checklist do Bloco 9

- [~] agenda-dev e agenda-prod em Synced e Healthy, com promoção e rollback pelo Git
  - `danilusilva-agenda-dev`: **Synced** e **Healthy**.
  - `danilusilva-agenda-prod`: **Synced**, mas **Degraded**. Os pods ficaram `Pending` com `0/1 nodes are available: 1 Too many pods` (nó do cluster no limite).
  - Promoção feita pelo PR #1 (merge `0421a46`) e rollback pelo Git (revert `41d7ded`).

## 12 — Desafio final: Plantão de incidentes

### 12.1 — CH-01, prontidão da API

- Inspecionei o Deployment `plantao-api`.
- O probe estava configurado para `httpGet /saude` na porta `8080`, mas o container nginx não oferece essa resposta.
- Alterei o probe para `tcpSocket` na porta `8080` e reduzi o `requests.memory` do container para `32Mi`.
- Também configurei o container para iniciar o nginx com `nginx -g "daemon off;"`, pois a imagem base executada diretamente entrava em `Completed`.
- **Verificação:** o pod antigo da API respondeu HTTP `403` localmente na porta `8080`, confirmando que o servidor estava ativo; o `403` não é adequado para o probe HTTP, por isso usei TCP.
- O rollout foi afetado pela saturação do nó e não foi possível confirmar o estado final do pod novo; registrarei como limitação caso ele permaneça `Pending`.

### 12.2 — CH-02, Route 503

- A Route `plantao-web` apontava incorretamente para o Service inexistente `plantao-web-antigo`.
- Corrigi `spec.to.name` para `plantao-web`, mantendo o nome da Route.
- Mantive `spec.port.targetPort: http`.
- Antes da correção, `curl` à Route retornou `503`.
- Depois da correção, a Route continuou retornando `503` porque o pod `plantao-web` ficou `Pending` e não criou Endpoints.
- O motivo do `Pending` foi `0/1 nodes are available: 1 Too many pods`.

### 12.3 — CH-03, fila não inicia

- Inspecionei o pod `plantao-fila`; o evento final do kubelet era `secret "plantao-credenciais" not found`.
- O Secret não existia no projeto nesta etapa, então criei `plantao-credenciais` com `oc create secret generic`.
- O Deployment já referencia o Secret em `envFrom`.
- Reduzi o `requests.memory` do container para `32Mi` para manter o projeto dentro da cota.
- Reiniciei o Deployment.
- Resultado da tentativa: o pod novo ficou `Pending` com `0/1 nodes are available: 1 Too many pods`; o Secret agora existe no projeto.

### 12.4 — CH-04, cota do lote

- Conferi a ResourceQuota `limite-memoria`: limite `384Mi`, uso `384Mi/384Mi`.
- O Deployment `plantao-lote` estava com 4 réplicas configuradas e 128Mi solicitados por replica.
- Reduzi o `requests.memory` dos containers envolvidos para `32Mi`:
  - `plantao-api`
  - `plantao-web`
  - `plantao-fila`
  - `plantao-lote`
- Mantive 4 réplicas em `plantao-lote`.
- Tentativa de rollout: o cluster registrou `FailedCreate` por cota excedida em alguns momentos e `FailedScheduling: 0/1 nodes are available: 1 Too many pods`.
- Critério não atendido: não foi possível colocar todas as 4 réplicas de `plantao-lote` em execução por saturação do nó, não por aumento da cota do projeto.
- Não alterei a cota nem recursos fora de `danilusilva-plantao`.

### 12.5 — Estado atual e tentativas registradas

- Configurações aplicadas:
  - Readiness da API para `tcpSocket:8080`.
  - Route `plantao-web` apontando para o Service `plantao-web`.
  - Secret `plantao-credenciais` criada.
  - Requests de memória ajustados para `32Mi`.
  - `plantao-lote` com 4 réplicas.
- Limitação confirmada: o nó `cluster-riopomba` está saturado com `Too many pods`; em uma checagem, havia 505 pods agendados no nó.
- Tentativas impedidas não foram simuladas nem consideradas resolvidas.
- Chamados resolvidos por configuração: CH-01 parcialmente; CH-02 parcialmente pela correção da Route; CH-03 Secret criada; CH-04 tentativa concluída com limitação externa.

### Resultado final da última validação

- O pod novo da API permaneceu `Pending` por `Too many pods`.
- O probe foi alterado para `tcpSocket:8080`.
- A Route `plantao-web` aponta para o Service `plantao-web` e o Deployment recebeu uma página mínima na raiz, mas os novos pods também ficaram `Pending`.
- A URL da Route continuou retornando `503`; não foi possível alcançar o critério 200 por falta de slots no nó.
- O Secret `plantao-credenciais` existe e está referenciado pelo Deployment `plantao-fila`.
- O rollout da fila ficou `Pending` por `Too many pods`.
- `plantao-lote` continua configurado com 4 réplicas e os pod requests estão em `32Mi`, mas as réplicas extras ficaram `Pending` por capacidade do nó/cota do projeto.