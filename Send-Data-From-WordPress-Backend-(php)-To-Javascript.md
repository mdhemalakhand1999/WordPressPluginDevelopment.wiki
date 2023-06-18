<p>We can send data from php to js using <code>wp_localize_script(handle, variable_name, data)</code></p>
<p>Here is complete code: </p><br/>
<pre><code><?php
class AssetsNinja {
    public function __construct() {
        add_action("wp_enqueue_scripts", array($this, "load_front_assets"));
    }
    function load_front_assets() {
        wp_enqueue_script('asn-main-js', ASN_PUBLIC_ASSETS.'js/main.js', array('jquery'), $this->version, true);
        $data = [
            'name' => 'MD hemal akhand',
            'email' => 'hemalrika@gmail.com'
        ];
        wp_localize_script('asn-main-js', 'maindata', $data);
    }
}
new AssetsNinja();

// main.js
console.log("name: "+maindata.name);
console.log("email: "+maindata.email);
</code></pre><br/>
<p>That's it! Congrats for send data wordPress backend(php) to Javascript.</p>