<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/o/onw54-bld.css';
import '../../css/p/p3ddc4bei.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGt7mcbe9e" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="onw54-bld"/><path class="p3ddc4bei"/></mask><g mask="url(#SVGt7mcbe9e)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-padding-vertical-filled" {...props}></Icon>
