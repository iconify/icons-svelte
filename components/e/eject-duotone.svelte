<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fy5awrtdb.css';
import '../../css/x/xnu1iwbty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fy5awrtdb"/><path class="xnu1iwbty"/><path class="fy5awrtdb"/><path class="xnu1iwbty"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eject-duotone" {...props}></Icon>
