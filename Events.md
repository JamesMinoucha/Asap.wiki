Les Events permets une variétés de choses, vous pouvez importer vos librarys au démarrage d'asap ou ajouter de l'xp à l'utilisateur quand il tape une commande. Pleins de nouvelles choses sont possible avec cette fonctionnalités.

> [NOTE] Les Events sont encore une fonctionnalité bêta

## Utilisation
Les Events fonctionne pratiquement de la même façon que les commandes, une fonction dans la class "events". Le nom de la fonction sera le nom de l'Event, la [liste des Events](https://github.com/JamesMinoucha/Asap/wiki/Events#liste-des-events) va vous aidez à trouver ce que vous avez besoin.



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

L'Event `onStarting` s'exécute à l'ouverture d'asap, juste après l'importation des librarys nécessaire à Asap

1. `sessionCount` - Le nombre de fois qu'Asap à été ouvert

</details>
<details>

<summary>commandSend</summary>

L'Event `commandSend` s'exécute quand l'utilisateur exécute une de ces commande, l'event est envoyé au moment ou la touche Entré est appuyer.

1. `command` - La commande que l'utilisateur à entrer

</details>