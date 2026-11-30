<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/t/ts706p9ql.css';
import '../../css/j/jsweps45s.css';
import '../../css/s/s2d3ko3ua.css';
import '../../css/u/uldj3g-1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="ts706p9ql"/><path class="jsweps45s"/><path class="s2d3ko3ua"/><path class="uldj3g-1s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:case-lower-duotone" {...props}></Icon>
