<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sef4s13kt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sef4s13kt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:door-two" {...props}></Icon>
