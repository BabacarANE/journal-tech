---
title: "Violation de données : reconnaître l'incident et notifier dans les 72 heures"
date: 2026-12-26
track: donnees-legislation
topic: violation-de-donnees-notification
level: intermédiaire
reading: 9
summary: Ce qui compte comme violation de données, quand il faut prévenir la CNIL et les personnes concernées, et comment tenir un registre des incidents avec un petit script Python qui calcule l'échéance.
---

> Leçon informative : elle ne constitue pas un conseil juridique. Pour un cas réel, rapprochez-vous du délégué à la protection des données (DPO) de votre organisation ou d'un juriste.

## Pourquoi c'est important

Un vendredi soir, un collègue pousse par erreur un export CSV de clients dans un dépôt public. Le lundi matin, quelqu'un le remarque. Question : qu'est-ce qui est obligatoire, et dans quel délai ?

Le RGPD (règlement général sur la protection des données) répond avec deux articles. L'article 33 impose de **prévenir l'autorité de contrôle** (en France, la CNIL) dans des délais très courts. L'article 34 impose, dans les cas graves, de **prévenir les personnes concernées**. Le point qui surprend les développeurs : l'obligation ne concerne pas que les pirates. Une erreur de manipulation ou un disque perdu en relèvent aussi.

Pour un futur alternant, savoir réagir à ce moment-là est un vrai plus : c'est souvent un développeur qui découvre l'incident en premier.

## Comment ça marche

### Qu'est-ce qu'une violation ?

Selon la CNIL, il y a violation de données personnelles lorsqu'un traitement a subi une atteinte à la **disponibilité**, à l'**intégrité** ou à la **confidentialité** des données, de façon accidentelle ou illicite. Trois familles donc :

| Atteinte | Ce qui se passe | Exemple |
|---|---|---|
| Confidentialité | Quelqu'un accède à des données sans y être autorisé | Export client publié par erreur |
| Intégrité | Des données sont modifiées sans l'avoir voulu | Notes d'élèves altérées après une intrusion |
| Disponibilité | Des données disparaissent ou deviennent inaccessibles | Suppression accidentelle de dossiers médicaux sans sauvegarde |

Les deux derniers exemples font partie de ceux que cite la CNIL elle-même, avec la perte d'une clé USB non sécurisée contenant la base clients.

### Trois niveaux de réaction

Tout incident ne mène pas à une notification. L'obligation dépend du **risque pour les personnes** (pas pour l'entreprise), comme pour l'AIPD vue plus tôt dans ce journal.

```text
Incident constaté
   |
   v
Il touche des données personnelles ? -- non --> incident de sécurité classique
   | oui
   v
1. TOUJOURS : l'inscrire au registre interne des violations
   |
   v
Risque pour les droits et libertés des personnes ?
   | non -> pas de notification (mais on justifie dans le registre)
   | oui
   v
2. Notifier la CNIL, au plus tard 72 h après en avoir pris connaissance
   |
   v
Risque ÉLEVÉ ?
   | oui
   v
3. Informer aussi les personnes concernées, dans les meilleurs délais
```

### Les 72 heures

L'article 33 demande de notifier « dans les meilleurs délais » et, **si possible**, dans les 72 heures après avoir pris connaissance de la violation. Si ce délai est dépassé, la notification doit expliquer le retard. Deux détails pratiques :

- Le délai est exprimé en heures, pas en jours ouvrés : organisez-vous comme si le week-end comptait.
- Le point de départ est le moment où l'organisme a **connaissance** de la violation. Les lignes directrices du CEPD (Comité européen de la protection des données, version 2.0 du 28 mars 2023) la situent au moment où l'on est raisonnablement certain qu'un incident de sécurité a compromis des données personnelles. Une courte enquête initiale est admise avant d'en arriver là.

Pas de panique si tout n'est pas connu : l'article 33 permet une notification **en plusieurs temps**. On envoie ce qu'on sait, puis on complète sans retard injustifié.

### Ce que la notification contient

Au minimum (article 33, paragraphe 3) :

- la nature de la violation, avec si possible les catégories et le nombre approximatif de personnes et d'enregistrements concernés ;
- le nom et les coordonnées du DPO ou d'un autre point de contact ;
- les conséquences probables ;
- les mesures prises ou proposées, y compris pour atténuer les effets négatifs.

En France, la notification passe par le téléservice de la CNIL (notifications.cnil.fr), réservé aux responsables de traitement. En cas de cyberattaque, la CNIL conseille aussi de déposer plainte et de conserver les preuves techniques.

### Informer les personnes

Quand le risque est **élevé** (usurpation d'identité, données de santé exposées, mots de passe en clair, etc.), l'article 34 impose d'écrire aux personnes, en langage clair : ce qui s'est passé, un contact, les conséquences probables, les mesures prises et, de préférence, des conseils (changer son mot de passe, se méfier de certains messages).

Trois cas dispensent de cette information :

1. des protections appropriées s'appliquaient déjà aux données touchées, le **chiffrement** étant l'exemple type (à condition que la clé ne soit pas compromise) ;
2. des mesures prises ensuite écartent le risque élevé ;
3. prévenir chacun demanderait des efforts disproportionnés : on passe alors par une communication publique d'efficacité équivalente.

En cas de doute sur le niveau de risque, la CNIL recommande de notifier : elle indiquera si les personnes doivent être informées. L'autorité peut aussi imposer cette information si l'organisme ne l'a pas faite.

### Qui fait quoi : responsable et sous-traitant

Le **responsable du traitement** décide et porte l'obligation. Le **sous-traitant** (le prestataire qui traite les données pour son compte, par exemple un hébergeur ou un éditeur SaaS) doit l'alerter dans les meilleurs délais, sans avoir à évaluer lui-même le risque. Il peut notifier à la place du responsable si le contrat l'y autorise, mais la responsabilité reste chez le responsable. D'où l'intérêt de prévoir ce délai d'alerte dans le contrat.

## Mise en place pas à pas

Le registre des violations n'a pas de format imposé. Voici un petit outil en Python (testé avec Python 3.10 ou plus, bibliothèque standard seulement) qui structure les informations demandées par la CNIL et calcule l'échéance de 72 heures.

```python
# registre_violations.py
from dataclasses import dataclass, field
from datetime import datetime, timedelta, timezone

DELAI_CNIL = timedelta(hours=72)


@dataclass
class Violation:
    nature: str                      # confidentialité, intégrité ou disponibilité
    description: str
    connaissance: datetime           # moment où l'on a pris connaissance
    personnes_approx: int | None = None
    enregistrements_approx: int | None = None
    consequences: str = ""
    mesures: list[str] = field(default_factory=list)
    risque: str = "a-evaluer"        # aucun | present | eleve | a-evaluer
    justification: str = ""          # obligatoire si aucune notification

    def echeance_cnil(self) -> datetime:
        return self.connaissance + DELAI_CNIL

    def notifier_cnil(self) -> bool:
        return self.risque in {"present", "eleve", "a-evaluer"}

    def informer_personnes(self) -> bool:
        return self.risque == "eleve"

    def heures_restantes(self, maintenant: datetime) -> float:
        return (self.echeance_cnil() - maintenant).total_seconds() / 3600


if __name__ == "__main__":
    v = Violation(
        nature="confidentialité",
        description="Export CSV clients publié par erreur dans un dépôt public",
        connaissance=datetime(2026, 12, 21, 8, 30, tzinfo=timezone.utc),
        personnes_approx=1200,
        enregistrements_approx=1200,
        consequences="Hameçonnage possible à partir des noms et courriels",
        mesures=["Dépôt retiré", "Historique purgé", "Sécurisation du processus d'export"],
        risque="present",
    )
    maintenant = datetime(2026, 12, 22, 8, 30, tzinfo=timezone.utc)
    print("Notifier la CNIL :", v.notifier_cnil())
    print("Informer les personnes :", v.informer_personnes())
    print("Échéance :", v.echeance_cnil().isoformat())
    print(f"Heures restantes : {v.heures_restantes(maintenant):.1f}")
```

Résultat attendu pour ce scénario : notification CNIL requise, information des personnes non requise a priori (risque présent mais pas jugé élevé), et 48 heures restantes un jour après la découverte. Remarquez le choix par défaut `a-evaluer`, qui déclenche la notification : tant que le risque n'est pas écarté, on reste prudent.

Côté équipe, trois réflexes se préparent **avant** l'incident :

- un contact joignable (le DPO ou un référent) et une procédure écrite : qui évalue, qui décide, qui notifie ;
- des journaux exploitables, sans lesquels on ne sait pas dire combien de personnes sont concernées ;
- des clauses d'alerte dans les contrats avec les sous-traitants.

## Bonnes pratiques et pièges courants

- **Documenter même quand on ne notifie pas.** Le registre est obligatoire pour toute violation (article 33, paragraphe 5), avec les faits, les effets et les mesures correctives. Si on décide de ne pas notifier, on note pourquoi.
- **Ne pas attendre d'avoir tout compris.** Une notification initiale incomplète vaut mieux qu'une notification tardive, puisque le texte autorise les compléments.
- **Confondre « pas de fuite » et « pas de violation ».** Un ransomware avec restauration réussie depuis une sauvegarde reste une perte temporaire de disponibilité, et une notification peut être nécessaire si les attaquants ont eu accès aux données (exemple des lignes directrices du CEPD).
- **Chiffrer vraiment.** Un chiffrement correct, avec une clé non compromise, peut dispenser d'informer les personnes. Un mot de passe stocké en clair ne le permet pas (voir la leçon sur le hachage).
- **Oublier le sous-traitant.** Sans clause d'alerte, vous pouvez apprendre l'incident par la presse, et les 72 heures courent dès que vous en avez connaissance.
- **Mal cibler l'autorité.** Pour un traitement transfrontalier, la notification va à l'autorité « chef de file », qui n'est pas forcément la CNIL.
- **Les enjeux.** Les manquements aux obligations des articles 25 à 39 (dont les articles 33 et 34) peuvent entraîner des amendes jusqu'à 10 millions d'euros ou 2 % du chiffre d'affaires annuel mondial, le montant le plus élevé étant retenu (article 83, paragraphe 4).

## En entretien

- **« Un incident de sécurité est-il toujours une violation de données ? »** Non. C'est une violation seulement si des données personnelles sont touchées dans leur confidentialité, leur intégrité ou leur disponibilité. Et même alors, on ne notifie la CNIL que s'il y a un risque pour les personnes.
- **« Quel est le délai ? »** 72 heures après la prise de connaissance, si possible, avec la possibilité de notifier en plusieurs temps et d'expliquer un retard. Les personnes sont informées en plus, dans les meilleurs délais, quand le risque est élevé.
- **« Vous découvrez une fuite en tant que développeur, que faites-vous ? »** Je stoppe l'exposition si je peux le faire sans détruire de preuves, je préviens tout de suite le DPO ou le référent sécurité avec les faits que je connais, et je consigne l'heure de découverte, car elle fixe le départ du délai.

## Mini-exercice

Copiez le script, puis :

1. Ajoutez un deuxième scénario à `__main__` : une clé USB perdue contenant une base clients non chiffrée, avec `risque="eleve"`. Vérifiez que `informer_personnes()` renvoie `True`.
2. Ajoutez un champ `chiffre: bool` et modifiez `informer_personnes()` pour renvoyer `False` si les données étaient chiffrées avec une clé non compromise (première dispense de l'article 34). Quelles autres conditions faut-il vérifier avant de s'y fier ?
3. Écrivez une méthode `en_retard(maintenant)` qui renvoie `True` quand l'échéance est dépassée, et ajoutez-y un champ `motif_retard` à renseigner dans ce cas.

## Sources

- [Notifier une violation de données personnelles (CNIL)](https://www.cnil.fr/fr/notification-de-violation-de-donnees-personnelles)
- [Violations de données personnelles : les règles à suivre (CNIL)](https://www.cnil.fr/fr/violations-de-donnees-personnelles-les-regles-suivre)
- [RGPD, article 33 : notification à l'autorité de contrôle](https://gdpr-text.com/fr/read/article-33/)
- [RGPD, article 34 : communication à la personne concernée](https://gdpr-text.com/fr/read/article-34/)
- [RGPD, article 83 : amendes administratives](https://gdpr-text.com/fr/read/article-83)
- [Lignes directrices 9/2022 du CEPD sur la notification des violations (version 2.0, FR)](https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202209_personal_data_breach_notification_v2.0_fr_0.pdf)
