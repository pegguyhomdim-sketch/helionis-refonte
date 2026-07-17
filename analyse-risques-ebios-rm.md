# Analyse de risques — Méthodologie EBIOS RM

*Contribution personnelle (C4.2, réalisée avec un membre de l'équipe).*

## Méthodologie

L'analyse s'appuie sur la méthodologie **EBIOS RM** (Expression des Besoins et
Identification des Objectifs de Sécurité — Risk Manager), publiée par l'ANSSI.
La cotation des risques suit une double échelle :

- **Impact métier** : de I1 (négligeable) à I4 (critique)
- **Vraisemblance** : de V1 (minime) à V4 (maximale)

La zone rouge de la matrice (impact et vraisemblance élevés) correspond aux
scénarios de traitement prioritaire.

## Scénarios de risque identifiés

Quatre scénarios structurants ont été positionnés sur la matrice impact/vraisemblance :

- **Ransomware** — chiffrement des données de production, arrêt d'activité
- **Vol d'identifiants** — compromission de comptes, en particulier des comptes à
  privilèges
- **Panne du serveur unique** — le SI existant reposait sur un unique contrôleur de
  domaine, un point de défaillance unique (SPOF) critique
- **Fuite de données patients** — enjeu réglementaire fort (RGPD, secteur de la santé)

## De l'analyse aux besoins reformulés

L'analyse de risques a permis de formuler cinq besoins de sécurité prioritaires,
qui ont ensuite structuré l'architecture cible :

1. **Identité sécurisée** — MFA, politiques de mots de passe, contrôle d'accès
   centralisé
2. **Collaboration moderne** — Microsoft 365, Exchange Online, Teams, SharePoint
3. **Supervision centralisée** — monitoring proactif, alertes, tableaux de bord
   temps réel
4. **PRA documenté et testé** — continuité d'activité, contrôleur de domaine
   redondant, sauvegardes externalisées
5. **Conformité** — RGPD, NIS2, traçabilité, gouvernance du SI

## Résultats validés en lab

Les mesures de sécurité issues de cette analyse ont été testées concrètement :

- RTO bascule identité : < 30 secondes (test T01)
- RPO réplication AD : ≈ 15 secondes
- RTO restauration après scénario ransomware : ≈ 8 minutes (test T02)
- RPO sauvegardes : ≈ 2 minutes

Ces résultats ont directement validé la pertinence des mesures retenues face aux
scénarios de risque identifiés en amont.
