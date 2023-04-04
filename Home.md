<!DOCTYPE html>
<html>
<head>
	<title>صفحة الدخول</title>
</head>
<body>
	<h2>الرجاء إدخال كلمة المرور:</h2>
	<form method="post" action="login.php">
		<label for="password">كلمة المرور:</label>
		<input type="password" name="password" id="password">
		<input type="submit" value="دخول">
	</form>
</body>
</html>
<?php
// تحديد كلمة المرور المسموح بها للوصول إلى المحتوى
$allowed_password = 'mypassword';

// تحقق من إدخال كلمة المرور من المستخدم
if (isset($_POST['password']) && $_POST['password'] === $allowed_password) {
	// كلمة المرور صحيحة، تمرير المستخدم إلى صفحة المحتوى
	header('Location: content.php');
	exit;
} else {
	// كلمة المرور غير صح
