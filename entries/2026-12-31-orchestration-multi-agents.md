---
title: Orchestration multi-agents, un chef d'orchestre, des travailleurs, et quand s'en passer
date: 2026-12-31
track: ia
topic: orchestration-multi-agents
level: avancé
reading: 10
summary: Faire collaborer plusieurs agents IA peut accélérer une recherche et dépasser la limite de contexte d'un seul modèle, mais coûte beaucoup de tokens. On voit le patron orchestrateur-travailleurs, un code Python qui tourne, et les critères pour choisir entre un agent seul et plusieurs.
---

## Pourquoi c'est important

La leçon sur les [agents](../2026-12-10-agents-ia-boucle-outils-memoire/) a décrit la boucle d'un agent : le modèle réfléchit, appelle un outil, lit le résultat, recommence. Un seul agent finit pourtant par buter sur deux limites. La première est la **fenêtre de contexte** (la quantité de texte que le modèle peut garder « en tête » en une fois) : plus il lit de pages et de fichiers, plus elle se remplit. La seconde est le temps : un agent qui explore dix pistes les explore l'une après l'autre.

L'**orchestration multi-agents** répond à ces deux limites en répartissant le travail entre plusieurs instances de modèle, chacune avec son propre contexte. Anthropic a décrit en juin 2025 son système de recherche construit ainsi : un agent principal qui planifie et plusieurs sous-agents qui explorent en parallèle. Sur leur évaluation interne, l'ensemble (Opus 4 en chef, Sonnet 4 en sous-agents) a dépassé de 90,2 % un Opus 4 seul.

Mais ce gain a un prix, et c'est le point que l'on retient le mieux en entretien : selon la même source, un agent consomme environ 4 fois plus de tokens qu'un simple échange de chat, et un système multi-agents environ 15 fois plus. Savoir **quand ne pas** utiliser plusieurs agents est donc aussi important que savoir en construire.

## Comment ça marche

### Workflow ou agent, deux familles à distinguer

L'article d'Anthropic « Building Effective Agents » (décembre 2024) sépare deux choses. Dans un **workflow**, le chemin est écrit dans le code : le programme décide de l'ordre des appels au modèle. Dans un **agent**, c'est le modèle qui décide lui-même des étapes et des outils. Il décrit cinq patrons de workflow :

| Patron | Principe | Exemple |
|---|---|---|
| Chaînage (*prompt chaining*) | étapes séquentielles, la sortie de l'une nourrit la suivante | générer un plan, puis rédiger |
| Routage (*routing*) | classer l'entrée puis l'envoyer vers un traitement spécialisé | question simple vers un petit modèle, cas difficile vers un modèle plus capable |
| Parallélisation | sous-tâches indépendantes en même temps, ou même tâche répétée pour voter | analyser dix fichiers à la fois |
| Orchestrateur-travailleurs | un modèle central découpe la tâche, délègue, puis synthétise | modifier plusieurs fichiers dont la liste n'est pas connue d'avance |
| Évaluateur-optimiseur | un modèle produit, un autre critique, en boucle | traduction relue par un second modèle |

Le conseil de fond du même article : commencer par la solution la plus simple, et n'ajouter de la complexité que si elle améliore réellement les résultats.

### Le patron orchestrateur-travailleurs

```text
                    question
                       │
                ┌──────▼───────┐
                │ Orchestrateur│  planifie, délègue, synthétise
                └──┬────┬────┬─┘
        missions   │    │    │
            ┌──────▼┐ ┌─▼────┐ ┌▼──────┐
            │Worker1│ │Worker2│ │Worker3│  chacun dans son propre contexte
            └──────┬┘ └─┬────┘ └┬──────┘
                   └────┼───────┘
                  résultats condensés
                        │
                ┌───────▼──────┐
                │ Orchestrateur│ ──► réponse finale
                └──────────────┘
```

Trois idées à retenir :

- **Isolation du contexte.** Chaque travailleur lit beaucoup, mais ne renvoie qu'un résumé. L'orchestrateur garde donc un contexte léger. La documentation du SDK Claude Agent le dit pour ses sous-agents : seul le message final du sous-agent remonte au parent.
- **La mission doit être complète.** Le travailleur ne voit pas la conversation du parent. Anthropic insiste : sans objectif précis, format de sortie, outils autorisés et limites, les sous-agents dupliquent le travail ou laissent des trous. C'est de l'**ingénierie de contexte** : tout ce que le travailleur doit savoir tient dans la mission.
- **L'effort doit être proportionné.** Dans leur retour d'expérience, un fait simple demande un agent et 3 à 10 appels d'outils, une comparaison 2 à 4 sous-agents, une recherche complexe plus de 10. Sans règle explicite, les premières versions lançaient des dizaines de sous-agents pour une question banale.

### Quand ça ne marche pas

Harrison Chase (LangChain, juin 2025) formule un critère utile : les tâches de **lecture** (chercher, analyser) se parallélisent bien, les tâches d'**écriture** beaucoup moins, parce que chaque action porte des décisions implicites et que deux agents peuvent en prendre de contradictoires (deux styles de code, deux conventions de nommage). Dans le système d'Anthropic, la recherche est multi-agents mais la rédaction finale reste confiée à un seul agent. Anthropic note aussi que la plupart des tâches de programmation se prêtent moins bien à la parallélisation que la recherche.

## Mise en place pas à pas

Versions utilisées : Python 3.13, bibliothèque standard uniquement (`asyncio`). Le faux modèle ci-dessous se remplace par un vrai appel d'API sans changer la structure.

### 1. Un orchestrateur minimal qui tourne

Fichier `orchestre.py` :

```python
import asyncio
import time
from dataclasses import dataclass


@dataclass
class Mission:
    """Ce que l'orchestrateur transmet à un travailleur : tout le contexte utile."""
    objectif: str
    format_sortie: str
    outils: list[str]
    limites: str


async def appeler_llm(role: str, consigne: str) -> str:
    """Faux LLM : remplacez par un vrai appel d'API. Simule latence et réponse."""
    await asyncio.sleep(1.0)
    return f"[{role}] réponse à : {consigne[:50]}"


async def planifier(question: str) -> list[Mission]:
    # En vrai : un appel LLM qui renvoie un plan structuré (JSON).
    sujets = ["Spring Boot", "Django", "Laravel"]
    return [
        Mission(
            objectif=f"Résumer les points forts de {s} pour une API REST",
            format_sortie="3 puces maximum, une source par puce",
            outils=["recherche_web"],
            limites="5 appels d'outils maximum, ne pas comparer avec les autres",
        )
        for s in sujets
    ]


async def travailleur(m: Mission) -> str:
    consigne = f"{m.objectif}. Format : {m.format_sortie}. Limites : {m.limites}"
    return await asyncio.wait_for(appeler_llm("travailleur", consigne), timeout=5)


async def orchestrer(question: str) -> str:
    missions = await planifier(question)
    resultats = await asyncio.gather(
        *(travailleur(m) for m in missions), return_exceptions=True
    )
    bons = [r for r in resultats if not isinstance(r, Exception)]
    echecs = len(resultats) - len(bons)
    synthese = await appeler_llm("synthèse", "\n".join(bons))
    return f"{synthese}\n({len(bons)} réussis, {echecs} échecs)"


if __name__ == "__main__":
    debut = time.perf_counter()
    print(asyncio.run(orchestrer("Quel framework pour une API ?")))
    print(f"durée : {time.perf_counter() - debut:.1f} s")
```

```bash
python orchestre.py
```

Ce qui a été testé : le script tourne tel quel et affiche `3 réussis, 0 échecs` en environ 2 secondes. Les trois travailleurs d'une seconde chacun s'exécutent en parallèle (1 seconde au total), puis la synthèse ajoute 1 seconde. En séquentiel, il faudrait 4 secondes. Avec un travailleur volontairement bloqué plus longtemps que le `timeout`, le programme affiche `2 réussis, 1 échecs` et la synthèse se fait quand même avec les résultats disponibles. Seul le faux modèle a été utilisé : aucun vrai appel d'API n'a été fait.

Trois choix de conception se lisent dans ce code :

- la `Mission` est un objet explicite avec objectif, format, outils et limites, pas une phrase vague ;
- `asyncio.gather(..., return_exceptions=True)` empêche qu'un travailleur en échec fasse tomber tous les autres ;
- le `timeout` borne le temps : sans lui, un seul travailleur bloqué bloque la synthèse.

### 2. La même idée avec le SDK Claude Agent

Le SDK Claude Agent (paquet `claude-agent-sdk`, dernière version publiée sur PyPI au 31 décembre 2026 : 0.2.205) permet de déclarer des sous-agents sans écrire la boucle soi-même. Chaque sous-agent a une `description` (quand l'utiliser), un `prompt` (son rôle), une liste d'outils autorisés et éventuellement un modèle. Le principal les invoque via l'outil `Agent`. Schéma d'après la documentation officielle, non exécuté ici car il demande un accès à l'API :

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition


async def main():
    options = ClaudeAgentOptions(
        allowed_tools=["Read", "Grep", "Glob", "Agent"],
        agents={
            "relecteur-securite": AgentDefinition(
                description="Cherche les failles dans le code. À utiliser pour une revue de sécurité.",
                prompt="Tu relis du code en cherchant les failles. Réponds par une liste courte.",
                tools=["Read", "Grep", "Glob"],  # lecture seule
                model="sonnet",
            ),
        },
        max_budget_usd=2.0,  # plafond de dépense, sous-agents inclus
    )
    async for message in query(
        prompt="Utilise le relecteur-securite pour auditer le dossier src/",
        options=options,
    ):
        if hasattr(message, "result"):
            print(message.result)


asyncio.run(main())
```

Le point à retenir est la **restriction d'outils** : un relecteur n'a besoin que de la lecture, on ne lui donne donc ni écriture ni exécution de commandes.

## Bonnes pratiques et pièges courants

- **Commencer par un seul agent.** Passer au multi-agents seulement si la tâche est large, parallélisable, dépasse la fenêtre de contexte, et si sa valeur justifie un coût multiplié (Anthropic parle d'environ 15 fois les tokens d'un chat).
- **Plafonner.** Un agent décide seul combien de sous-agents lancer, et chacun appelle l'API. La documentation du SDK propose des garde-fous : profondeur d'imbrication (3 niveaux par défaut), nombre de sous-agents simultanés (jusqu'à 64 par défaut) et budget en dollars. Posez-les avant de laisser tourner une requête sans surveillance. Attention aux anciens tutoriels : ils affirment parfois qu'un sous-agent ne peut pas en créer d'autres, ce qui n'est plus vrai dans la version actuelle de la documentation.
- **Séparer lecture et écriture.** Paralléliser l'exploration, centraliser les modifications dans un seul agent ou un seul point de fusion.
- **Compter les tokens, pas seulement les appels.** Sur le test BrowseComp, Anthropic indique que l'usage de tokens à lui seul explique environ 80 % de la variance de performance : plus d'agents améliore surtout les résultats parce qu'on dépense davantage de tokens sur le problème.
- **Observer et évaluer.** Journalisez chaque mission et chaque résultat. Anthropic recommande de démarrer l'évaluation avec une vingtaine de requêtes réelles, notées par un modèle juge avec une grille, puis contrôlées par des humains. Les erreurs se propagent d'un agent à l'autre, il faut pouvoir les retrouver.
- **Se méfier des frameworks opaques.** Ils cachent les prompts et les réponses, ce qui complique le débogage : comprenez ce qu'ils font avant de les adopter.
- **Traiter les sorties comme des données non fiables.** Le résultat d'un sous-agent peut contenir du texte venu du web. Ne l'exécutez pas comme une instruction sans contrôle.

## En entretien

- *« Quand utiliseriez-vous plusieurs agents plutôt qu'un seul ? »* « Quand la tâche est large et parallélisable, par exemple une recherche sur plusieurs sources, qu'elle dépasse le contexte d'un seul modèle et que sa valeur justifie un coût en tokens bien supérieur. Pour de l'écriture de code fortement couplé, je préfère un agent seul. »
- *« Comment évitez-vous que les sous-agents fassent n'importe quoi ? »* « Chaque sous-agent reçoit une mission complète (objectif, format de sortie, outils, limites), des outils restreints, un délai maximum et un budget global. L'orchestrateur synthétise et un seul point écrit le résultat final. »
- *« Workflow ou agent ? »* « Si le chemin est connu, j'écris un workflow dans le code : c'est plus prévisible et moins cher. Je laisse le modèle décider seulement quand le nombre d'étapes n'est pas prévisible. »

## Mini-exercice

En 15 minutes :

1. Copiez `orchestre.py` et exécutez-le. Notez la durée (environ 2 secondes).
2. Remplacez `asyncio.gather` par une boucle séquentielle `for` avec `await`. Mesurez de nouveau : vous devriez voir environ 4 secondes.
3. Ajoutez un compteur global de « tokens » (par exemple la longueur des consignes envoyées) et un plafond : si le total dépasse une limite, l'orchestrateur refuse de lancer les missions restantes.
4. Bonus : faites échouer volontairement un travailleur avec une exception et vérifiez que la synthèse se fait quand même.

## Sources

- [Anthropic, How we built our multi-agent research system (13 juin 2025)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic, Building effective agents (19 décembre 2024)](https://www.anthropic.com/engineering/building-effective-agents)
- [Documentation Claude Agent SDK, Subagents](https://code.claude.com/docs/en/agent-sdk/subagents)
- [LangChain, How and when to build multi-agent systems (16 juin 2025)](https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems)
- [PyPI, claude-agent-sdk](https://pypi.org/project/claude-agent-sdk/)
