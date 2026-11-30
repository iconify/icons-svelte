<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/m/mng4-vboa.css';
import '../../css/o/oic5gwb0j.css';
import '../../css/i/ivm9eqb2h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGFORVmkVN" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="mng4-vboa"/></mask><g mask="url(#SVGFORVmkVN)"><path class="oic5gwb0j"/><path class="ivm9eqb2h"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bacon-filled" {...props}></Icon>
