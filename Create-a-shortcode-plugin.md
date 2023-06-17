In this tutorial we will create a simple shortCode plugin.
<br/>Here is code:
<pre><code>
/**
 * Create a shortcode
 */
function shortcode_button_func($attributes, $content) {
    return sprintf('<a class="primary-btn" href="%s">%s</a>', $attributes['url'], $content);
}
 add_shortcode('button2', 'shortcode_button_func');
</code></pre>
<br/>
Thats it. Congrats!