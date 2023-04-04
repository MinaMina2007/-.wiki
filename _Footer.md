<!DOCTYPE html>
<html>
<head>
	<title>صفحة محمية بكلمة مرور</title>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<style>
		.container {
			max-width: 400px;
			margin: 0 auto;
			text-align: center;
		}

		input[type=password] {
			padding: 10px;
			font-size: 16px;
			border-radius: 5px;
			border: none;
			box-shadow: 0 0 5px #ccc;
		}

		input[type=submit] {
			background-color: #4CAF50;
			color: white;
			padding: 10px 20px;
			border-radius: 5px;
			border: none;
			cursor: pointer;
			transition: background-color 0.3s ease;
		}

		input[type=submit]:hover {
			background-color: #3e8e41;
		}
	</style>
</head>
<body>
	<div class="container">
		<h1>صفحة محمية بكلمة مرور</h1>
		<form>
			<label for="password">كلمة المرور:</label>
			<input type="password" id="password" name="password" required>
			<br><br>
			<input type="submit" value="دخول">
		</form>
	</div>

	<script>
		document.querySelector("form").addEventListener("submit", function(event) {
			event.preventDefault();
			var password = document.getElementById("password").value;
			if (password === "mypassword") { // تغيير "mypassword" إلى كلمة المرور الخاصة بك
				window.location.href = "page2.html"; // تغيير "page2.html" إلى اسم الصفحة التي تريد الوصول إليها بعد الدخول
			} else {
				alert("كلمة المرور غير صحيحة!");
			}
		});
	</script>
</body>
</html>
