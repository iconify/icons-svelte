<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_6ow2k1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_6ow2k1n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-degree-fahrenheit" {...props}></Icon>
