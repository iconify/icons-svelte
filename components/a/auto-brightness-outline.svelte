<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mgpcxbccn.css';
import '../../css/t/tnteunbbr.css';
import '../../css/g/gkbnwz1wa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mgpcxbccn"/><path class="tnteunbbr"/><path class="gkbnwz1wa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:auto-brightness-outline" {...props}></Icon>
