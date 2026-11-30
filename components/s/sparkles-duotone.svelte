<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yvyd3hb-g.css';
import '../../css/d/dfnyc8x4g.css';
import '../../css/k/kwwfpvb8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yvyd3hb-g"/><path class="yvyd3hb-g"/><path class="dfnyc8x4g"/><path class="kwwfpvb8j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sparkles-duotone" {...props}></Icon>
