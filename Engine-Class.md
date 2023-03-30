# Engine Class

Methods:

CheckClause

RandomString

VerifyGet

## VerifyPost
```
$Engine->VerifyPost
(
	array
	(
		array
		(
			'Name' => 'Name',
			'Rule' => '',
			'Match' => '',
			'Sense' => '',
			'Error' => 'Name variable not found'
		),
		array
		(
			'Name' => 'Text',
			'Rule' => 'isset',
			'Match' => '',
			'Sense' => '',
			'Error' => 'Text variable not isset'
		),
		array
		(
			'Name' => 'Email',
			'Rule' => 'regexp',
			'Match' => 'email',
			'Sense' => '',
			'Error' => 'Email variable incorrect'
		)
	)
);
```
SignIn

SignUp

ForgotPassword

PasswordRestore

## Error
Create error message:
```
if(!isset($_GET['id']))
{
	$Error->Message('Get variable not found');
}
```
Run code only if no errors:
```
if($Error->State)
{
	// Code that run if no errors
}
```

