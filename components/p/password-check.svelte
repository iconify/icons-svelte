<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_3p3v29z.css';
import '../../css/x/xkv5q21rc.css';
import '../../css/o/om4lnzbpu.css';
import '../../css/n/n0jikhb-f.css';
import '../../css/u/ulprnablt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_3p3v29z"/><path class="xkv5q21rc"/><path class="om4lnzbpu"/><path class="n0jikhb-f"/><path class="ulprnablt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:password-check" {...props}></Icon>
