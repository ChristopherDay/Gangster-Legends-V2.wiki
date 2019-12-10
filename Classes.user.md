### How to call user

 ```php5
<?php    
    // Find user by user ID
    $userID = 1;
    $user = new user($userID);
	debug($user);

	// Find user by username
	$userName = "Admin";
    $user2 = new user(null, $userName);
    debug($user);

?>
 ```


You can pass the class either a username or a user ID and it will return the correct information.

### Methods

##### `$user->set($stat, $value)`

This function allows you to easily alter the `users` and `userStats` table without writing SQL queries, it will also update the `$user->info` object so the data is updated everywhere. 

**`$stat`** should be the name of the database column you want to update i.e. `US_money`, `U_password`, `US_exp` etc ...

**`$value`** is what you want to set the value to. If you wanted to set the users money to 0 you would do the following. 

```php
$user = new User(10);
$user->set("US_money", 0);
```

##### `$user->add($stat, $value)`

The same as `$user->set()$stat, $value` but it will add the `$value` to the existing database record, if the  user with ID 10 already had $1,000 and you ran the code below the user would have $1,500

```php
$user = new User(10);
$user->add("US_money", 500);
```

##### `$user->subtract($stat, $value)`

The same as `$user->add()$stat, $value` but it will subtract the `$value` to the existing database record, if the  user with ID 10 already had $1,000 and you ran the code below the user would have $500

```php
$user = new User(10);
$user->subtract("US_money", 500);
```

##### `$user->checkTimer($timer)`

This function will return `true`  if the timer has expired or `false` if it is still active.

##### `$user->getTimer($timer, $make = true)`

This function returns the timestamp of the selected timer, if `$make` is set it will create a timer that expired 1 second ago,  if you no not want to automatically make the timer set `$make` to false.

##### `$user->updateTimer($timer, $time, $add = false)`

This function will update a timer to the value of `$time` 

```php
$user = new User(1);
$user->updateTimer("testTimer", 946684800); // 2000-01-01 00:00:00
$user->updateTimer("testTimer", 60, true); // Sets the timer to 60 seconds into the future
```

If `$add` is set to trute the value of `$time` is added to the current timestamp.

##### `$user->newNotification($notificationHTML)`

This function will send a notification to the user, this can be HTML code so we do not advise you use user input data here.

##### `$user->makeUser($username, $email, $password, $userLevel = 1, $userStatus = 1)`

This function will make a new user with the details provided, this function will create all of the required database records and run the  [New User](https://github.com/ChristopherDay/Gangster-Legends-V2/wiki/Hooks#newUser) hook. You need to send a plain text password to this function as the function will salt and encrypt the password for you using `sha256` encryption.

##### `$user->encrypt($str)`

This function will return an encrypted string using `sha256` if you want to change your in game encryption you need to do it here, but if you change it after install all current accounts will not be accessible.

##### `$user->getProfilePicture()`

This function gets the URL of the users profile picture, this function checks that the image is a file before displaying it.

##### `$user->logout()`

This function logs the current user out.

##### `$user->getMoneyRank() ` and `$user->getRank()`

This function returns an object with the users rank or money rank this will be the record within the `ranks` database table.

##### `$user->getGang()`

This function will return an array with the users gang `id` and `name`

##### `$user->getWeapon()` and `$user->getArmor()`

This function will return an object containing the item the user has equipped, this will be the database record in the `items` table

##### `$user->getLocation()`

This function will return an object containing the location the user is in, this will be the database record in the `locations` table

 