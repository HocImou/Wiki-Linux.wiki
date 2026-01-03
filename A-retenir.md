# 🐧 Pense-bête Linux — Fichiers, Redirections, Pipes & less

---

## 📁 Phase 1 — Commandes sur les fichiers

### 🔹 Lister et explorer
```batch
ls
ls -l
ls -lh
ls -a
pwd
cd /chemin/vers/dossier
```

### 🔹 Créer, copier, déplacer, supprimer
```batch
touch fichier.txt
mkdir dossier
cp fichier1.txt fichier2.txt
mv fichier.txt dossier/
rm fichier.txt
rm -r dossier/
```

⚠️ `rm -r` est **destructif** (pas de corbeille)

---

## 👀 Consulter le contenu d’un fichier

### 🔹 Affichage simple
```batch
cat fichier.txt
```
✔️ Petit fichier

---

### 🔹 Pagination
```batch
less fichier.txt
```

Commandes utiles dans `less` :
- `↓ ↑` : naviguer
- `Espace` : page suivante
- `b` : page précédente
- `/mot` : rechercher
- `n` / `N` : suivant / précédent
- `q` : quitter

✔️ **Commande à privilégier par défaut**

---

### 🔹 Début / fin de fichier
```batch
head fichier.txt
tail fichier.txt
tail -f fichier.log
```
✔️ Logs et monitoring

---

## ✏️ Modifier un fichier

### 🔹 Avec nano (simple)
```batch
nano fichier.txt
```

Raccourcis :
- `Ctrl + O` → sauvegarder
- `Ctrl + X` → quitter

---

### 🔹 Avec vi / vim (standard serveur)
```batch
vi fichier.txt
```

Bases :
- `i` → mode insertion
- `ESC` → quitter insertion
- `:w` → sauvegarder
- `:q` → quitter
- `:wq` → sauvegarder & quitter

---

## 🔁 Redirections

### 🔹 Sortie standard
```batch
ls > fichiers.txt
```
➡️ Écrase le fichier

```batch
ls >> fichiers.txt
```
➡️ Ajoute à la fin

---

### 🔹 Erreurs
```batch
commande 2> erreurs.txt
commande > sortie.txt 2>&1
```

---

## 🔗 Pipes (|)

Le pipe envoie la sortie d’une commande vers une autre.

```batch
ls | grep log
```
➡️ Affiche uniquement les fichiers contenant `log`

```batch
ps aux | grep java
```
➡️ Recherche des processus Java

---

## 📜 less avec pipe (indispensable)

```batch
ps aux | less
```

✔️ Permet :
- pagination
- recherche `/`
- navigation fluide

💡 **Pattern pro :**
```batch
commande | less
```

---

## 🧠 À retenir (essentiel)

- `less` > `cat` pour les fichiers volumineux
- Toujours utiliser `less` avec les pipes
- `>` écrase, `>>` ajoute
- `|` permet de chaîner les commandes
- `tail -f` pour les logs
- `nano` pour débuter, `vi` pour serveurs

---

## 🎯 Réflexe Dev / DevOps

```batch
ps aux | grep java | less
docker ps | less
kubectl get pods | less
journalctl -u service | less
```

---