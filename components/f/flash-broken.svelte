<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/w/wmyd53bpv.css';
import '../../css/e/e21l9lblv.css';
import '../../css/r/rq2c39pdy.css';
import '../../css/e/ed0rbu8on.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="wmyd53bpv"/><path class="e21l9lblv"/><path class="rq2c39pdy"/><path class="ed0rbu8on"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flash-broken" {...props}></Icon>
