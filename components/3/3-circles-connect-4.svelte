<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfx5fbboh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pfx5fbboh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-connect-4" {...props}></Icon>
