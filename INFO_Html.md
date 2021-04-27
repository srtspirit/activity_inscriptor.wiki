tag `<base href="">`
It's a base href for all relative paths on the page. Example:

1.  Page address: www.foo/bar/car
`<base href="www.foo/bar/">`
`<img src="images/logo.gif"> <-- this image will be looked up at www.foo/bar/imageslogo.gif as src holds a relative url and we have a base url -->`
`<img href="/images/logo.gif"> <-- will. be looked up at www.foo/images/logo.gif as the url is absolute. Alomost absolute. the urls with forward slashes use server's address as base;-->`

1.  Page address: www.foo/bar/car
`<--no base-->`
`<img src="images/logo.gif"> <-- this image will be looked up at www.foo/bar/car/imageslogo.gif as src holds a relative url and we don't have a base url hence url is appended to the address bar -->`

there are also protocol relative urls. //www.somesite.com/foo/bar. They look like absolute as provide server's address but they will work with both protocols: http and https.

I tried using <base url> with jquery ajax and found out that trailing slashes are mandatory in base href. Without them jquery ajax will ignore the last part of the path. For ex instead of foo/bar/car it will take only foo/bar.

https://www.w3schools.com/tags/tag_base.asp