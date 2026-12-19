<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xme7de77h.css';
import '../../css/d/dv5pw8bok.css';
import '../../css/f/fr7wvgbvb.css';
import '../../css/r/rkavrs1_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path clip-rule="evenodd" class="xme7de77h"/><path class="dv5pw8bok"/><path class="fr7wvgbvb"/><path class="rkavrs1_a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3d-rotate-bulk" {...props}></Icon>
