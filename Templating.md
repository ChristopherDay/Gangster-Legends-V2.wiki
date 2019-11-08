# GL Script Templating Engine

### Getting Started

Each template file should contain a PHP class that extends the `template` class. Within that class you define your template objects like so:

```php
<?php
    class exampleTemplate extends template {
        public $exampleTemplateObject = '{foo} {bar}';
    }
?>
```

This is then ready to use within your module. To do this you use `$this->page->buildElement("template object", array( ... ));`. The first parameter is the template object that you want to build and the second parameter contains the variables to be inserted into the template object.

```php 
echo $this->page->buildElement("exampletemplateObject", array(
    "foo" => "Hello", 
    "foo" => "world"
));

// Outputs:
// Hello world

```

### Template Variables

The templating engine can handle simple variables names as well as nested variable names, an example of this is:

```php
<?php
    class exampleTemplate extends template {
        public $exampleTemplateObject = 'Welcome back to {gameName} {user.name} {user.surname}';
    }
?>
```

Output:

```php
echo $this->page->buildElement("exampletemplateObject", array(
    "gameName" => "GL V2", 
    "user" => array(
        "name" => "Chris",
        "surname" => "Day"
    )
));

// Outputs:
// Welcome back to GL V2 Chris Day
```

### Variable formatting

By default any variables using the basic `{...}` syntax are HTML-escaped, if you need to return HTML code you use this syntax `<{...}>`.  There is also support to automatically convert BBCode to HTML (the variable is first HTML-Escaped and then converted to BBCode).

#### HTML Variables

```php
<?php
    class exampleTemplate extends template {
        public $exampleTemplateObject = '{html} <{html}>';
    }
?>
```

Output:

```php
echo $this->page->buildElement("exampletemplateObject", array(
    "html" => "<strong>Hello</strong>"
));

// Outputs:
// &lt;strong&gt;Hello&lt;strong&gt; <strong>Hello</strong>
```

#### BBCode Output

```php
<?php
    class exampleTemplate extends template {
        public $exampleTemplateObject = '
        	Bad: [{bad_bbcode}] 
        	Good: [{good_bbcode}]
        ';
    }
?>
```

Output:

```php
echo $this->page->buildElement("exampletemplateObject", array(
    "bad_bbcode" => "[b]<em>Hello</em>[b]",
    "good_bbcode" => "[b][i]Hello[/i][b]"
));

// Outputs:
// Bad: <strong>&lt;em&gt;Hello&lt;em&gt;</strong>
// Good: <strong><em>Hello</em></strong>
```

_For a list of bb codes visit: http://nbbc.sourceforge.net/readme.php?page=bbc_


### Conditionals

Within the templating engine you can use basic conditionals, currently supported is `{#if ...}` and `{#unless ...}`.

```php
 <?php
    class exampleTemplate extends template {
        public $exampleTemplateObject = '
        	{#if loggedin}
        		Welcome Back
        	{/if}
        	{#unless loggedin}
        		You need to be logged in to view this page
            {/unless}
        ';
    }
?>

```

Output:

```php
echo $this->page->buildElement("exampletemplateObject", array("loggedin" => true));
// Outputs:
// Welcome back

echo $this->page->buildElement("exampletemplateObject", array("loggedin" => false));
// Outputs:
// You need to be logged in to view this page
```

### Loops

You can also loop through arrays using the `{#each ...}` parameter.

```php
 <?php
    class exampleTemplate extends template {
        public $exampleTemplateObject = '
        <ul>
        	{#each users}
        		<li>{name}</li>
        	{/each}
        </ul>
        ';
    }
?>

```

Output:

```php
echo $this->page->buildElement("exampletemplateObject", array(
    "users" => array(
    	array( "name" => "User 1"),
    	array( "name" => "User 2"),
    	array( "name" => "User 3")
    )
));
// Outputs:
/*
	<ul>
		<li>User 1</li>
		<li>User 2</li>
		<li>User 3</li>
	</ul>
*/
```

