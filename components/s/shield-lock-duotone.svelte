<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vtv0z-b-d.css';
import '../../css/v/vpoqcueip.css';
import '../../css/m/m4d3x8bpy.css';
import '../../css/g/g9h0oxb_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vtv0z-b-d"/><path class="vpoqcueip"/><path class="m4d3x8bpy"/><path class="g9h0oxb_i"/><path class="vpoqcueip"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shield-lock-duotone" {...props}></Icon>
