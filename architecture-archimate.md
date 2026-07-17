# Conception de l'architecture — Cadre ArchiMate

*Contribution personnelle (C4.4 — compétence éliminatoire du référentiel).*

## Pourquoi ArchiMate

La conception de l'architecture cible s'appuie sur le cadre de modélisation
**ArchiMate**, qui permet de représenter un système d'information à travers
plusieurs couches complémentaires plutôt que comme un simple schéma réseau. Cette
approche a permis de relier les besoins métier identifiés lors de l'analyse de
risques aux choix techniques concrets de l'architecture.

## Les 4 vues modélisées

### Vue métier (Business Layer)
Représente les processus métier d'Helionis, les acteurs impliqués (direction,
DSI, sites de production, R&D) et les flux inter-sites — la base pour comprendre
*pourquoi* l'architecture doit supporter une collaboration multi-sites fiable.

### Vue applicative (Application Layer)
Représente les services applicatifs (messagerie, collaboration, ITSM, supervision),
les flux de données entre eux et leurs intégrations — par exemple le flux entre
Zabbix (détection d'anomalie) et GLPI (création automatique de ticket).

### Vue technologique (Technology Layer)
Représente l'infrastructure physique et virtuelle, le réseau et sa segmentation :
serveurs on-premise, liaison VPN inter-sites, environnement Azure.

### Vue de déploiement (Deployment)
Fait le lien entre les couches précédentes en cartographiant chaque composant sur
son nœud d'exécution réel (VMware pour l'on-premise, Azure pour le cloud) — la vue
qui rend l'architecture concrètement implémentable plutôt que théorique.

## Lien avec les choix techniques

La modélisation ArchiMate a directement nourri les arbitrages techniques du projet,
documentés avec une matrice de décision (option retenue / alternative écartée /
critère déterminant) pour chaque choix structurant : modèle cloud hybride plutôt que
full cloud, continuité d'annuaire en actif-actif plutôt qu'en standby, SIEM Wazuh
plutôt que Splunk ou ELK, etc. (détail dans le README principal).

## À ajouter

Les diagrammes ArchiMate correspondant à ces 4 vues seront ajoutés à ce dépôt
ultérieurement (actuellement disponibles uniquement dans la présentation du projet,
pas encore exportés en tant que fichiers séparés).
