<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/h/hwb3b-bgk.css';
import '../../css/a/aq_0dtbqs.css';
import '../../css/a/a6154nbnf.css';
import '../../css/n/n8j4qgbdl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGZcGpVdMa" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="hwb3b-bgk"/><path class="aq_0dtbqs"/></mask><g mask="url(#SVGZcGpVdMa)"><path class="a6154nbnf"/><path class="n8j4qgbdl"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:badge-cent-filled" {...props}></Icon>
