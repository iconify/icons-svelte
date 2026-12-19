<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/h/hrmsa1bod.css';
import '../../css/i/iftkq3bfk.css';
import '../../css/x/xw1g6uain.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="hrmsa1bod"/><path class="iftkq3bfk"/><path class="xw1g6uain"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:twitch-twotone" {...props}></Icon>
