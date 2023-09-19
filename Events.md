Les Events permets une variétés de choses, et vous ouvre à beaucoup plus de possibilité. comme les commandes, l'utilisation des Events est simple comme bonjour. Si vous voulez apprendre l'utilisation des Events, rendez vous sur [cette partie](https://github.com/JamesMinoucha/Asap/wiki/Events#utilisation).

> En développement, indisponible pour le moment

## Fonctionnement
Les Events on approximativement le même système que les commandes

## Utilisation
Les Events fonctionne pratiquement de la même façon que les commandes, une fonction dans la class "events". Le nom de la fonction sera le nom de l'Event, la [liste des Events](https://github.com/JamesMinoucha/Asap/wiki/Events#liste-des-events) va vous aidez à trouver ce que vous avez besoin, technique alternative, vous pouvez print les informations de l'Event.



## Liste des Events
Voici la liste des Events disponible sur Asap.

| Event | Description |
| --- | --- |
| `onStarting` | Au démarrage d'asap, pratique pour l'importation |
| `commandSend` | A l'envoi d'une commande de l'utilisateur |

Voici les informations et paramètres pour chaque Events, pour récupérer ces informations, vous allez utiliser comme paramètres "*args" et utiliser le nom de l'informations, voici un exemple :

```py
def commandSend(*args):
    print(args["command"])
    # Lors de l'envoi d'une commande, renvoi ce que l'utilisateur à marqué
```

<details>

<summary>onStarting</summary>

L'Event `onStarting` s'exécute à l'ouverture d'asap, juste après l'importation des librarys nécessaire à Asap.

1. `sessionCount` - Le nombre de fois qu'Asap à été ouvert

</details>
<details>

<summary>commandSend</summary>

L'Event `commandSend` s'exécute quand l'utilisateur exécute une commande, l'event est envoyé au moment ou la touche Entré est appuyer. Pour information, la commande peut mener à une erreur et cela enverra comme même l'Event.

1. `command` - La commande que l'utilisateur à entrer
2. `commandResult` - Renvoi False si le résultat de la commande est une erreur

</details>