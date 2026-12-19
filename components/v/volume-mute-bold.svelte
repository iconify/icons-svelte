<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rv4sxjb8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rv4sxjb8a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-mute-bold" {...props}></Icon>
