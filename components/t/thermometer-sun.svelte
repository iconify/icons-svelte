<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/d/dt6o0ge0b.css';
import '../../css/n/n-pjrh03k.css';
import '../../css/w/wt5zwjbhk.css';
import '../../css/p/px0xolhiy.css';
import '../../css/n/ny273ih0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="dt6o0ge0b wm-shadow"/><path class="n-pjrh03k wm-shadow"/><path class="wt5zwjbhk"/><path class="px0xolhiy"/><path class="ny273ih0v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:thermometer-sun" {...props}></Icon>
