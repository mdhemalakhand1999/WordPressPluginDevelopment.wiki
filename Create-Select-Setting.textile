<p>You can create select setting by this code:</p>
<pre><code>
/***
 * Create select into settings panel
 */

function ptc_create_country_settings() {
    add_settings_field('pqrc_country', 'Select Country', 'pqrc_country_callback', 'general');
    register_setting('general', 'pqrc_country', array('senitize_callback'=> 'esc_attr'));
}
add_action('admin_init', 'ptc_create_country_settings');

function pqrc_country_callback() {
    $selected_country = get_option('pqrc_country');
    $countries = array(
        'Bangladesh',
        'Africa',
        'Malaysia',
        'Maldives',
        'New York',
        'Netherland',
        'Australia'
    );
    printf("<select id='%s' name='%s'>", 'pqrc_country', 'pqrc_country');
    foreach($countries as $country) {
        $selected_country_selected = '';
        if($selected_country == $country) {
                $selected_country_selected = 'selected';
            }
            printf("<option value='%s' %s>%s</option>", $country, $selected_country_selected, $country);
        }
    echo '</select>';
}
</pre></code>

## Happy Coading