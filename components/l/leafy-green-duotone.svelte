<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tq4d-5bsg.css';
import '../../css/a/a9dg4-bzk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tq4d-5bsg"/><path class="tq4d-5bsg"/><path class="a9dg4-bzk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:leafy-green-duotone" {...props}></Icon>
