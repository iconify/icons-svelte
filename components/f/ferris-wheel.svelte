<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dtzrgd2_v.css';
import '../../css/b/bpms0i0et.css';
import '../../css/u/uxlxe02kk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dtzrgd2_v"/><path class="bpms0i0et wm-a"/><path class="uxlxe02kk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ferris-wheel" {...props}></Icon>
