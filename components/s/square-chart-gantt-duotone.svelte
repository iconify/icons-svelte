<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/l/lf7-kd0ku.css';
import '../../css/d/d7cpneb5s.css';
import '../../css/w/wyp7k2b7p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="irrffbcbq"/><path class="lf7-kd0ku"/><path class="d7cpneb5s"/><path class="wyp7k2b7p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-chart-gantt-duotone" {...props}></Icon>
