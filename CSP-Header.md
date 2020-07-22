This module adds _Content Security Policy_ headers into your site's responses. CSP is used by web browsers to validate what resources it should allow to be loaded from the site.

Depending on what options you configure, this can help prevent malicious files or scripts that have been uploaded by users from executing XSS attacks and more.

## What does it look like?

A typical (restrictive) CSP would look like this:

`Content-Security-Policy: default-src 'none'; script-src 'self'; img-src data: 'self'; style-src 'self' 'unsafe-inline'; font-src data: 'self'; object-src data:; base-uri 'none'; form-action 'none'; worker-src 'self'; connect-src 'self'; manifest-src 'self'`

or a much more permissive option would be something like this:

`default-src https:; upgrade-insecure-requests; block-all-mixed-content;`

## How do you configure this?

By default, the Toolbelt CSP module configures a permissive CSP that mirrors the second example, above. This doesn't do much to protect your users or your site, but has less chance of breaking things. To configure a more restrictive policy, you'll want to [evaluate resources loaded on your site][csp-eval]. Once you have a list of resources you want to permit, you can begin configuring your options by either [reading the documentation on Content-Security-Policy][moz-csp], or by [using a CSP builder][csp-builder]. Ideally both.

Once you have a configuration you are comfortable implementing, you can apply a WordPress filter to `toolbelt_csp_policy`. Like so:

```php
function my_csp_policy() {
    return array(
        'report-only' => TRUE,
        'default-src' => "'self'",
        'img-src' => array(
            "'self'",
            'some.cdnprovider.tld'        
        ),
        'style-src' => array(
            "'self'",
            "'unsafe-inline'",
        ),
        'script-src' => array(
            "'self'",
            "'unsafe-inline'"
        ),
        'font-src' => array(
            "'self'",
            "'data:'"
        )
    );
}

add_filter('toolbelt_csp_policy', 'my_csp_policy');
```

## Why Arrays? CSP is a String!

An array allows a much more organized method for building the rules to send to the client. We could just allow you to pass a string to the function however it would be more difficult to parse for validity.

[csp-eval]:https://shivering-isles.com/self-isolate-your-website
[moz-csp]:https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
[csp-builder]:https://report-uri.com/home/generate