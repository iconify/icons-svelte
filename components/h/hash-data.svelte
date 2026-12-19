<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b3gqp7qkn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b3gqp7qkn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hash-data" {...props}></Icon>
