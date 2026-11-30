<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hnt-98jbz.css';
import '../../css/u/u07rvsbsv.css';
import '../../css/p/p6gq6sb7s.css';
import '../../css/y/yy70ksbqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hnt-98jbz"/><path class="u07rvsbsv"/><path class="p6gq6sb7s"/><path class="yy70ksbqu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:heart-x-filled" {...props}></Icon>
