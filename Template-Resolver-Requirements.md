The Spring template resolver doesn't allow for the shortcuts some formats like html5 allow. Therefore,  certain measures must be taken to make sure your code will run.

##Self-Closing Tags
**All** self-closing tags **must** be closed with `/>` instead of just `>`.
```
    <link href="https://fonts.googleapis.com/css?family=Raleway" rel="stylesheet"><!-- INCORRECT -->
    <link href="https://fonts.googleapis.com/css?family=Raleway" rel="stylesheet"/><!-- CORRECT -->
```
Alternatively, you can close it the normal way like this:
```
    <link href="https://fonts.googleapis.com/css?family=Raleway" rel="stylesheet"></link>
```

##No 'Valueless' Attributes
**All** attributes **must** have values.
```
    <script async src="js/app.js"/><!-- INCORRECT -->
    <script async="async" src="js/app.js"/><!-- CORRECT -->
```
As you can see, all you have to do is repeat the name.