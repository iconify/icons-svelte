<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/j6wixt4go.css';
import '../../css/r/ri177cbim.css';
import '../../css/q/qnehnfbmg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j6wixt4go"/><path class="ri177cbim"/><path class="qnehnfbmg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:trontron-trx-outline" {...props}></Icon>
