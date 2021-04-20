I started new browser window in incognito mode.

I open network tab of the browser and go to longueuil.fliipapp.com.

1) Client sends nothing special: usual ua and accept staff
In the response we have cookies: AWSALB, AWSALBCORS, PHPSESSIONSID, ci_session*2. The ci_session is received multiple times and has a complicated form. I don't know its purpose. PHPSESSIONID is used down the line as a request cookie. The response body has the actual html page displayed in the browser.

2) Enter login and password. Client sends the username, user_id and password. The user_id had been fetched before with an ajax request after the name was entered in the login field. Cookies sent in the request: PHPSESSIONID, _ga, _gid, ci_session, AWSALB, AWSALBCORS. ga and gid are from google analytics. As a response we get 302 and localtion header leading us to the dashboard.

3) The browser automatically redirects following the 302. It sends GET to the dashboard url. Cookies are: PHPSESSIONID, _ga, _gid, ci_session, AWSALB, AWSALBCORS and system_language. A curious request header is 'referer' which is set to "https://longueuil.fliipapp.com/". Probably the page where we came from. The response to this request is the dashboard which is displayed in the browser.
