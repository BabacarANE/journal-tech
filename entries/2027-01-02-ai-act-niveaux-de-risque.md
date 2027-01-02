---
title: "AI Act : les quatre niveaux de risque et ce qu'ils changent pour un développeur"
date: 2027-01-02
track: donnees-legislation
topic: ai-act-niveaux-de-risque
level: intermédiaire
reading: 9
summary: Le règlement européen sur l'IA classe les systèmes en quatre niveaux de risque, de l'interdit au minimal. On voit comment situer un projet dans cette échelle, ce qui s'applique déjà et ce qui arrive en 2027 et 2028 après l'« omnibus IA ».
---

> Leçon informative : elle ne constitue pas un conseil juridique. Pour un cas réel, rapprochez-vous du délégué à la protection des données (DPO) ou d'un juriste de votre organisation.

## Pourquoi c'est important

Vous ajoutez un assistant à une application de recrutement : il trie les CV et propose une présélection. Un an plus tôt, personne ne vous aurait demandé quoi que ce soit. Aujourd'hui, la même fonctionnalité peut relever d'un règlement européen qui impose documentation, gestion des risques et contrôle humain.

Ce texte, c'est le **règlement (UE) 2024/1689**, plus connu sous le nom d'**AI Act** (« règlement sur l'IA »). Son idée centrale tient en une phrase : **plus un système d'IA peut nuire aux personnes, plus les règles sont strictes**. Au lieu de réglementer « l'IA » en bloc, il range les usages dans quatre niveaux de risque.

Pour un développeur, c'est utile à deux titres. D'abord parce que vous serez amené à coder ces systèmes, pas seulement à les utiliser. Ensuite parce que, dans la continuité du RGPD vu plus tôt dans ce journal, savoir situer un projet dans cette échelle est un réflexe attendu en entreprise et une bonne réponse d'entretien.

## Comment ça marche

### La pyramide des risques

La Commission européenne et la CNIL présentent le règlement sous forme de pyramide à quatre étages. Voici le résumé, avec les exemples cités par la CNIL :

| Niveau | Règle | Exemples |
|---|---|---|
| Risque inacceptable | **Interdit** | Notation sociale, exploitation de la vulnérabilité des personnes, techniques subliminales, reconnaissance des émotions au travail et à l'école |
| Haut risque | **Autorisé sous conditions strictes** | Recrutement, biométrie, certains usages répressifs, IA intégrée à des dispositifs médicaux |
| Risque de transparence | **Obligation d'informer** | Chatbots, contenus générés par IA |
| Risque minimal | **Aucune obligation spécifique** | La grande majorité des systèmes (filtre anti-spam, par exemple) |

Trois termes à retenir, car le texte les emploie sans cesse :

- Le **fournisseur** développe un système d'IA (ou le fait développer) et le met sur le marché sous son nom.
- Le **déployeur** utilise un système d'IA dans le cadre de son activité professionnelle.
- Un même acteur peut être les deux : une entreprise qui développe en interne son outil de présélection de CV est fournisseur et déployeur.

### Le haut risque : deux portes d'entrée

Un système est à haut risque par l'une de ces deux voies :

1. **Annexe I** : l'IA est un composant de sécurité d'un produit déjà réglementé (dispositif médical, jouet, ascenseur, véhicule).
2. **Annexe III** : l'usage figure dans une liste de huit domaines.

Les huit domaines de l'annexe III, avec un exemple chacun :

| Domaine | Exemple |
|---|---|
| Biométrie | Identification biométrique à distance |
| Infrastructures critiques | Gestion du trafic routier, de l'eau, du gaz, de l'électricité |
| Éducation et formation | Décider de l'admission dans un établissement |
| Emploi et gestion des travailleurs | Trier ou évaluer des candidatures |
| Services essentiels | Évaluer la solvabilité ou l'éligibilité à une aide publique |
| Répression | Outils de type détecteur de mensonges |
| Migration, asile, frontières | Évaluer un risque lié à une personne qui entre sur le territoire |
| Justice et processus démocratiques | Aider une autorité judiciaire à chercher les faits et le droit |

Pour les systèmes à haut risque, la CNIL cite les exigences de base : évaluation de conformité, documentation technique et gestion des risques.

### Les amendes

L'article 99 fixe des plafonds, au montant fixe ou au pourcentage du chiffre d'affaires annuel mondial, **le plus élevé des deux** pour une entreprise :

| Manquement | Plafond |
|---|---|
| Pratique interdite (article 5) | 35 millions d'euros ou 7 % |
| Autres obligations listées | 15 millions d'euros ou 3 % |
| Informations inexactes, incomplètes ou trompeuses aux autorités | 7,5 millions d'euros ou 1 % |

Pour les PME, y compris les jeunes pousses, c'est l'inverse : le plafond retenu est le **plus bas** des deux.

### Le calendrier, mis à jour par l'omnibus

Le calendrier initial a été modifié par le **règlement (UE) 2026/1744**, dit « omnibus numérique sur l'IA », signé le 8 juillet 2026 et entré en vigueur le 27 juillet 2026. Voici ce que la CNIL indique, à la date de cette leçon :

| Date | Ce qui s'applique |
|---|---|
| 2 février 2025 | Interdictions (sauf celle sur les contenus pédocriminels et les hypertrucages sexuels) |
| 2 août 2025 | Règles pour les modèles d'IA à usage général |
| 2 août 2026 | Obligations de transparence |
| 2 décembre 2026 | Interdiction des contenus pédocriminels et hypertrucages sexuels ; marquage des contenus pour les systèmes déjà sur le marché avant le 2 août 2026 |
| 2 décembre 2027 | Haut risque de l'annexe III (report depuis août 2026) |
| 2 août 2028 | Haut risque de l'annexe I (report depuis août 2027) |

Autrement dit, au 2 janvier 2027, les interdictions, les règles pour les modèles à usage général et la transparence s'appliquent déjà. Ce qui est repoussé, c'est le gros du haut risque : **le report n'est pas une annulation**, il laisse du temps pour les normes techniques et les outils d'accompagnement.

## Mise en place pas à pas

Pas de commande à installer cette fois : la première étape est un **inventaire**. Pour chaque fonctionnalité d'IA d'un projet, on se pose quatre questions dans l'ordre :

1. L'usage est-il interdit (article 5) ?
2. Relève-t-il de l'annexe I ou de l'un des huit domaines de l'annexe III ?
3. Le système interagit-il avec des personnes ou génère-t-il du contenu (article 50) ?
4. Sinon, il est à risque minimal.

Le petit script ci-dessous (testé avec Python 3.13, il fonctionne aussi avec les versions récentes de la série 3) encode cet ordre. **C'est un outil d'apprentissage** : une vraie qualification juridique demande de lire le texte et ses exceptions.

```python
from dataclasses import dataclass
from enum import Enum


class Niveau(Enum):
    INTERDIT = "risque inacceptable (interdit)"
    HAUT = "haut risque"
    TRANSPARENCE = "risque de transparence"
    MINIMAL = "risque minimal"


DOMAINES_ANNEXE_III = {
    "biometrie", "infrastructures_critiques", "education", "emploi",
    "services_essentiels", "repression", "migration_frontieres",
    "justice_democratie",
}
USAGES_INTERDITS = {
    "notation_sociale", "reconnaissance_emotions_travail", "contenus_pedocriminels",
}


@dataclass
class UsageIA:
    nom: str
    usage: str = ""
    domaine: str = ""
    interagit_avec_humain: bool = False
    genere_contenu: bool = False


def niveau(cas: UsageIA) -> Niveau:
    if cas.usage in USAGES_INTERDITS:
        return Niveau.INTERDIT
    if cas.domaine in DOMAINES_ANNEXE_III:
        return Niveau.HAUT
    if cas.interagit_avec_humain or cas.genere_contenu:
        return Niveau.TRANSPARENCE
    return Niveau.MINIMAL


if __name__ == "__main__":
    cas = [
        UsageIA("Tri de CV", domaine="emploi"),
        UsageIA("Chatbot de support", interagit_avec_humain=True),
        UsageIA("Filtre anti-spam"),
        UsageIA("Score citoyen", usage="notation_sociale"),
    ]
    for c in cas:
        print(f"{c.nom:<22} -> {niveau(c).value}")
```

Sortie obtenue :

```text
Tri de CV              -> haut risque
Chatbot de support     -> risque de transparence
Filtre anti-spam       -> risque minimal
Score citoyen          -> risque inacceptable (interdit)
```

### Ce que l'article 50 demande concrètement

Pour les chatbots et les contenus générés, les obligations de l'article 50 se répartissent entre fournisseur et déployeur :

- **Interaction avec une IA** : le système doit être conçu pour que la personne sache qu'elle parle à une IA, sauf si c'est évident pour une personne normalement informée.
- **Marquage** : les fournisseurs de systèmes qui génèrent de l'audio, de l'image, de la vidéo ou du texte doivent marquer les sorties dans un format lisible par machine, pour qu'on puisse les détecter comme artificielles.
- **Hypertrucages** : le déployeur doit indiquer qu'une image, un son ou une vidéo a été générée ou manipulée. Pour une œuvre manifestement artistique, satirique ou fictive, l'information peut être adaptée pour ne pas gâcher l'œuvre.
- **Texte d'information du public** : un texte généré par IA et publié pour informer sur des sujets d'intérêt public doit être signalé, sauf s'il a été relu ou contrôlé par une personne qui en porte la responsabilité éditoriale.

Côté code, cela se traduit souvent par un message d'accueil explicite dans l'interface du chatbot et par l'ajout de métadonnées dans les fichiers générés.

## Bonnes pratiques et pièges courants

- **Tenir un inventaire des systèmes d'IA** du projet, avec le niveau retenu et la justification. C'est le même esprit que le registre des traitements du RGPD, et les deux se complètent quand l'IA traite des données personnelles.
- **Ne pas confondre les niveaux avec la technologie.** Un même modèle de langage peut servir un chatbot de FAQ (transparence) ou trier des candidatures (haut risque). C'est l'**usage** qui détermine le niveau, pas l'outil.
- **Ne pas se croire hors sujet parce que le haut risque est repoussé.** Les interdictions, la transparence et les règles sur les modèles à usage général s'appliquent déjà.
- **Relier l'IA Act et le RGPD.** Un système de tri de candidatures traite des données personnelles : base légale, information des personnes et analyse d'impact (AIPD) restent à traiter, en plus du règlement sur l'IA.
- **Surveiller les textes.** Le calendrier a déjà bougé une fois : avant d'affirmer une date en entretien ou dans un document, revérifiez-la sur la page de la CNIL ou de la Commission.
- **Éviter le réflexe « tout est à haut risque » ou « rien ne l'est ».** Les deux erreurs coûtent : l'une freine des projets inutilement, l'autre expose à des sanctions.

## En entretien

- **« Que sait-on de l'AI Act ? »** C'est le règlement européen 2024/1689, qui classe les systèmes d'IA en quatre niveaux de risque : inacceptable (interdit), haut risque (exigences renforcées), transparence (informer l'utilisateur) et minimal. Plus le risque pour les personnes est élevé, plus les obligations sont lourdes.
- **« Un outil qui trie des CV est-il concerné ? »** Oui : le recrutement fait partie des domaines de l'annexe III, donc c'est un usage à haut risque. Les obligations correspondantes s'appliquent à partir du 2 décembre 2027 après le report décidé par l'omnibus IA, mais je l'anticiperais dès la conception, avec de la documentation et un contrôle humain.
- **« Vous intégrez un chatbot dans une application, qu'est-ce qui change ? »** Je m'assure que l'utilisateur sait qu'il parle à une IA et, si le système génère des contenus, que ces contenus sont marqués. Ce sont des obligations de transparence, déjà applicables depuis le 2 août 2026.

## Mini-exercice

Copiez le script, puis :

1. Ajoutez trois cas issus de vos projets (ou d'un stage) : un outil qui recommande des cours, un chatbot de support et un outil qui note des copies. Comparez le résultat du script à votre intuition.
2. Ajoutez un champ `sur_le_marche_avant_aout_2026: bool` et une fonction `echeance_marquage(cas)` qui renvoie le 2 décembre 2026 pour un système générant du contenu déjà sur le marché avant le 2 août 2026, et le 2 août 2026 sinon. Quelle limite voyez-vous à une telle règle codée en dur ?
3. Lisez l'article 99 et écrivez une fonction `plafond_amende(categorie, chiffre_affaires, pme)` qui applique la règle « le plus élevé » (entreprise) ou « le plus bas » (PME). Testez avec un chiffre d'affaires de 400 millions d'euros.

## Sources

- [Règlement (UE) 2024/1689 sur l'intelligence artificielle, page de la CNIL : entrée en vigueur et premières questions-réponses](https://cnil.fr/fr/entree-en-vigueur-du-reglement-europeen-sur-lia-les-premieres-questions-reponses-de-la-cnil)
- [Règlement (UE) 2026/1744 (omnibus numérique sur l'IA), EUR-Lex](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng)
- [Commission européenne : l'UE s'accorde pour simplifier les règles sur l'IA](https://digital-strategy.ec.europa.eu/en/news/eu-agrees-simplify-ai-rules-boost-innovation-and-ban-nudification-apps-protect-citizens)
- [AI Act Service Desk : article 99, sanctions](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99)
- [AI Act Service Desk : article 50, obligations de transparence](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)
- [AI Act Service Desk : annexe III, systèmes à haut risque](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3)
- [Résumé des modifications apportées par l'omnibus (regulation-ai.eu, synthèse éditoriale, à recouper avec EUR-Lex)](https://www.regulation-ai.eu/en/changes/)
