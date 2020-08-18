Replace Gravatar images with an automatically generated profile image. This image will be consistent any site that uses this extension.

## Why replave Gravatar?

Gravatar is a third party service run by Automattic. Loading any content from a third party means that you could be leaking data. Currently I have no reason to believe Automattic/ Gravatar are tracking users movement across the web, but it's absolutely possible that they could do this.

In addition by using a third parties content they have the ability to place cookies on your site. This could also be a privacy violation, and means you would need to display a cookie banner.

Relying on a third party can be dangerous. If the service closes, or breaks, or is hacked, then it could disrupt your website.

Finally, every time you load an image it slows down your site a little. Loading an image from a third party website slows it even more. Gravatar is highly optimised, but it's still a problem. By shifting the avatar generation to the browser the download speed issues are eliminated. Toolbelt avatars are fast!

## Theme Support

Since the avatars are displayed as canvases, themes may need to ensure the code displays things appropriately.