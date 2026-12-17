---
title: Appel d'outils et MCP, brancher un LLM sur le monde réel
date: 2026-12-17
track: ia
topic: appel-d-outils-et-mcp
level: intermédiaire
reading: 11
summary: L'appel d'outils permet à un modèle de demander l'exécution d'une fonction, MCP standardise la façon de publier ces fonctions. On écrit un serveur MCP en Python, on l'interroge, puis on le branche sur Claude.
---

## Pourquoi c'est important

Un LLM (grand modèle de langage) ne lit pas votre base de données et n'envoie aucun e-mail : il produit du texte. L'**appel d'outils** (*tool use* ou *function calling*) comble ce manque. Vous décrivez des fonctions au modèle, il répond « appelle celle-ci avec ces arguments », et votre programme exécute.

La leçon sur les [agents](../2026-12-10-agents-ia-boucle-outils-memoire/) a montré la boucle. Reste un problème de plomberie : si chaque application réécrit son connecteur vers GitHub, vers la base de données ou vers l'agenda, on obtient, pour M applications et N services, jusqu'à M × N intégrations à maintenir. Le **Model Context Protocol** (MCP), présenté par Anthropic le 25 novembre 2024, est un protocole ouvert qui vise à remplacer ce produit par une somme : chaque service publie un **serveur MCP** une fois, chaque application intègre un **client MCP** une fois. En décembre 2025, Anthropic a confié MCP à l'Agentic AI Foundation, un fonds rattaché à la Linux Foundation et cofondé avec Block et OpenAI.

## Comment ça marche

### Deux étages à ne pas confondre

```text
 LLM  ◄── appel d'outils (API du fournisseur) ──►  votre application (hôte)
                                                        │ client MCP
                                                        │ MCP (JSON-RPC 2.0)
                                                        ▼
                                                   serveur MCP ──► base, API, fichiers
```

- L'**appel d'outils** relie le modèle à votre code. Chaque fournisseur a son format.
- **MCP** relie votre code aux outils. Le modèle ne parle jamais directement au serveur MCP.

Dans les deux cas, un outil se résume à un **nom**, une **description** en langage naturel et un **schéma JSON** (un format qui décrit les champs attendus et leurs types).

| | API Claude (Messages) | API OpenAI (Responses) | MCP |
|---|---|---|---|
| Schéma des arguments | `input_schema` | `parameters` | `inputSchema` |
| Demande du modèle | bloc `tool_use` | élément `function_call` | requête `tools/call` |
| Résultat | bloc `tool_result` | `function_call_output` | champ `content` |

Les deux API proposent aussi un mode **strict** (`"strict": true`) qui contraint les arguments générés à respecter le schéma. Chez OpenAI, il impose `additionalProperties: false` et la présence de toutes les propriétés dans `required`. Un schéma respecté ne veut pas dire des valeurs justes : un identifiant bien typé peut ne correspondre à rien.

Les outils ont un coût : leurs définitions comptent dans les tokens d'entrée facturés. Vingt serveurs branchés « au cas où », ce sont des descriptions envoyées à chaque requête.

### Ce que contient MCP

Trois rôles : l'**hôte** (l'application qui embarque le LLM), le **client** (le connecteur dans l'hôte) et le **serveur**. Un serveur peut proposer trois choses :

| Primitive | Contrôlée par | Exemple |
|---|---|---|
| **Tools** (outils) | le modèle | créer un ticket, lancer une requête |
| **Resources** (ressources) | l'application | le contenu d'un fichier, un schéma de base |
| **Prompts** (gabarits) | l'utilisateur | une commande « résume mes réunions » |

Deux transports sont courants. En **stdio**, le client lance le serveur comme un sous-processus local et échange des messages par l'entrée et la sortie standard. En **Streamable HTTP**, le serveur est distant et partagé.

La version actuelle de la spécification, datée du **28 juillet 2026**, a rendu le protocole **sans état** : la poignée de main `initialize` et l'identifiant de session ont disparu, chaque requête transporte sa version de protocole et les capacités du client. Une requête peut donc arriver sur n'importe quelle instance derrière un répartiteur de charge. Cette version déprécie aussi *Roots*, *Sampling*, *Logging* et l'ancien transport HTTP+SSE. Beaucoup de tutoriels en ligne décrivent encore l'ancien fonctionnement.

## Mise en place pas à pas

Versions utilisées : Python 3.13, SDK officiel `mcp` 2.3.0 (sorti le 2 octobre 2026), SDK `anthropic` 2.22.0, modèle `claude-haiku-5-5`.

```bash
python -m venv .venv && source .venv/bin/activate
pip install "mcp[cli]==2.3.0" "anthropic==2.22.0"
```

### 1. Le serveur

Fichier `server.py`, avec des entreprises fictives :

```python
from datetime import date
from typing import Literal

from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError

mcp = MCPServer("candidatures")

CANDIDATURES = [  # données fictives
    {"id": 1, "entreprise": "Banque Horizon", "statut": "sans réponse", "envoyee": "2026-11-20"},
    {"id": 2, "entreprise": "Studio Pixel", "statut": "entretien prévu", "envoyee": "2026-12-01"},
]

Statut = Literal["sans réponse", "entretien prévu"]


@mcp.tool()
def lister_candidatures(statut: Statut | None = None) -> list[dict]:
    """Liste les candidatures en alternance, avec filtre facultatif sur le statut."""
    return [c for c in CANDIDATURES if statut in (None, c["statut"])]


@mcp.tool()
def jours_depuis_envoi(id: int) -> int:
    """Nombre de jours écoulés depuis l'envoi de la candidature d'identifiant donné."""
    for c in CANDIDATURES:
        if c["id"] == id:
            return (date.today() - date.fromisoformat(c["envoyee"])).days
    raise ToolError(f"candidature {id} introuvable, appelle lister_candidatures")


if __name__ == "__main__":
    mcp.run()  # transport stdio par défaut
```

Aucun schéma écrit à la main : le SDK le déduit des **annotations de type** et tire la description de la **docstring**. Le `Literal` devient un `enum`, donc une valeur inventée est rejetée avant d'atteindre votre code.

### 2. Vérifier sans LLM

Fichier `client.py`, à lancer depuis le même dossier avec `python client.py` :

```python
import asyncio, json, sys

from mcp import Client, StdioServerParameters
from mcp.client.stdio import stdio_client


async def main() -> None:
    serveur = StdioServerParameters(command=sys.executable, args=["server.py"])
    async with Client(stdio_client(serveur)) as client:
        for outil in (await client.list_tools()).tools:
            print(outil.name, "->", json.dumps(outil.input_schema, ensure_ascii=False))
        for nom, args in [("jours_depuis_envoi", {"id": 1}),
                          ("jours_depuis_envoi", {"id": 99}),
                          ("lister_candidatures", {"statut": "perdue"})]:
            r = await client.call_tool(nom, args)
            print(nom, args, "| is_error =", r.is_error, "|", r.content[0].text)


asyncio.run(main())
```

À l'exécution, le premier appel renvoie un nombre de jours, les deux autres reviennent avec `is_error = True` et un message exploitable. La spécification distingue en effet deux familles d'erreurs :

- les **erreurs de protocole** (requête mal formée, outil inconnu), renvoyées comme erreurs JSON-RPC ;
- les **erreurs d'exécution** (valeur invalide, règle métier, API en panne), renvoyées dans le résultat avec `isError: true`, pour que le modèle corrige et réessaie.

### 3. Brancher le serveur sur un modèle

Fichier `pont.py`. C'est ici que les deux étages se rejoignent (il faut `export ANTHROPIC_API_KEY="..."`, les appels sont facturés) :

```python
import asyncio, sys

from anthropic import AsyncAnthropic
from mcp import Client, StdioServerParameters
from mcp.client.stdio import stdio_client

MODELE = "claude-haiku-5-5"


async def lancer(llm, demande: str) -> str:
    serveur = StdioServerParameters(command=sys.executable, args=["server.py"])
    async with Client(stdio_client(serveur)) as mcp:
        # 1. découverte : le format MCP se traduit presque champ pour champ
        outils = [{"name": o.name, "description": o.description or "",
                   "input_schema": o.input_schema}
                  for o in (await mcp.list_tools()).tools]
        messages = [{"role": "user", "content": demande}]

        for _ in range(6):  # plafond de tours
            rep = await llm.messages.create(model=MODELE, max_tokens=2000,
                                            tools=outils, messages=messages)
            messages.append({"role": "assistant", "content": rep.content})
            if rep.stop_reason != "tool_use":
                texte = "".join(b.text for b in rep.content if b.type == "text")
                return f"[{rep.stop_reason}] {texte}"

            resultats = []
            for bloc in rep.content:
                if bloc.type == "tool_use":
                    print("appel :", bloc.name, bloc.input)
                    r = await mcp.call_tool(bloc.name, bloc.input)  # 2. exécution
                    texte = "\n".join(c.text for c in r.content if c.type == "text")
                    resultats.append({"type": "tool_result", "tool_use_id": bloc.id,
                                      "content": texte, "is_error": r.is_error})
            messages.append({"role": "user", "content": resultats})
    return "Arrêt : trop de tours."


if __name__ == "__main__":
    print(asyncio.run(lancer(AsyncAnthropic(), " ".join(sys.argv[1:]))))
```

```bash
python pont.py "Quelles candidatures sont sans réponse, et depuis combien de jours ?"
```

Ce qui a été testé : `server.py` et `client.py` ont tourné réellement (version de protocole `2026-07-28`). `pont.py` a tourné avec un **faux client Anthropic** qui rejoue des demandes d'outils, dont un identifiant absent et un outil inexistant, tous deux revenus en erreur. Il n'a pas été lancé contre le vrai modèle. Observation au passage : avec ce SDK, l'outil inexistant est revenu comme un résultat en erreur, et non comme l'erreur de protocole décrite par la spécification. Testez le comportement réel, pas seulement le texte.

L'intérêt de MCP apparaît ici : `server.py` peut être réutilisé tel quel par un autre hôte compatible (assistant de code, application de bureau), sans toucher à son code. Pour un serveur **distant**, l'API Claude propose aussi un *connecteur MCP* (en bêta, en-tête `mcp-client-2025-11-20`) qui fait la boucle côté Anthropic. Il exige une URL HTTPS publique, ne gère pas les serveurs stdio et n'expose que les outils.

## Bonnes pratiques et pièges courants

**Conception**

- **Peu d'outils, bien décrits.** La description est la seule documentation que lit le modèle. Dites quand utiliser l'outil, ses limites et les unités.
- **Valider côté serveur**, même avec un schéma strict. La spécification impose aux serveurs de valider les entrées, contrôler les accès, limiter la fréquence des appels et assainir les sorties.
- **N'écrivez rien sur `stdout` dans un serveur stdio.** Ce canal est réservé aux messages MCP : un `print()` de débogage peut casser la communication. Journalisez sur `stderr`.
- **Épinglez les versions.** Le SDK Python 2.x a renommé `FastMCP` en `MCPServer` : un tutoriel écrit pour la 1.x échoue dès l'import.

**Sécurité**

- **Un serveur local est un programme qui tourne avec vos droits.** N'installez que des sources de confiance, lisez la commande de lancement en entier, isolez-le (conteneur, accès restreint aux fichiers et au réseau).
- **Les descriptions et les résultats d'un serveur tiers entrent dans le contexte du modèle.** Ils peuvent porter une **injection de prompt** (des instructions cachées dans des données). La spécification demande de traiter les annotations d'outils comme non fiables, sauf serveur de confiance.
- **Humain dans la boucle** pour toute action sensible : montrer les arguments, demander confirmation, journaliser.
- **Pas de transfert de jeton** (*token passthrough*) : un serveur MCP ne doit accepter que des jetons émis pour lui, jamais relayer tel quel celui du client vers une API.
- **Un identifiant d'état n'est pas une authentification.** Puisque le protocole n'a plus de session, un serveur qui renvoie un `panier_id` doit vérifier à chaque appel qu'il appartient bien à l'appelant.

## En entretien

- **« Appel d'outils et MCP, quelle différence ? »** « L'appel d'outils est la façon dont le modèle demande à mon code d'exécuter une fonction. MCP est un protocole standard entre mon application et les serveurs qui fournissent ces fonctions. L'un n'empêche pas l'autre : je liste les outils MCP, je les passe au modèle, puis je relaie ses demandes au serveur. »
- **« Quand écrire un serveur MCP plutôt qu'une fonction locale ? »** « Quand plusieurs applications ou équipes doivent réutiliser la même intégration. Pour un outil propre à une seule application, une fonction suffit et évite un processus de plus. »
- **« Quels risques ? »** « Injection de prompt via les descriptions ou les résultats, permissions trop larges, serveur local malveillant. Je réponds par le moindre privilège, la validation côté serveur et la confirmation humaine. »

## Mini-exercice (15 minutes)

1. Lancez `client.py` et comparez le schéma affiché de `lister_candidatures` avec la signature Python. Où retrouve-t-on le `Literal` et la valeur par défaut ?
2. Ajoutez un outil `changer_statut(id, statut)` qui lève une `ToolError` si l'identifiant n'existe pas, et testez les deux cas depuis `client.py`.
3. Ajoutez un `print("debug")` au début d'un outil, puis remplacez-le par `print("debug", file=sys.stderr)`. Comparez les messages d'erreur du client et retenez pourquoi la seconde forme est la bonne.
4. Question de réflexion : lequel de vos trois outils devrait demander une confirmation humaine dans `pont.py`, et où placeriez-vous ce contrôle ?

## Sources

- Model Context Protocol, [spécification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), [outils](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), [transport stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) et [notions côté serveur](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)
- Blog MCP, [la spécification du 28 juillet 2026](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Model Context Protocol, [bonnes pratiques de sécurité](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)
- [SDK Python `mcp` sur PyPI](https://pypi.org/project/mcp/)
- Documentation Claude, [appel d'outils](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [mode strict](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use) et [connecteur MCP](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)
- Documentation OpenAI, [function calling](https://developers.openai.com/api/docs/guides/function-calling)
- Anthropic, [annonce de MCP](https://www.anthropic.com/news/model-context-protocol) (novembre 2024) et [don à l'Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) (décembre 2025)
