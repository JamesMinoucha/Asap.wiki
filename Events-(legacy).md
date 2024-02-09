> [!IMPORTANT]
> This page of the plugin developer guide is legacy, and this feature is not currently implemented into Asap. If you even want to continue, you will need to translate in french 🧐


Les Events permets une variétés de choses, et vous ouvre à beaucoup plus de possibilité. comme les commandes, l'utilisation des Events est simple comme bonjour. Si vous voulez apprendre l'utilisation des Events, rendez vous sur [cette partie](https://github.com/JamesMinoucha/Asap/wiki/Events#utilisation).

> En développement, indisponible pour le moment

## Fonctionnement
Fonctionnement logique des Events, arrive bientôt...

## Utilisation

Les Events fonctionne pratiquement de la même façon que les commandes, il vous suffit de créer une nouvelle class `events` et d'y mettre des définition avec le nom des Events souhaiter, la fonction sera automatiquement appelé à chaque fois que l'événement se produira. La [liste des Events](https://github.com/JamesMinoucha/Asap/wiki/Events#liste-des-events).

Premièrement, un Event peut embarqué des informations utile. Pour l'exemple, nous allons nous avancer sur l'Event `whenCommandSend`, pour récupérer par exemple la commande qui a été taper, nous allons avant devoir récupérer le nom de la valeur qui lui est attribué. Pour cela, nous avons deux possibilité, premièrement allez le récupérer ici sur la documentation, ou alors `print` les paramètres pour le trouver.

Pour cela, il faudra comprendre la récupération des paramètres, nous allons mettre un paramètre `infos`, ou celui qu'on veut, qui permettra de recevoir tout les informations en tuple, et ensuite on exécutera `print(infos)`. Cela renvera `{'command': 'commandeImportante', 'commandResult': True}` et nous pouvons apercevoir la valeur `command`, bravo !

Voici un exemple d'utilisation d'Event fonctionnel :
```py
def whenCommandSend(infos):
    print(infos["command"])
    # Lors de l'envoi d'une commande, renvoi ce que l'utilisateur à marqué
```

Sur ce, bon coding !

## Liste des Events
Voici la liste des Events disponible sur Asap.

| Event | Description |
| --- | --- |
| `onStarting` | Au démarrage d'asap, pratique pour l'importation |
| `whenCommandSend` | A l'envoi d'une commande de l'utilisateur |

Voici les informations et paramètres pour chaque Events, pour récupérer ces informations, vous pouvez mettre n'importe quel paramètres et les informations seront envoyer en tuple, voici un exemple :

```py
def importantEvent(infos):
    a = infos["command"]
```

<details>

<summary>onStarting</summary>

L'Event `onStarting` s'exécute à l'ouverture d'asap, juste après l'importation des librarys nécessaire à Asap.

1. `sessionCount` - Le nombre de fois qu'Asap à été ouvert

</details>
<details>

<summary>whenCommandSend</summary>

L'Event `whenCommandSend` s'exécute quand l'utilisateur exécute une commande, l'Event est envoyé au moment ou la touche Entré est appuyer. Pour information, la commande peut mener à une erreur et cela enverra comme même l'Event.

1. `command` - La commande que l'utilisateur à entrer
2. `commandResult` - Renvoi False si le résultat de la commande est une erreur

</details>