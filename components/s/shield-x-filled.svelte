<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/w/w3ezei68t.css';
import '../../css/r/riirrc-fk.css';
import '../../css/l/l0sdepzth.css';
import '../../css/e/ezzhmbj5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGNzda0llI" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="w3ezei68t"/><path class="riirrc-fk"/></mask><g mask="url(#SVGNzda0llI)"><path class="l0sdepzth"/><path class="ezzhmbj5r"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shield-x-filled" {...props}></Icon>
