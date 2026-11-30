<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vdre5g_ef.css';
import '../../css/e/e_u2dmbxd.css';
import '../../css/r/rwmwf3bvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vdre5g_ef"/><path class="e_u2dmbxd"/><path class="vdre5g_ef"/><path class="rwmwf3bvh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-search-2-duotone" {...props}></Icon>
