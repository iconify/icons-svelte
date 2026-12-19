<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f97fdjbxp.css';
import '../../css/e/eph0albhn.css';
import '../../css/i/iux1t_b4x.css';
import '../../css/q/q-nhattkc.css';
import '../../css/j/jfd6zvbtl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f97fdjbxp"/><path class="eph0albhn"/><path class="iux1t_b4x"/><path class="q-nhattkc"/><path class="jfd6zvbtl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:coin-2-outline" {...props}></Icon>
