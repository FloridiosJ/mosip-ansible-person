# Ansible MOSIP

## Description

- Ce dépôt contient les scripts Ansible pour le déploiement des solutions MOSIP et eSignet dans un environnement de type Sandbox.

```bash
.
├── esignet-core                   # Réperoire de configurations de eSignet
│   └── esignet-with-plugins
├── esignet-external               # Réperoire de configurations des dépendances externes de eSignet
│   ├── common
│   ├── ...
│   └── softhsm
├── mosip-core                     # Réperoire de configurations des modules MOSIP
│   ├── admin
│   ├── ...
│   └── regclient
├── mosip-external                 # Réperoire de configurations des dépendances externes de MOSIP
│   ├── activemq
│   ├── ...
│   └── softhsm
├── mosip-observation              # Réperoire de configurations des modules d'observation
│   ├── grafana
│   ├── ...
│   └── rancher-ui
├── rke-clusters                   # Réperoire de configurations des clusters RKE
│   ├── cert-manager
│   ├── ...
│   └── rke
├── tasks                          # Tâches Ansible réutilisées dans les Playbooks
│   ├── copy-configmap-secret.yml
│   ├── install-binary-tool.yml
│   └── init-namespace.yml
├── vars                                       # Fichiers de variables et secrets
│   ├── 00-rke-cluster-vars.yml
│   ├── 01-mosip-observation-vars.yml            # Fichiers de variables
│   ├── 02-mosip-external-secret.yml.example     # Fichiers de secrets (modèle)
│   ├── ...
│   └── global-vars.yml                          # Fichiers de variables globales
│
├── 00-rke-cluster-playbook.yml           # \
├── 01-mosip-observation-playbook.yml     #  |
├── 02-mosip-external-playbook.yml        #  |
├── 03-mosip-core-playbook.yml            #   > Scripts de Playbook Ansible
├── 04-esignet-external-playbook.yml      #  |
├── 05-esignet-core-playbook.yml          #  |
├── 99-remove-all-containers.yml          # /
├── hosts.ini.sample   # Fichier d'inventaire (modèle)
└── README.md          # Ce document
```

- Les répertoires de configurations peuvent contenir les types de configurations suivants selon le service ou le cluster concerné:
  - Fichier de valeurs ou template de valeurs de release Helm
  - Chart Helm local dans un sous-répertoire
  - Manifeste d'objet Kubernetes
  - Fichier de configuration natif
  - Script bash

## Prérequis

L'exécution du script nécessite les prérequis suivants:

### Serveurs

| Rôle                           | Nombre de Serveurs | vCPU | RAM | SSD | OS           |
|--------------------------------|--------------------|------|-----|-----|--------------|
| Cluster d’observation          | 1                  | 16   | 32  | 512 | Ubuntu 22.04 |
| Cluster principal MOSIP Master | 1                  | 4    | 8   | 256 | Ubuntu 22.04 |
| Cluster principal MOSIP Worker | 10                 | 16   | 32  | 512 | Ubuntu 22.04 |
| Cluster eSignet & INJI Master  | 1                  | 4    | 8   | 256 | Ubuntu 22.04 |
| Cluster eSignet & INJI Worker  | 3                  | 16   | 32  | 512 | Ubuntu 22.04 |

### PC d'administration

Le PC d'administration exécute les scripts Ansible. Voici les prérequis pour ce PC:

- Ansible `2.10` ou antérieure installé
- Avoir un accès SSH via clé privée vers tous les serveurs listés ci-dessus

### Fichier d'inventaire 'hosts.ini'

- Construire le fichier d'inventaire `hosts.ini` à partir du fichier modèle `hosts.ini.sample` en respectant le nom de chaque serveur et de leur groupe dans le tableau suivant:

| Rôle                           | Nombre de Serveurs | Groupe Ansible    | Nommage de l'hôte Ansible             |
|--------------------------------|--------------------|-------------------|---------------------------------------|
| Cluster d’observation          | 1                  | mosip-observation | o-master                              |
| Cluster principal MOSIP Master | 1                  | mosip-main        | m-master                              |
| Cluster principal MOSIP Worker | 10                 | mosip-main        | m-worker1, m-worker2, ..., m-worker10 |
| Cluster eSignet & INJI Master  | 1                  | esignet-main      | e-master                              |
| Cluster eSignet & INJI Worker  | 3                  | esignet-main      | e-worker1, e-worker2, e-worker3       |

### Fichiers de variables et secrets

- Créer les fichiers suivants en se basant sur le contenu des fichiers `.exemple` dans `vars/`
  - `vars/02-mosip-external-secret.yml`
  - `vars/03-mosip-core-secret.yml`
  - `vars/04-esignet-external-secret.yml`
- Ajuster les valeurs des variables dans les fichiers `vars/*-vars.yml` si nécessaire
- Créer un mot de passe de chiffrement et le mettre dans `.ansible_vault_pass`
- Chiffrer chaque fichier secret avec le mot de passe enregistré dans `.ansible_vault_pass` en utilisant la commande suivante pour chaque fichier:

```bash
# Exemple: pour vars/02-mosip-external-secret.yml
ansible-vault encrypt vars/02-mosip-external-secret.yml
```

## Exécution

- L'exécution des scripts doit impérativement suivre un ordre précis (voir la sous-section numérotée)
- Si le script précédent a déjà été exécuté au moins une fois avec succès, on peut exécuter le script suivant

### 0. Clusters RKE

- Pour initialiser les trois clusters RKE, exécuter la commande suivante dans le répertoire racine de ce dépôt:

```bash
ansible-playbook -i hosts.ini 00-rke-cluster-playbook.yml --extra-vars 'wireguard_server_ansible_host=m-master nfs_server_ansible_host=m-master'
```

### 1. Services MOSIP Observation

- Pour installer les services d'observation dans le cluster d'observation, exécuter la commande suivante dans le répertoire racine de ce dépôt:

```bash
ansible-playbook -i hosts.ini 01-mosip-observation-playbook.yml
```

### 2. Services de dépendances externes de MOSIP

- Pour installer les services de dépendances externes de MOSIP, exécuter la commande suivante dans le répertoire racine de ce dépôt:

```bash
ansible-playbook -i hosts.ini --vault-password-file=.ansible_vault_pass 02-mosip-external-playbook.yml
```

### 3. Services coeurs MOSIP

- Pour installer les services coeurs MOSIP, exécuter la commande suivante dans le répertoire racine de ce dépôt:

```bash
ansible-playbook -i hosts.ini --vault-password-file=.ansible_vault_pass 03-mosip-core-playbook.yml
```

### 4. Services de dépendances externes de eSignet

- Pour installer les services de dépendances externes de eSignet et INJI, exécuter la commande suivante dans le répertoire racine de ce dépôt:

```bash
ansible-playbook -i hosts.ini --vault-password-file=.ansible_vault_pass 04-esignet-external-playbook.yml
```

### 5. Services coeurs eSignet

- Pour installer les services coeurs eSignet, exécuter la commande suivante dans le répertoire racine de ce dépôt:

```bash
ansible-playbook -i hosts.ini --vault-password-file=.ansible_vault_pass 05-esignet-core-playbook.yml
```
