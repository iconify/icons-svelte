<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xbudu6g2x.css';
import '../../css/d/d58xes95r.css';
import '../../css/m/mos522bsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xbudu6g2x"/><path class="d58xes95r"/><path class="mos522bsq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-zoom-in-2-bulk" {...props}></Icon>
