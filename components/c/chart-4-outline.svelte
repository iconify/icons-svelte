<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cvxyg5bxb.css';
import '../../css/j/jtqj_ubgo.css';
import '../../css/f/f3zyvni9l.css';
import '../../css/d/d3987zbdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cvxyg5bxb"/><path class="jtqj_ubgo"/><path class="f3zyvni9l"/><path class="d3987zbdq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-4-outline" {...props}></Icon>
