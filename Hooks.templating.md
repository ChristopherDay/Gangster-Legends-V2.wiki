**Menu Hooks**
The following hooks are available to add items to the menu

- actionMenu
- locationMenu
- accountMenu
- killMenu
- casinoMenu
- pointsMenu
- gangMenu

```php
new hook("killMenu", function () {
	return array(
  	"url" => "?page=murder", 
    "text" => "Murder"
  );
});
```

**menus**
This hook allows you to edit any of the menus

```php
new Hook("menus", function ($menus) {
  global $user;
  /* Hide menus if the user is dead */
  if ($user && $user->info->U_status == 0) {
    return array();
  }  
});
```

**customMenus**
This hook allows you to make a custom menu

```php
new hook("customMenus", function ($user) {
    return array(
      "title" => "Chat", 
      "items" => array(
      	array(
  				"url" => "?page=discord", 
			    "text" => "Discord"
  			),
      	array(
  				"url" => "?page=irc", 
			    "text" => "IRC"
  			)
      ),
      "sort" => 1000
    );
});
```

**alterGlobalTemplate**
This allows you to alter global templates

```php
new Hook("alterGlobalTemplate", function ($template) {
  $template->error = "<strong>ERROR:</strong> <{text}>";
});
```

**customSmiley**
This allows you to add custom smileys

```php
new Hook("customSmiley", function () {
  return array(
  	"code" => "-_-", 
    "img" => "path/to/image.png"
  );
});
```

**alterModuleTemplate**
This allows you to edit any module template and the contents of its data

```php
new Hook("alterModuleTemplate", function ($template) {
  if ($template["templateName"] == 'jailUsers') {
    $template["items"]["hello"] = "World";
    $template["html"] = "{hello}" . $template["html"];
  }
  return $template;
});
```