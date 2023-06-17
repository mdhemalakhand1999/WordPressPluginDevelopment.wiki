<p>In this article, we will discuss about how create a section and add settings field inside this.</p>
<p>So! let's get started.</p>
## create a section
<p>For create a section, we will use <code>add_settings_section(id, title, callback, page)</code></p>
<p>And after that we will insert settings into this section using <code>add_settings_field(id, title, callback, page, section)</code></p>

<p>Here are detailed code: </p>
<pre>
<code>
function ptc_admin_init() {
    add_settings_section('pqrc_section', __('QR Code Scanner', 'ptc'), 'pqrc_callback', 'general');
    add_settings_field('pqrc_height', __("Height"), 'pqrc_display_height', 'general', 'pqrc_section');
}
add_action("admin_init", "ptc_admin_init");
</code>
</pre>