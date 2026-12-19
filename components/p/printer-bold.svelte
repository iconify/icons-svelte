<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e8bh28blh.css';
import '../../css/p/piuf-pgpr.css';
import '../../css/o/od_c4bcce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e8bh28blh"/><path class="piuf-pgpr"/><path class="od_c4bcce"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:printer-bold" {...props}></Icon>
