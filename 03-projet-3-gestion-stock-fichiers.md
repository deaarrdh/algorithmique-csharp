# Projet 3 — Petite application de gestion de stock avec fichiers

> 📸 **Version illustrée :** toutes les captures d'écran de ce TP sont visibles sur [HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA).

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A
**Auteur :** Rrudhani Deaa
**Date :** décembre 2026

---


---

## 1. Contexte et objectifs

Un petit commerce veut suivre son stock avec une application C# qui sauvegarde les données dans un fichier, pour ne rien perdre quand on ferme le programme.

**Objectifs du projet :**
- Concevoir une application de gestion de stock : ajout, retrait, consultation.
- Sauvegarder les données dans un fichier (**persistance**).
- Recharger automatiquement les données au démarrage.

**Choix réalisés :**
- Application **console** avec un menu.
- Persistance au format **JSON**, dans le fichier `stock.json`.
- **Sauvegarde automatique** après chaque modification, et **chargement automatique** au démarrage.
- Vérification de toutes les saisies : le programme ne plante jamais sur une mauvaise saisie.

**Les opérations CRUD de l'application :**

| Lettre | Signification | Dans l'application |
|---|---|---|
| **C** | Create (créer) | Ajouter un produit |
| **R** | Read (lire) | Afficher le stock, rechercher un produit |
| **U** | Update (modifier) | Entrée de stock, sortie de stock, modification du prix |
| **D** | Delete (supprimer) | Supprimer un produit |

---

## 2. Environnement de travail

- **Éditeur :** Visual Studio Code
- **Langage :** C#
- **Framework :** .NET (SDK installé sur le PC)
- **Bibliothèque JSON :** `System.Text.Json` (incluse dans .NET, rien à installer)
- **Type de projet :** application console
- **Emplacement :** `Documents\Projet3-GestionStock`

---

## 3. Création du projet

Dans un terminal PowerShell :

```
cd Documents
dotnet new console -n Projet3-GestionStock
cd Projet3-GestionStock
code .
```

**Explication :**
- `dotnet new console` crée un projet console C# avec un fichier `Program.cs` et un fichier `.csproj`.
- `-n Projet3-GestionStock` donne le nom du projet et du dossier.
- `code .` ouvre le dossier dans VS Code.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

Le projet s'ouvre ensuite dans VS Code :

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

---

## 4. Structure du projet

Tous les fichiers `.cs` sont à la **racine du projet** :

```
Projet3-GestionStock\
├── bin\                         (généré automatiquement)
├── obj\                         (généré automatiquement)
├── Projet3-GestionStock.csproj
├── Program.cs                   → menu et opérations CRUD
├── Produit.cs                   → classe Produit
├── Stock.cs                     → liste des produits + sauvegarde/chargement
└── stock.json                   → fichier de persistance (créé par le programme)
```

Le fichier `stock.json` n'est **pas créé à la main** : le programme le crée lui-même à la première sauvegarde.

---

## 5. Modélisation : la classe Produit (consigne 1)

**Fichier :** `Produit.cs`

```csharp
// Représente un produit du magasin
public class Produit
{
    public int Id { get; set; }
    public string Nom { get; set; } = "";
    public int Quantite { get; set; }
    public decimal Prix { get; set; }

    // Entrée de stock : on ajoute des articles
    public void AjouterQuantite(int quantite)
    {
        Quantite += quantite;
    }

    // Sortie de stock : on retire des articles, seulement s'il y en a assez
    public bool RetirerQuantite(int quantite)
    {
        if (quantite > Quantite)
            return false;   // pas assez de stock, on refuse

        Quantite -= quantite;
        return true;
    }

    public override string ToString()
    {
        return $"#{Id} - {Nom} : {Quantite} en stock, {Prix:F2} CHF";
    }
}
```

**Explication :**
- Chaque produit a un **Id** (identifiant unique), un **Nom**, une **Quantité** en stock et un **Prix** unitaire.
- Le prix est en `decimal`, le type prévu pour l'**argent** : il calcule exactement, alors que `double` peut faire des erreurs d'arrondi (0,1 + 0,2 = 0,30000000000000004).
- Les propriétés `{ get; set; }` sont **nécessaires pour le JSON** : C# ne sauvegarde et ne recharge que les propriétés publiques qu'il peut lire et modifier.
- `AjouterQuantite` sert aux **entrées de stock** (réception de marchandise).
- `RetirerQuantite` sert aux **sorties de stock** (ventes). Elle renvoie `false` si on veut retirer plus que ce qu'il y a : le stock ne peut **jamais devenir négatif**.
- `ToString()` est redéfinie pour afficher un produit lisiblement, par exemple `#1 - Stylo bleu : 70 en stock, 1.20 CHF`.

---

## 6. Modélisation : la classe Stock (consignes 1, 3 et 4)

**Fichier :** `Stock.cs`

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*


```csharp
using System.Text.Encodings.Web;
using System.Text.Json;

// Le stock du magasin : une liste de produits + la sauvegarde dans un fichier
public class Stock
{
    public List<Produit> Produits { get; set; } = new List<Produit>();

    // CREATE : ajoute un nouveau produit avec un Id automatique
    public Produit Ajouter(string nom, int quantite, decimal prix)
    {
        // On cherche le plus grand Id existant pour donner le suivant
        int idMax = 0;
        foreach (Produit p in Produits)
        {
            if (p.Id > idMax)
                idMax = p.Id;
        }

        Produit nouveau = new Produit
        {
            Id = idMax + 1,
            Nom = nom,
            Quantite = quantite,
            Prix = prix
        };
        Produits.Add(nouveau);
        return nouveau;
    }

    // READ : cherche un produit par son Id (recherche linéaire)
    public Produit? Rechercher(int id)
    {
        foreach (Produit p in Produits)
        {
            if (p.Id == id)
                return p;
        }
        return null; // pas trouvé
    }

    // DELETE : supprime un produit de la liste
    public void Supprimer(Produit produit)
    {
        Produits.Remove(produit);
    }

    // Options du JSON : indenté (lisible) et accents écrits normalement
    private static readonly JsonSerializerOptions options = new JsonSerializerOptions
    {
        WriteIndented = true,
        Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping
    };

    // SAUVEGARDE : écrit tous les produits dans le fichier
    public void Sauvegarder(string chemin)
    {
        string json = JsonSerializer.Serialize(Produits, options);
        File.WriteAllText(chemin, json);
    }

    // CHARGEMENT : lit le fichier au démarrage
    public static Stock Charger(string chemin)
    {
        Stock stock = new Stock();

        // 1er lancement : le fichier n'existe pas encore
        if (!File.Exists(chemin))
        {
            Console.WriteLine("Aucun fichier de stock trouvé : démarrage avec un stock vide.");
            return stock;
        }

        try
        {
            string json = File.ReadAllText(chemin);
            List<Produit>? liste = JsonSerializer.Deserialize<List<Produit>>(json);
            if (liste != null)
                stock.Produits = liste;
        }
        catch (JsonException)
        {
            // Fichier abîmé (modifié à la main avec une erreur, par exemple)
            Console.WriteLine("Le fichier de stock est illisible : démarrage avec un stock vide.");
        }

        return stock;
    }
}
```

### 6.1 Les opérations sur la liste

- `List<Produit>` plutôt qu'un tableau : une liste peut **grandir et rétrécir** (`Add`, `Remove`), alors qu'un tableau a une taille fixe.
- **`Ajouter`** donne automatiquement un **Id = plus grand Id existant + 1**.
  - On ne prend pas « nombre de produits + 1 » : après une suppression, on risquerait de redonner un Id qui existe déjà.
  - Avec cette méthode, un Id n'est **jamais réutilisé**, même après une suppression.
- **`Rechercher`** parcourt la liste produit par produit (**recherche linéaire**) et renvoie `null` si l'Id n'existe pas.
- **`Supprimer`** retire le produit de la liste.

### 6.2 La sauvegarde (consigne 3)

- `JsonSerializer.Serialize` **sérialise** la liste : il transforme les objets C# en texte JSON.
- `WriteIndented = true` écrit le JSON sur plusieurs lignes avec des retraits, pour qu'il soit lisible.
- `JavaScriptEncoder.UnsafeRelaxedJsonEscaping` garde les accents lisibles. Sans cette option, « Clé » serait écrit `Cl\u00E9`. Le mot « Unsafe » ne concerne que les pages web, pas un fichier local.
- `File.WriteAllText` crée le fichier s'il n'existe pas, et le **remplace entièrement** sinon. Tout le stock est réécrit à chaque sauvegarde.

### 6.3 Le chargement (consigne 4)

- `Charger` est `static` : on l'appelle **avant** d'avoir un stock (`Stock.Charger("stock.json")`), et c'est elle qui le crée.
- `File.Exists` gère le **premier lancement**, quand le fichier n'existe pas encore : on démarre avec un stock vide.
- `JsonSerializer.Deserialize` **désérialise** : il recrée la liste de produits à partir du texte JSON.
- `try / catch (JsonException)` : si le fichier est abîmé, le programme affiche un message au lieu de planter.
- `List<Produit>?` : `Deserialize` peut renvoyer `null`, donc on vérifie avant d'utiliser la liste.

---

## 7. Le programme principal : menu et CRUD (consigne 2)

**Fichier :** `Program.cs`

```csharp
using System.Globalization;

// ===== PROGRAMME PRINCIPAL =====
const string Fichier = "stock.json";

// Chargement du fichier au démarrage
Stock stock = Stock.Charger(Fichier);
Console.WriteLine($"{stock.Produits.Count} produit(s) chargé(s) depuis {Fichier}.");

bool continuer = true;

while (continuer)
{
    Console.WriteLine();
    Console.WriteLine("========== GESTION DE STOCK ==========");
    Console.WriteLine("1. Afficher le stock");
    Console.WriteLine("2. Ajouter un produit");
    Console.WriteLine("3. Entrée de stock (réception)");
    Console.WriteLine("4. Sortie de stock (vente)");
    Console.WriteLine("5. Modifier le prix d'un produit");
    Console.WriteLine("6. Supprimer un produit");
    Console.WriteLine("0. Quitter");
    Console.Write("Ton choix : ");
    string? choix = Console.ReadLine();
    Console.WriteLine();

    switch (choix)
    {
        case "1": AfficherStock(stock); break;
        case "2": AjouterProduit(stock); break;
        case "3": EntreeStock(stock); break;
        case "4": SortieStock(stock); break;
        case "5": ModifierPrix(stock); break;
        case "6": SupprimerProduit(stock); break;
        case "0": continuer = false; break;
        default: Console.WriteLine("Choix invalide, tape un chiffre entre 0 et 6."); break;
    }

    // Sauvegarde automatique après chaque modification
    if (choix is "2" or "3" or "4" or "5" or "6")
    {
        stock.Sauvegarder(Fichier);
        Console.WriteLine($"(Stock sauvegardé dans {Fichier})");
    }
}

stock.Sauvegarder(Fichier);
Console.WriteLine("Stock sauvegardé. Au revoir !");


// ===== OPÉRATIONS DU MENU =====

// READ : affiche tout le stock sous forme de tableau
static void AfficherStock(Stock stock)
{
    if (stock.Produits.Count == 0)
    {
        Console.WriteLine("Le stock est vide.");
        return;
    }

    Console.WriteLine($"{"Id",4} | {"Nom",-20} | {"Quantité",8} | {"Prix (CHF)",10}");
    Console.WriteLine(new string('-', 52));
    foreach (Produit p in stock.Produits)
    {
        string alerte = p.Quantite < 5 ? "  <- stock bas" : "";
        Console.WriteLine($"{p.Id,4} | {p.Nom,-20} | {p.Quantite,8} | {p.Prix,10:F2}{alerte}");
    }
}

// CREATE : ajoute un nouveau produit
static void AjouterProduit(Stock stock)
{
    string nom = LireTexte("Nom du produit : ");
    int quantite = LireEntier("Quantité initiale : ", 0);
    decimal prix = LireDecimal("Prix unitaire (CHF) : ", 0);

    Produit p = stock.Ajouter(nom, quantite, prix);
    Console.WriteLine($"Produit ajouté : {p}");
}

// UPDATE : entrée de stock (on reçoit de la marchandise)
static void EntreeStock(Stock stock)
{
    Produit? p = DemanderProduit(stock);
    if (p == null) return;

    int quantite = LireEntier("Quantité reçue : ", 1);
    p.AjouterQuantite(quantite);
    Console.WriteLine($"Nouveau stock : {p}");
}

// UPDATE : sortie de stock (on vend de la marchandise)
static void SortieStock(Stock stock)
{
    Produit? p = DemanderProduit(stock);
    if (p == null) return;

    int quantite = LireEntier("Quantité à retirer : ", 1);
    if (p.RetirerQuantite(quantite))
        Console.WriteLine($"Nouveau stock : {p}");
    else
        Console.WriteLine($"Impossible : il n'y a que {p.Quantite} {p.Nom} en stock.");
}

// UPDATE : modifie le prix d'un produit
static void ModifierPrix(Stock stock)
{
    Produit? p = DemanderProduit(stock);
    if (p == null) return;

    p.Prix = LireDecimal($"Nouveau prix pour {p.Nom} (actuel : {p.Prix:F2} CHF) : ", 0);
    Console.WriteLine($"Prix modifié : {p}");
}

// DELETE : supprime un produit après confirmation
static void SupprimerProduit(Stock stock)
{
    Produit? p = DemanderProduit(stock);
    if (p == null) return;

    Console.Write($"Supprimer définitivement « {p.Nom} » ? (o/n) : ");
    string? reponse = Console.ReadLine();
    if (reponse != null && reponse.Trim().ToLower() == "o")
    {
        stock.Supprimer(p);
        Console.WriteLine("Produit supprimé.");
    }
    else
    {
        Console.WriteLine("Suppression annulée.");
    }
}


// ===== FONCTIONS DE SAISIE (avec vérification) =====

// Demande un Id et renvoie le produit, ou null s'il n'existe pas
static Produit? DemanderProduit(Stock stock)
{
    if (stock.Produits.Count == 0)
    {
        Console.WriteLine("Le stock est vide.");
        return null;
    }

    AfficherStock(stock);
    int id = LireEntier("Id du produit : ", 1);
    Produit? p = stock.Rechercher(id);
    if (p == null)
        Console.WriteLine($"Aucun produit avec l'Id {id}.");
    return p;
}

// Demande un texte non vide
static string LireTexte(string message)
{
    while (true)
    {
        Console.Write(message);
        string? saisie = Console.ReadLine();
        if (!string.IsNullOrWhiteSpace(saisie))
            return saisie.Trim();
        Console.WriteLine("Le texte ne peut pas être vide.");
    }
}

// Demande un nombre entier supérieur ou égal à min
static int LireEntier(string message, int min)
{
    while (true)
    {
        Console.Write(message);
        if (int.TryParse(Console.ReadLine(), out int valeur) && valeur >= min)
            return valeur;
        Console.WriteLine($"Entre un nombre entier supérieur ou égal à {min}.");
    }
}

// Demande un nombre décimal (accepte 2,50 ou 2.50) supérieur ou égal à min
static decimal LireDecimal(string message, decimal min)
{
    while (true)
    {
        Console.Write(message);
        string saisie = (Console.ReadLine() ?? "").Replace(',', '.');
        if (decimal.TryParse(saisie, NumberStyles.Number, CultureInfo.InvariantCulture, out decimal valeur) && valeur >= min)
            return valeur;
        Console.WriteLine($"Entre un nombre supérieur ou égal à {min} (ex : 2,50).");
    }
}
```

### 7.1 Le programme principal

- `const string Fichier = "stock.json";` : le nom du fichier n'est écrit qu'**une seule fois**, il suffit de modifier cette ligne pour le changer.
- **Chargement au démarrage :** `Stock.Charger(Fichier)` est la toute première action du programme.
- `while (continuer)` : le menu s'affiche en boucle jusqu'à ce que l'utilisateur tape 0.
- `switch` : selon le choix, on appelle la bonne fonction. `default` gère les choix invalides.
- **Sauvegarde automatique** après chaque modification (choix 2 à 6) : même si la fenêtre est fermée brutalement, aucune donnée n'est perdue. Le stock est aussi sauvegardé en quittant.
- `choix is "2" or "3" or ...` est une écriture courte de `choix == "2" || choix == "3" || ...`.

### 7.2 Les opérations du menu

- Chaque choix du menu a **sa propre fonction** : le `switch` reste court et chaque fonction fait une seule chose.
- **Afficher le stock (Read) :**
  - les produits sont affichés sous forme de tableau aligné ;
  - `{p.Nom,-20}` aligne le nom à gauche sur 20 caractères ;
  - un **opérateur ternaire** (`condition ? si vrai : si faux`) ajoute l'alerte « stock bas » quand il reste moins de 5 articles.
- **Ajouter un produit (Create) :** on demande le nom, la quantité et le prix, puis `stock.Ajouter` crée le produit avec un Id automatique.
- **Entrée et sortie de stock (Update) :**
  - l'entrée appelle `AjouterQuantite` ;
  - la sortie appelle `RetirerQuantite` et affiche un message d'erreur si le stock est insuffisant.
- **Modifier le prix (Update) :** le prix actuel est affiché pour aider l'utilisateur.
- **Supprimer (Delete) :** une **confirmation** (o/n) est demandée pour éviter les suppressions par erreur.

### 7.3 Les fonctions de saisie

- `TryParse` essaie de convertir le texte en nombre **sans planter**. Si l'utilisateur tape « abc », il renvoie `false` (alors que `int.Parse` ferait planter le programme).
- `while (true)` : la question est reposée **tant que la saisie n'est pas valide**. Le `return` sort de la boucle dès que la saisie est correcte.
- Le paramètre `min` permet d'utiliser la même fonction pour plusieurs cas : la quantité initiale peut être 0, mais une entrée ou une sortie doit être d'au moins 1.
- `LireDecimal` accepte **2,50 et 2.50** : la virgule est remplacée par un point, puis le nombre est lu en format international (`CultureInfo.InvariantCulture`). Ça marche quel que soit le réglage de langue du PC.
- `DemanderProduit` regroupe des étapes utilisées par 4 opérations (afficher le stock, demander l'Id, vérifier qu'il existe), pour ne pas répéter le même code.

---

## 8. Compilation

```
dotnet build
```

La compilation réussit sans erreur.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

---

## 9. Tests des opérations CRUD

Lancement avec :

```
dotnet run
```

### 9.1 Premier démarrage

Au premier lancement, le fichier `stock.json` n'existe pas encore. Le programme affiche « Aucun fichier de stock trouvé : démarrage avec un stock vide. » puis « 0 produit(s) chargé(s) depuis stock.json. ».

Test supplémentaire : le choix 4 (sortie de stock) sur un stock vide affiche « Le stock est vide. » sans planter.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

Au lancement suivant, le fichier existe mais contient une liste vide. Le programme affiche directement « 0 produit(s) chargé(s) », sans le message « Aucun fichier », et le choix 1 confirme que le stock est vide.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

### 9.2 Ajout de produits (Create)

Trois produits ajoutés avec le choix 2 :

| Id | Nom | Quantité initiale | Prix (CHF) |
|---|---|---|---|
| 1 | Stylo bleu | 50 | 1,20 |
| 2 | Cahier A4 | 30 | 3,50 |
| 3 | Clé USB 64 Go | 10 | 22,90 |

- Chaque produit reçoit **automatiquement** son Id.
- Pendant les saisies, un nom de produit tapé par erreur à la place du choix du menu (« Clé USB 112 Go ») a été refusé avec « Choix invalide » : le programme a simplement réaffiché le menu.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

Affichage du stock avec le choix 1 :

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

### 9.3 Mises à jour (Update)

**Sortie de stock :** 5 Cahiers A4 retirés (30 → 25).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Entrée de stock :** 20 Stylos bleus reçus (50 → 70).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Modification du prix :** la Clé USB 64 Go passe de 22,90 à 20,00 CHF.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Sorties de Clés USB :** retrait de 4 puis de 2 (10 → 6 → 4).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*


Quand il reste moins de 5 Clés USB, l'alerte « <- stock bas » apparaît dans le tableau (visible sur les captures de la partie 9.4).

### 9.4 Cas d'erreur

| Test | Saisie | Résultat obtenu |
|---|---|---|
| Retirer plus que le stock | 100 Clés USB | « Impossible : il n'y a que 4 Clé USB 64 Go en stock. » |
| Id inexistant | Id 99 | « Aucun produit avec l'Id 99. » |
| Texte au lieu d'un nombre | `abc` | « Entre un nombre entier supérieur ou égal à 1. », la question est reposée |
| Choix invalide au menu | `9` | « Choix invalide, tape un chiffre entre 0 et 6. » |
| Texte au menu | « Clé USB 112 Go » | « Choix invalide, tape un chiffre entre 0 et 6. » |
| Opération sur un stock vide | choix 4 | « Le stock est vide. » |

Tous les cas d'erreur sont gérés : le programme affiche un message clair et ne plante jamais.

**Retirer plus que le stock** (l'alerte « stock bas » est aussi visible) :

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Id inexistant :**

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Texte au lieu d'un nombre :**

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Choix invalide au menu :**

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

---

## 10. Le fichier de persistance (livrable 2)

### 10.1 Contenu du fichier

Après les tests, le fichier `stock.json` est apparu à la racine du projet, visible dans l'Explorateur de VS Code :

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

Contenu du fichier :

```json
[
  {
    "Id": 1,
    "Nom": "Stylo bleu",
    "Quantite": 69,
    "Prix": 1.20
  },
  {
    "Id": 2,
    "Nom": "Cahier A4",
    "Quantite": 25,
    "Prix": 3.50
  },
  {
    "Id": 3,
    "Nom": "Clé USB 64 Go",
    "Quantite": 4,
    "Prix": 20.00
  }
]
```

- Les quantités et les prix correspondent exactement aux opérations faites dans le programme.
- Le Stylo bleu est à 69 : un stylo a été retiré à la fin du test de saisie « abc » (une quantité valide a été saisie après le message d'erreur).
- Les prix sont écrits avec un **point** (`20.00`), c'est la norme JSON, alors que la console affiche une virgule.

### 10.2 Documentation du format

- **Nom :** `stock.json`
- **Emplacement :** dossier depuis lequel on lance `dotnet run`, ici la racine du projet. Le chemin est **relatif**.
- **Format :** JSON, encodage UTF-8, indenté.
- **Structure :**
  - `[ ... ]` : un **tableau** JSON, la liste des produits ;
  - `{ ... }` : un **objet** JSON, un produit ;
  - `"Clé": valeur` : une propriété du produit.

| Champ | Type C# | Type JSON | Description | Règle |
|---|---|---|---|---|
| `Id` | `int` | nombre entier | Identifiant unique du produit | Attribué automatiquement (plus grand Id + 1), jamais réutilisé |
| `Nom` | `string` | texte | Nom du produit | Ne peut pas être vide |
| `Quantite` | `int` | nombre entier | Nombre d'articles en stock | Toujours ≥ 0 |
| `Prix` | `decimal` | nombre décimal | Prix unitaire en CHF | Toujours ≥ 0, écrit avec un point (norme JSON) |

- **Lecture du fichier :** une seule fois, au démarrage du programme.
- **Écriture du fichier :** après chaque modification (ajout, entrée, sortie, prix, suppression) et à la fermeture. Le fichier est entièrement réécrit à chaque fois.
- **Cas particuliers gérés par le code :**
  - fichier absent → démarrage avec un stock vide (premier lancement) ;
  - fichier illisible → message d'avertissement et stock vide, sans plantage.

### 10.3 Pourquoi JSON plutôt que CSV ou texte ?

- Le JSON garde le **nom de chaque champ** : le fichier est compréhensible sans documentation.
- .NET sait le lire et l'écrire directement avec `System.Text.Json`, sans découper le texte à la main.
- Avec un CSV, il aurait fallu gérer à la main les séparateurs, et les virgules dans les prix (3,50) ou dans les noms.

---

## 11. Preuve de persistance (consigne 5 / livrable 3)

### 11.1 Avant la fermeture du programme

État du stock à la fin des tests, le 1er décembre (choix 1), juste avant de quitter avec le choix 0 :

| Id | Nom | Quantité | Prix (CHF) |
|---|---|---|---|
| 1 | Stylo bleu | 69 | 1,20 |
| 2 | Cahier A4 | 25 | 3,50 |
| 3 | Clé USB 64 Go | 4 | 20,00 |

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*


### 11.2 Après redémarrage

Le programme est relancé avec `dotnet run` **le lendemain**, le 2 décembre. Il affiche « **3 produit(s) chargé(s) depuis stock.json.** », et le stock est **identique** à celui de la veille : 69 Stylos bleus, 25 Cahiers A4 et 4 Clés USB 64 Go à 20,00 CHF, avec l'alerte « stock bas ».

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

✅ Les données ont bien été sauvegardées dans le fichier et rechargées au démarrage, même après l'arrêt du PC.

### 11.3 Test complémentaire : suppression et Id automatique

1. **Suppression** du Cahier A4 (Id 2) avec le choix 6 et la confirmation `o`. Le programme affiche « Produit supprimé. » puis sauvegarde le fichier. Le choix 1 montre qu'il ne reste que le Stylo bleu et la Clé USB.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

2. **Ajout** d'un nouveau « Cahier A4 » (30 en stock, prix saisi `3,5`). Il reçoit l'**Id 4**, et non l'Id 2 ou 3 : les Id ne sont jamais réutilisés, même après une suppression.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

3. **Affichage final** (choix 1) : les produits ont les Id 1, 3 et 4.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

---

## 12. Problèmes rencontrés et solutions

### Le programme affichait « Hello, World! »

Au premier `dotnet run`, le programme affichait seulement « Hello, World! » au lieu du menu.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*

**Cause :** `Program.cs` contenait encore le code généré par `dotnet new console`. Le code du menu n'y avait pas été collé, ou le fichier n'était pas enregistré. La compilation réussissait quand même, car le code de départ est valide.

**Solution :** j'ai remplacé tout le contenu de `Program.cs` par le code du menu, enregistré avec Ctrl + S, puis relancé `dotnet run`.

**Ce que j'en retiens :** une compilation réussie ne prouve pas que c'est le bon code qui tourne. Il faut toujours **enregistrer** ses fichiers et vérifier le résultat à l'exécution.

### Tester le code sur dotnetfiddle.net

J'ai essayé de vérifier `Stock.cs` sur dotnetfiddle.net : de nombreuses erreurs s'affichaient (`File`, `List`, `Console` inconnus).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA)*


**Cause :**
- dotnetfiddle n'ajoute pas les `using` automatiques d'un projet .NET ;
- il ne voit qu'un seul fichier, donc pas la classe `Produit` ;
- il ne peut pas créer de fichier sur le disque, donc impossible de tester la persistance.

**Solution :** vérification directement dans le projet avec `dotnet build`, qui a réussi sans erreur.

---

## 13. Conclusion

- L'application permet de **gérer un stock complet** : ajout, consultation, entrées, sorties, modification du prix et suppression (CRUD).
- Les données sont **sauvegardées automatiquement** dans un fichier JSON après chaque modification, et **rechargées au démarrage**.
- La preuve de persistance montre que le stock est identique avant et après le redémarrage, suppressions comprises.
- Les saisies sont vérifiées et les cas d'erreur sont gérés : le programme ne plante jamais, même avec une mauvaise saisie ou un fichier absent.
- Ce projet m'a appris à **séparer les responsabilités** :
  - `Produit` contient les données et les règles d'un produit ;
  - `Stock` gère la liste et le fichier ;
  - `Program` gère le dialogue avec l'utilisateur.


---

*Documentation rédigée par Deaa Rrudhani — Geneva Institute of Technology, classe E1A.* · 📸 [Version illustrée](https://hackmd.io/X63IP6upRBmWo2RzA3QKBA) · ↩️ [Sommaire du dépôt](./README.md)
