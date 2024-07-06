# Welcome to the MineboxTheorycraft wiki!

***

## Commandes

#### Ajouter un item

Cette commande ajoute les items d'un jeu dans un fichier qui sauvegarde tous les items.

```
  /add-item
```

| Paramètre | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `Texte` | **Requis**. Nom de l'item |
| `price` | `Texte` | **Requis**. Prix de l'item |
| `image` | `Image` | **Facultatif**. Image de l'item |

#### Ajouter un craft d'un item

Cette commande ajoute un craft d'un item. Il met à jour dans le fichier de sauvegarde.

```
  /add-craft-item
```

| Paramètre | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name-item-to-modify` | `Texte` | **Requis**. Nom de l'item sur lequel on veut ajouter un craft |
| `name-item-add` | `Texte` | **Requis**. Nom de l'item à ajouter à un craft d'un item  |

#### Supprime un craft d'un item

Cette commande supprime un craft d'un item. Il met à jour dans le fichier de sauvegarde.

```
  /delete-craft-item
```

| Paramètre | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `Texte` | **Requis**. Nom de l'item sur lequel on veut supprimer un craft |

#### Modifier les information d'un item

Cette commande modifie les informations d'un item. Il renvoie vers un modal discord avec plusieurs sections où on peut changer ces informations.

```
  /modify
```

| Paramètre | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `Texte` | **Requis**. Nom de l'item |

#### Rechercher un item

Cette commande recherche un item dans le fichier de sauvegarde. Il renvoie une fiche de présentation de l'item recherché.

```
  /search
```

| Paramètre | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `Texte` | **Requis**. Nom de l'item |

#### Afficher ou modifier un message commerce

Cette commande renvoie deux boutons où l'utilisateur peut choisir entre afficher et modifier un message commerce (Le message commerce est spécifique au serveur Minecraft `Minebox`).

```
  /message-commerce
```

#### Afficher tous les items suivant une méthode de tri

Cette commande renvoie un `Embed` contenant tous les objets suivant trois modes de tri:
> *Ordre alphabétique*

> *Prix croissant*

> *Bénéfice croissant*

```
  /list-items
```

#### Calculer le cout d'un craft

Cette commande calcule le cout d'un craft avec une quantité en paramètre de la commande.

```
  /message-commerce
```

| Paramètre | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `name` | `Texte` | **Requis**. Nom de l'item |
| `quantity` | `Long` | **Requis**. Quantité à craft |