<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gpj7o9s_h.css';
import '../../css/f/fy5awrtdb.css';
import '../../css/x/x2rv6h_5o.css';
import '../../css/x/xnu1iwbty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gpj7o9s_h"/><path class="fy5awrtdb"/><path class="x2rv6h_5o"/><path class="xnu1iwbty"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eject-filled" {...props}></Icon>
