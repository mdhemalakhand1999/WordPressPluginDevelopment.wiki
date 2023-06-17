<p>In this article, we will discuss about how create a section and add settings field inside this.</p>
<p>So! let's get started.</p>
## create a section
<p>For create a section, we will use <code>add_settings_section(id, title, callback, page)</code></p>
<p>And after that we will insert settings into this section using <code>add_settings_field(id, title, callback, page, section)</code></p>

<p>Here are detailed code: </p>
<pre>
<code>
ffunction ptc_admin_init() {
    add_settings_section('pqrc_section', __('QR Code Scanner', 'ptc'), 'pqrc_callback', 'general');

    add_settings_field('pqrc_height', __("Height"), 'pqrc_display_height', 'general', 'pqrc_section');
    add_settings_field('pqrc_width', __("Width"), 'pqrc_display_width', 'general', 'pqrc_section');

    register_setting('general', 'pqrc_height', array('sanitize_callback' => 'esc_attr'));
    register_setting('general', 'pqrc_width', array('sanitize_callback' => 'esc_attr'));
}
add_action("admin_init", "ptc_admin_init");
function pqrc_callback() {
    echo '<p>This is a post to qrcode scanner Description</p>';
}
function pqrc_display_height() {
    $height = get_option("pqrc_height");
    printf("<input type='text' value='%s' name='%s' id='%s' />", $height, 'pqrc_height', 'pqrc_height');
}
function pqrc_display_width() {
    $width = get_option("pqrc_width");
    printf("<input type='text' value='%s' name='%s' id='%s' />", $width, 'pqrc_width', 'pqrc_width');
}

</code>
</pre>