<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q3_463y0k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q3_463y0k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-trend-down-bold" {...props}></Icon>
