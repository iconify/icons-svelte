<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o6-r4acuv.css';
import '../../css/p/pxb99sbqc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o6-r4acuv"/><path class="o6-r4acuv"/><path class="pxb99sbqc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-big-left-dash-duotone" {...props}></Icon>
