**newUserRevive**
This is run from the `dead` module and is called when a user is dead and creates a new account

```php
new Hook("newUserRevive", function ($info) {
  $old = new User($info["old"]);
  $new = new User($info["new"]);
  $new->set("US_points", $old->info->US_points);
  $old->set("US_points", 0);
});
```

**gangPermission**
This hook returns a list of user permissions that gang leaders can give to their members

```php
new hook("gangPermission", function ($user) {
  return array(
    "name" => "Simple Title", 
    "description" => "A description of what the user can do", 
    "key" => "uniqueKey"
  );
});

$g = new Gang($this->user->US_gang);
if ($g->can("uniqueKey")) {
  echo 'do something';
}
```

**profileLink**
This lets you add a link to members profiles

```php
new hook("profileLink", function ($profile) {
  global $user;
  return array(
    "url" => "?page=murder&user=" . $profile->info->US_id, 
    "text" => "Murder"
  );
});
```

**profileStat**
This lets you add a statistic to the users profile

```php
new hook("profileStat", function ($profile) {
  global $user;
  if ($user->id == $profile->info->U_id) {
    return array(
      "stat" => profile->info->US_kills, 
      "text" => "Kills"
    );
  }
});
```