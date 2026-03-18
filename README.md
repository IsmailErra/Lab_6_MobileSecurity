# Lab_6_MobileSecurity
# Rapport d'analyse statique - Example Watchfaces

## Présentation

Ce travail consiste à analyser statiquement une application Android à l’aide de l’outil MobSF afin d’identifier d’éventuelles vulnérabilités de sécurité.
L’objectif est de comprendre les risques liés à la configuration de l’application et de proposer des mesures correctives adaptées.

---

## Mise en situation

L’analyse débute par l’accès à l’interface MobSF permettant d’importer et d’analyser un fichier APK.

![Interface MobSF](screenshots/etape1_upload_interface.png)

---

## Importation de l’APK

L’utilisateur sélectionne le fichier `app-debug.apk` depuis le système afin de lancer l’analyse statique.

![Sélection APK](screenshots/etape2_selection_apk.png)

---

## Lancement de l’analyse

Une fois le fichier importé, MobSF exécute automatiquement les différentes phases d’analyse.
L’état d’avancement ainsi que le résultat du scan sont visibles dans la file d’attente.

![Scan Queue](screenshots/etape3_scan_queue.png)

---

## Résultat global de sécurité

Après traitement, MobSF fournit un score de sécurité global permettant d’évaluer rapidement le niveau de risque de l’application.

Le score obtenu est de **57/100**, ce qui correspond à un niveau de risque moyen.

![Score sécurité](screenshots/etape4_score_securite.png)

---

## Traçabilité de l’analyse

Les informations relatives à l’analyse (date, hash, score, etc.) sont enregistrées dans un fichier de suivi afin d’assurer la traçabilité.

![Fichier de traçabilité](screenshots/etape5_trace_analyse.png)

---

## Analyse des ressources

L’exploration de la section "Files" permet d’identifier les fichiers présents dans l’application, notamment les ressources et les éléments compilés.

![Analyse des fichiers](screenshots/etape6_files_analysis.png)

---

## Analyse du manifeste

L’analyse du fichier AndroidManifest.xml met en évidence plusieurs avertissements liés à la configuration de l’application.

![Analyse du manifeste](screenshots/etape7_manifest_vulnerabilites.png)

---

## Rapport final

MobSF permet également de générer un rapport complet au format PDF récapitulant l’ensemble des résultats de l’analyse.

![Rapport PDF](screenshots/etape8_rapport_pdf.png)

---

## Vulnérabilités critiques

### 1. Sauvegarde des données activée

* **Sévérité :** Moyenne
* **Référence MASVS :** MSTG-STORAGE-2
* **Description :** L’attribut `android:allowBackup=true` est activé dans le manifeste.
* **Preuve :** Section Manifest Analysis
* **Impact :** Les données de l’application peuvent être extraites via ADB.
* **Remédiation :** Désactiver cette option en production (`allowBackup=false`).

---

### 2. Composants exportés non protégés

* **Sévérité :** Moyenne
* **Référence MASVS :** MSTG-PLATFORM-3
* **Description :** Certains composants sont accessibles depuis d’autres applications (`android:exported=true`).
* **Preuve :** Sections Activities et Services
* **Impact :** Accès non autorisé aux fonctionnalités internes.
* **Remédiation :** Restreindre l’accès avec des permissions appropriées.

---

### 3. Support de versions Android vulnérables

* **Sévérité :** Moyenne
* **Référence MASVS :** MSTG-PLATFORM-1
* **Description :** L’application supporte une version Android ancienne (minSdk=26).
* **Preuve :** Section App Information
* **Impact :** Exécution possible sur des systèmes vulnérables.
* **Remédiation :** Augmenter la version minimale supportée.

---

## Recommandations

* Désactiver la sauvegarde des données en production
* Limiter l’exposition des composants exportés
* Mettre à jour la version minimale Android
* Implémenter une configuration réseau sécurisée
* Réaliser des tests complémentaires basés sur OWASP MASTG

---

## Conclusion

L’analyse met en évidence un niveau de risque global moyen.
Les vulnérabilités identifiées restent exploitables dans certains contextes et nécessitent des corrections afin de renforcer la sécurité de l’application.

Ce travail a permis de :

* analyser une application Android avec MobSF
* identifier des vulnérabilités de configuration
* interpréter les résultats d’un outil d’analyse statique
* proposer des mesures de remédiation adaptées
