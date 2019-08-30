Toolbelt adds a simple cookie banner to your site.

This will show for visitors until they press the small cross dismissing the banner. It will then use a cookie that lasts for 365 days to hide the banner.

If you have setup a privacy policy page in your site settings then the Cookie Banner module will link to it.

## Actions

### toolbelt_cookies_accepted

The `toolbelt_cookies_accepted` action should contain javascript code that will be executed when the cookie banner is accepted. If the banner is not accepted it will be ignored.

```
function my_cookies_accepted() {
// Output javascript. The script tags will be added through the plugin so don't add them.
?>
console.log( 'cookies accepted' );
<?php
}
add_action( 'toolbelt_cookies_accepted', 'my_cookies_accepted' );
```

## Close, Accept, Decline

By default the banner displays a close button to close the banner, this simply dismisses the banner. If the `toolbelt_cookies_accepted` action has functions assigned then the buttons will switch automatically to 'accept' and 'decline'.

## Filters

You can filter the message with the filter `tb_cookie_message`.

```
function my_cookie_banner_message( $message ) {
    return 'My site uses cookies!';
}
add_filter( 'tb_cookie_message', 'my_cookie_banner_message' );
```