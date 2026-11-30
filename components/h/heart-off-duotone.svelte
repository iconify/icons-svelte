<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/resclzqco.css';
import '../../css/m/mpkx_peku.css';
import '../../css/h/hh8x6woxl.css';
import '../../css/s/sxs-rfblv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="resclzqco"/><path class="mpkx_peku"/><path class="hh8x6woxl"/><path class="sxs-rfblv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heart-off-duotone" {...props}></Icon>
