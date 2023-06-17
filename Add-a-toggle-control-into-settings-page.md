<p>To add toggle control first create folder assets->css and asests->js</p>
<p>then download plugin from <a herf="https://github.com/untsop/miniToggle.js">Here</a> and put file ( js and css ) into js and js directory <p>
<p>Now lets enqueue our essential css and js files:</p>
<pre><code>
/**
  * Load essential CSS and js files
*/
function pqrc_add_external_assets($screen) {
    echo $screen;
    if('options-general.php' == $screen) {
        wp_enqueue_style('minitoggle-css', plugin_dir_url(__FILE__).'assets/css/minitoggle.css', null, false);
        wp_enqueue_script('minitoggle-js', plugin_dir_url(__FILE__).'assets/js/minitoggle.js', array('jquery'),'1.0.0', true);
        wp_enqueue_script('main', plugin_dir_url(__FILE__).'assets/js/main.js', array('jquery'), time(), true);
    }
}
add_action("admin_enqueue_scripts", "pqrc_add_external_assets");

</pre></code>

<p>Now add settings into admin bar</p>
<pre><code>
/**
 * Add settings field into admin bar
 */
function pqrc_switcher_setting_field_func() {
    add_settings_field('pqrc_switcher', 'Switcher Control', 'pqrc_switcher_display_callback', 'general');
    register_setting('general', 'pqrc_switcher');
}
add_action('admin_init', 'pqrc_switcher_setting_field_func');
</code></pre>

<p>Now work with display output</p>
<pre><code>
/***
 * Display output
 */
function pqrc_switcher_display_callback() {
    $option = get_option('pqrc_switcher');
    echo '<div id="toggle1"></div>';
    echo '<input type="hidden" value="'.$option.'" name="pqrc_switcher" id="toggle_input" />';
}
</code></pre>

<p>Our main js will be: </p>
<pre><code>
;(function($) {
    $('#toggle1').minitoggle();
    $('#toggle1').on("toggle", function(e){
        if (e.isActive)
            $('#toggle_input').val(1);
        else
            $('#toggle_input').val(0);
    });
})(jQuery)
</pre></code>

## So! Here are complete code
<pre><code>
/**
  * Load essential CSS and js files
*/
function pqrc_add_external_assets($screen) {
    echo $screen;
    if('options-general.php' == $screen) {
        wp_enqueue_style('minitoggle-css', plugin_dir_url(__FILE__).'assets/css/minitoggle.css', null, false);
        wp_enqueue_script('minitoggle-js', plugin_dir_url(__FILE__).'assets/js/minitoggle.js', array('jquery'),'1.0.0', true);
        wp_enqueue_script('main', plugin_dir_url(__FILE__).'assets/js/main.js', array('jquery'), time(), true);
    }
}
add_action("admin_enqueue_scripts", "pqrc_add_external_assets");

/**
 * Add settings field into admin bar
 */
function pqrc_switcher_setting_field_func() {
    add_settings_field('pqrc_switcher', 'Switcher Control', 'pqrc_switcher_display_callback', 'general');
    register_setting('general', 'pqrc_switcher');
}
add_action('admin_init', 'pqrc_switcher_setting_field_func');

/***
 * Display output
 */
function pqrc_switcher_display_callback() {
    $option = get_option('pqrc_switcher');
    echo '<div id="toggle1"></div>';
    echo '<input type="hidden" value="'.$option.'" name="pqrc_switcher" id="toggle_input" />';
}

main.js:

;(function($) {
    $('#toggle1').minitoggle();
    $('#toggle1').on("toggle", function(e){
        if (e.isActive)
            $('#toggle_input').val(1);
        else
            $('#toggle_input').val(0);
    });
})(jQuery)
</code></pre>
Note: if plugin not works use old jquery<br/>
# Congratulations! Finally you've successfully created a switchable toggler into settings control.