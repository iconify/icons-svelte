<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/m/mjxsl8brr.css';
import '../../css/a/a6154nbnf.css';
import '../../css/n/n8j4qgbdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG8Dz7HdlJ" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="mjxsl8brr"/></mask><g mask="url(#SVG8Dz7HdlJ)"><path class="a6154nbnf"/><path class="n8j4qgbdl"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:badge-minus-filled" {...props}></Icon>
