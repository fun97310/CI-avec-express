## GitLab CI/CD: First pipeline

### Build

```bash
npm clean-install
```

### Run

```bash
npm start
```

## Glossaire

 Serveur d'intégration continue : Un serveur qui automatise le processus d'intégration du code, en exécutant des tests et en construisant l'application à chaque changement soumis au dépôt de code source. Des outils comme Jenkins, GitLab CI/CD, et GitHub Actions sont des exemples de serveurs d'intégration continue.

Pipeline : Un ensemble d’étapes automatisées définissant le processus de construction, de test et de déploiement d’une application. Un pipeline CI/CD est souvent composé de plusieurs étapes (stages) qui garantissent la qualité et la stabilité du code avant sa mise en production.

Jobs : Une unité d’exécution dans un pipeline qui exécute une tâche spécifique, comme compiler le code, exécuter des tests ou déployer une application. Un pipeline peut contenir plusieurs jobs exécutés en parallèle ou en série.

Runners : Des agents ou des machines qui exécutent les jobs d’un pipeline. Ils peuvent être hébergés sur des serveurs cloud ou sur des machines locales et sont responsables de l’exécution des commandes définies dans un pipeline CI/CD.

Tags: Permettent de définir un runner spécifique dans la liste de tous les runners disponibles d’un projet.

Stages : Des étapes distinctes dans un pipeline CI/CD, regroupant plusieurs jobs selon leur nature. Par exemple, un pipeline peut inclure des stages tels que Build, Test, et Deploy, permettant d’organiser et de structurer le flux d’intégration et de livraison continue.

Artifact : Un fichier ou un ensemble de fichiers générés par un job et stockés pour une utilisation ultérieure. Les artifacts peuvent inclure des binaires compilés, des rapports de tests, ou des fichiers de configuration nécessaires pour le déploiement de l’application.

