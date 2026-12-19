<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/px1wwx97x.css';
import '../../css/b/brc2og-ws.css';
import '../../css/h/hzzdobckl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="px1wwx97x"/><path class="brc2og-ws"/><path class="hzzdobckl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:align-bottom-outline" {...props}></Icon>
