<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2kvgvbvc.css';
import '../../css/d/d467_wbfo.css';
import '../../css/g/gg809qbpq.css';
import '../../css/h/h94y0xojb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<g class="d2kvgvbvc"><path class="d467_wbfo"/><path class="gg809qbpq"/><path class="h94y0xojb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:mh-4x3" {...props}></Icon>
