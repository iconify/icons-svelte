<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zcgxi4j1g.css';
import '../../css/m/m2ztktlmf.css';
import '../../css/v/vd60ycbwv.css';
import '../../css/z/z8hv67bxd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zcgxi4j1g"/><path class="m2ztktlmf"/><path class="vd60ycbwv"/><path class="z8hv67bxd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:corner-down-left-duotone" {...props}></Icon>
