# Projet 1 — Application de gestion d'une bibliothèque (console)

> 📸 **Version illustrée :** toutes les captures d'écran de ce TP sont visibles sur [HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw).

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A — **Niveau :** Débutant — **Durée :** 1 semaine (PPE)
**Auteur :** Rrudhani Deaa


---

## 1. Contexte

Une petite bibliothèque associative veut une application console simple pour gérer ses livres, ses membres et ses emprunts.

**Objectifs pédagogiques :**
- Concevoir les classes principales (`Livre`, `Membre`, `Emprunt`)
- Implémenter les opérations de base (ajouter, emprunter, retourner)
- Gérer les cas d'erreur simples (livre indisponible, identifiant inexistant, saisie invalide)

**Livrables :**
- Le code source C# commenté → sections 4 et 5
- Un jeu de tests manuels documenté → section 6
- Un diagramme de classes simple → section 3

---

## 2. Environnement et structure du projet

| Élément | Choix |
|---|---|
| Langage | C# |
| Plateforme | .NET 10 (SDK 10.0.404) |
| Type de projet | Application console |
| Éditeur | Visual Studio Code |
| OS | Windows 11 |

### Arborescence

```
Projet1-Bibliotheque/
├── Bibliotheque.csproj        → fichier du projet .NET
├── Program.cs                 → menu console + saisies (point d'entrée)
├── GestionBibliotheque.cs     → logique métier (ajouter, emprunter, retourner)
├── Modeles/
│   ├── Livre.cs
│   ├── Membre.cs
│   └── Emprunt.cs
├── tests/                     → fichiers d'entrées des 9 scénarios de test
├── resultats/                 → sorties obtenues pour chaque test
├── demo/                      → un .bat par test (pour l'affichage et les captures)
├── lancer-tests.bat           → compile + lance tous les tests
├── lancer-tests.ps1           → même chose en PowerShell
└── captures/                  → captures d'écran de la doc
```

**Pourquoi séparer en plusieurs fichiers ?**
- `Modeles/` contient uniquement les **données** (ce qu'est un livre, un membre, un emprunt).
- `GestionBibliotheque` contient les **règles** (on ne peut pas emprunter un livre déjà emprunté…). Cette classe n'affiche rien, elle renvoie `true`/`false` + un message.
- `Program.cs` s'occupe uniquement de **l'affichage et des saisies**.

Si demain on veut une interface graphique, on garde `Modeles` et `GestionBibliotheque` et on remplace seulement `Program.cs`.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

### Fichier du projet : `Bibliotheque.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>disable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <RootNamespace>Bibliotheque</RootNamespace>
  </PropertyGroup>

</Project>
```

- `OutputType Exe` : on produit un programme exécutable (console).
- `TargetFramework net10.0` : version de .NET installée sur le PC (vérifiée avec `dotnet --list-sdks`).
- `ImplicitUsings disable` : j'écris moi-même les `using` en haut des fichiers, pour bien voir ce qu'on utilise.
- `Nullable enable` : le compilateur prévient quand une variable peut être `null`. C'est pour ça qu'on voit des `?` dans le code (ex. `Livre?`).

---

## 3. Modélisation — Diagramme de classes

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

Version texte (Mermaid, HackMD l'affiche directement) :

```mermaid
classDiagram
    class Program {
        -biblio : GestionBibliotheque
        AfficherMenu()
        LireLigne()
        LireTexte()
        LireEntier()
        ChargerDonneesDeDepart()
    }
    class GestionBibliotheque {
        -_livres : List~Livre~
        -_membres : List~Membre~
        -_emprunts : List~Emprunt~
        -_prochainIdLivre : int
        -_prochainIdMembre : int
        +AjouterLivre(titre, auteur, annee, out message) bool
        +ListerLivres() IReadOnlyList~Livre~
        +TrouverLivre(id) Livre
        +AjouterMembre(nom, prenom, out message) bool
        +ListerMembres() IReadOnlyList~Membre~
        +TrouverMembre(id) Membre
        +Emprunter(idLivre, idMembre, out message) bool
        +Retourner(idLivre, out message) bool
        +ListerEmpruntsEnCours() List~Emprunt~
        +ListerHistorique() IReadOnlyList~Emprunt~
    }
    class Livre {
        +Id : int
        +Titre : string
        +Auteur : string
        +Annee : int
        +EstDisponible : bool
        +ToString() string
    }
    class Membre {
        +Id : int
        +Nom : string
        +Prenom : string
        +ToString() string
    }
    class Emprunt {
        +Livre : Livre
        +Membre : Membre
        +DateEmprunt : DateTime
        +DateRetour : DateTime?
        +EstEnCours : bool
        +Cloturer() void
        +ToString() string
    }
    Program ..> GestionBibliotheque : utilise
    GestionBibliotheque *-- "0..*" Livre : contient
    GestionBibliotheque *-- "0..*" Membre : contient
    GestionBibliotheque *-- "0..*" Emprunt : contient
    Emprunt --> "1" Livre : concerne
    Emprunt --> "1" Membre : par
```

### Explication des relations

- **GestionBibliotheque ◆ Livre / Membre / Emprunt (composition, 0..\*)** : la bibliothèque contient des listes de livres, de membres et d'emprunts (zéro ou plusieurs).
- **Emprunt → Livre (1)** et **Emprunt → Membre (1)** : un emprunt concerne exactement un livre et un membre. C'est la classe `Emprunt` qui fait le lien entre les deux.
- **Program ⇢ GestionBibliotheque** : le programme console utilise la gestion de la bibliothèque, mais ne touche jamais directement aux listes.
- `-` = privé (accessible seulement dans la classe), `+` = public.

### Choix de conception

- Un livre a un booléen `EstDisponible`. C'est la façon la plus simple de savoir s'il est en rayon.
- Un emprunt garde sa `DateRetour`. Quand elle est `null`, l'emprunt est **en cours**. Quand on rend le livre, on remplit la date au lieu de supprimer l'emprunt, ce qui permet de garder un **historique**.
- Les identifiants (`Id`) sont donnés automatiquement par des compteurs (`_prochainIdLivre`, `_prochainIdMembre`). L'utilisateur n'a pas à les inventer, et deux livres ne peuvent pas avoir le même Id.

---

## 4. Implémentation — Les classes modèles

### 4.1 `Modeles/Livre.cs`

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

```csharp
namespace Bibliotheque.Modeles
{
    /// <summary>
    /// Représente un livre de la bibliothèque.
    /// </summary>
    public class Livre
    {
        // Identifiant unique du livre (attribué automatiquement par la bibliothèque)
        public int Id { get; }

        public string Titre { get; }
        public string Auteur { get; }
        public int Annee { get; }

        // true = le livre est en rayon, false = il est emprunté
        public bool EstDisponible { get; set; }

        public Livre(int id, string titre, string auteur, int annee)
        {
            Id = id;
            Titre = titre;
            Auteur = auteur;
            Annee = annee;
            EstDisponible = true; // un nouveau livre est toujours disponible
        }

        // Affichage d'une ligne lisible dans la console
        public override string ToString()
        {
            string etat = EstDisponible ? "Disponible" : "Emprunté";
            return $"[{Id}] {Titre} - {Auteur} ({Annee}) : {etat}";
        }
    }
}
```

**Explication :**
- `{ get; }` sans `set` : l'Id, le titre, l'auteur et l'année ne peuvent plus changer après la création (on les donne une seule fois dans le constructeur).
- `EstDisponible { get; set; }` peut changer, car il passe à `false` à l'emprunt et à `true` au retour.
- Le **constructeur** `Livre(...)` remplit les propriétés et met le livre disponible par défaut.
- `ToString()` est **redéfini** (`override`) pour que `Console.WriteLine(livre)` affiche une ligne propre, par exemple `[1] Le Petit Prince - Antoine de Saint-Exupéry (1943) : Disponible`.
- `condition ? A : B` est un `if` raccourci : si disponible → "Disponible", sinon → "Emprunté".

### 4.2 `Modeles/Membre.cs`

```csharp
namespace Bibliotheque.Modeles
{
    /// <summary>
    /// Représente un membre (adhérent) de la bibliothèque associative.
    /// </summary>
    public class Membre
    {
        // Identifiant unique du membre
        public int Id { get; }

        public string Nom { get; }
        public string Prenom { get; }

        public Membre(int id, string nom, string prenom)
        {
            Id = id;
            Nom = nom;
            Prenom = prenom;
        }

        public override string ToString()
        {
            return $"[{Id}] {Prenom} {Nom}";
        }
    }
}
```

**Explication :** même principe que `Livre` (identifiant + informations en lecture seule + affichage avec `ToString()`).

### 4.3 `Modeles/Emprunt.cs`

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

```csharp
using System;

namespace Bibliotheque.Modeles
{
    /// <summary>
    /// Représente l'emprunt d'un livre par un membre.
    /// Fait le lien entre un Livre et un Membre.
    /// </summary>
    public class Emprunt
    {
        public Livre Livre { get; }
        public Membre Membre { get; }
        public DateTime DateEmprunt { get; }

        // null tant que le livre n'est pas rendu (le "?" autorise la valeur null)
        public DateTime? DateRetour { get; private set; }

        // Un emprunt est "en cours" tant qu'il n'a pas de date de retour
        public bool EstEnCours => DateRetour == null;

        public Emprunt(Livre livre, Membre membre)
        {
            Livre = livre;
            Membre = membre;
            DateEmprunt = DateTime.Now;
            DateRetour = null;
        }

        // Clôture l'emprunt en enregistrant la date du retour
        public void Cloturer()
        {
            DateRetour = DateTime.Now;
        }

        public override string ToString()
        {
            string retour = EstEnCours ? "en cours" : $"rendu le {DateRetour:dd/MM/yyyy HH:mm}";
            return $"{Livre.Titre} -> {Membre.Prenom} {Membre.Nom} (emprunté le {DateEmprunt:dd/MM/yyyy HH:mm}, {retour})";
        }
    }
}
```

**Explication :**
- L'emprunt garde une **référence** vers l'objet `Livre` et l'objet `Membre` (pas juste leurs Id), ce qui permet d'afficher directement le titre et le nom.
- `DateTime.Now` = date et heure actuelles, enregistrées au moment de l'emprunt.
- `DateTime?` : le `?` veut dire que la valeur peut être `null` (pas encore rendu).
- `private set` : seule la classe `Emprunt` peut modifier la date de retour, via la méthode `Cloturer()`.
- `EstEnCours => DateRetour == null` est une propriété **calculée** : elle n'est pas stockée, elle est recalculée à chaque fois.
- `{DateEmprunt:dd/MM/yyyy HH:mm}` formate la date à la française (ex. `30/11/2026 14:55`).

---

## 5. Implémentation — Logique métier et programme console

### 5.1 `GestionBibliotheque.cs` (ajout, emprunt, retour, erreurs)

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*


```csharp
using System.Collections.Generic;
using System.Linq;
using Bibliotheque.Modeles;

namespace Bibliotheque
{
    /// <summary>
    /// Contient toute la logique métier : la liste des livres, des membres
    /// et des emprunts, et les opérations (ajouter, emprunter, retourner).
    /// Cette classe n'affiche rien : elle renvoie true/false + un message,
    /// c'est Program.cs qui s'occupe de l'affichage.
    /// </summary>
    public class GestionBibliotheque
    {
        private readonly List<Livre> _livres = new List<Livre>();
        private readonly List<Membre> _membres = new List<Membre>();
        private readonly List<Emprunt> _emprunts = new List<Emprunt>();

        // Compteurs pour donner un identifiant unique à chaque livre / membre
        private int _prochainIdLivre = 1;
        private int _prochainIdMembre = 1;

        // ---------- LIVRES ----------

        /// <summary>Ajoute un livre. Refuse un titre ou un auteur vide.</summary>
        public bool AjouterLivre(string titre, string auteur, int annee, out string message)
        {
            if (string.IsNullOrWhiteSpace(titre) || string.IsNullOrWhiteSpace(auteur))
            {
                message = "Erreur : le titre et l'auteur sont obligatoires.";
                return false;
            }

            Livre livre = new Livre(_prochainIdLivre, titre.Trim(), auteur.Trim(), annee);
            _livres.Add(livre);
            _prochainIdLivre++;

            message = $"Livre ajouté : {livre}";
            return true;
        }

        /// <summary>Renvoie tous les livres (lecture seule).</summary>
        public IReadOnlyList<Livre> ListerLivres()
        {
            return _livres;
        }

        /// <summary>Cherche un livre par son Id. Renvoie null s'il n'existe pas.</summary>
        public Livre? TrouverLivre(int id)
        {
            return _livres.FirstOrDefault(l => l.Id == id);
        }

        // ---------- MEMBRES ----------

        public bool AjouterMembre(string nom, string prenom, out string message)
        {
            if (string.IsNullOrWhiteSpace(nom) || string.IsNullOrWhiteSpace(prenom))
            {
                message = "Erreur : le nom et le prénom sont obligatoires.";
                return false;
            }

            Membre membre = new Membre(_prochainIdMembre, nom.Trim(), prenom.Trim());
            _membres.Add(membre);
            _prochainIdMembre++;

            message = $"Membre ajouté : {membre}";
            return true;
        }

        public IReadOnlyList<Membre> ListerMembres()
        {
            return _membres;
        }

        public Membre? TrouverMembre(int id)
        {
            return _membres.FirstOrDefault(m => m.Id == id);
        }

        // ---------- EMPRUNTS ----------

        /// <summary>
        /// Un membre emprunte un livre.
        /// Cas d'erreur gérés : livre inexistant, membre inexistant, livre déjà emprunté.
        /// </summary>
        public bool Emprunter(int idLivre, int idMembre, out string message)
        {
            Livre? livre = TrouverLivre(idLivre);
            if (livre == null)
            {
                message = $"Erreur : aucun livre avec l'identifiant {idLivre}.";
                return false;
            }

            Membre? membre = TrouverMembre(idMembre);
            if (membre == null)
            {
                message = $"Erreur : aucun membre avec l'identifiant {idMembre}.";
                return false;
            }

            if (!livre.EstDisponible)
            {
                // On retrouve qui a le livre pour un message plus clair
                Emprunt? enCours = _emprunts.FirstOrDefault(e => e.Livre.Id == idLivre && e.EstEnCours);
                string qui = enCours != null ? $" par {enCours.Membre.Prenom} {enCours.Membre.Nom}" : "";
                message = $"Erreur : « {livre.Titre} » est déjà emprunté{qui}.";
                return false;
            }

            // Tout est OK : on crée l'emprunt et le livre n'est plus disponible
            Emprunt emprunt = new Emprunt(livre, membre);
            _emprunts.Add(emprunt);
            livre.EstDisponible = false;

            message = $"Emprunt enregistré : « {livre.Titre} » pour {membre.Prenom} {membre.Nom}.";
            return true;
        }

        /// <summary>
        /// Retour d'un livre.
        /// Cas d'erreur gérés : livre inexistant, livre qui n'était pas emprunté.
        /// </summary>
        public bool Retourner(int idLivre, out string message)
        {
            Livre? livre = TrouverLivre(idLivre);
            if (livre == null)
            {
                message = $"Erreur : aucun livre avec l'identifiant {idLivre}.";
                return false;
            }

            Emprunt? emprunt = _emprunts.FirstOrDefault(e => e.Livre.Id == idLivre && e.EstEnCours);
            if (emprunt == null)
            {
                message = $"Erreur : « {livre.Titre} » n'est pas emprunté, impossible de le retourner.";
                return false;
            }

            emprunt.Cloturer();
            livre.EstDisponible = true;

            message = $"Retour enregistré : « {livre.Titre} » rendu par {emprunt.Membre.Prenom} {emprunt.Membre.Nom}.";
            return true;
        }

        /// <summary>Renvoie uniquement les emprunts pas encore rendus.</summary>
        public List<Emprunt> ListerEmpruntsEnCours()
        {
            return _emprunts.Where(e => e.EstEnCours).ToList();
        }

        /// <summary>Renvoie tout l'historique des emprunts.</summary>
        public IReadOnlyList<Emprunt> ListerHistorique()
        {
            return _emprunts;
        }
    }
}
```

**Explication :**
- **Les listes** `List<Livre>`, `List<Membre>`, `List<Emprunt>` stockent les données en mémoire. Elles sont `private` : personne ne peut les modifier de l'extérieur sans passer par les méthodes, donc sans passer par les vérifications.
- `readonly` : la liste elle-même ne peut pas être remplacée par une autre (on peut seulement ajouter dedans).
- **`out string message`** : en plus du `true`/`false`, la méthode renvoie un message à afficher. Ça permet de renvoyer deux informations à la fois.
- `string.IsNullOrWhiteSpace(...)` est vrai si le texte est vide ou ne contient que des espaces. Ça empêche d'ajouter un livre sans titre.
- `.Trim()` enlève les espaces au début et à la fin de la saisie.
- `FirstOrDefault(l => l.Id == id)` (LINQ) parcourt la liste et renvoie le premier livre dont l'Id correspond, ou `null` s'il n'y en a pas. C'est l'équivalent d'une boucle `foreach` + `if`.
- `Where(e => e.EstEnCours).ToList()` garde seulement les emprunts pas encore rendus.
- **Ordre des vérifications dans `Emprunter`** (la méthode s'arrête au premier problème) :
  1. Le livre existe-t-il ? Sinon : erreur.
  2. Le membre existe-t-il ? Sinon : erreur.
  3. Le livre est-il disponible ? Sinon : erreur **« déjà emprunté par … »**. C'est le cas d'erreur demandé par la consigne.
  4. Sinon : on crée l'emprunt et le livre passe à « Emprunté ».
- **`Retourner`** cherche l'emprunt **en cours** du livre. S'il n'y en a pas, le livre n'était pas emprunté : erreur. Sinon on clôture l'emprunt et le livre redevient disponible.

### 5.2 `Program.cs` (menu console et saisies)

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*


```csharp
using System;
using Bibliotheque;
using Bibliotheque.Modeles;

// ============================================================
//  Projet 1 - Application de gestion d'une bibliothèque (console)
//  E1A - Algorithmique orientée C#
// ============================================================

GestionBibliotheque biblio = new GestionBibliotheque();

// Quelques données de départ pour pouvoir tester tout de suite
ChargerDonneesDeDepart(biblio);

bool continuer = true;
while (continuer)
{
    AfficherMenu();
    string? choix = LireLigne();

    // ReadLine renvoie null si l'entrée est terminée (fin d'un fichier de test)
    if (choix == null)
    {
        break;
    }

    Console.WriteLine();
    switch (choix.Trim())
    {
        case "1": ListerLivres(biblio); break;
        case "2": AjouterLivre(biblio); break;
        case "3": ListerMembres(biblio); break;
        case "4": AjouterMembre(biblio); break;
        case "5": EmprunterLivre(biblio); break;
        case "6": RetournerLivre(biblio); break;
        case "7": ListerEmpruntsEnCours(biblio); break;
        case "8": ListerHistorique(biblio); break;
        case "0":
            continuer = false;
            Console.WriteLine("Au revoir !");
            break;
        default:
            Console.WriteLine("Choix invalide, tape un nombre entre 0 et 8.");
            break;
    }
    Console.WriteLine();
}

// ------------------------------------------------------------
//  Fonctions d'affichage / de saisie
// ------------------------------------------------------------

static void AfficherMenu()
{
    // Menu compact sur 2 lignes pour garder la console lisible
    Console.WriteLine("===== BIBLIOTHÈQUE =====  1.Lister livres  2.Ajouter livre  3.Lister membres  4.Ajouter membre");
    Console.WriteLine("                          5.Emprunter  6.Retourner  7.Emprunts en cours  8.Historique  0.Quitter");
    Console.Write("Ton choix : ");
}

// Lit une ligne au clavier.
// - Enlève le caractère invisible BOM (\uFEFF) que certains fichiers/terminaux ajoutent.
// - Si l'entrée vient d'un fichier de test (redirection "<"), on réaffiche ce qui a été
//   lu pour que la sortie ressemble à une vraie saisie au clavier.
static string? LireLigne()
{
    string? ligne = Console.ReadLine();
    if (ligne == null)
    {
        return null;
    }
    ligne = ligne.Replace("\uFEFF", "");
    if (Console.IsInputRedirected)
    {
        Console.WriteLine(ligne);
    }
    return ligne;
}

// Lit un texte au clavier (renvoie "" si rien n'est saisi)
static string LireTexte(string question)
{
    Console.Write(question);
    return LireLigne() ?? "";
}

// Redemande tant que la saisie n'est pas un nombre entier valide
static int LireEntier(string question)
{
    while (true)
    {
        Console.Write(question);
        string? saisie = LireLigne();
        if (saisie == null)
        {
            return -1; // fin de l'entrée : valeur impossible
        }
        if (int.TryParse(saisie, out int nombre))
        {
            return nombre;
        }
        Console.WriteLine("Erreur : merci de saisir un nombre entier.");
    }
}

static void ListerLivres(GestionBibliotheque biblio)
{
    Console.WriteLine("--- Liste des livres ---");
    if (biblio.ListerLivres().Count == 0)
    {
        Console.WriteLine("Aucun livre.");
        return;
    }
    foreach (Livre livre in biblio.ListerLivres())
    {
        Console.WriteLine(livre);
    }
}

static void AjouterLivre(GestionBibliotheque biblio)
{
    string titre = LireTexte("Titre : ");
    string auteur = LireTexte("Auteur : ");
    int annee = LireEntier("Année : ");

    biblio.AjouterLivre(titre, auteur, annee, out string message);
    Console.WriteLine(message);
}

static void ListerMembres(GestionBibliotheque biblio)
{
    Console.WriteLine("--- Liste des membres ---");
    if (biblio.ListerMembres().Count == 0)
    {
        Console.WriteLine("Aucun membre.");
        return;
    }
    foreach (Membre membre in biblio.ListerMembres())
    {
        Console.WriteLine(membre);
    }
}

static void AjouterMembre(GestionBibliotheque biblio)
{
    string nom = LireTexte("Nom : ");
    string prenom = LireTexte("Prénom : ");

    biblio.AjouterMembre(nom, prenom, out string message);
    Console.WriteLine(message);
}

static void EmprunterLivre(GestionBibliotheque biblio)
{
    int idLivre = LireEntier("Id du livre : ");
    int idMembre = LireEntier("Id du membre : ");

    biblio.Emprunter(idLivre, idMembre, out string message);
    Console.WriteLine(message);
}

static void RetournerLivre(GestionBibliotheque biblio)
{
    int idLivre = LireEntier("Id du livre à retourner : ");

    biblio.Retourner(idLivre, out string message);
    Console.WriteLine(message);
}

static void ListerEmpruntsEnCours(GestionBibliotheque biblio)
{
    Console.WriteLine("--- Emprunts en cours ---");
    var enCours = biblio.ListerEmpruntsEnCours();
    if (enCours.Count == 0)
    {
        Console.WriteLine("Aucun emprunt en cours.");
        return;
    }
    foreach (Emprunt emprunt in enCours)
    {
        Console.WriteLine(emprunt);
    }
}

static void ListerHistorique(GestionBibliotheque biblio)
{
    Console.WriteLine("--- Historique des emprunts ---");
    if (biblio.ListerHistorique().Count == 0)
    {
        Console.WriteLine("Aucun emprunt pour l'instant.");
        return;
    }
    foreach (Emprunt emprunt in biblio.ListerHistorique())
    {
        Console.WriteLine(emprunt);
    }
}

static void ChargerDonneesDeDepart(GestionBibliotheque biblio)
{
    biblio.AjouterLivre("Le Petit Prince", "Antoine de Saint-Exupéry", 1943, out _);
    biblio.AjouterLivre("L'Étranger", "Albert Camus", 1942, out _);
    biblio.AjouterLivre("Les Misérables", "Victor Hugo", 1862, out _);

    biblio.AjouterMembre("Dupont", "Marie", out _);
    biblio.AjouterMembre("Martin", "Lucas", out _);
}
```

**Explication :**
- **Instructions de haut niveau** : pas de `class Program` ni de `static void Main`. Depuis C# 9, le code écrit directement en haut du fichier est le point d'entrée du programme.
- **Boucle `while (continuer)`** : le menu s'affiche en boucle jusqu'à ce que l'utilisateur tape `0`.
- **`switch`** : selon le choix tapé, on appelle la bonne fonction. `default` gère tous les autres cas (lettres, nombre hors menu) : « Choix invalide ».
- **`LireEntier`** utilise `int.TryParse`. Si on tape des lettres, le programme **ne plante pas** : il affiche une erreur et redemande. Avec `int.Parse`, le programme aurait planté (exception).
- **`??`** (`LireLigne() ?? ""`) : si la valeur est `null`, on prend `""` à la place.
- **`out _`** : on ignore le message (inutile pour le chargement des données de départ).
- **`ChargerDonneesDeDepart`** ajoute 3 livres et 2 membres au démarrage, pour pouvoir tester sans tout ressaisir.
- **`LireLigne`** : quand on lance les tests avec un fichier (`Bibliotheque.exe < tests\T03.txt`), on ne voit pas ce qui est « tapé ». La fonction réaffiche donc la saisie. Elle enlève aussi un caractère invisible (BOM) que PowerShell ajoutait au début du fichier et qui faisait échouer le premier choix.

---

## 6. Tests

### 6.1 Compilation

Dans le dossier du projet :

```bash
dotnet build
```

Résultat : **Générer a réussi**, 0 avertissement, 0 erreur.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

### 6.2 Méthode de test

Chaque scénario est un fichier texte dans `tests/` qui contient les saisies, une par ligne, comme si on les tapait au clavier. On l'envoie au programme avec une **redirection** `<` :

```bat
bin\Debug\net10.0\Bibliotheque.exe < tests\T03_emprunt_ok.txt
```

Le script `lancer-tests.bat` compile le projet, lance les 9 scénarios et enregistre chaque sortie dans `resultats/` :

```bat
@echo off
REM Double-clique ce fichier : il compile le projet et lance tous les tests
REM Les sorties sont enregistrees dans le dossier resultats
chcp 65001 > nul
cd /d "%~dp0"
if not exist resultats mkdir resultats
dotnet build -nologo -v q > resultats\_build.txt 2>&1
for %%f in (tests\*.txt) do (
  bin\Debug\net10.0\Bibliotheque.exe < "%%f" > "resultats\%%~nf_resultat.txt"
  echo OK : %%~nxf
)
echo Termine. Resultats dans le dossier resultats
timeout /t 3 > nul
```

- `chcp 65001` : passe la console en UTF-8 pour bien afficher les accents.
- `cd /d "%~dp0"` : se place dans le dossier du script, peu importe d'où on le lance.
- `for %%f in (tests\*.txt)` : boucle sur chaque fichier de test.
- `%%~nf` : nom du fichier sans l'extension (pour nommer le résultat).

**Données de départ :** livres [1] Le Petit Prince, [2] L'Étranger, [3] Les Misérables ; membres [1] Marie Dupont, [2] Lucas Martin.

### 6.3 Jeu de tests manuels

| N° | Objectif | Saisies | Résultat attendu | Résultat obtenu | Statut |
|---|---|---|---|---|---|
| T01 | Ajouter un livre puis lister | `2` → « Le Seigneur des Anneaux », « J.R.R. Tolkien », `1954` → `1` | Livre ajouté avec l'Id 4, visible dans la liste | `[4] Le Seigneur des Anneaux … : Disponible` | ✅ |
| T02 | Ajout avec titre vide | `2` → titre vide, « Victor Hugo », `1831` → `1` | Erreur, le livre n'est pas ajouté | « Erreur : le titre et l'auteur sont obligatoires. » La liste reste à 3 livres | ✅ |
| T03 | Emprunt d'un livre disponible | `5` → livre `1`, membre `1` → `1` → `7` | Emprunt enregistré, livre « Emprunté », emprunt en cours | « Emprunt enregistré : « Le Petit Prince » pour Marie Dupont. » | ✅ |
| T04 | Emprunt d'un livre déjà emprunté | `5` → `1`, `1` puis `5` → `1`, `2` | Le 2e emprunt est refusé | « Erreur : « Le Petit Prince » est déjà emprunté par Marie Dupont. » | ✅ |
| T05 | Retour d'un livre emprunté | `5` → `2`, `2` → `6` → `2` → `1` → `7` | Retour OK, livre de nouveau disponible, plus d'emprunt en cours | « Retour enregistré … rendu par Lucas Martin. » + « Aucun emprunt en cours. » | ✅ |
| T06 | Retour d'un livre non emprunté | `6` → `3` | Erreur | « Erreur : « Les Misérables » n'est pas emprunté, impossible de le retourner. » | ✅ |
| T07 | Livre ou membre inexistant | `5` → `99`, `1` / `5` → `1`, `99` / `6` → `99` | 3 erreurs « aucun … avec l'identifiant 99 » | Les 3 erreurs s'affichent | ✅ |
| T08 | Saisies invalides | `abc` / `9` / `5` → `xyz` puis `1`, `1` | Pas de plantage : messages d'erreur, puis l'emprunt fonctionne | « Choix invalide… » ×2, « merci de saisir un nombre entier », puis emprunt OK | ✅ |
| T09 | Scénario complet | Ajout du membre Léa Martin → liste membres → emprunt livre 3 → retour → réemprunt par Marie → historique | Historique avec 1 emprunt rendu et 1 en cours | Historique correct (rendu / en cours) | ✅ |

**Bilan : 9 tests sur 9 réussis.** Les cas d'erreur demandés (livre indisponible / déjà emprunté) sont bien gérés, et les erreurs de saisie ne font pas planter le programme.

### 6.4 Captures des tests

**T01 — Ajout d'un livre puis liste**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T02 — Titre vide (erreur)**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T03 — Emprunt d'un livre disponible**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T04 — Livre déjà emprunté (erreur)**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T05 — Retour d'un livre emprunté** (2 captures)
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*


**T06 — Retour d'un livre non emprunté (erreur)**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T07 — Identifiants inexistants (erreur)**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T08 — Saisies invalides**
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*

**T09 — Scénario complet** (2 captures)
📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw)*


---

## 7. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|---|---|---|
| Le premier choix d'un test était lu comme « invalide » | En passant le fichier au programme, PowerShell ajoutait un caractère invisible (BOM) au début de la 1re ligne | Les tests passent par `cmd` et `<`, et `LireLigne()` supprime ce caractère par sécurité |
| On ne voyait pas les saisies dans la sortie des tests | Avec `<`, rien n'est tapé au clavier, donc rien ne s'affiche | `LireLigne()` réaffiche la saisie quand `Console.IsInputRedirected` est vrai |
| Le programme pourrait planter si on tape des lettres à la place d'un nombre | `int.Parse` lance une exception | Utilisation de `int.TryParse` dans une boucle qui redemande |
| Le menu complet (10 lignes) répété à chaque action rendait la console illisible | Trop de lignes | Menu compact sur 2 lignes |

---

## 8. Améliorations possibles

- **Sauvegarder les données** dans un fichier (JSON ou CSV). Aujourd'hui tout est perdu à la fermeture du programme.
- **Limiter le nombre d'emprunts** par membre (par exemple 3 livres maximum).
- **Date de retour prévue** et liste des livres en retard.
- **Recherche** d'un livre par titre ou par auteur.
- **Supprimer** un livre ou un membre (en vérifiant qu'il n'a pas d'emprunt en cours).
- **Tests unitaires automatiques** avec xUnit, en plus des tests manuels.

---

## 9. Conclusion

L'application répond à la consigne :
- **Modélisation** : trois classes métier (`Livre`, `Membre`, `Emprunt`), une classe de gestion et un diagramme de classes.
- **Ajout et liste des livres**, plus la gestion des membres.
- **Emprunt et retour**, avec historique.
- **Gestion des erreurs** : livre déjà emprunté, livre non emprunté, identifiant inexistant, champ vide, saisie non numérique.
- **9 scénarios de test** documentés, tous réussis.

Ce projet m'a permis de séparer les **données** (modèles), les **règles** (gestion) et l'**affichage** (console), et de vérifier chaque cas d'erreur avec un jeu de tests.


---

*Documentation rédigée par Deaa Rrudhani — Geneva Institute of Technology, classe E1A.* · 📸 [Version illustrée](https://hackmd.io/Y1fV8B1eRzepCpLVuwPqUw) · ↩️ [Sommaire du dépôt](./README.md)
