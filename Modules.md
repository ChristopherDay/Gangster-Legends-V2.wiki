When creating a module all files relating to that module should be stored in `modules/installed/{moduleName}/`. Each module requires a `module.json` file, for more information on this file go [Here](https://github.com/ChristopherDay/Gangster-Legends-V2/wiki/moduleInfo). 

Within this folder you can also have the following files:

- `{moduleName}.inc.php` - This is the core controller file for your module, here you make your DB calls and send parameters to the templating engine so that they can be rendered on the page.
- `{moduleName}.tpl.php` - This file contains all templating elements for this module. This is used for the game and admin controllers. For more information on templating go [here](https://github.com/ChristopherDay/Gangster-Legends-V2/wiki/templating)
- `{moduleName}.admin.php` - This is like `{moduleName}.inc.php`  but this determines what the admin can edit for this module 
- `{moduleName}.hooks.php` - This file is called on every page load, here you register any hooks your module wants to use.
- `{moduleName}.styles.css` - This file contains any custom CSS code that you want to be included when this module is loaded.
- `{moduleName}.script.js` - This file contains any custom JavaScript code that you want to be included when this module is loaded.
- `schema.sql` - This file should contain any SQL code that this module requires, this is run when the module is installed.

### Example of module functionality

```php
<?php

    class yourCustomModule extends module {
        
        public $allowedMethods = array(
            'someGetVar'=>array('type'=>'get')
        );
        
        public function constructModule() {
            
        }

        public function method_doSomething() {

            $id = $this->methodData->someGetVar;

        }
        
    }

?>
```

The module functionality **must** have the constructModule function defined, this is called when the module is loaded and should be used to build the html for the module. 

### Module Methods

If you want the module to do something (for example commit a crime) you need to make a function called method_{methodName}. If the GET variable `action` id detected in the address bar the method with that name will be run automaticly i.e. if the url was `?page=crime&action=commit&id=1` the script will see if there is a function called `method_commit` if it exists it will run that function.

When a `method_*` method is called the module will then run the `constructModule()` function after for example if you had a bank module the `constructModule()` would build the page data. If the user then wanted to withdraw money the system would call `method_withdraw()` in here you would alter the user table and update the money in hand/in the bank. The system would then call `constructFunction()` to display the update information on the screen.

If you don't want to call the `constructModul()` function after you have ran your method you can do that by setting `$this->construct` to `false` for example:-

```php
<?php
    class testModule extends module {
		public $allowedMethods = array();
    	
    	public function constructModule() {
        	$this->html .= $this->page->buildElement("userMoney", array(
            	"money" => $this->user->info->US_money
            ));    
        }

        public function method_showOnlyPoints() {
            $this->construct = false;
            $this->html .= $this->page->buildElement("userPoints", array(
            	"points" => $this->user->info->US_points
            ));    
        }
	}
```

### Method Data

Rather then use `$_GET` and `$_POST` the script uses `$this->methodData->{variable}` these have to be registered at the start of the script by defining the `public $allowedMethods` variable. When defining your methods you need to do it in this format 

```php
public $allowedMethods = array(
    // $_POST["firstAllowedKey"] becomes $this->methodData->firstAllowedKey
    'firstAllowedKey'	=> array('type'=>'post'),
    
    // $_GET["secondKey"] becomes $this->methodData->secondKey
    'secondKey'			=> array('type'=>'get') 	
    
);
```

Once you have defined the allowed methods they will be available to use in `$this->methodData`.

_The `action` method is pre-defined so you don't need to define it on every page._