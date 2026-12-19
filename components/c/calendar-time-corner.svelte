<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/ww9j_up2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ww9j_up2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-time-corner" {...props}></Icon>
