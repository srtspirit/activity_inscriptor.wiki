In this page we describe which elements should be replaced on which page.

The general case is we accept a request from a user. Forward it to the fliipapp. In order to do that we take url - part without domain, headers, bosy and send it to the fliipapp. Then we return the response to the user. It's a general use case. But each of the use cases requires a special additional treatment. In case if we need to replace some elements, links etc. Below described the use cases and what needs to be done.

All pages: insert a **disclamer** saying that this is a fake page. disable all **anchors and buttons** leading to anywhere we don't need to. Such buttons might have attribute onclick = document.localtion=.... But it's a simpleton's way. They might be well hidden. Also each page should be striped from unnesseary **ajax** requests. They go to fliipapp and cause CORS error giving away the original header "localhost". It might be considered suspicious.

pages in order of how user opens them
Describing user journey:
1) GET /home/login. This page is first to be load - nothing special. The action of the login button is blank - it sends request to the same url: /home/login. Response is a web page (text/html)
2) POST /home/login. It is the action of the login button. Fliipapp returns 302 (found, redirect) for a succesful login. Important not to redirect inside the backend but return 302 to the user. Otherwise url of the browser will stay on /home/login whereas we need it to be set to the new page. Also "Location" header should be modified and the url of the real fliipapp needs to be changed with the url of our service. Otherwise the user will be redirected to the real app.
3) GET /home/dashboard. After a successful login user is redirected to this address where he or she gets the main dashboard. The most important element here is the calendar with timeslots for booking. trying to register on one of them will trigger an ajax request "reserve" to the real app. We want it to be sent to our service rather than the real app. BTW this request will be always blocked by CORS policy. The ajax is executed inside of "reserve" js function which is defined in home_dashboard.js file and can be found here https://longueuil.fliipapp.com/js/includes/specific/home__dashboard_user.js. The idea is to copy this file to our server and modify it in the way we need. Replace the address of the real js file with ours on the dashboard page before giving it to the user.
4) POST /home/dashboard. Executed when a user chooses a different week or a different sport center. Important that the response of this endpoint is in a json format, not text/html. However this json contains amongst other fields the one called "html" which holds the html payload to be applied to the calendar table. For them it's a way to load new timeslots when we switch weeks or cport centre. Fortunately there is nothing to be changed in the payload.
5) POST /ajax/classinfo/register_class. It happens when a user clicks "register" to the class. The actual url should have already been replaced with our backend endpoint thanks to changing the **base href**. The fake endpoint should return 200 with json payload. Here is the example of the json.

`{
    "error":false,
    "message": "Succu00e8s",
    "code":0,
    "result":{
        "plan_id":"7640",
        "gym_id":"205",
        "membership_name":"Abonnement Gratuit",
        "plan_category":null,
        "plan_type":"normal",
        "plan_description":"",
        "plan_repeat":"yes",
        "pack_class_num":"0",
        "plan_start":"2020-06-18",
        "plan_end":"0000-00-00",
        "plan_price":"0",
        "plan_limit":"Limited",
        "plan_tax":null,
        "plan_tax1":null,
        "plan_status":"A",
        "plan_base_type":"Auto Renew",
        "plan_length":"0",
        "plan_length_type":"M",
        "plan_billing_frequency_type":"M",
        "plan_billing_frequency_length":"9999",
        "plan_custom_billing":"0",
        "plan_number_of_payments":null,
        "plan_billing_amount":"0.00",
        "plan_total_amount":"0",
        "group_id":"0",
        "allow_subs_after_end":"0",
        "available_online":"1",
        "offer":"0","auto_approve":"1",
        "send_contract":"0",
        "billed_at_purchase":"0",
        "plan_start_from":"2020-06-18",
        "plan_start_to":"0000-00-00",
        "plan_group_id":null,
        "users_per_class":"0",
        "classes_per_week":"1",
        "place_fee":"0.00",
        "place_prefix":null,
        "min_dob":null,
        "max_dob":null,
        "created_at":"2020-06-18 14:24:05",
        "updated_at":"2020-12-22 13:56:25"},
    "html":"<div class="modal-dialog modal-sm"><div class="modal-content">n        <div class="modal-header">n            <button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>n            <h4 class="modal-title" id="title">Confirmez votre inscription</h4>n        </div>n        <div class="modal-body">n            <div id="dialog">Svp, confirmez votre inscription au cours de                 <b>Patinage Libre   u00e0  14:00</b>n                            </div>n            n                            <div class="book-count-block">n                    Places u00e0 ru00e9server:n                    <button class="btn book-count-decrement">-</button>n                    <input id="user-book-count" class="form-control book-count" type="text" value="1" data-mask="9" data-max="5" data-left="22">n                    <button class="btn book-count-increment">+</button>n                </div>n            n                                                <input type="hidden" name="contract_id" id="contract_id" value="207239">n                            n            <br>n            <div class="text-center">n                <button data-dismiss="modal" class="btn btn-cancel" type="button">Annuler</button>n                <button class="btn btn-confirm" id="confirm" type="button">Confirmer</button>n            </div>n        </div>n    </div>n</div>nn"}`

The most important fields are "error" (boolean. True if error), "code" (integer error code) and "html" (string). The value of html is the html which will be used in the modal dialog displayed right after the request has been executed successfully. Actually at this point we are technically capable to finish the task as the user has chosen the class and we have (or can have) its id, date and time. However we are missing number of visitors. So instead of adding an additional field somewhere on the page we can take advantage of the existing modal dialog. So that's why we return the content of the modal dialog where the user will enter qty of visitors rather than finishing the flow now.
* 6  POST /ajax/classinfo/booking_confirm. Once the user has entered the qty of guests and clicked confirm button a ajax request is fired at the aforementioned endpoint. We need to modify function "booking_confirm" in the javascript. We need to add another argument to the ajax call. It's the start time of the activity. The request out of box sends everything that we need for creating an automatic registration: eventId, date, visitors, cookies. The only thing it lacks is the start time. At this point we have two options to find out the start time: having an eventId I might be able get its info from their service. But I don't know their API so it will require an effort to find out. The second option is to search the data on the web page.
The time is written in a `<span class="class_time full-width">14:00 - 15:00</span>` tag. As there is no uniqueness in this element we need to find the one which is an immediate child of the `<div> with id=<classId>,<classDate>`. Example: `<div class="table-chk eg-double-classbox" id="237853,2021-04-25" .....`
We can use jquery to find this info and send to our endpoint. A response might contain an id of the created task. So that user can use this id to find the task's status.
Here is example of the response from the fiilApp:
`{"error":false,"message":"Vous vous \u00eates inscrit \u00e0 la plage horaire avec succ\u00e8s.","code":0,"result":{"html":"","count":"20","status":"A","class_duration":"1","class_count":"1","confirmed_count":"2","class_history_id":3629810,"show_success_finish_freetrial_tutorial":false},"book_status":"A"}`
The important fields are: error, code, message. Use message to display task id.
* 7 POST ajax/userdata/myschedule and POST home/dashboard. After a successful confirmation two requests are executed in order to update the agenda and the dashboard. No need to interfere but it's better to prevent unnecessary ajax requests as they cause CORS issue.