We can create nested shortcode by do_shortcode($content).
<br/>
Here is code:
<pre><code>
Examplee: [button2]Hello[button]Button[/button][/button2]
/**
 * Create a shortcode
 */
function shortcode_button_func($attributes, $content='') {
    $default = array(
        'url' => ''
    );
    $default_atts = shortcode_atts($default, $attributes);
    return sprintf('<a class="primary-btn" href="%s">%s</a>', $default_atts['url'], do_shortcode($content));
}
 add_shortcode('button2', 'shortcode_button_func');
</code></pre>

## Thats it. Congratulations! for create a nested shortcode.