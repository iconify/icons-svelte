<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xhhk44bxb.css';
import '../../css/r/ry3ixfbip.css';
import '../../css/j/jh9vsn9vr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xhhk44bxb"/><path class="ry3ixfbip"/><path class="jh9vsn9vr"/><path class="xhhk44bxb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shrub-duotone" {...props}></Icon>
