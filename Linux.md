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
**pwd**&nbsp;&nbsp;&nbsp;&nbsp;# affiche le répertoire courant  
**ls**&nbsp;&nbsp;&nbsp;&nbsp;   &nbsp;     # liste les fichiers  
**ls -l **    # liste détaillée  
**ls -a **     # inclut fichiers cachés  
**cd /etc**    # change de répertoire  
**cd ..**      # remonte d’un niveau  
**cd ~**       # retour au home  

# Cas pratiques
### 1. Observer le comportement en direct d’un fichier log
```bash
tail -f logs/app.log
`````

