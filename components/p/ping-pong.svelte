<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dr7hrrbqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dr7hrrbqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ping-pong" {...props}></Icon>
