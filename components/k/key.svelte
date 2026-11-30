<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xvviktb0w.css';
import '../../css/s/schqfubbf.css';
import '../../css/b/bu8rz56zt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xvviktb0w"/><path class="schqfubbf"/><path class="bu8rz56zt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:key" {...props}></Icon>
