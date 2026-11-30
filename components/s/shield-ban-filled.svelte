<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/y/y2nqogbmd.css';
import '../../css/l/l0sdepzth.css';
import '../../css/e/ezzhmbj5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGMf2Mdeew" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="y2nqogbmd"/></mask><g mask="url(#SVGMf2Mdeew)"><path class="l0sdepzth"/><path class="ezzhmbj5r"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shield-ban-filled" {...props}></Icon>
