<pre><code>/**
 * Add thumbnail Title
 */
function cd_add_post_thumbnail_column($column) {
    $column['thumbnail'] = "Thumbnail";
    return $column;
}
add_filter("manage_pages_columns", "cd_add_post_thumbnail_column");


/**
 * Add thumbnail data
 */

function cd_add_thumbnail_data($column, $post_id) {
    if('thumbnail' == $column) {
        $thumbnail = get_the_post_thumbnail($post_id, array(100, 100));
        echo $thumbnail;
    }
}
add_action("manage_pages_custom_column", "cd_add_thumbnail_data", 10, 2);
</code></pre>