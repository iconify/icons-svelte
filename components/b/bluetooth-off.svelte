<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nux8i3biu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nux8i3biu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bluetooth-off" {...props}></Icon>
