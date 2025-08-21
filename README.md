# Nginx Ingress Controller

## Introduction
Le contrôleur **Nginx Ingress** permet de gérer l’accès externe aux services Kubernetes via des règles HTTP/HTTPS centralisées.  
Il agit comme un reverse proxy et un load balancer, facilitant l’exposition de plusieurs applications à travers un seul point d’entrée.

## Fonctionnalités
- Gestion d’un trafic HTTP/HTTPS entrant unique pour plusieurs applications.  
- Support de TLS/SSL pour sécuriser les communications.  
- Mutualisation via **Virtual Hosts** (plusieurs domaines/sous-domaines).  
- Intégration avec des outils comme **Cert-Manager** pour la gestion automatique des certificats.  
- Observabilité et métriques via Prometheus/Grafana.  

## Structure
```
    .
    ├── ingress
    │ └── ingress-config.yaml # Fichier de configuration de l'Ingress mutualisé
    ├── README.md # Documentation du projet
    └── test
        └── manifests
            ├── app1.yaml # Manifeste K8s pour déployer l'application de test app1
            └── app2.yaml # Manifeste K8s pour déployer l'application de test app2
```

## Installation

### Option 1 : Minikube (local)
1. Démarrer Minikube :
   ```bash
   minikube start
   ```
2. Activer l’addon Ingress :
    ```bash
    minikube addons enable ingress
    ```

3. Vérifier que le contrôleur est actif :
    ```bash
    kubectl get pods -A | grep ingress
    ```
    Par défaut, l’Ingress Controller est déployé dans le namespace **ingress-nginx** .

### Option 2 : Kubernetes générique (Docker Desktop / Cloud)

1. Ajouter le repository Helm officiel :
    ```bash
    helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
    helm repo update
    ```

2. Installer le contrôleur dans le namespace ingress-nginx :
    ```bash
    helm install ingress-nginx ingress-nginx/ingress-nginx \
    --namespace ingress-nginx --create-namespace \
    --set controller.ingressClassResource.name=nginx \
    --set controller.ingressClassResource.default=true \
    --set controller.watchIngressWithoutClass=true
    ```

3. Vérifier l’installation :
    ```bash
    kubectl get pods -n ingress-nginx
    kubectl get svc  -n ingress-nginx
    ```

## Configuration
1. Déployer les applications de test (app1.yaml, app2.yaml).
    ```bash 
    kubectl apply -f ./test/manifests/app1.yaml
    kubectl apply -f ./test/manifests/app2.yaml
    ```
2. Appliquer l’Ingress mutualisé (**ingress-config.yaml**).
    ```bash
    kubectl apply -f ./ingress/ingress-config.yaml
    ```
3. verifier l'ingress configuré et attendre l'attribution de l'adresse IP.
    ```bash
    kubectl get ingress -w
    ```
    affichage expecté
    ```
    NAME          CLASS   HOSTS                                         ADDRESS        PORTS
    apps-ingress  nginx   app1.ingress-test.com,app2.ingress-test.com   192.168.49.2   80
    ```
4. Inserer l'adresse dans le fichier ```/etc/hosts```
    ```
    192.168.49.2    ingress-test.com
    192.168.49.2    app1.ingress-test.com
    192.168.49.2    app2.ingress-test.com
    ```
## Test
1. Vérifier que l’Ingress est créé :
    ```bash
    kubectl get ingress -A
    ```

2. Accéder aux applications via navigateur ou curl :
    ```bash
    curl http://app1.ingress-test.com
    curl http://app2.ingress-test.com
    ```
    #### ou bien ouvrir les urls :
    - http://app1.ingress-test.com
    - http://app2.ingress-test.com

3. Résultat attendu :
    ```
    Hello from app1
    Hello from app2
    ```

## Conclusion
Avec un seul Nginx Ingress Controller, il est possible de centraliser la gestion du trafic, réduire la complexité et mutualiser les accès via des Virtual Hosts.
Cette approche simplifie la maintenance, améliore la sécurité (TLS centralisé) et prépare le cluster à accueillir plusieurs applications de manière scalable.