##Finding the Pages
Spring boot automatically looks for error pages in certain places... No extra java code is needed! Just place a html page in <code>src\main\resources\templates\\</code>
with a name of error.html. The end result should be <code>src\main\resources\templates\error.html</code>

##Custom error pages
In order to create custom error pages, put all your html templates in <code>src\main\resources\templates\error</code> The templates should be named by their respective status codes. Example: <code>404.html</code>. To get all error codes in the 400's, do <code>4xx.html</code>.

##Objects Provided by Spring
Spring automatically gives you certain info to use in your page. The list is:
 - error - Gives you the name of the error.
 - status - Gives you the status code.
 - message - Gives you the error message.