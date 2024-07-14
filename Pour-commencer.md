## Pour commencer

Note : Les messages doivent être définis dans une méthode POST. TempData n'existe que pour un chargement de page. Le définir dans une méthode GET pourrait le faire apparaître à chaque chargement de page.

Note : Assurez-vous d'avoir ajouté using SWMNU.Net.FlashMessage; à votre code !

## Messages Flash

Référencez le partiel Flash Message quelque part dans votre application. Un bon emplacement est dans le partiel _Layout.

```
<div class="container">
    <partial name="_FlashMessage" />
    <main role="main" class="pb-3">
        @RenderBody()
    </main>
</div>
```

Dans votre code, définissez une nouvelle instance de la classe AlertMessage, puis appelez TempData.SetFlashMessage lorsque vous êtes prêt à définir le Flash.
```
var alertMessage = new AlertMessage()
{
    Title = "Titre optionnel",
    Text = "Contenu du message.",
    Type = AlertType.Danger,
    Dismissible = true,
    UseBootstrap4 = false, // Définissez à `true` si vous souhaitez utiliser Bootstrap 4.6.x
};

TempData.SetFlashMessage(alertMessage);

return View(); 
```

## Messages de Formulaire

Référencez le partiel _FormMessage sur la page/vue où vous souhaitez afficher l'alerte de formulaire.
```
<h2 class="text-center font-weight-bold">Un titre génial !</h2>
<hr />
<partial name="_FormMessage" />
<!-- HTML du formulaire -->
```

Rassemblez les erreurs du modèle en utilisant ModelState.GetModelStateErrors().

```
var errorList = ModelState.GetModelStateErrors();
```

Convertissez la nouvelle liste c#List<string> des erreurs du modèle de l'étape 2 en une chaîne HTML agréable pour une liste non ordonnée.

```
var formErrors = MessageHelpers.BuildFormErrorString(errorsList);
```

Définissez une nouvelle instance de la classe FormAlert :

```
var formAlert = new FormAlert()
{
    Title = "Uh oh...",
    Text = "Houston, we have a problem...",
    Type = AlertType.Danger,
    Dismissible = false,
    UseBootstrap4 = false, // Définissez à `true` si vous souhaitez utiliser Bootstrap 4.6.x
    Errors = formErrors
};
```

Appelez TempData.SetFormMessage pour définir l'alerte de formulaire à afficher lors du prochain rendu de page.

```
TempData.SetFormMessage(formAlert);
```

Vous pouvez maintenant retourner de la méthode en utilisant View().

