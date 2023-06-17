For Load plugin textdomain, you need this.
* function wordcount_plugins_loaded() {
*     load_plugin_textdomain('wordcount', false, __FILE__.'/languages');
* }
* add_action('plugins_loaded', 'wordcount_plugins_loaded');