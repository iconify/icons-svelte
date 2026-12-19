<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/n73l-rvnc.css';
import '../../css/c/cppzpl_yp.css';
import '../../css/m/m8v0rlbck.css';
import '../../css/y/ydp5nccpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="n73l-rvnc"/><path class="cppzpl_yp"/><path class="m8v0rlbck"/><path class="ydp5nccpx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:check-outline" {...props}></Icon>
