<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dtxmn883s.css';
import '../../css/p/p90856ghl.css';
import '../../css/r/ranoiac5n.css';
import '../../css/d/dnw73eb5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dtxmn883s"/><path class="p90856ghl"/><path class="ranoiac5n"/><path class="dnw73eb5q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chess-king" {...props}></Icon>
