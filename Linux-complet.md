# Raccourcis :
Maj+Ctrl+L : Clear console, ou bien écrire la commande : clear  
Maj+Ctrl+C : Copier  
Maj+Ctrl+V : Coller  
Maj+Ctrl+F  

# Répertoires essentiels
<!--StartFragment-->
Dossier | Rôle | Cas réel
-- | -- | --
/ | Racine | Point de départ de tout
/home | Dossiers utilisateurs | Ton code, scripts
/etc | Configurations système | Spring, Nginx, Docker
/var | Données variables | Logs, cache
/usr | Programmes système | Java, Git
/opt | Logiciels optionnels | Apps custom
/bin | Commandes essentielles | ls, cp, bash
/sbin | Admin système | systemctl
/tmp | Fichiers temporaires | Nettoyé automatiquement
<!--EndFragment-->

# Navigation dans le système > Commandes essentielles  
<!--StartFragment-->
Commande| Explication
-- | -- 
**pwd**| affiche le répertoire courant 
**ls -l**| Liste détaillée 
**ls -a**| Inclut les fichiers cachés
**cd /etc**|Change de repertoire
**cd ..**|Remonte d'un niveau
**cd ~**|Retour au Home
<!--EndFragment-->

# Créer et manipuler des fichiers / dossiers
```bash
touch file.txt          # créer un fichier vide
mkdir test              # créer un dossier
mkdir -p a/b/c          # créer arborescence
cp file.txt file2.txt   # copier
mv file2.txt test/      # déplacer / renommer
rm file.txt             # supprimer fichier
rm -r test/             # supprimer dossier
`````
# Lire le contenu des fichiers
```bash
cat file.txt        # affiche tout (petits fichiers)
less file.txt       # lecture interactive (recommandé)
head file.txt       # premières lignes
tail file.txt       # dernières lignes
tail -f app.log     # suivi en temps réel (logs)
`````

<!--StartFragment-->
# Les flux Linux  
Chaque commande Linux utilise 3 flux:  
Flux | Nom | Description
-- | -- | --
0 | stdin | entrée
1 | stdout | sortie normale
2 | stderr | erreurs
<!--EndFragment-->

> Par défaut :  
> * clavier → stdin  
> * écran → stdout / stderr  

# Redirections (>, >>, <)
```bash
ls > file.txt       # écrase le fichier

# Rediriger les résultats de la commande dans un fichier
command > error.txt 
cat app.log | grep ERROR > errors.log

ls >> file.txt      # ajoute à la fin
wc -l < file.txt    # Le nombre de lignes de fichier file.txt (Le fichier devient l’entrée de la commande)
`````
# Pipes  
Le pipe envoie la sortie d’une commande vers l’entrée de la suivante.  
```bash
commande1 | commande2
`````
```bash
ls | grep log              # Afficher les fichier qui ont un nom qui contient log
cat app.log | grep log     # Afficher les lignes qui contiennent le mot log
`````
# Modifier un fichier sous Linux  
* Modifier rapidement
```bash
echo "Nouvelle ligne" >> file.txt     #Pas interactif, mais rapide
`````
* nano
```bash
nano file.txt          # Modifier directement | CTRL + O → enregistrer | CTRL + X → quitter
`````
* Vi/Vim
```bash
vi file.txt
`````

> Modes :  
> i → insertion  
> ESC → commande  
> :w → enregistrer  
> :q → quitter  
> :wq → enregistrer & quitter  
> :q! → quitter sans sauvegarder  

* Modifier via redirection
```bash
echo "test" > file.txt
`````
# Consulter un fichier sous Linux
###  Affichage brut  
```bash
cat file.txt
`````
> À utiliser quand :  
> Fichier très petit  
> Besoin d’un affichage rapide    
   
###  Lecture interactive Less
```batch
less file.txt
`````
> À utiliser quand:  
> Fichier moyen ou gros  
> Logs de production  
> Besoin de rechercher / naviguer  
> lire une sortie de commande sans inonder le terminal  

* Navigation:  
<!--StartFragment-->
Touche | Action
-- | --
↓ / ↑ | ligne par ligne
PageDown / PageUp | page par page
Space | page suivante
G | aller à la fin
g | aller au début
q | Quitter
<!--EndFragment-->  

* Recherche:  
<!--StartFragment-->
Touche | Action
-- | --
/mot | chercher mot
n | occurrence suivante
N | occurrence précédente
<!--EndFragment-->

* Utilisation avancé :   
a) Afficher les numéros de ligne :  
```batch
less -N file.txt
`````

b) Suivre un fichier (comme tail -f)   
```batch
less +F file.txt

# CTRL + C → quitter le suivi
`````

c) less avec pipes
```batch
kubectl logs pod | less
ps aux | grep java | less
ps aux | less

# ps aux
# → affiche tous les processus du système
# |
# → envoie la sortie vers une autre commande
# less
# → permet de consulter cette sortie propremen
`````

### head – Début du fichier
```batch
head file.txt
head -n 20 file.txt
```
> À utiliser quand: 
> Vérifier le format  
> Lire les premières lignes (CSV, config)  

### tail – Fin du fichier
```batch
tail file.log
tail -n 20 file.log
`````
> À utiliser quand:  
> Lire les dernières lignes  
> Logs récents  

### tail -f – Suivi en temps réel (PROD)  
```batch
tail -f file.log
tail -f file.log | grep ERROR
`````
> À utiliser quand :  
> Application en cours d’exécution  
> Monitoring live  

###  Avec filtrage (grep)
```batch
grep ERROR file.log
`````
> À utiliser quand :  
> Chercher une info précise  
> Analyser des logs  

# Permissions & Utilisateurs
###  Définitions  
User (utilisateur)
 - Un **user** représente une personne ou un service
 - Chaque fichier a **un seul propriétaire**
 - Le propriétaire contrôle principalement le fichier

Group (groupe)
 - Un **group** est un **ensemble d’utilisateurs**
 - Un fichier a **un seul groupe associé**
 - Tous les membres du groupe partagent les mêmes droits  

### Comprendre les permissions
```batch
ls -l

# Résultat:
-rw-r--r-- 1 user dev 2456 fichier.txt

- rw- r-- r--
│  │   │   │
│  │   │   └── autres (others)
│  │   └────── groupe (group)
│  └────────── propriétaire (user)
└───────────── type de fichier
```
Types de fichiers
 - `-` : fichier classique
 - `d` : dossier
 - `l` : lien symbolique  

Droits et leur signification

| Droit | Fichier | Dossier |
|-----|--------|--------|
| r | lire le contenu | lister le dossier |
| w | modifier | créer / supprimer |
| x | exécuter | entrer dans le dossier |

⚠️ **Sans `x` sur un dossier, impossible d’y accéder**

### Modifier les permissions (`chmod`)
* Mode symbolique :
```batch
# Ajouter le droit de lecture au propriétaire
chemod u+r file.txt

#Ajouter le droit d'ecriture au groupe
chmod g+w file.txt

# Retirer le droit de lecture pour les autres utilisateurs (Others)
chmod o-r file.txt
```
* Mode numérique :  
Les permissions sont définies par 3 chiffres :  
            [user][group][others]  
Chaque chiffre est la somme des droits accordés.   
Valeur de chaque droit :  

<!--StartFragment-->
Droit | Lettre | Valeur
-- | -- | --
Lecture | r | 4
Écriture | w | 2
Exécution | x | 1
<!--EndFragment-->
👉 On additionne les valeurs pour obtenir le chiffre.   

Exemple 1 — chmod 755 script.sh
```batch
7   5   5
│   │   │
│   │   └── others
│   └────── group
└────────── user
```

👤 User = 7  
r (4) + w (2) + x (1) = 7
→ rwx

👥 Group = 5  
r (4) + x (1) = 5
→ r-x

🌍 Others = 5  
r (4) + x (1) = 5
→ r-x

📌 Résultat : 
rwx r-x r-x
👉 Script exécutable par tout le monde, mais modifiable uniquement par le propriétaire.

<!--StartFragment--> * Pourquoi ces valeurs sont des standards serveur

Permission | Usage
-- | --
755 | scripts, binaires
644 | fichiers config, code
700 | scripts sensibles
600 | secrets, clés
775 | dossiers partagés
777 | ❌ à éviter
<!--EndFragment-->


Astuce mentale:  

7 → tout  

6 → lire + écrire  

5 → lire + exécuter  

4 → lire  

0 → rien  

<br>  
    
* Cas développeur
```batch
# Rend un script exécutable
chmod +x script.sh

# Exécute le script
./script.sh
```
### Propriétaire & groupe (`chown`, `chgrp`)
* Changer le propriétaire  
```batch
# Changer le propriétaire d'un fichier
shown user file.txt

# Change le propriétaire ET le groupe
chown user:dev file.txt

# Change propriétaire et groupe sur tout un dossier (Changement Récursif)
chown -R user:dev dossier/
```
### Utilisateurs & groupes
```batch
# Affiche le nom de l’utilisateur courant
whoami

# Affiche l’UID, le GID et les groupes
id

# Affiche les groupes de l’utilisateur
groups

# Ajouter un utilisateur
sudo adduser userdev

# Crée un nouveau groupe nommé dev
sudo groupadd dev

# Vérifie que le groupe existe
getent group dev

# Ajoute l’utilisateur au groupe dev
sudo usermod -aG dev username
⚠️ `-aG` est **obligatoire** pour ne pas supprimer les groupes existants

# Affiche les membres du groupe docker
getent group docker

# Liste les groupes et utilisateurs associés
grep docker /etc/group
```
<br>  
    
* Réflexes Dev / DevOps

```batch
# Vérifier permissions et propriétaire
ls -l

# Vérifier son identité
id
> Le résultat : uid=1000(john) gid=1000(john) groups=1000(john),27(sudo),999(docker)
   Interprétation :
     uid → identifiant utilisateur (user principal)
     gid → groupe principal de l’utilisateur
     groups → tous les groupes auxquels l’utilisateur appartient


# Donner accès à un groupe projet
chown -R user:dev /opt/app
chmod -R 775 /opt/app

# Donner accès Docker à un user
sudo usermod -aG docker $USER
```
# Variables d’environnement Linux
Une variable d’environnement est une clé = valeur, 
stockée en mémoire par le système
accessible par le shell, les scripts et les applications
utilisée pour configurer le comportement sans modifier le code  

👉 Exemple :
```batch
JAVA_HOME=/usr/lib/jvm/java-17
```

### Variables d’environnement les plus importantes 
* Variables système / utilisateur
<!--StartFragment--> 

Variable | Rôle
-- | --
$USER | utilisateur courant
$HOME | répertoire personnel
$PWD | dossier courant
$PATH | chemins des exécutables
$SHELL | shell utilisé
$LANG | langue / locale
$TERM | type de terminal
$HOSTNAME | nom de la machine
<!--EndFragment-->    

* Variables développeur / runtime
<!--StartFragment--> 
Variable | Usage
-- | --
$JAVA_HOME | JDK
$SPRING_PROFILES_ACTIVE | profil Spring
$NODE_ENV | environnement Node
$MAVEN_HOME | Maven
$KUBECONFIG | cluster Kubernetes
$EDITOR | éditeur par défaut
<!--EndFragment-->

### Lire et afficher les variables
```batch
#Liste toutes les variables d’environnement
printenv

# Variante
env
```

* Variable spécifique :
```batch
echo $HOME
echo $PATH

```
### Créer une variable d’environnement
* Temporaire (session courante)
```batch
export MY_VAR=ma_valeur

```
> Disponible:  
> dans le terminal courant  
> dans les processus enfants  
> ❌ Disparaît à la fermeture du terminal  

* Persistante (utilisateur)  
Dans les fichiers cachés qui se trouve dans home ~/.bashrc ou ~/.profile :  
```batch
# Ouvrir  ~/.bashrc
nano ~/.bashrc

# Ajouter une variable (Coller la ligne ci-dessous dans le nano)
export MY_VAR=ma_valeur

# Appliquer sans redémarrer le terminal
source ~/.bashrc

# Afficher la variable
echo $MY_VAR

```
>  Rôle de ~/.bashrc et ~/.profile :   
> > Ces fichiers sont des scripts exécutés automatiquement par Linux   
> >  
> > ~/.bashrc   
> > ➜ exécuté à chaque ouverture de terminal  
> > ➜ À mettre dedans: Variables globales utilisateur, Initialisation de l’environnement, PATH, JAVA_HOME, LANG   
> > Exemple:  
> > ```batch
> > export JAVA_HOME=/usr/lib/jvm/java-17  
> > export PATH=$PATH:$JAVA_HOME/bin   
> > ```
> > ~/.profile    
> > ➜ exécuté à la connexion utilisateur  
> > ➜ À mettre dedans: Aliases, Fonctions, Variables liées au shell, Prompt  
> > Exemple:  
> > ```batch
> > alias ll='ls -lh'  
> > export EDITOR=nano  
> > ```
> > 👉 En y mettant une variable, elle sera recréée automatiquement.  
> > .profile → environnement utilisateur
> > .bashrc → confort du shell  
  
* Variables système globales & $PATH  
 1. /etc/environment :  est un fichier système lu : au login, pour tous les utilisateurs indépendamment du shell (bash, sh, zsh…)  

👉 Ce n’est PAS un script, juste des paires clé=valeur.
```batch
JAVA_HOME=/usr/lib/jvm/java-17
SPRING_PROFILES_ACTIVE=prod
```
> Ces variables sont :  
> - disponibles pour tous les users  
> - accessibles par les applications  
> - persistantes après reboot  
  
> Quand l’utiliser ?  
> ✔️ Outils système  
> ✔️ Variables communes  
> ✔️ Serveurs multi-utilisateurs  
> ✔️ Services (Java, Docker, agents)   
  
 2. $PATH — la variable la plus critique  
Quand on tape une commande comme ls, Linux cherche un exécutable, son chemin se trouve dans $PATH.  
    
* Ajouter un outil au PATH :  
```batch 
Tu installes un outil dans :
/opt/mytool/bin/mytool

# Sans PATH
/opt/mytool/bin/mytool

#Avec PATH 
mytool

Ajout dans PATH
export PATH=$PATH:/opt/mytool/bin

# Attention risque d'ecraser la PHATH !!!!!!!!!
export PATH=/opt/mytool/bin

```

> Bonnes pratiques serveur  
> 1. Toujours ajouter au PATH ($PATH:...)  
> 2. Modifier le PATH :  
>  - .profile (user)  
>  - /etc/environment (global)  
>   
> Tester avant de fermer la session

* Cas DevOps réels
```batch
JAVA_HOME=/usr/lib/jvm/java-17
PATH=$PATH:$JAVA_HOME/bin
```

# Processus & services Linux
## Processus Linux  
Un processus est, Un programme en cours d’exécution, avec :  
 un PID (Process ID)    
 un parent (PPID)    
 un environnement  
 des droits  
 un état  
    
> Quand tu ouvres un terminal, un shell (bash) démarre, ce shell est un processus
> chaque commande lance un processus enfant. Un processus enfant hérite des variables d’environnement du parent.
    
Exemple :  
```batch
java -jar app.jar
```
> Linux :  
> 1. charge le binaire java  
> 2. crée un processus  
> 3. lui donne un PID  
> 4. lui transmet l’environnement (PATH, JAVA_HOME, etc.)  

<br>  
    
### Lister les processus  
```batch
# Affiche les processus du terminal courant uniquement.
ps
```
```batch
ps aux

# Résultats
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.2  0.2 225332  9052 ?        Ss   09:05   0:02 /sbin/init spla

Colonnes importantes :
> USER : propriétaire
> PID : identifiant du processus
> %CPU / %MEM : ressources
> COMMAND : commande lancée

```
> Explication :  
> a → processus de tous les utilisateurs  
> u → affichage détaillé (user, CPU, mémoire)   
> x → processus sans terminal (services, daemons)  

> > 👉 C’est la commande de base pour debugger un service.  

 <br>  

### Rechercher   
```batch
ps aux | grep java
```  
   <br>  
 <br>  
  
### En temp réel  
```batch
top
```
> Vue temps réel des processus :
>  - CPU
>  - RAM
>  - état (running, sleeping…)  
    
> > Très utile pour :  voir un process Java qui consomme trop et diagnostiquer un batch bloqué  

 <br>     
   
### États d’un processus
<!--StartFragment-->

État | Signification
-- | --
R | Running
S | Sleeping
D | Waiting IO
Z | Zombie (⚠️)
T | Stopped

> 👉 Un zombie = processus terminé mais non récupéré par le parent  
> 👉 Mauvaise gestion côté application ou script
<!--EndFragment-->  
<br>  
<br>  
    
### Hiérarchie des processus (parent / enfant)
```batch
ps -ef
```  
> -e → tous les processus  
> -f → format complet  
> Regarde : PID, PPID   

<br>  
<br>  
    
### Tuer un process  
```batch
kill <PID_parent>

```

> Si on tue le parent les enfants meurent (sauf exceptions).  

<br>  
<br>      

## Services Linux (daemons)

Processus vs service
<!--StartFragment-->
Processus | Service
-- | --
Manuel | Automatique
Lié à un terminal | En arrière-plan
Temporaire | Persistant
Utilisateur | Systèm
<!--EndFragment-->  
  
<br>  
  
* Exemples de services :  
ssh  
nginx  
docker  
postgresql  
backend Spring Boot  
<br>  
    
### systemd : le chef d’orchestre  
systemd est : Le gestionnaire de services et processus système  
Il :  
démarre les services au boot  
surveille leur état  
les redémarre si crash  
gère leur environnement  

<br>  
  
### La commande systemctl  
Interface principale pour parler à systemd.  
<br>  
  
### Vérifier l’état d’un service
```batch
systemctl status ssh
```
> Détail :  
> actif / inactif  
> PID du service  
> logs récents  
> erreurs éventuelles  

> > C’est LA commande réflexe quand “ça ne marche pas”.  

<br>  
   
### Démarrer/Arrêter un service  
```batch
# Démarrer nginx
systemctl start nginx

# Arrêter nginx
systemctl stop nginx
```  
<br>  
   
### Activer/ désactiver un service au démarrage  
```batch
systemctl enable nginx

systemctl disable nginx

```
<br>  
  
* Un service systemd = un environnement contrôlé
Un service n’hérite PAS de ton .bashrc ou .profile. Pas de shell interactif et un environnement minimal et sécurisé.

<br>  
  
### Voir l’environnement d’un service 
```batch
systemctl show my-service
# ou bien
systemctl show my-service | grep Environment
```

<br>  

### Kill proprement un processus
```batch
kill PID
# arrêt brutal
kill -9 PID
```

<br>  
  
### définir des variables pour un service  
Un service systemd :  
❌ n’utilise PAS ~/.bashrc  
❌ n’utilise PAS ~/.profile  
❌ n’hérite PAS de shell  

> 👉 Il démarre dans un environnement isolé et sécurisé  
> > Donc si une application a besoin de variables 👉 Il faudra les définir dans systemd  
<br>  
  
### Où définir les variables pour un service ?  
#### 1. Méthode 1 — Directement dans le fichier .service (la plus courante)  
Exemple : /etc/systemd/system/my-app.service  
```batch
Description=Application Spring Boot
After=network.target

[Service]
User=appuser
WorkingDirectory=/opt/my-app

# Variables d'environnement---------------------
Environment="JAVA_HOME=/usr/lib/jvm/java-17"    |
Environment="SPRING_PROFILES_ACTIVE=prod"       |
Environment="DB_HOST=localhost"                 |
#------------------------------------------------

ExecStart=/usr/bin/java -jar app.jar
Restart=always

[Install]
WantedBy=multi-user.target
```
<br>  
  
* Appliquer les changements  
```batch
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl restart my-app
```
> 📌 Obligatoire sinon systemd ignore les changements  

<br>  
  
#### 2. Méthode 2 — Fichier d’environnement externe (best practice prod)  — EnvironmentFile  
[ 1 service = 1 fichier .service + 1 fichier .env ]  
- fichier .service:   
décrit comment démarrer le service, il a une structure stable   
Ce fichier est : versionné, auditable, stable dans le temps  
Exemple : 
```batch
[Service]
User=appuser

# EnvironmentFile = injecter une configuration dans un service, pas dans le système
EnvironmentFile=/etc/my-app/my-app.env
EnvironmentFile=/etc/my-app/my-app-secrets.env
WorkingDirectory=/opt/my-app
ExecStart=/usr/bin/java -jar app.jar
Restart=always
```
- fichier .env:   
contient la configuration métier et technique, change selon l’environnement  
Ce fichier est : différent en dev / recette / prod, souvent non versionné, géré par DevOps / CI  
Exemple :   
```batch
SPRING_PROFILES_ACTIVE=prod
DB_HOST=db-prod
DB_PORT=5432
JAVA_OPTS=-Xms512m -Xmx1024m

```
> Règles importantes :
> > VAR=valeur  
> > pas de export  
> > pas de quotes nécessaires  
> > pas d’espaces autour du =  
```batch

 APP_ENV = production # ❌ Mauvais

 APP_ENV=production  # ✅ Bon

```
📌 Remarque  
On pourrais tout à fait avoir plusieurs fichiers env :  
```batch
EnvironmentFile=/etc/my-app/base.env
EnvironmentFile=/etc/my-app/prod.env
EnvironmentFile=/etc/my-app/secrets.env
```
> ➡️ systemd les lit dans l’ordre  
> ➡️ une variable peut être écrasée  
<br>  
  

Cas réel:  
/etc/my-app/  
 ├── my-app.service  
 ├── my-app.env  
 └── secrets.env (permissions strictes)  

> 🔐 Sécurité (très important)  
> > Les fichiers .env peuvent avoir des droits :  chmod 600 my-app.env
> > Le .service est souvent lisible par tous  
> > Meilleure gestion des secrets  

> 4️⃣ Audit & conformité  
> > Le même .service sur tous les environnements  
> > seules les variables changent  
> > traçabilité claire  

<br>  
  
#### 3. Méthode 3 — Override systemd (sans toucher au fichier):  
paquets installés via apt  
```batch
sudo systemctl edit docker
# Cela ouvre un fichier override :
[Service]
Environment="HTTP_PROXY=http://proxy:8080"
```
> ✔️ Très utilisé en infra / ops
> ❌ Rarement utilisé par les devs seuls
> 📌 systemd fusionne avec le fichier original. 👉 Très important en environnement contrôlé.
  
<br>
  
* PATH et services (point critique sécurité)
```batch
# Par défaut :
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin

# ❌ Risque :mauvais binaire, fail au démarrage
ExecStart=java -jar app.jar

#Toujours :
ExecStart=/usr/bin/java -jar app.jar
```

#### Différence Environment= vs EnvironmentFile= 
- Environment=
```batch
Environment="JAVA_HOME=/usr/lib/jvm/java-17"

```
> Caractéristiques :  
> > défini directement dans le .service  
> > lisible par tous  
> > rapide  
> > peu flexible  

> Usage recommandé :  
> > variables techniques  
> > stables  
> > non sensibles  
- EnvironmentFile=  
```batch
EnvironmentFile=/etc/my-app/my-app.env

```
> Caractéristiques :  
> > fichier externe  
> > permissions contrôlées  
> > modifiable sans toucher au service  
> > compatible CI/CD  

> Usage recommandé :  
> > configuration métier  
> > secrets  
> > profils  
> > ports  
<br>  
  
### Comment debugger une variable absente  
* Étape 1 — Vérifier le fichier : 
```batch
sudo cat /etc/my-app/my-app.env

``` 
> 👉 Attention à :  
> espaces  
> fautes de frappe  
> = mal placé  
* Étape 2 — Vérifier que systemd la voit  
```batch
systemctl show my-app | grep Environment

``` 
* Étape 3 — Vérifier dans le processus  
```batch
#Récuperer le MainPID
sudo systemctl show my-app --property=MainPID

# Afficher l'environnement réel
sudo cat /proc/<PID>/environ | tr '\0' '\n'

``` 
* Étape 4 — Vérifier les logs  
```batch
journalctl -u my-app -xe
```
### systemd vs Docker vs Kubernetes
<!--StartFragment-->
systemd | Docker | Kubernetes
-- | -- | --
.service | Dockerfile | Deployment
Environment | ENV | env
EnvironmentFile | --env-file | ConfigMap
secrets.env | --secret | Secret

<!--EndFragment-->

* Exemple Docker :  
```batch
docker run --env-file my-app.env my-image
# identique à 
EnvironmentFile=my-app.env
```
* Exemple Kubernetes  
```batch
envFrom:
  - configMapRef:
      name: my-app-config
  - secretRef:
      name: my-app-secrets

# Identique à plusieurs EnvironmentFile
```
<br> 
  
# Linux Networking — Fondamentaux (Partie 1)  

🎯 Pourquoi le réseau Linux est fondamental. Tout ce qui suit dépend du réseau :  

- applications backend (Spring Boot)  
- microservices  
- Docker  
- Kubernetes  
- debugging prod (timeouts, services injoignables)  

> 👉 Docker et Kubernetes n’inventent rien  
> 👉 Ils exploitent le réseau Linux  

## Les briques fondamentales du réseau  

Dans Linux, tout repose sur 4 concepts :  

1-Interface réseau  
2-Adresse IP  
3-Port  
4-Processus (application)  

### 1. Interface réseau  

Une interface réseau est le point d’entrée/sortie réseau d’une machine.  

Exemples :  

* eth0 → carte réseau Ethernet  

* wlan0 → Wi-Fi  

* lo → loopback (localhost)  

* docker0 → réseau Docker  

Voir les interfaces :  
```batch
# Liste toutes les interfaces réseau
ip addr

# Ou bien
ip link

# Exemple de résultat:
2: eth0: <UP>
    inet 192.168.1.20/24
```
> 🧠 À retenir :  
> sans interface UP, aucune communication possible  
> une interface ≠ une application  

<br> 
  
### 2. Adresse IP  

L’adresse IP identifie une machine ou une interface sur un réseau, et le masque détermine quelle partie représente le réseau et quelle partie la machine. Par exemple, 172.17.0.2/16 indique qu’un conteneur appartient à un réseau 172.17.0.0/16..  

Une interface peut avoir plusieurs IP  
```text
eth0:
  192.168.1.10 → dev
  192.168.1.20 → preprod
  192.168.1.30 → prod

# 👉 Très courant en environnement serveur
# 👉 Une seule interface physique, plusieurs contextes logiques
```
Ajouter une IP (exemple) : 
```batch
# Ajoute une IP supplémentaire à eth0
sudo ip addr add 192.168.1.30/24 dev eth0
```
<br>
  
### 3. Port
<html>
<body>
<!--StartFragment-->
<p data-start="1988" data-end="2036">Un <strong data-start="1991" data-end="1999">port</strong> identifie un <strong data-start="2013" data-end="2024">service</strong> sur une IP.</p>


Élément | Rôle  
-- | --
IP | Machine
Port | Application

</div></div>
<p data-start="2112" data-end="2122">Exemples :</p>
<ul data-start="2123" data-end="2197">
<li data-start="2123" data-end="2136">
<p data-start="2125" data-end="2136"><code data-start="2125" data-end="2129">80</code> → HTTP</p>
</li>
<li data-start="2137" data-end="2152">
<p data-start="2139" data-end="2152"><code data-start="2139" data-end="2144">443</code> → HTTPS</p>
</li>
<li data-start="2153" data-end="2175">
<p data-start="2155" data-end="2175"><code data-start="2155" data-end="2161">8080</code> → Spring Boot</p>
</li>
<li data-start="2176" data-end="2197">
<p data-start="2178" data-end="2197"><code data-start="2178" data-end="2184">5432</code> → PostgreSQL</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
<br>
  
### 4. Processus (application)  
Une application est un processus Linux.  

Exemples :  

Java → Spring Boot  

Nginx  

PostgreSQL  

Voir les processus réseau :  
```batch
# Voir qui écoute sur quels ports
ss -tuln
```
<br>
  
### Comment une requête arrive à l'application  
```batch
curl http://192.168.1.20:8080
```
Le chemin est :  

1. Le réseau trouve l’IP 192.168.1.20  

2. Le paquet arrive sur l’interface eth0  

3. Linux voit le port 8080  

4. Linux transmet au processus Java  

5. Spring Boot répond  

> 🧠 L’interface reçoit  
> 🧠 Le port trie  
> 🧠 L’application traite  

<br>
  
Exemple concret : Spring Boot + Interface :  
```text
# Configuration Spring Boot
server:
  port: 8080
```
Par défaut :  
```text
# 👉 L’application écoute sur toutes les interfaces
0.0.0.0:8080
```
### Restreindre une application à une IP  
```text
server:
  address: 192.168.1.20
  port: 8080
```
Vérification :  
```batch
ss -tuln | grep 8080
```
Résultat :
```batch
192.168.1.20:8080
```
> ⚠️ Si l’interface tombe, l’application tourne toujours mais elle devient injoignable
> ```batch
> sudo ip link set eth0 down
> ```

<br>  
Résumé :   

```batch  
[ Client ]  
    |  
[ Interface ]  
    |  
[ IP ]  
    |  
[ Port ]  
    |  
[ Processus ]  
```

> ✅ À retenir absolument:  
> * Une interface peut avoir plusieurs IP  
> * Une application écoute sur une IP + port  
> * Linux fait le routage  
> * Docker / Kubernetes reposent sur ce modèle  

# Linux Networking — DNS & Résolution de noms (Partie 2)









# Cas pratiques
### 1. Observer le comportement en direct d’un fichier log et afficher uniquement les lignes qui contiennent le mot ERROR  

  


