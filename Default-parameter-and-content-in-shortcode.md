We can use shortcode_atts() function for set default attributes in shortcode.
<br/>
Shortcode: [button2 url=#]Buy Now[/button2]
<br/>
Here is compelte demo:
<pre><code>
/**
 * Create a shortcode
 */
function shortcode_button_func($attributes, $content='') {
    $default = array(
        'url' => ''
    );
    $default_atts = shortcode_atts($default, $attributes);
    return sprintf('<a class="primary-btn" href="%s">%s</a>', $default_atts['url'], $content);
}
 add_shortcode('button2', 'shortcode_button_func');
</code></pre>
<br/>
Thats it! Happy coading