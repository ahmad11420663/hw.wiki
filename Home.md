<!DOCTYPE html>
<html>
<head>

</head>
<body>

<form name="myForm" action="/action_page.php" onsubmit="return validateForm()" method="post" >

First Name: <input type="text" name="firstname" pattern="[A-Za-z]{0-10}" required><br>
<hr>

Last Name: <input type="text" name="lastname" pattern="[A-Za-z]{0-10}" required>
<br><hr>

Password: <input type="password" name="password"  pattern="(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}" title="Must contain at least one number and one uppercase and lowercase letter, and at least 8 or more characters" required>
<br>

<hr>

E-mail: <input type="text" name="email" pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,3}$">
<br>
<hr>
Gender: Male <input type="radio" name="Gender" >
  Female  <input type="radio" name="Gender">
<br><hr>

phone: <input type="text" name="phoneNO" pattern="[0-9]{9}"  maxlength="9" max="9" >
<br><hr>

mobile:  <input type="text" name="mobileNO" pattern="[0-9]{10}"  maxlength="10" required max="10">
<br><hr>



<br>

<input type="submit" value="Submit">
</form>

</body>
</html>