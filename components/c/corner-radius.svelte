<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p7nv4sk7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p7nv4sk7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-radius" {...props}></Icon>
