<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l8ghmpjoq.css';
import '../../css/a/astq7o5ja.css';
import '../../css/a/acontm-2q.css';
import '../../css/s/satbe420g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l8ghmpjoq"/><path class="astq7o5ja"/><path class="acontm-2q"/><path class="satbe420g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:trending-down-duotone" {...props}></Icon>
