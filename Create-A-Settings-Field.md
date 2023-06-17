##Create A Settings Field
<p>Let's create a settings field in our general page ( settings->general )</p>

<p>we will use 'admin_init' hook for create our custom settings field.</p>
ok.<br/>
<p>So! for create a settings field We will use <code>add_settings_field(id, title, callback, page)</code> method.</p>
<p>After create settings field, then we need register these settings. So we will use <code>register_setting(option_group, option_name, args)</code></p>
<p>Now we will display our form using callback ( which we was initialized on add_settings_field.</p>
<b>Here is complete code: </b><br/>
<pre><code>
function ptc_admin_init() {
    add_settings_field('pqrc_height', __("Height"), 'pqrc_display_height', 'general');
    add_settings_field('pqrc_width', __("Width"), 'pqrc_display_width', 'general');

    register_setting('general', 'pqrc_height', array('sanitize_callback' => 'esc_attr'));
    register_setting('general', 'pqrc_width', array('sanitize_callback' => 'esc_attr'));
}

function pqrc_display_height() {
    $height = get_option("pqrc_height");
    printf("<input type='text' value='%s' name='%s' id='%s' />", $height, 'pqrc_height', 'pqrc_height');
}
function pqrc_display_width() {
    $width = get_option("pqrc_width");
    printf("<input type='text' value='%s' name='%s' id='%s' />", $width, 'pqrc_width', 'pqrc_width');
}
add_action("admin_init", "ptc_admin_init");
</code></pre>
## Retrieve data from settings field.
<p>Now, to retrieve our data we will use get_option() method.</p>
<p>here is code: </p>
<pre><code>
$height = get_option('pqrc_height');
$width = get_option('pqrc_width');
$height = $height ? $height: 150;
$width = $width ? $width: 150;
$qr_code_dimension = apply_filters("atc_qr_code_dimension", "{$height}x{$width}");
</pre></code>

# Congratulation
<p>Thats it. Congratulation for create your first settings field!</p>
<b>Happy Coading</b>