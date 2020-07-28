Add a social menu to your theme.

For this to work you should add a reference to the `toolbelt_social_menu` function. I would recommend something like:

```php
function my_social_menu() {
	if ( function_exists( 'toolbelt_social_menu' ) ) {
		toolbelt_social_menu();
	}
}
```