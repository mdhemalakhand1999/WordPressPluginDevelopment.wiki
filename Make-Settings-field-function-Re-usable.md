<p>We can create one function and use multi-time for diffrent settings field.</p>
<p>For that, We will pass argument using add_settings_field(id, title, callback, page, section, args)</p>
<p>Here is complete example: </p>
<pre><code>
function ptc_admin_init() {
    add_settings_field('pqrc_height', __("Height"), 'pqrc_display_func', 'general', 'pqrc_section', array('pqrc_height'));
    add_settings_field('pqrc_width', __("Width"), 'pqrc_display_func', 'general', 'pqrc_section', array('pqrc_width'));
}
add_action("admin_init", "ptc_admin_init");
function pqrc_display_func($args) {
    $height = get_option($args[0]);
    printf("<input type='text' value='%s' name='%s' id='%s' />", $height, $args[0], $args[0]);
}
</code></pre>
<p>here we have used one function named "pqrc_display_func" and detect by its arguments.</p>
## Congratulations! For step up one level.
Keep coading