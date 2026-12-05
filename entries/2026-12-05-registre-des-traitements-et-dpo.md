---
title: Registre des traitements et DPO : savoir ce qu'on traite, et qui veille
date: 2026-12-05
track: donnees-legislation
topic: registre-des-traitements-et-dpo
level: intermédiaire
reading: 10
summary: Que contient le registre des traitements, quand un délégué à la protection des données est obligatoire, ce qu'Omnibus IV va changer, et comment vérifier en Python que le registre suit le schéma de la base.
---

> Leçon informative : elle ne constitue pas un conseil juridique. Pour un cas réel, rapprochez-vous du délégué à la protection des données (DPO) de votre organisation ou d'un juriste.

## Pourquoi c'est important

On ne protège pas des données dont on ignore l'existence. Quelles informations l'application collecte-t-elle, pour quoi faire, qui les reçoit, quand sont-elles effacées ? Le RGPD (règlement général sur la protection des données) demande d'écrire ces réponses dans le **registre des activités de traitement** (article 30). Un **traitement** est toute opération sur des données personnelles : collecter, consulter, conserver, transmettre, supprimer.

Le registre sert aussi à décider. La CNIL le présente comme un outil de pilotage : il oblige à se demander si chaque donnée est nécessaire, si on la garde trop longtemps et si elle est assez protégée. Il aide à rédiger les mentions d'information et à [répondre aux demandes des personnes](https://babacarane.github.io/journal-tech/entries/2026-11-28-droits-des-personnes/).

Le **DPO** (*data protection officer*, délégué à la protection des données) est la personne chargée de conseiller l'organisme et de contrôler sa conformité. Pour un développeur, c'est l'interlocuteur à solliciter avant d'ajouter un champ sensible ou un nouveau prestataire.

## Comment ça marche

### Le registre

Le **responsable du traitement** décide des finalités (pourquoi) et des moyens (comment). Le **sous-traitant** traite les données pour son compte : un hébergeur, un prestataire d'e-mails, souvent une entreprise de services du numérique. Les deux ont un registre, avec un contenu différent.

Le responsable crée en pratique une fiche par activité, définie par sa **finalité** (le but), pas par le logiciel utilisé.

| Rubrique (article 30, paragraphe 1) | Question à se poser dans une équipe technique |
|---|---|
| Nom et coordonnées (organisme, et le cas échéant responsable conjoint, représentant, DPO) | Qui répond de ce traitement ? |
| Finalités | À quoi sert cette fonctionnalité ? |
| Catégories de personnes et de données | Quelles tables, quels champs, sur qui ? |
| Catégories de destinataires | Quels services, quelles API tierces reçoivent les données ? |
| Transferts hors UE, le cas échéant | Où sont hébergés les prestataires ? |
| Délais d'effacement, dans la mesure du possible | Quelle tâche purge, et quand ? |
| Description générale des mesures de sécurité, dans la mesure du possible | Chiffrement, contrôle d'accès, journalisation ? |

La [base légale](https://babacarane.github.io/journal-tech/entries/2026-11-21-bases-legales-du-traitement/) ne figure pas dans cette liste. La CNIL propose un modèle simplifié au format tableur (ODS) qui couvre le socle de l'article 30, et recommande de l'enrichir : la base légale est un bon candidat.

Le sous-traitant, lui, note notamment pour quels clients il agit, les catégories de traitements réalisés pour chacun, les transferts hors UE et, dans la mesure du possible, les mesures de sécurité. La CNIL recommande à un organisme qui joue les deux rôles de tenir deux registres.

La forme est libre tant qu'elle est écrite, y compris électronique. Le registre doit être présenté à l'autorité de contrôle (en France la CNIL) quand elle le demande. Il se met à jour : un nouveau champ, une durée allongée ou un nouveau destinataire doit y apparaître.

### La dérogation des petites structures, aujourd'hui et bientôt

Au 5 décembre 2026, un organisme de **moins de 250 salariés** est dispensé de registre, sauf pour les traitements qui présentent un risque pour les personnes, qui ne sont pas occasionnels, ou qui portent sur des données sensibles (santé, opinions politiques, etc.) ou relatives aux infractions. La paie et la gestion des clients ne sont pas occasionnelles : la CNIL les cite comme devant être inscrites. La dispense est donc très étroite.

Cette règle est en cours de modification par le paquet de simplification européen **Omnibus IV** :

- le Parlement européen a voté le texte le 24 novembre 2026 ;
- il manque encore l'adoption formelle par le Conseil de l'UE (une liste provisoire du Conseil, datée du 26 novembre, l'envisage pour une réunion du 11 décembre), puis la publication au Journal officiel ;
- le règlement entrera en vigueur vingt jours après cette publication.

Selon les analyses du texte négocié, le seuil passerait à **moins de 1 000 personnes**, et le registre resterait dû pour les traitements susceptibles d'engendrer un risque élevé, ainsi que pour les activités de base qui imposent un DPO du fait d'un suivi à grande échelle, ou de données sensibles ou d'infractions à grande échelle. Les autorités publiques ne profiteraient pas de la dispense. Elle ne porte que sur le registre : les autres obligations du RGPD demeurent. Vérifiez la version publiée avant de vous en prévaloir.

### Le DPO (articles 37 à 39)

```text
Autorité ou organisme public (hors juridictions
dans leur fonction de juger) ? .................... oui -> DPO obligatoire
Activités de base = suivi régulier et systématique
des personnes à grande échelle ? .................. oui -> DPO obligatoire
Activités de base = données sensibles ou relatives
aux infractions à grande échelle ? ................ oui -> DPO obligatoire
Sinon ............................................. facultatif (sauf si un
                                                    autre texte l'impose)
```

- L'**activité de base** est le cœur de métier. Dans une clinique, les dossiers des patients en relèvent, pas la paie.
- La **grande échelle** n'a pas de seuil chiffré universel : on regarde le nombre de personnes, le volume et la variété des données, la durée et l'étendue géographique. Les données des patients d'un hôpital en sont un exemple, celles d'un médecin de quartier exerçant seul, avec moins de 10 000 patients par an dans l'exemple du guide de la CNIL, n'en sont pas un.
- Le DPO peut être salarié, prestataire externe, ou **mutualisé** entre plusieurs entités sous conditions. L'organisme publie ses coordonnées et les communique à la CNIL, qui propose un téléservice pour la désignation.

| Ses missions | Les garanties dont il bénéficie |
|---|---|
| Informer et conseiller l'organisme et les employés | Associé à temps aux sujets de données personnelles |
| Contrôler la conformité, sensibiliser, auditer | Doté de ressources et d'un accès aux traitements |
| Conseiller sur l'analyse d'impact (étude des risques d'un traitement) et vérifier son exécution | Aucune instruction sur la façon d'exercer ses missions |
| Coopérer avec la CNIL et être son point de contact | Pas de sanction ni de renvoi pour l'exercice de ses missions, accès au plus haut niveau de la direction |

Deux nuances reviennent souvent. D'abord, le DPO **n'est pas personnellement responsable** de la non-conformité : le responsable du traitement ou le sous-traitant le reste. Ensuite, il peut avoir d'autres tâches, mais sans **conflit d'intérêts**, par exemple en décidant lui-même des finalités et des moyens d'un traitement qu'il devrait contrôler. La CNIL signale que la direction générale, la finance, les ressources humaines, le marketing ou la direction informatique posent souvent ce problème, à apprécier au cas par cas.

Côté sanctions, un manquement aux obligations des articles 25 à 39, donc au registre ou au DPO, peut coûter jusqu'à 10 millions d'euros ou, pour une entreprise, 2 % du chiffre d'affaires annuel mondial, le montant le plus élevé étant retenu. C'est un plafond, pas un tarif.

## Mise en place pas à pas

Un registre rempli une fois puis oublié devient vite faux. Idée : en garder une version technique à côté du code et faire échouer une vérification quand la base change sans lui. Exemple **testé avec Python 3.13.18**, modules standard uniquement. Il complète le registre officiel, il ne remplace pas son analyse.

**Étape 1 : recenser.** La CNIL conseille d'interroger les services qui manipulent des données et d'examiner formulaires, cookies et mentions d'information, puis de lister les activités par finalité.

**Étape 2 : écrire le schéma et le registre.** Fichier `schema.sql` :

```sql
CREATE TABLE utilisateurs (id INTEGER PRIMARY KEY, email TEXT, nom TEXT);
CREATE TABLE connexions (utilisateur_id INTEGER, ip TEXT, le TEXT);
CREATE TABLE produits (id INTEGER PRIMARY KEY, libelle TEXT, prix REAL);
```

Fichier `registre.json` :

```json
{
  "organisme": {"nom": "Boutique Exemple", "contact": "privacy@exemple.fr"},
  "tables_sans_donnees_personnelles": ["produits"],
  "traitements": [
    {
      "nom": "Gestion des comptes clients",
      "finalites": ["Créer et administrer le compte"],
      "personnes_concernees": ["clients"],
      "donnees": [
        {"categorie": "identité et contact",
         "colonnes": ["utilisateurs.id", "utilisateurs.email", "utilisateurs.nom"],
         "effacement": "à la clôture du compte"}
      ],
      "destinataires": ["service client", "hébergeur (sous-traitant)"],
      "transferts_hors_ue": [],
      "securite": ["accès par rôle", "chiffrement des échanges"]
    },
    {
      "nom": "Sécurité des connexions",
      "finalites": ["Détecter les accès frauduleux"],
      "personnes_concernees": ["clients"],
      "donnees": [
        {"categorie": "journaux de connexion",
         "colonnes": ["connexions.utilisateur_id", "connexions.ip", "connexions.le"],
         "effacement": "6 mois (durée choisie pour l'exemple)"}
      ],
      "destinataires": ["équipe technique"],
      "transferts_hors_ue": [],
      "securite": ["accès restreint aux journaux"]
    }
  ]
}
```

**Étape 3 : vérifier la cohérence.** Fichier `verifier_registre.py` :

```python
import json
import sqlite3
import sys
from pathlib import Path

OBLIGATOIRES = ("nom", "finalites", "personnes_concernees",
                "donnees", "destinataires", "securite")


def colonnes_du_schema(sql: str) -> set[str]:
    db = sqlite3.connect(":memory:")
    db.executescript(sql)
    tables = db.execute("SELECT name FROM sqlite_master WHERE type = 'table'")
    return {
        f"{table}.{colonne}"
        for (table,) in tables.fetchall()
        for (colonne,) in db.execute(
            "SELECT name FROM pragma_table_info(?)", (table,))
    }


def verifier(registre: dict, schema: set[str]) -> list[str]:
    erreurs, couvertes = [], set()
    for cle in ("nom", "contact"):
        if not registre["organisme"].get(cle):
            erreurs.append(f"organisme : « {cle} » manquant")

    for fiche in registre["traitements"]:
        titre = fiche.get("nom", "(sans nom)")
        for champ in OBLIGATOIRES:
            if not fiche.get(champ):
                erreurs.append(f"{titre} : « {champ} » vide")
        if "transferts_hors_ue" not in fiche:
            erreurs.append(f"{titre} : transferts non renseignés ([] si aucun)")
        for t in fiche.get("transferts_hors_ue", []):
            if not (t.get("pays") and t.get("garantie")):
                erreurs.append(f"{titre} : transfert sans pays ou garantie")
        for d in fiche.get("donnees", []):
            if not d.get("effacement"):
                erreurs.append(f"{titre} : délai d'effacement manquant")
            couvertes.update(d.get("colonnes", []))

    ignorees = set(registre.get("tables_sans_donnees_personnelles", []))
    attendues = {c for c in schema if c.split(".")[0] not in ignorees}
    erreurs += [f"colonne absente du registre : {c}"
                for c in sorted(attendues - couvertes)]
    erreurs += [f"colonne inconnue dans le schéma : {c}"
                for c in sorted(couvertes - schema)]
    return erreurs


if __name__ == "__main__":
    registre = json.loads(Path("registre.json").read_text(encoding="utf-8"))
    schema = colonnes_du_schema(Path("schema.sql").read_text(encoding="utf-8"))
    erreurs = verifier(registre, schema)
    print("\n".join(erreurs) or "Registre cohérent avec le schéma")
    sys.exit(1 if erreurs else 0)
```

Notre script exige un délai et des mesures de sécurité partout : c'est une règle d'équipe, plus stricte que le « dans la mesure du possible » du texte.

**Étape 4 : provoquer l'échec.**

```bash
python3 verifier_registre.py
# Registre cohérent avec le schéma

echo "ALTER TABLE utilisateurs ADD COLUMN telephone TEXT;" >> schema.sql
python3 verifier_registre.py
# colonne absente du registre : utilisateurs.telephone
```

Le code de sortie vaut alors 1 : lancé dans l'intégration continue (les contrôles automatiques à chaque modification), il bloque la fusion tant que personne n'a répondu à « pourquoi ce téléphone, et jusqu'à quand ? ».

## Bonnes pratiques et pièges courants

- **Une fiche par logiciel.** « Le CRM » n'est pas une finalité : un même outil peut servir à la facturation et à la prospection.
- **Croire qu'on est dispensé parce qu'on est petit.** La dérogation actuelle couvre peu de cas, et la CNIL conseille d'inscrire le traitement en cas de doute.
- **Oublier ce qui n'est pas en base.** Journaux, exports tableur, fichiers envoyés, outils en ligne : le script ne les voit pas.
- **Écrire « durée illimitée » ou « selon besoin ».** Indiquez un délai, ou le critère qui permet de le fixer, et codez la purge.
- **Désigner un DPO sans moyens, ou en conflit d'intérêts.** La désignation seule ne suffit pas.
- **Prévenir le DPO après la mise en production.** Ajoutez au modèle de *pull request* (demande de fusion de code) la case « nouvelle donnée, finalité ou destinataire ? ».
- **Publier sans relire.** Un organisme public doit communiquer son registre à qui le demande, en masquant par exemple les informations sensibles pour la sécurité. Un organisme privé n'y est pas tenu.

## En entretien

- *« À quoi sert le registre des traitements ? »* : « C'est la cartographie écrite des usages de données personnelles : finalités, catégories, destinataires, transferts, durées, sécurité. Il est exigé par l'article 30 et m'aide à repérer les données inutiles ou jamais purgées. »
- *« Un DPO est-il toujours obligatoire ? »* : « Non. Il l'est pour les organismes publics, et quand le cœur de métier implique un suivi à grande échelle ou des données sensibles ou d'infractions à grande échelle. Ailleurs il reste possible, et souvent utile. »
- *« Comment gardez-vous le registre à jour dans un projet ? »* : « J'associe chaque nouvelle colonne à une finalité et à un délai d'effacement dès la revue de code, avec un contrôle automatique, et je sollicite le DPO pour les nouveaux usages. »

## Mini-exercice (15 minutes)

1. Recopiez les trois fichiers, lancez le script, ajoutez la colonne `telephone`, puis mettez le registre à jour jusqu'à ce que le contrôle repasse.
2. Ajoutez une table `newsletter (utilisateur_id INTEGER, inscrit_le TEXT)` et rédigez sa fiche, avec un prestataire d'envoi hors UE fictif (`pays` et `garantie`).
3. Ajoutez au script un champ `base_legale` obligatoire par fiche.
4. Sans coder : un DPO est-il obligatoire pour une mairie, pour un hôpital, pour une boulangerie avec un fichier de fidélité ? Justifiez chaque réponse avec l'arbre de décision.

## Sources

- CNIL, texte du RGPD, chapitre IV (articles 30 et 37 à 39) : <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre4>
- CNIL, texte du RGPD, chapitre VIII (article 83) : <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre8>
- CNIL, Le registre des activités de traitement : <https://www.cnil.fr/fr/RGPD-le-registre-des-activites-de-traitement>
- CNIL, Devenir délégué à la protection des données : <https://cnil.fr/fr/devenir-delegue-la-protection-des-donnees>
- CNIL, Désigner un DPO ou modifier une désignation : <https://cnil.fr/fr/designation-dpo>
- CNIL, Guide pratique RGPD, délégués à la protection des données : <https://www.cnil.fr/sites/cnil/files/atoms/files/guide_pratique_rgpd_-_delegues_a_la_protection_des_donnees.pdf>
- Conseil de l'UE, liste provisoire des points « A », CM 5244/26 du 26 novembre 2026 (en anglais) : <https://data.consilium.europa.eu/doc/document/CM-5244-2026-INIT/en/pdf>
- Analyse non officielle du vote du Parlement sur Omnibus IV (Captain Compliance, en anglais) : <https://captaincompliance.com/education/gdpr-article-30-ropa-exemption-1000-employees-omnibus-iv/>
- Analyse non officielle de la nouvelle dérogation (Privacy Core Services, en anglais) : <https://www.privacycoreservices.com/en/insights/gdpr-records-exemption-small-mid-caps>
