<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vzj1lf6py.css';
import '../../css/l/l-ako8f0i.css';
import '../../css/y/y-gjl_brr.css';
import '../../css/v/v8xoy44wr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vzj1lf6py wm-k"/><path class="l-ako8f0i wm-a"/><path class="wm-a y-gjl_brr"/><path class="v8xoy44wr wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chili" {...props}></Icon>
