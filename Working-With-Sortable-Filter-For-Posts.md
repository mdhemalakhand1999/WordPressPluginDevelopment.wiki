<pre><code>
/**
 * Lets create a select form for sort data on post
 */

 function coldemo_filter() {
	if ( isset( $_GET['post_type'] ) && $_GET['post_type'] != 'post' ) { //display only on posts page
		return;
	}
	$filter_value = isset( $_GET['DEMOFILTER'] ) ? $_GET['DEMOFILTER'] : '';
	$values       = array(
		'0' => __( 'Select Status', 'column_demo' ),
		'1' => __( 'Some Posts', 'column_demo' ),
		'2' => __( 'Some Posts++', 'column_demo' ),
	);
	?>
    <select name="DEMOFILTER">
		<?php
		foreach ( $values as $key => $value ) {
			printf( "<option value='%s' %s>%s</option>", $key,
				$key == $filter_value ? "selected = 'selected'" : '',
				$value
			);
		}
		?>
    </select>
	<?php
}

add_action( 'restrict_manage_posts', 'coldemo_filter' );



/**
 * Let's create a sortable functionality
 */
function coldemo_filter_data( $wpquery ) {
	if ( ! is_admin() ) {
		return;
	}

	$filter_value = isset( $_GET['DEMOFILTER'] ) ? $_GET['DEMOFILTER'] : '';
	if ( '1' == $filter_value ) {
		$wpquery->set( 'post__in', array( 163, 150, 51 ) );
	} else if ( '2' == $filter_value ) {
		$wpquery->set( 'post__in', array( 1788, 1784, 1787 ) );
	}


}

add_action( 'pre_get_posts', 'coldemo_filter_data' );




/**
 * Let's create another filter for thumbnail ( has thumbnail, no thumbnail)
 */

 function coldemo_thumbnail_filter() {
	if ( isset( $_GET['post_type'] ) && $_GET['post_type'] != 'post' ) { //display only on posts page
		return;
	}
	$filter_value = isset( $_GET['THFILTER'] ) ? $_GET['THFILTER'] : '';
	$values       = array(
		'0' => __( 'Thumbnail Status', 'column_demo' ),
		'1' => __( 'Has Thumbnail', 'column_demo' ),
		'2' => __( 'No Thumbnail', 'column_demo' ),
	);
	?>
    <select name="THFILTER">
		<?php
		foreach ( $values as $key => $value ) {
			printf( "<option value='%s' %s>%s</option>", $key,
				$key == $filter_value ? "selected = 'selected'" : '',
				$value
			);
		}
		?>
    </select>
	<?php
}

add_action( 'restrict_manage_posts', 'coldemo_thumbnail_filter' );


/**
 * Now let's create thumbnail functionality 
 */
function coldemo_thumbnail_filter_data( $wpquery ) {
	if ( ! is_admin() ) {
		return;
	}

	$filter_value = isset( $_GET['THFILTER'] ) ? $_GET['THFILTER'] : '';
	if ( '1' == $filter_value ) {
		$wpquery->set( 'meta_query', array(
			array(
				'key'     => '_thumbnail_id',
				'compare' => 'EXISTS'
			)
		) );
	} else if ( '2' == $filter_value ) {
		$wpquery->set( 'meta_query', array(
			array(
				'key'     => '_thumbnail_id',
				'compare' => 'NOT EXISTS'
			)
		) );
	}


}

add_action( 'pre_get_posts', 'coldemo_thumbnail_filter_data' );
</pre></code>