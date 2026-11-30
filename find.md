c api-resources
NAME                                  SHORTNAMES                                                                             APIVERSION                                    NAMESPACED   KIND
bindings                                                                                                                     v1                                            true         Binding
componentstatuses                     cs                                                                                     v1                                            false        ComponentStatus
configmaps                            cm                                                                                     v1                                            true         ConfigMap
endpoints                             ep                                                                                     v1                                            true         Endpoints
events                                ev                                                                                     v1                                            true         Event
limitranges                           limits                                                                                 v1                                            true         LimitRange
namespaces                            ns                                                                                     v1                                            false        Namespace
nodes                                 no                                                                                     v1                                            false        Node
persistentvolumeclaims                pvc                                                                                    v1                                            true         PersistentVolumeClaim
persistentvolumes                     pv                                                                                     v1                                            false        PersistentVolume
pods                                  po                                                                                     v1                                            true         Pod
podtemplates                                                                                                                 v1                                            true         PodTemplate
replicationcontrollers                rc                                                                                     v1                                            true         ReplicationController
resourcequotas                        quota                                                                                  v1                                            true         ResourceQuota
secrets                                                                                                                      v1                                            true         Secret
serviceaccounts                       sa                                                                                     v1                                            true         ServiceAccount
services                              svc                                                                                    v1                                            true         Service
mutatingwebhookconfigurations                                                                                                admissionregistration.k8s.io/v1               false        MutatingWebhookConfiguration
validatingadmissionpolicies                                                                                                  admissionregistration.k8s.io/v1               false        ValidatingAdmissionPolicy
validatingadmissionpolicybindings                                                                                            admissionregistration.k8s.io/v1               false        ValidatingAdmissionPolicyBinding
validatingwebhookconfigurations                                                                                              admissionregistration.k8s.io/v1               false        ValidatingWebhookConfiguration
customresourcedefinitions             crd,crds                                                                               apiextensions.k8s.io/v1                       false        CustomResourceDefinition
apiservices                                                                                                                  apiregistration.k8s.io/v1                     false        APIService
apirequestcounts                                                                                                             apiserver.openshift.io/v1                     false        APIRequestCount
controllerrevisions                                                                                                          apps/v1                                       true         ControllerRevision
daemonsets                            ds                                                                                     apps/v1                                       true         DaemonSet
deployments                           deploy                                                                                 apps/v1                                       true         Deployment
replicasets                           rs                                                                                     apps/v1                                       true         ReplicaSet
statefulsets                          sts                                                                                    apps/v1                                       true         StatefulSet
deploymentconfigs                     dc                                                                                     apps.openshift.io/v1                          true         DeploymentConfig
imageupdaters                                                                                                                argocd-image-updater.argoproj.io/v1alpha1     true         ImageUpdater
analysisruns                          ar                                                                                     argoproj.io/v1alpha1                          true         AnalysisRun
analysistemplates                     at                                                                                     argoproj.io/v1alpha1                          true         AnalysisTemplate
applications                          app,apps                                                                               argoproj.io/v1alpha1                          true         Application
applicationsets                       appset,appsets                                                                         argoproj.io/v1alpha1                          true         ApplicationSet
appprojects                           appproj,appprojs                                                                       argoproj.io/v1alpha1                          true         AppProject
argocds                                                                                                                      argoproj.io/v1beta1                           true         ArgoCD
clusteranalysistemplates              cat                                                                                    argoproj.io/v1alpha1                          false        ClusterAnalysisTemplate
experiments                           exp                                                                                    argoproj.io/v1alpha1                          true         Experiment
namespacemanagements                                                                                                         argoproj.io/v1beta1                           true         NamespaceManagement
notificationsconfigurations                                                                                                  argoproj.io/v1alpha1                          true         NotificationsConfiguration
rolloutmanagers                                                                                                              argoproj.io/v1alpha1                          true         RolloutManager
rollouts                              ro                                                                                     argoproj.io/v1alpha1                          true         Rollout
selfsubjectreviews                                                                                                           authentication.k8s.io/v1                      false        SelfSubjectReview
tokenreviews                                                                                                                 authentication.k8s.io/v1                      false        TokenReview
localsubjectaccessreviews                                                                                                    authorization.k8s.io/v1                       true         LocalSubjectAccessReview
selfsubjectaccessreviews                                                                                                     authorization.k8s.io/v1                       false        SelfSubjectAccessReview
selfsubjectrulesreviews                                                                                                      authorization.k8s.io/v1                       false        SelfSubjectRulesReview
subjectaccessreviews                                                                                                         authorization.k8s.io/v1                       false        SubjectAccessReview
clusterrolebindings                                                                                                          authorization.openshift.io/v1                 false        ClusterRoleBinding
clusterroles                                                                                                                 authorization.openshift.io/v1                 false        ClusterRole
localresourceaccessreviews                                                                                                   authorization.openshift.io/v1                 true         LocalResourceAccessReview
localsubjectaccessreviews                                                                                                    authorization.openshift.io/v1                 true         LocalSubjectAccessReview
resourceaccessreviews                                                                                                        authorization.openshift.io/v1                 false        ResourceAccessReview
rolebindingrestrictions                                                                                                      authorization.openshift.io/v1                 true         RoleBindingRestriction
rolebindings                                                                                                                 authorization.openshift.io/v1                 true         RoleBinding
roles                                                                                                                        authorization.openshift.io/v1                 true         Role
selfsubjectrulesreviews                                                                                                      authorization.openshift.io/v1                 true         SelfSubjectRulesReview
subjectaccessreviews                                                                                                         authorization.openshift.io/v1                 false        SubjectAccessReview
subjectrulesreviews                                                                                                          authorization.openshift.io/v1                 true         SubjectRulesReview
horizontalpodautoscalers              hpa                                                                                    autoscaling/v2                                true         HorizontalPodAutoscaler
clusterautoscalers                    ca                                                                                     autoscaling.openshift.io/v1                   false        ClusterAutoscaler
machineautoscalers                    ma                                                                                     autoscaling.openshift.io/v1beta1              true         MachineAutoscaler
cronjobs                              cj                                                                                     batch/v1                                      true         CronJob
jobs                                                                                                                         batch/v1                                      true         Job
buildconfigs                          bc                                                                                     build.openshift.io/v1                         true         BuildConfig
builds                                                                                                                       build.openshift.io/v1                         true         Build
certificatesigningrequests            csr                                                                                    certificates.k8s.io/v1                        false        CertificateSigningRequest
credentialsrequests                                                                                                          cloudcredential.openshift.io/v1               true         CredentialsRequest
apiservers                                                                                                                   config.openshift.io/v1                        false        APIServer
authentications                                                                                                              config.openshift.io/v1                        false        Authentication
builds                                                                                                                       config.openshift.io/v1                        false        Build
clusterimagepolicies                                                                                                         config.openshift.io/v1                        false        ClusterImagePolicy
clusteroperators                      co                                                                                     config.openshift.io/v1                        false        ClusterOperator
clusterversions                                                                                                              config.openshift.io/v1                        false        ClusterVersion
consoles                                                                                                                     config.openshift.io/v1                        false        Console
dnses                                                                                                                        config.openshift.io/v1                        false        DNS
featuregates                                                                                                                 config.openshift.io/v1                        false        FeatureGate
imagecontentpolicies                                                                                                         config.openshift.io/v1                        false        ImageContentPolicy
imagedigestmirrorsets                 idms                                                                                   config.openshift.io/v1                        false        ImageDigestMirrorSet
imagepolicies                                                                                                                config.openshift.io/v1                        true         ImagePolicy
images                                                                                                                       config.openshift.io/v1                        false        Image
imagetagmirrorsets                    itms                                                                                   config.openshift.io/v1                        false        ImageTagMirrorSet
infrastructures                                                                                                              config.openshift.io/v1                        false        Infrastructure
ingresses                                                                                                                    config.openshift.io/v1                        false        Ingress
insightsdatagathers                                                                                                          config.openshift.io/v1                        false        InsightsDataGather
networks                                                                                                                     config.openshift.io/v1                        false        Network
nodes                                                                                                                        config.openshift.io/v1                        false        Node
oauths                                                                                                                       config.openshift.io/v1                        false        OAuth
operatorhubs                                                                                                                 config.openshift.io/v1                        false        OperatorHub
projects                                                                                                                     config.openshift.io/v1                        false        Project
proxies                                                                                                                      config.openshift.io/v1                        false        Proxy
schedulers                                                                                                                   config.openshift.io/v1                        false        Scheduler
consoleclidownloads                                                                                                          console.openshift.io/v1                       false        ConsoleCLIDownload
consoleexternalloglinks                                                                                                      console.openshift.io/v1                       false        ConsoleExternalLogLink
consolelinks                                                                                                                 console.openshift.io/v1                       false        ConsoleLink
consolenotifications                                                                                                         console.openshift.io/v1                       false        ConsoleNotification
consoleplugins                                                                                                               console.openshift.io/v1                       false        ConsolePlugin
consolequickstarts                                                                                                           console.openshift.io/v1                       false        ConsoleQuickStart
consolesamples                                                                                                               console.openshift.io/v1                       false        ConsoleSample
consoleyamlsamples                                                                                                           console.openshift.io/v1                       false        ConsoleYAMLSample
podnetworkconnectivitychecks                                                                                                 controlplane.operator.openshift.io/v1alpha1   true         PodNetworkConnectivityCheck
leases                                                                                                                       coordination.k8s.io/v1                        true         Lease
endpointslices                                                                                                               discovery.k8s.io/v1                           true         EndpointSlice
events                                ev                                                                                     events.k8s.io/v1                              true         Event
flowschemas                                                                                                                  flowcontrol.apiserver.k8s.io/v1               false        FlowSchema
prioritylevelconfigurations                                                                                                  flowcontrol.apiserver.k8s.io/v1               false        PriorityLevelConfiguration
backendtlspolicies                    btlspolicy                                                                             gateway.networking.k8s.io/v1                  true         BackendTLSPolicy
gatewayclasses                        gc                                                                                     gateway.networking.k8s.io/v1                  false        GatewayClass
gateways                              gtw                                                                                    gateway.networking.k8s.io/v1                  true         Gateway
grpcroutes                                                                                                                   gateway.networking.k8s.io/v1                  true         GRPCRoute
httproutes                                                                                                                   gateway.networking.k8s.io/v1                  true         HTTPRoute
referencegrants                       refgrant                                                                               gateway.networking.k8s.io/v1beta1             true         ReferenceGrant
helmchartrepositories                                                                                                        helm.openshift.io/v1beta1                     false        HelmChartRepository
projecthelmchartrepositories                                                                                                 helm.openshift.io/v1beta1                     true         ProjectHelmChartRepository
images                                                                                                                       image.openshift.io/v1                         false        Image
imagesignatures                                                                                                              image.openshift.io/v1                         false        ImageSignature
imagestreamimages                     isimage                                                                                image.openshift.io/v1                         true         ImageStreamImage
imagestreamimports                                                                                                           image.openshift.io/v1                         true         ImageStreamImport
imagestreammappings                                                                                                          image.openshift.io/v1                         true         ImageStreamMapping
imagestreams                          is                                                                                     image.openshift.io/v1                         true         ImageStream
imagestreamtags                       istag                                                                                  image.openshift.io/v1                         true         ImageStreamTag
imagetags                             itag                                                                                   image.openshift.io/v1                         true         ImageTag
configs                                                                                                                      imageregistry.operator.openshift.io/v1        false        Config
imagepruners                                                                                                                 imageregistry.operator.openshift.io/v1        false        ImagePruner
metal3remediations                    m3r,m3remediation                                                                      infrastructure.cluster.x-k8s.io/v1beta1       true         Metal3Remediation
metal3remediationtemplates            m3rt,m3remediationtemplate,m3remediationtemplates,metal3rt,metal3remediationtemplate   infrastructure.cluster.x-k8s.io/v1beta1       true         Metal3RemediationTemplate
dnsrecords                                                                                                                   ingress.operator.openshift.io/v1              true         DNSRecord
datagathers                                                                                                                  insights.openshift.io/v1                      false        DataGather
ipaddressclaims                                                                                                              ipam.cluster.x-k8s.io/v1beta1                 true         IPAddressClaim
ipaddresses                                                                                                                  ipam.cluster.x-k8s.io/v1beta1                 true         IPAddress
ipamclaims                                                                                                                   k8s.cni.cncf.io/v1alpha1                      true         IPAMClaim
network-attachment-definitions        net-attach-def                                                                         k8s.cni.cncf.io/v1                            true         NetworkAttachmentDefinition
adminpolicybasedexternalroutes        apbexternalroute                                                                       k8s.ovn.org/v1                                false        AdminPolicyBasedExternalRoute
clusteruserdefinednetworks                                                                                                   k8s.ovn.org/v1                                false        ClusterUserDefinedNetwork
egressfirewalls                                                                                                              k8s.ovn.org/v1                                true         EgressFirewall
egressips                             eip                                                                                    k8s.ovn.org/v1                                false        EgressIP
egressqoses                                                                                                                  k8s.ovn.org/v1                                true         EgressQoS
egressservices                                                                                                               k8s.ovn.org/v1                                true         EgressService
userdefinednetworks                                                                                                          k8s.ovn.org/v1                                true         UserDefinedNetwork
controlplanemachinesets                                                                                                      machine.openshift.io/v1                       true         ControlPlaneMachineSet
machinehealthchecks                   mhc,mhcs                                                                               machine.openshift.io/v1beta1                  true         MachineHealthCheck
machines                                                                                                                     machine.openshift.io/v1beta1                  true         Machine
machinesets                                                                                                                  machine.openshift.io/v1beta1                  true         MachineSet
containerruntimeconfigs               ctrcfg                                                                                 machineconfiguration.openshift.io/v1          false        ContainerRuntimeConfig
controllerconfigs                                                                                                            machineconfiguration.openshift.io/v1          false        ControllerConfig
internalreleaseimages                                                                                                        machineconfiguration.openshift.io/v1          false        InternalReleaseImage
kubeletconfigs                                                                                                               machineconfiguration.openshift.io/v1          false        KubeletConfig
machineconfignodes                                                                                                           machineconfiguration.openshift.io/v1          false        MachineConfigNode
machineconfigpools                    mcp                                                                                    machineconfiguration.openshift.io/v1          false        MachineConfigPool
machineconfigs                        mc                                                                                     machineconfiguration.openshift.io/v1          false        MachineConfig
machineosbuilds                                                                                                              machineconfiguration.openshift.io/v1          false        MachineOSBuild
machineosconfigs                                                                                                             machineconfiguration.openshift.io/v1          false        MachineOSConfig
pinnedimagesets                                                                                                              machineconfiguration.openshift.io/v1          false        PinnedImageSet
baremetalhosts                        bmh,bmhost                                                                             metal3.io/v1alpha1                            true         BareMetalHost
bmceventsubscriptions                 bes,bmcevent                                                                           metal3.io/v1alpha1                            true         BMCEventSubscription
dataimages                                                                                                                   metal3.io/v1alpha1                            true         DataImage
firmwareschemas                                                                                                              metal3.io/v1alpha1                            true         FirmwareSchema
hardwaredata                          hd                                                                                     metal3.io/v1alpha1                            true         HardwareData
hostfirmwarecomponents                                                                                                       metal3.io/v1alpha1                            true         HostFirmwareComponents
hostfirmwaresettings                  hfs                                                                                    metal3.io/v1alpha1                            true         HostFirmwareSettings
hostupdatepolicies                                                                                                           metal3.io/v1alpha1                            true         HostUpdatePolicy
preprovisioningimages                 ppimg                                                                                  metal3.io/v1alpha1                            true         PreprovisioningImage
provisionings                                                                                                                metal3.io/v1alpha1                            false        Provisioning
nodes                                                                                                                        metrics.k8s.io/v1beta1                        false        NodeMetrics
pods                                                                                                                         metrics.k8s.io/v1beta1                        true         PodMetrics
storagestates                                                                                                                migration.k8s.io/v1alpha1                     false        StorageState
storageversionmigrations                                                                                                     migration.k8s.io/v1alpha1                     false        StorageVersionMigration
alertmanagerconfigs                   amcfg                                                                                  monitoring.coreos.com/v1beta1                 true         AlertmanagerConfig
alertmanagers                         am                                                                                     monitoring.coreos.com/v1                      true         Alertmanager
podmonitors                           pmon                                                                                   monitoring.coreos.com/v1                      true         PodMonitor
probes                                prb                                                                                    monitoring.coreos.com/v1                      true         Probe
prometheuses                          prom                                                                                   monitoring.coreos.com/v1                      true         Prometheus
prometheusrules                       promrule                                                                               monitoring.coreos.com/v1                      true         PrometheusRule
servicemonitors                       smon                                                                                   monitoring.coreos.com/v1                      true         ServiceMonitor
thanosrulers                          ruler                                                                                  monitoring.coreos.com/v1                      true         ThanosRuler
alertingrules                                                                                                                monitoring.openshift.io/v1                    true         AlertingRule
alertrelabelconfigs                                                                                                          monitoring.openshift.io/v1                    true         AlertRelabelConfig
egressrouters                                                                                                                network.operator.openshift.io/v1              true         EgressRouter
operatorpkis                                                                                                                 network.operator.openshift.io/v1              true         OperatorPKI
ingressclasses                                                                                                               networking.k8s.io/v1                          false        IngressClass
ingresses                             ing                                                                                    networking.k8s.io/v1                          true         Ingress
ipaddresses                           ip                                                                                     networking.k8s.io/v1                          false        IPAddress
networkpolicies                       netpol                                                                                 networking.k8s.io/v1                          true         NetworkPolicy
servicecidrs                                                                                                                 networking.k8s.io/v1                          false        ServiceCIDR
runtimeclasses                                                                                                               node.k8s.io/v1                                false        RuntimeClass
oauthaccesstokens                                                                                                            oauth.openshift.io/v1                         false        OAuthAccessToken
oauthauthorizetokens                                                                                                         oauth.openshift.io/v1                         false        OAuthAuthorizeToken
oauthclientauthorizations                                                                                                    oauth.openshift.io/v1                         false        OAuthClientAuthorization
oauthclients                                                                                                                 oauth.openshift.io/v1                         false        OAuthClient
tokenreviews                                                                                                                 oauth.openshift.io/v1                         false        TokenReview
useroauthaccesstokens                                                                                                        oauth.openshift.io/v1                         false        UserOAuthAccessToken
clustercatalogs                                                                                                              olm.operatorframework.io/v1                   false        ClusterCatalog
clusterextensions                                                                                                            olm.operatorframework.io/v1                   false        ClusterExtension
authentications                                                                                                              operator.openshift.io/v1                      false        Authentication
cloudcredentials                                                                                                             operator.openshift.io/v1                      false        CloudCredential
clustercsidrivers                                                                                                            operator.openshift.io/v1                      false        ClusterCSIDriver
configs                                                                                                                      operator.openshift.io/v1                      false        Config
consoles                                                                                                                     operator.openshift.io/v1                      false        Console
csisnapshotcontrollers                                                                                                       operator.openshift.io/v1                      false        CSISnapshotController
dnses                                                                                                                        operator.openshift.io/v1                      false        DNS
etcds                                                                                                                        operator.openshift.io/v1                      false        Etcd
imagecontentsourcepolicies                                                                                                   operator.openshift.io/v1alpha1                false        ImageContentSourcePolicy
ingresscontrollers                                                                                                           operator.openshift.io/v1                      true         IngressController
insightsoperators                                                                                                            operator.openshift.io/v1                      false        InsightsOperator
kubeapiservers                                                                                                               operator.openshift.io/v1                      false        KubeAPIServer
kubecontrollermanagers                                                                                                       operator.openshift.io/v1                      false        KubeControllerManager
kubeschedulers                                                                                                               operator.openshift.io/v1                      false        KubeScheduler
kubestorageversionmigrators                                                                                                  operator.openshift.io/v1                      false        KubeStorageVersionMigrator
machineconfigurations                                                                                                        operator.openshift.io/v1                      false        MachineConfiguration
networks                                                                                                                     operator.openshift.io/v1                      false        Network
olms                                                                                                                         operator.openshift.io/v1                      false        OLM
openshiftapiservers                                                                                                          operator.openshift.io/v1                      false        OpenShiftAPIServer
openshiftcontrollermanagers                                                                                                  operator.openshift.io/v1                      false        OpenShiftControllerManager
servicecas                                                                                                                   operator.openshift.io/v1                      false        ServiceCA
storages                                                                                                                     operator.openshift.io/v1                      false        Storage
manualapprovalgates                   mag                                                                                    operator.tekton.dev/v1alpha1                  false        ManualApprovalGate
openshiftpipelinesascodes             opac,pac                                                                               operator.tekton.dev/v1alpha1                  false        OpenShiftPipelinesAsCode
syncerservices                                                                                                               operator.tekton.dev/v1alpha1                  false        SyncerService
tektonaddons                                                                                                                 operator.tekton.dev/v1alpha1                  false        TektonAddon
tektonchains                                                                                                                 operator.tekton.dev/v1alpha1                  false        TektonChain
tektonconfigs                                                                                                                operator.tekton.dev/v1alpha1                  false        TektonConfig
tektondashboards                                                                                                             operator.tekton.dev/v1alpha1                  false        TektonDashboard
tektoninstallersets                                                                                                          operator.tekton.dev/v1alpha1                  false        TektonInstallerSet
tektonmulticlusterproxyaaes                                                                                                  operator.tekton.dev/v1alpha1                  false        TektonMulticlusterProxyAAE
tektonpipelines                                                                                                              operator.tekton.dev/v1alpha1                  false        TektonPipeline
tektonpruners                                                                                                                operator.tekton.dev/v1alpha1                  false        TektonPruner
tektonresults                                                                                                                operator.tekton.dev/v1alpha1                  false        TektonResult
tektonschedulers                                                                                                             operator.tekton.dev/v1alpha1                  false        TektonScheduler
tektontriggers                                                                                                               operator.tekton.dev/v1alpha1                  false        TektonTrigger
catalogsources                        catsrc                                                                                 operators.coreos.com/v1alpha1                 true         CatalogSource
clusterserviceversions                csv,csvs                                                                               operators.coreos.com/v1alpha1                 true         ClusterServiceVersion
installplans                          ip                                                                                     operators.coreos.com/v1alpha1                 true         InstallPlan
olmconfigs                                                                                                                   operators.coreos.com/v1                       false        OLMConfig
operatorconditions                    condition                                                                              operators.coreos.com/v2                       true         OperatorCondition
operatorgroups                        og                                                                                     operators.coreos.com/v1                       true         OperatorGroup
operators                                                                                                                    operators.coreos.com/v1                       false        Operator
subscriptions                         sub,subs                                                                               operators.coreos.com/v1alpha1                 true         Subscription
packagemanifests                                                                                                             packages.operators.coreos.com/v1              true         PackageManifest
performanceprofiles                                                                                                          performance.openshift.io/v2                   false        PerformanceProfile
gitopsservices                                                                                                               pipelines.openshift.io/v1alpha1               false        GitopsService
repositories                          repo                                                                                   pipelinesascode.tekton.dev/v1alpha1           true         Repository
poddisruptionbudgets                  pdb                                                                                    policy/v1                                     true         PodDisruptionBudget
adminnetworkpolicies                  anp                                                                                    policy.networking.k8s.io/v1alpha1             false        AdminNetworkPolicy
baselineadminnetworkpolicies          banp                                                                                   policy.networking.k8s.io/v1alpha1             false        BaselineAdminNetworkPolicy
volumepopulators                                                                                                             populator.storage.k8s.io/v1beta1              false        VolumePopulator
projectrequests                                                                                                              project.openshift.io/v1                       false        ProjectRequest
projects                                                                                                                     project.openshift.io/v1                       false        Project
argocdcommitstatuses                                                                                                         promoter.argoproj.io/v1alpha1                 true         ArgoCDCommitStatus
changetransferpolicies                                                                                                       promoter.argoproj.io/v1alpha1                 true         ChangeTransferPolicy
clusterscmproviders                                                                                                          promoter.argoproj.io/v1alpha1                 false        ClusterScmProvider
commitstatuses                                                                                                               promoter.argoproj.io/v1alpha1                 true         CommitStatus
controllerconfigurations                                                                                                     promoter.argoproj.io/v1alpha1                 true         ControllerConfiguration
gitcommitstatuses                                                                                                            promoter.argoproj.io/v1alpha1                 true         GitCommitStatus
gitrepositories                                                                                                              promoter.argoproj.io/v1alpha1                 true         GitRepository
promotionstrategies                                                                                                          promoter.argoproj.io/v1alpha1                 true         PromotionStrategy
pullrequests                                                                                                                 promoter.argoproj.io/v1alpha1                 true         PullRequest
revertcommits                                                                                                                promoter.argoproj.io/v1alpha1                 true         RevertCommit
scheduledcommitstatuses                                                                                                      promoter.argoproj.io/v1alpha1                 true         ScheduledCommitStatus
scmproviders                                                                                                                 promoter.argoproj.io/v1alpha1                 true         ScmProvider
timedcommitstatuses                                                                                                          promoter.argoproj.io/v1alpha1                 true         TimedCommitStatus
webrequestcommitstatuses                                                                                                     promoter.argoproj.io/v1alpha1                 true         WebRequestCommitStatus
appliedclusterresourcequotas                                                                                                 quota.openshift.io/v1                         true         AppliedClusterResourceQuota
clusterresourcequotas                 clusterquota                                                                           quota.openshift.io/v1                         false        ClusterResourceQuota
clusterrolebindings                                                                                                          rbac.authorization.k8s.io/v1                  false        ClusterRoleBinding
clusterroles                                                                                                                 rbac.authorization.k8s.io/v1                  false        ClusterRole
rolebindings                                                                                                                 rbac.authorization.k8s.io/v1                  true         RoleBinding
roles                                                                                                                        rbac.authorization.k8s.io/v1                  true         Role
resolutionrequests                                                                                                           resolution.tekton.dev/v1beta1                 true         ResolutionRequest
deviceclasses                                                                                                                resource.k8s.io/v1                            false        DeviceClass
resourceclaims                                                                                                               resource.k8s.io/v1                            true         ResourceClaim
resourceclaimtemplates                                                                                                       resource.k8s.io/v1                            true         ResourceClaimTemplate
resourceslices                                                                                                               resource.k8s.io/v1                            false        ResourceSlice
routes                                                                                                                       route.openshift.io/v1                         true         Route
configs                                                                                                                      samples.operator.openshift.io/v1              false        Config
priorityclasses                       pc                                                                                     scheduling.k8s.io/v1                          false        PriorityClass
rangeallocations                                                                                                             security.internal.openshift.io/v1             false        RangeAllocation
podsecuritypolicyreviews                                                                                                     security.openshift.io/v1                      true         PodSecurityPolicyReview
podsecuritypolicyselfsubjectreviews                                                                                          security.openshift.io/v1                      true         PodSecurityPolicySelfSubjectReview
podsecuritypolicysubjectreviews                                                                                              security.openshift.io/v1                      true         PodSecurityPolicySubjectReview
rangeallocations                                                                                                             security.openshift.io/v1                      false        RangeAllocation
securitycontextconstraints            scc                                                                                    security.openshift.io/v1                      false        SecurityContextConstraints
volumesnapshotclasses                 vsclass,vsclasses                                                                      snapshot.storage.k8s.io/v1                    false        VolumeSnapshotClass
volumesnapshotcontents                vsc,vscs                                                                               snapshot.storage.k8s.io/v1                    false        VolumeSnapshotContent
volumesnapshots                       vs                                                                                     snapshot.storage.k8s.io/v1                    true         VolumeSnapshot
csidrivers                                                                                                                   storage.k8s.io/v1                             false        CSIDriver
csinodes                                                                                                                     storage.k8s.io/v1                             false        CSINode
csistoragecapacities                                                                                                         storage.k8s.io/v1                             true         CSIStorageCapacity
storageclasses                        sc                                                                                     storage.k8s.io/v1                             false        StorageClass
volumeattachments                                                                                                            storage.k8s.io/v1                             false        VolumeAttachment
volumeattributesclasses               vac                                                                                    storage.k8s.io/v1                             false        VolumeAttributesClass
customruns                                                                                                                   tekton.dev/v1beta1                            true         CustomRun
pipelineruns                          pr,prs                                                                                 tekton.dev/v1                                 true         PipelineRun
pipelines                                                                                                                    tekton.dev/v1                                 true         Pipeline
stepactions                                                                                                                  tekton.dev/v1beta1                            true         StepAction
taskruns                              tr,trs                                                                                 tekton.dev/v1                                 true         TaskRun
tasks                                                                                                                        tekton.dev/v1                                 true         Task
verificationpolicies                                                                                                         tekton.dev/v1alpha1                           true         VerificationPolicy
brokertemplateinstances                                                                                                      template.openshift.io/v1                      false        BrokerTemplateInstance
processedtemplates                                                                                                           template.openshift.io/v1                      true         Template
templateinstances                                                                                                            template.openshift.io/v1                      true         TemplateInstance
templates                                                                                                                    template.openshift.io/v1                      true         Template
clusterinterceptors                   ci                                                                                     triggers.tekton.dev/v1alpha1                  false        ClusterInterceptor
clustertriggerbindings                ctb                                                                                    triggers.tekton.dev/v1beta1                   false        ClusterTriggerBinding
eventlisteners                        el                                                                                     triggers.tekton.dev/v1beta1                   true         EventListener
interceptors                          ni                                                                                     triggers.tekton.dev/v1alpha1                  true         Interceptor
triggerbindings                       tb                                                                                     triggers.tekton.dev/v1beta1                   true         TriggerBinding
triggers                              tri                                                                                    triggers.tekton.dev/v1beta1                   true         Trigger
triggertemplates                      tt                                                                                     triggers.tekton.dev/v1beta1                   true         TriggerTemplate
profiles                                                                                                                     tuned.openshift.io/v1                         true         Profile
tuneds                                                                                                                       tuned.openshift.io/v1                         true         Tuned
groups                                                                                                                       user.openshift.io/v1                          false        Group
identities                                                                                                                   user.openshift.io/v1                          false        Identity
useridentitymappings                                                                                                         user.openshift.io/v1                          false        UserIdentityMapping
users                                                                                                                        user.openshift.io/v1                          false        User
ippools                                                                                                                      whereabouts.cni.cncf.io/v1alpha1              true         IPPool
nodeslicepools                                                                                                               whereabouts.cni.cncf.io/v1alpha1              true         NodeSlicePool
overlappingrangeipreservations                                                                                               whereabouts.cni.cncf.io/v1alpha1              true         OverlappingRangeIPReservation