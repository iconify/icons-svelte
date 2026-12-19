<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hmq7x9bdo.css';
import '../../css/h/h4bl_mblv.css';
import '../../css/v/vy-ngabkc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hmq7x9bdo"/><path class="h4bl_mblv"/><path class="vy-ngabkc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wind-bulk" {...props}></Icon>
