# Kubernetes multi-noeuds avec Multipass

## Introduction

Dans le module précédent, vous avez découvert Kubernetes à travers
le cluster intégré à Docker Desktop. Vous avez déployé des pods,
créé des Deployments, exposé des services et organisé vos
ressources en namespaces. Tout cela sur un cluster mono-noeud,
confortable et rapide à mettre en place. Mais posez-vous cette
question : que se passe-t-il si ce noeud unique tombe en panne ?
La réponse est simple et brutale : tout s'arrête.

Imaginez une entreprise qui ne disposerait que d'un seul employé
sachant faire fonctionner la machine à café, le standard
téléphonique et le système de climatisation. Le jour où cette
personne est absente, plus rien ne fonctionne. Dans une
organisation sérieuse, on répartit les responsabilités entre
plusieurs personnes. On désigne des remplaçants. On s'assure que
la perte d'un collaborateur ne paralyse pas toute l'activité.
C'est exactement ce que fait un cluster Kubernetes multi-noeuds :
il répartit la charge de travail sur plusieurs machines, de sorte
qu'une panne sur l'une d'entre elles n'affecte pas la
disponibilité globale de l'application.

Dans ce module, vous allez franchir une étape décisive : passer
d'un cluster de développement mono-noeud à un cluster
multi-noeuds réaliste, construit de vos propres mains avec
`kubeadm` et Multipass. Vous allez comprendre ce qui se passe
"sous le capot" lorsque vous initialisez un control plane,
lorsque vous installez un plugin réseau, et lorsque des workers
rejoignent le cluster. Cette compréhension est fondamentale pour
un Concepteur Développeur d'Applications, car elle vous permet
de dialoguer efficacement avec les équipes d'infrastructure et
de déboguer les problèmes liés au cluster en production.

Vous allez également découvrir comment basculer facilement entre
votre cluster Docker Desktop (idéal pour le développement rapide)
et votre cluster Multipass (proche d'un environnement de
production). Cette double compétence vous rendra autonome dans
vos projets professionnels, que vous travailliez seul sur votre
poste ou en équipe sur une infrastructure partagée.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Provisionner des machines virtuelles Ubuntu avec Multipass
  et un fichier cloud-init préparant tous les prérequis
  Kubernetes (containerd, kubeadm, kubelet, kubectl)
- Initialiser un control plane Kubernetes avec `kubeadm init`
  en choisissant les bons paramètres réseau
- Installer et configurer un plugin réseau CNI (Calico) pour
  permettre la communication pod-à-pod entre les noeuds
- Joindre des noeuds workers au cluster avec `kubeadm join`
  et vérifier l'état complet du cluster
- Configurer `kubectl` sur votre machine hôte pour piloter le
  cluster Multipass à distance
- Basculer entre les contextes Docker Desktop et Multipass
  selon votre besoin (développement vs test multi-noeuds)
