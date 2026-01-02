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

# Cas pratiques
### 1. Observer le comportement en direct d’un fichier log
```bash
tail -f logs/app.log
`````

