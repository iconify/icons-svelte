<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/t/ten8y4brz.css';
import '../../css/r/rz2m8cckv.css';
import '../../css/f/f00bjibwu.css';
import '../../css/d/dn30i4fxf.css';
import '../../css/v/vourqcczb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="ten8y4brz"/><path class="rz2m8cckv"/><path class="f00bjibwu"/><path class="dn30i4fxf"/><path class="vourqcczb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:moneys" {...props}></Icon>
