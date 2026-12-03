# Projet 4 — Application avec interface graphique simple (Windows Forms)

> 📸 **Version illustrée :** toutes les captures d'écran de ce TP sont visibles sur [HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA).

**Cours :** Algorithmique orientée C# — Concevoir et implémenter des applications
**Classe :** E1A — **Niveau :** Intermédiaire — **Durée :** 1 semaine (PPE)
**Auteur :** Rrudhani Deaa
**Date :** décembre 2026

---

## 1. Contexte et objectifs

Un utilisateur non technique doit pouvoir utiliser l'application de **gestion de stock** du Projet 3 sans passer par la console.

**Objectifs pédagogiques :**
- Concevoir une interface graphique simple (Windows Forms)
- Relier l'interface à la logique métier existante (classes `Produit` et `Stock` du Projet 3)
- Gérer les erreurs de saisie de l'utilisateur dans l'interface

**Livrables :**
- Code source de l'application graphique → sections 4 et 5
- Captures d'écran de l'interface → section 6
- Retour d'utilisation (auto-test) → section 7

---

## 2. Choix technique : Windows Forms

| Critère | Windows Forms | WPF |
|---|---|---|
| Difficulté pour débuter | Simple : fenêtres, boutons, champs | Plus complexe (XAML, binding) |
| Tableau de données | `DataGridView` prêt à l'emploi | `DataGrid` + binding à configurer |
| Validation des champs | `ErrorProvider` (icône rouge intégrée) | Règles de validation à écrire |
| Besoin du projet | Interface simple de gestion | Interfaces riches / animations |

**Choix : Windows Forms.** C'est le plus adapté à une interface de gestion simple (liste + formulaires), et le plus rapide à prendre en main.

**Environnement :** .NET 10 (`net10.0-windows`), C#, Visual Studio Code, Windows 11.

---

## 3. Conception

### 3.1 Les écrans

| Écran | Rôle | Ouvert par |
|---|---|---|
| **Fenêtre principale** (`FormPrincipal`) | Liste des produits, recherche, résumé du stock, boutons d'action | Démarrage de l'application |
| **Ajout** (`FormProduit`, mode ajout) | Saisir nom, quantité initiale, prix | Bouton « Ajouter un produit » |
| **Détail / modification** (`FormProduit`, mode détail) | Voir toutes les infos du produit, modifier le nom et le prix | Bouton « Détail / modifier » ou double-clic sur une ligne |
| **Mouvement de stock** (`FormMouvement`) | Entrée (réception) ou sortie (vente) d'une quantité | Boutons « Entrée de stock » / « Sortie de stock » |

**Choix d'ergonomie pour un utilisateur non technique :**
- Couleurs dans la liste : **orange** = stock bas (moins de 5), **rouge** = rupture (0).
- Résumé toujours visible en bas : nombre de produits, articles, valeur totale, produits à recommander.
- **Entrée** valide une fenêtre, **Échap** l'annule.
- Messages d'erreur en français simple, avec **tous** les problèmes listés d'un coup.
- Confirmation avant suppression, avec **« Non » sélectionné par défaut**.
- Sauvegarde **automatique** après chaque modification : pas de bouton « Enregistrer » à oublier.

### 3.2 Architecture : interface et logique métier

```
┌─────────────────────────── Interface (Projet 4) ───────────────────────────┐
│  FormPrincipal ──ouvre──> FormProduit (ajout / détail)                      │
│        │        ──ouvre──> FormMouvement (entrée / sortie)                 │
│        │                    │                                               │
│        │                    └──> Validation (vérifie les saisies)           │
└────────┼────────────────────────────────────────────────────────────────────┘
         │ appelle
┌────────▼──────────── Logique métier (Projet 3, inchangée) ─────────────────┐
│  Stock : Ajouter, Rechercher, Supprimer, Sauvegarder, Charger              │
│  Produit : AjouterQuantite, RetirerQuantite                                 │
└────────┬────────────────────────────────────────────────────────────────────┘
         │ lit / écrit
     stock.json
```

**Principe :** les fenêtres ne contiennent **aucune règle métier**. Elles demandent les informations, les vérifient, puis appellent les méthodes du Projet 3 (`stock.Ajouter`, `p.RetirerQuantite`…). Les fichiers `Produits.cs` et `Stock.cs` du Projet 3 ont été repris **sans aucune modification** dans le dossier `Metier/`.

### 3.3 Correspondance boutons → logique métier

| Action dans l'interface | Méthode appelée (Projet 3) | Opération CRUD |
|---|---|---|
| Ouverture de l'application | `Stock.Charger("stock.json")` | Lecture du fichier |
| Ajouter un produit | `stock.Ajouter(nom, quantite, prix)` | Create |
| Liste / Recherche / Détail | `stock.Produits` | Read |
| Détail → Enregistrer | `p.Nom = …` / `p.Prix = …` | Update |
| Entrée de stock | `p.AjouterQuantite(q)` | Update |
| Sortie de stock | `p.RetirerQuantite(q)` | Update |
| Supprimer | `stock.Supprimer(p)` | Delete |
| Après chaque modification / fermeture | `stock.Sauvegarder("stock.json")` | Écriture du fichier |

### 3.4 Règles de validation des saisies

| Champ | Règles | Message affiché |
|---|---|---|
| Nom | Obligatoire, 40 caractères max, pas de doublon (majuscules/minuscules ignorées) | « Le nom est obligatoire. » / « Un produit porte déjà ce nom. » |
| Quantité initiale | Nombre entier, entre 0 et 100 000 | « Entre un nombre entier, sans lettres ni virgule (ex : 12). » |
| Prix | Nombre décimal ≥ 0, max 100 000, 2 décimales max, accepte `2,50` et `2.50` | « Entre un prix valide (ex : 2,50). » / « …pas plus de 2 chiffres après la virgule. » |
| Quantité entrée/sortie | Nombre entier entre 1 et 100 000 | idem quantité |
| Sortie | Ne peut pas dépasser le stock | « Stock insuffisant : il n'y a que 12 « Classeur à levier » en stock. » |

---

## 4. Structure du projet

```
C:\HTML\Projet4-GestionStockWinForms\
├── Projet4-GestionStockWinForms.csproj   → configuration du projet Windows Forms
├── Program.cs                            → point d'entrée, ouvre la fenêtre principale
├── FormPrincipal.cs                      → fenêtre principale (liste + boutons)
├── FormProduit.cs                        → fenêtre ajout / détail
├── FormMouvement.cs                      → fenêtre entrée / sortie de stock
├── Validation.cs                         → vérification des saisies
├── Metier\
│   ├── Produits.cs                       → classe Produit (Projet 3, inchangée)
│   └── Stock.cs                          → classe Stock (Projet 3, inchangée)
├── stock.json                            → données de départ
├── compiler-et-lancer.bat                → compile puis ouvre l'application
└── captures\                             → captures d'écran de la doc
```

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### Compiler et lancer

Double-cliquer sur `compiler-et-lancer.bat`, ou dans un terminal ouvert dans le dossier :

```bash
dotnet build
dotnet run
```

**`compiler-et-lancer.bat` :**

```bat
@echo off
REM Double-clique ce fichier : il compile le projet puis ouvre l application
chcp 65001 > nul
cd /d "%~dp0"
echo Compilation en cours...
dotnet build -nologo -v q > build.log 2>&1
if errorlevel 1 (
  echo La compilation a echoue, voici les erreurs :
  type build.log
  pause
  exit /b 1
)
start "" "bin\Debug\net10.0-windows\Projet4-GestionStockWinForms.exe"
```

- `cd /d "%~dp0"` : se place dans le dossier du script.
- `dotnet build ... > build.log` : compile et garde le résultat dans `build.log`.
- `if errorlevel 1` : si la compilation échoue, on affiche les erreurs au lieu de lancer l'appli.
- `start ""` : ouvre l'application sans laisser de console ouverte.

Résultat de la compilation : **La génération a réussi — 0 avertissement, 0 erreur.**

---

## 5. Code source commenté

### 5.1 `Projet4-GestionStockWinForms.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <!-- WinExe = application avec fenêtres (pas de console noire) -->
    <OutputType>WinExe</OutputType>
    <!-- "-windows" : Windows Forms ne fonctionne que sous Windows -->
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <RootNamespace>Projet4_GestionStockWinForms</RootNamespace>
  </PropertyGroup>

  <!-- Le fichier de données est copié à côté du .exe (sans écraser une version plus récente) -->
  <ItemGroup>
    <None Update="stock.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

</Project>
```

**Explication :**
- `WinExe` au lieu de `Exe` : le programme ouvre des fenêtres, sans console noire derrière.
- `net10.0-windows` + `UseWindowsForms` : active Windows Forms (boutons, fenêtres, tableaux…).
- `ImplicitUsings` : les `using` courants (`System.Windows.Forms`, `System.Drawing`, `System.IO`, LINQ…) sont ajoutés automatiquement.
- `PreserveNewest` : `stock.json` est copié à côté du `.exe` au premier build. Ensuite il n'est pas écrasé, pour ne pas perdre les modifications faites dans l'appli.

### 5.2 `Program.cs`

```csharp
// ============================================================
//  Projet 4 - Gestion de stock avec interface graphique (Windows Forms)
//  E1A - Algorithmique orientée C#
// ============================================================

internal static class Program
{
    // [STAThread] est obligatoire pour Windows Forms
    // (les fenêtres Windows doivent tourner dans un "thread" de ce type)
    [STAThread]
    private static void Main()
    {
        // Réglages de base de Windows Forms :
        Application.SetHighDpiMode(HighDpiMode.SystemAware);   // texte net sur les écrans haute résolution
        Application.EnableVisualStyles();                      // boutons au style moderne de Windows
        Application.SetCompatibleTextRenderingDefault(false);  // rendu du texte recommandé

        // Ouvre la fenêtre principale ; le programme s'arrête quand on la ferme
        Application.Run(new FormPrincipal());
    }
}
```

**Explication :**
- `Main` est le point de départ du programme.
- `[STAThread]` est obligatoire pour toute application Windows Forms.
- `Application.Run(new FormPrincipal())` ouvre la fenêtre principale et lance la **boucle d'événements** : le programme attend les clics et les frappes clavier, et appelle le bon code à chaque événement. C'est la grosse différence avec la console, où c'est le programme qui pose les questions dans l'ordre.

### 5.3 `Validation.cs` (vérification des saisies)

```csharp
using System.Globalization;

/// <summary>
/// Fonctions qui vérifient les saisies de l'utilisateur.
/// Chaque fonction renvoie true si la saisie est correcte, sinon false
/// avec un message d'erreur clair (pour un utilisateur non technique).
/// </summary>
public static class Validation
{
    // ----- Nom du produit : obligatoire, 40 caractères max, pas de doublon -----
    public static bool VerifierNom(string saisie, IEnumerable<string> nomsExistants, out string nom, out string erreur)
    {
        nom = saisie.Trim();

        if (nom.Length == 0)
        {
            erreur = "Le nom est obligatoire.";
            return false;
        }
        if (nom.Length > 40)
        {
            erreur = "Le nom ne doit pas dépasser 40 caractères.";
            return false;
        }

        // Comparaison sans tenir compte des majuscules/minuscules
        string nomTeste = nom;
        if (nomsExistants.Any(n => string.Equals(n, nomTeste, StringComparison.OrdinalIgnoreCase)))
        {
            erreur = "Un produit porte déjà ce nom.";
            return false;
        }

        erreur = "";
        return true;
    }

    // ----- Nombre entier entre min et max (quantités) -----
    public static bool VerifierEntier(string saisie, int min, int max, out int valeur, out string erreur)
    {
        if (string.IsNullOrWhiteSpace(saisie))
        {
            valeur = 0;
            erreur = "Ce champ est obligatoire.";
            return false;
        }
        if (!int.TryParse(saisie.Trim(), out valeur))
        {
            erreur = "Entre un nombre entier, sans lettres ni virgule (ex : 12).";
            return false;
        }
        if (valeur < min || valeur > max)
        {
            erreur = $"Le nombre doit être compris entre {min} et {max}.";
            return false;
        }

        erreur = "";
        return true;
    }

    // ----- Prix : nombre décimal >= 0, accepte "2,50" et "2.50", 2 décimales max -----
    public static bool VerifierPrix(string saisie, out decimal prix, out string erreur)
    {
        prix = 0;
        if (string.IsNullOrWhiteSpace(saisie))
        {
            erreur = "Le prix est obligatoire.";
            return false;
        }

        // On remplace la virgule par un point pour accepter les deux écritures
        string texte = saisie.Trim().Replace(',', '.');
        if (!decimal.TryParse(texte, NumberStyles.AllowDecimalPoint, CultureInfo.InvariantCulture, out prix))
        {
            erreur = "Entre un prix valide (ex : 2,50).";
            return false;
        }
        if (prix > 100000)
        {
            erreur = "Le prix ne peut pas dépasser 100 000 CHF.";
            return false;
        }
        if (decimal.Round(prix, 2) != prix)
        {
            erreur = "Le prix ne peut pas avoir plus de 2 chiffres après la virgule.";
            return false;
        }

        erreur = "";
        return true;
    }
}
```

**Explication :**
- Classe `static` : elle ne sert qu'à regrouper des fonctions de vérification, on ne crée pas d'objet `Validation`.
- Chaque fonction renvoie `true`/`false` et donne avec `out` la **valeur convertie** et le **message d'erreur**. Les fenêtres n'ont plus qu'à afficher le message.
- `int.TryParse` / `decimal.TryParse` convertissent le texte **sans planter** si on tape des lettres.
- `Replace(',', '.')` + `CultureInfo.InvariantCulture` : on accepte `2,50` comme `2.50`, quel que soit le réglage de langue de Windows.
- `NumberStyles.AllowDecimalPoint` refuse le signe `-`, donc un prix négatif est refusé.
- `decimal.Round(prix, 2) != prix` détecte plus de 2 décimales (ex : `2,555`).
- `Any(...)` (LINQ) vérifie si un produit porte déjà ce nom. `OrdinalIgnoreCase` fait que « stylo bleu » = « Stylo bleu ».
- Avoir la validation **dans une classe séparée** évite de répéter le même code dans chaque fenêtre.

### 5.4 `FormPrincipal.cs` (fenêtre principale)

```csharp
/// <summary>
/// Fenêtre principale : la liste des produits + les boutons d'action.
/// Elle ne contient pas de règle métier : elle appelle les classes
/// Stock et Produit du Projet 3, puis affiche le résultat.
/// </summary>
public class FormPrincipal : Form
{
    // Le fichier de données est à côté du programme (.exe)
    private static readonly string CheminFichier = Path.Combine(AppContext.BaseDirectory, "stock.json");

    // Logique métier du Projet 3 (chargement du fichier au démarrage)
    private readonly Stock stock;

    // Contrôles de la fenêtre
    private readonly DataGridView grille = new DataGridView();
    private readonly TextBox txtRecherche = new TextBox();
    private readonly Label lblResume = new Label();
    private readonly Button btnAjouter = new Button();
    private readonly Button btnDetail = new Button();
    private readonly Button btnEntree = new Button();
    private readonly Button btnSortie = new Button();
    private readonly Button btnSupprimer = new Button();

    public FormPrincipal()
    {
        stock = Stock.Charger(CheminFichier);
        ConstruireInterface();
        RafraichirListe();
    }

    // =========================================================
    //  CONSTRUCTION DE L'INTERFACE
    // =========================================================
    private void ConstruireInterface()
    {
        Text = "Gestion de stock";
        Font = new Font("Segoe UI", 10);
        ClientSize = new Size(900, 520);
        MinimumSize = new Size(760, 420);
        StartPosition = FormStartPosition.CenterScreen;

        // ----- En haut : titre + recherche -----
        Panel haut = new Panel { Dock = DockStyle.Top, Height = 60, Padding = new Padding(12, 10, 12, 0) };
        Label titre = new Label
        {
            Text = "Stock du magasin",
            Font = new Font("Segoe UI", 15, FontStyle.Bold),
            AutoSize = true,
            Location = new Point(12, 14)
        };
        Label lblRecherche = new Label { Text = "Rechercher :", AutoSize = true, Location = new Point(410, 20) };
        txtRecherche.Location = new Point(530, 16);
        txtRecherche.Width = 225;
        txtRecherche.PlaceholderText = "nom ou numéro du produit";
        txtRecherche.TextChanged += (s, e) => RafraichirListe();   // filtre en direct
        haut.Controls.AddRange(new Control[] { titre, lblRecherche, txtRecherche });

        // ----- À droite : les boutons d'action -----
        FlowLayoutPanel colonneBoutons = new FlowLayoutPanel
        {
            Dock = DockStyle.Right,
            Width = 190,
            FlowDirection = FlowDirection.TopDown,
            Padding = new Padding(12, 6, 12, 0)
        };
        PreparerBouton(btnAjouter, "Ajouter un produit", BtnAjouter_Click);
        PreparerBouton(btnDetail, "Détail / modifier", BtnDetail_Click);
        PreparerBouton(btnEntree, "Entrée de stock", BtnEntree_Click);
        PreparerBouton(btnSortie, "Sortie de stock", BtnSortie_Click);
        PreparerBouton(btnSupprimer, "Supprimer", BtnSupprimer_Click);
        colonneBoutons.Controls.AddRange(new Control[] { btnAjouter, btnDetail, btnEntree, btnSortie, btnSupprimer });

        // ----- En bas : résumé du stock -----
        lblResume.Dock = DockStyle.Bottom;
        lblResume.Height = 34;
        lblResume.Padding = new Padding(12, 0, 0, 0);
        lblResume.TextAlign = ContentAlignment.MiddleLeft;
        lblResume.BackColor = Color.FromArgb(235, 240, 248);

        // ----- Au centre : la liste des produits -----
        grille.Dock = DockStyle.Fill;
        grille.ReadOnly = true;                       // on ne tape pas directement dans la liste
        grille.AllowUserToAddRows = false;
        grille.AllowUserToDeleteRows = false;
        grille.AllowUserToResizeRows = false;
        grille.MultiSelect = false;
        grille.SelectionMode = DataGridViewSelectionMode.FullRowSelect;   // on sélectionne une ligne entière
        grille.RowHeadersVisible = false;
        grille.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;
        grille.BackgroundColor = Color.White;
        grille.AutoGenerateColumns = false;
        grille.Columns.Add("colId", "N°");
        grille.Columns.Add("colNom", "Nom");
        grille.Columns.Add("colQuantite", "Quantité");
        grille.Columns.Add("colPrix", "Prix (CHF)");
        grille.Columns.Add("colEtat", "État");
        grille.Columns["colId"]!.FillWeight = 12;
        grille.Columns["colNom"]!.FillWeight = 45;
        grille.Columns["colQuantite"]!.FillWeight = 18;
        grille.Columns["colPrix"]!.FillWeight = 18;
        grille.Columns["colEtat"]!.FillWeight = 22;
        grille.Columns["colQuantite"]!.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
        grille.Columns["colPrix"]!.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
        grille.CellDoubleClick += (s, e) => { if (e.RowIndex >= 0) BtnDetail_Click(s, e); };   // double-clic = détail

        // L'ordre d'ajout compte pour le "Dock" : le Fill doit être ajouté en premier
        Controls.Add(grille);
        Controls.Add(colonneBoutons);
        Controls.Add(lblResume);
        Controls.Add(haut);

        // Sauvegarde de sécurité à la fermeture
        FormClosing += (s, e) => Sauvegarder();
    }

    private static void PreparerBouton(Button bouton, string texte, EventHandler action)
    {
        bouton.Text = texte;
        bouton.Size = new Size(165, 42);
        bouton.Margin = new Padding(0, 6, 0, 6);
        bouton.Click += action;
    }

    // =========================================================
    //  AFFICHAGE
    // =========================================================

    // Recharge la liste à l'écran (en tenant compte de la recherche)
    private void RafraichirListe()
    {
        string filtre = txtRecherche.Text.Trim();
        grille.Rows.Clear();

        foreach (Produit p in stock.Produits)
        {
            // Filtre : le nom contient le texte cherché, ou le numéro est égal
            bool correspond = filtre == ""
                || p.Nom.Contains(filtre, StringComparison.OrdinalIgnoreCase)
                || p.Id.ToString() == filtre;
            if (!correspond) continue;

            string etat = p.Quantite == 0 ? "Rupture" : p.Quantite < 5 ? "Stock bas" : "OK";
            int index = grille.Rows.Add(p.Id, p.Nom, p.Quantite, p.Prix.ToString("0.00"), etat);
            DataGridViewRow ligne = grille.Rows[index];
            ligne.Tag = p;   // on garde le produit dans la ligne pour le retrouver au clic

            // Couleurs d'alerte (même seuil que le Projet 3 : moins de 5)
            if (p.Quantite == 0)
                ligne.DefaultCellStyle.BackColor = Color.FromArgb(255, 205, 205);
            else if (p.Quantite < 5)
                ligne.DefaultCellStyle.BackColor = Color.FromArgb(255, 235, 190);
        }

        // Résumé en bas de la fenêtre
        int nbArticles = stock.Produits.Sum(p => p.Quantite);
        decimal valeur = stock.Produits.Sum(p => p.Quantite * p.Prix);
        int nbAlertes = stock.Produits.Count(p => p.Quantite < 5);
        lblResume.Text = $"{stock.Produits.Count} produit(s)   |   {nbArticles} article(s) en stock   |   " +
                         $"Valeur totale : {valeur:0.00} CHF   |   {nbAlertes} produit(s) à recommander";

        // Les boutons qui ont besoin d'un produit sont grisés si la liste est vide
        bool ligneDispo = grille.Rows.Count > 0;
        btnDetail.Enabled = btnEntree.Enabled = btnSortie.Enabled = btnSupprimer.Enabled = ligneDispo;
    }

    // Renvoie le produit de la ligne sélectionnée, ou null (avec un message)
    private Produit? ProduitSelectionne()
    {
        if (grille.CurrentRow?.Tag is Produit p)
            return p;

        MessageBox.Show("Sélectionne d'abord un produit dans la liste.", "Aucun produit sélectionné",
            MessageBoxButtons.OK, MessageBoxIcon.Information);
        return null;
    }

    // Remet la sélection sur un produit après un rafraîchissement
    private void Selectionner(Produit produit)
    {
        foreach (DataGridViewRow ligne in grille.Rows)
        {
            if (ligne.Tag == produit)
            {
                grille.CurrentCell = ligne.Cells[0];
                return;
            }
        }
    }

    // Sauvegarde dans le fichier (méthode du Projet 3) avec gestion d'erreur
    private bool Sauvegarder()
    {
        try
        {
            stock.Sauvegarder(CheminFichier);
            return true;
        }
        catch (Exception ex) when (ex is IOException || ex is UnauthorizedAccessException)
        {
            MessageBox.Show("Impossible d'enregistrer le fichier de stock :\n" + ex.Message,
                "Erreur d'enregistrement", MessageBoxButtons.OK, MessageBoxIcon.Error);
            return false;
        }
    }

    // Après chaque modification : sauvegarde + mise à jour de l'écran
    private void ApresModification(Produit? aSelectionner)
    {
        Sauvegarder();
        RafraichirListe();
        if (aSelectionner != null) Selectionner(aSelectionner);
    }

    private List<string> NomsExistants() => stock.Produits.Select(p => p.Nom).ToList();

    // =========================================================
    //  ACTIONS DES BOUTONS (reliées à la logique métier)
    // =========================================================

    // CREATE : Stock.Ajouter
    private void BtnAjouter_Click(object? sender, EventArgs e)
    {
        using FormProduit fenetre = new FormProduit(null, NomsExistants());
        if (fenetre.ShowDialog(this) == DialogResult.OK)
        {
            Produit nouveau = stock.Ajouter(fenetre.NomSaisi, fenetre.QuantiteSaisie, fenetre.PrixSaisi);
            txtRecherche.Text = "";   // on vide la recherche pour voir le nouveau produit
            ApresModification(nouveau);
        }
    }

    // READ + UPDATE : détail, modification du nom et du prix
    private void BtnDetail_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        if (p == null) return;

        using FormProduit fenetre = new FormProduit(p, NomsExistants());
        if (fenetre.ShowDialog(this) == DialogResult.OK)
        {
            p.Nom = fenetre.NomSaisi;
            p.Prix = fenetre.PrixSaisi;
            ApresModification(p);
        }
    }

    // UPDATE : Produit.AjouterQuantite
    private void BtnEntree_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        if (p == null) return;

        using FormMouvement fenetre = new FormMouvement(p, estEntree: true);
        if (fenetre.ShowDialog(this) == DialogResult.OK)
        {
            p.AjouterQuantite(fenetre.QuantiteSaisie);
            ApresModification(p);
        }
    }

    // UPDATE : Produit.RetirerQuantite (refuse si pas assez de stock)
    private void BtnSortie_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        if (p == null) return;

        using FormMouvement fenetre = new FormMouvement(p, estEntree: false);
        if (fenetre.ShowDialog(this) == DialogResult.OK)
        {
            // Double sécurité : la règle du Projet 3 est vérifiée une 2e fois
            if (!p.RetirerQuantite(fenetre.QuantiteSaisie))
            {
                MessageBox.Show("Stock insuffisant.", "Sortie refusée", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }
            ApresModification(p);
        }
    }

    // DELETE : Stock.Supprimer, après confirmation
    private void BtnSupprimer_Click(object? sender, EventArgs e)
    {
        Produit? p = ProduitSelectionne();
        if (p == null) return;

        DialogResult reponse = MessageBox.Show(
            $"Supprimer définitivement « {p.Nom} » ?\nCette action ne peut pas être annulée.",
            "Confirmer la suppression", MessageBoxButtons.YesNo, MessageBoxIcon.Question, MessageBoxDefaultButton.Button2);

        if (reponse == DialogResult.Yes)
        {
            stock.Supprimer(p);
            ApresModification(null);
        }
    }
}
```

**Explication :**
- **`: Form`** : `FormPrincipal` **hérite** de `Form`, la classe Windows Forms d'une fenêtre. Elle récupère tout ce qu'une fenêtre sait faire (titre, taille, fermeture…).
- **Constructeur** : il charge le stock avec `Stock.Charger` (Projet 3), construit l'interface, puis remplit la liste.
- **`CheminFichier`** : `AppContext.BaseDirectory` = le dossier du `.exe`, donc `stock.json` est toujours trouvé, même si on lance l'appli depuis ailleurs.
- **Mise en page avec `Dock`** : chaque zone se colle à un bord (`Top` = recherche, `Right` = boutons, `Bottom` = résumé) et la liste prend **tout le reste** (`Fill`). La fenêtre peut être agrandie, la liste suit.
- **`DataGridView`** : le tableau. En lecture seule (`ReadOnly`), sélection d'une ligne entière, colonnes en largeur proportionnelle (`FillWeight`).
- **Événements** : `bouton.Click += action` relie un bouton à sa méthode. `TextChanged` sur la recherche filtre la liste **à chaque lettre tapée**. `CellDoubleClick` ouvre le détail. `FormClosing` sauvegarde à la fermeture.
- **`ligne.Tag = p`** : chaque ligne du tableau garde une référence vers son objet `Produit`. Au clic, on récupère directement le bon produit avec `grille.CurrentRow?.Tag is Produit p`, sans le rechercher par son numéro.
- **`RafraichirListe`** : vide le tableau puis le remplit à partir de `stock.Produits`, en appliquant le filtre et les couleurs. Elle calcule aussi le résumé avec LINQ (`Sum`, `Count`).
- **`ShowDialog(this)`** : ouvre une fenêtre **modale** (on ne peut pas cliquer sur la fenêtre principale tant qu'elle est ouverte). Elle renvoie `DialogResult.OK` si l'utilisateur a validé, `Cancel` s'il a annulé. On ne modifie le stock **que si c'est OK**.
- **`using FormProduit fenetre = ...`** : la fenêtre est libérée de la mémoire automatiquement après usage.
- **`ApresModification`** : après chaque action, on **sauvegarde** dans `stock.json` (méthode du Projet 3), on **rafraîchit** la liste et on **resélectionne** le produit modifié.
- **`try / catch`** dans `Sauvegarder` : si le fichier ne peut pas être écrit (ouvert ailleurs, droits…), un message d'erreur s'affiche au lieu d'un plantage.
- **`MessageBoxDefaultButton.Button2`** : dans la confirmation de suppression, c'est « Non » qui est sélectionné. Un appui sur Entrée par erreur ne supprime rien.
- **Double sécurité en sortie** : `FormMouvement` vérifie déjà le stock, mais on garde le `if (!p.RetirerQuantite(...))` du Projet 3. La règle métier reste la référence.

### 5.5 `FormProduit.cs` (ajout et détail)

```csharp
/// <summary>
/// Fenêtre "Ajouter un produit" ET "Détail / modifier un produit".
/// - Mode ajout : on saisit le nom, la quantité de départ et le prix.
/// - Mode détail : on voit toutes les infos du produit, on peut changer
///   le nom et le prix (la quantité change seulement par entrée/sortie de stock).
/// </summary>
public class FormProduit : Form
{
    // Résultats lus par la fenêtre principale quand on clique sur "Enregistrer"
    public string NomSaisi { get; private set; } = "";
    public int QuantiteSaisie { get; private set; }
    public decimal PrixSaisi { get; private set; }

    private readonly Produit? produitExistant;          // null = mode ajout
    private readonly List<string> nomsDejaPris;

    // Contrôles de la fenêtre
    private readonly TextBox txtNom = new TextBox();
    private readonly TextBox txtQuantite = new TextBox();
    private readonly TextBox txtPrix = new TextBox();
    private readonly Label lblValeur = new Label();
    private readonly Button btnEnregistrer = new Button();
    private readonly Button btnAnnuler = new Button();

    // ErrorProvider : affiche une icône rouge "!" à côté du champ en erreur
    private readonly ErrorProvider erreurs = new ErrorProvider();

    public FormProduit(Produit? produit, IEnumerable<string> nomsExistants)
    {
        produitExistant = produit;

        // Pour la vérification des doublons, on ignore le nom actuel du produit modifié
        nomsDejaPris = nomsExistants
            .Where(n => produit == null || !string.Equals(n, produit.Nom, StringComparison.OrdinalIgnoreCase))
            .ToList();

        ConstruireInterface();

        if (produit != null)
        {
            // Mode détail : on pré-remplit les champs
            txtNom.Text = produit.Nom;
            txtQuantite.Text = produit.Quantite.ToString();
            txtPrix.Text = produit.Prix.ToString("0.00");
            txtQuantite.ReadOnly = true;   // la quantité se modifie par entrée/sortie de stock
            MettreAJourValeur();
        }
    }

    private void ConstruireInterface()
    {
        bool modeAjout = produitExistant == null;
        Text = modeAjout ? "Ajouter un produit" : $"Détail du produit #{produitExistant!.Id}";
        FormBorderStyle = FormBorderStyle.FixedDialog;   // taille fixe
        MaximizeBox = false;
        MinimizeBox = false;
        StartPosition = FormStartPosition.CenterParent;
        Font = new Font("Segoe UI", 10);
        ClientSize = new Size(480, modeAjout ? 230 : 290);

        // Tableau de mise en page : 2 colonnes (libellé | champ)
        TableLayoutPanel grille = new TableLayoutPanel
        {
            Dock = DockStyle.Top,
            ColumnCount = 2,
            Padding = new Padding(15),
            AutoSize = true
        };
        grille.ColumnStyles.Add(new ColumnStyle(SizeType.Absolute, 175));
        grille.ColumnStyles.Add(new ColumnStyle(SizeType.Absolute, 250));

        if (!modeAjout)
        {
            AjouterLigne(grille, "Identifiant :", new Label { Text = $"#{produitExistant!.Id}", AutoSize = true, Anchor = AnchorStyles.Left });
        }
        AjouterLigne(grille, "Nom :", txtNom);
        AjouterLigne(grille, modeAjout ? "Quantité initiale :" : "Quantité en stock :", txtQuantite);
        AjouterLigne(grille, "Prix unitaire (CHF) :", txtPrix);
        if (!modeAjout)
        {
            lblValeur.AutoSize = true;
            lblValeur.Anchor = AnchorStyles.Left;
            AjouterLigne(grille, "Valeur du stock :", lblValeur);
        }

        txtNom.Width = txtQuantite.Width = txtPrix.Width = 220;
        txtNom.MaxLength = 40;

        // Boutons en bas à droite
        btnEnregistrer.Text = modeAjout ? "Ajouter" : "Enregistrer";
        btnEnregistrer.Size = new Size(110, 34);
        btnEnregistrer.Click += BtnEnregistrer_Click;

        btnAnnuler.Text = "Annuler";
        btnAnnuler.Size = new Size(110, 34);
        btnAnnuler.DialogResult = DialogResult.Cancel;   // ferme la fenêtre sans rien faire

        FlowLayoutPanel boutons = new FlowLayoutPanel
        {
            Dock = DockStyle.Bottom,
            FlowDirection = FlowDirection.RightToLeft,
            Height = 55,
            Padding = new Padding(10)
        };
        boutons.Controls.Add(btnAnnuler);
        boutons.Controls.Add(btnEnregistrer);

        Controls.Add(grille);
        Controls.Add(boutons);

        // Entrée = Enregistrer, Échap = Annuler (plus simple pour l'utilisateur)
        AcceptButton = btnEnregistrer;
        CancelButton = btnAnnuler;

        erreurs.BlinkStyle = ErrorBlinkStyle.NeverBlink;

        // Le message d'erreur disparaît dès que l'utilisateur corrige le champ
        txtNom.TextChanged += (s, e) => erreurs.SetError(txtNom, "");
        txtQuantite.TextChanged += (s, e) => erreurs.SetError(txtQuantite, "");
        txtPrix.TextChanged += (s, e) => { erreurs.SetError(txtPrix, ""); MettreAJourValeur(); };
    }

    // Ajoute une ligne "libellé + contrôle" dans le tableau de mise en page
    private static void AjouterLigne(TableLayoutPanel grille, string libelle, Control controle)
    {
        grille.RowCount++;
        grille.Controls.Add(new Label { Text = libelle, AutoSize = true, Anchor = AnchorStyles.Left });
        grille.Controls.Add(controle);
    }

    // En mode détail : calcule quantité x prix pendant que l'utilisateur tape
    private void MettreAJourValeur()
    {
        if (produitExistant == null) return;
        if (Validation.VerifierPrix(txtPrix.Text, out decimal prix, out _))
            lblValeur.Text = $"{produitExistant.Quantite * prix:0.00} CHF";
        else
            lblValeur.Text = "-";
    }

    // Clic sur "Ajouter" / "Enregistrer" : on vérifie TOUS les champs
    private void BtnEnregistrer_Click(object? sender, EventArgs e)
    {
        // Liste de tous les problèmes trouvés (on les affiche tous d'un coup)
        List<string> problemes = new List<string>();

        if (Validation.VerifierNom(txtNom.Text, nomsDejaPris, out string nom, out string erreurNom))
            erreurs.SetError(txtNom, "");
        else
        {
            erreurs.SetError(txtNom, erreurNom);
            problemes.Add("• Nom : " + erreurNom);
        }

        int quantite = produitExistant?.Quantite ?? 0;
        if (produitExistant == null)
        {
            if (Validation.VerifierEntier(txtQuantite.Text, 0, 100000, out quantite, out string erreurQte))
                erreurs.SetError(txtQuantite, "");
            else
            {
                erreurs.SetError(txtQuantite, erreurQte);
                problemes.Add("• Quantité : " + erreurQte);
            }
        }

        if (Validation.VerifierPrix(txtPrix.Text, out decimal prix, out string erreurPrix))
            erreurs.SetError(txtPrix, "");
        else
        {
            erreurs.SetError(txtPrix, erreurPrix);
            problemes.Add("• Prix : " + erreurPrix);
        }

        if (problemes.Count > 0)
        {
            // La fenêtre reste ouverte : l'utilisateur corrige les champs marqués d'un "!" rouge
            MessageBox.Show("Merci de corriger :\n\n" + string.Join("\n", problemes),
                "Saisie incorrecte", MessageBoxButtons.OK, MessageBoxIcon.Warning);
            return;
        }

        NomSaisi = nom;
        QuantiteSaisie = quantite;
        PrixSaisi = prix;
        DialogResult = DialogResult.OK;   // ferme la fenêtre et prévient la fenêtre principale
    }
}
```

**Explication :**
- **Une seule fenêtre pour 2 écrans** : si `produit` vaut `null`, c'est le mode **ajout**. Sinon c'est le mode **détail**, avec les champs pré-remplis, l'identifiant et la valeur du stock affichés. Ça évite de dupliquer le code.
- **Propriétés `NomSaisi`, `QuantiteSaisie`, `PrixSaisi`** (`private set`) : c'est par là que la fenêtre principale récupère les valeurs validées. Seule `FormProduit` peut les remplir.
- **`TableLayoutPanel`** : un tableau invisible de 2 colonnes (libellé | champ) qui aligne tous les champs proprement.
- **`ErrorProvider`** : affiche une **icône rouge** à côté du champ en erreur, avec le message au survol de la souris. L'icône disparaît dès qu'on modifie le champ (`TextChanged`).
- **Doublons en mode détail** : on retire le nom actuel du produit de la liste des noms pris. Sinon, enregistrer sans changer le nom serait refusé comme « doublon de lui-même ».
- **Quantité en lecture seule en mode détail** : la quantité ne change que par une entrée ou une sortie de stock. Ça évite de « corriger » un stock à la main sans trace.
- **Valeur du stock en direct** : `MettreAJourValeur()` recalcule quantité × prix **pendant la frappe**.
- **`BtnEnregistrer_Click`** vérifie **tous** les champs et les liste **tous** dans un seul message. L'utilisateur corrige tout en une fois. Tant qu'il reste une erreur, on fait `return` : la fenêtre reste ouverte et rien n'est enregistré.
- **`DialogResult = DialogResult.OK`** ferme la fenêtre et renvoie OK à `ShowDialog` dans la fenêtre principale.

### 5.6 `FormMouvement.cs` (entrée / sortie de stock)

```csharp
/// <summary>
/// Petite fenêtre pour une entrée de stock (réception) ou une sortie de stock (vente).
/// L'utilisateur saisit seulement une quantité.
/// </summary>
public class FormMouvement : Form
{
    public int QuantiteSaisie { get; private set; }

    private readonly Produit produit;
    private readonly bool estEntree;   // true = entrée, false = sortie

    private readonly TextBox txtQuantite = new TextBox();
    private readonly Button btnValider = new Button();
    private readonly Button btnAnnuler = new Button();
    private readonly ErrorProvider erreurs = new ErrorProvider();

    public FormMouvement(Produit produit, bool estEntree)
    {
        this.produit = produit;
        this.estEntree = estEntree;
        ConstruireInterface();
    }

    private void ConstruireInterface()
    {
        Text = estEntree ? "Entrée de stock (réception)" : "Sortie de stock (vente)";
        FormBorderStyle = FormBorderStyle.FixedDialog;
        MaximizeBox = false;
        MinimizeBox = false;
        StartPosition = FormStartPosition.CenterParent;
        Font = new Font("Segoe UI", 10);
        ClientSize = new Size(420, 200);

        Label lblProduit = new Label
        {
            Text = $"Produit : {produit.Nom}\nEn stock actuellement : {produit.Quantite}",
            Location = new Point(20, 18),
            AutoSize = true
        };

        Label lblQuantite = new Label
        {
            Text = estEntree ? "Quantité reçue :" : "Quantité vendue :",
            Location = new Point(20, 85),
            AutoSize = true
        };

        txtQuantite.Location = new Point(170, 82);
        txtQuantite.Width = 150;
        txtQuantite.TextChanged += (s, e) => erreurs.SetError(txtQuantite, "");

        btnValider.Text = "Valider";
        btnValider.Size = new Size(110, 34);
        btnValider.Location = new Point(170, 140);
        btnValider.Click += BtnValider_Click;

        btnAnnuler.Text = "Annuler";
        btnAnnuler.Size = new Size(110, 34);
        btnAnnuler.Location = new Point(290, 140);
        btnAnnuler.DialogResult = DialogResult.Cancel;

        Controls.AddRange(new Control[] { lblProduit, lblQuantite, txtQuantite, btnValider, btnAnnuler });
        AcceptButton = btnValider;
        CancelButton = btnAnnuler;
        erreurs.BlinkStyle = ErrorBlinkStyle.NeverBlink;
    }

    private void BtnValider_Click(object? sender, EventArgs e)
    {
        // Quantité : nombre entier d'au moins 1
        if (!Validation.VerifierEntier(txtQuantite.Text, 1, 100000, out int quantite, out string erreur))
        {
            Refuser(erreur);
            return;
        }

        // Pour une vente : on ne peut pas vendre plus que ce qu'on a
        if (!estEntree && quantite > produit.Quantite)
        {
            Refuser($"Stock insuffisant : il n'y a que {produit.Quantite} « {produit.Nom} » en stock.");
            return;
        }

        QuantiteSaisie = quantite;
        DialogResult = DialogResult.OK;
    }

    // Affiche l'erreur à côté du champ + dans une boîte de message, et laisse la fenêtre ouverte
    private void Refuser(string message)
    {
        erreurs.SetError(txtQuantite, message);
        MessageBox.Show(message, "Saisie incorrecte", MessageBoxButtons.OK, MessageBoxIcon.Warning);
        txtQuantite.Focus();
        txtQuantite.SelectAll();
    }
}
```

**Explication :**
- **Une seule fenêtre pour l'entrée et la sortie** : le booléen `estEntree` change le titre, le libellé et la règle de vérification.
- Elle **rappelle le stock actuel**, pour que l'utilisateur sache combien il peut vendre.
- **Vérifications** : un nombre entier d'au moins 1, et pour une sortie, pas plus que le stock disponible.
- **`Refuser`** : affiche l'erreur (icône + message), remet le curseur dans le champ et **sélectionne le texte**. L'utilisateur tape directement la bonne valeur par-dessus.
- Ici les contrôles sont placés avec `Location` (coordonnées x, y), plus simple pour une petite fenêtre de taille fixe.

### 5.7 Logique métier du Projet 3 (réutilisée sans modification)

**`Metier/Produits.cs`**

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

**`Metier/Stock.cs`**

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

**Explication :**
- Ces deux classes sont **exactement celles du Projet 3**. L'interface graphique s'est branchée dessus **sans changer une seule ligne**. C'est l'intérêt d'avoir séparé la logique métier de l'affichage dès le départ.
- La seule différence de comportement : dans une application fenêtrée, les `Console.WriteLine` de `Charger` ne s'affichent nulle part, mais ils ne gênent pas.

---

## 6. Captures de l'interface

### 6.1 Fenêtre principale

Liste des produits avec couleurs d'alerte (orange = stock bas, rouge = rupture), recherche, boutons d'action et résumé en bas.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.2 Ajout d'un produit

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

**Saisies invalides** (nom vide, quantité « abc », prix « 2,555 ») : tous les problèmes sont listés d'un coup.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

Après le message, une icône rouge reste à côté de chaque champ en erreur, avec l'explication au survol.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

**Doublon** : « stylo bleu » existe déjà sous le nom « Stylo bleu ».

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

**Saisie correcte** : « Gomme blanche », 25, 0,80. Les icônes rouges ont disparu.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.3 Détail / modification

Ouvert par un double-clic sur « Cahier A4 » : identifiant, quantité en lecture seule, valeur du stock calculée.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

Modification du prix (3,50 → 3,90) : la valeur du stock se recalcule pendant la frappe (105,00 → 117,00 CHF).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.4 Sortie de stock (vente)

**Vente de 50 classeurs alors qu'il n'y en a que 12** : refusée.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

**Lettres dans la quantité** : refusées.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

**Vente valide de 7 classeurs :**

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.5 Entrée de stock (réception)

Réception de 20 « Clé USB 64 Go » (4 en stock, donc « Stock bas »).

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.6 Recherche

En tapant « cl », la liste ne garde que « Clé USB 64 Go » et « Classeur à levier ».

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.7 Suppression

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

### 6.8 Sauvegarde

Après fermeture et réouverture de l'application, toutes les modifications sont toujours là. Elles ont été enregistrées automatiquement dans `stock.json`.

📷 *Capture d'écran : voir la [version illustrée sur HackMD](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA)*

Contenu de `stock.json` après les tests :

```json
[
  { "Id": 1, "Nom": "Stylo bleu",        "Quantite": 69, "Prix": 1.20 },
  { "Id": 2, "Nom": "Clé USB 64 Go",     "Quantite": 24, "Prix": 20.00 },
  { "Id": 3, "Nom": "Cahier A4",         "Quantite": 30, "Prix": 3.90 },
  { "Id": 4, "Nom": "Classeur à levier", "Quantite": 5,  "Prix": 4.90 },
  { "Id": 6, "Nom": "Gomme blanche",     "Quantite": 25, "Prix": 0.80 }
]
```

*(Le vrai fichier est indenté sur plusieurs lignes, il est présenté ici en version compacte.)*

---

## 7. Retour d'utilisation (auto-test)

### 7.1 Scénarios testés

| N° | Action | Saisie | Résultat attendu | Résultat obtenu | Statut |
|---|---|---|---|---|---|
| 1 | Ouvrir l'application | — | Liste chargée depuis `stock.json`, couleurs d'alerte | 5 produits, Clé USB en orange, Calculatrice en rouge | Réussi |
| 2 | Ajouter, tout vide | (rien) | 3 erreurs, rien n'est ajouté | « Nom obligatoire », « champ obligatoire », « prix obligatoire » | Réussi |
| 3 | Ajouter, formats invalides | quantité `abc`, prix `2,555` | Erreurs de format | « nombre entier… », « pas plus de 2 chiffres… » + icônes rouges | Réussi |
| 4 | Ajouter un doublon | `stylo bleu` | Refusé | « Un produit porte déjà ce nom. » | Réussi |
| 5 | Ajouter valide | Gomme blanche, 25, 0,80 | Produit n°6 ajouté et sélectionné | Ajouté, résumé : 6 produits, 346,60 CHF | Réussi |
| 6 | Détail (double-clic) | Cahier A4 | Infos complètes, quantité non modifiable | Identifiant, quantité grisée, valeur 105,00 CHF | Réussi |
| 7 | Modifier le prix | 3,90 | Prix mis à jour | Valeur en direct 117,00 CHF, liste à jour | Réussi |
| 8 | Sortie supérieure au stock | 50 classeurs (stock 12) | Refusée | « Stock insuffisant : il n'y a que 12… » | Réussi |
| 9 | Sortie avec lettres | `abc` | Refusée | « Entre un nombre entier… » | Réussi |
| 10 | Sortie valide | 7 classeurs | 12 → 5 | 5 en stock | Réussi |
| 11 | Entrée valide | 20 clés USB | 4 → 24, plus d'alerte | 24, ligne plus orange, « 1 produit à recommander » | Réussi |
| 12 | Recherche | `cl` | Seulement les produits contenant « cl » | Clé USB + Classeur | Réussi |
| 13 | Supprimer | Calculatrice → Oui | Confirmation puis suppression | Supprimée, 5 produits | Réussi |
| 14 | Sauvegarde | Fermer / rouvrir | Données conservées | Identiques après redémarrage | Réussi |
| 15 | Compilation | `dotnet build` | Aucune erreur | 0 erreur, 0 avertissement | Réussi |

**Bilan : 15/15 tests réussis.**

### 7.2 Problèmes trouvés pendant les tests et corrections

| Problème constaté | Gêne pour l'utilisateur | Correction |
|---|---|---|
| Dans la fenêtre d'ajout, « Quantité initiale : » et « Prix unitaire (CHF) : » s'affichaient sur 2 lignes | Formulaire peu lisible | Colonne des libellés élargie (140 → 175) et fenêtre élargie |
| Le libellé « Rechercher : » touchait la zone de recherche, et le texte d'aide était coupé | Recherche peu visible | Zone de recherche décalée vers la droite |
| Les erreurs n'apparaissaient qu'au survol des icônes rouges (1re version) | Un utilisateur non technique ne pense pas à survoler l'icône | Ajout d'un message qui liste toutes les erreurs en clair, en plus des icônes |

### 7.3 Points forts pour un utilisateur non technique

- Aucune commande à taper : tout se fait avec la souris et des formulaires.
- On ne peut pas casser les données : saisies vérifiées, ventes impossibles au-delà du stock, suppression confirmée.
- Les messages disent **quoi corriger** et donnent un exemple (« ex : 2,50 »).
- On accepte la virgule **et** le point pour les prix.
- On voit tout de suite ce qu'il faut recommander (couleurs + résumé).
- Pas de risque d'oublier d'enregistrer : la sauvegarde est automatique.

### 7.4 Limites et améliorations possibles

- Pas d'**historique des mouvements** (qui a vendu quoi, quand).
- Pas de **tri** en cliquant sur les en-têtes de colonnes.
- Le seuil « stock bas » est fixé à 5 pour tous les produits. On pourrait le régler produit par produit.
- **Test avec un vrai utilisateur non technique** : à faire en lui donnant 3 tâches (ajouter un produit, enregistrer une vente, trouver les produits à recommander), en notant le temps et les hésitations.

---

## 8. Conclusion

L'application de gestion de stock du Projet 3 est maintenant utilisable **sans console**, grâce à une interface Windows Forms :
- **4 écrans** : liste, ajout, détail/modification, entrée/sortie de stock
- **Logique métier réutilisée sans modification** : l'interface appelle `Stock` et `Produit` du Projet 3
- **Validation complète des saisies** : champs vides, formats invalides, doublons, stock insuffisant, avec messages clairs et icônes d'erreur
- **15 tests réussis**, dont la conservation des données après redémarrage

Ce projet montre l'intérêt d'avoir séparé la logique métier de l'affichage : on a pu remplacer la console par des fenêtres sans toucher aux règles de gestion.

---

*Documentation rédigée par Deaa Rrudhani — Geneva Institute of Technology, classe E1A.* · 📸 [Version illustrée](https://hackmd.io/92VNnD-STTOnpG-Sopb-vA) · ↩️ [Sommaire du dépôt](./README.md)
