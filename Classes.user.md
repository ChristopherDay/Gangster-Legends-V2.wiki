### How to call user
`<?php
    // You can use the folowing code to get information on the user

    $userOneID = 1;
    $userTwoID = NULL;
    $userTwoName = 'Admim';
    $user1 = new user($userOneID);
    $user2 = new user($userTwoID, $userTwoName);

?>`

You can pass the class either a username or a user ID and it will return the correct information.