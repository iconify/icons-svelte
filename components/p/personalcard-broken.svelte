<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jp-tm3b1y.css';
import '../../css/s/sbz1-obkm.css';
import '../../css/p/p3r14_13j.css';
import '../../css/e/esjfzntca.css';
import '../../css/t/t68isvdzg.css';
import '../../css/k/kv4agsscg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jp-tm3b1y"/><path class="sbz1-obkm"/><path class="p3r14_13j"/><path class="esjfzntca"/><path class="t68isvdzg"/><path class="kv4agsscg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:personalcard-broken" {...props}></Icon>
