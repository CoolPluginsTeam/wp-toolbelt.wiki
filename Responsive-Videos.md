Ensure videos embedded in post content maintain a 16:9 aspect ratio.

If your theme supports _responsive-embeds_ and you use a responsive block then this the plugin will not resize that block.

## toolbelt_responsive_video_embed_html

If you want to wrap video content outside of the loop then you can call the `toolbelt_responsive_video_embed_html` function.

```php
echo toolbelt_responsive_video_embed_html( $video_html );
```