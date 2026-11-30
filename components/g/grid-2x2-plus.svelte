<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l1f8f8wpk.css';
import '../../css/t/td9izue3p.css';
import '../../css/u/uilgr-blv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l1f8f8wpk"/><path class="td9izue3p"/><path class="uilgr-blv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:grid-2x2-plus" {...props}></Icon>
