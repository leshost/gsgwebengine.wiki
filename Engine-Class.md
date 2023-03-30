# Methods:

## RandomString
Create random string with some length of 32 symbols:
```
echo $Engine->RandomString(32);
```

## VerifyGet
```
$Engine->VerifyGet
(
	array
	(
		array
		(
			'Name' => 'Key',
			'Rule' => '',
			'Match' => '',
			'Sense' => '',
			'Error' => 'Variable Key not found'
		)
	)
);
```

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

