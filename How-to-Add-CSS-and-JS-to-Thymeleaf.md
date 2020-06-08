In this tutorial, we will learn how to use CSS and JavaScript in our Thymeleaf templates.

First, we'll go over the expected folder structure so we know where to put our files. After that, we'll see what we need to do to access those files from a Thymeleaf template.

First, We'll start by adding CSS styling to our page and then move on to adding some JavaScript functionality.

# Add Maven Dependency
In order to use Thymeleaf in our spring application, let's add the Spring Boot Starter for Thymeleaf to our Maven configuration:
```xml
<dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```
# Thymeleaf Example with Spring Boot
## 1. Folder Structure
As we know that Thymeleaf is a templating library that can be easily integrated with Spring Boot applications. 
* By default, Thymeleaf expects us to place those templates in the src/main/resources/templates folder.
* For CSS and JavaScript files, the default directory is src/main/resources/static. 

Let's create static/css and static/js folders for our CSS and JS files, respectively.

#  Adding CSS
Let's create a simple CSS file named main.css in our static/css folder and define some basic styling:
```css
h2 {
    font-family: sans-serif;
    font-size: 1.5em;
    text-transform: uppercase;
}
 
strong {
    font-weight: 700;
    background-color: yellow;
}
 
p {
    font-family: sans-serif;
}
```
## Create Thymeleaf Template
Next, let's create a Thymeleaf template named add-css-js-demo.html in our resources/templates folder to use these styles:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Add CSS and JS to Thymeleaf</title>
    <link th:href="@{/css/main.css}" rel="stylesheet" />
    <script type="text/javascript" th:src="@{/js/actions.js}"></script>
    
</head>
<body>
    <h2>Style Heading H2</h2>
    <p>
        This is text on which we want to apply <strong>very special</strong> styling.
    </p>
    
    <button type="button" th:onclick="showAlert()">Show Alert</button>
    
</body>
</html>
```
We load the stylesheet using the link tag with Thymeleaf's special th:href attribute. 

If we run our application, we'll see that our styles have been applied:

## Using JavaScript

Next, we're going to learn how to add a JavaScript file to our Thymeleaf page.

Let's begin by adding some JavaScript to a file in src/main/resources/static/js/demo.js:
```javascript
function showAlert() {
    alert("The button was clicked!");
}
```
Then we hop back over to our Thymeleaf template and add a <script> tag that points to our JavaScript file:
```javascript
<script type="text/javascript" th:src="@{/js/demo.js}"></script>
```
Now, we call our method from our template:
```html
<button type="button" th:onclick="demo()">Show Alert</button>
```
When we run our application and click the Show Alert button, we'll see the alert window.
