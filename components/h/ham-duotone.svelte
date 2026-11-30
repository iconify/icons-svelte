<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s8p81xbyd.css';
import '../../css/d/dhy5bs5ug.css';
import '../../css/p/pt3-op2zr.css';
import '../../css/k/ko5hodt_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s8p81xbyd"/><path class="dhy5bs5ug"/><path class="s8p81xbyd"/><path class="pt3-op2zr"/><path class="ko5hodt_t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ham-duotone" {...props}></Icon>
