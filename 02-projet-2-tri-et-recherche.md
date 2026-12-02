# Projet 2 — Algorithme de tri et de recherche appliqué à un jeu de données

> 📸 **Version illustrée :** toutes les captures d'écran de ce TP sont visibles sur [HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ).

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A
**Auteur :** Rrudhani Deaa
**Date :** décembre 2026

---


---

## 1. Contexte et objectifs

Une entreprise veut trier et rechercher efficacement dans une liste de plusieurs centaines de clients.

**Objectifs du projet :**
- Implémenter un algorithme de tri **à la main**, sans méthode native : le **tri à bulles**.
- Implémenter des recherches manuelles : la **recherche linéaire** et la **recherche dichotomique**.
- Comparer les performances avec les méthodes natives de C# : `Array.Sort` et `List.Find`.
- Documenter et analyser les résultats.

**Choix réalisés :**
- Les clients sont **générés automatiquement** (données fictives).
- Le tri et les recherches se font **par Id** (nombre entier unique).
- Les tests sont faits sur **100, 1 000, 5 000 et 10 000 clients**.

---

## 2. Environnement de travail

- **Éditeur :** Visual Studio Code (extension C# Dev Kit)
- **Langage :** C#
- **Framework :** .NET (SDK installé sur le PC)
- **Type de projet :** application console
- **Emplacement :** `Documents\Projet2-TriRecherche`

---

## 3. Création du projet

Dans un terminal PowerShell :

```
cd Documents
dotnet new console -n Projet2-TriRecherche
cd Projet2-TriRecherche
code .
```

**Explication :**
- `dotnet new console` crée un projet console C# avec un fichier `Program.cs` et un fichier `.csproj` qui décrit le projet.
- `-n Projet2-TriRecherche` donne le nom du projet et du dossier.
- `code .` ouvre le dossier dans VS Code.

Le terminal confirme la création du projet avec les messages « Le modèle « Application console » a bien été créé » et « Restauration réussie ».

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


---

## 4. Structure du projet

Tous les fichiers `.cs` sont placés à la **racine du projet**, au même niveau que `Program.cs` :

```
Projet2-TriRecherche\
├── bin\                         (généré automatiquement)
├── obj\                         (généré automatiquement)
├── Projet2-TriRecherche.csproj
├── Program.cs                   → programme principal (tests + mesures)
├── Client.cs                    → classe Client
├── GenerateurClients.cs         → génération du jeu de données
└── Algorithmes.cs               → tri et recherches manuels
```

Tous les fichiers `.cs` du dossier font automatiquement partie du projet. `Program.cs` peut donc utiliser les classes des autres fichiers sans les « importer ».

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


---

## 5. La classe Client

**Fichier :** `Client.cs`

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


```csharp
// Représente un client de l'entreprise
public class Client
{
    public int Id { get; set; }
    public string Nom { get; set; } = "";
    public string Ville { get; set; } = "";
    public int Age { get; set; }

    // Pour afficher un client proprement avec Console.WriteLine
    public override string ToString()
    {
        return $"#{Id} - {Nom} ({Ville}, {Age} ans)";
    }
}
```

**Explication :**
- La classe `Client` sert de modèle : chaque client a un **Id**, un **Nom**, une **Ville** et un **Âge**.
- `{ get; set; }` : ce sont des propriétés, qu'on peut lire et modifier.
- `= ""` donne une valeur par défaut aux textes. Ça évite un avertissement de C#, qui signale qu'un texte pourrait rester `null`.
- `ToString()` est redéfinie avec `override` : quand on fait `Console.WriteLine(client)`, C# affiche par exemple `#7 - Lefebvre (Thonon, 42 ans)` au lieu du simple nom de la classe.

---

## 6. Génération du jeu de données (consigne 1)

**Fichier :** `GenerateurClients.cs`

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


```csharp
// Génère une liste de clients fictifs, mélangés au hasard
public static class GenerateurClients
{
    static string[] noms = { "Martin", "Bernard", "Dubois", "Thomas", "Robert",
                             "Richard", "Petit", "Durand", "Leroy", "Moreau",
                             "Simon", "Laurent", "Lefebvre", "Michel", "Garcia" };

    static string[] villes = { "Genève", "Annemasse", "Lausanne", "Thonon", "Annecy", "Lyon" };

    public static Client[] Generer(int nombre)
    {
        // Graine fixe (42) : on obtient les mêmes données à chaque lancement
        Random rnd = new Random(42);
        Client[] clients = new Client[nombre];

        // 1) Création des clients avec des Id de 1 à nombre
        for (int i = 0; i < nombre; i++)
        {
            clients[i] = new Client
            {
                Id = i + 1,
                Nom = noms[rnd.Next(noms.Length)],
                Ville = villes[rnd.Next(villes.Length)],
                Age = rnd.Next(18, 80)
            };
        }

        // 2) Mélange du tableau (algorithme de Fisher-Yates)
        for (int i = nombre - 1; i > 0; i--)
        {
            int j = rnd.Next(i + 1);     // position au hasard entre 0 et i
            Client temp = clients[i];    // on échange les cases i et j
            clients[i] = clients[j];
            clients[j] = temp;
        }

        return clients;
    }
}
```

**Explication :**
- La classe est `static` : on appelle directement `GenerateurClients.Generer(100)`, sans créer d'objet.
- Les noms et les villes sont tirés au hasard dans deux tableaux, et l'âge est tiré entre 18 et 79 ans.
- `new Random(42)` : la **graine fixe** rend le hasard reproductible. Les données sont identiques à chaque lancement, donc toutes les méthodes sont comparées sur les mêmes données.
- Les Id sont d'abord créés dans l'ordre (1, 2, 3…), puis le tableau est **mélangé** avec l'algorithme de **Fisher-Yates**. Chaque Id est ainsi unique, mais les clients sont dans le désordre : il y a quelque chose à trier.
- Fisher-Yates parcourt le tableau de la fin vers le début et échange chaque case avec une case choisie au hasard avant elle.

---

## 7. Les algorithmes manuels (consignes 2 et 3)

**Fichier :** `Algorithmes.cs`

```csharp
// Nos algorithmes faits "à la main", sans méthode native
public static class Algorithmes
{
    // TRI À BULLES : trie le tableau par Id croissant
    public static void TriABulles(Client[] tab)
    {
        int n = tab.Length;

        for (int i = 0; i < n - 1; i++)
        {
            bool echange = false;

            // À chaque passage, le plus grand Id "remonte" à la fin
            for (int j = 0; j < n - 1 - i; j++)
            {
                if (tab[j].Id > tab[j + 1].Id)
                {
                    // Échange des deux voisins
                    Client temp = tab[j];
                    tab[j] = tab[j + 1];
                    tab[j + 1] = temp;
                    echange = true;
                }
            }

            // Si aucun échange : le tableau est déjà trié, on s'arrête
            if (!echange) break;
        }
    }

    // RECHERCHE LINÉAIRE : regarde les cases une par une
    public static Client? RechercheLineaire(Client[] tab, int idCherche)
    {
        for (int i = 0; i < tab.Length; i++)
        {
            if (tab[i].Id == idCherche)
                return tab[i];
        }
        return null; // pas trouvé
    }

    // RECHERCHE DICHOTOMIQUE : le tableau DOIT être trié par Id
    public static Client? RechercheDichotomique(Client[] tab, int idCherche)
    {
        int gauche = 0;
        int droite = tab.Length - 1;

        while (gauche <= droite)
        {
            int milieu = (gauche + droite) / 2;

            if (tab[milieu].Id == idCherche)
                return tab[milieu];              // trouvé
            else if (tab[milieu].Id < idCherche)
                gauche = milieu + 1;             // on garde la moitié droite
            else
                droite = milieu - 1;             // on garde la moitié gauche
        }
        return null; // pas trouvé
    }

    // Vérifie que le tableau est bien trié (pour prouver que notre tri marche)
    public static bool EstTrie(Client[] tab)
    {
        for (int i = 0; i < tab.Length - 1; i++)
        {
            if (tab[i].Id > tab[i + 1].Id)
                return false;
        }
        return true;
    }
}
```

### 7.1 Tri à bulles

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*

**Principe :**
- On compare chaque case avec sa **voisine de droite**. Si elles sont dans le mauvais ordre, on les échange.
- Après chaque passage complet, le plus grand Id restant se retrouve à la fin du tableau. Il « remonte » comme une bulle, d'où le nom.
- `n - 1 - i` : les `i` dernières cases sont déjà à leur place, on ne les revérifie pas.
- La variable `temp` sert à échanger deux cases sans perdre de valeur.
- **Optimisation :** la variable `echange` permet d'arrêter le tri dès qu'un passage ne fait plus aucun échange, puisque le tableau est alors trié.

**Complexité : O(n²).** Deux boucles imbriquées, soit environ n²/2 comparaisons dans le pire des cas.

### 7.2 Recherche linéaire

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*

**Principe :**
- On parcourt le tableau case par case, du début à la fin, jusqu'à trouver l'Id cherché.
- Elle fonctionne **même si le tableau n'est pas trié**.
- Le type de retour `Client?` signifie que la méthode peut renvoyer `null`, quand le client n'est pas trouvé.

**Complexité : O(n).** Dans le pire des cas, on regarde les n cases.

### 7.3 Recherche dichotomique

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*

**Principe :**
- C'est le principe du dictionnaire : on regarde le **milieu** de la zone de recherche.
  - Si c'est le bon Id, on a trouvé.
  - Si l'Id du milieu est plus petit que celui cherché, on continue dans la **moitié droite**.
  - Sinon, on continue dans la **moitié gauche**.
- La zone de recherche est divisée par deux à chaque tour.
- ⚠️ Elle ne fonctionne **que sur un tableau trié**.

**Complexité : O(log n).** Pour 10 000 clients, il faut au maximum 14 comparaisons (2¹⁴ = 16 384).

### 7.4 Vérification du tri

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*

La méthode `EstTrie` vérifie que chaque Id est plus petit que le suivant. Elle renvoie `True` si le tableau est bien trié. Elle prouve que le tri à bulles donne un résultat **correct**, pas seulement rapide.

---

## 8. Le programme principal

**Fichier :** `Program.cs`

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


```csharp
using System.Diagnostics;

// ===== PARTIE 1 : test sur un petit jeu de données =====
Console.WriteLine("=== Test sur 10 clients ===");
Client[] petit = GenerateurClients.Generer(10);

Console.WriteLine("\nAvant le tri :");
foreach (Client c in petit) Console.WriteLine(c);

Algorithmes.TriABulles(petit);

Console.WriteLine("\nAprès le tri à bulles :");
foreach (Client c in petit) Console.WriteLine(c);
Console.WriteLine($"Tableau trié ? {Algorithmes.EstTrie(petit)}");

Console.WriteLine("\nRecherche linéaire de l'Id 7 : " + Algorithmes.RechercheLineaire(petit, 7));
Console.WriteLine("Recherche dichotomique de l'Id 7 : " + Algorithmes.RechercheDichotomique(petit, 7));
Console.WriteLine("Recherche de l'Id 99 (inexistant) : " + (Algorithmes.RechercheDichotomique(petit, 99)?.ToString() ?? "non trouvé"));

// ===== PARTIE 2 : comparaison des performances =====

// Échauffement : la 1re exécution d'une méthode est plus lente (compilation JIT)
Client[] chauffe = GenerateurClients.Generer(50);
Algorithmes.TriABulles((Client[])chauffe.Clone());
Array.Sort((Client[])chauffe.Clone(), (a, b) => a.Id.CompareTo(b.Id));

int[] tailles = { 100, 1000, 5000, 10000 };
int nbRecherches = 1000;

Console.WriteLine("\n=== Comparaison des performances (temps en ms) ===");
Console.WriteLine($"{"Taille",7} | {"Bulles",10} | {"Array.Sort",10} | {"Linéaire",10} | {"List.Find",10} | {"Dichotomie",10}");
Console.WriteLine(new string('-', 75));

foreach (int n in tailles)
{
    Client[] original = GenerateurClients.Generer(n);
    Stopwatch sw = new Stopwatch();

    // --- Tri à bulles (notre version) ---
    Client[] copieBulles = (Client[])original.Clone();
    sw.Restart();
    Algorithmes.TriABulles(copieBulles);
    sw.Stop();
    double tBulles = sw.Elapsed.TotalMilliseconds;

    // --- Array.Sort (version native) ---
    Client[] copieNative = (Client[])original.Clone();
    sw.Restart();
    Array.Sort(copieNative, (a, b) => a.Id.CompareTo(b.Id));
    sw.Stop();
    double tSort = sw.Elapsed.TotalMilliseconds;

    // Les Id à chercher (les mêmes pour les 3 recherches)
    Random rnd = new Random(1);
    int[] cibles = new int[nbRecherches];
    for (int k = 0; k < nbRecherches; k++)
        cibles[k] = rnd.Next(1, n + 1);

    // --- Recherche linéaire (notre version, sur le tableau NON trié) ---
    sw.Restart();
    foreach (int id in cibles) Algorithmes.RechercheLineaire(original, id);
    sw.Stop();
    double tLineaire = sw.Elapsed.TotalMilliseconds;

    // --- List.Find (version native) ---
    List<Client> liste = new List<Client>(original);
    sw.Restart();
    foreach (int id in cibles) liste.Find(c => c.Id == id);
    sw.Stop();
    double tFind = sw.Elapsed.TotalMilliseconds;

    // --- Recherche dichotomique (notre version, sur le tableau TRIÉ) ---
    sw.Restart();
    foreach (int id in cibles) Algorithmes.RechercheDichotomique(copieBulles, id);
    sw.Stop();
    double tDicho = sw.Elapsed.TotalMilliseconds;

    Console.WriteLine($"{n,7} | {tBulles,10:F3} | {tSort,10:F3} | {tLineaire,10:F3} | {tFind,10:F3} | {tDicho,10:F3}");
    Console.WriteLine($"        tri à bulles correct ? {Algorithmes.EstTrie(copieBulles)}");
}

Console.WriteLine($"\n(Temps des recherches = total pour {nbRecherches} recherches)");
```

**Explication de la partie 1 (test) :**
- On génère 10 clients et on les affiche avant et après le tri, pour vérifier à l'œil que le tri fonctionne.
- `EstTrie` confirme que le tableau est trié.
- On teste les deux recherches sur un Id qui existe (7) et sur un Id qui n'existe pas (99), pour vérifier le **cas d'erreur**.
- `?.ToString() ?? "non trouvé"` : si le résultat est `null`, on affiche « non trouvé ».

**Explication de la partie 2 (mesures) :**
- `using System.Diagnostics;` donne accès à `Stopwatch`, un chronomètre précis.
  - `sw.Restart()` remet le chrono à zéro et le lance.
  - `sw.Stop()` l'arrête.
  - `sw.Elapsed.TotalMilliseconds` donne le temps écoulé en millisecondes.
- **Échauffement :** la première exécution d'une méthode en C# est plus lente, parce qu'elle est compilée à ce moment-là (compilation **JIT**). On exécute donc chaque tri une fois sur 50 clients avant de mesurer.
- `(Client[])original.Clone()` : chaque tri travaille sur une **copie** du tableau d'origine. Sinon, le deuxième tri recevrait un tableau déjà trié et la comparaison serait faussée.
- `(a, b) => a.Id.CompareTo(b.Id)` est une **lambda** qui indique à `Array.Sort` de comparer les clients selon leur Id.
- `c => c.Id == id` est une lambda qui indique à `List.Find` quel client chercher.
- **1 000 recherches** par méthode : une seule recherche est trop rapide pour être mesurée de façon fiable, donc on mesure le total. Les 1 000 Id cherchés sont les mêmes pour les trois méthodes (graine `Random(1)`).
- La recherche linéaire et `List.Find` travaillent sur le tableau **non trié**. La dichotomie travaille sur le tableau **trié** par le tri à bulles, puisqu'elle en a besoin.
- `{n,7}` aligne le texte sur 7 caractères, et `:F3` affiche 3 chiffres après la virgule.

---

## 9. Test fonctionnel sur 10 clients

Commande lancée dans le terminal de VS Code :

```
dotnet run
```

**Résultats observés :**
- Avant le tri, les Id sont dans le désordre : 9, 6, 10, 4, 3, 8, 1, 2, 5, 7.
- Après le tri à bulles, ils sont rangés de 1 à 10.
- `Tableau trié ? True` : le tri est correct.
- Recherche linéaire et recherche dichotomique de l'Id 7 : les deux trouvent `#7 - Lefebvre (Thonon, 42 ans)`.
- Recherche de l'Id 99 : « non trouvé ». Le cas d'erreur est bien géré.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


---

## 10. Comparaison des performances (consigne 4)

### 10.1 Méthode de mesure

- Programme lancé en mode **Release** (version optimisée, plus représentative) :

```
dotnet run -c Release
```

- Tailles testées : 100, 1 000, 5 000 et 10 000 clients.
- Tris : temps pour trier **une fois** le tableau.
- Recherches : temps **total pour 1 000 recherches**.
- Pour chaque taille, le programme vérifie aussi que le tri à bulles est correct (`True` à chaque fois).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


### 10.2 Tableau comparatif

| Taille | Tri à bulles (ms) | Array.Sort (ms) | Recherche linéaire (ms) | List.Find (ms) | Dichotomique (ms) |
|---|---|---|---|---|---|
| 100 | 0,124 | 0,161 | 0,842 | 0,832 | 0,170 |
| 1 000 | 2,934 | 0,192 | 7,043 | 3,813 | 0,200 |
| 5 000 | 71,938 | 1,210 | 12,168 | 17,108 | 0,335 |
| 10 000 | 278,590 | 2,615 | 10,508 | 17,124 | 0,599 |

*Temps des recherches = total pour 1 000 recherches.*

---

## 11. Analyse des complexités observées (consigne 5)

### Tri à bulles : O(n²)

- De 1 000 à 10 000 clients (taille ×10), le temps passe de 2,934 ms à 278,590 ms, soit **×95**. La théorie prévoit ×100 (10²).
- De 5 000 à 10 000 clients (taille ×2), le temps est multiplié par **3,9**. La théorie prévoit ×4 (2²).
- ✅ Les mesures confirment une complexité **quadratique** : le tri à bulles devient très lent dès que la liste grandit.

### Array.Sort : O(n log n)

- `Array.Sort` utilise l'**introsort**, un algorithme qui combine le tri rapide, le tri par tas et le tri par insertion.
- De 1 000 à 10 000 clients (×10), le temps est multiplié par **13,6**. C'est un peu plus que ×10, ce qui correspond à une complexité n log n (environ ×13 attendu).
- Sur 10 000 clients, `Array.Sort` est **environ 107 fois plus rapide** que le tri à bulles (2,6 ms contre 278,6 ms).
- **Cas particulier :** à 100 clients, le tri à bulles est légèrement plus rapide (0,124 contre 0,161 ms). Sur une très petite liste, le coût fixe de `Array.Sort` (l'appel de la lambda à chaque comparaison) pèse plus que l'efficacité de l'algorithme.

### Recherche linéaire et List.Find : O(n)

- Les deux méthodes parcourent la liste case par case : elles ont la même complexité.
- Le temps augmente bien avec la taille entre 100 et 5 000 clients (0,8 → 7 → 12 ms).
- `List.Find` est plus lent que notre recherche manuelle à 5 000 et 10 000 clients, à cause de la lambda appelée pour chaque case.
- **Anomalie observée :** à 10 000 clients, la recherche linéaire est légèrement plus rapide qu'à 5 000 (10,5 contre 12,2 ms), et `List.Find` stagne (17,1 ms dans les deux cas). On attendait un temps environ deux fois plus long.
  - Cela s'explique par la **compilation par niveaux** de .NET (*tiered compilation*) : une méthode appelée très souvent est automatiquement recompilée en version plus optimisée **pendant** l'exécution. Les dernières mesures ont donc profité d'un code plus rapide que les premières.
  - Les mesures de quelques millisecondes sont aussi sensibles à l'activité du PC au même moment.
  - La tendance générale reste croissante, ce qui correspond à une complexité O(n).

### Recherche dichotomique : O(log n)

- Quand la taille est multipliée par 100 (de 100 à 10 000 clients), le temps passe seulement de 0,170 à 0,599 ms.
- À 10 000 clients, elle est **environ 18 fois plus rapide** que la recherche linéaire et **environ 29 fois plus rapide** que `List.Find`.
- ✅ Le temps reste presque constant, ce qui confirme une complexité **logarithmique**.
- **Contrepartie :** il faut que la liste soit triée avant. Pour une seule recherche, trier puis chercher coûte plus cher qu'une recherche linéaire. La dichotomie devient rentable quand on fait **beaucoup de recherches** sur la même liste.

### Récapitulatif

| Algorithme | Type | Complexité | Si la taille ×10 |
|---|---|---|---|
| Tri à bulles | Manuel | O(n²) | temps ×100 |
| Array.Sort | Natif | O(n log n) | temps ×13 environ |
| Recherche linéaire | Manuel | O(n) | temps ×10 |
| List.Find | Natif | O(n) | temps ×10 |
| Recherche dichotomique | Manuel | O(log n) | temps presque identique |

---

## 12. Problèmes rencontrés et solutions

### Erreur CS0117 : méthode EstTrie introuvable

Au premier lancement, la compilation a échoué avec ce message :

```
Program.cs(14,49): error CS0117: 'Algorithmes' ne contient pas de définition pour 'EstTrie'
La build a échoué. Corrigez les erreurs de la build et réexécutez-la.
```

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


**Cause :** `Program.cs` appelait la méthode `Algorithmes.EstTrie`, mais cette méthode n'était pas présente dans le fichier `Algorithmes.cs` au moment de la compilation.

**Solution :** j'ai remplacé le contenu de `Algorithmes.cs` par la version complète contenant les 4 méthodes (`TriABulles`, `RechercheLineaire`, `RechercheDichotomique`, `EstTrie`), puis enregistré le fichier (Ctrl + S) avant de relancer `dotnet run`. La compilation a ensuite réussi.

**Ce que j'en retiens :**
- Le message d'erreur indique le fichier, la ligne et la colonne (`Program.cs(14,49)`), ce qui aide à trouver le problème.
- Il faut toujours **enregistrer** ses fichiers avant de lancer `dotnet run`.
- C# fait la différence entre majuscules et minuscules dans les noms de méthodes.

### Tableau des performances absent

Après avoir corrigé l'erreur, le lancement en mode Release (`dotnet run -c Release`) n'affichait que le test sur 10 clients : le tableau des performances n'apparaissait pas.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


**Cause :** `Program.cs` ne contenait encore que la partie 1 (le test sur 10 clients). Le code de la partie 2 (les mesures de performance) n'avait pas été ajouté à la suite.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ)*


**Solution :** j'ai remplacé le contenu de `Program.cs` par la version complète (partie 1 + partie 2), enregistré le fichier, puis relancé `dotnet run -c Release`. Le tableau des performances s'est ensuite affiché correctement (voir section 10).

---

## 13. Conclusion

- Les trois algorithmes manuels fonctionnent correctement : le tri est vérifié et les recherches trouvent les bons clients, y compris dans le cas d'un Id inexistant.
- Les mesures confirment les complexités théoriques :
  - le **tri à bulles (O(n²))** devient très lent sur de grandes listes ;
  - **Array.Sort (O(n log n))** reste rapide quelle que soit la taille ;
  - la **recherche dichotomique (O(log n))** est de loin la plus rapide, à condition que la liste soit triée.
- Coder ces algorithmes à la main permet de comprendre comment ils fonctionnent. En entreprise, il vaut mieux utiliser les méthodes natives, qui sont optimisées et testées.
- Le choix de l'algorithme a plus d'impact sur les performances que la puissance de l'ordinateur : sur 10 000 clients, passer du tri à bulles à `Array.Sort` divise le temps par plus de 100.


---

*Documentation rédigée par Deaa Rrudhani — Geneva Institute of Technology, classe E1A.* · 📸 [Version illustrée](https://hackmd.io/lRXrknBBRoamcq6fpjhvzQ) · ↩️ [Sommaire du dépôt](./README.md)
