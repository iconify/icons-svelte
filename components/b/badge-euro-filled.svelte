<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/i/icg425bbp.css';
import '../../css/d/dd3hni1zr.css';
import '../../css/a/a6154nbnf.css';
import '../../css/n/n8j4qgbdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGkC7cyjdz" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="icg425bbp"/><path class="dd3hni1zr"/></mask><g mask="url(#SVGkC7cyjdz)"><path class="a6154nbnf"/><path class="n8j4qgbdl"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:badge-euro-filled" {...props}></Icon>
