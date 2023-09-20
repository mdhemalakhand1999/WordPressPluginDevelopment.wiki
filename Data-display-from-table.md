<pre><code>
// ২৪.৪ - টেবিল থেকে ডেটা নিয়ে ডিসপ্লে করা
add_action("admin_menu", function() {
    add_menu_page("DB Demo", "DB Demo", "manage_options", "dbdemo", "dbdemo_admin_page");
});
function dbdemo_admin_page() {
    global $wpdb;
    $table_name = $wpdb->prefix. "persons";
    echo "<h2>DB Demo</h2>";
    $id = $_GET['pid'] ?? 0;
    $id = sanitize_key($id);
    if($id) {
        $result = $wpdb->get_row("SELECT * FROM {$table_name} WHERE id='{$id}'");
        if($result) {
            echo "Name: ". $result->name. "<br/>";
            echo "Email: ". $result->email. "<br/>";
        }
    }
}</code></pre>