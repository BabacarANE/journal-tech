---
title: "AIPD : analyser les risques pour les personnes avant de mettre en production"
date: 2026-12-12
track: donnees-legislation
topic: analyse-d-impact-aipd
level: intermédiaire
reading: 10
summary: Quand l'analyse d'impact est obligatoire, ce qu'elle doit contenir et comment la mener sur un outil de tri de candidatures, avec un petit suivi des risques en Python.
---

> Leçon informative : elle ne constitue pas un conseil juridique. Pour un cas réel, rapprochez-vous du délégué à la protection des données (DPO) de votre organisation ou d'un juriste.

## Pourquoi c'est important

Certains traitements peuvent faire du tort aux gens même quand le code fonctionne parfaitement : un score qui écarte une candidature, une application qui suit des déplacements, des dossiers médicaux consultables trop largement. Découvrir le problème après la mise en production coûte cher, et le mal est parfois déjà fait.

L'**AIPD** (analyse d'impact relative à la protection des données, *DPIA* en anglais) sert à y réfléchir **avant**. L'article 35 du RGPD (règlement général sur la protection des données) l'impose quand un traitement est susceptible d'engendrer un **risque élevé** pour les droits et libertés des personnes.

Le point qui surprend souvent les développeurs : le risque étudié est celui que subissent **les personnes** (discrimination, usurpation d'identité, perte d'un droit), pas celui que court l'entreprise.

## Comment ça marche

### Trois questions pour savoir s'il en faut une

```text
1. Le traitement figure-t-il sur la liste CNIL « AIPD requise » ? .... oui -> AIPD
2. Est-ce un des trois cas cités à l'article 35 ? ................... oui -> AIPD
3. Combien des neuf critères européens sont réunis ?
      2 ou plus .......... AIPD dans la plupart des cas
      1 seul ............. à évaluer, parfois nécessaire
      0 .................. a priori non, mais justifiez-le
```

**Les trois cas de l'article 35, paragraphe 3** (le texte dit « notamment », la liste n'est donc pas fermée) :

- une évaluation systématique et approfondie de personnes par un traitement automatisé, y compris le **profilage** (déduire des traits ou des comportements à partir de données), qui débouche sur des décisions aux effets juridiques ou importants ;
- le traitement à grande échelle de **données sensibles** (santé, opinions, biométrie, etc.) ou relatives aux infractions ;
- la surveillance systématique à grande échelle d'une zone accessible au public.

**Les neuf critères** viennent des lignes directrices européennes (document WP248) :

| Critère | Exemple parlant |
|---|---|
| Évaluation ou notation, profilage | Score de crédit |
| Décision automatique à effet juridique ou similaire | Refus sans intervention humaine |
| Surveillance systématique | Suivi de l'activité des salariés |
| Données sensibles ou très personnelles | Santé, localisation |
| Grande échelle | Application au public massif |
| Croisement de jeux de données | Fusion d'un fichier client et de données achetées |
| Personnes vulnérables | Enfants, patients, salariés |
| Usage innovant d'une technologie | Nouvel emploi d'un modèle d'IA |
| Exclusion d'un droit, d'un service ou d'un contrat | Blocage d'un compte |

La CNIL publie en plus une liste de **14 types de traitements pour lesquels l'AIPD est requise**. On y trouve par exemple le profilage à des fins de gestion des ressources humaines (dont les algorithmes de recrutement), la surveillance systématique des employés, les alertes professionnelles ou la collecte à grande échelle de données de localisation. Une autre liste recense des cas **sans AIPD requise**, comme la gestion de la relation fournisseurs, ou la gestion du personnel sans profilage dans un organisme de moins de 250 personnes. Cette dispense ne retire aucune autre obligation du RGPD.

### Ce qu'elle contient

L'article 35, paragraphe 7, fixe quatre éléments minimaux. La méthode de la CNIL les organise en quatre temps.

| Le texte exige | Étape CNIL | Question d'équipe |
|---|---|---|
| Description du traitement et des finalités | Contexte | Quelles données, quels flux, qui y accède, combien de temps ? |
| Nécessité et proportionnalité | Principes fondamentaux | En a-t-on vraiment besoin ? Comment les personnes exercent-elles leurs droits ? |
| Évaluation des risques pour les personnes | Risques | Que peut-il leur arriver, avec quelle gravité et quelle vraisemblance ? |
| Mesures pour les traiter | Risques, puis validation | Que met-on en place, qui le fait, et que reste-t-il ? |

Pour la sécurité, la CNIL examine trois **événements redoutés** : un accès illégitime (perte de confidentialité), une modification non désirée (perte d'intégrité) et une disparition des données (perte de disponibilité). La **gravité** mesure l'ampleur des impacts sur les personnes, la **vraisemblance** la possibilité que le scénario se réalise. La CNIL propose en exemple quatre niveaux : négligeable, modérée, importante, maximale.

N'oubliez pas les dommages qui surviennent **sans incident** : un score biaisé nuit aux candidats même sans la moindre fuite.

### Qui fait quoi

- Le **responsable du traitement** (celui qui décide des buts et des moyens) porte l'AIPD.
- Le **DPO**, s'il existe, donne son avis et vérifie l'exécution.
- Le **sous-traitant** (prestataire qui traite pour le compte du responsable) fournit l'aide et les informations nécessaires.
- Les développeurs, les métiers et la sécurité apportent la réalité technique. L'avis des personnes concernées est recueilli le cas échéant.

Si, **après** les mesures prévues, le risque reste élevé, il faut consulter la CNIL avant de démarrer (article 36). Elle dispose en principe de **huit semaines** pour rendre un avis écrit, prolongeables de six selon la complexité, et ces délais peuvent être suspendus tant qu'il manque des informations. Hors de ce cas, et sauf texte national particulier, on ne lui envoie pas l'AIPD.

## Mise en place pas à pas

Prenons un cas proche de votre quotidien : une école ou une entreprise veut un **outil qui note les CV** pour aider à trier les candidatures à une alternance.

**Étape 1 : dépister.** Le recrutement par algorithme relève de la liste CNIL. On coche aussi « évaluation », « exclusion d'un contrat » et « usage innovant ». La réponse est claire : AIPD avant la mise en service.

**Étape 2 : décrire.** Données (CV, lettre, notes), destinataires (recruteurs, hébergeur), durée de conservation, schéma des flux. La fiche du [registre des traitements](https://babacarane.github.io/journal-tech/entries/2026-12-05-registre-des-traitements-et-dpo/) est un bon point de départ.

**Étape 3 : justifier.** Quelle [base légale](https://babacarane.github.io/journal-tech/entries/2026-11-21-bases-legales-du-traitement/) ? Un filtre sur des critères explicites suffirait-il à la place d'un score ? La photo ou la date de naissance servent-elles à quelque chose ? Si non, on ne les collecte pas.

**Étape 4 : suivre les risques et les mesures.** Exemple **testé avec Python 3.13.18**, modules standard uniquement. Il n'est pas une AIPD complète : il évite qu'une mesure promise soit oubliée. Fichier `aipd.json` :

```json
{
  "nom": "Tri assisté des candidatures",
  "type_liste_cnil": true,
  "criteres": ["evaluation", "exclusion_droit_ou_contrat", "usage_innovant"],
  "risques": [
    {
      "scenario": "Un tiers consulte les CV et les notes",
      "initial": ["importante", "importante"],
      "mesures": [
        {"action": "accès par rôle et par offre", "en_place": true},
        {"action": "purge automatique des dossiers", "en_place": false}
      ],
      "residuel": ["importante", "modérée"]
    },
    {
      "scenario": "Un candidat est écarté à tort par le score",
      "initial": ["importante", "importante"],
      "mesures": [
        {"action": "décision prise par un humain", "en_place": true},
        {"action": "test des écarts entre groupes", "en_place": false}
      ],
      "residuel": ["importante", "modérée"]
    }
  ]
}
```

Chaque paire se lit `[gravité, vraisemblance]`. Fichier `aipd.py` :

```python
import json
import sys
from pathlib import Path

CRITERES = {
    "evaluation", "decision_automatique", "surveillance", "donnees_sensibles",
    "grande_echelle", "croisement", "personnes_vulnerables",
    "usage_innovant", "exclusion_droit_ou_contrat",
}
NIVEAUX = {"négligeable": 1, "modérée": 2, "importante": 3, "maximale": 4}


def depistage(traitement: dict) -> str:
    criteres = set(traitement["criteres"])
    inconnus = criteres - CRITERES
    if inconnus:
        raise ValueError(f"critères inconnus : {sorted(inconnus)}")
    if traitement["type_liste_cnil"]:
        return "AIPD requise (liste CNIL)"
    if len(criteres) >= 2:
        return f"AIPD à prévoir ({len(criteres)} critères sur 9)"
    if criteres:
        return "Un seul critère : à trancher et à justifier par écrit"
    return "Aucun critère repéré : noter la justification"


def eleve(risque: dict) -> bool:
    # Convention d'équipe pour l'exercice, pas une règle du RGPD ni de la CNIL.
    gravite, vraisemblance = (NIVEAUX[n] for n in risque)
    return gravite >= 3 and vraisemblance >= 3


def analyser(dossier: dict) -> int:
    print(dossier["nom"], "->", depistage(dossier))
    bloquants = 0
    for r in dossier["risques"]:
        ouvertes = [m["action"] for m in r["mesures"] if not m["en_place"]]
        avant, apres = eleve(r["initial"]), eleve(r["residuel"])
        if apres:
            etat = "RÉSIDUEL ÉLEVÉ"
            bloquants += 1
        elif ouvertes:
            etat = "sous réserve de : " + " ; ".join(ouvertes)
            bloquants += 1
        else:
            etat = "réduit" if avant else "acceptable"
        print(f"- {r['scenario']} : {etat}")
    return bloquants


if __name__ == "__main__":
    dossier = json.loads(Path("aipd.json").read_text(encoding="utf-8"))
    sys.exit(1 if analyser(dossier) else 0)
```

**Étape 5 : exécuter.**

```bash
python3 aipd.py
# Tri assisté des candidatures -> AIPD requise (liste CNIL)
# - Un tiers consulte les CV et les notes : sous réserve de : purge automatique des dossiers
# - Un candidat est écarté à tort par le score : sous réserve de : test des écarts entre groupes
```

Le code de sortie vaut 1. Le risque résiduel est une **prévision** : il ne vaut que si les mesures existent vraiment. Une fois la purge et le test réalisés, passez les deux `en_place` à `true` : les risques s'affichent « réduit » et le code de sortie vaut 0. Placé dans l'[intégration continue](https://babacarane.github.io/journal-tech/entries/2026-12-09-integration-continue-github-actions/), ce contrôle peut bloquer une mise en production prématurée.

## Bonnes pratiques et pièges courants

- **Rédiger l'AIPD après coup.** Elle doit précéder le traitement, quand l'architecture peut encore changer.
- **La ranger pour toujours.** L'article 35, paragraphe 11, demande de vérifier la conformité au moins quand le risque évolue : nouveau modèle, nouvelle source de données, nouveau prestataire.
- **Ne parler que de sécurité.** Nécessité, information, droits et discrimination comptent autant que le chiffrement.
- **Noter les risques au feeling.** Définissez vos échelles avant de commencer, et ne les ajustez pas pour obtenir le résultat souhaité.
- **Croire qu'un produit acheté dispense.** Le fournisseur aide, l'organisation qui décide de l'utiliser reste responsable.
- **Oublier les conséquences.** Un manquement à l'article 35 peut coûter jusqu'à 10 millions d'euros ou 2 % du chiffre d'affaires annuel mondial, le montant le plus élevé étant retenu. Exemple réel : la CNIL a prononcé 3,5 millions d'euros (décision du 30 décembre 2025) contre une société qui transmettait des données à un réseau social pour la publicité. L'absence d'AIPD figurait parmi **plusieurs** manquements : l'amende ne la sanctionne pas seule.

**Ce qui bouge, sans être encore en vigueur.** Le CEPD (Comité européen de la protection des données) a soumis un **modèle européen d'AIPD** à consultation jusqu'au 9 juin 2026. Lors de cette recherche, je n'ai pas trouvé de version finale adoptée. La CNIL précise que ses outils, dont le logiciel libre **PIA**, restent utilisables. Par ailleurs, le paquet de simplification *Digital Omnibus* propose des listes communes à toute l'Union, ainsi qu'un modèle et une méthode harmonisés. C'est un projet en cours de négociation : les listes CNIL restent à appliquer.

## En entretien

- *« Quand faut-il une AIPD ? »* : « Quand le traitement risque fortement de nuire aux personnes. Je regarde la liste de la CNIL, les trois cas de l'article 35, puis les neuf critères européens : à partir de deux, il en faut généralement une. »
- *« Différence avec le registre ? »* : « Le registre recense tous les traitements concernés par l'article 30. L'AIPD approfondit seulement les plus risqués, avec une évaluation des risques et un plan de mesures. »
- *« Qu'apporte un développeur ? »* : « La description réelle des flux et des accès, des mesures concrètes comme la purge ou le contrôle des rôles, et une alerte quand un changement de code modifie le risque. »

## Mini-exercice (15 minutes)

1. Passez au dépistage trois projets : une liste de diffusion envoyant une lettre d'information, une application de covoiturage qui enregistre les trajets à grande échelle, un outil détectant le décrochage d'élèves mineurs. Notez les critères et concluez.
2. Lancez le script, puis ajoutez un troisième scénario sur la **disparition** des dossiers, avec une mesure (sauvegarde et restauration testée).
3. Donnez-lui un résiduel `["maximale", "importante"]` et observez le résultat. Que devrait faire l'équipe avant la mise en service ?
4. Ajoutez à chaque mesure un champ `responsable` et affichez-le à côté des mesures en attente.

## Sources

- CNIL, texte du RGPD, chapitre IV (articles 35 et 36) : <https://cnil.fr/fr/reglement-europeen-protection-donnees/chapitre4>
- CNIL, texte du RGPD, chapitre VIII (article 83) : <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre8>
- CNIL, Ce qu'il faut savoir sur l'AIPD : <https://www.cnil.fr/fr/ce-quil-faut-savoir-sur-lanalyse-dimpact-relative-la-protection-des-donnees-aipd>
- CNIL, liste des traitements avec AIPD requise : <https://www.cnil.fr/sites/default/files/atoms/files/liste-traitements-avec-aipd-requise-v2.pdf>
- CNIL, liste des traitements sans AIPD requise : <https://www.cnil.fr/sites/cnil/files/atoms/files/liste-traitements-aipd-non-requise.pdf>
- G29, lignes directrices sur l'AIPD (WP248) : <https://linc.cnil.fr/sites/linc/files/atoms/files/wp248_rev.01_fr.pdf>
- CNIL, méthode PIA : <https://www.cnil.fr/sites/cnil/files/atoms/files/cnil-pia-1-fr-methode.pdf>
- CNIL, Sécurité, analyse de risques : <https://cnil.fr/fr/securite-analyse-de-risques>
- CNIL, outil PIA : <https://www.cnil.fr/fr/outil-pia-telechargez-et-installez-le-logiciel-de-la-cnil>
- CNIL, consultation sur le modèle européen d'AIPD : <https://www.cnil.fr/fr/aipd-le-cepd-lance-une-consultation-publique>
- CEPD, modèle d'AIPD (page de consultation, en anglais) : <https://www.edpb.europa.eu/our-work-tools/documents/public-consultations/2026/edpb-dpia-template_en>
- CNIL, sanction de 3,5 millions d'euros : <https://www.cnil.fr/fr/transmission-de-donnees-un-reseau-social-des-fins-publicitaires-sanction>
- Analyse non officielle, AIPD et *Digital Omnibus* (Considerati, en anglais) : <https://www.considerati.com/publications/the-digital-omnibus-plan-for-dpia-standardisation/>
- Analyse non officielle, état d'avancement (Captain Compliance, en anglais) : <https://captaincompliance.com/education/digital-omnibus-one-year-on-gdpr-reform-status-2027/>
