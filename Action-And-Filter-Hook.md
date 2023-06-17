# Filter Hook
In filter hook we can modify our data as we need.
we can create filter hook by this comment:
<br/>
`apply_filters("FILTER_NAME", "value");`
we can modify filter data by this:
<pre><code>
function CUSTOM_FUNCTION(value) {
    // do what you went
    return value
}
add_filter("FILTER_NAME", "CUSTOM_FUNCTION");
</code></pre>

## Action Hook
In action hook we can add more functionality .<br/>
<b>Create Action hook :</b><br/>
<code>do_action("ACTION_NAME", "ACTION_VALUE");</code>
## Now we can add more functionality by extend hook.
Example: 
<pre><code>
function FUNCTION_NAME(){
    // your functionality here
}
add_action("HOOK_NAME", "FUNCTION_NAME");