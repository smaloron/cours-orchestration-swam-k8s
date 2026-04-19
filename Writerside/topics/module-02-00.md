# Multipass : mise en place de l'environnement

## Introduction

Vous savez créer et lancer des conteneurs Docker sur votre machine.
Vous maîtrisez les images, les volumes, les réseaux et Compose. Mais
jusqu'ici, tout tournait sur un seul ordinateur — le vôtre. Or, dans
le monde professionnel, les applications ne vivent pas sur un unique
serveur. Elles sont réparties sur plusieurs machines qui collaborent
pour assurer la disponibilité, la performance et la résilience du
système. Comment reproduire ce contexte multi-machines sur un simple
poste de développeur, sans disposer d'un datacenter ni d'un compte
cloud payant ?

C'est exactement le problème que résout Multipass.

Pensez à Multipass comme à une boîte de Lego. Chaque brique est une
machine virtuelle Ubuntu légère que vous assemblez en quelques
secondes. Vous avez besoin de trois serveurs pour simuler un cluster ?
Trois commandes suffisent, et vous obtenez trois machines
indépendantes, chacune avec son adresse IP, son système de fichiers
et ses ressources dédiées. Quand vous avez terminé, vous démontez
tout aussi vite. Pas de configuration complexe d'hyperviseur, pas de
fichiers Vagrantfile de 200 lignes, pas de facture cloud à la fin du
mois. C'est la légèreté d'un conteneur combinée à l'isolation
complète d'une machine virtuelle.

Dans le contexte de cette formation, Multipass joue un rôle central.
Il sera votre outil pour construire des clusters Docker Swarm et
Kubernetes réalistes, directement sur votre poste. Chaque VM
Multipass simulera un nœud de votre infrastructure : un manager ici,
deux workers là, un control plane Kubernetes plus loin. En maîtrisant
Multipass dès maintenant, vous vous dotez d'un laboratoire portable
que vous pourrez réutiliser bien au-delà de cette formation — pour
tester des architectures, expérimenter des outils, ou préparer des
certifications.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Installer Multipass sur votre système d'exploitation (macOS,
  Windows ou Linux) et vérifier son bon fonctionnement
- Créer, démarrer, arrêter et supprimer des machines virtuelles
  Ubuntu légères en ligne de commande
- Personnaliser les ressources allouées à chaque VM (CPU, mémoire,
  disque) selon vos besoins
- Rédiger un fichier cloud-init pour automatiser l'installation de
  logiciels au lancement d'une VM
- Provisionner un environnement multi-nœuds complet (3 VM avec
  Docker pré-installé) en une seule commande
- Vérifier et diagnostiquer la connectivité réseau entre vos
  machines virtuelles
