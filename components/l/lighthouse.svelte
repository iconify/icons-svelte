<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rfrj91tvg.css';
import '../../css/a/a72-vcbbk.css';
import '../../css/u/uy9x_eb7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rfrj91tvg"/><path class="a72-vcbbk wm-a"/><path class="uy9x_eb7x wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lighthouse" {...props}></Icon>
