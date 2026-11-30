<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t50u13bhc.css';
import '../../css/x/xdgau2blj.css';
import '../../css/w/w8n7905bv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t50u13bhc"/><path class="xdgau2blj"/><path class="w8n7905bv"/><path class="t50u13bhc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cuboid-duotone" {...props}></Icon>
