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

Par défaut :  
* clavier → stdin  
* écran → stdout / stderr  

# Redirections (>, >>, <)
```bash
ls > file.txt      # écrase le fichier
ls >> file.txt     # ajoute à la fin
wc -l < file.txt   # Le nombre de lignes de fichier file.txt (Le fichier devient l’entrée de la commande)
`````
# Pipes
```bash
ls | grep log              # Affichier les fichier qui ont un nom qui contient log
cat app.log | grep log     # Afficher les lignes qui contiennent le mot log
`````

# Cas pratiques
### 1. Observer le comportement en direct d’un fichier log et afficher uniquement les lignes qui contiennent le mot ERROR
```bash
tail -f logs/app.log | grep ERROR
`````

