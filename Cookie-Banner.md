Toolbelt adds a simple cookie banner to your site.

This will show for visitors until they press the small cross dismissing the banner. It will then use a cookie that lasts for 365 days to hide the banner.

If you have setup a privacy policy page in your site settings then the Cookie Banner module will link to it.

# Filters

You can filter the message with the filter `tb_cookie_message`.

```
function my_cookie_banner_message( $message ) {
return 'My site uses cookies!';
}
add_filter( 'tb_cookie_message', 'my_cookie_banner_message' );
```