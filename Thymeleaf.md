This is just a basic rundown of thymeleaf and by no means is a complete tutorial.

##Using Thymeleaf
Thymeleaf code can only be run under certain conditions. First, thymeleaf code can only run if it is used inside a tag attribute. Also, the attribute MUST have th: before it for thymeleaf to read it. <code>href="something"</code> would turn into <code>th:href="something"</code>. In addition to that, thymeleaf has some extra attributes that you can use in your code. Important ones are:
 - <code>th:text="text"</code> - replaces the text in the tag with text you define.
 - <code>th:each</code> - [More here.](#loops)
 - <code>th:if</code> - [More here.](#if-statements)

If you want to use thymeleaf *inline*, use: <code>th:inline="text"</code>. Then inline write <code>[[thymeleaf code here]]</code> Same goes for javascript but instead use <code>th:inline="javascript"</code> inside <code>\<script\></code> tag.

##Variable Substitution
To reference objects given to you by spring, use <code>${...}</code>. If your object has more objects inside it, use a dot to reference it. <code>${name_of_var.name_of_nested_var}</code> If your wondering, thymeleaf turns objects into json objects.

##Static Objects
Static objects are defined by a properties file. One is given to us by spring to use. To call these objects, use <code>#{...}</code>. A list of utility objects can be found [here](http://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf.html#appendix-b-expression-utility-objects).

##Selection Syntax
Thymeleaf allows to us perform a selection on objects. We can then refer to it using the <code>*{...}</code>. here's an example of it in use:
```
<div th:object="${person}">
    <p>First name: <span th:text="*{firstname}">First name</span></p>
    <p>Last name: <span th:text="*{lastname}">Last name</span></p>
</div>
```

##Loops
Loops are created using the `th:each="object : ${objects}"` attribute. Their found most commonly on tables but can be used on any tag. Literally, copies the tag and everything inside it a certain amount of times.
```
<table>
    <tr>
        <th>Firstname</th>
        <th>Lastname</th>
    </tr>
    <tr th:each="person : ${person}">
        <td th:text="${person.firstname}">The first name</td>
        <td th:text="${person.lastname}">The last name</td>
    </tr>
</table>
```
To iterate a specific amount of times, use `${#numbers.sequence(start, end, increment_by)}` instead of `${objects}`.

##If Statements
If statements in thymeleaf hide or show the tag and its contents based on its value after execution. If it evaluates to false, the tag is deleted. Otherwise, nothing happens.
```
<div th:if="${not #lists.isEmpty(list)}">
    ...
</div>
```
This code checks to see if List<?> object `list` is not empty. If it is, the tag and its contents disappear.

##Conclusion
Any info that isn't here can be found quickly with a google search. A useful resource is [this].(http://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf.html) That serves as a more complicated guide to thymeleaf. Most info you need can be found there but will take a while to find so I recommend a google search first.