<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i-slfbbbd.css';
import '../../css/j/jz53q1bjw.css';
import '../../css/l/ldu9_mtko.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i-slfbbbd"/><path class="jz53q1bjw wm-a"/><path class="ldu9_mtko"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:clover-duo" {...props}></Icon>
