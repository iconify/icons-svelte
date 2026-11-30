<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/x/x5a0xs23o.css';
import '../../css/i/ib083pb7h.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGnRMPmdHH" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="x5a0xs23o"/><path class="ib083pb7h"/></mask><g mask="url(#SVGnRMPmdHH)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-up-filled" {...props}></Icon>
