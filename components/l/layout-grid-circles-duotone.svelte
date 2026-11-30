<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l8kp8o57j.css';
import '../../css/y/yl4mx3_wf.css';
import '../../css/r/rwo8d4bxk.css';
import '../../css/u/uup_vrbly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l8kp8o57j"/><path class="yl4mx3_wf"/><path class="rwo8d4bxk"/><path class="uup_vrbly"/><path class="l8kp8o57j"/><path class="yl4mx3_wf"/><path class="rwo8d4bxk"/><path class="uup_vrbly"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:layout-grid-circles-duotone" {...props}></Icon>
