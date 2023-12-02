## QU'EST-CE QUE LE CONNECTEUR

Le connecteur est la ligne qui lie 2 noeuds entre eux.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/a94630e0-3ce3-455d-b8d6-dec20aaff489)


![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/96a321eb-a59a-435e-9dc7-a4f425dc1b84)

Évidemment selon le mode de vue, le connecteur s'affiche différemment.

```csharp
@for (int i = 0; i < Nodes.Count; i++)
{
    @if (Node.NoeudId == Nodes[i].NoeudParentId && Nodes[i].NoeudParentId != null && Nodes[i].NoeudParentId != Nodes[i].NoeudId)
    {
        <Connector ReRender="ReRender" GetModeDeVue="GetModeDeVue" SaveChangeNoeud="SaveChangeNoeud" Noeud="Nodes[i]" X1=Node.PosX Y1=Node.PosY X2=Nodes[i].PosX Y2=Nodes[i].PosY />
    }
}
```
Voici comment se génère le connecteur dans le composant des noeuds. Sa position prend en compte celle des 2 noeuds. Par xemple X1 = x du noeud 1, Y1 = y du noeud 1, X2 = x du noeud 2 et Y2 = y du noeud 2.

Cela permet de de lier les deux noeuds ensemble oui, mais aussi de suivre les noeuds lors du déplacement.

```csharp
<path d="M @X1 @Y1 C @c1x @c1y, @c2x @c2y, @X2 @Y2" stroke="rgb(108, 117, 125)" stroke-width="1.5" fill="transparent" style="pointer-events:none !important; position: absolute; z-index: -1;" />
    @if (GetModeDeVue() == 2)
{
    <circle @onclick="CouperLeLien" title="Break The Link" class="cutting" cx="@midX.ToString(System.Globalization.CultureInfo.InvariantCulture)" cy="@midY.ToString(System.Globalization.CultureInfo.InvariantCulture)" r="8" fill="red" />
}
```
Voici le code dans Connector. La seul chose importante à comprendre ici est le `onclick="CouperLeLien"`

## RELIER ET DÉ-LIER DES NOEUDS

```csharp
private void CouperLeLien()
{
    //Methode du bled, impossible de null le champs en put. fonctionne sans soucis pour le nouveau graph, boucle infinie sur l'ancien
    Noeud.NoeudParentId = null;
    SaveChangeNoeud(Noeud);
    ReRender();
}
```
Cette fonction permet de mettre les parents des 2 noeuds au extrémité du connector à null en cliquant sur le cercle rouge sur le connecteur.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/64b7c399-ba4f-4b01-9c8b-404c7620376d)

On peut voir ici que le connecteur a disparu et qu'un nouveau bouton à apparu sur le Noeud1. Ce bouton permet de relier le noeud.

```csharp
<NoeudsProf 
    UpdateGraphe="UpdateGraphe" 
    GetModeDeVue="GetModeDeVue" 
    RelinkBindNode="RelinkBindNode" 
    ReLinkNoeud="ReLinkNoeud" <-----------------------
    Node="@noeud" 
    Nodes="@Nodes" SaveChangeNoeud="SaveChange" 
    AjoutNouveauNoeud="AjoutNouveauNoeud" 
    SupprNoeud="SupprimerNoeud"
    ReLinkBindPage="ReLinkBindPage"
    ReLinkPage="ReLinkPage"/>
```
C'est un delegate, appelé dans le composant du graphe qui permet de mettre le noeud (en paramètre) auquel on vient d'appuyer sur son bouton en Recherche d'un nouveau _Parent_.


```csharp
private void ReLinkNoeud(Noeud noeud)
{
    Console.WriteLine($"Noeud {noeud.Nom} a besoin d'un parent");
    enfantRechercheParent = noeud;
    enRecherche = true;
}
```
Lors de mon prochain clique sur un noeud, un nouveau lien sera généré grâce à la fonction

```csharp
private void RelinkBindNode(Noeud noeud)
{
    if (enRecherche)
    {
        Console.WriteLine($"Changement du parent sur : {noeud.Nom}");
        enfantRechercheParent.NoeudParentId = noeud.NoeudId;
        enRecherche = false;
        SaveChange(enfantRechercheParent);
    }
}
```

Qui donnera au noeud un nouveau _Parent_ qui correspond au deuxième noeud cliqué.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/dd2d3f9f-f0d1-46dc-94ae-9bfbbe23ad95)

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/d46f9e5b-f7c2-4a1f-ac9e-01ce93c9db8a)

On peut voir ici que le NoeudParent du noeud Noeud1 est devenu le noeud Structure !

2023 - écrit par Marc-Antoine Bouchard
