---
title: "Durcir Windows avec HardeningKitty"
description: "Auditer, sauvegarder, durcir et restaurer les configurations de sécurité d'un système Windows avec HardeningKitty"
show_toc: true
---

## 📝 Introduction

Bienvenue dans cette ressource sur le durcissement des systèmes Windows avec HardeningKitty.

![](images/hardeningkitty.png)

## 🎯 Objectifs

À la fin de cette ressource, tu seras capable de :

- ✅ Auditer, sauvegarder, durcir et restaurer les configurations de sécurité sur un système Windows avec l'outil HardeningKitty

## Pré-requis

Avant de commencer, assure-toi de maîtriser les concepts de durcissement en ayant validé la ressource suivante :

[Voir la ressource "Principes de durcissement système"](https://simplonco.github.io/infra-principes-de-durcissement-systeme/)

## ❓ C'est quoi HardeningKitty ?

HardeningKitty est un script destiné à **renforcer la sécurité des configurations Windows**, que ce soit des versions **Desktop**, **Server** ou encore les configurations des **applications Office365** et **Edge**.

Ce script te permet non seulement d'**auditer les configurations** de ton système, mais aussi de **sauvegarder la base de registre**, ou encore d'**appliquer du durcissement**, en suivant des recommandations de sécurité telles que les [security baselines de Microsoft](https://www.microsoft.com/en-us/download/details.aspx?id=55319), celles du [BSI](https://web.archive.org/web/20080912041612/http://www.bsi.bund.de/literat/bsi_standard/index.htm), ou encore [celles du CIS](https://www.cisecurity.org/cis-benchmarks), ainsi qu'une compilation des expériences personnelles de son créateur et des conseils recueillis auprès de la **communauté Infosec**.

### Historique

L'outil a été développé par **Michael Schneider**, expert en sécurité informatique spécialisé dans les tests d'intrusion, le renforcement et la détection des vulnérabilités des systèmes d'exploitation. Il est connu pour sa variété d'outils écrits en PowerShell permettant de trouver, d'exploiter et d'atténuer les faiblesses.

Il est parti d'un constat simple : les outils existants pour renforcer les systèmes Windows n'étaient pas adaptés à ses besoins, il a donc conçu son propre outil, qu'il a mis à disposition du public sous [licence MIT](https://fr.wikipedia.org/wiki/Licence_MIT) (logiciel libre).

Tu peux retrouver le projet HardeningKitty sur le **dépôt GitHub** de l'entreprise [SCIP](https://www.scip.ch/en/?).  
En fait, il y a 2 dépôts :

* Un dépôt qui est le projet source d'origine : [https://github.com/0x6d69636b/windows_hardening](https://github.com/0x6d69636b/windows_hardening)
* Un dépôt qui est une version stable, signée : [https://github.com/scipag/HardeningKitty](https://github.com/scipag/HardeningKitty)

La version signée permet d'exécuter le script sur une machine Windows même si sa configuration au niveau de l'exécution des scripts PowerShell autorise seulement les scripts signés par un éditeur de confiance.

Comme tu le sais certainement, PowerShell a plusieurs niveaux de politique d'exécution que tu peux appliquer :

- **Restricted** : Aucune exécution de scripts n'est autorisée
- **AllSigned** : Seuls les scripts signés par un éditeur de confiance peuvent être exécutés
- **RemoteSigned** : Les scripts téléchargés doivent être signés par un éditeur de confiance
- **Unrestricted** : Tous les scripts peuvent être exécutés, mais tu seras averti avant d'exécuter des scripts téléchargés
- **Bypass** : Aucun contrôle, tout peut être exécuté

### Fonctionnement

HardeningKitty fonctionne principalement en interrogeant le Registre de la machine.

Cependant, il dispose aussi de modules supplémentaires qui utilisent des outils tels que `auditpol.exe`, `bcdedit.exe` et `secedit.exe`, ainsi que des applets de commande PowerShell telles que `Get-ComputerInfo`, `Get-BitLockerVolume`, `Get-MpPreference` et `Get-Processmitigation` pour accéder aux informations système en dehors du Registre.

L'exécution du script HardeningKitty est possible avec des **droits d'utilisateur ou d'administrateur**. Si seules les valeurs de registre sont lues, cela peut être fait sans droits d'administrateur. Pour d'autres modules, des **privilèges étendus sont nécessaires**.

**Le script peut fonctionner dans plusieurs modes :**

* Le mode par défaut est le mode `Audit`, qui enregistre les résultats dans un fichier `.csv` et crée un fichier journal nommé et horodaté (tu peux passer des options pour attribuer ton propre nom et indiquer ton propre chemin de sortie).
* Le mode `Config` qui permet de récupérer tous les paramètres actuels du système. Le paramètre `Backup` combiné au mode `Config` permet de créer des sauvegardes des configurations avant modifications, ce qui permet une restauration partielle en cas de besoin.
* Le mode `HailMary` (littéralement [Ave Maria](https://fr.wikipedia.org/wiki/Ave_Maria)) permet d'appliquer tous les paramètres recommandés d'une **liste de vérification** sur ton système (nous aborderons les listes lors de l'installation).  
  **Ce mode doit être utilisé avec précaution car il va agir sur ton système** : configuration des journaux d'audit, configuration du pare-feu Windows Defender, activation/désactivation/configuration de certaines fonctionnalités, etc.

---

## 🔧 Installation

Télécharge la dernière version signée sur le GitHub et décompresse l'archive pour obtenir l'ensemble des fichiers du projet :

![](images/telechargement-github.png)

Le dossier `lists` contient une centaine de fichiers `.csv` (les `finding lists`), qui représentent les bonnes pratiques supportées par l'outil :

![](images/dossier-lists.png)

Pour chaque liste de bonnes pratiques de sécurité, il y a en fait **2 listes** :

* Une liste pour la configuration des **paramètres de l'ordinateur (machine)**
* Une liste pour la configuration des **paramètres de l'utilisateur (user)**

---

## 🔒 Sauvegarde

La fonction sauvegarde de HardeningKitty n'est pas une image du système et ne remplace pas une véritable sauvegarde complète.
{:.alert-warning}

Nous allons réaliser une sauvegarde avec HardeningKitty, avant même d'auditer le système.

Petite chose à savoir : lorsqu'on effectue une sauvegarde, **il te faudra passer en paramètre la liste ou les listes que tu comptes utiliser par la suite**.

Par exemple, si tu es sur une distribution **Windows 11 22H2** et que tu comptes utiliser les listes **machine** et **user**, tu vas indiquer le chemin vers la liste correspondante ainsi que son nom :

![](images/listes-windows-11-22h2.png)

Pour info, si tu veux connaître la version et l'édition de ton système, il suffit simplement d'exécuter la commande `winver` dans une invite de commande, dans un terminal PowerShell, ou dans une fenêtre `Exécuter` :

![](images/winver.png)

1. Ouvre un terminal PowerShell en tant qu'administrateur, déclare la politique d'exécution de script et place-toi dans le répertoire qui contient les fichiers HardeningKitty avec la commande `cd` pour importer le module `HardeningKitty.psm1` :

   ```powershell
   # Depuis C:\Windows\system32
   Get-ExecutionPolicy
   # Restricted

   Set-ExecutionPolicy RemoteSigned

   cd C:\Users\Wilder\Downloads\HardeningKitty-master

   # Depuis C:\Users\Wilder\Downloads\HardeningKitty-master
   Import-Module .\HardeningKitty.psm1
   ```

2. Effectue la sauvegarde selon les 2 listes :

→ **Sauvegarde des paramètres machine :**

```powershell
Invoke-HardeningKitty -Mode Config -Backup -BackupFile ".\Backup_$($env:COMPUTERNAME)_$(Get-Date -Format yyyyMMdd-hhmm)_Machine.csv" -FileFindingList ".\lists\finding_list_msft_security_baseline_windows_11_22h2_2.0.0_machine.csv"
```

→ **Sauvegarde des paramètres user :**

```powershell
Invoke-HardeningKitty -Mode Config -Backup -BackupFile ".\Backup_$($env:COMPUTERNAME)_$(Get-Date -Format yyyyMMdd-hhmm)_User.csv" -FileFindingList ".\lists\finding_list_msft_security_baseline_windows_11_22h2_2.0.0_user.csv"
```

Résultats :

![](images/resultats-sauvegarde.png)

---

## 🔍 Audit

Pour lancer l'audit, après avoir sauvegardé les configurations machine et user, utilise le `mode audit` :

→ **Audit des configurations machine :**

```powershell
Invoke-HardeningKitty -Mode Audit -Log -Report -FileFindingList ".\lists\finding_list_msft_security_baseline_windows_11_22h2_2.0.0_machine.csv"
```

→ **Audit des configurations user :**

```powershell
Invoke-HardeningKitty -Mode Audit -Log -Report -FileFindingList ".\lists\finding_list_msft_security_baseline_windows_11_22h2_2.0.0_user.csv"
```

Tu obtiendras **2 fichiers** dans ton répertoire HardeningKitty pour chaque test effectué : un fichier `.log` et un autre `.csv` :

![](images/fichiers-audit.png)

### Scoring

→ **Résultats pour les configurations machine :**

![](images/score-audit-machine.png)

→ **Résultats pour les configurations user :**

![](images/score-audit-user.png)

Dans les résultats de l'analyse, on peut voir indiqué un score (une note globale) ainsi que des statistiques sur le nombre de points de vérification répartis par sévérité :

* Low
* Medium
* High

En fait, la gravité correspond simplement à l'indication que l'on retrouve dans le fichier de liste utilisé.

→ **Visualisation du fichier de liste machine utilisé (1 ligne = 1 test) :**

![](images/fichier-liste-machine.png)

Pour le **calcul de la note globale de sécurité**, chaque point de contrôle **réussi** donne **4 points**, un score de sévérité `Low` donne **2 points**, un score de sévérité `Medium` donne **1 point** et un score de sévérité `High` donne **0 point**.

La formule du scoring global est : **_(Points obtenus / Maximum de points possible) x 5 + 1_**

Le score obtenu peut être interprété à l'aide du tableau suivant :

| Score | Rating Casual           | Rating Professional |
| :---- | :---------------------- | :------------------ |
| 6     | 😹 Excellent            | Excellent           |
| 5     | 😺 Well done            | Good                |
| 4     | 😼 Sufficient           | Sufficient          |
| 3     | 😿 You should do better | Insufficient        |
| 2     | 🙀 Weak                 | Insufficient        |
| 1     | 😾 Bogus                | Insufficient        |

Ainsi, une note maximale de 6 signifie que ton système est généralement bien configuré, alors qu'une note de 1 signifie, tu t'en doutes, une configuration de sécurité insuffisante.

Attention toutefois, la vérification d'un système génère un score très différent selon la liste utilisée.  
Par exemple, l'analyse d'un système Windows 10 renforcé avec la liste [0×6d69636b](https://github.com/scipag/HardeningKitty/blob/master/lists/finding_list_0x6d69636b_machine.csv) génère un score de `5.66`, tandis que Microsoft Security Baseline génère un score de `4.1` et CIS génère un score de `4.26`.

### Mauvaise liste ?

Si tu utilises une liste qui ne correspond pas à ta distribution ou version de système d'exploitation lors d'un audit, plusieurs problèmes peuvent survenir :

1. **Faux positifs et faux négatifs :**
    - **Faux positifs :** Certaines configurations recommandées dans la liste pourraient être inapplicables ou déjà dépassées pour ta version du système, ce qui pourrait conduire à des alertes de sécurité non pertinentes.
    - **Faux négatifs :** Inversement, des vulnérabilités existantes dans ta version du système pourraient ne pas être détectées car elles ne sont pas vérifiées par la liste utilisée.
1. **Échec des vérifications :**
    - Certaines entrées dans la liste peuvent se référer à des chemins de registre, des services ou des paramètres qui n'existent pas ou ont été modifiés dans ta distribution. Cela pourrait conduire à des erreurs lors de l'exécution de l'audit, car le script tenterait d'accéder à des ressources inexistantes.
1. **Résultats d'audit incohérents :**
    - Les recommandations de sécurité sont souvent spécifiques à certaines versions et distributions en raison de la façon dont les fonctionnalités et les vulnérabilités évoluent. Utiliser une liste inadéquate pourrait donner des résultats qui ne reflètent pas fidèlement l'état de sécurité de ton système.
1. **Manque de précision dans les mesures de durcissement :**
    - Si tu décides de procéder à un durcissement basé sur les résultats d'une liste inappropriée, tu pourrais appliquer des configurations qui ne sont ni nécessaires ni bénéfiques pour ta version du système. Cela pourrait même altérer la fonctionnalité ou la performance de ton système.

Il est crucial de choisir des listes de vérification qui **correspondent précisément à la version et à la distribution de ton système d'exploitation**.  
Cela garantit que l'audit est à la fois précis et pertinent, évitant ainsi les modifications superflues ou contre-productives du système.
{:.alert-info}

---

## 🔨 Durcissement

Le mode qui permet d'automatiser le durcissement est le mode `HailMary`.

La vigilance est de rigueur lorsqu'on utilise ce mode.  
En effet, `HailMary` va déployer **tous les paramètres de configuration** contenus dans une liste choisie, ce qui implique une modification profonde du système.  
**À valider dans un environnement de test au préalable.**
{:.alert-warning}

→ Voici la commande à exécuter pour déployer les paramètres ordinateur :

```powershell
Invoke-HardeningKitty -Mode HailMary -Log -Report -FileFindingList ".\lists\finding_list_msft_security_baseline_windows_11_22h2_2.0.0_machine.csv"
```

→ Et la commande à exécuter pour appliquer les paramètres utilisateur :

```powershell
Invoke-HardeningKitty -Mode HailMary -Log -Report -FileFindingList ".\lists\finding_list_msft_security_baseline_windows_11_22h2_2.0.0_user.csv"
```

Avant d'appliquer les configurations, HardeningKitty va créer un **point de restauration**.  
Si le point de restauration ne peut pas être créé, comme c'est le cas sur un système Windows Server (il faut utiliser la Sauvegarde Windows à la place), l'opération s'arrête.  
Il faudra alors réexécuter le script avec le paramètre `-SkipRestorePoint`.
{:.alert-info}

Par défaut, il existe un paramètre qui impose un délai entre la création de deux points de restauration (24 heures) :

![](images/delai-points-restauration.png)

Pour modifier ce paramètre et n'imposer aucun délai minimum :

```powershell
New-ItemProperty -Path "HKLM:\Software\Microsoft\Windows NT\CurrentVersion\SystemRestore" -Name "SystemRestorePointCreationFrequency" -PropertyType DWORD -Value 0 -Force
```

Tu peux relancer le mode `Audit` pour vérifier à nouveau ton score. Évidemment, il n'y aura pas de surprise sur le résultat, étant donné que toutes les configurations préconisées dans le fichier de liste seront appliquées :

→ **Résultats audit des configurations machine :**

Avant :

![](images/audit-machine-avant.png)

Après :

![](images/audit-machine-apres.png)

→ **Résultats audit des configurations utilisateur :**

Avant :

![](images/audit-user-avant.png)

Après :

![](images/audit-user-apres.png)

---

## ⬅️ Restauration

Si tu as besoin de revenir en arrière depuis une sauvegarde, utilise la commande suivante, en adaptant le nom de fichier CSV avec le nom attribué lors de la création du backup (étape Sauvegarde) :

```powershell
Invoke-HardeningKitty -Mode HailMary -Log -Report -FileFindingList ".\Backup_DESKTOP-BJFD8KT_20240710-0455_Machine.csv" -SkipRestorePoint
```

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est le rôle principal de HardeningKitty ?", "options": ["Installer et durcir le pare-feu Windows Defender", "Renforcer la sécurité des configurations Windows d'une manière générale", "Créer des sauvegardes complètes du système", "Patcher les vulnérabilités matérielles"], "correct": 1}, {"question": "Quel mode de HardeningKitty crée des sauvegardes des configurations système avant modifications ?", "options": ["Mode Config + Backup", "Mode Audit + Backup", "Mode Backup", "Mode HailMary + Backup"], "correct": 0}, {"question": "Dans quel cas utilises-tu le mode \"HailMary\" de HardeningKitty ?", "options": ["Lorsque tu veux vérifier la conformité aux baselines de sécurité", "Lorsque tu souhaites appliquer tous les paramètres recommandés d'une liste de vérification", "Lorsque tu as besoin de restaurer le système à un état antérieur", "Lorsque tu souhaites sauvegarder la base de registre"], "correct": 1}, {"question": "Quel est le résultat d'utiliser une liste de vérification qui ne correspond pas à ta version ou édition de Windows lors d'un audit avec HardeningKitty ?", "options": ["Aucun impact, HardeningKitty ajuste automatiquement les paramètres", "Cela peut générer des faux positifs et des faux négatifs", "Le script ne s'exécutera pas", "HardeningKitty mettra à jour le système pour qu'il corresponde à la liste"], "correct": 1}, {"question": "Quel niveau de politique d'exécution PowerShell permet seulement l'exécution de scripts signés par un éditeur de confiance ?", "options": ["Restricted", "AllSigned", "RemoteSigned", "Unrestricted"], "correct": 1}, {"question": "Qu'est-ce qu'un \"score\" dans le contexte d'un audit HardeningKitty ?", "options": ["Une évaluation globale de la vitesse du système", "Une mesure de la quantité de données utilisées par HardeningKitty", "Une note reflétant la conformité aux standards de sécurité", "Un indicateur du nombre de fichiers audités"], "correct": 2}, {"question": "Un score de 1 est :", "options": ["Excellent", "Bon", "Moyen", "Insuffisant"], "correct": 3}, {"question": "Quelle action dois-tu réaliser avant d'utiliser le mode HailMary de HardeningKitty ?", "options": ["Déconnecter le système d'Internet", "Créer un point de restauration du système", "Supprimer tous les fichiers temporaires", "Fermer toutes les applications en cours", "Nettoyer la base de registre"], "correct": 1}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

L'objectif de ce challenge est de compléter toutes les étapes de la ressource décrites précédemment, d'auditer le système Windows de ton choix et d'appliquer les recommandations de sécurité, puis de réaliser un audit final.

### 🧐 Critères de réussite

- Ton audit final affiche un score de 6.
