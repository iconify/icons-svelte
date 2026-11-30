<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/b/bhr20kboy.css';
import '../../css/w/w419hbcof.css';
import '../../css/a/aehrlhbbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGOAAs3bVe" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="bhr20kboy"/></mask><g mask="url(#SVGOAAs3bVe)"><path class="w419hbcof"/><path class="aehrlhbbr"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tablet-filled" {...props}></Icon>
