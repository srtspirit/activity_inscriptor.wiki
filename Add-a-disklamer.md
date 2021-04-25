A good out of box disclaimer might be their alert popup. The one which shows up when you enter bad credentials.
In order to create such alert we need to use classes: 
* alert:
* alert-danger: these two create color theme
* alert-dismissible: dunno. According to the name it creates an alert which we are able to hide but we can close alerts even without this class
* fade in: two classes give an effect of vanishing when you close the popup
* flash_message: make the popup appear with the position "fixed" and disappear after 6 seconds with slide up animation.

Example of the code:
`<div class="alert alert-danger alert-dismissible fade in flash_message">
        <button type="button" class="close" data-dismiss="alert" aria-label="Close">
            <span aria-hidden="true">×</span>
        </button>
        <h5><b>Il y a eu un problème lors de la validation de votre compte!</b></h5>
        <ul>
        Veuillez valider le courriel ou le mot de passe que vous venez de soumettre        </ul>
    </div>`

the flash_message disappears because of the presence a js on the page:

`
$(document).ready(function() {
		setTimeout(function() {
                slide_out();
            },
            6000
        );
		$('.flash_message .close').click(function(e) {
			$('.flash_message').slideUp('slow', function() { });
		});
	});
	
	function slide_out() {
		$('.flash_message').slideUp(2000, function() { });
	}`
So I see three options what we can do:
1. We can make our disclaimer as flash_message but it disappears and a user might need time to read and understand. Moreover we need to make sure that the aforementioned js is present of the page where we place the popup.
1. The other option is to remove the "flash-message" class. In that case it will not disappear however because of the default styling it will put as block element hence the content of the page will jump up when you close the popup (bad practice). Moreover because of the margin-down 20px it draws some artefacts below the popup.
1. Third option is to place with our own styles. I would prefer to place it on the bottom of the browser window (window but not the page). And make in a way that i doesn't touch the content when we close it. The same way as cookie alert appears But it will require attaching new style sheets to the page.