<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y8m2fyrdd.css';
import '../../css/l/lgkgkgt3w.css';
import '../../css/c/cbgvxvexr.css';
import '../../css/d/djan6pbam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="y8m2fyrdd"/><path class="lgkgkgt3w"/><path class="cbgvxvexr"/><path class="djan6pbam"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wifi-zero" {...props}></Icon>
