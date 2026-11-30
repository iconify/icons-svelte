<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/a/a2_pvbcqm.css';
import '../../css/i/ig63fog_d.css';
import '../../css/c/cg6xgc3rs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGEgD4lWnJ" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="a2_pvbcqm"/></mask><g mask="url(#SVGEgD4lWnJ)"><path class="ig63fog_d"/><path class="cg6xgc3rs"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mail-open-filled" {...props}></Icon>
