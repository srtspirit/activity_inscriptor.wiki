Fliipapp pages have a lot of ajax requests which lead to their servers and cause CORS error. If we do not stop this mess the fliipapp guys can  get suspicious. So we need to do something about it.

I found functions executing ajax with jquery. They use relatives urls. So why the requests still go to fliipapp rather than to my server if in the address bar we have localhost:8080?
Because they have `<base href="fliipapp....">` base tag is used to give a base to all relative paths. including addresses of js files, all urls on the page, all images' src etc. We cannot just remove it as a lot of resources will not be loaded. And we cannot replace it with stubbed endpoint for the very same reason.
What to do? I found a solution. We add a script to the page. It waits until all the resourses are loaded and then either removes the base href either changes its value. I think it's better to change the value o my stub resourses which will always return 200 with some stubbed response with error = false.
Here how it's done in code:
`final Element script = doc.createElement("script");

		script.html("$(document).ready(() => document.getElementsByTagName(\"base\")[0].setAttribute(\"href\", \"http://hui.local:8080/pron/\"));");
		doc.body().appendChild(script);
		final ResponseEntity<String> responseEntity = new ResponseEntity<>(Parser.unescapeEntities(doc.html(), true), responseHeaders,
				HttpStatus.valueOf(response.statusCode()));`

I used jquery's $(document).ready() function as jquery overrides then standard body.addEventListener() (WTF). Also I use unescapeEntities function because symbol > of the lambda expression becomes suddenly &gt; and the script doesn't work.