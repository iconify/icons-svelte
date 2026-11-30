<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s994z3b0d.css';
import '../../css/y/yw-dgs_nk.css';
import '../../css/v/vk8fbtbvl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s994z3b0d"/><path class="yw-dgs_nk"/><path class="vk8fbtbvl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-no-axes-gantt" {...props}></Icon>
