# 🔐 Configurer une clé SSH pour GitHub

Ce guide explique comment générer et configurer une clé SSH **Ed25519** pour GitHub sous Windows, avec les bonnes pratiques de sécurité.

---

## 1. Pourquoi utiliser SSH avec GitHub ?

SSH permet à Git de s'authentifier auprès de GitHub sans saisir son mot de passe à chaque `push` ou `pull`.

Exemple d'URL SSH :

```text
git@github.com:username/mon-projet.git
```

SSH repose sur une paire de clés :

- **Clé privée** : reste uniquement sur votre ordinateur.
- **Clé publique** : peut être enregistrée sur GitHub.

> ⚠️ La clé privée ne doit **jamais** être envoyée à GitHub, commitée dans un dépôt ou partagée avec quelqu'un.

---

## 2. Prérequis

Vérifier que SSH est disponible :

```bash
ssh -V
```

Vérifier Git :

```bash
git --version
```

Sous Windows, **Git Bash** ou **PowerShell** peuvent être utilisés.

---

## 3. Vérifier les clés existantes

Avant de créer une clé, vérifier le contenu du dossier SSH :

### Git Bash

```bash
ls -la ~/.ssh
```

### PowerShell

```powershell
Get-ChildItem ~/.ssh
```

Une paire Ed25519 existante apparaît généralement sous la forme :

```text
id_ed25519
id_ed25519.pub
```

### Attention

Ne supprimez pas une clé existante sans vérifier à quels services elle est associée.

Il est possible d'avoir plusieurs clés SSH pour différents services ou comptes.

---

# 4. Générer une clé Ed25519

Ed25519 est le format recommandé pour une nouvelle clé SSH dans la plupart des cas.

```bash
ssh-keygen -t ed25519 -C "votre-email@example.com"
```

Exemple :

```bash
ssh-keygen -t ed25519 -C "prenom.nom@example.com"
```

SSH demande ensuite où enregistrer la clé :

```text
Enter file in which to save the key (C:\Users\USERNAME/.ssh/id_ed25519):
```

Pour utiliser le chemin par défaut :

```text
Appuyez sur Entrée
```

Vous pouvez également utiliser un nom explicite si vous gérez plusieurs comptes :

```text
C:\Users\USERNAME\.ssh\id_ed25519_github
```

---

# 5. Protéger la clé avec une passphrase

SSH demande ensuite :

```text
Enter passphrase (empty for no passphrase):
```

Il est recommandé d'utiliser une **passphrase forte et unique**.

Exemple de principe :

```text
plusieurs mots + caractères + chiffres
```

Évitez :

- votre nom ;
- votre date de naissance ;
- un mot de passe utilisé ailleurs ;
- une information facilement devinable.

La passphrase protège la clé privée si le fichier venait à être récupéré.

---

# 6. Vérifier les fichiers générés

Après génération :

```bash
ls -la ~/.ssh
```

Vous devriez avoir notamment :

```text
id_ed25519
id_ed25519.pub
```

ou, si vous avez choisi un nom personnalisé :

```text
id_ed25519_github
id_ed25519_github.pub
```

### Différence entre les deux

| Fichier | Rôle | Sécurité |
|---|---|---|
| `id_ed25519` | Clé privée | 🔴 **SECRET** |
| `id_ed25519.pub` | Clé publique | 🟢 Peut être communiquée à GitHub |

> 🚨 Ne partagez jamais votre clé privée, même avec une personne de confiance.

---

# 7. Ajouter la clé publique à GitHub

Afficher la clé publique.

### PowerShell

```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

### Git Bash

```bash
cat ~/.ssh/id_ed25519.pub
```

Le résultat ressemble à :

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... votre-email@example.com
```

Copiez **toute la ligne**.

Dans GitHub :

```text
Settings
→ SSH and GPG keys
→ New SSH key
```

Renseignez :

- **Title** : un nom permettant d'identifier la machine
- **Key type** : Authentication Key
- **Key** : votre clé publique

Exemple de titre :

```text
PC Windows personnel
```

---

# 8. Démarrer ssh-agent

L'utilisation de `ssh-agent` permet notamment de conserver temporairement les clés déverrouillées afin d'éviter de saisir la passphrase à chaque opération SSH.

### Git Bash

Démarrer l'agent :

```bash
eval "$(ssh-agent -s)"
```

Ajouter la clé :

```bash
ssh-add ~/.ssh/id_ed25519
```

Vérifier les clés chargées :

```bash
ssh-add -l
```

---

# 9. Tester la connexion avec GitHub

Exécuter :

```bash
ssh -T git@github.com
```

Lors de la première connexion, SSH peut afficher une demande de confirmation de l'empreinte du serveur.

Après vérification, répondre :

```text
yes
```

Un résultat similaire à celui-ci indique que l'authentification fonctionne :

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

> Le message signifie que GitHub vous a authentifié. GitHub ne fournit simplement pas d'accès shell aux utilisateurs via cette connexion.

---

# 10. Vérifier l'empreinte du serveur GitHub

Lors de la première connexion SSH, vérifiez l'empreinte affichée avant d'accepter le serveur.

Les empreintes SSH officielles de GitHub sont disponibles dans la documentation officielle :

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

Ne validez pas aveuglément une empreinte inconnue.

---

# 11. Vérifier l'URL distante du dépôt

Dans le projet :

```bash
git remote -v
```

Une configuration SSH ressemble à :

```text
origin  git@github.com:username/mon-projet.git (fetch)
origin  git@github.com:username/mon-projet.git (push)
```

Si le dépôt utilise HTTPS :

```text
https://github.com/username/mon-projet.git
```

vous pouvez le convertir en SSH :

```bash
git remote set-url origin git@github.com:username/mon-projet.git
```

Puis vérifier :

```bash
git remote -v
```

---

# 12. Tester avec Git

Une fois SSH configuré :

```bash
git pull
```

ou :

```bash
git push
```

Si l'authentification SSH fonctionne, Git utilisera la clé configurée.

---

# 13. Utiliser plusieurs clés SSH

Si vous avez plusieurs comptes ou services, par exemple :

- GitHub personnel ;
- GitHub professionnel ;
- GitLab professionnel ;

il est préférable d'utiliser des clés distinctes.

Exemple :

```text
~/.ssh/id_ed25519_github_personal
~/.ssh/id_ed25519_github_work
~/.ssh/id_ed25519_gitlab_work
```

Créer une clé dédiée :

```bash
ssh-keygen -t ed25519 -C "email@example.com" -f ~/.ssh/id_ed25519_github_work
```

Puis configurer `~/.ssh/config`.

Exemple :

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github_personal
    IdentitiesOnly yes
```

Pour plusieurs comptes GitHub, utiliser des alias SSH :

```sshconfig
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github_personal
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github_work
    IdentitiesOnly yes
```

Le remote peut alors utiliser l'alias :

```bash
git remote set-url origin git@github-work:organisation/projet.git
```

---

# 14. Bonnes pratiques de sécurité 🔒

## 14.1 Ne jamais partager la clé privée

❌ Ne partagez jamais :

```text
id_ed25519
```

ou :

```text
id_ed25519_github_work
```

La clé privée doit rester sur votre machine.

---

## 14.2 Ne jamais commiter une clé privée

Ne mettez jamais une clé SSH dans Git :

```bash
git add ~/.ssh/id_ed25519
```

Une clé privée ne doit jamais se retrouver dans un dépôt.

---

## 14.3 Ne jamais mettre une clé privée dans un fichier de configuration du projet

Évitez notamment :

```text
application.properties
application.yml
.env
docker-compose.yml
README.md
```

Une clé privée est un **secret**.

Utilisez un gestionnaire de secrets pour les environnements nécessitant des secrets :

- GitHub Actions Secrets ;
- GitLab CI/CD Variables ;
- HashiCorp Vault ;
- Kubernetes Secrets avec une gestion appropriée des secrets ;
- gestionnaire de mots de passe ou secret manager adapté.

---

## 14.4 Utiliser une clé différente par environnement ou usage sensible

Évitez d'utiliser une seule clé SSH partout.

Exemple recommandé :

```text
GitHub personnel
        ↓
id_ed25519_github_personal

GitHub professionnel
        ↓
id_ed25519_github_work

GitLab professionnel
        ↓
id_ed25519_gitlab_work
```

Cela permet de révoquer une clé compromise sans devoir remplacer toutes les autres.

---

## 14.5 Utiliser une passphrase

Une clé privée protégée par une passphrase offre une protection supplémentaire en cas de vol du fichier.

```text
Clé privée
    +
Passphrase
    ↓
Protection renforcée
```

---

## 14.6 Ne pas utiliser `ssh-keygen -t rsa` pour une nouvelle configuration sans raison particulière

Pour une nouvelle clé, privilégiez :

```bash
ssh-keygen -t ed25519
```

RSA peut rester nécessaire dans certains environnements anciens, mais Ed25519 est généralement le choix moderne.

---

## 14.7 Vérifier régulièrement les clés présentes sur GitHub

Dans GitHub :

```text
Settings
→ SSH and GPG keys
```

Supprimez les clés qui ne sont plus utilisées.

Exemple :

```text
Ancien PC → supprimer
Ancien ordinateur professionnel → supprimer
Machine perdue → révoquer immédiatement
```

---

## 14.8 En cas de compromission

Si vous pensez qu'une clé privée a été compromise :

1. Connectez-vous immédiatement à GitHub.
2. Allez dans **Settings → SSH and GPG keys**.
3. Supprimez la clé publique correspondante.
4. Générez une nouvelle paire de clés.
5. Ajoutez la nouvelle clé à GitHub.
6. Vérifiez les autres services utilisant éventuellement l'ancienne clé.
7. Recherchez également d'éventuelles fuites de secrets dans les dépôts.

> La suppression de la clé publique de GitHub empêche cette clé d'être utilisée pour l'authentification future auprès de GitHub, mais ne rend pas une clé privée compromise sûre. Il faut la considérer comme compromise et la remplacer.

---

# 15. Vérifier quelles clés sont chargées

Afficher les clés actuellement chargées dans `ssh-agent` :

```bash
ssh-add -l
```

Supprimer une clé précise de l'agent :

```bash
ssh-add -d ~/.ssh/id_ed25519
```

Supprimer toutes les clés de l'agent :

```bash
ssh-add -D
```

---

# 16. Déboguer une connexion SSH

En cas de problème :

```bash
ssh -vT git@github.com
```

Pour davantage de détails :

```bash
ssh -vvvT git@github.com
```

Cela permet notamment de vérifier :

- quelle clé SSH est proposée ;
- quel fichier `~/.ssh/config` est utilisé ;
- si `ssh-agent` fonctionne ;
- si l'authentification est acceptée.

⚠️ Les logs de debug peuvent contenir des informations sensibles. Ne les publiez pas intégralement sur un forum ou dans un dépôt.

---

# 17. Checklist de sécurité ✅

Avant de considérer la configuration terminée :

- [ ] Une clé **Ed25519** a été générée.
- [ ] La clé privée possède une passphrase.
- [ ] La clé privée reste uniquement sur la machine.
- [ ] Seule la clé `.pub` a été ajoutée à GitHub.
- [ ] La clé privée n'est jamais commitée dans Git.
- [ ] Une clé distincte est utilisée lorsque cela est pertinent pour différents comptes/services.
- [ ] Les anciennes clés inutilisées sont supprimées de GitHub.
- [ ] L'empreinte du serveur GitHub a été vérifiée lors de la première connexion.
- [ ] `ssh -T git@github.com` fonctionne.
- [ ] Le dépôt utilise bien une URL SSH avec `git remote -v`.
- [ ] Les secrets applicatifs sont stockés dans un gestionnaire de secrets approprié.

---

# 18. Commandes essentielles — mémo

### Générer une clé

```bash
ssh-keygen -t ed25519 -C "votre-email@example.com"
```

### Afficher la clé publique

```bash
cat ~/.ssh/id_ed25519.pub
```

PowerShell :

```powershell
Get-Content ~/.ssh/id_ed25519.pub
```

### Démarrer ssh-agent

```bash
eval "$(ssh-agent -s)"
```

### Ajouter la clé

```bash
ssh-add ~/.ssh/id_ed25519
```

### Vérifier les clés chargées

```bash
ssh-add -l
```

### Tester GitHub

```bash
ssh -T git@github.com
```

### Vérifier le remote Git

```bash
git remote -v
```

### Modifier le remote

```bash
git remote set-url origin git@github.com:username/mon-projet.git
```

---

## Référence officielle

Documentation GitHub :

https://docs.github.com/en/authentication/connecting-to-github-with-ssh

Empreintes des clés SSH GitHub :

https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints
