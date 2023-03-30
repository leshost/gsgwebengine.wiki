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

Error


