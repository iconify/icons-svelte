<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gc487zblb.css';
import '../../css/x/xkv5q21rc.css';
import '../../css/o/om4lnzbpu.css';
import '../../css/k/kam-yqyoc.css';
import '../../css/h/hmf504phw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gc487zblb"/><path class="xkv5q21rc"/><path class="om4lnzbpu"/><path class="kam-yqyoc"/><path class="hmf504phw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:password-check-twotone" {...props}></Icon>
