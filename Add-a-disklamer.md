A good out of box disclaimer might be their alert popup. The one which shows up when you enter bad credentials.
In order to create such alert we need to use classes: 
alert:
alert-danger: these two create color theme
alert-dismissible: dunno. According to the name it creates an alert which we are able to hide but we can close alerts even without this class
fade in: two classes give an effect of vanishing when you close the popup
flash_message: make the popup appear with the position "fixed" and disappear after 6 seconds with slide up animation.

Example of the code:
`<div class="alert alert-danger alert-dismissible fade in flash_message">
        <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">×</span>
        </button>
        <h5><b>Il y a eu un problème lors de la validation de votre compte!</b></h5>
        <ul>
        Veuillez valider le courriel ou le mot de passe que vous venez de soumettre        </ul>
    </div>`