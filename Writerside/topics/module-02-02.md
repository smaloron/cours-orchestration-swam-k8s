# Installation et premiers pas

## Introduction

Vous savez maintenant ce qu'est Multipass et pourquoi il est
l'outil idéal pour notre formation. Mais un outil, aussi bon
soit-il, ne sert à rien tant qu'il n'est pas installé et maîtrisé.

Pensez à votre premier jour dans un nouveau bureau. Avant de
commencer à travailler, vous devez installer votre poste : brancher
l'écran, configurer votre session, retrouver vos raccourcis. C'est
un investissement de temps qui paraît improductif, mais qui conditionne
toute votre efficacité future. L'installation de Multipass, c'est
exactement cela : quelques minutes pour vous doter d'un outil que
vous utiliserez intensivement pendant toute la formation.

### Installation sur les différents systèmes

Comment installe-t-on Multipass ? La réponse dépend de votre système
d'exploitation, mais le processus reste simple dans tous les cas.
Canonical propose des installeurs pour les trois grandes plateformes.

#### Installation sur macOS

Sur macOS, vous avez deux options. La plus courante utilise Homebrew,
le gestionnaire de paquets populaire :

```bash
# Installation via Homebrew
brew install --cask multipass
```

Si vous n'utilisez pas Homebrew, téléchargez l'installeur `.pkg`
depuis le site officiel de Multipass
(https://multipass.run/install) et suivez l'assistant.

Après l'installation, Multipass utilise par défaut HyperKit comme
hyperviseur. Vous pouvez vérifier le backend actif avec :

```bash
# Vérifier le backend hyperviseur
multipass get local.driver
```

#### Installation sur Windows

Sur Windows, deux prérequis importants :

- **Windows 10/11 Pro ou Enterprise** est nécessaire pour Hyper-V
- Si vous êtes sur Windows Home, Multipass utilisera VirtualBox
  comme backend (à installer séparément)

Téléchargez l'installeur `.exe` depuis https://multipass.run/install
et lancez-le. L'assistant vous proposera d'activer Hyper-V si ce
n'est pas déjà fait (un redémarrage sera nécessaire).

Après installation, ouvrez PowerShell ou le terminal Windows :

```powershell
# Vérifier l'installation
multipass version
```

#### Installation sur Linux

Sur les distributions basées sur Ubuntu/Debian, l'installation
passe par Snap :

```bash
# Installation via Snap (Ubuntu/Debian)
sudo snap install multipass

# Vérification
multipass version
```

Sur les autres distributions, consultez la documentation officielle
pour les instructions spécifiques.

#### Vérification commune à tous les systèmes

Quel que soit votre OS, vérifiez que tout fonctionne avec :

```bash
# Version installée
multipass version

# Lancer une VM de test
multipass launch --name test-vm

# Vérifier qu'elle tourne
multipass list

# Se connecter
multipass shell test-vm

# Supprimer la VM de test
exit
multipass delete test-vm
multipass purge
```

Si la commande `multipass launch` réussit et que vous obtenez un
shell Ubuntu, votre installation est fonctionnelle.

#### Exercice 1

Installez Multipass sur votre machine et vérifiez son bon
fonctionnement en lançant une VM de test. Notez la version
installée et le backend hyperviseur utilisé.

##### Correction exercice 1 {collapsible="true"}

Voici les commandes à exécuter, adaptées à votre système :

**Installation** (choisir selon votre OS) :

```bash
# macOS
brew install --cask multipass

# Linux (Ubuntu/Debian)
sudo snap install multipass

# Windows : installeur graphique depuis
# https://multipass.run/install
```

**Vérification** :

```bash
# Afficher la version
multipass version
# Résultat attendu : multipass 1.x.x

# Vérifier le backend
multipass get local.driver
# Résultat attendu : qemu, hyperkit,
# ou hyper-v selon votre OS

# Lancer une VM de test
multipass launch --name test-install

# Vérifier la liste des VM
multipass list
# Résultat attendu : test-install Running ...

# Se connecter et vérifier
multipass shell test-install
# Vous êtes maintenant dans la VM
cat /etc/os-release
# Résultat : Ubuntu ...
exit

# Nettoyage
multipass delete test-install
multipass purge
```

### Commandes essentielles

Quelles sont les commandes que vous utiliserez au quotidien avec
Multipass ? Comme tout bon outil en ligne de commande, Multipass
s'organise autour d'un ensemble de sous-commandes. Comparons-les
au cycle de vie d'un document : vous le créez, vous l'ouvrez, vous
travaillez dessus, vous le fermez, et parfois vous le supprimez.

Voici le cycle de vie complet d'une VM Multipass :

```mermaid
stateDiagram-v2
    [*] --> Créée : multipass launch
    Créée --> Running : (automatique)
    Running --> Stopped : multipass stop
    Stopped --> Running : multipass start
    Running --> Deleted : multipass delete
    Stopped --> Deleted : multipass delete
    Deleted --> [*] : multipass purge
    Deleted --> Running : multipass recover
```

Les commandes se répartissent en quatre catégories :

**Création et lancement** :

```bash
# Lancer une VM avec le nom par défaut
multipass launch

# Lancer une VM nommée
multipass launch --name ma-vm

# Lancer avec une version Ubuntu spécifique
multipass launch 22.04 --name ma-vm-jammy
```

**Inspection et information** :

```bash
# Lister toutes les VM
multipass list

# Informations détaillées sur une VM
multipass info ma-vm

# Se connecter en shell interactif
multipass shell ma-vm

# Exécuter une commande sans ouvrir de shell
multipass exec ma-vm -- ls -la /home/ubuntu
```

**Arrêt et gestion** :

```bash
# Arrêter une VM
multipass stop ma-vm

# Redémarrer une VM
multipass start ma-vm

# Arrêter toutes les VM
multipass stop --all
```

**Suppression et nettoyage** :

```bash
# Marquer une VM pour suppression
multipass delete ma-vm

# Récupérer une VM supprimée (avant purge)
multipass recover ma-vm

# Supprimer définitivement les VM marquées
multipass purge
```

<note>
La commande `multipass delete` ne supprime pas immédiatement la VM.
Elle la marque comme "deleted". Seule la commande `multipass purge`
libère réellement l'espace disque. C'est un filet de sécurité
contre les suppressions accidentelles.
</note>

### Personnalisation des ressources

Vous allez bientôt créer des VM qui hébergeront Docker, voire des
composants Kubernetes. Les ressources par défaut d'une VM Multipass
(1 CPU, 1 Go de RAM, 5 Go de disque) risquent de ne pas suffire.
Heureusement, vous pouvez personnaliser chaque VM au lancement.

Les paramètres de personnalisation sont les suivants :

```bash
# VM avec ressources personnalisées
multipass launch \
  --name k8s-control \
  --cpus 2 \
  --memory 2G \
  --disk 20G
```

Voici les paramètres disponibles et leurs valeurs recommandées pour
notre formation :

| Paramètre | Défaut | Recommandé (Swarm) | Recommandé (K8s) |
|-----------|--------|-------------------|-------------------|
| `--cpus` | 1 | 1-2 | 2 |
| `--memory` | 1G | 1G-2G | 2G |
| `--disk` | 5G | 10G | 20G |
| `--name` | aléatoire | nommé | nommé |

<warning>
Les ressources sont allouées à la création et ne peuvent pas être
modifiées ensuite (sauf en recréant la VM). Prévoyez suffisamment
dès le départ, en gardant à l'esprit que vous aurez 3 VM
simultanées.
</warning>

Pour vérifier les ressources de votre machine hôte et calculer ce
que vous pouvez allouer :

```bash
# Voir les ressources d'une VM existante
multipass info k8s-control
```

Le résultat affiche entre autres :

```text
Name:           k8s-control
State:          Running
IPv4:           192.168.64.2
Release:        Ubuntu 24.04 LTS
Image hash:     ...
CPU(s):         2
Load:           0.08 0.03 0.01
Disk usage:     1.5G out of 19.2G
Memory usage:   256.7M out of 1.9G
Mounts:         --
```

### Transfert de fichiers

Comment échanger des fichiers entre votre machine hôte et une VM ?
C'est une question pratique essentielle : vous rédigerez souvent des
fichiers de configuration sur votre poste avant de les envoyer dans
la VM.

Multipass propose la commande `transfer` qui fonctionne dans les
deux sens :

```bash
# Copier un fichier de l'hôte vers la VM
multipass transfer mon-fichier.txt ma-vm:/home/ubuntu/

# Copier un fichier de la VM vers l'hôte
multipass transfer ma-vm:/home/ubuntu/resultat.log ./

# Copier plusieurs fichiers
multipass transfer f1.txt f2.txt ma-vm:/home/ubuntu/
```

La syntaxe utilise le format `nom-vm:chemin` pour désigner un
fichier dans une VM, exactement comme `scp` pour le transfert SSH.

#### Exemple pratique {id="exemple-transfert"}

Créons un fichier de configuration sur l'hôte et envoyons-le dans
une VM :

```bash
# Sur l'hôte : créer un fichier de config
echo "server_port=8080" > app.conf

# Transférer vers la VM
multipass transfer app.conf ma-vm:/home/ubuntu/

# Vérifier dans la VM
multipass exec ma-vm -- cat /home/ubuntu/app.conf
# Résultat : server_port=8080
```

#### Exercice 2

Réalisez les opérations suivantes :

1. Créez une VM nommée `web-server` avec 2 CPU, 2 Go de RAM et
   15 Go de disque
2. Affichez ses informations détaillées et notez son adresse IP
3. Créez un fichier `index.html` sur votre hôte avec le contenu
   `<h1>Bonjour Multipass</h1>`
4. Transférez ce fichier dans la VM
5. Vérifiez le contenu du fichier depuis la VM
6. Supprimez la VM et purgez

##### Correction exercice 2 {collapsible="true"}

Voici la séquence complète de commandes :

```bash
# 1. Création de la VM personnalisée
multipass launch \
  --name web-server \
  --cpus 2 \
  --memory 2G \
  --disk 15G

# 2. Informations détaillées
multipass info web-server
# Notez l'adresse IPv4 affichée
# (ex: 192.168.64.3)

# 3. Création du fichier HTML sur l'hôte
echo '<h1>Bonjour Multipass</h1>' > index.html

# 4. Transfert vers la VM
multipass transfer index.html \
  web-server:/home/ubuntu/

# 5. Vérification dans la VM
multipass exec web-server -- \
  cat /home/ubuntu/index.html
# Résultat : <h1>Bonjour Multipass</h1>

# 6. Nettoyage
multipass delete web-server
multipass purge
```

**Points d'attention** :

- L'adresse IP est attribuée automatiquement par Multipass.
  Elle change à chaque création de VM.
- Le fichier est transféré dans le répertoire `/home/ubuntu/`
  par défaut, car c'est le home de l'utilisateur `ubuntu`.
- La commande `purge` est indispensable pour libérer l'espace
  disque. Sans elle, la VM reste en état "Deleted".

## Exercice final

Vous devez préparer un mini-environnement de trois machines pour
un collègue qui va tester une application web. Créez trois VM
avec les spécifications suivantes :

- `lb` (load balancer) : 1 CPU, 512 Mo de RAM, 5 Go de disque
- `app-1` (serveur applicatif) : 2 CPU, 1 Go de RAM, 10 Go de
  disque
- `app-2` (serveur applicatif) : 2 CPU, 1 Go de RAM, 10 Go de
  disque

Pour chaque VM, affichez ses informations et notez son adresse IP
dans un fichier `inventaire.txt` sur votre hôte au format :

```text
lb: 192.168.x.x
app-1: 192.168.x.x
app-2: 192.168.x.x
```

Enfin, arrêtez toutes les VM, puis supprimez-les proprement.

### Correction exercice final {collapsible="true"}

```bash
# Création des trois VM
multipass launch \
  --name lb \
  --cpus 1 \
  --memory 512M \
  --disk 5G

multipass launch \
  --name app-1 \
  --cpus 2 \
  --memory 1G \
  --disk 10G

multipass launch \
  --name app-2 \
  --cpus 2 \
  --memory 1G \
  --disk 10G

# Vérification de l'état
multipass list
# Les 3 VM doivent apparaître en Running

# Récupération des adresses IP
multipass info lb | grep IPv4
multipass info app-1 | grep IPv4
multipass info app-2 | grep IPv4

# Création de l'inventaire (exemple)
cat <<EOF > inventaire.txt
lb: $(multipass info lb \
  | grep IPv4 | awk '{print $2}')
app-1: $(multipass info app-1 \
  | grep IPv4 | awk '{print $2}')
app-2: $(multipass info app-2 \
  | grep IPv4 | awk '{print $2}')
EOF

# Vérification
cat inventaire.txt

# Arrêt de toutes les VM
multipass stop --all

# Vérification de l'arrêt
multipass list
# Les 3 VM doivent être en Stopped

# Suppression et purge
multipass delete --all
multipass purge

# Vérification finale
multipass list
# Aucune VM ne doit apparaître
```

**Astuce** : la commande `cat <<EOF` combinée avec la substitution
de commande `$(...)` permet de construire automatiquement
l'inventaire sans copier-coller manuellement les adresses IP. Ce
type d'automatisation est une compétence précieuse en administration
système.

## Conclusion de la partie

Vous maîtrisez désormais les opérations fondamentales de Multipass :
installation, création de VM personnalisées, inspection, transfert
de fichiers et nettoyage. Ces commandes deviendront vos réflexes
quotidiens tout au long de la formation. Dans la partie suivante,
vous allez découvrir cloud-init, un mécanisme d'automatisation qui
transforme la création de VM en une opération entièrement
reproductible — un pas décisif vers l'infrastructure as code.
