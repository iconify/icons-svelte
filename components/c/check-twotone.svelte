<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gc487zblb.css';
import '../../css/x/xkv5q21rc.css';
import '../../css/o/om4lnzbpu.css';
import '../../css/v/vhpr2g-oj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gc487zblb"/><path class="xkv5q21rc"/><path class="om4lnzbpu"/><path class="vhpr2g-oj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:check-twotone" {...props}></Icon>
