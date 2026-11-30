<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r7xk8o29f.css';
import '../../css/v/ve539obsq.css';
import '../../css/m/m91it7bsg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r7xk8o29f"/><path class="ve539obsq"/><path class="m91it7bsg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:type" {...props}></Icon>
