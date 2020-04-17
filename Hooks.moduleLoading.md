**deadPage**
Change the module that is displayed when the user is dead

```php
new Hook("deadPage", function () { return "murdered"; });
```

**bannedPage**
Change the module that is displayed when the user is banned

```php
new Hook("bannedPage", function () { return "yourBanned"; });
```

**jailPage**
Change the module that is displayed when the user is in jain

```php
new Hook("jailPage", function () { return "prison"; });
```

**moduleLoad**
Change the loaded module dynamicly

```php
new Hook("moduleLoad", function ($moduleToLoad) {
  /* If the user goes to the kill module this will load the murder module */
  if ($moduleToLoad == "kill") return "murder"; 
  /* always return the $moduleToLoad if you do not need to change the module */
  return $moduleToLoad;
});
```