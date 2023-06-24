<p>Here is code</p>
<pre><code><?php
/*
Plugin Name: Our Metabox
Plugin URI:
Description: Metabox API Demo
Version: 1.0
Author: LWHH
Author URI:
License: GPLv2 or later
Text Domain: our-metabox
Domain Path: /languages/
*/

class OurMetabox {
	public function __construct() {
		add_action( 'admin_enqueue_scripts', array( $this, 'omb_admin_assets' ) );
		add_filter('user_contactmethods',array($this,'omb_user_contact_methods'));
	}

	function omb_user_contact_methods($methods){
		$methods['facebook'] = __('Facebook','our-metabox');
		$methods['linkedin'] = __('Linked In','our-metabox');
		$methods['twitter'] = __('Twitter','our-metabox');
		return $methods;
	}

}

new OurMetabox();
</pre></code>