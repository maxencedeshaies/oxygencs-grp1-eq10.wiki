# Déploiement des métriques sur le cluster Kubernetes
Nous avons déployer HVAC Controller sur le cluster Kubernetes en créant un déploiement. De plus, une ConfigMap ainsi que des secrets ont été créé pour 

## ConfigMap et Secrets
La ConfigMap et les Secrets ont le nom **oxygencs**. Ils sont injectés comme variables d'environnement lors du déploiement de l'application.
La ConfigMap contient les variables suivantes: HOST, T_MAX et T_MIN. 
Les Secrets contiennent les variables suivantes: DATABASE_URL et TOKEN.

## Configuration du déploiement
L'application est déployer sur le cluster en utilisant la configuration suivante: 
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: oxygencs
spec:
  replicas: 1
  selector:
    matchLabels:
      app: oxygencs-h24-gr1-eq10
  template:
    metadata:
      labels:
        app: oxygencs-h24-gr1-eq10
    spec:
      containers:
      - name: oxygencs-h24-gr1-eq10
        image: eq110/oxygencs-h24-gr1-eq10:latest
        envFrom:
        - secretRef:
            name: oxygencs
        - configMapRef:
            name: oxygencs
        resources:
          limits:
            cpu: 200m
            memory: 256Mi
          requests:
            cpu: 100m
            memory: 128Mi
```