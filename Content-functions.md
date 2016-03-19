## Request and append content into DOM element - loadIntoEl

Makes an ajax request and appends the response in the given DOM element.

	 loadIntoEl("example/url/index.html", element, function(){
	      console.log("content of index.html append into element");
	 });

## Lock and unlock screen

Show the screen locker and the loader gif image.

	 lockScreen();

Hide the screen locker.

	 unlockScreen();