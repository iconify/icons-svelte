<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dy58obbqm.css';
import '../../css/p/p3-ghccff.css';
import '../../css/l/l8kp8o57j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dy58obbqm"/><path class="p3-ghccff"/><path class="l8kp8o57j"/><path class="dy58obbqm"/><path class="p3-ghccff"/><path class="l8kp8o57j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shapes-duotone" {...props}></Icon>
