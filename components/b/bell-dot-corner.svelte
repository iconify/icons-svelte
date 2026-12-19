<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ula39cb_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ula39cb_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell-dot-corner" {...props}></Icon>
