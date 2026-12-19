<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m3vh8ccqh.css';
import '../../css/g/g06ge2brw.css';
import '../../css/l/lqyn7-a6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m3vh8ccqh"/><path class="g06ge2brw"/><path class="lqyn7-a6b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:brifecase-timer-bold" {...props}></Icon>
