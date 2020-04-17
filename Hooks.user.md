**newUser**
Called when a user signs up

```php
new Hook("newUser", function ($userID) {
  $user = new User($userID);
  $user->newNotification("Welcome to the game!");
});
```

**userInformation**
This is run as user items are bound to the template

```php
new Hook("userInformation", function ($user) {
  global $page;
  $page->addToTemplate("will", $user->info->US_will);
});
```

**rankUp**
The user has just ranked up

```php
new Hook("rankUp", function ($info) {
  debug($info["user"]); // User ID
  debug($info["rank"]); // Rank ID
});
```

**userTimerUpdated**
A timer has just been updated for this user

```php
new Hook("userTimerUpdated", function ($info) {
  debug($info["timer"]); // The timer that was updated
  debug($info["time"]); // The new time
  debug($info["user"]); // The user ID
});
```

**joinGang**
The user has just joined a gang

```php
new Hook("joinGang", function ($user) {
  $user->newNotification("You just joined a gang");
});
```

**userKilled**
This is run when a user has killed another user

```php
new Hook("userKilled", function ($info) {
  $info["shooter"]->newNotification("You just shot someone!");
  $info["killed"]->newNotification("You just got shot by someone!");
});
```