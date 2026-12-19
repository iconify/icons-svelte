<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_3p3v29z.css';
import '../../css/b/bqw1bcdqo.css';
import '../../css/k/km2oxtbjm.css';
import '../../css/o/om4lnzbpu.css';
import '../../css/g/gpgsmcbcw.css';
import '../../css/u/ulprnablt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_3p3v29z"/><path class="bqw1bcdqo"/><path class="km2oxtbjm"/><path class="om4lnzbpu"/><path class="gpgsmcbcw"/><path class="ulprnablt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:password-check-broken" {...props}></Icon>
