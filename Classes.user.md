### How to call user

 ```php5
<?php    
    $userOneID = 1;
    $userTwoID = NULL;
    $userTwoName = 'Admim';

    $user1 = new user($userOneID);
    $user2 = new user($userTwoID, $userTwoName);

    print_r($user1);
    print_r($user2);

?>
```


You can pass the class either a username or a user ID and it will return the correct information.