1. Authenticate yourself with a request:
POST /home/login with body_encoded_url: {"username":<login>, "password": <pass>
 and get a cookie "ci_session". it will return a few of them but even if they are different they still work.
1. Register for a class:
POST /ajax/classinfo/register_class with url_encoded_body {id: <eventId>, dt: <yyyy-MM-dd>} with ci_session cookie and X-Requested-With = XMLHttpRequest header
if you get a error response with code "1" and message saying that you need to chose memebership:
`
{"error":true,"message":"Votre abonnement ne vous donne pas acc\u00e8s \u00e0 cette plage horaire.","code":1,"result":[],"dialog_message":"<b>Le ou les contrats que vous avez pr\u00e9sentement ne donnent pas acc\u00e8s \u00e0 cette plage horaire.<\/b> Veuillez s\u00e9lectionner l'abonnement requis afin de compl\u00e9ter votre inscription."}
`
you need to send another request:
`
:authority: longueuil.fliipapp.com
:method: POST
:path: /ajax/userdata/register_user_steps
:scheme: https
accept: application/json, text/javascript, */*; q=0.01
accept-encoding: gzip, deflate, br
accept-language: en-US,en;q=0.9,fr;q=0.8,ru;q=0.7
content-length: 256
content-type: application/x-www-form-urlencoded; charset=UTF-8
cookie: _ga=GA1.2.21767077.1644005654; _gid=GA1.2.1597868447.1644005654; system_language=french; ci_session=a%3A4%3A%7Bs%3A10%3A%22session_id%22%3Bs%3A32%3A%22f89255573297b3ba20b86421f949593d%22%3Bs%3A10%3A%22ip_address%22%3Bs%3A15%3A%22192.154.147.163%22%3Bs%3A10%3A%22user_agent%22%3Bs%3A114%3A%22Mozilla%2F5.0%20%28Windows%20NT%2010.0%3B%20Win64%3B%20x64%29%20AppleWebKit%2F537.36%20%28KHTML%2C%20like%20Gecko%29%20Chrome%2F97.0.4692.99%20Safari%2F537.36%22%3Bs%3A13%3A%22last_activity%22%3Bi%3A1644005691%3B%7D9ac5b6dc60e735907877851b2a694e5c10fa50a8; PHPSESSID=0jpkn0dokm9qrqu6aa9d5bf843
origin: https://longueuil.fliipapp.com
referer: https://longueuil.fliipapp.com/home/dashboard
sec-ch-ua: " Not;A Brand";v="99", "Google Chrome";v="97", "Chromium";v="97"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36
x-requested-with: XMLHttpRequest
`
It has the body url encoded:
`
class_id=423774&class_date=2022-02-05&message=%3Cb%3ELe+ou+les+contrats+que+vous+avez+pr%C3%A9sentement+ne+donnent+pas+acc%C3%A8s+%C3%A0+cette+plage+horaire.%3C%2Fb%3E+Veuillez+s%C3%A9lectionner+l'abonnement+requis+afin+de+compl%C3%A9ter+votre+inscription.
`
which represents the same class id with dates and error message received in the previous request
review the fields, some of them are not nesessary (actaully you need only cookie and X-Requested_with headers) and you don't need message in the body. Perhaps this request is not needed at all.
Response is the standart response type (link to their response structure): json with response attributes and result/html where we have an html form to be displayed in the dialog. The form received is already filled with user's data. Example:
`
{"error":false,"message":"Invalid response from server!","code":0,"result":{"html":"<form enctype=\"multipart\/form-data\" method=\"post\" id=\"add_user_form\" action=\"\/ajax\/userdata\/register_user_steps\/2\" data-step=\"2\">\n    <div class=\"row mobile-hide\">\n        <div class=\"col-xs-12\">\n            <span class=\"step-number\">2<\/span><h3>Informations personnelles<\/h3>\n        <\/div>\n    <\/div>\n    <div class=\"row\">\n        <input type=\"hidden\" name=\"action\" value=\"register\">\n        <input type=\"hidden\" name=\"user_id\" value=\"367510\">\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_firstname\">\n                    Pr\u00e9nom                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_firstname\" value=\"Andrey\"\n                       id=\"user_firstname\" class=\"form-control\" required>\n            <\/div>\n        <\/div>\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_lastname\">\n                    Nom                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_lastname\" value=\"Vlasov\"\n                       id=\"user_lastname\" class=\"form-control\">\n            <\/div>\n        <\/div>\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_email\">\n                    Courriel                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_email\" id=\"user_email\" value=\"srt.vlasov@gmail.com\" class=\"form-control\"\n                    readonly>\n            <\/div>\n        <\/div>\n\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_phone1\">\n                    T\u00e9l\u00e9phone                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_phone1\" value=\"(514)261-1923\" id=\"user_phone1\"\n                       data-mask=\"+(999)999-9999\" class=\"form-control\">\n            <\/div>\n        <\/div>\n                <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_address\">\n                    Adresse                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_address\" value=\"195 rue Parent, app 202\" id=\"user_address\"\n                       class=\"form-control\">\n                <input type=\"hidden\" name=\"user_province\" id=\"user_province\" value=\"\">\n                <input type=\"hidden\" name=\"user_country\" id=\"user_country\" value=\"\">\n            <\/div>\n        <\/div>\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_city\">\n                    Ville                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_city\" value=\"Greenfield Park\" id=\"user_city\"\n                       class=\"form-control\">\n            <\/div>\n        <\/div>\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\">\n                    Code Postal                    <span class=\"font-red\">*<\/span>                <\/label>\n                <input type=\"text\" name=\"user_zipcode\" value=\"J4V3P5\" id=\"user_zipcode\"\n                       class=\"form-control\">\n            <\/div>\n        <\/div>\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_dob\">\n                    Date de naissance                                    <\/label>\n                <input type=\"text\" name=\"user_dob\" value=\"1987-04-21\" id=\"user_dob\" class=\"form-control\" autocomplete=\"off\">\n            <\/div>\n        <\/div>\n        <div class=\"col-md-4 col-sm-6 col-xs-12\">\n            <div class=\"form-group\">\n                <label class=\"control-label\" for=\"user_gender\">\n                    Sexe                                    <\/label>\n                <select name=\"user_gender\" class=\"form-control selectpicker\" id=\"user_gender\">\n                    <option value=\"\">S\u00e9lectionner<\/option>\n                    <option value=\"M\" selected>Masculin<\/option>\n                    <option value=\"F\" >Feminin<\/option>\n                    <option value=\"O\" >Autre<\/option>\n                    <option value=\"N\" >Je ne m'identifie pas<\/option>\n                <\/select>\n            <\/div>\n        <\/div>\n\n            <\/div>\n\n    \n    <br><br>\n    <div class=\"row\">\n        <div class=\"col-md-12\">\n            <button type=\"button\" id=\"confirm\" class=\"btn blue-button\">\n                Confirmer&nbsp;&nbsp;<i class=\"icon-check\"><\/i>\n            <\/button>\n        <\/div>\n    <\/div>\n<\/form>\n","steps_create_account_html":"<button type=\"button\" class=\"close\" data-dismiss=\"modal\" aria-hidden=\"true\">&times;<\/button>\n<h3 class=\"modal-title\">Inscription d'un nouvel utilisateur<\/h3>\n<div class=\"clearfix\"><\/div>\n<div class=\"row steps-new-user\" id=\"steps-create-account\">\n    <div class=\"step-info step-1 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"1\">\n            <span>1<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                 Connectez-vous            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-2 active \">\n        <div class=\"step-number\" data-number=\"2\">\n            <span>2<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                Veuillez compl\u00e9ter vos <br\/>informations personnelles            <\/span>\n        <\/div>\n\n    <\/div>\n    <div class=\"step-info step-3 mobile-hide \">\n        <div class=\"step-number\" data-number=\"3\">\n            <span>3<\/span>\n        <\/div>\n\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9pondez aux questions            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-4 mobile-hide \">\n        <div class=\"step-number\" data-number=\"4\">\n            <span>4<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9vision de votre inscription            <\/span>\n        <\/div>\n    <\/div>\n<\/div>\n"},"current_step":2}
`
button click on confirm triggers another POST request:
:authority: longueuil.fliipapp.com
:method: POST
:path: /ajax/userdata/register_user_steps/2
:scheme: https
accept: application/json, text/javascript, */*; q=0.01
accept-encoding: gzip, deflate, br
accept-language: en-US,en;q=0.9,fr;q=0.8,ru;q=0.7
content-length: 1528
content-type: multipart/form-data; boundary=----WebKitFormBoundary8ma3cot17HwTUvPw
cookie: _ga=GA1.2.21767077.1644005654; _gid=GA1.2.1597868447.1644005654; system_language=french; ci_session=a%3A4%3A%7Bs%3A10%3A%22session_id%22%3Bs%3A32%3A%22f89255573297b3ba20b86421f949593d%22%3Bs%3A10%3A%22ip_address%22%3Bs%3A15%3A%22192.154.147.163%22%3Bs%3A10%3A%22user_agent%22%3Bs%3A114%3A%22Mozilla%2F5.0%20%28Windows%20NT%2010.0%3B%20Win64%3B%20x64%29%20AppleWebKit%2F537.36%20%28KHTML%2C%20like%20Gecko%29%20Chrome%2F97.0.4692.99%20Safari%2F537.36%22%3Bs%3A13%3A%22last_activity%22%3Bi%3A1644005691%3B%7D9ac5b6dc60e735907877851b2a694e5c10fa50a8; PHPSESSID=0jpkn0dokm9qrqu6aa9d5bf843
origin: https://longueuil.fliipapp.com
referer: https://longueuil.fliipapp.com/home/dashboard
sec-ch-ua: " Not;A Brand";v="99", "Google Chrome";v="97", "Chromium";v="97"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36
x-requested-with: XMLHttpRequest
Payload (url encoded):
action: register
user_id: 367510
user_firstname: Andrey
user_lastname: Vlasov
user_email: srt.vlasov@gmail.com
user_phone1: (514)261-1923
user_address: 195 rue Parent, app 202
user_province: 
user_country: 
user_city: Greenfield Park
user_zipcode: J4V3P5
user_dob: 1987-04-21
user_gender: M
language: french
Response(the same structure) has another html form:
`
{"error":false,"message":"Invalid response from server!","code":0,"result":{"html":"<form enctype=\"multipart\/form-data\" method=\"post\" id=\"add_user_form\" action=\"\/ajax\/userdata\/register_user_steps\/4\" data-step=\"4\">\n    <div class=\"row mobile-hide\">\n        <div class=\"col-xs-12\">\n            <span class=\"step-number\">3<\/span><h3>Confirmez le nombre de r\u00e9servation(s)<\/h3>\n        <\/div>\n    <\/div>\n\n    <div class=\"row\">\n        <div class=\"form-group panel-body user-reservation-panel\" style=\"display: block\">\n            <label class=\"control-label col-md-7 col-sm-6 col-xs-12\">\n                                                    <img src=\"https:\/\/fliipimages.s3.amazonaws.com\/images\/user_image\/thumb\/default.png\" class=\"img-circle thumb-image\">\n                                Andrey Vlasov            <\/label>\n            <div class=\"col-md-5 col-sm-6 col-xs-12\">\n                <label class=\"control-label col-sm-7 col-xs-6\" for=\"present_number\">\n                    Nombre total de r\u00e9servation(s)                <\/label>\n                <div class=\"input-group col-sm-5 col-xs-6\">\n                    <span class=\"minus\">-<\/span>\n                    <input type=\"text\" name=\"present_number\" min=\"1\" max=\"8\" step=\"1\" value=\"1 \" id=\"present_number\" class=\"form-control\" readonly>\n                    <span class=\"plus\">+<\/span>\n                <\/div>\n            <\/div>\n            <div class=\"clearfix\"><\/div>\n        <\/div>\n    <\/div>\n\n    <div class=\"row\">\n        <div class=\"col-xs-12\">\n            <h3 class=\"text-center question\">Veuillez svp r\u00e9pondre aux questions suivantes<\/h3>\n        <\/div>\n    <\/div>\n\n    <div class=\"row\">\n        <div class=\"form-group\">\n            <label class=\"control-label col-xs-12\">\n                1. Souffrez-vous de fi\u00e8vre, de toux, fatigue intense ou de difficult\u00e9s respiratoires?            <\/label>\n            <div class=\"radios\">\n                <div class=\"col-xs-12\">\n                    <input type=\"radio\" name=\"question_1\" id=\"question_1_yes\" value=\"1\" class=\"radio-custom\">\n                    <label for=\"question_1_yes\" class=\"radio-custom-label\">Oui<\/label>\n                    <input type=\"radio\" name=\"question_1\" id=\"question_1_no\" value=\"0\" class=\"radio-custom\">\n                    <label for=\"question_1_no\" class=\"radio-custom-label\">Non<\/label>\n                <\/div>\n            <\/div>\n        <\/div>\n        <div class=\"form-group\">\n            <label class=\"control-label col-xs-12\">\n                2. \u00cates-vous actuellement en p\u00e9riode de quarantaine obligatoire en raison d'un voyage r\u00e9cent ou parce que vous avez \u00e9t\u00e9 en contact avec une personne atteinte de le COVID-19?            <\/label>\n            <div class=\"radios\">\n                <div class=\"col-xs-12\">\n                    <input type=\"radio\" name=\"question_2\" id=\"question_2_yes\" value=\"1\" class=\"radio-custom\">\n                    <label for=\"question_2_yes\" class=\"radio-custom-label\">Oui<\/label>\n                    <input type=\"radio\" name=\"question_2\" id=\"question_2_no\" value=\"0\" class=\"radio-custom\">\n                    <label for=\"question_2_no\" class=\"radio-custom-label\">Non<\/label>\n                <\/div>\n            <\/div>\n        <\/div>\n    <\/div>\n\n<br><br>\n    <div class=\"row\">\n        <div class=\"col-md-12\">\n            <button type=\"button\" id=\"confirm\" class=\"btn blue-button\">\n                Confirmer&nbsp;&nbsp;<i class=\"icon-check\"><\/i>\n            <\/button>\n        <\/div>\n    <\/div>\n<\/form>\n","steps_create_account_html":"<button type=\"button\" class=\"close\" data-dismiss=\"modal\" aria-hidden=\"true\">&times;<\/button>\n<h3 class=\"modal-title\">Inscription d'un nouvel utilisateur<\/h3>\n<div class=\"clearfix\"><\/div>\n<div class=\"row steps-new-user\" id=\"steps-create-account\">\n    <div class=\"step-info step-1 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"1\">\n            <span>1<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                 Connectez-vous            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-2 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"2\">\n            <span>2<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                Veuillez compl\u00e9ter vos <br\/>informations personnelles            <\/span>\n        <\/div>\n\n    <\/div>\n    <div class=\"step-info step-3 active \">\n        <div class=\"step-number\" data-number=\"3\">\n            <span>3<\/span>\n        <\/div>\n\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9pondez aux questions            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-4 mobile-hide \">\n        <div class=\"step-number\" data-number=\"4\">\n            <span>4<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9vision de votre inscription            <\/span>\n        <\/div>\n    <\/div>\n<\/div>\n"},"current_step":3}
`
Here we need to specify amount of people and answer "no" on two stupid questions
Click action button (for some reason it goes to step 4 - not 3)
:authority: longueuil.fliipapp.com
:method: POST
:path: /ajax/userdata/register_user_steps/4
:scheme: https
accept: application/json, text/javascript, */*; q=0.01
accept-encoding: gzip, deflate, br
accept-language: en-US,en;q=0.9,fr;q=0.8,ru;q=0.7
content-length: 443
content-type: multipart/form-data; boundary=----WebKitFormBoundaryeKR9vBRqAK0MDVVQ
cookie: _ga=GA1.2.21767077.1644005654; _gid=GA1.2.1597868447.1644005654; system_language=french; ci_session=a%3A4%3A%7Bs%3A10%3A%22session_id%22%3Bs%3A32%3A%22f89255573297b3ba20b86421f949593d%22%3Bs%3A10%3A%22ip_address%22%3Bs%3A15%3A%22192.154.147.163%22%3Bs%3A10%3A%22user_agent%22%3Bs%3A114%3A%22Mozilla%2F5.0%20%28Windows%20NT%2010.0%3B%20Win64%3B%20x64%29%20AppleWebKit%2F537.36%20%28KHTML%2C%20like%20Gecko%29%20Chrome%2F97.0.4692.99%20Safari%2F537.36%22%3Bs%3A13%3A%22last_activity%22%3Bi%3A1644005691%3B%7D9ac5b6dc60e735907877851b2a694e5c10fa50a8; PHPSESSID=0jpkn0dokm9qrqu6aa9d5bf843
origin: https://longueuil.fliipapp.com
referer: https://longueuil.fliipapp.com/home/dashboard
sec-ch-ua: " Not;A Brand";v="99", "Google Chrome";v="97", "Chromium";v="97"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36
x-requested-with: XMLHttpRequest

Payload (url encoded)
present_number: 6
question_1: 0
question_2: 0
language: french
Response has the final confirmation form:
`
{"error":false,"message":"Invalid response from server!","code":0,"result":{"html":"<div class=\"final-message final-city\">\n    <span>La plage horaire du <b>2022-02-05<\/b> \u00e0 <b>11:30<\/b> est compl\u00e8te. Veuillez compl\u00e9ter la cr\u00e9ation de votre compte et s\u00e9lectionner une nouvelle plage horaire.<\/span>\n    <br><br>\n    <form method=\"post\" id=\"add_user_form\" action=\"\/ajax\/userdata\/register_user_steps\/5\" data-step=\"5\">\n        <input type=\"checkbox\" id=\"add_user_terms\" name=\"add_user_terms\" value=\"Y\" class=\"custom-checkbox\">\n        <label for=\"add_user_terms\" class=\"control-label\">\n            J'ai lu et j'accepte <a target='_blank' href='home\/cms\/terms_and_conditions\/'>les termes et conditions<\/a> ainsi que <a target='_blank' href='home\/cms\/acknowledgement_of_risks\/'>l'acceptation des risques<\/a>        <\/label>\n    <\/form>\n<\/div>\n<div class=\"row\">\n    <div class=\"col-md-12\">\n        <button id=\"confirm\" class=\"btn blue-button\">\n            Confirmez votre inscription        <\/button>\n    <\/div>\n<\/div>\n","steps_create_account_html":"<button type=\"button\" class=\"close\" data-dismiss=\"modal\" aria-hidden=\"true\">&times;<\/button>\n<h3 class=\"modal-title\">Inscription d'un nouvel utilisateur<\/h3>\n<div class=\"clearfix\"><\/div>\n<div class=\"row steps-new-user\" id=\"steps-create-account\">\n    <div class=\"step-info step-1 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"1\">\n            <span>1<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                 Connectez-vous            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-2 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"2\">\n            <span>2<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                Veuillez compl\u00e9ter vos <br\/>informations personnelles            <\/span>\n        <\/div>\n\n    <\/div>\n    <div class=\"step-info step-3 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"3\">\n            <span>3<\/span>\n        <\/div>\n\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9pondez aux questions            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-4 active \">\n        <div class=\"step-number\" data-number=\"4\">\n            <span><i class=\"fa fa-check\"><\/i><\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9vision de votre inscription            <\/span>\n        <\/div>\n    <\/div>\n<\/div>\n"},"current_step":"4"}
`
Button Click:
:authority: longueuil.fliipapp.com
:method: POST
:path: /ajax/userdata/register_user_steps/5
:scheme: https
accept: application/json, text/javascript, */*; q=0.01
accept-encoding: gzip, deflate, br
accept-language: en-US,en;q=0.9,fr;q=0.8,ru;q=0.7
content-length: 247
content-type: multipart/form-data; boundary=----WebKitFormBoundaryuc4LVF8YauDfeNWI
cookie: _ga=GA1.2.21767077.1644005654; _gid=GA1.2.1597868447.1644005654; system_language=french; ci_session=a%3A4%3A%7Bs%3A10%3A%22session_id%22%3Bs%3A32%3A%22f89255573297b3ba20b86421f949593d%22%3Bs%3A10%3A%22ip_address%22%3Bs%3A15%3A%22192.154.147.163%22%3Bs%3A10%3A%22user_agent%22%3Bs%3A114%3A%22Mozilla%2F5.0%20%28Windows%20NT%2010.0%3B%20Win64%3B%20x64%29%20AppleWebKit%2F537.36%20%28KHTML%2C%20like%20Gecko%29%20Chrome%2F97.0.4692.99%20Safari%2F537.36%22%3Bs%3A13%3A%22last_activity%22%3Bi%3A1644005691%3B%7D9ac5b6dc60e735907877851b2a694e5c10fa50a8; PHPSESSID=0jpkn0dokm9qrqu6aa9d5bf843
origin: https://longueuil.fliipapp.com
referer: https://longueuil.fliipapp.com/home/dashboard
sec-ch-ua: " Not;A Brand";v="99", "Google Chrome";v="97", "Chromium";v="97"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36
x-requested-with: XMLHttpRequest
Payload (url encoded)
add_user_terms: Y
language: french
Response:
{"error":false,"message":"Votre profil a \u00e9t\u00e9 cr\u00e9\u00e9 avec succ\u00e8s. Consultez vos courriels pour vous connecter \u00e0 la plaforme de r\u00e9servation.","code":0,"result":{"gym_id":"205","user_id":"367510","class_id":"423779","teacher":"563940","plan_id":0,"contract_id":207239,"reg_date":"2022-02-04 20:57:20","recurring_class":0,"class_trial":"No","class_event":"No","class_history_date":"2022-02-06","class_history_time":"11:30:00","class_history_status":"W","fake_present_number":"4","class_history_id":5887393,"steps_create_account_html":"<button type=\"button\" class=\"close\" data-dismiss=\"modal\" aria-hidden=\"true\">&times;<\/button>\n<h3 class=\"modal-title\">Inscription d'un nouvel utilisateur<\/h3>\n<div class=\"clearfix\"><\/div>\n<div class=\"row steps-new-user\" id=\"steps-create-account\">\n    <div class=\"step-info step-1 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"1\">\n            <span>1<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                 Connectez-vous            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-2 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"2\">\n            <span>2<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                Veuillez compl\u00e9ter vos <br\/>informations personnelles            <\/span>\n        <\/div>\n\n    <\/div>\n    <div class=\"step-info step-3 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"3\">\n            <span>3<\/span>\n        <\/div>\n\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9pondez aux questions            <\/span>\n        <\/div>\n    <\/div>\n    <div class=\"step-info step-4 mobile-hide completed\">\n        <div class=\"step-number\" data-number=\"4\">\n            <span>4<\/span>\n        <\/div>\n        <div class=\"step-description\">\n            <span class=\"step-text\">\n                R\u00e9vision de votre inscription            <\/span>\n        <\/div>\n    <\/div>\n<\/div>\n"},"book_status":"W","close":true,"current_step":"5"}
Looks like this final step 5 is enough for registration.
1. confirm your booking:
POST /ajax/classinfo/booking_confirm with url_encoded_body {"id": <eventId>, "dt": <yyyy-MM-dd>, "contract_id": 207239, "present_number": <visitors>} with ci_session cookie and X-Requested-With = XMLHttpRequest header