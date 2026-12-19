<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f3qrhjbke.css';
import '../../css/s/s020nibgw.css';
import '../../css/v/vgx2ppu8w.css';
import '../../css/f/fng6irbns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVG6WNJNcPe)" class="cuyn6tgcc"><path class="f3qrhjbke"/><path class="s020nibgw"/><path class="vgx2ppu8w"/></g><defs><clipPath id="SVG6WNJNcPe"><rect class="fng6irbns"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:map-2-bold" {...props}></Icon>
