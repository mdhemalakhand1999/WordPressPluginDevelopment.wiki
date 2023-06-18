You can set priority style/script using action priority.
<br/>Such as <code>add_action("wp_enqueue_scripts", array($this, "load_front_assets"), 20);</code><br/>
<p>This will load front assets at last. and if we reduce priority ( such as 5 ) our style will be at first position.
<br/>
Thats it! Thanks 