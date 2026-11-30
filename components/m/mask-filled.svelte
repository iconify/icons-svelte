<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/q/q2kwv5hwl.css';
import '../../css/b/baxil3-uo.css';
import '../../css/u/u_ith3bqc.css';
import '../../css/n/n9mx36b9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGLxDBFeeO" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="q2kwv5hwl"/><path class="baxil3-uo"/></mask><g mask="url(#SVGLxDBFeeO)"><path class="u_ith3bqc"/><path class="n9mx36b9j"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mask-filled" {...props}></Icon>
