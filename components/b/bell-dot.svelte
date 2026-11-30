<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/d/d5wmjr5ly.css';
import '../../css/x/x1cb4sb8r.css';
import '../../css/z/z7f10hs4z.css';
import '../../css/g/gfsbiacee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="d5wmjr5ly"/><path class="x1cb4sb8r"/><path class="z7f10hs4z"/><path class="gfsbiacee"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bell-dot" {...props}></Icon>
