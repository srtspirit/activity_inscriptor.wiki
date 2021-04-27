1. Authenticate yourself with a request:
POST /home/login with body_encoded_url: {"username":<login>, "password": <pass>
 and get a cookie "ci_session". it will return a few of them but even if they are different they still work.
1. Register for a class:
POST /ajax/classinfo/register with url_encoded_body {id: <eventId>, dt: <yyyy-MM-dd>} with ci_session cookie and X-Requested-With = XMLHttpRequest header
1. confirm your booking:
POST /ajax/classinfo/booking_confirm with url_encoded_body {"id": <eventId>, "dt": <yyyy-MM-dd>, "contract_id": 207239, "present_number": <visitors>} with ci_session cookie and X-Requested-With = XMLHttpRequest header