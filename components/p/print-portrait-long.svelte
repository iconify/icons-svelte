<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ug441vpla.css';
import '../../css/t/t5vt4koid.css';
import '../../css/j/jdz2fxvxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ug441vpla"/><path class="t5vt4koid"/><path class="jdz2fxvxp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:print-portrait-long" {...props}></Icon>
