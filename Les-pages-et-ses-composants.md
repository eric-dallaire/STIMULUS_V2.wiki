# CRÉATION DES PAGES

Seul un professeur peux ajouter/supprimer et modifier des pages.

Le professeur peut gérer sa gestion des pages depuis le graphe dans la vue nommé "GESTION DE PAGES".

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/5e72f045-9d0a-4268-883b-13919ad8f6b6)

Sur le noeud, il y a deux boutons :

le + permet d'ajouter une page vierge à un noeud tandis que le livre permet d'aller les modifier mais nous y reviendront.

## LA CRÉATION DE PAGE **DANS LE GRRAPHE**

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/30d45bcb-be3a-48d3-a65f-e3a2c211697f)

En cliquant sur le +, le professeur peut créer des pages vierges, qui seront afficher lorsqu'on clique sur le noeud.
Voyons voir le code ..

`@if (GetModeDeVue() == 1)`
`{`
    `<NavLink @onclick="ViewPageTemplate">`
        `<circle r="@Node.Rayon" class="cercle" style="fill:@Couleur" />`
        `@if (Node.Type == NoeudType.CONTENU)`
        `{`
            `<foreignObject x="@((-Node.Rayon) )" y="@((Node.Rayon)/2 )" width="20" height="20">`
                `<span title="Aller vers l'édition" class="oi oi-book" id="reLink" @onclick="DirectionPages"></span>`
            `</foreignObject>`
            `<foreignObject x="@(Node.Rayon/2 )" y="@(Node.Rayon/2 )" width="20" height="20">`
            `<span title="Ajouter une nouvelle page à @Node.Nom" id="addNoeud" class="oi oi-plus" aria-hidden="true" @onclick="@(args => AjoutPage(Node.NoeudId))"></span>`
            `</foreignObject>`
        `}`
        `<text @onmouseover=@(e => OnMouseHover()) @onmouseout=@(e => OnMouseLeave()) class="textLink" text-anchor="middle" alignment-baseline="central">@Node.Nom</text>`
    `</NavLink>`
    `if (viewPage)`
    `{`
        `int offsetX = 0;`
        `int offsetY = 0;`

        `@foreach (var pageAffichage in listePage.OrderBy(c => c.Ordre))`
        `{`
            `<rect x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="85" height="105" style="fill: rgba(255,255,255,255); stroke: black; stroke-width: 2;" />`
            `<foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX + 80)" y="@(-180 + Node.Rayon / 2 + offsetY - 12)" width="20" height="20">`
                `<span id="deleteNoeud" title="Supprimer la page @pageAffichage.Ordre" class="oi oi-circle-x" aria-hidden="true" @onclick="@(e => SupprimerPage(pageAffichage.PageId))"></span>`
            `</foreignObject>`
            `<foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX - 15)" y="@(-180 + Node.Rayon / 2 + offsetY + 87)" width="20" height="20">`
                `<span id="AssocierPage" title="Changer la page @pageAffichage.Ordre de noeud" class="oi oi-action-undo" aria-hidden="true" @onclick="@(e => ReLinkPage(pageAffichage))"></span>`
            `</foreignObject>`
            `<foreignObject @onclick="@(e => DirectionPage(pageAffichage.PageId))" x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="70" height="110" style="padding:5px;">`
                `<span>#@pageAffichage.Ordre</span>`
            `</foreignObject>`

            `offsetX += 30;`
            `offsetY += 30;`
        `}`
    `}`
`}`

Ce code permet d'afficher les icones de page sur le noeud lorsque le ModeDeVue est de 1 donc, sur le mode de vue de gestion de pages.

`<NavLink @onclick="ViewPageTemplate">`
    `<circle r="@Node.Rayon" class="cercle" style="fill:@Couleur" />`
    `@if (Node.Type == NoeudType.CONTENU)`
    `{`
        `<foreignObject x="@((-Node.Rayon) )" y="@((Node.Rayon)/2 )" width="20" height="20">`
            `<span title="Aller vers l'édition" class="oi oi-book" id="reLink" @onclick="DirectionPages"></span>`
        `</foreignObject>`
        `<foreignObject x="@(Node.Rayon/2 )" y="@(Node.Rayon/2 )" width="20" height="20">`
        `<span title="Ajouter une nouvelle page à @Node.Nom" id="addNoeud" class="oi oi-plus" aria-hidden="true" @onclick="@(args => AjoutPage(Node.NoeudId))"></span>`
        `</foreignObject>`
    `}`
    `<text @onmouseover=@(e => OnMouseHover()) @onmouseout=@(e => OnMouseLeave()) class="textLink" text-anchor="middle" alignment-baseline="central">@Node.Nom</text>`
`</NavLink>`

Cette partie de code s'occupe d'afficher les deux boutons sur les nœuds où leur position est calculé depuis le rayon du nœud. Le `@onclick="ViewPageTemplate"` lui, permet d'affiche les icônes de page seulement lorsque le noeud est cliqué.

`@foreach (var pageAffichage in listePage.OrderBy(c => c.Ordre))`
`{`
    `<rect x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="85" height="105" style="fill: rgba(255,255,255,255); stroke: black; stroke-width: 2;" />`
    `<foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX + 80)" y="@(-180 + Node.Rayon / 2 + offsetY - 12)" width="20" height="20">`
        `<span id="deleteNoeud" title="Supprimer la page @pageAffichage.Ordre" class="oi oi-circle-x" aria-hidden="true" @onclick="@(e => SupprimerPage(pageAffichage.PageId))"></span>`
    `</foreignObject>`
    `<foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX - 15)" y="@(-180 + Node.Rayon / 2 + offsetY + 87)" width="20" height="20">`
        `<span id="AssocierPage" title="Changer la page @pageAffichage.Ordre de noeud" class="oi oi-action-undo" aria-hidden="true" @onclick="@(e => ReLinkPage(pageAffichage))"></span>`
    `</foreignObject>`
    `<foreignObject @onclick="@(e => DirectionPage(pageAffichage.PageId))" x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="70" height="110" style="padding:5px;">`
        `<span>#@pageAffichage.Ordre</span>`
    `</foreignObject>`

    `offsetX += 30;`
    `offsetY += 30;`
`}`

Peut faire peur, mais cette boucle affiche, pour chaque page dans la liste listePage, l'icône de la page, avec ses boutons : supprimer et relink. Elle affiche également l'ordre de la page.

`var pageNoeud = await PageService.GetAllFromNoeud(Node.NoeudId);`
`var affichPage = pageNoeud.Data;`
`nouveauNoeud.Rayon = 40;`
`listePage.AddRange(affichPage);`

Permet d'aller chercher toutes les pages du nœuds pour remplir la liste.






## LA SUPPRESSION D'UNE PAGE **DANS LE GRAPHE**

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/cbe25be1-7193-41aa-9197-f70634ff7ce6)

Lorsque le professeur souhaite supprimer une page avec le x rouge en haut de l'icône de page, un composant radzen de confirmation apparait, affichant le nombre de composant dans cette page.

`private async void SupprimerPage(int id)`
`{`
    `var allComposant = await ComposantService.GetAllById(id);`
    `var composants = allComposant.Data;`

    `var result = await DialogService.Confirm("Êtes-vous sûr de vouloir supprimer cette page ? elle contient : "+ composants.Count()+ " composants", "Supprimer");`

    `if (result.HasValue && result.Value)`
    `{`
        `//Delete tous les composants`

        `foreach (var deleteComposant in composants)`
        `{`
            `await ComposantService.Delete(deleteComposant.ComposantId);`
        `}`

        `//ReOrderPage`
        `var AllPage = await PageService.Get(id);`
        `var livePage = AllPage.Data;`

        `foreach (var reOrdered in listePage)`
        `{`
            `if (livePage.Ordre < reOrdered.Ordre)`
            `{`
                `reOrdered.Ordre = reOrdered.Ordre - 1;`
                `await PageService.Update(reOrdered.PageId, reOrdered);`
            `}`
        `}`

        `await PageService.Delete(id);`
        `listePage.Clear();`
        `var pageNoeud = await PageService.GetAllFromNoeud(Node.NoeudId);`
        `var affichPage = pageNoeud.Data.ToList();`
        `listePage.AddRange(affichPage);`
        `StateHasChanged();`
    `}`
    `else`
    `{`
        
    `}`
`}`


Le fonction commence par supprimer tous les composants de la page et va ensuite ré-ordonner les pages. Si il y a actuellement 8 pages sur le noeud et que le professeur souhaite supprimé la page 3, toutes les pages qui on un ordre SUPÉRIEUR à 3 aurons une nouvelle valeur étant leur valeur actuelle -1.

`foreach (var reOrdered in listePage)`
`{`
    `if (livePage.Ordre < reOrdered.Ordre)`
    `{`
        `reOrdered.Ordre = reOrdered.Ordre - 1;`
        `await PageService.Update(reOrdered.PageId, reOrdered);`
    `}`
`}`

C'est ce que fait ce morceaux de code précisément.

La page sera ensuite supprimé et la liste réinitialisé.