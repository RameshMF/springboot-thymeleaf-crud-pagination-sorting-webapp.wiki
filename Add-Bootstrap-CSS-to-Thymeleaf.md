In this tutorial, we will learn:
* How to add bootstrap CSS file to Thymeleaf template 
* How to use bootstrap case classes in Thymeleaf template

There are two ways we can add bootstrap CSS file to Thymeleaf template:
1. Using bootstrap CSS CDN remote links
2. Downloading Bootstrap CSS file locally, add to project and finally add a file path to Thymeleaf template
# Using bootstrap CSS CDN Remote Link
Get bootstrap CSS CDN remote link from here at https://getbootstrap.com/docs/4.1/getting-started/introduction.

For example, add bootstrap CSS CDN link to HTML file like:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="ISO-8859-1">
<title>Add Bootstrap to Thymeleaf</title>
<link rel="stylesheet"
	href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css"
	integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO"
	crossorigin="anonymous">
</head>
<body>
	<div class="container">
		<div class="row">
			<table class="table table-responsive table-bordered table-striped">
				<thead>
					<tr>
						<th>Employee First Name</th>
						<th>Employee Last Name</th>
						<th>Employee Email</th>
					</tr>
				</thead>
				<tbody>
					<tr th:each="employee : ${employees}">
						<td th:text="${employee.firstName}"></td>
						<td th:text="${employee.lastName}"></td>
						<td th:text="${employee.email}"></td>
					</tr>
				</tbody>
			</table>
		</div>
	</div>
</body>
</html>
```
## Add Local Bootstrap CSS File to Thymeleaf
We can download bootstrap css library from here at https://getbootstrap.com/docs/4.1/getting-started/download.

Copy-paste this bootstrap CSS file into static/css folder like:

Let's go back to Thymeleaf template and add a <link> tag that points to our bootstrap CSS file:
```html
<link th:href = "@{/css/bootstrap.min.css}" rel="stylesheet">
```
Below code snippet shows how to add bootstrap css file and how to use css classes in HTML:
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="ISO-8859-1">
<title>Add Bootstrap to Thymeleaf</title>
<link th:href = "@{/css/bootstrap.min.css}" rel="stylesheet">
</head>
<body>
	<div class = "container">
		<div class = "row">
				<table class = "table table-responsive table-bordered table-striped">
					<thead>
						<tr>
							<th> Employee First Name</th>
							<th> Employee Last Name</th>
							<th> Employee Email</th>
						</tr>
					</thead>
					<tbody>
					<tr th:each="employee : ${employees}">
						<td th:text="${employee.firstName}"></td>
						<td th:text="${employee.lastName}"></td>
						<td th:text="${employee.email}"></td>
					</tr>
				</tbody>
				</table>
		</div>
	</div>
</body>
</html>
```


