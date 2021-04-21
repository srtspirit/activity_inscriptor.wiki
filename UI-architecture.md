The task is not to build a new UI but redirect the UI from fliip app.

Use cases:

user goes to the first page of our app. The app sends GET to /home/login, gets a response as login page and sends this page back to the user. Important to notice that user gets not a link to /home/login but the page itself with cookies and headers. The goal here is to correct some elements on the page: mostly anchors and buttons so that their action are directed to our app. So our app intercepts all the requests going to the fliip app.
If we intercept calls we can act on them: we can modify the requests, modify the response and, finally, persist booking requests in order to execute them when the time comes.

Ideas:
1) use xslt transformations. We get an html from fliipapp. We modify something using xslt and the end user gets a modified page. Good idea but it turned out that html is not a valid xml and xslt will not work as it might have some unclosed tags which is absolutely normal for html. A workaround could be to translate html -> xhtml but it will still be non compliant as it might contain empty attribute values etc. I think that xslt cannot do the job.
2) use a dom manipulation library in order to modify the html. I tried jsoup and it seems to be a good suit. It has functionality of js and jquery selectors. Very powerful. Moreover its http client is more convenient than spring's resttemplate. 
3) use a frontend framework and javascript in order to manipulate the DOM which end user sees. I didn't try yet but seems to be a reasonable solution. As an objection it would require a second service to run (to pay).
4) The same as the 3rd solution but also rewrite the entire backend as well (node.js) and have only one service running. It might be timeconsuming.

Important. The next thing to try is if we have any https certificate issues when spoofing web pages in a real life. I will need to deploy the app on heroku and try accessing it via browser.