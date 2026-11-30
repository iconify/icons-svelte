<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cz-po7b0i.css';
import '../../css/q/q0fmjm9dy.css';
import '../../css/x/xq1z-lb8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cz-po7b0i"/><path class="cz-po7b0i"/><path class="q0fmjm9dy"/><path class="xq1z-lb8e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tags-duotone" {...props}></Icon>
