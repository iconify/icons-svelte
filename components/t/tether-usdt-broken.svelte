<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/g/gioo6tb1n.css';
import '../../css/e/e1mcklbay.css';
import '../../css/i/i52l0p9cb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="gioo6tb1n"/><path class="e1mcklbay"/><path class="i52l0p9cb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tether-usdt-broken" {...props}></Icon>
